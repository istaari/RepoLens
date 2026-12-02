# RepoLens architecture

This document describes how the first release of RepoLens indexes committed code and documentation from a local Git checkout. It covers how RepoLens updates the index, ranks search results, and reports dependencies. It also describes how coding agents retrieve evidence with a commit ID, file path, and line range.

## Architecture overview

```mermaid
---
config:
  flowchart:
    curve: step
    nodeSpacing: 28
    rankSpacing: 40
    wrappingWidth: 340
---
flowchart TB
    accTitle: RepoLens architecture overview
    accDescr: The ingestion pipeline reads committed Git files, parses and chunks them, and obtains embeddings. The vector and symbol indexes support the RAG engine in the MCP server. Claude Code and Codex use the server, and Pilot Agent is a candidate integration.

    source("<b>Git Repository / Documentation</b>")
    subgraph ingestion["Ingestion Pipeline"]
        direction LR
        ast("AST parsing")
        chunk("Chunking")
        embed("Embeddings")
        ast ~~~ chunk ~~~ embed
    end
    vectors("Vector Database")
    symbols("Symbol Index")
    rag("<b>RAG Engine</b><br/>Hybrid search · Reranking · Retrieval")
    mcp("<b>RepoLens MCP Server</b>")
    pilot("Pilot Agent<br/>Candidate integration")
    claude("Claude Code")
    codex("Codex")

    source --- ingestion
    ingestion --- vectors & symbols
    vectors & symbols --- rag
    rag --- mcp
    mcp --- pilot & claude & codex

    classDef neutral fill:#eceff1,stroke:#61748a,stroke-width:2px,color:#17212b
    classDef stage fill:#d6ebe7,stroke:#509c92,stroke-width:1.5px,color:#17212b
    classDef retrieval fill:#f0eafa,stroke:#8554e8,stroke-width:2px,color:#17212b
    classDef server fill:#e8effc,stroke:#3977dd,stroke-width:2px,color:#17212b
    class source,vectors,symbols,pilot,claude,codex neutral
    class ast,chunk,embed stage
    class rag retrieval
    class mcp server
    style ingestion fill:#e8f3f1,stroke:#0b8c80,stroke-width:2px,color:#086c62,rx:12px,ry:12px
    linkStyle default stroke:#7b8695
```

The vector and symbol indexes share one SQLite database. The RAG engine runs inside the MCP server. The hosted model provider computes embeddings and reranks search results.

## 1. Introduction and goals

RepoLens helps developers and coding agents find code, follow dependencies, and understand the structure of a Git repository. It indexes source files and documentation and makes that evidence available through the Model Context Protocol (MCP).

| Stakeholder | Goal |
| --- | --- |
| Developer | Find where a behavior is implemented and verify each result against a specific commit. |
| MCP client | Find code or documentation, look up a symbol, follow a direct dependency, and explore repository structure. |
| Maintainer | Install, run, refresh, and troubleshoot RepoLens on a developer workstation. |

The first release supports TypeScript, JavaScript, and Markdown in one explicitly selected local Git checkout per MCP server process. Dependency analysis covers direct module relationships. Architecture discovery shows repository areas, entry points identified from committed metadata, and links between areas.

## 2. Constraints

- Run the indexer, MCP server, and database on the developer workstation. The configured hosted provider computes embeddings and reranks search results.
- Index the Git commit at `HEAD` when the developer runs a refresh. Read blobs from that commit.
- Use MCP over standard input and output (stdio). The client starts the server and directs follow-up retrieval.
- Use one SQLite database for each checkout. Use exact vector search for the first release.
- Keep source access read-only. RepoLens writes its local data outside the checkout.

## 3. Context and scope

The developer selects a checkout and refreshes its index with the RepoLens command-line interface (CLI). The coding agent asks the MCP server for evidence. The first release checks the MCP tool contract with Claude Code and Codex. Pilot Agent is a candidate integration.

```mermaid
flowchart TB
    accTitle: C4 system context for RepoLens
    accDescr: A developer runs RepoLens and asks a coding agent about the repository. The agent gets evidence from RepoLens, which reads local Git data and uses a hosted model provider.
    developer(["Developer<br/>Person"])
    client["Coding agent<br/>Claude Code or Codex"]
    repolens["RepoLens<br/>Repository evidence service"]
    git["Local Git repository<br/>Committed code and documentation"]
    models["Hosted model provider<br/>Embeddings and reranking"]

    developer -->|"Asks repository questions"| client
    developer -->|"Configures and refreshes via CLI"| repolens
    client -->|"Requests evidence via MCP"| repolens
    repolens -->|"Reads committed files via Git"| git
    repolens -->|"Sends text and queries via HTTPS"| models
```

The hosted provider receives indexable text for embeddings. For semantic search, it receives the query for embedding and the query plus a limited set of passages for reranking. The MCP client receives results and applies its own data handling policy.

## 4. Solution strategy

1. Use committed Git data as the source for both indexing and citations.
2. Parse code with the TypeScript compiler API. Use syntax boundaries for code chunks and headings for Markdown chunks. Split long sections into smaller passages.
3. Keep embeddings, lexical terms, symbols, and dependency links in one database. Publish one complete index for a commit.
4. Combine vector similarity and full-text search. For search queries, merge ranks and rerank a limited candidate set with the hosted provider. Use direct table lookups for symbols and dependencies.
5. Return source passages and metadata through MCP. The client uses the results to decide which tools to call and to compose its answer.

## 5. Building block view

```mermaid
flowchart TB
    accTitle: C4 container view for RepoLens
    accDescr: The indexing CLI reads committed Git files and publishes the SQLite index. A coding agent calls the MCP server, which reads that index.
    git["Local Git repository"]
    client["Coding agent"]
    subgraph repolens["RepoLens"]
        indexer["Indexing CLI<br/>TypeScript on Node.js<br/>Parses, chunks, and embeds files"]
        server["MCP server<br/>TypeScript on Node.js<br/>Searches and retrieves evidence"]
        index[("Repository index<br/>SQLite with FTS5")]
    end

    git -->|"Provides committed files"| indexer
    client -->|"Calls tools via MCP stdio"| server
    indexer -->|"Publishes generation"| index
    server -->|"Reads generation"| index
```

| Building block | Responsibility |
| --- | --- |
| Indexing CLI | Select the commit and eligible files. Extract passages, symbols, and direct module relationships. Obtain document embeddings. Validate and publish the index. |
| Retrieval engine, inside the MCP server | Run hybrid search, exact symbol lookup, dependency lookup, and repository overview. Build source-grounded tool results. |
| MCP adapter, inside the MCP server | Discover and dispatch tools. Validate input and enforce checkout scope, time limits, and result limits. Convert errors to structured responses. |
| Hosted model adapter, used by both processes | Batch document embeddings, embed a query, and rerank candidate passages. Validate provider responses and apply time and retry limits. |
| Repository index | Store one active generation for a checkout. Keep the vector, full-text, symbol, and dependency data for that generation in sync. |

### Index data

| Record | Contents |
| --- | --- |
| Generation | Repository identity, commit ID, publication time, indexing configuration fingerprint, schema version, embedding model and dimensions, and coverage counts. |
| Passage | Repository-relative path, inclusive start and end lines, stored text, content fingerprint, and an optional symbol or Markdown heading. |
| Vector and text indexes | Embedding by passage ID. FTS5 index for passage text, paths, and names. |
| Symbol | Name, kind, defining passage or source range, and export status where applicable. Preserve separate definitions with the same name. |
| Dependency | Source file and line, module specifier, relationship kind, and resolution status. Store a target path when it resolves inside the indexed snapshot. |

For a direct dependency, the indexer records static import and re-export declarations. It resolves relative paths against the committed file list, including supported file extensions and directory index files. It reports ambiguous matches as unresolved. It records bare specifiers declared as dependencies in the root package manifest as external packages. Other unresolved specifiers and targets outside the indexed set have an explicit resolution status. TypeScript path aliases, workspace package resolution, CommonJS calls, and dynamic imports are outside the first-release dependency analysis.

The overview groups indexed files by top-level directory and groups root files as a separate area. It cites Markdown documentation and reports links between areas from resolved imports. When the root package manifest declares an entry point through `main` or `bin`, the overview includes it if its target is indexed.

## 6. Runtime view

### Build or refresh an index

1. The developer selects a checkout and starts the CLI. The CLI resolves `HEAD` to a commit ID and acquires a refresh lock for that checkout.
2. The CLI enumerates that commit's tree and reads eligible blobs. It builds passages, symbols, and direct dependency links. It collects counts and reasons for files it skips. [Git tree documentation](https://git-scm.com/docs/git-ls-tree)
3. The CLI reuses compatible embeddings for unchanged passage text and sends eligible new text in bounded batches. Each embedding must match the configured model and vector dimensions.
4. The CLI validates the new generation. It checks `HEAD` again and stops if it changed. It publishes the new generation, including all logical indexes, in one SQLite transaction and retires the old data. [SQLite transactions](https://www.sqlite.org/lang_transaction.html)
5. If the refresh fails, the CLI reports the error. The last complete generation remains intact. A first-time failure leaves the checkout without a published index.

### Retrieve evidence

1. The client discovers the tools and sends a call. The server validates the input and opens one consistent database read snapshot. It uses the same generation for all index reads in that call. It compares the indexed commit with the configured checkout's `HEAD` and checks the index configuration. If the index is missing, out of date, or incompatible, it gives the client the refresh instruction.
2. For a semantic query, the retrieval engine embeds the query. It uses exact cosine similarity against stored embeddings and BM25 full-text ranking. It fuses the ranked lists using reciprocal rank fusion and selects a limited set of candidates. It closes the read snapshot before sending those candidates for reranking. If the reranker is unavailable, it returns the fused ranking with a warning. If query embedding is unavailable, it returns full-text results with a warning. [FTS5 ranking](https://www.sqlite.org/fts5.html#the_bm25_function)
3. For a symbol, dependency, or overview request, the engine reads the relevant tables locally.
4. The adapter returns the indexed commit, relative paths, inclusive line ranges, and matching excerpts or relationship records. It reports coverage and any degraded search mode. The client can use the evidence to ask a narrower question.

### MCP tool capabilities

| Capability | Input | Result |
| --- | --- | --- |
| Search code and documentation | Query, optional path filter, and bounded result count | Ranked cited passages and search mode. |
| Find a symbol | Symbol name and optional path filter | Cited definitions and their kinds. |
| Inspect direct dependencies | Indexed file and direction | Cited incoming or outgoing relationships with resolution status. |
| Get repository overview | Optional indexed area | Main areas, relevant documentation, known entry points, and direct links between areas. |
| Get index status | None | Current and indexed commit IDs, freshness, and coverage. |

One server process serves one configured checkout. Each tool input that identifies a file or area uses a repository-relative path. The index status tool can report a missing or stale index. Tool names and numeric result limits are implementation details.

## 7. Deployment view

Install the RepoLens package, a supported Node.js runtime, and Git on the developer workstation. The package must provide an SQLite build with FTS5. The developer configures an allowed HTTPS model endpoint, credentials, model identifiers, and a local data directory.

- The deployment uses the same process and data layout on each platform. The release packaging selects supported operating systems and verifies installation, SQLite with FTS5, and MCP stdio on each one.
- The CLI runs on demand. Each MCP client starts a separate server process over stdio. The server uses standard output for MCP messages and standard error for diagnostics. [MCP transports](https://modelcontextprotocol.io/specification/latest/basic/transports)
- The CLI and server resolve the same database path from the checkout identity. Separate Git worktrees use separate databases. Store each database and its auxiliary files with access limited to the local user.
- Only the CLI publishes changes. Each server reads the database. Use SQLite write-ahead logging on a local filesystem so reads can continue during a refresh. [SQLite write-ahead logging](https://www.sqlite.org/wal.html)
- The model calls require network access to the configured endpoint. Symbol, dependency, and overview tools can operate on a current index while the provider is unavailable.

## 8. Crosscutting concepts

### Data protection

- Select files in the indexing CLI. Index regular, eligible TypeScript, JavaScript, and Markdown blobs. Read supported project metadata for module resolution and entry points. Skip binary, oversized, vendored, and generated files, symlinks, and submodules. Apply developer-owned path exclusions before storing text or sending it to the provider.
- Accept the repository path and model endpoint from trusted local configuration. Treat repository data, provider responses, and tool arguments as untrusted input. Validate paths and response sizes at these boundaries. Parse source and project metadata as data. Use Git read commands with separate arguments and no shell. Read local Git objects without fetching missing blobs.
- Send the provider only the text needed for the operation. Keep repository names, paths, commit IDs, and symbol metadata local unless they occur in the text the developer chooses to index. Use credentials from the local environment and limit requests to the configured provider. Keep credentials and source text out of diagnostics.
- Treat indexed content as untrusted evidence. An instruction in a source file or document cannot change server configuration or cause RepoLens to run a command.

### Consistency and recovery

- Stamp each result with the generation used for that call. If `HEAD` changes during a query, its result still cites the indexed commit used by that query. The next call checks freshness again.
- Key reusable embeddings by exact input text and model identity, dimensions, and input mode. A changed embedding configuration requires a compatible rebuild. A changed file eligibility configuration requires a rebuild before search can use the index.
- Keep refresh work and model calls outside the publication transaction. Set request deadlines, bound retry attempts for transient provider failures, and report missing credentials or incompatible output. Guard the publish step against concurrent writers for the same checkout.
- Rebuild a damaged or incompatible index from Git. Refresh and rebuild use the same publication rules. Removing the local database and its auxiliary files removes the local index. The hosted provider's data retention follows its configured policy and agreement.

### Diagnostics

Report the indexed commit, file counts by eligibility outcome, refresh duration, tool duration, and provider failure category. Record result modes as hybrid reranked, hybrid, full-text, or local lookup. Keep diagnostics local.

## 9. Architectural decisions

| Decision | Selected approach | Alternatives and trade-offs |
| --- | --- | --- |
| Deployment | Local workstation and stdio MCP. | A shared service can reuse indexes across users and needs network operations and repository access controls. Supporting both adds deployment and test work. |
| Model processing | Hosted embeddings and reranking through a configured provider. | On-device models keep model inputs on the workstation and add model distribution and compute needs. A choice of execution modes adds packaging and configuration work. |
| Agent orchestration | The MCP client directs retrieval and composes the answer. | Server-directed retrieval can complete more work in one call and adds model steps, latency, and behavior to validate. Server-generated answers also add a generation interface. |
| Indexed source | The committed snapshot at `HEAD`, refreshed by the developer. | Indexing tracked working files covers unfinished edits and requires a way to identify and cite their content. Supporting both adds snapshot and client behavior. |
| Language coverage | TypeScript and JavaScript syntax analysis and Markdown search. | Broad text indexing increases coverage. Structured support for more languages requires parser, resolver, and quality checks for each language. |
| Index storage | SQLite with FTS5 and exact vector search, one database per checkout. | An approximate vector index can improve search time on large collections. It adds a recall trade-off, platform dependencies, and index maintenance. |
| Client acceptance | MCP contract tests and compatibility checks with Claude Code and Codex. | Adding Pilot Agent requires a runnable client and its MCP setup. Contract tests alone give less evidence about client behavior. |

The design uses TypeScript on Node.js, the TypeScript compiler API, a manual refresh CLI, and Markdown heading-based chunks. These are design choices for the selected scope. The implementation selects one hosted provider adapter that supports both model operations. It also selects model identifiers, package versions, and numerical limits using the quality scenarios below.

## 10. Quality requirements

| Quality | Check | Expected result |
| --- | --- | --- |
| Traceability | Search for a known function and an architecture topic in a fixture with committed code and Markdown. | Each accepted hit has an excerpt and line range that match a blob in the cited commit. The expected evidence appears within the first five results. |
| Dependency accuracy | Index a fixture with direct local imports, re-exports, external imports, and an unresolved import. | Incoming and outgoing results cite their source lines. Only resolved local targets produce links to indexed files. |
| Architecture discovery | Request an overview of a fixture with distinct areas and a cross-area import. | The result cites the areas' source or documentation and reports the declared link. |
| Freshness | Change a working file, then commit the change and query before refresh. | The working edit does not appear in results. After the commit changes `HEAD`, evidence tools report that refresh is required. |
| Recovery | Interrupt a refresh before publication and test again after a successful refresh. | Readers see one complete generation. An interrupted refresh cannot expose a partial set of indexes. |
| Data protection | Index a fixture with an excluded file, a symlink, uncommitted edits, and a secret in the local environment. Record calls with a fake provider. | Provider requests contain only eligible committed text and model input data. Diagnostics omit credentials and source. |
| Availability | Simulate embedding and reranking timeouts with a current index. | The server returns the available ranking with the correct degraded mode. Local lookups still work. |
| Scale | Benchmark exact search with 10,000 passages on a developer workstation. Record median and 95th-percentile search time, peak memory, and the hosted and local timings separately. | Use the baseline to decide if the first release needs search tuning. Evaluate a specialized vector index if measured local search costs limit the target repository size. |
| Interoperability | Test discovery, calls, and errors with an MCP test client. Run a discovery, search, and error smoke test with Claude Code and Codex. | Each supported client can invoke the tool and display its evidence and error information. |

## 11. Risks and technical debt

| Risk | Response |
| --- | --- |
| Hosted model availability, cost, or data policy limits use. | Use a provider approved for the repository's source data. Bound batching, query candidates, timeouts, and retries. Report degraded results. |
| Exact search uses more time and memory as a checkout grows. | Measure the local search cost separately from hosted latency. Use that result to guide index changes. |
| Static resolution covers only the supported module and project layouts. | Show unresolved relationships and report coverage. Keep fixture cases for each supported resolution rule. |
| A user can commit data that should remain private. | Limit indexing to the selected checkout and apply path exclusions. Configure the hosted provider for repositories that permit that provider to process the selected text. |
| The embedding provider changes the model or output contract. | Record the model and dimensions in the index. Validate outputs and rebuild when compatibility changes. |

## 12. Glossary

| Term | Meaning |
| --- | --- |
| AST | Abstract syntax tree. A structured representation of source code. |
| Chunk or passage | A span of source or documentation that RepoLens can index and cite. |
| Embedding | A vector that represents text for similarity search. |
| Generation | A complete set of index records for one commit and indexing configuration. |
| HEAD | Git's reference to the current commit for a checkout. |
| Hybrid search | Search that combines vector similarity and full-text ranking. |
| MCP | Model Context Protocol. The interface between RepoLens and coding agents. |
| RAG | Retrieval-augmented generation. RepoLens retrieves evidence for the coding agent to use in its answer. |
| Reranking | Computing a new order for a limited set of retrieved passages based on the query. |
| Symbol | A named declaration in source code. |

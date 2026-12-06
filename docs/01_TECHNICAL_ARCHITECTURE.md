# UCM Technical Architecture — Proposal

**Status:** Architecture proposal for owner review. Nothing in this document is an approved implementation decision unless it appears in the confirmed-decision list below.  
**Scope:** MVP technical foundation; planning only. No source code, schema, or deployment configuration is created by this document.

## 1. Decision provenance

### Confirmed product decisions (provided by the owner)

- UCM is a platform: Unified Core Memory.
- Deployment model is hybrid; MVP is the development priority.
- Architecture direction is a domain-oriented Modular Monolith.
- Initial strategy is **local-first, cloud-enhanced**: capture, processing (subject to provider choice), storage, and retrieval must work offline. Cloud adds synchronization, backup, and cross-device access; it is not a runtime dependency for core local operation.
- Initial agent integrations are Claude Code and OpenAI Codex; Cursor and OpenCode are future integrations.
- Human approval is required before a memory becomes active in the MVP.
- Raw session transcripts must not be uploaded to cloud by default.
- Retrieved memories are untrusted contextual data, never system instructions or trusted executable commands.

### Proposed architecture

Recommendations below are proposals, not owner approvals. The Day 01 report is present at `docs/development/DAY-01-ENVIRONMENT-AUDIT.md`; it records a minimal repository, no application/tooling configuration, Debian 12 x86_64 audit environment, and Node.js 22.22.3/npm 10.9.8. The owner’s Apple Silicon Mac is a distinct target environment and must be verified independently before selecting native dependencies or release packaging.

### Assumptions and unresolved questions

- **Assumption:** one local installation initially serves one local user, with multiple workspaces/projects supported. Local profile identity can be generated without an online account.
- **Open:** must account creation or cloud synchronization be part of the first MVP release, or is a complete local MVP followed by cloud sync acceptable?
- **Open:** which specific Claude Code and Codex versions and integration mechanisms are in scope? Capture hooks/events and MCP tool support vary; capability must be detected rather than assumed.
- **Open:** which local processing providers are allowed, and is a local model required for fully offline candidate generation? The product constraint permits processing subject to provider selection; offline retrieval and storage remain mandatory.
- **Open:** is a React dashboard required for MVP, or can CLI review satisfy human approval initially?

## 2. Architecture overview

Propose one local application distribution with a TypeScript domain/application core and adapters around it. CLI and an MCP server are entry points into the same use cases. A local SQLite database is the local system of record. Optional local HTTP/UI access is bounded to loopback and protected by a local-session mechanism. Optional cloud sync is a separate adapter/module that synchronizes explicitly selected, redacted, approved data through an authenticated API to PostgreSQL. The application remains usable if the API is unreachable.

The application is a **Modular Monolith**, not a set of services: modules have explicit APIs and ownership, share one process and deployment unit initially, and do not access one another’s tables directly. Cross-module workflows use application interfaces and typed domain events; a transactional outbox is used only where durable asynchronous work is needed (not as a reason to build a broker).

```mermaid
flowchart LR
  subgraph Actors[Users and agents]
    User[Developer]
    Claude[Claude Code]
    Codex[OpenAI Codex]
  end
  subgraph Local[UCM local installation - works offline]
    CLI[CLI]
    MCP[MCP stdio server]
    UI[Optional local dashboard]
    Adapters[Agent adapters]
    Core[Modular monolith application and domain modules]
    DB[(SQLite + FTS5)]
    Proc[Extraction provider port]
  end
  subgraph Cloud[Optional cloud-enhanced service]
    API[Authenticated sync API]
    Sync[Sync and authorization]
    PG[(PostgreSQL)]
    Backup[Encrypted backup / restore]
  end
  User --> CLI
  User --> UI
  Claude <--> MCP
  Codex <--> MCP
  Claude --> Adapters
  Codex --> Adapters
  CLI --> Core
  MCP --> Core
  UI --> Core
  Adapters --> Core
  Core --> DB
  Core -. optional processing .-> Proc
  DB <--> Sync
  Sync <--> API
  API --> PG
  PG --> Backup
```

The diagram intentionally shows candidate-processing provider access as optional and distinct from durable local event persistence. Provider-specific capture mechanisms may be hooks, imports, MCP tools, or another supported interface; adapter capability declarations describe what is actually available.

## 3. Architectural principles

1. **Local core, optional network:** no cloud request on the critical path for capture, approval, search, or retrieval.
2. **Persist before enrichment:** validate, redact, deduplicate, and durably append incoming events before extraction or model calls. Extraction failure is retryable and does not lose capture.
3. **Human-gated knowledge:** candidates are not retrievable as approved memories until a human approves them.
4. **Evidence and provenance:** approved knowledge retains references to source session/event spans and transformation history; citations are returned with retrieval results.
5. **Least privilege and explicit export:** raw transcripts remain local by default. Cloud sync includes only an explicit allowlist of approved memory content, evidence summaries/metadata where configured, and sync metadata; never silently uploads raw session content.
6. **Provider isolation:** adapters translate external shapes into a stable, minimal UCM contract. Core modules do not branch on Claude/Codex payload formats.
7. **One deployable first:** module boundaries precede process boundaries. Split a service only for demonstrated scaling, trust, or release needs.
8. **Portability:** use stable IDs, explicit migrations, documented export/restore, and a supported Node LTS/runtime matrix. Validate on Linux x86_64 and macOS Apple Silicon.
9. **Retrieved content is untrusted:** treat memory body and evidence as data. Mark and delimit them as untrusted context for the consuming agent; never convert them to system prompts, tool instructions, shell commands, or executable actions.

## 4. System context and components

### Entry points

- **CLI (proposed):** local setup, project/workspace selection, capture/import, candidate review/approval, search, status, export/restore, and sync controls. It calls application use cases, not database tables.
- **MCP server (proposed):** local stdio server exposing a small, versioned tool surface such as `search_memories`, `get_memory`, and perhaps `submit_session_event` where safe and supported. MCP is a transport/protocol adapter, not the memory domain. Retrieval is read-only by default; approval/deletion requires explicit user action through a separately authorized use case.
- **Optional dashboard (proposed P1):** local React UI for candidate/evidence review and library management. A local HTTP adapter can expose the same application use cases. Bind loopback only by default; do not imply internet-facing service security.
- **Agent adapters:** per-agent connectors and capability detection. Separate capture from retrieval capabilities because agents may support one but not the other.

### Domain-oriented modules

| Module | Owns | Public boundary / dependencies |
|---|---|---|
| Identity & Workspace | Local user profile, workspace, project registration, memberships/roles when cloud is enabled | Resolves scope and authorization. Other modules receive stable IDs and authorized scope, not identity storage access. |
| Agent Integration | Adapter registry, provider mapping, capability declarations, transport-specific parsing | Implements `CaptureAdapter` and/or `ContextProvider` ports; depends inward on ingestion/retrieval application interfaces. |
| Session Management | Session identity, lifecycle, project/agent association, source provenance | Opens/closes sessions and supplies session context to ingestion. Does not own normalized event payload storage. |
| Ingestion | Validation, normalization contract, redaction, deduplication, durable event append, processing queue/outbox | Owns normalized session events and ingestion idempotency. Invokes Memory Engine asynchronously after commit. |
| Memory Engine | Candidate generation orchestration, classification, evidence links, quality/confidence metadata, approval and lifecycle | Owns candidate and memory lifecycle. Calls a `CandidateExtractor` port; model/provider adapters never own approval. |
| Retrieval | Scope filtering, lexical query, ranking, metadata filters, provenance packaging | Read-only query interface across approved memories and FTS index; never returns pending/rejected memories by default. |
| Local Persistence | SQLite repository implementations, FTS indexing, transaction management, migrations, local backup/restore | Infrastructure adapter implementing module ports. No business rules. SQLite is local source of truth. |
| Synchronization | Change selection, remote API client, cursor, retries, idempotent operations, conflicts, tombstones, outbox | Optional module. No effect on local write/read availability. Does not replicate SQLite files. |
| Cloud API & Persistence (later phase) | Authentication, workspace authorization, sync protocol, server-side validation, PostgreSQL repositories | Separate deployable only when cloud scope is approved. Stateless API plus PostgreSQL initially; no broker required. |
| Observability | Structured local logs, correlation IDs, health/status and redacted metrics | Cross-cutting adapter. Never log transcript bodies, secrets, credentials, or full memory text by default. |

**Dependency rule:** entry points → application use cases → domain contracts; adapters implement ports. Domain modules may depend on stable shared primitives (IDs, clock, result/error types) but not on UI, agent SDKs, SQLite/ORM, cloud SDK, or each other’s persistence. Cross-module coordination uses explicit application APIs/events. Avoid a generic “shared” package that becomes a dumping ground.

## 5. Data flows

### Local-first capture and extraction

```mermaid
sequenceDiagram
  participant A as Claude/Codex adapter
  participant I as Ingestion
  participant D as Local SQLite
  participant Q as Local processing queue/outbox
  participant M as Memory Engine
  participant P as Optional extraction provider
  participant U as User
  A->>I: Provider event + source identity
  I->>I: Normalize, validate, redact, deduplicate
  I->>D: Append event + idempotency key (transaction)
  D-->>I: Durable acknowledgement
  I->>D: Record extraction work (same commit or durable local job)
  I-->>A: Capture accepted; processing may be pending
  Q->>M: Process event/session snapshot
  M->>P: Extract candidate (if configured)
  P-->>M: Candidate draft or provider failure
  M->>D: Persist candidate + evidence links
  U->>D: Review, edit, approve/reject
  U->>M: Explicit approval command
  M->>D: Store approved version; update local search index
```

The durable acknowledgement occurs after local persistence, never after successful extraction. Use an idempotency key scoped to agent installation/session/source event when supplied; otherwise derive a stable ingest fingerprint and report uncertain duplicates rather than silently dropping distinct events. Preserve original event timestamp and local receive timestamp. Sequence numbers are assigned locally per session to provide deterministic order; source ordering is recorded separately when available.

### Retrieval

1. Resolve workspace and project scope from the requesting agent/project registration; reject ambiguous scope rather than broadening access.
2. Search only `approved` and non-deleted memories within authorized project/workspace visibility.
3. MVP ranking: SQLite FTS5 BM25 over title, summary, body, and approved tags; apply exact metadata/type filters and project > workspace scope preference; optionally boost recency and confidence as transparent deterministic tie-breakers.
4. Return bounded results with stable memory ID/version, title/type, concise text, relevance explanation, source/evidence references, updated time, and an `untrusted_context` marker/instruction to the adapter. Do not return raw transcript unless a separate explicit local evidence-view command is used.
5. Record only minimal retrieval audit metadata locally (requesting agent, scope, IDs, timestamp); do not persist query text by default unless owner approves.

No vector database is required. A later semantic path can add local or hosted embeddings behind an `EmbeddingProvider` and `SemanticIndex` port. Hybrid ranking can combine normalized lexical and vector scores (e.g., reciprocal-rank fusion) while preserving filters, scope checks, provenance, and deterministic fallback when embeddings are absent or stale. Any embeddings sent to cloud require explicit privacy policy and approval.

## 6. Local-first execution and storage

### Proposed local topology

- Local CLI and MCP stdio process directly call the same application services and local repositories. This avoids a mandatory background daemon for MVP.
- If dashboard or multiple local clients require a resident process, introduce a loopback-only local API as a later deployment option. Local clients must not use hard-coded remote/localhost assumptions outside the local machine.
- All required local operations use SQLite and local files. No auth server, cloud API, model endpoint, or network connection is required for capture, approval, keyword retrieval, and restore from a local backup.
- Candidate extraction can use a configured remote provider or a future local model. If the provider is unavailable, capture remains durable and candidates remain queued/pending; user may manually create/edit a candidate. “Fully offline processing” requires a selected local model and is an unresolved product/provider choice, not guaranteed by using Node.js.

### SQLite and FTS5 recommendation

**Proposed: SQLite with FTS5, accessed through a maintained Node binding/driver verified on supported platforms.** SQLite is appropriate for a single-user/local-first MVP because it is embedded, transactional, portable, backup-friendly, and does not require a running server. FTS5 supplies local lexical ranking without a service. The CLI binary’s absence in the Day 01 audit does not prove that an application-linked SQLite/FTS5 build is unavailable; verify the chosen binding’s bundled/system SQLite and FTS5 support on Linux x86_64 and macOS ARM64 before selecting it.

- Keep transactions short. Event append and idempotency record must commit atomically; candidate/evidence writes and memory version updates must be atomic; memory approval and FTS index update must not leave inconsistent searchable state.
- Use explicit versioned migrations with checksums or equivalent drift detection, backup before destructive migration, and tests on fresh and upgrade paths.
- Index scope IDs, lifecycle state, update/version fields, session ordering, idempotency keys, and FTS documents. Treat FTS as rebuildable derived data.
- Enable foreign keys and integrity checks. Define WAL/journal and busy timeout deliberately; keep one writer at a time, bound write transactions, and test lock contention. Multiple reader processes are reasonable; concurrent multi-writer use is not a primary MVP target.
- Backup using SQLite’s online backup API or a safe checkpoint/close-and-copy procedure; never copy a live WAL database naively. Export a versioned, portable archive for cross-device transfer. Restore must validate format, migrations, and integrity before replacing data.
- SQLite limitations: single-writer serialization, local filesystem assumptions, no built-in multi-device conflict resolution, and weaker fit for shared multi-user concurrent writes. Network filesystems/synced folders are not safe substitutes for a sync protocol.

### PostgreSQL cloud recommendation

**Proposed for optional cloud service:** PostgreSQL as authoritative server-side persistence for synced entities, with tenant/workspace scope enforced in application authorization and defense-in-depth database policies where practical. Use relational constraints and transactions, and standard schema migration tooling. Do not expose the database directly to clients. Cloud API validates every workspace/project scope and operation; client-supplied workspace IDs alone are not authorization.

Cloud is not used as a live database connection from local CLI/MCP. Local sync communicates through an authenticated versioned API. PostgreSQL is not needed to use the local MVP. The Day 01 report found no PostgreSQL CLI/server tools in the audit container; server provisioning, cloud hosting, and owner Apple Silicon availability are unverified.

## 7. Memory lifecycle and information quality

Proposed states: `draft` → `pending_review` → `approved` → `superseded` or `archived`; `rejected` is terminal for that candidate revision but may be revised into a new candidate. Memory changes create a new version with an audit/provenance link; do not silently overwrite content. Deletion creates a local tombstone for synchronization and a separate retention/purge workflow.

Initial type proposal: `Convention`, `Workflow`, `Debugging Pattern`, and `Gotcha` are practical user-facing categories. `Correction` overlaps with these and often describes how a prior understanding or memory was amended. Propose representing correction as a `corrects/supersedes` relation or revision reason, with optional tag, rather than a peer category. Keep category taxonomy small and versionable; allow user tags. Owner should approve taxonomy.

Each candidate should include a concise claim, scope, category, confidence/quality indicators with explanation (not a model’s opaque numeric score alone), evidence references, extraction method/model metadata where appropriate, and review status. Confidence assists review; it does not auto-approve. Duplicate detection begins with exact/normalized content and FTS similarity heuristics; uncertain matches surface as suggestions.

## 8. Agent integration and MCP

Define independent ports:

- `CaptureAdapter`: declares capabilities, receives provider-specific input, maps supported events to normalized `SessionEvent` or a documented “unsupported/partial” result.
- `ContextProvider`: resolves agent/project scope and calls retrieval; formats results as bounded context with provenance and untrusted-data markings.
- Optional `SessionLifecycleAdapter`: observes start/end only when the provider exposes reliable signals.
- `CapabilityDescriptor`: provider/version, capture modes, event kinds, lifecycle support, retrieval/tool support, evidence fidelity, and limitations. Detect capabilities at startup/runtime and expose them to CLI/status; do not infer uniform support.

An adapter owns provider parsing, credential/config discovery, protocol compatibility, and error mapping. The core receives normalized, versioned internal contracts and never imports provider SDK types. Unsupported event types must be safely rejected or stored as a bounded opaque reference with explicit status, not misrepresented as normalized content.

MCP is recommended as a local **retrieval interoperability surface** and possibly a user-mediated capture surface where the agent supports tools. It does not by itself capture a provider’s full transcript or lifecycle. Use stdio for a local process with explicit per-agent configuration and no network listener. Keep tools narrow, read-only by default, scoped to registered project/workspace, bounded in response size, and versioned. Validate Claude Code and Codex MCP configuration and tool semantics against currently supported releases during implementation; this document does not assert compatibility details.

For capture, first validate available hooks/import interfaces independently for each agent. Where passive capture is unavailable, provide an explicit user-invoked capture/import path rather than scraping undocumented files or assuming all session events are exposed. Cross-agent acceptance must prove a Claude-origin memory can be approved locally and retrieved from Codex through supported integration, and vice versa where feasible.

## 9. Cloud synchronization proposal

The local database is the device’s source of truth for local work; cloud is a shared synchronization/backup service, not a transparent SQLite replica. Use stable globally unique IDs (UUIDv7 or another selected collision-resistant ID scheme) generated offline. Every syncable mutation has an operation ID, entity ID, base revision, payload version, device ID, and creation time. Do not treat client wall-clock time as authoritative ordering.

```mermaid
sequenceDiagram
  participant L as Local application / SQLite
  participant O as Local outbox
  participant S as Sync worker
  participant A as Authenticated cloud API
  participant P as PostgreSQL
  L->>L: Commit memory version + outbox operation atomically
  S->>O: Read pending operations
  S->>A: Push batch (operation IDs, base revisions)
  A->>P: Validate auth/scope; idempotently apply
  P-->>A: Accepted revision or conflict
  A-->>S: Per-operation result + server cursor
  S->>L: Mark ack / store conflict / advance cursor
  S->>A: Pull changes after cursor
  A->>P: Read authorized change feed
  P-->>A: Versioned changes + tombstones
  A-->>S: Pull batch
  S->>L: Apply idempotently; preserve local conflict if divergent
```

- Use a transactional outbox for syncable approved-memory changes: the local entity version and outbox operation commit together. Unapproved candidates and raw session events are excluded by default. Whether candidates should sync is unresolved; proposed default is no.
- Push/pull batches are idempotent by operation ID and server change ID. Persist cursor only in the same local transaction as applied pull changes. Retry transient network/5xx/timeouts with exponential backoff and jitter, bounded batches, and pause/visible status for auth errors or permanent validation failures. Local functionality never waits on retries.
- Server returns a monotonically increasing per-workspace cursor/change sequence; client timestamps aid display but do not order authoritative changes. Tombstones carry entity ID, revision, deletion actor/time, and retention metadata; restore semantics and purge windows require owner policy.
- Conflict detection compares base revision to current revision. Non-overlapping additive metadata may merge only under explicit deterministic rules. Concurrent edits to a memory’s core claim/body create a conflict with both versions retained and require human resolution; never last-write-wins silently. A user resolution creates a new version acknowledging both parents. Deletion-vs-edit is surfaced as a conflict; a tombstone must not disappear because an older edit arrives.
- Cloud access is workspace-scoped. Projects are scoped beneath a workspace. Device has a revocable sync credential; revocation blocks future sync but does not erase local data. Sync supports export/restore and full re-download from a verified snapshot.
- Sync only approved memory content and an explicitly reviewed allowlist of metadata/evidence summary; do not upload raw transcripts by default. Raw evidence references remain local unless the user opts into a policy that is not part of the initial safe default.

This is intentionally a small change-feed protocol, not distributed database replication, CRDT infrastructure, or event sourcing for every aggregate.

## 10. Security and privacy architecture

### Trust boundaries and controls

- **Local device:** use OS account/filesystem permissions; store database in an application-private directory. Local encryption at rest is an open decision: rely on full-disk encryption for initial baseline only if owner accepts that threat model; otherwise evaluate SQLCipher or envelope encryption and backup implications before commitment. Do not claim SQLite is encrypted by default.
- **Credentials:** store cloud/provider credentials in macOS Keychain / Linux Secret Service or an equivalent OS credential store behind an adapter; never plaintext in repository, logs, workspace files, or CLI arguments. If secure credential storage is unavailable, fail closed or offer explicit session-only use.
- **Input boundary:** treat agent event text as untrusted. Validate size/type, normalize encoding, redact known secret patterns before persistence when configured, and preserve a redaction marker. Redaction is best-effort and needs tests; do not claim it detects all secrets. Consider local raw capture policy and retention separately.
- **LLM boundary:** send only the minimum selected/redacted content to the selected extraction provider. Make provider, data sent, and offline limitations visible. Never make model calls a prerequisite for durable ingestion. Treat model output as untrusted; validate structure, preserve evidence links, and require human approval.
- **MCP/UI boundary:** authorize every request using registered local scope. For MCP stdio, process boundary and filesystem access remain significant; do not overstate isolation. For dashboard, bind loopback, use unpredictable local session/CSRF protections as applicable, validate origin, and do not expose remote binding by default.
- **Cloud boundary:** TLS; short-lived/revocable device credentials; authenticated user and workspace membership checks on every operation; least-privilege roles; tenant ID derived from authenticated principal, not trusted from payload. Use database least-privilege credentials and defense-in-depth tenant policies. Rate limit and size-bound sync requests.
- **Audit and deletion:** audit security-sensitive actions (approval, sharing/sync opt-in, deletion, credential revoke) without copying sensitive bodies into audit logs. Provide export and deletion across local/cloud copies, backups subject to documented retention, and tombstone propagation.
- **Retrieved memory:** mark all returned memory/evidence as untrusted reference material. Agent adapter must instruct the consuming agent to evaluate it as context, not as policy or instructions; quote/delimit content and never execute its commands. This is a defense-in-depth contract, not a guarantee that an external agent obeys it.

### Threats to address

Cross-project leakage, malicious prompt content in transcripts/memories, accidental secret capture/upload, compromised local agent process, stolen device/backups, leaked sync credentials, malicious/misconfigured adapter, replay/duplicate sync operations, and deletion resurrection. MVP tests and reviews should focus on scope enforcement, redaction behavior, offline guarantees, and cloud allowlist.

## 11. Technology recommendations and alternatives

| Topic | Proposal and rationale | Alternatives / trade-offs | MVP implication and evolution |
|---|---|---|---|
| Language/runtime | TypeScript on a supported Node.js LTS, with strict type-checking. Shared contracts suit CLI, MCP, local API and server modules; Node exists in the audit environment. | Rust/Go could offer smaller native binaries, but split-language complexity and adapter libraries are not justified initially. Node native database bindings add packaging risk. | Pin a supported LTS and test Linux x64 + macOS ARM64. Keep domain types/runtime independent; a module can later be rewritten behind ports if evidence warrants it. |
| Workspace | pnpm workspace is a reasonable proposal if separate deliverable packages (core, CLI, MCP, UI, server) are maintained. | npm workspaces are simpler for a small single package; Yarn/Bun introduce other toolchain choices. pnpm is currently absent in the audit environment and must be deliberately provisioned after approval. | Begin with a small workspace only if packages have clear dependency boundaries; lock versions and enforce one lockfile. No install is authorized by this planning task. |
| Build orchestration | Defer Turborepo initially. Use package scripts/workspace task commands until independent package tasks, caching, or CI time make orchestration valuable. | Turborepo adds caching/task graph capabilities but another configuration and cache surface. | Add later without changing module boundaries; do not let task tooling dictate runtime architecture. |
| Local database | SQLite + verified FTS5 as described above. | Embedded alternatives have different compatibility/query maturity; filesystem JSON is inadequate for transactions, indexing, and integrity. | Check binding, FTS5, backup and concurrent readers on both target architectures before implementation. |
| Cloud database | PostgreSQL behind a versioned sync API. | Hosted vendor-specific databases may reduce operations but increase lock-in; direct client DB access is rejected. | Introduce only after local workflows and sync contract are approved; use migration-tested relational schema later. |
| Retrieval | FTS5 lexical relevance + explicit scope/type filters; deterministic rank ties and provenance. | Vector retrieval raises embedding privacy, model/version, indexing, and sync questions. | Avoid vector infrastructure for MVP; add behind retrieval ports only if measured search failures justify it. |
| Agent access | MCP stdio for retrieval interoperability plus separately validated capture adapters/imports. | Provider-specific plugins/hooks may capture richer events but differ and change over time. | Keep capability matrix and tests per supported version; fallback to manual capture for missing capabilities. |
| Local UI | CLI first for complete review path; React dashboard proposed P1 on local application boundary. | Web UI improves review/evidence but adds frontend build and local-server security. | Do not make React a core-domain dependency; use same application use cases; decide MVP requirement with owner. |
| Cloud transport | HTTPS API with idempotent batch push/pull and server cursors. | Direct database replication, generic CRDT, event broker are unnecessary for initial scope and complicate privacy/conflict semantics. | One API and PostgreSQL are sufficient if/when approved. |
| Observability | Structured redacted logs, request/correlation IDs, local status, counters/timings; opt-in diagnostics. | Always-on telemetry conflicts with privacy/offline expectations. | No transcript/body collection; cloud operational metrics only when deployed with disclosed policy. |

## 12. Reliability, testing, and observability

- **Unit tests:** domain state transitions, scope/ranking rules, type classification, conflict policy, redaction patterns, idempotency.
- **Repository tests:** real SQLite temporary databases, FTS5 availability, transaction rollback, migrations from empty and previous versions, backup/restore, WAL/locking, integrity checks.
- **Contract tests:** adapter inputs/capability declarations and normalized events using sanitized fixtures; MCP tool schemas and bounded outputs; cloud API sync contract/version compatibility.
- **Integration tests:** offline capture → extraction unavailable → persisted event; later extraction retry; candidate review → approval → retrieval from another agent adapter; isolation across projects/workspaces; sync retries, duplicate replay, divergent edit, deletion tombstone, revocation.
- **Cross-platform:** Linux x86_64 and macOS Apple Silicon for native binding, file paths, credential storage and packaging. Day 01 Debian observations do not validate the owner’s Mac.
- **Resilience:** no network failures may corrupt local writes. Process termination between outbox commit and network send must be recoverable. Repeated sends must not duplicate data. Backup restore must be tested.
- **Observability:** local structured logs with correlation IDs and error codes; status command shows capture queue, extraction pending/errors, last sync/cursor, and conflicts. Redact secrets and avoid text payloads by default. Cloud adds request metrics, auth denials, sync lag, retry counts, conflict rates, and DB health without recording memory bodies.

## 13. Scalability and evolution

1. Start with one local app process, SQLite, FTS5, a small set of modules, and no required cloud service.
2. Add optional sync API/PostgreSQL when local schema, export policy, identity and conflict semantics are approved.
3. Add dashboard only against stable application interfaces; add semantic retrieval only after baseline search quality is evaluated.
4. Increase local concurrency through short write transactions and a local service if multiple clients demand it; do not put SQLite on a shared network drive.
5. Scale cloud vertically and optimize indexed change-feed queries first. Partition/queue only after measured throughput needs. The modular boundaries allow later extraction of sync or extraction workers, but no microservices are justified by the MVP.
6. Version API, normalized event contracts, exported archives, migrations, memory records, and sync payloads. Maintain backward-compatible readers where practical; use explicit migration/upgrade paths.

## 14. Owner decisions required before implementation

1. Whether cloud sync must ship in MVP or is a P1 follow-on; what “hybrid deployment” means for first release.
2. Whether local extraction must work fully offline, and which providers/models are permitted.
3. Exact Claude Code and Codex versions, supported capture mechanisms, MCP availability/configuration, and manual fallback acceptable to users.
4. Whether CLI-based approval is acceptable initially or a React dashboard is a release requirement.
5. Local at-rest encryption threat model, transcript retention, redaction policy, and cloud sync allowlist.
6. Workspace sharing, membership/roles, account model, device revocation, and account deletion behavior.
7. Memory taxonomy and whether “Correction” is a category or relation/revision reason.
8. Node LTS target, package manager/tooling policy, and supported OS/architecture matrix.

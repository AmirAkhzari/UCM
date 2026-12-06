# UCM Architecture Decision Register

**Status:** Proposal register for owner review.  
**Important:** No architectural decision below is marked **APPROVED**. The task confirms product-level direction, but does not explicitly approve the technical implementations proposed here. Do not treat a proposed decision as authorization to implement it.

## Status definitions

- **PROPOSED** — recommendation is sufficiently concrete for review; owner approval is still required.
- **NEEDS CLARIFICATION** — key product/operational input is missing, so the proposed option is conditional.
- **APPROVED** — use only after explicit owner approval is recorded with date/scope. None currently.
- **REJECTED** — use only after owner rejects the proposal. None currently.

## Confirmed product constraints (not technical ADR approvals)

The owner has confirmed: UCM is a platform; hybrid deployment; MVP priority; domain-oriented Modular Monolith direction; local-first, cloud-enhanced behavior; initial Claude Code and OpenAI Codex integrations; future Cursor/OpenCode; and human approval for memories. Core capture, processing subject to selected provider, storage, and retrieval must work locally without internet. Raw transcripts must not upload to cloud by default. Retrieved memories are untrusted context, never system instructions or executable commands. These constraints guide the proposals below but do not approve a specific library, protocol, schema, hosting provider, or release scope.

The Day 01 audit report exists at `docs/development/DAY-01-ENVIRONMENT-AUDIT.md`; it records a minimal repository and Debian x86_64 audit environment. The owner's Apple Silicon Mac is a separate supported-target question.

## Decision register

### ADR-01 — Domain-oriented Modular Monolith

- **Topic:** Application architecture and module boundaries.
- **Proposed decision:** Start with one deployable application organized into Identity/Workspace, Agent Integration, Session Management, Ingestion, Memory Engine, Retrieval, Local Persistence, and optional Synchronization modules. Modules own their domain rules and repositories; cross-module use goes through explicit application interfaces/events. No microservices in MVP.
- **Context:** Product direction confirms modular monolith; repository has no existing code conventions or deployed workload. Early service boundaries would add network, deployment, and consistency complexity before scale needs are known.
- **Alternatives:** Layered single package without domain boundaries; microservices from outset; plugin/service architecture.
- **Consequences:** Clear ownership and test seams with one deployment/transaction environment; discipline is needed to avoid shared-table access and cyclic imports. Later extraction is possible only where a real scaling/trust/release boundary exists.
- **Status:** PROPOSED

### ADR-02 — Local-first execution and source of truth

- **Topic:** Offline behavior and data ownership.
- **Proposed decision:** Local application and local database are sufficient for core capture, processing workflow (provider availability caveat), approval, search, retrieval, and recovery. Cloud sync is a separately scheduled, optional capability that never gates local operations. Local data is not a cached view of cloud state.
- **Context:** Explicit confirmed product constraint. Network availability and remote provider/model access are not guaranteed.
- **Alternatives:** Cloud-primary application with local cache; offline queue only for writes; local-first full operation.
- **Consequences:** More explicit identity, migration, sync, backup, and conflict design. It preserves usability offline and means remote AI extraction cannot be called “offline processing.”
- **Status:** PROPOSED

### ADR-03 — TypeScript and Node.js runtime

- **Topic:** Primary language/runtime.
- **Proposed decision:** Use TypeScript on a supported Node.js LTS for domain/application modules, CLI, MCP adapter, optional local API/UI backend, and future sync client/API. Keep domain logic independent of UI and provider SDKs.
- **Context:** Engineering constraints require TypeScript as proposed primary language and prefer Node LTS. Day 01 observed Node 22.22.3 in Debian x86_64, but no project/tool configuration; owner machine is Apple Silicon.
- **Alternatives:** Go/Rust for a native CLI/core; JavaScript without static checks; separate language per client/server.
- **Consequences:** Shared type contracts and ecosystem reuse; native SQLite binding/package distribution is a portability risk; Node LTS version, compilation, and supported OS matrix need explicit pinning and CI validation.
- **Status:** PROPOSED

### ADR-04 — pnpm workspace and Turborepo

- **Topic:** Package/workspace and task orchestration.
- **Proposed decision:** Prefer a pnpm workspace if distinct deliverable packages (core, CLI/MCP, dashboard, cloud API) warrant it. Defer Turborepo until task graph/caching/CI needs justify it; initially use package scripts/workspace commands. Do not split deployables merely to fill a monorepo.
- **Context:** Modular boundaries do not require separate packages. pnpm is absent in Day 01 audit; no package manifest exists. Tool install/configuration was not authorized in Day 02.
- **Alternatives:** Single npm package; npm workspaces; pnpm plus Turborepo from day one; other package managers.
- **Consequences:** pnpm offers workspace/lockfile discipline but adds a prerequisite and contributor setup; deferring Turbo keeps tooling small but may require later task reorganization.
- **Status:** NEEDS CLARIFICATION

### ADR-05 — Local persistence: SQLite and FTS5

- **Topic:** Local database and lexical search.
- **Proposed decision:** Use SQLite as the local system of record and FTS5 as a rebuildable lexical search index, through a maintained Node binding/driver with verified FTS5 support on Linux x86_64 and macOS Apple Silicon. Use explicit migrations, short transactions, integrity checks, and tested backup/restore.
- **Context:** Local-first, single-user-first usage fits embedded transactional storage; no DB CLI or schema exists in audit. CLI absence does not prove library absence. SQLite is single-writer and unsuitable as a shared network filesystem database.
- **Alternatives:** JSON/filesystem storage; local PostgreSQL server; other embedded relational DB; cloud-only PostgreSQL.
- **Consequences:** No database service required; transaction and FTS capability are local. Native binding availability, WAL/backup behavior, concurrent writers, and architecture builds require validation. Multi-user high-write scale would require a different serving topology.
- **Status:** PROPOSED

### ADR-06 — Optional cloud persistence: PostgreSQL behind API

- **Topic:** Cloud data store and access boundary.
- **Proposed decision:** If cloud sync is approved, use PostgreSQL behind a versioned authenticated HTTPS API. Clients never connect to database directly; authorization derives tenant/workspace scope from authenticated identity and membership.
- **Context:** Hybrid direction requires optional sync/backup/cross-device capability; PostgreSQL is a conventional relational fit for scoped records and transactional change feeds. Cloud remains optional for local core.
- **Alternatives:** Direct client-to-DB; vendor-specific document store; SQLite replication; no cloud in first release.
- **Consequences:** Server operations, migrations, auth, security, backup, and support are needed. Relational constraints and transactions are useful. Provider/hosting and first-release scope are not selected.
- **Status:** NEEDS CLARIFICATION

### ADR-07 — Memory lifecycle and human approval

- **Topic:** Candidate, approval, versions, and categories.
- **Proposed decision:** Extraction creates a candidate, never an active memory. Human explicitly approves; approved content is versioned, evidence-linked, and retrievable. Editing creates a new reviewed version; rejection/archive/delete remain explicit lifecycle states. Start with Convention, Workflow, Debugging Pattern, and Gotcha; represent Correction as a `corrects`/`supersedes` relation or revision reason rather than a peer type.
- **Context:** Human approval is confirmed. Categories were proposed but not confirmed; correction overlaps both a content type and a change/provenance relationship.
- **Alternatives:** Auto-publish high-confidence memories; unversioned mutable record; all five types as flat categories; fully free-form tags only.
- **Consequences:** More review/version metadata but safer trust and conflict handling. Taxonomy requires owner approval; confidence is explanatory assistance, never an approval gate.
- **Status:** PROPOSED

### ADR-08 — Durable event ingestion before extraction

- **Topic:** Session event capture and processing reliability.
- **Proposed decision:** Validate/normalize/redact/deduplicate and atomically persist normalized event plus idempotency key locally before acknowledging capture or scheduling extraction. Use durable local processing work/retries. Event log is append-oriented but the product is not full event sourcing.
- **Context:** Explicit requirement that persistence not depend on successful LLM extraction. Providers can fail or be unavailable.
- **Alternatives:** Synchronous extract-then-save; in-memory queue only; write raw unbounded provider payloads; full event sourcing.
- **Consequences:** Capture survives provider failure and supports replay; local disk and retention are important. Normalization/versioning and sensitive-event policy are needed. Extraction is eventually consistent.
- **Status:** PROPOSED

### ADR-09 — Agent adapter contracts and capability detection

- **Topic:** Provider isolation and integrations.
- **Proposed decision:** Define provider-neutral `CaptureAdapter`, `ContextProvider`, optional session lifecycle capability, and explicit versioned capability descriptor. Keep provider parsing, version checks, source IDs, and protocol details in adapters. Separate capture support from retrieval/tool support; offer explicit manual capture/import fallback.
- **Context:** Claude Code and Codex are initial integrations but do not necessarily expose identical event types or lifecycle signals. MCP is not equivalent to passive transcript capture.
- **Alternatives:** Provider logic inside domain services; assume a common event feed; scrape undocumented local files; one generic adapter without capability reporting.
- **Consequences:** Additional adapter contracts and per-version tests; prevents provider-specific logic from contaminating core. Exact supported versions and capture mechanisms need implementation-time verification.
- **Status:** PROPOSED

### ADR-10 — MCP as local retrieval interoperability surface

- **Topic:** Agent-to-UCM protocol.
- **Proposed decision:** Provide a local MCP stdio adapter for narrow, scoped, bounded retrieval tools once support is validated in Claude Code and Codex. Make retrieval read-only by default and expose explicit user-mediated capture only where safe. MCP is a transport adapter, not a domain boundary or guarantee of transcript access.
- **Context:** Cross-agent reuse needs a portable interface; agent tool support differs by product/version. Local-first favors stdio process integration over mandatory hosted service.
- **Alternatives:** Separate proprietary plugins only; local HTTP service; file export/import only; MCP as a complete session capture mechanism.
- **Consequences:** MCP tool schemas/version/configuration become compatibility surfaces; stdio limits network exposure but still grants local process privileges. Must test actual supported client configuration and scope enforcement.
- **Status:** PROPOSED

### ADR-11 — CLI as baseline workflow; dashboard optional

- **Topic:** User interface.
- **Proposed decision:** Ensure the P0 workflows (project selection, capture status, candidate review/approval, search/retrieval, backup and status) are possible through a CLI. Treat a React dashboard as P1 unless owner confirms it is a release requirement; keep UI behind application use cases.
- **Context:** No existing app or UI. CLI is a small local surface and useful for MCP/agent workflows; evidence review may benefit from a dashboard.
- **Alternatives:** React UI first; both at launch; no user interface beyond agents; local web UI as core service.
- **Consequences:** CLI lowers initial surface but may be less accessible for evidence review; dashboard later adds browser security/build complexity without domain changes if boundaries hold.
- **Status:** NEEDS CLARIFICATION

### ADR-12 — Optional sync protocol and conflict policy

- **Topic:** Local/cloud synchronization.
- **Proposed decision:** Do not replicate SQLite files. Use a versioned API with offline-generated stable IDs, operation IDs, base revisions, a local transactional outbox, idempotent batch push, workspace change cursor/pull, bounded exponential retry, tombstones, and explicit conflict records. Concurrent core-content edits require human resolution; no silent last-write-wins. Sync approved memories only by default; exclude raw transcripts.
- **Context:** Local and cloud writes can diverge while offline. No simple database replication approach safely resolves authorization, privacy, deletion, or concurrent edits.
- **Alternatives:** Last-write-wins; CRDTs; database replication; synchronous cloud writes; manual export-only.
- **Consequences:** Requires version metadata, conflict UX, and operational API. More complexity than local-only but no broker/CRDT is needed. Candidates/evidence sync and tombstone retention need explicit policy.
- **Status:** NEEDS CLARIFICATION

### ADR-13 — Security, privacy, and trust boundaries

- **Topic:** Data protection, authorization, secrets, and retrieved content.
- **Proposed decision:** Local DB in private app directory; use OS credential store for secrets; disclose local-at-rest threat model and decide whether DB-level encryption is required. Redact known secret patterns before persistence where configured. Cloud TLS and per-operation workspace authorization. Positive allowlist for sync; raw transcript excluded by default. Retrieved memories/evidence are delimited, attributed, and marked untrusted; never executed or elevated to instructions.
- **Context:** Sensitive session data and prompt injection risks; product explicitly forbids raw transcript cloud upload by default and treats retrieved memories as untrusted.
- **Alternatives:** Rely on default SQLite encryption (not provided); encrypt only transport; upload all for convenience; trust model output or stored memories.
- **Consequences:** Privacy and scope are designed into adapters and sync protocol; redaction is imperfect and local access still depends on OS security. Encryption method, retention, and sync allowlist require threat-model approval.
- **Status:** NEEDS CLARIFICATION

### ADR-14 — Testing strategy and supported platforms

- **Topic:** Verification approach.
- **Proposed decision:** Test domain invariants, SQLite repositories/migrations/FTS and backup, adapter contracts, MCP schemas, offline capture, extraction failure recovery, cross-agent retrieval, project isolation, sync replay/conflicts/tombstones, and supported OS/architectures. Make Linux x86_64 and macOS Apple Silicon validation explicit if both are supported.
- **Context:** Day 01 environment is not the owner’s Mac. No tests or CI exist. Native SQLite bindings and agent configuration are portability risks.
- **Alternatives:** Unit-only tests; test only on audit environment; rely on manual acceptance; container-only test matrix.
- **Consequences:** More fixtures and CI work, but covers platform and data boundary risks early. Agent integration tests need pinned client versions or clearly labeled contract harnesses.
- **Status:** PROPOSED

### ADR-15 — Observability and diagnostics

- **Topic:** Logs, metrics, status, telemetry.
- **Proposed decision:** Structured local logs and a status surface with correlation IDs, queue state, last sync, conflicts, and error codes. Default logs/telemetry exclude transcripts, memory text, secret values, and query text. Cloud metrics cover sync lag/retries/conflicts and auth/DB errors; diagnostics sharing is opt-in and redacted.
- **Context:** Local-first/offline users need actionable failure information; session content is sensitive.
- **Alternatives:** No diagnostics; full-content tracing; mandatory telemetry SaaS; always-on analytics.
- **Consequences:** User can distinguish pending extraction from failed capture/sync; privacy-preserving diagnostics require careful error design. Retention and opt-in policy need owner review.
- **Status:** PROPOSED

### ADR-16 — Retrieval strategy and semantic evolution

- **Topic:** Local search relevance.
- **Proposed decision:** MVP uses SQLite FTS5 lexical search over approved memory title/claim/body/tags plus strict scope/type filters and deterministic ranking/tie-breakers. Return bounded results with evidence/provenance and untrusted marker. Do not require vector DB. Add embeddings only behind ports if measured evaluation shows a need.
- **Context:** Offline retrieval must work; vector infrastructure introduces model/privacy/index/sync complexity not needed to demonstrate MVP.
- **Alternatives:** SQL `LIKE` only; hosted-only semantic search; local embeddings from day one; dedicated vector database.
- **Consequences:** Strong lexical baseline and low operational cost; paraphrase/semantic recall may be lower. Add semantic ranking later and preserve lexical fallback and scope enforcement.
- **Status:** PROPOSED

### ADR-17 — Cloud release scope and account model

- **Topic:** Whether cloud sync and identity are in the first MVP release.
- **Proposed decision:** Keep local-first P0 independent; implement cloud sync as a sequenced P1 unless the owner defines hybrid as a first-release cloud sync requirement. For cloud, use explicit account linking, workspace membership authorization, and device revocation; no unauthenticated public sync.
- **Context:** Hybrid deployment and cloud-provided sync/backup/cross-device are confirmed, but release timing and account/membership model are not specified. Day 01 environment lacks PostgreSQL/Docker tools, but infrastructure may be external.
- **Alternatives:** Cloud sync P0; local-only first release with cloud later; cloud-hosted-only; user-specific direct backup storage.
- **Consequences:** P1 preserves a testable local product but may not meet owner’s intended hybrid MVP definition. Promoting sync requires approval of privacy, conflict, hosting, support, and deletion policies.
- **Status:** NEEDS CLARIFICATION

## Review record

- **Owner review:** pending.
- **Approval record:** none.
- **Implementation authorization:** not granted by this register. Record explicit approval per ADR ID and scope before implementation; revise status and rationale only after owner direction.

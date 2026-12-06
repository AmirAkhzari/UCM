# UCM MVP Scope — Proposal

**Status:** Proposed scope for owner review. P0/P1/P2 are prioritization recommendations, not approved commitments.  
**Product constraint:** local-first core must remain usable offline; cloud is enhancement, not a dependency. Human approval is required before a memory is active. The MVP must demonstrate cross-agent reuse between Claude Code and OpenAI Codex.

## 1. MVP goals

1. Capture useful knowledge from a supported coding-agent session or explicit user-provided session content, durably and locally.
2. Turn captured content into evidence-linked memory candidates without coupling event persistence to model availability.
3. Let a human review, edit, approve, reject, archive, and delete memories.
4. Retrieve approved memories with workspace/project isolation, keyword search, metadata filters, and provenance while offline.
5. Demonstrate a memory originating in Claude Code being retrieved by Codex, and ideally the reverse, through validated supported integration surfaces.
6. Provide a credible path to optional cloud sync without requiring cloud to capture, approve, store, or search local knowledge.
7. Establish portable formats, tests, security boundaries, and module contracts before adding deployment complexity.

## 2. MVP boundary and priority definitions

- **P0 — Essential:** needed to prove safe local-first knowledge capture, human approval, and cross-agent reuse.
- **P1 — Important:** adds hybrid value/usability but can follow a validated local core; owner must decide whether any P1 item is a release gate for the hybrid MVP.
- **P2 — Later:** intentionally excluded from first implementation unless evidence or owner direction changes.

### P0: Essential (proposed)

- Local profile and at least one workspace/project with explicit selection and isolation.
- Session lifecycle sufficient for supported capture modes, provenance, normalized events, ordering, validation, redaction hooks, deduplication, and durable local event persistence.
- Durable local processing queue so provider failure/offline periods do not lose events; manual candidate creation remains available.
- Memory candidate generation via a selected provider port; provider choice and fully-offline processing remain owner decisions. Candidate extraction failure is visible/retryable.
- Candidate review with evidence excerpts/references, edit, explicit approve, reject, and lifecycle/version history.
- Local SQLite storage with verified FTS5 build, migrations, transaction/integrity tests, and documented backup/export/restore path.
- Offline keyword retrieval and metadata filters restricted to approved, active, authorized memories; return evidence/provenance and untrusted-context marker.
- A CLI for complete local workflows and operations/status. It is the minimum user interface recommendation, not an approved product UI decision.
- MCP stdio retrieval surface, or another owner-approved interoperable tool surface, for both initial agent integrations where supported. Validate Claude Code and Codex against pinned/declared versions and document capability limitations.
- Adapter capability detection and provider-independent normalized event contracts; capture and retrieval capabilities reported independently.
- End-to-end cross-agent scenario: generate/approve memory through one agent’s capture path; a different agent retrieves it from the same local UCM store without sharing proprietary formats.
- Core operation in airplane/offline mode: capture/import, manual candidate/review, local storage, approval, keyword retrieval, and backup restore do not require network.
- Security basics: scoped access, redaction configuration, no raw transcript cloud upload, secrets excluded from logs, retrieved content treated as untrusted data.
- Tests for domain invariants, persistence, offline behavior, adapter contracts, cross-agent retrieval, and scope isolation.

**Cross-agent constraint:** MCP can expose retrieval tools but does not prove that an agent exposes its full session transcript. The Claude and Codex capture pathways must be separately validated. If passive capture is not available/reliable for one agent, P0 may use an explicit supported user-invoked capture/import flow, provided the same cross-agent reuse journey remains demonstrated and the limitation is disclosed.

### P1: Important (proposed; release-gate question)

- Optional authenticated cloud account/workspace linking.
- PostgreSQL-backed sync API for approved-memory synchronization, backup, device registration/revocation, cursor-based pull, idempotent retries, tombstones, and visible conflicts.
- Sync conflict review/resolution with version history; no silent last-write-wins on core memory content.
- Optional local React dashboard for evidence-rich candidate review and memory management, using the same application services as CLI/MCP.
- Cross-device restore/sync and cloud data export/deletion workflows.
- Basic workspace membership if multi-user collaboration is confirmed in scope.
- Opt-in local extraction with a supported local model if fully-offline processing is required; model installation/distribution is out of baseline scope until selected.
- Diagnostics/status UI for capture queue, extraction status, sync lag, and conflicts.

**Owner decision required:** the confirmed deployment direction is hybrid, but the release scope does not state whether cloud sync is required for the first MVP. This proposal puts robust local core at P0 and cloud sync at P1. If hybrid means cloud backup/sync is a release acceptance requirement, promote the required P1 sync slice to P0 after approving identity, privacy, sync and operational policies.

### P2: Later / explicitly out of initial MVP

- Cursor and OpenCode integrations.
- Mandatory vector database or hosted embeddings; advanced semantic/hybrid retrieval.
- Automatic memory approval, autonomous execution of memories, agent-directed shell/tool commands, or policy/system-prompt injection.
- Microservices, message broker, Kubernetes, multi-region cloud, generic CRDT/event sourcing infrastructure.
- Shared network-drive SQLite use or transparent live database file replication.
- Arbitrary plugin marketplace, third-party adapter SDK guarantees, public API, billing, organization SSO/SCIM, fine-grained RBAC beyond approved collaboration requirements.
- Continuous full-transcript cloud backup; raw transcripts remain local by default.
- Automated dedupe merges, graph reasoning, broad personalization, memory scoring without reviewable rationale.
- Cross-user public memory sharing and public content discovery.

## 3. User stories

### Capture and durable ingestion

- As a developer, I can register/select a project and a supported agent so captured content has explicit project and agent provenance.
- As a developer, I can capture supported session events or explicitly import/submission content without requiring cloud connectivity.
- As a developer, I receive acknowledgement only when the event is durably stored locally; if extraction is unavailable, I can see that processing is pending and retry it later.
- As a user, I can inspect capture mode, unsupported event types, and redaction status instead of assuming a provider exposed a complete transcript.

### Candidate review and memory lifecycle

- As a developer, I can inspect a proposed memory with category, scope, confidence rationale, and linked evidence before it becomes retrievable.
- As a developer, I can edit, approve, reject, archive, or delete it; approval is an explicit human action.
- As a developer, I can trace a retrieved memory back to source evidence and see when it was created/updated.
- As a developer, I can update an approved memory without erasing its previous version or silently losing a conflicting cloud edit.

### Cross-agent retrieval

- As a developer using Codex, I can retrieve an approved memory that was captured during a Claude Code session without manually translating agent-specific formats.
- As a developer using Claude Code, I can retrieve an approved memory captured through Codex’s supported capture path.
- As a developer, I can restrict results to the current project or intentionally broaden to the workspace; UCM never broadens scope implicitly.
- As an agent, I receive bounded, provenance-carrying reference material marked as untrusted context, not executable instructions.

### Hybrid and recovery

- As a user, I can continue local capture, approval, search and retrieval when internet or cloud service is unavailable.
- As a user on an opted-in cloud workspace, I can sync approved memories, see pending/failed operations, retry after reconnection, and resolve conflicting edits.
- As a user, I can export and restore a validated local archive and understand what data is or is not included in cloud sync.

## 4. Critical user journeys

### Journey A — Claude-origin learning, Codex retrieval (P0)

1. User registers workspace/project and Claude adapter.
2. Claude integration captures an available event/session excerpt, or user explicitly submits the supported capture chunk.
3. UCM validates, redacts according to policy, deduplicates and commits the event locally.
4. Candidate extraction runs locally or through an explicitly selected provider. If provider is offline, event remains durable and processing is pending.
5. UCM creates candidate with evidence references and a reviewable claim/category/scope.
6. User edits if needed and explicitly approves.
7. Later, Codex connects through a supported local MCP/retrieval surface, capability/scope is resolved, and it requests context for the same project.
8. UCM searches approved local memories, returns bounded relevant text with provenance and untrusted-context marking.
9. User can inspect evidence and report stale/incorrect memory.

Acceptance does not assume MCP itself captured the original Claude session. Capture and retrieval each require their own integration test.

### Journey B — Offline operation

1. Disconnect network/provider access.
2. Capture/import events and verify local durable acknowledgement.
3. Create/edit/review/approve a memory manually or process with a selected local model if one has been approved and configured.
4. Search and retrieve locally through CLI and supported local agent tool surface.
5. Restart UCM and verify persistence; restore an exported archive into a clean local profile and verify content/provenance/integrity.

### Journey C — Optional sync and conflict (P1)

1. User explicitly links workspace and device to cloud and reviews sync inclusion policy.
2. Approved-memory version plus outbox operation commits atomically to local SQLite.
3. Worker pushes idempotently; cloud authenticates user/workspace and reports accepted revision or conflict.
4. Worker persists acknowledgement/cursor and pulls authorized changes.
5. Network loss pauses sync while local work continues; reconnect retries without duplicate writes.
6. Concurrent core-content edits create a visible conflict, retain both versions, and require user resolution.
7. Deletion propagates a tombstone; stale changes cannot resurrect content.

## 5. Functional requirements

| ID | Priority | Requirement / acceptance summary |
|---|---|---|
| FR-01 | P0 | User can create/select a local workspace and register projects; session/project/workspace associations are consistent. |
| FR-02 | P0 | Agent integration exposes capability descriptor for capture, lifecycle, retrieval and event kinds; unsupported capabilities are visible. |
| FR-03 | P0 | Incoming events are normalized, size/type validated, redacted under configured rules, deduplicated idempotently, ordered and durably persisted locally before extraction. |
| FR-04 | P0 | Extraction work is durable/retryable and isolated from event persistence; provider outage cannot discard accepted events. |
| FR-05 | P0 | Candidate contains claim/body, category, scope, reviewable confidence rationale and evidence references; no automatic approval. |
| FR-06 | P0 | User can inspect/edit/approve/reject candidate; approved content is versioned and indexed atomically for local retrieval. |
| FR-07 | P0 | Retrieval is offline-capable, keyword-based, filterable, project/workspace scoped, approved-only by default, bounded, and provenance-carrying. |
| FR-08 | P0 | Claude-origin memory can be retrieved by Codex (and reverse where validated) without agent-specific core logic. |
| FR-09 | P0 | Retrieval response marks memory/evidence as untrusted reference context; no action is automatically executed. |
| FR-10 | P0 | Local backup/export and restore preserve supported data and validate archive/version/integrity. |
| FR-11 | P0 | No raw transcript is uploaded by default; local core functions without network and cloud outage does not block user operations. |
| FR-12 | P1 | Opt-in authenticated cloud sync handles approved content, idempotency, cursors, retries, conflict records, tombstones, revocation, export/delete. |
| FR-13 | P1 | Local dashboard exposes candidate/evidence review, memory browsing and sync state through application boundaries. |
| FR-14 | P2 | Semantic/hybrid search, embeddings, additional agents and collaboration beyond approved minimum. |

## 6. Non-functional requirements (proposed acceptance targets)

These are measurable recommendations for owner review, not observed performance guarantees. Exact numeric targets should be confirmed after baseline workloads are known.

- **Offline availability:** all P0 local journeys succeed with network disabled; no online auth prerequisite for local workspace use.
- **Durability:** a successful capture response means its normalized event and dedupe key are committed to local storage. Crash/restart tests cover boundaries before/after extraction and sync.
- **Privacy:** transcript contents, secrets, query text and memory bodies are absent from default logs/telemetry. Sync is positive-allowlist only; raw transcript never uploads by default.
- **Isolation:** automated tests prove no cross-project/workspace results or evidence leakage, including MCP requests with forged IDs.
- **Correctness:** migrations work on fresh and supported-upgrade DBs; database integrity and FTS index rebuild are verifiable; restore is tested.
- **Portability:** supported releases tested on at least macOS Apple Silicon and Linux x86_64 before claiming support; no assumption that Day 01 Debian environment equals owner machine.
- **Responsiveness:** local keyword lookup against an agreed representative dataset should meet an owner-approved interactive latency budget; measure instead of making unsupported scale claims. Limit result count and payload size.
- **Maintainability:** domain packages have no dependency on UI, agent SDKs, database bindings, or cloud APIs; adapter and application contracts are tested.
- **Security:** credentials use OS credential storage where available; local data protection threat model is disclosed; cloud operations authenticate and authorize each scoped action.
- **Recoverability:** local export/restore and cloud re-sync behavior have documented and tested procedures before release.

## 7. Explicitly excluded capabilities

- Guaranteed full passive transcript capture for every provider/version.
- Cloud-only operation or making authentication/network mandatory for local features.
- Raw transcript cloud sync by default.
- Automatic trust or execution of retrieved instructions, scripts, or tool commands.
- Auto-approval or model-only policy decisions.
- Strong protection against a compromised local OS/user account unless encryption/key-management scope is approved.
- Fully offline LLM processing until a local model/provider and distribution/resource policy are selected.
- Multi-user collaborative editing, enterprise RBAC, public sharing, and cross-organization data discovery unless promoted by owner.
- Vector database, mandatory embeddings, microservices, event broker, Kubernetes, and multi-region deployment.
- Production cloud operational guarantees/SLAs before cloud hosting and support model are defined.

## 8. Definition of Done

A P0 capability is done only when:

1. Its behavior and failure modes are documented, and user-visible status is clear.
2. Unit and relevant integration/contract tests pass on supported environments.
3. Data scope and authorization are tested, including negative cases.
4. Event durability is proven independently of LLM/provider availability.
5. Human approval and memory version/evidence provenance are demonstrable.
6. Cross-agent Claude↔Codex retrieval is exercised end-to-end using real supported integration surfaces or clearly declared test harnesses plus a validated manual path. A fake adapter-only test is not sufficient proof of product integration.
7. Offline core workflows pass with network disconnected.
8. Logs, outputs and fixtures are reviewed for secrets and transcript leakage.
9. Migration, backup/export and restore behavior are tested where data is involved.
10. Supported OS/architecture constraints and agent version limitations are stated.
11. No unreviewed architecture decision is represented as owner-approved.

A P1 cloud-sync feature is additionally done only after idempotent retry, revision conflict, tombstone/no-resurrection, credential revocation, workspace isolation, export/delete, and network-outage scenarios pass.

## 9. Open scope decisions for the owner

1. Does “hybrid” require cloud sync/backup in the first MVP release? This proposal places it at P1; confirm or promote the required subset.
2. Is CLI-based human review sufficient for P0, or is a local React dashboard release-critical?
3. Which Claude Code/Codex versions and capture/retrieval integration mechanisms are supported? Is explicit manual capture acceptable when passive capture is not available?
4. Is candidate generation required fully offline, or may it use an explicitly configured external provider while durable local capture/search stay offline?
5. Are workspace memberships/collaboration required in the first release, or is one local user with future cloud linking sufficient?
6. Which content/evidence metadata may sync, and what redaction/retention/deletion guarantees are required?
7. What target dataset and interactive search latency budget should define local performance acceptance?

# UCM Domain Model — Proposal

**Status:** Proposed domain model for owner review; not an approved schema.  
**Purpose:** Define ownership, identity, lifecycle, and invariants before implementation. This is conceptual documentation, not a database schema or migration.

## 1. Decision provenance

### Confirmed product facts

UCM is a hybrid, local-first memory platform; Claude Code and OpenAI Codex are the first planned integrations; human approval is required before memory use; raw session transcripts are not uploaded by default; and retrieved memories are untrusted context. The Day 01 audit report exists at `docs/development/DAY-01-ENVIRONMENT-AUDIT.md`. The five architecture/planning documents were absent at the start of this task.

### Proposals

The entities and relationships below are recommendations. Identifiers, retention, membership roles, account requirements, taxonomy, and sync scope require owner approval before they become implementation contracts.

## 2. Identity and ownership model

### Identity layers

- **User:** human principal. A local-only installation may create an offline local profile ID without cloud authentication. A cloud user ID is issued/managed by the cloud identity system; mapping a local profile to a cloud user must be an explicit linking flow.
- **Workspace:** top-level ownership and collaboration boundary. A workspace has one owner and may have members if collaboration is enabled. Local MVP can have a personal workspace without online sign-in. Cloud APIs derive accessible workspace IDs from authenticated membership, never from an untrusted request body.
- **Project:** belongs to exactly one workspace. A project is the normal narrow scope for session capture and retrieval. Project membership/authorization inherits from workspace in the initial model unless the owner requires more granular sharing.
- **Agent installation:** a local registration of a particular agent product/instance/configuration, scoped to a user/workspace and optionally a project. It is not the human identity and must not be treated as a trusted authorization principal by itself.
- **Device:** an installation participating in cloud sync. It has a device ID and revocable credential. It is distinct from an agent installation; one device may host Claude Code and Codex integrations.
- **Session:** belongs to one project and workspace, and references the initiating user/profile and agent installation when known. It is not owned by the agent vendor.
- **Session event:** belongs to one session, with immutable provenance, local sequence, and idempotency/source identity when available.
- **Memory candidate / memory:** belongs to a workspace and has an explicit scope: project-scoped or workspace-scoped. Project-scoped memories point to one project. Workspace-scoped memories are intentionally available to all authorized projects in that workspace. Project scope is never inferred from a matching text query.
- **Evidence reference:** connects a candidate or memory version to session event ranges or user-supplied sources. It records provenance, not a duplicate raw transcript by default.

### Identifiers

**Proposal:** use opaque globally unique IDs generated offline (UUIDv7 or an alternative selected after platform/library review). IDs must not encode usernames, project paths, secrets, or other PII. Keep separate IDs for entity identity and operation/idempotency identity. Use local integer sequence only for deterministic event order within a session, not as a globally synchronized identifier. A server cursor/revision is distinct from client timestamps.

### Ownership rules

1. Workspace owns projects, workspace members, and workspace-level policy.
2. Project references exactly one workspace; all project-owned sessions and memories must match that workspace. Enforce this invariant in domain/application checks and persistence constraints.
3. Session references one project and one workspace; its events cannot be moved to another project silently. Moving projects, if supported, is an explicit audited operation with evidence and access implications.
4. Agent installations are configured integrations, not data owners. Agent-origin identifiers are provenance only.
5. Candidate and approved memory are workspace-owned and have declared visibility (`project` or `workspace`). Evidence may originate in a project session, but a workspace-scoped memory must not expose inaccessible evidence from another project. Evidence visibility must be checked independently from memory visibility.
6. Local profile/workspace ownership is meaningful offline. Cloud identity association and membership do not rewrite local IDs or make cloud mandatory.
7. Deleting a project/workspace must have an explicit retention/export/sync policy. Deletion creates tombstones for sync; physical purge follows the approved retention policy.

## 3. Core entities

| Entity | Purpose and key attributes (conceptual) | Owner / invariants |
|---|---|---|
| `UserProfile` | Local profile ID, optional linked cloud user ID, display name, created/updated time | Local identity store; no credentials or tokens in profile record. |
| `Workspace` | ID, name, owner user ID, local/cloud mode, version, created/updated time, deletion state | Root boundary; exactly one owner. Membership extension is optional. |
| `WorkspaceMembership` | Workspace ID, user ID, role, status, version | Cloud collaboration authorization. Role set requires owner approval; local personal workspace may not need membership rows. |
| `Project` | ID, workspace ID, name, canonical display path/URI, optional repository/provider metadata, active/deleted state, version | Exactly one workspace. Paths can reveal sensitive information; local by default and excluded from cloud unless explicitly allowed. |
| `Device` | ID, local profile ID, optional cloud association, credential reference, revoked state, last sync metadata | Credential secret held in OS credential store, not in the domain record. |
| `AgentInstallation` | ID, workspace ID, optional project ID, agent kind, adapter/version, configuration reference, capability snapshot | One installation may serve a project or workspace; configuration contains no raw secret. Capability is detected and time/version stamped. |
| `Session` | ID, workspace ID, project ID, initiating user, agent installation ID, source session ID (optional), lifecycle state, started/ended timestamps, provenance metadata | Project and workspace must agree. Source IDs are namespaced by agent and installation; not globally trusted. |
| `SessionEvent` | ID, session ID, local sequence, source event key, event kind, normalized payload, original/received timestamps, redaction state, content hash, capture status | Append-only after durable capture except retention/purge. Unique idempotency key within its source scope. Raw body local only by default. |
| `ProcessingJob` | ID, session/event range, task type, status, attempts, next retry, provider metadata, error code | Local durable retry record. Contains references, not duplicate transcript content. Never gates event durability. |
| `MemoryCandidate` | ID, workspace/scope/project, proposed title/claim/body, category, confidence/quality explanation, status, generator metadata, created time | Human review required. A candidate is not returned by default retrieval. Can be edited/rejected without altering source events. |
| `Memory` | Stable logical memory ID, workspace/scope/project, current version ID, lifecycle state, created/updated time | Approved knowledge identity; content changes create versions. Only approved/non-deleted content is eligible for normal retrieval. |
| `MemoryVersion` | Version ID, memory ID, revision number, title/claim/body, category, tags, author/action, parent/base revision, approval metadata, content hash | Immutable after approval in the proposed model. Conflict resolution creates a new version referencing both conflicting parents. |
| `EvidenceReference` | ID, candidate/version ID, source session/event IDs or bounded event range, quote/span locator, source type, confidence, visibility, local-only marker | Access checked against source project as well as memory scope. Avoid storing duplicated raw text unless explicitly approved. |
| `MemoryRelation` | From memory/version, relation (`corrects`, `supersedes`, `related_to`, `duplicate_of`), target, rationale | Explicit links preserve correction history and distinguish relations from category. |
| `SyncOperation` | Operation ID, entity/version ID, operation type, base revision, payload version, local device ID, status/attempt count | Local transactional outbox item. Payload is limited by sync allowlist; raw events excluded. |
| `RemoteChange` / cursor | Workspace-scoped server change sequence and cursor | Server ordering for pull; client timestamps are not authoritative. Local copy of cursor advances atomically with pulled changes. |
| `Tombstone` | Entity ID/type, workspace, deletion revision, actor/time, retention state | Prevents deleted entity resurrection during delayed/replayed sync. Purging only after retention and device policy. |
| `RetrievalAudit` (optional) | Requesting agent, scope, result IDs/versions, timestamp, outcome | Proposed metadata-only audit; query/body omitted by default due privacy. Retention needs owner approval. |

## 4. Aggregate boundaries and transaction ownership

Aggregates are proposed consistency boundaries; they do not imply one table per entity or a specific ORM.

### Workspace aggregate

Owns workspace lifecycle and workspace policy. Projects and membership are separately addressed entities but must satisfy workspace invariants. Workspace deletion and membership changes are privileged operations. Avoid loading all project/session data into the aggregate.

### Project aggregate

Owns project registration and active/deleted state. Sessions and memories reference its ID; they are not embedded in the project aggregate. Application checks must ensure workspace consistency and scope.

### Agent installation aggregate

Owns adapter registration, version and capability snapshot. Runtime provider credentials remain in a secure credential adapter. Agent capabilities are descriptive, not authorization grants.

### Session aggregate

Owns session lifecycle and ordering boundary. Session start/close is serialized; event appends allocate a local monotonic sequence and idempotency key. Append events in short batches. Events are immutable once acknowledged, except governed redaction/purge operations. Session closure does not require successful extraction.

### Memory aggregate

A stable `Memory` root owns current state and version relationship. Candidate is a separate review object until approval creates or updates a Memory. Approval, version creation, evidence association, scope, and FTS document update are atomic from the user’s perspective. Concurrent cloud edits are detected by base revision and represented as conflicts; the memory is not silently last-write-wins.

### Sync operation aggregate / outbox row

Operation is durable delivery state, not the canonical domain object. Commit a syncable memory version and its outbox row in one local transaction. Acknowledgement and cursor advancement are recorded without mutating historical memory content.

## 5. Entity relationship diagram

This is a conceptual ER diagram. It omits authentication-provider internals, local file storage, indexes, and optional associations. Cardinality/fields require owner review before schema design.

```mermaid
erDiagram
  USER_PROFILE ||--o{ WORKSPACE : owns_or_uses
  WORKSPACE ||--o{ WORKSPACE_MEMBERSHIP : has
  USER_PROFILE ||--o{ WORKSPACE_MEMBERSHIP : joins
  WORKSPACE ||--o{ PROJECT : contains
  USER_PROFILE ||--o{ DEVICE : operates
  WORKSPACE ||--o{ AGENT_INSTALLATION : configures
  PROJECT o|--o{ AGENT_INSTALLATION : scopes
  USER_PROFILE ||--o{ SESSION : initiates
  WORKSPACE ||--o{ SESSION : owns
  PROJECT ||--o{ SESSION : groups
  AGENT_INSTALLATION o|--o{ SESSION : originates
  SESSION ||--o{ SESSION_EVENT : records
  SESSION_EVENT ||--o{ PROCESSING_JOB : queues
  WORKSPACE ||--o{ MEMORY_CANDIDATE : owns
  PROJECT o|--o{ MEMORY_CANDIDATE : scopes
  MEMORY_CANDIDATE ||--o{ EVIDENCE_REFERENCE : cites
  WORKSPACE ||--o{ MEMORY : owns
  PROJECT o|--o{ MEMORY : scopes
  MEMORY ||--|{ MEMORY_VERSION : versions
  MEMORY_VERSION ||--o{ EVIDENCE_REFERENCE : supported_by
  SESSION_EVENT o|--o{ EVIDENCE_REFERENCE : source_for
  MEMORY_VERSION ||--o{ MEMORY_RELATION : relates_from
  MEMORY_VERSION ||--o{ SYNC_OPERATION : enqueued_as
  WORKSPACE ||--o{ REMOTE_CHANGE : sequences
  WORKSPACE ||--o{ TOMBSTONE : retains
  DEVICE ||--o{ SYNC_OPERATION : submits
```

**Relationship note:** `EVIDENCE_REFERENCE` can point to session-event spans or an external/user source; the diagram’s optional event relationship is not exhaustive. A project-scoped memory requires a project ID; a workspace-scoped memory has none. This is a semantic constraint, not represented by ER cardinality alone.

## 6. Domain events

Proposed domain events communicate committed facts between modules. They are not a mandate for full event sourcing. The current entity state remains queryable from repositories; events can be used in-process and persisted only where needed for retries/audit.

| Event | Producer | Consumers / purpose |
|---|---|---|
| `WorkspaceCreated`, `WorkspaceLinkedToCloud`, `WorkspaceDeleted` | Identity & Workspace | Scope setup, sync policy, deletion/tombstone workflow. |
| `ProjectRegistered`, `ProjectScopeChanged`, `ProjectDeleted` | Identity & Workspace | Session validation, local indexing and deletion policy. |
| `AgentInstallationRegistered`, `AgentCapabilitiesDetected` | Agent Integration | Status UX, adapter routing, compatibility diagnostics. |
| `SessionStarted`, `SessionClosed` | Session Management | Capture lifecycle and extraction boundary; closure is not required for event durability. |
| `SessionEventAccepted` | Ingestion | Schedule candidate-generation work after local durable commit. Event carries IDs and safe metadata, not a full transcript on generic event bus. |
| `SessionEventRejected` / `DuplicateEventIgnored` | Ingestion | Operational status and debugging; avoid sensitive payloads. |
| `ExtractionRequested`, `ExtractionDeferred`, `ExtractionFailed`, `CandidateGenerated` | Ingestion / Memory Engine | Durable local processing retries and user review queue. |
| `CandidateEdited`, `CandidateApproved`, `CandidateRejected` | Memory Engine | Approval audit, FTS/index update, optional approved-memory sync outbox. |
| `MemoryVersionCreated`, `MemorySuperseded`, `MemoryArchived`, `MemoryDeleted` | Memory Engine | Retrieval index, sync outbox, lifecycle and tombstone policy. |
| `MemoryConflictDetected`, `MemoryConflictResolved` | Synchronization / Memory Engine | Surface divergent revisions and record human resolution. |
| `SyncOperationAcknowledged`, `SyncOperationRetryScheduled`, `SyncAuthenticationRequired` | Synchronization | UI/CLI sync status; never blocks local operations. |
| `MemoryRetrieved` (optional) | Retrieval | Metadata-only audit/quality metrics if enabled; no query text by default. |

Events should have stable IDs, schema versions, correlation/causation IDs where useful, and timestamps with explicit source. Avoid logging bodies or secrets in event envelopes.

## 7. Memory lifecycle

```mermaid
stateDiagram-v2
  [*] --> Draft: manual or extraction draft
  Draft --> PendingReview: validation and evidence attached
  PendingReview --> Approved: explicit human approval
  PendingReview --> Rejected: human rejects
  PendingReview --> Draft: edit / regenerate
  Rejected --> Draft: user revises into new candidate revision
  Approved --> Approved: new immutable version approved
  Approved --> Superseded: replaced by newer knowledge
  Approved --> Archived: no longer useful
  Approved --> Deleted: explicit deletion / tombstone
  Superseded --> Archived: retention/cleanup policy
  Archived --> Approved: explicit restore, if evidence remains valid
  Deleted --> [*]
```

- A generated candidate cannot enter normal retrieval before explicit approval.
- Approval records actor and time and binds approved content to versioned evidence. Editing approved content creates a candidate/new version and a new approval action; it does not silently mutate the approved version.
- `Correction` is proposed as a relation/revision reason (`corrects` / `supersedes`) rather than a peer memory type. See open questions.
- Duplicate suggestions do not merge automatically. User can reject, relate, or supersede after reviewing evidence.
- Archived/superseded memories are excluded from default retrieval unless a user explicitly searches history.
- Deletion propagates tombstones. A later-arriving stale edit cannot resurrect an entity without explicit restore.

## 8. Session lifecycle and event order

Proposed session states: `open` → `closed`, with an optional `interrupted`/`recovered` indicator rather than assuming a clean agent shutdown. A session can have zero events. Events may arrive late or out of order; preserve source timestamp/sequence when trustworthy and always assign local acceptance sequence. Retrieval of session evidence uses recorded ordering plus provenance; do not rewrite event order to match wall clock.

A provider adapter may provide session start/end and source event IDs, or only explicit user-submitted chunks. Store capture mode and capability/version in provenance. A missing lifecycle signal does not prevent event storage. Deduplication is scoped by `(workspace, agent installation, source session, source event key)` when supplied; content hashes are a secondary heuristic and should not collapse repeated meaningful actions without user visibility.

## 9. Scope, authorization, and data visibility

- Resolve scope server-side/local-application-side before retrieval, processing, or sync.
- Project scope is the default for sessions and extracted memories. Workspace-level knowledge requires an explicit promotion/approval action.
- A workspace-scoped memory cannot leak evidence from a project unavailable to the requester. Retrieval authorizes both memory and evidence.
- Cloud requests resolve user → membership → workspace → project. Tenant identifiers in body/path are consistency checks, not authority.
- Local-only and cloud-linked records retain stable IDs; local identity does not imply cloud account.
- Raw events and transcripts are local-only by default. Sync protocol must use a positive allowlist; “not excluded” is not permission to upload.
- Deletion, export, retention, and cloud unlink semantics must be specified before implementing cross-device identity.

## 10. Invariants to test

1. No memory is returned by ordinary retrieval unless approved, active, and within authorized scope.
2. Every approved memory version has one or more valid evidence references or an explicit user-authored provenance marker.
3. Session, project, and workspace IDs are consistent.
4. Event acknowledgement implies durable local event and idempotency state.
5. Duplicate retries do not create duplicate events or memories.
6. Extraction failure leaves events available and processing retryable.
7. Approval cannot be inferred from model confidence.
8. A memory body update creates a new version; concurrent divergent edits create a visible conflict.
9. Deletion tombstones prevent stale sync replay from restoring data.
10. Cloud sync never includes raw session transcript unless a separate future opt-in policy is explicitly approved.
11. Retrieval output carries provenance and untrusted-context metadata and is not executable instruction.
12. Project isolation applies to both memory and evidence.

## 11. Unresolved owner questions

- Is local-only profile/workspace sufficient for MVP, or is an authenticated cloud user required immediately?
- Are workspaces personal-only in MVP or can they have members? If shared, which roles and sharing rules apply?
- Are projects identified by path, repository remote, explicit registration, or a combination? Which identifiers may sync?
- What is the exact evidence retention policy and can excerpts be stored separately from raw events?
- Which memory types ship, and should correction be a relation, revision reason, or type?
- Can a memory be workspace-scoped only after explicit promotion and evidence review?
- Should candidates ever sync, or only approved memories? Proposed default: only approved memories.
- What are the retention/purge windows for local events, cloud tombstones, logs, and backups?
- What is the user-visible conflict resolution workflow for deletion versus concurrent edit?

# UCM MVP Execution Roadmap — Proposal

**Status:** Proposed sequencing, pending owner approval of architecture decisions and scope. No dates or delivery estimates are asserted.  
**Execution constraint:** Planning only; this roadmap does not authorize implementation, installation, repository scaffolding, or infrastructure setup.

## 1. Roadmap assumptions and gates

### Confirmed product constraints

UCM is a hybrid, local-first platform with a domain-oriented Modular Monolith direction. The MVP is the priority; Claude Code and OpenAI Codex are initial integrations; human memory approval is mandatory. Core capture, storage, retrieval, and processing workflow must remain local-capable, with processing dependent on the selected provider. Cloud enhances local operation with sync, backup, and cross-device access. Raw transcripts do not upload by default. Retrieved memories are untrusted data.

### Planning assumptions (require confirmation)

- The initial implementation can start with a local single-user workflow and postpone collaborative workspace membership.
- CLI provides a minimum human-review workflow; React dashboard can follow unless owner requires it for MVP.
- P0 proves local cross-agent reuse; cloud sync can be P1 unless hybrid release criteria say otherwise.
- Capturing full transcripts is not guaranteed for every provider. Explicit capture/import is an acceptable fallback only if owner approves and the user journey remains useful.
- Node LTS and supported package/runtime matrix will be selected after environment/tool verification on both Debian x86_64 and the owner’s Apple Silicon Mac.

### Approval gates

1. Owner reviews the five architecture documents and resolves the scope-critical questions.
2. Owner explicitly approves the technical decisions required for initial implementation (especially local DB binding/FTS5, agent integration surfaces, local encryption posture, and cloud release scope).
3. Only then may a separate implementation task authorize tool setup/scaffolding. This planning task itself authorizes none of those actions.

## 2. Development phases and dependencies

```mermaid
flowchart LR
  A[0. Owner architecture and MVP approval] --> B[1. Toolchain and platform validation]
  B --> C[2. Domain contracts and local persistence foundation]
  C --> D[3. Durable ingestion and session lifecycle]
  D --> E[4. Candidate, evidence, review and approval]
  E --> F[5. Local retrieval and CLI workflow]
  F --> G[6. Claude/Codex integration and cross-agent proof]
  G --> H[7. Local hardening, backup/restore and release readiness]
  H --> I[8. Optional cloud sync foundation - P1]
  E --> J[Dashboard - P1, can parallel after application API stabilizes]
  F --> J
  I --> K[Cross-device hardening and operational readiness]
```

Phases indicate dependency order, not duration. Dashboard can proceed after application use cases stabilize, but should not delay the P0 CLI proof unless owner makes it a gate. Cloud work depends on stable local data model, privacy/export policy, identity, and conflict behavior; it is not parallelized ahead of those decisions.

## 3. Phase details

### Phase 0 — Architecture and MVP approval (prerequisite)

**Priority:** P0 governance gate.  
**Outputs:** approved/updated decision register, clarified MVP acceptance criteria, supported agent/version matrix, data/privacy policy choices, release scope, and explicit implementation authorization.

**Questions to close:**
- Is cloud sync part of first MVP release or P1 follow-up?
- Does capture require passive collection, or is explicit user capture/import acceptable for one/both agents?
- Is full offline extraction required, or only offline persistence/approval/retrieval?
- Is CLI review sufficient, or is dashboard mandatory?
- What are local encryption, secret redaction, raw event retention, and cloud allowlist requirements?
- Is MVP local single-user or multi-user/shared workspace?
- What target OS/runtime support and local performance baseline are expected?

**Exit criteria:** owner has reviewed and explicitly approved scope and relevant ADRs; no technical option is described as approved without an owner record.

### Phase 1 — Toolchain and platform validation

**Priority:** P0 prerequisite after approval.  
**Work:** select supported Node LTS; package manager/workspace strategy; determine whether Turborepo is justified; validate TypeScript build/test pipeline and SQLite binding/FTS5 support on Linux x86_64 and macOS Apple Silicon; validate OS credential-store capabilities; establish CI matrix and reproducible developer setup.

**Testing milestone:** clean environment bootstrap and deterministic typecheck/unit-test run on each supported platform; SQLite opens, has FTS5, passes smoke/migration/integrity and backup tests.

**Dependency:** Phase 0 decisions. Day 01 audit’s Debian environment is evidence only for that container; it is not evidence about the owner’s Mac.

**Exit criteria:** selected toolchain is documented, versioned, and verified on the actual target matrix; native dependency risks are understood before building data on them.

### Phase 2 — Domain contracts and local persistence foundation

**Priority:** P0.  
**Work:** define typed IDs, workspace/project/session/memory boundaries, normalized event contract, application ports, error/result semantics, state transitions, authorization scope resolver, schema/migration strategy, local repository interfaces, FTS document strategy, and versioned portable export format. Implement only after separate authorization.

**Testing milestone:** domain invariant tests; fresh DB and migration-upgrade tests; SQLite foreign-key/integrity and FTS rebuild tests; transaction rollback tests; backup/restore round trip. Ensure project/workspace scope mismatch is rejected.

**Dependency:** Phases 0–1.

**Exit criteria:** agreed contracts and repository behavior cover offline local use and do not import provider/UI/database APIs into the domain.

### Phase 3 — Session management and durable ingestion

**Priority:** P0.  
**Work:** create/close/interrupted session handling; adapter capability declaration; normalized event validation; configurable secret redaction; dedupe/idempotency; durable event append with deterministic local sequence; processing work/outbox record; capture status surfaces. Do not couple event commit to model/provider availability.

**Testing milestone:** duplicate retry tests, out-of-order source events, unsupported payload behavior, redaction tests, process termination between persistence and extraction, provider timeout/offline simulation, workspace/project isolation, restart/recovery tests.

**Dependency:** Phase 2.

**Exit criteria:** capture acknowledgement means durable local event and idempotency state; extraction can fail/retry without data loss; provenance and capability limitations are queryable.

### Phase 4 — Memory candidate, evidence, and approval lifecycle

**Priority:** P0.  
**Work:** candidate extraction port with configured provider selection; optional manual candidate creation; durable retry/error state; evidence linking; taxonomy proposal; quality/confidence explanation; candidate edit/reject/approve; immutable memory versions; duplicate suggestions; lifecycle state and audit event. Provider output is untrusted and structurally validated.

**Testing milestone:** extraction timeout/failure does not lose events; evidence references remain valid and scope-checked; model-generated candidate never becomes approved automatically; editing/versioning and concurrent update invariants; explicit approval is auditable.

**Dependency:** Phase 3 and owner choice on extraction provider/offline expectations.

**Exit criteria:** user can review evidence and approve locally; approved version is stored and indexed transactionally; rejected/pending content is excluded from normal retrieval.

### Phase 5 — Local retrieval and CLI user journey

**Priority:** P0.  
**Work:** FTS5 lexical search, metadata filters, project/workspace access checks, deterministic ranking tie-breaks, bounded context formatting, evidence/provenance display, untrusted-context marker, CLI commands for project/session/candidate/review/search/status/export/restore. The exact CLI UX is implementation detail subject to approval.

**Testing milestone:** query fixtures for relevance and filters; negative project/workspace scope tests; approved-only retrieval; evidence authorization; FTS rebuild after migration/restore; offline journey with network disabled; bounded results and safe output encoding.

**Dependency:** Phase 4.

**Exit criteria:** user can capture/import, review, approve, search, inspect evidence, and restore without network or dashboard.

### Phase 6 — Claude Code and Codex adapters; cross-agent proof

**Priority:** P0 product proof.  
**Work:** validate supported agent/client versions and actual capabilities; implement separate adapters against neutral contracts; define per-agent capture and retrieval configurations; use MCP stdio for retrieval where supported; use provider-supported capture/hook/import mechanism or explicit capture fallback. Never assume MCP exposes full session transcript.

**Integration milestone:** one Claude-origin memory is captured, reviewed, approved, then retrieved by Codex in the same authorized project; exercise reverse direction where supported. Record exact tested client versions and whether capture is passive or explicit. Test agent unavailable/unsupported behavior and scope enforcement.

**Testing milestone:** sanitized fixture contract tests, supported-client smoke tests, MCP tool schema/response bounds, prompt injection/untrusted-data handling, reconnect/restart behavior, cross-agent end-to-end journey.

**Dependency:** Phases 2–5 and owner decision on acceptable capture fallback.

**Exit criteria:** cross-agent reuse is demonstrated using actual supported client surfaces, not merely mock adapters; limitations are explicit.

### Phase 7 — Local reliability, privacy, and release readiness

**Priority:** P0.  
**Work:** backup/export and restore workflow, data deletion/retention behavior, logs/diagnostics with redaction, credential handling, local threat model, migration upgrade path, supported-platform packaging, usability review, documentation, and offline failure handling.

**Testing milestone:** crash/restart/recovery; disk/SQLite lock errors; corrupt/invalid archive rejection; restore integrity; secret leakage scan of logs/fixtures; OS path/credential tests; Linux x64 and macOS ARM64 test run; release checklist and user-facing capability limitations.

**Dependency:** Phases 1–6.

**Exit criteria:** P0 Definition of Done in `docs/03_MVP_SCOPE.md` is met, with no unresolved P0 security or portability blocker.

### Phase 8 — Optional cloud sync (P1; only if approved)

**Priority:** P1 unless owner explicitly promotes required sync to P0.  
**Work:** cloud identity/linking, workspace authorization, device registration/revocation, PostgreSQL persistence, versioned API, local transactional outbox, idempotent push, cursor pull, bounded backoff/jitter retries, approved-memory allowlist, tombstones, conflict records/UX, export/deletion and backup policy. Raw session transcripts excluded by default.

**Testing milestone:** network outage/reconnect, duplicate request replay, partial batch, token expiry/revocation, stale cursor, concurrent content edits, edit-versus-delete, tombstone retention, tenant isolation, restore from cloud, deletion propagation, audit/privacy checks. Test cloud outage while local reads/writes continue.

**Dependency:** stable local model and approved account, cloud scope, data allowlist, encryption/retention, conflict and deletion policies.

**Exit criteria:** no silent loss/last-write-wins for core content; local work remains functional offline; sync status and conflicts are visible and recoverable.

### Dashboard workstream (P1, conditional)

Build a local React dashboard only if the owner approves it or evidence shows CLI review is insufficient. It calls the same application use cases, displays evidence and state transitions, and does not own domain logic. Bind local API to loopback with appropriate local-session/CSRF/origin controls; no public network listener by default.

**Testing milestone:** UI flows for pending candidate, evidence inspection, approve/reject/edit, retrieval/provenance, sync status; authorization/scope tests at application boundary; browser security checks. Do not make dashboard a dependency for MCP or CLI.

## 4. Suggested task sequence

This sequence is a planning aid, not implementation authorization:

1. Owner architectural review: confirm scope and close decision-register items.
2. Validate toolchain/SQLite FTS5/macOS ARM64 assumptions before selecting native packages.
3. Define domain IDs, ownership invariants, module APIs, normalized event/capability contracts.
4. Define migrations, local transaction boundaries, export/restore format and security/redaction policy.
5. Implement/test local repositories and domain state transitions.
6. Implement session lifecycle and durable ingestion/idempotency before any extraction feature.
7. Implement extraction job retry and candidate/evidence workflow with explicit human approval.
8. Implement FTS5 retrieval, CLI, scope filters, and provenance.
9. Validate Claude and Codex integration capabilities separately; implement adapters and real cross-agent journey.
10. Pass offline, portability, privacy, recovery and P0 acceptance gates.
11. Decide whether to add dashboard and/or promote cloud sync to P0.
12. If approved, design/implement sync API, auth, PostgreSQL, outbox, conflict UX, tombstones and cross-device verification.
13. Evaluate real retrieval misses and user feedback before adding semantic search or extra agents.

## 5. Cross-phase technical milestones

- **Architecture:** module ownership and one-way dependency rules are documented and tested/reviewed.
- **Data:** event and memory version data remain locally durable; evidence/provenance survives migrations and backup/restore.
- **Integration:** per-agent capability matrix and supported versions; cross-agent retrieval proof.
- **Privacy/security:** explicit data classification and sync allowlist, secrets excluded from logs, local/cloud scope enforcement, retrieved data marked untrusted.
- **Quality:** tests run on actual target platforms; no claim of Docker requirement because Docker was absent in audit and is not necessary for local-first core by default.
- **Operations:** user can see pending extraction, sync failures, conflicts, backup state, and recovery actions without exposing sensitive text.

## 6. Major risks and mitigations

| Risk | Impact | Mitigation / decision gate |
|---|---|---|
| Claude/Codex do not expose consistent or complete session capture | Cross-agent product journey may require manual steps; hidden data loss risk | Validate exact versions/capabilities first; separate capture from retrieval; explicit import fallback; never claim complete transcript capture without proof. |
| Owner requires cloud in first release, but sync is planned P1 | Proposed P0 scope may not satisfy intended hybrid MVP | Resolve before implementation; promote minimum sync slice only after identity, privacy, conflict, hosting and deletion decisions. |
| Remote extraction provider unavailable or sends sensitive content | Candidate delays/privacy exposure | Persist events first; visible pending/retry/manual path; provider disclosure/data minimization; no raw transcript cloud sync. |
| SQLite native dependency/FTS5 differs on Apple Silicon versus Linux | Install/build failures or missing search functions | Validate binding and FTS5 on both supported targets before committing to it; test packaging and restore; select alternative if needed. |
| Weak local encryption/redaction posture | Session and secret exposure if device/backups compromised | Approve threat model and backup encryption; use OS credential store; redact configurable patterns; clearly state limitations and never log content. |
| Retrieval leaks across project/workspace or exposes evidence from another project | Confidentiality breach | Scope resolution at application boundary; project + evidence authorization checks; negative integration tests and forged-ID tests. |
| Prompt injection through stored memories | Agent may treat content as instructions | Mark/delimit as untrusted, cite provenance, never execute; tests and explicit adapter contract; this mitigates but cannot fully control external agent behavior. |
| Concurrent offline edits and deletion conflicts | Lost updates or resurrected deleted memory | Base revisions, idempotent outbox, conflict records, human resolution, tombstones; avoid LWW for core content. |
| Over-scoping modular monolith/workspace/dashboard/cloud at once | Slow MVP and brittle boundaries | Start with one deployable, simple package structure, CLI, SQLite; defer Turbo, dashboard, cloud deployment and vectors until approved/needed. |
| No baseline CI/tests/toolchain in audited repository | Regressions and non-reproducible setup | P0 toolchain/bootstrap and CI matrix precede feature work; document exact versions and test on owner machine. |
| Raw transcript retention exceeds user expectations | Privacy, storage, deletion and backup burden | Decide retention and capture granularity before implementation; store only what is useful, keep raw transcript local by default, provide deletion/export. |
| Incorrect/duplicate memories reduce trust | Users stop relying on platform | Evidence-linked candidates, human review, duplicate suggestions not auto-merge, version/supersession, stale-memory feedback path. |

## 7. Release and scope decision checklist

Before calling an MVP release-ready, owner should confirm:

- Whether “hybrid MVP” includes cloud sync at initial launch.
- Whether Claude and Codex integrations can rely on MCP retrieval plus explicit capture fallback, or require passive capture.
- Whether fully offline LLM processing is a requirement or only local storage/search/approval are mandatory offline.
- Whether CLI review is acceptable and whether dashboard is P1 or a gate.
- Workspace identity/collaboration model and account linking requirements.
- Local database encryption and backup encryption policy; transcript retention and sync allowlist.
- Supported OS/runtime/agent versions and actual test coverage.
- P0/P1 acceptance targets and how cross-agent proof will be demonstrated.

No exact delivery date or estimate is included; sequencing depends on these decisions, the chosen dependencies, and integration behavior discovered during validation.

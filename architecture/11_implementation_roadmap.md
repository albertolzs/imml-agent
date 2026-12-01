# 11 — Implementation Roadmap

> Task 10 deliverable (`implementation_roadmap.md`). Each milestone is shippable and tested; later milestones depend on earlier ones only as listed. "Done" always includes: code merged by a human through normal review, tests green, docs/specs updated if a decision changed.

## Dependency overview

```mermaid
flowchart LR
    M1[M1 Infrastructure] --> M2[M2 Research]
    M1 --> M4
    M2 --> M3[M3 Proposals]
    M3 --> M4[M4 Gate 1]
    M4 --> M5[M5 Development]
    M5 --> M6[M6 QA]
    M6 --> M7[M7 Review + Gate 2]
    M7 --> M8[M8 Hardening]
```
M8 hardening tasks that must not wait (secret scanner, path jail, policy tests, branch-protection self-check) are *started* in M1/M5 and completed in M8.

## Milestone 1 — Infrastructure

**Tasks:** (1) project skeleton per `10`, dependency additions, lint/type/test tooling, import-linter contracts; (2) `domain` + `schemas` (Pydantic ⇔ JSON Schema contract tests); (3) PostgreSQL migrations for all tables in `05` §6.2, roles/grants, `apply_transition()` and artifact status functions; (4) repositories + unit of work; (5) `TransitionService` with the full transition table (T01–T36, G1/G2) and invariant checker; (6) `ArtifactStore` (JCS hashing, atomic write, sidecars, verify); (7) LangGraph checkpointer wiring, skeleton graph with stub nodes and interrupt nodes; (8) leases/fencing, retry controller, suspension/resume; (9) structured logging, audit hash chain; (10) Tool Gateway **skeleton**: envelope, token service, policy engine, schema validation, idempotency, audit, fake adapters, `workflow.get_state`, `workflow.save_artifact`, `file.*` (scratch/artifact), path jail, sanitizer, secret scanner.
**Dependencies:** none. 
**Deliverables:** installable package; migration set; state machine + gateway skeleton running against Postgres in Docker; contract-test suite.
**Acceptance criteria:** every table has grants matching `04` §8; agent DB role cannot UPDATE `workflows`; invalid transitions rejected for the full 20×20 matrix except table entries; artifact versions immutable (attempted overwrite fails); checkpoint + domain state recover after `kill -9`; audit chain verifies and detects tampering; gateway denies every role×tool pair absent from the matrix.
**Test scenarios:** exhaustive transition matrix; CAS race (two workers); crash mid-transition (atomicity); hash mismatch on read; idempotent `save_artifact` replay; token expiry/tamper; traversal fuzz; Pydantic ⇔ schema equivalence.
**Completion:** `pytest tests/unit tests/contract tests/integration` green in CI; architecture contracts pass; a stub workflow runs INITIALIZED → … → HUMAN_APPROVAL_1 with fake agents and survives restart.

## Milestone 2 — Research

**Tasks:** (1) Repository Snapshot Service + mirror reader + `repo.*` tools; (2) `issues.*` tools + GitHub read adapter (+ fixture forge); (3) `AgentRunner`, `LLMClient`, prompt loader, output validation layers; (4) Issue Triager (DISCOVERY shards, ANALYSIS) with fan-out/merge; (5) academic adapters (7 providers) + normalizer, deduper, merger, cache, raw-response artifacts; (6) Literature Scout (DISCOVERY/ANALYSIS/SYNTHESIS); (7) research/issue artifact generation and schemas; (8) retry policies IT 2 / LS 3 wired; (9) **Code Auditor** (`agents/code_auditor.md`), `python_analysis` sandbox profile and analyzer image, audit shards, advisory failure path (`AUDIT_UNAVAILABLE`), Triager integration (`12`) — after task (4), before the Scout needs the triage report.
**Dependencies:** M1.
**Deliverables:** working stages T01–T05 against a real repository (read-only) and live providers; provider fixtures; artifacts under `_shared/`.
**Acceptance:** `open_issues` equals the forge listing; triage output validates and passes semantic checks; Scout papers all verified via `academic.get_paper`, DOI/arXiv preserved, retrieval timestamps present; unavailable provider → partial results with `complete=false`; unavailable full text → `analysis_basis` recorded; no write call possible (tested).
**Test scenarios:** provider outage/rate limit/timeouts (recorded fixtures + fault injection); dedup across providers (preprint + published); injection payloads in issues and abstracts (agent confined, flagged); retraction flagged; PwC unavailable; shard failure and recovery; retry exhaustion → suspension with diagnostic.
**Completion:** research stages complete end-to-end on a recorded fixture and once on live data; security tests for injection pass.

## Milestone 3 — Proposal generation

**Tasks:** (1) Feature Proposer incl. id allocation and proposal splitting; (2) Evaluation Engine proposal scorer (rubric YAML, anchors, MR-P01..12, ranking, tie-breaks); (3) Architect/Evaluator agent (assessments with evidence, plan, brief); (4) engine/agent discrepancy handling; (5) ideation-round loop (T07, T09); (6) `existing_methods_catalog` static scan.
**Dependencies:** M2 (inputs), M1 (engine location).
**Deliverables:** T06–T09 working up to a sealed-ready Gate 1 bundle; golden fixtures.
**Acceptance:** engine reproduces golden scores exactly (integer arithmetic), boundaries 85/70/55/40 inclusive; mismatched agent score rejected; mandatory rules trigger rejection regardless of score; plan contains `UNKNOWN:` markers instead of invented paths (checked against tree); ideation capped at 2 rounds.
**Test scenarios:** property tests (monotonicity, weights sum), tie-breaks, each MR rule, no-viable-proposal → REJECTED, REVISE loop bound, duplicate-functionality detection, license-incompatible paper.
**Completion:** from a fixture research report the system produces evaluated, ranked proposals and a plan deterministically re-scored.

## Milestone 4 — First HITL gate

**Tasks:** (1) Approval Service (requests, sealing, verification pipeline, decisions, DEFER/resume); (2) approver registry, OIDC device flow, Ed25519 signing, key registration command; (3) `human.*` tools; (4) CLI (`auth`, `workflows`, `approvals review`, `artifacts verify/lineage`), `Gate1View`, sanitization, confirmation protocol; (5) LangGraph `interrupt()` + resume re-verification; (6) transitions T08, T10–T14 incl. proposal versioning on MODIFY; (7) notifications (optional).
**Dependencies:** M1, M3.
**Deliverables:** complete Gate 1 end-to-end; CLI usable in a terminal.
**Acceptance:** workflow pauses at `HUMAN_APPROVAL_1` and survives process restarts and week-long delays; APPROVE records proposal/plan versions and bundle hash and resumes at `IMPLEMENTATION_PLANNING`; REJECT selects next alternative or terminates; MODIFY creates a new proposal version and requires fresh approval; DEFER keeps paused and resumes only with a new decision; duplicate/replayed/forged/unsigned decisions rejected; tampered artifact blocks approval; no silence/timeout ever decides.
**Test scenarios:** replay (same response twice, response against other request), wrong key, expired session, tampered artifact bytes, agent token on decision endpoint, non-TTY refusal, terminal-escape injection in proposal text, concurrent decisions race, crash between decision store and transition (recovery completes transition exactly once).
**Completion:** scripted e2e of all four decisions against fixtures; security tests for spoof/replay green.

## Milestone 5 — Autonomous development

**Tasks:** (1) Git backend (mirror, worktrees, dry-run merge, recorded commits), `git.*` tools, branch rules, secret scan hooks; (2) GitHub forge write adapter (`pr.create_draft` with provenance), `pr.get_status`; (3) Docker sandbox runtime, `python_development` profile, image build from lockfile, `sandbox.*` tools, log artifacts; (4) `file.write(repo)`; (5) Developer agent (PLANNING, IMPLEMENTATION), self-validation, report validation (commits/diff/execution cross-checks); (6) T15–T18, plan incompatibility/escalation paths; (7) **start of hardening:** branch-protection self-check at T01, credential scope self-test, gateway as a separate process; (8) PR watcher (read-only) skeleton.
**Dependencies:** M1, M4 (approval gating), sandbox base images.
**Deliverables:** approved proposal → committed feature branch → pushed → draft PR with provenance.
**Acceptance:** commits only on `feature/prop-*`; every commit SHA recorded; push to protected branch impossible (adapter, forge ruleset, and tests); no force/rewrite; operator checkout untouched (checksum test); conflict with target detected and reported; PR is draft and contains provenance (`pr.get_status.provenance_valid`); no merge path; sandbox limits (CPU/RAM/timeout/network) enforced and verified.
**Test scenarios:** malicious repo (hooks, symlinks, setup.py network call, fork bomb, memory bomb) contained; secret in diff blocked; branch-name fuzz; target moved → merge_target flow incl. conflicts; crash between commit and push (recovery); `CONFLICT_WITH_TARGET`; attempted `.github/**` write denied; Developer attempts prohibited tools (denied).
**Completion:** end-to-end on a fixture repository with a fake forge, then once against a sandbox GitHub repository with real rulesets.

## Milestone 6 — Quality assurance

**Tasks:** (1) QA agent (TEST_DESIGN, TEST_EXECUTION); (2) `python_test` and `python_benchmark` profiles (cgroup accounting, pinning, host-exclusive lock); (3) test sharding and aggregation (junit/coverage parsers); (4) benchmark infrastructure: manifest, dataset catalog, missingness generators + mask artifacts, seed derivation, harness conventions, statistics (bootstrap, Wilcoxon, Holm), comparability fingerprint, `BenchmarkValidator`; (5) `qa_test_suite_patch` flow incl. Developer `INTEGRATE_TESTS` and re-verification at final head; (6) dependency audit service (OSV/pip-audit offline DB, SBOM, licenses); (7) T19–T22 and flaky-test handling; (8) QA report validation (counts vs logs).
**Dependencies:** M5.
**Deliverables:** reproducible QA/benchmark reports bound to head SHA; masks/manifests as artifacts.
**Acceptance:** QA cannot write repo (tested); overlay applies only test paths; test counts equal logs; incomparable baseline/candidate pairs rejected; seeds and masks identical across variants; statistics recomputed by engine match QA's; environment failures not charged to implementation; benchmarks serialized, memory from cgroup; MCAR/MAR/MNAR masks hit target proportion ±1 pp.
**Test scenarios:** deliberately broken implementation (fails tests), flaky test, OOM, timeout, infra failure retry, tampered aggregate stats, differing seeds → `BENCH_INCOMPARABLE`, vulnerable dependency fixture, parallel shards correctness.
**Completion:** QA report for a known-good and a known-bad fixture implementation behaves as specified, reproducibly across two runs.

## Milestone 7 — Final review

**Tasks:** (1) Reviewer agent; replay support (`replay_of`, command equality, `review_replay_result`); (2) `ReviewScorer`, `QualityGates` QG-1..14; (3) decision brief and `Gate2View`; (4) Approval Service Gate 2 verification (live head, checks, bundle with approved plan); (5) T23–T36 incl. PR watcher head-change handling, MERGED detection, finalize; (6) `pr merge-help`; (7) independence configuration (reviewer model ≠ developer model; no evaluator scores).
**Dependencies:** M6, M4.
**Deliverables:** complete flow through `PR_READY`, observation of human merge, `COMPLETED`.
**Acceptance:** Gate 2 cannot be requested with BLOCKER/CRITICAL or failed gate; approval refused if head differs; any head change after approval invalidates it and returns to `TEST_EXECUTION`; MODIFY routes by scope and invalidates prior approval; after APPROVE the system performs no action on the PR; merge by agent identity raises incident; engine recomputes reviewer score; traceability command proves PR → approved plan.
**Test scenarios:** head change between request/decision/after approval (force push), review score 79/80 boundary, critical finding with high score, scope deviation → Gate 1, replay mismatch, human merge observed, PR closed unmerged, MODIFY (CODE/TESTS/PLAN/PROPOSAL).
**Completion:** full e2e run with mock LLMs through both gates with no automated merge anywhere in logs/audit.

## Milestone 8 — Production hardening

**Tasks:** (1) Security controls complete: policy test suite, injection corpus, credential scope self-tests, rotation, egress allowlists, gVisor/Kata option, WORM archive option; (2) recovery: Reconciler hardening, outbox reconciliation, orphan cleanup, DB failover handling; (3) observability: OTel traces/metrics, dashboards, alerts (pending approvals age, security events, retries); (4) resource limits and quotas tuning, cost budgets; (5) integration/e2e suites in CI, nightly integrity jobs; (6) failure simulation (chaos): kill processes at every stage boundary, provider/DB/docker outages, clock skew, disk full; (7) deployment manifests, runbooks, backup/restore, upgrade/migration procedure; (8) documentation reconciliation (spec ⇔ policy YAML doc tests).
**Dependencies:** M1–M7.
**Deliverables:** production deployment, runbooks, chaos report.
**Acceptance:** crash injected at each of the ≥ 60 stage/substage boundaries ⇒ workflow resumes without duplicate side effects (commits, PRs, approvals); all failure loops terminate within configured bounds in simulation; security test suite 100 % green; resource limits verified by stress tests; audit verification passes after chaos; RPO/RTO documented and demonstrated for backup restore.
**Test scenarios:** the failure-injection matrix in `05` §7; long-running gate pending for 30 days with restarts; retry-exhaustion paths for every component; secret-leak drills; branch-protection misconfiguration drill (system refuses to start).
**Completion:** sign-off checklist (below) signed by a human operator.

## Final acceptance checklist (mapped to the specification)

| Check | Where |
|---|---|
| Eight agents (7 + Code Auditor) with responsibilities and I/O contracts | `02` §1, `12`, `schemas/agent_output.schema.json` |
| Every tool has a documented schema | `03`, `schemas/tools/*` |
| Least-privilege permissions | `04` |
| Orchestrator owns transitions; persistent state; resumable | `05` |
| Artifacts versioned, immutable after approval | `06` |
| Both HITL gates fully specified; decisions authenticated; hash-bound | `07` |
| PR changes after approval invalidate it; autonomous merge impossible | `07` §4.3, `09` #12, `04` §7 |
| Proposal evaluation deterministic; review evidence-based; benchmarks reproducible | `08` |
| Retry limits and exit conditions | `02` §5, `05` T-table |
| Security / prompt-injection protections | `09` |
| Every milestone has acceptance criteria | this document |
| No application code written | `README.md` note (only specifications and JSON Schemas) |

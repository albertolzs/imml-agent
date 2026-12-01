# 05 — Workflow State Machine, Central State and Persistence

> Tasks 3.1–3.4 deliverable (`workflow_state_specification.md`). Machine-readable: `schemas/workflow_state.schema.json`.

## 1. Ownership and framework

* **LangGraph** is the execution framework: one graph per workflow, `thread_id = workflow_id`, nodes = stage handlers, `interrupt()` at both human gates, `Send` for fan-out.
* **PostgreSQL** is the source of truth (domain tables) and the LangGraph checkpoint store (`PostgresSaver`, separate schema `langgraph`).
* **Only the orchestrator changes `current_state`.** Mechanism: graph nodes/routers *request* a transition by calling `TransitionService.apply(TransitionRequest)`; the service validates against the transition table (§5) and commits it atomically. Database enforcement: the `workflows` table is writable only through the `SECURITY DEFINER` function `apply_transition()`, executable only by role `imml_orchestrator`. Agents and the gateway have no `UPDATE` right on it. LangGraph conditional edges only *route*; routing never mutates state.
* Invalid transitions are rejected (`INVALID_TRANSITION`), logged to `security_events` if the caller is not the orchestrator.

## 2. Canonical workflow state (Task 3.1)

Each field below corresponds to `schemas/workflow_state.schema.json`. Types are JSON-Schema types; "Validation" lists rules beyond the type.

| Field | Type | Validation rules |
|---|---|---|
| `schema_version` | const `"1.0"` | Migrations bump it; reader rejects unknown versions |
| `workflow_id` | UUID (v7) | Immutable; also LangGraph thread id |
| `repository_id` | string `^(github\|gitlab):owner/name$` | Immutable; must exist in `configs/projects/*.yaml` |
| `state_version` | integer ≥ 1 | +1 on every persisted change; transitions are compare-and-swap on it |
| `current_state` | enum (20 values, §3) | Changes only via `apply_transition()` |
| `current_stage` | string `STATE` or `STATE.substage` | Prefix must equal `current_state`; substage ∈ stage registry (§3.2) |
| `suspension` | object | `is_suspended ⇒ resume_state == current_state`, reason + `suspended_at` non-null; reason `HUMAN_DEFERRED`/`RETRY_EXHAUSTED`/`SECURITY_INCIDENT`/`INTEGRITY_VIOLATION` only clearable by an authenticated human/operator; only `TRANSIENT_INFRA_BACKOFF` may carry `auto_resume_at`; never true in terminal states |
| `current_agent` | AgentRole \| null | Non-null only in agent-executing states; null at gates, PR_READY, MERGED, terminals |
| `current_invocation_id` | UUID \| null | Non-null iff `current_agent` non-null |
| `proposal_ids` | array<ProposalId>, unique, ≤ 50 | Append-only; ids allocated by orchestrator (`prop-` + 8 hex) |
| `proposal_status` | map ProposalId → {status, latest_version, weighted_score, rank, rejection_reason} | Keys ⊆ `proposal_ids`; status lifecycle in §3.3 |
| `selected_proposal_id` | ProposalId \| null | ∈ `proposal_ids`; required from IMPLEMENTATION_PLANNING onward; changes only via T11/T13/T14 |
| `retry_counters` | array of {component, scope_key, max_retries, retries_used, extensions_granted, extension_size, exhausted, last_failure_*} | Unique (component, scope_key); `retries_used ≤ max_retries + extension_size`; `extensions_granted ≤ 1`; `exhausted` derived |
| `approval_status` | {gate1, gate2}: {status, approval_id, decision_id, decided_at, artifact_bundle_sha256, approved_head_sha, cycle} | status ∈ NOT_REQUESTED, PENDING, APPROVED, REJECTED, MODIFY_REQUESTED, DEFERRED, INVALIDATED, SUPERSEDED; APPROVED ⇒ decision_id and bundle hash non-null; gate2 APPROVED ⇒ approved_head_sha non-null |
| `artifact_references` | map logical key → {ref(id,version,sha256), status, updated_at} | Key `^[a-z_]+(:prop-xxxxxxxx)?(:name)?$`; references only, never content; refs must exist in `artifact_versions` and hashes verify |
| `timestamps` | {created_at, updated_at, state_entered_at, started_at, completed_at, last_heartbeat_at} | UTC; `created ≤ state_entered ≤ updated`; `completed_at` non-null iff terminal |
| `execution_metadata` | object | `orchestrator_version`, `config_sha256`, rubric versions, `langgraph_thread_id == workflow_id`, `last_checkpoint_id`, `base_commit_sha` (pinned at T01, immutable), `target_branch`, `feature_branch` (FeatureBranchName), `head_sha`, `reviewed_head_sha`, `pr{number,url}`, `git_commit_shas` (append-only), `test_run_ids`, `benchmark_run_ids`, `sandbox_execution_ids`, `repo_snapshot_id`, `parent_workflow_id`, `lease{holder,fencing_token,expires_at}`, `budgets`, `counters`. No secrets |
| `error_information` | {last_error, error_count, terminal_reason} | `FAILED ⇒ terminal_reason` non-null; messages ≤ 2000 chars, redacted; tracebacks live only in diagnostic artifacts |

Additional invariants (checked by `StateInvariantChecker` on every transition and in tests): at most one non-terminal workflow per repository unless `allow_parallel_workflows` is set (assumption); `head_sha`, once PR exists, equals the last recorded commit; `reviewed_head_sha ≠ null ⇒ == gate2 request subject`; every ref in `artifact_references` has status ≠ INVALIDATED unless the workflow is rewinding.

## 3. Workflow states (Task 3.2)

### 3.1 States

| State | Kind | Purpose | Executor | Outputs (accepted artifacts) |
|---|---|---|---|---|
| `INITIALIZED` | start | Pin repository snapshot, ingest context artifacts, verify branch protection, set budgets/config hash | Orchestrator + Repository Snapshot Service | `repository_metadata`, `repository_structure`, `dependency_manifest`, `existing_methods_catalog`, `project_constraints`, `coding_standards`, `dataset_catalog` |
| `ISSUE_DISCOVERY` | active | Fetch/normalize issues in parallel shards; audit code in parallel (advisory) | Issue Triager (DISCOVERY, parallel) + merge; Code Auditor (AUDIT, parallel) | `issue_shard`*, `open_issues`, `audit_shard`*, `code_audit_report` |
| `ISSUE_ANALYSIS` | active | Classify/prioritize | Issue Triager (ANALYSIS) | `issue_triage_report` |
| `RESEARCH_DISCOVERY` | active | Parallel multi-provider search | Literature Scout (DISCOVERY, parallel) + merge | `literature_candidates`* |
| `RESEARCH_ANALYSIS` | active | Per-paper analysis, then synthesis | Literature Scout (ANALYSIS parallel → SYNTHESIS) | `paper_dossier`*, `literature_research_report` |
| `FEATURE_IDEATION` | active | Generate/revise proposals | Feature Proposer | `feature_proposals`, `proposal` v1..n |
| `PROPOSAL_EVALUATION` | active | Score, rank, plan, brief; request Gate 1 | Architect/Evaluator + Evaluation Engine | `proposal_evaluation`, `proposal_score_record`, `implementation_plan`, `decision_brief_gate1`, `approval_request` |
| `HUMAN_APPROVAL_1` | gate (interrupt) | Wait for authenticated decision | Human via CLI | `approval_decision` |
| `IMPLEMENTATION_PLANNING` | active | Verify approved plan against current repo, create branch, task breakdown | Developer (PLANNING) | `dev_task_breakdown`, branch |
| `DEVELOPMENT` | active | Implement, self-validate, commit, push, open draft PR | Developer (IMPLEMENTATION) | `implementation_report`, `commit_log`, `git_diff_patch`, `pr_record`, `sandbox_log` |
| `TEST_DESIGN` | active | Derive tests from approved criteria | QA (TEST_DESIGN) | `qa_test_design`, `qa_test_suite_patch` |
| `TEST_EXECUTION` | active | Run tests/benchmarks, integrate tests, verify at final head | QA (parallel where safe), Developer (`integrate_tests` only), System (dependency audit) | `qa_report`, `benchmark_manifest`, `benchmark_results`, `benchmark_baselines`, `missingness_masks`, `dependency_audit_report` |
| `IMPLEMENTATION_REVIEW` | active | Independent review, replay, quality gates, request Gate 2 | Reviewer (REVIEW) + Evaluation Engine | `review_report`, `review_replay_result`, `quality_gate_result`, `decision_brief_gate2`, `approval_request` |
| `HUMAN_APPROVAL_2` | gate (interrupt) | Wait for authenticated decision | Human via CLI | `approval_decision` |
| `PR_READY` | passive | Autonomous execution **stopped**; PR watcher observes only | System (PR watcher, read-only) | – |
| `MERGED` | passive | A human merged; bookkeeping | System | merge record |
| `COMPLETED` | terminal | Closed out | – | `workflow_summary` |
| `REJECTED` | terminal | No proposal proceeds (evaluator or human) | – | diagnostic/brief |
| `FAILED` | terminal | Unrecoverable | – | `failure_diagnostic` |
| `CANCELLED` | terminal | Human cancelled or PR closed unmerged | – | – |

### 3.2 Stage registry (`current_stage` = `STATE.substage`)

INITIALIZED: `snapshot`, `verify_protection` · ISSUE_DISCOVERY: `plan_shards`, `fanout`, `merge`, `audit_plan`, `audit_fanout`, `audit_synthesize` · ISSUE_ANALYSIS: `analyze`, `validate` · RESEARCH_DISCOVERY: `plan_queries`, `fanout`, `merge` · RESEARCH_ANALYSIS: `fanout`, `synthesis`, `validate` · FEATURE_IDEATION: `ideate`, `validate`, `split_proposals` · PROPOSAL_EVALUATION: `evaluate`, `engine_check`, `request_gate1` · HUMAN_APPROVAL_*: `awaiting_decision`, `verify_decision` · IMPLEMENTATION_PLANNING: `inspect`, `create_branch`, `breakdown` · DEVELOPMENT: `implement`, `self_validate`, `commit_push`, `open_pr` · TEST_DESIGN: `design`, `write_tests` · TEST_EXECUTION: `execute`, `integrate_tests`, `verify_head`, `benchmark`, `dependency_audit`, `report` · IMPLEMENTATION_REVIEW: `review`, `replay`, `engine_check`, `request_gate2` · PR_READY: `watching` · MERGED: `finalizing`. Each substage is idempotent and restartable; the registry maps `stage → LangGraph node` so a lost checkpoint can be rebuilt.

### 3.3 Proposal status lifecycle

`ALLOCATED → PROPOSED → EVALUATED → SHORTLISTED → SELECTED → IMPLEMENTING → IMPLEMENTED`; side exits `REJECTED_BY_EVALUATOR`, `REJECTED_BY_HUMAN`, `SUPERSEDED` (new version created), `ABANDONED` (workflow terminal).

### 3.4 Suspension and resumption

Suspension is an **orthogonal overlay**, not a state (assumption A-09): suspending sets `suspension.*`, revokes capability tokens, cancels in-flight agent invocations (marking them `SUSPENDED`), kills sandboxes and releases the lease. `current_state`, `current_stage`, counters, artifacts and the LangGraph checkpoint are untouched. Resume = `RESUME` event (not a transition): validates who may resume (table below), clears the overlay, re-acquires the lease and re-enters the **same** stage idempotently.

| Reason | Set by | Cleared by |
|---|---|---|
| `HUMAN_DEFERRED` | Approval decision DEFER | Authenticated human `workflows resume` → creates a successor approval request (see "DEFER semantics" in §5) |
| `RETRY_EXHAUSTED` | Retry controller | Human: `resume --extend-retries` (once per counter) or `cancel` |
| `OPERATOR_PAUSE` | Human `pause` | Human `resume` |
| `TRANSIENT_INFRA_BACKOFF` | Orchestrator (provider/DB/docker outage) | Timer (`auto_resume_at`) after health check |
| `RESOURCE_UNAVAILABLE` | Orchestrator (no sandbox capacity/GPU) | Timer or human |
| `TARGET_CONFLICT` | Gateway conflict not resolvable by Developer in budget | Human decision |
| `BUDGET_EXCEEDED` | Cost/wall-clock/modify-cycle cap | Human explicit extend or cancel |
| `SECURITY_INCIDENT`, `INTEGRITY_VIOLATION` | Gateway/Orchestrator | Human operator after review (audited) |

## 4. Diagram — complete state-transition diagram

```mermaid
stateDiagram-v2
    [*] --> INITIALIZED
    INITIALIZED --> ISSUE_DISCOVERY: T01 START
    ISSUE_DISCOVERY --> ISSUE_ANALYSIS: T02
    ISSUE_ANALYSIS --> RESEARCH_DISCOVERY: T03
    RESEARCH_DISCOVERY --> RESEARCH_ANALYSIS: T04
    RESEARCH_ANALYSIS --> FEATURE_IDEATION: T05
    FEATURE_IDEATION --> PROPOSAL_EVALUATION: T06
    PROPOSAL_EVALUATION --> FEATURE_IDEATION: T07 REVISE
    PROPOSAL_EVALUATION --> HUMAN_APPROVAL_1: T08 gate1 requested
    PROPOSAL_EVALUATION --> REJECTED: T09 no viable proposal
    HUMAN_APPROVAL_1 --> IMPLEMENTATION_PLANNING: T10 APPROVE
    HUMAN_APPROVAL_1 --> PROPOSAL_EVALUATION: T11 REJECT/RECONSIDER, T14 MODIFY plan
    HUMAN_APPROVAL_1 --> REJECTED: T12 REJECT/TERMINATE
    HUMAN_APPROVAL_1 --> FEATURE_IDEATION: T13 MODIFY proposal / new ideation
    IMPLEMENTATION_PLANNING --> DEVELOPMENT: T15
    IMPLEMENTATION_PLANNING --> PROPOSAL_EVALUATION: T16 plan incompatible
    DEVELOPMENT --> TEST_DESIGN: T17
    DEVELOPMENT --> PROPOSAL_EVALUATION: T18 architectural change
    TEST_DESIGN --> TEST_EXECUTION: T19
    TEST_EXECUTION --> IMPLEMENTATION_REVIEW: T20 QA passed
    TEST_EXECUTION --> DEVELOPMENT: T21 implementation failures
    TEST_EXECUTION --> TEST_DESIGN: T22 test defect
    IMPLEMENTATION_REVIEW --> HUMAN_APPROVAL_2: T23 gate2 requested
    IMPLEMENTATION_REVIEW --> DEVELOPMENT: T24 changes requested
    IMPLEMENTATION_REVIEW --> PROPOSAL_EVALUATION: T25 scope deviation
    HUMAN_APPROVAL_2 --> PR_READY: T26 APPROVE verified
    HUMAN_APPROVAL_2 --> DEVELOPMENT: T27 MODIFY code
    HUMAN_APPROVAL_2 --> TEST_DESIGN: T28 MODIFY tests
    HUMAN_APPROVAL_2 --> IMPLEMENTATION_PLANNING: T29 MODIFY plan
    HUMAN_APPROVAL_2 --> PROPOSAL_EVALUATION: T30 MODIFY proposal / RECONSIDER
    HUMAN_APPROVAL_2 --> REJECTED: T31 REJECT/TERMINATE
    HUMAN_APPROVAL_2 --> TEST_EXECUTION: T32 PR head changed
    PR_READY --> MERGED: T33 human merged
    PR_READY --> TEST_EXECUTION: T34 PR head changed
    PR_READY --> CANCELLED: T35 PR closed unmerged
    MERGED --> COMPLETED: T36
    note right of PR_READY: Autonomous execution stops here. No agent can merge.
    COMPLETED --> [*]
    REJECTED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

Global transitions (not drawn): **G1** any non-terminal → `CANCELLED` (authenticated human); **G2** any non-terminal → `FAILED` (unrecoverable). Suspension is an overlay (§3.4).

## 5. Transition table (Task 3.3)

Every transition is applied by `TransitionService` (the "Responsible component" is the component that supplies the trigger and evidence; the orchestrator always performs the commit). "Required artifacts" must be in status ACCEPTED (or APPROVED/SEALED where stated), hash-verified, and pinned in `transition.evidence`. A failed precondition leaves the state unchanged; the failure behavior column states what happens next. "Retry" always means §retry rules in `02_agent_execution.md`; exhaustion ⇒ `SUSPENDED(RETRY_EXHAUSTED)` with a `failure_diagnostic` artifact unless stated.

| ID | Source → Destination | Trigger | Responsible component | Required artifacts | Preconditions | Failure behavior |
|---|---|---|---|---|---|---|
| T01 | INITIALIZED → ISSUE_DISCOVERY | `START_WORKFLOW` | Orchestrator init node + Repository Snapshot Service | context artifacts (`repository_metadata`, `repository_structure`, `dependency_manifest`, `existing_methods_catalog`, `project_constraints`, `coding_standards`) | Repo reachable; `base_commit_sha` pinned; branch protection self-check passed (agent identity cannot bypass, force-push blocked); config hash recorded; budgets set; no other active workflow for repo | Transient: retry 3× with backoff, then → FAILED (`INIT_FAILED`). Protection check failure → FAILED (`UNSAFE_REPOSITORY_CONFIG`), never proceeds |
| T02 | ISSUE_DISCOVERY → ISSUE_ANALYSIS | `DISCOVERY_COMPLETE` | Issue Triager shards + merge node | `issue_shard`*, `open_issues` | ≥ `min_success_ratio` (0.5, and ≥1) of shards complete; failed shards retried; zero issues allowed with warning; **and** `code_audit_report` ACCEPTED, or audit disabled, or audit failed/exhausted (sets flag `AUDIT_UNAVAILABLE`, `12` CA-3) | Shard failure: retry shard (Triager budget). Budget exhausted below ratio → suspend. Audit failure never suspends |
| T03 | ISSUE_ANALYSIS → RESEARCH_DISCOVERY | `TRIAGE_ACCEPTED` | Issue Triager + output validator | `issue_triage_report` | Schema valid; `issues_analyzed` == issues in `open_issues` (or PARTIAL with warnings); referenced issue ids exist | Retry; exhaustion → suspend |
| T04 | RESEARCH_DISCOVERY → RESEARCH_ANALYSIS | `RESEARCH_DISCOVERY_COMPLETE` | Literature Scout shards + merge | `literature_candidates`* | Candidates deduplicated; provider coverage recorded; zero candidates allowed (flag `NO_CANDIDATES`) | Shard retry (Scout budget 3); exhaustion → suspend |
| T05 | RESEARCH_ANALYSIS → FEATURE_IDEATION | `RESEARCH_ANALYSIS_COMPLETE` | Literature Scout (fan-out + synthesis) | `paper_dossier`*, `literature_research_report` | Every candidate analyzed or skipped with reason; every paper id verified via `academic.get_paper`; `analysis_basis` recorded; no hallucinated identifiers (engine cross-check) | Retry; exhaustion → suspend |
| T06 | FEATURE_IDEATION → PROPOSAL_EVALUATION | `PROPOSALS_SUBMITTED` | Feature Proposer + splitter | `feature_proposals`, `proposal` v(n) per proposal | ≥ 1 proposal; ids ∈ allocated ids; ≥ 1 measurable acceptance criterion each; cited papers/issues exist | Retry (Proposer 2); exhaustion → suspend |
| T07 | PROPOSAL_EVALUATION → FEATURE_IDEATION | `EVALUATION_REVISE` | Evaluation Engine | `proposal_evaluation`, `proposal_score_record` | No proposal eligible for Gate 1; ≥ 1 proposal `REVISE`; `ideation_rounds < 2` | At cap → T09. Proposer retry budget is reset per ideation round |
| T08 | PROPOSAL_EVALUATION → HUMAN_APPROVAL_1 | `GATE1_REQUESTED` | Architect/Evaluator → Approval Service (seal) | `proposal_evaluation`, `proposal_score_record`, `proposal` (selected), `implementation_plan`, `decision_brief_gate1`, `approval_request` (PENDING) | Engine-recomputed score ≥ 70, recommendation APPROVE_FOR_HITL, no mandatory rejection; plan non-null; all artifacts ACCEPTED then SEALED; no other PENDING request for the workflow | Engine/agent mismatch → output rejected, Evaluator retry (2); exhaustion → suspend |
| T09 | PROPOSAL_EVALUATION → REJECTED | `NO_VIABLE_PROPOSAL` | Evaluation Engine | `proposal_evaluation`, `failure_diagnostic` | All proposals rejected (mandatory rule or score < 40), or ideation rounds exhausted | Terminal. Operator may start a new workflow with `parent_workflow_id` |
| T10 | HUMAN_APPROVAL_1 → IMPLEMENTATION_PLANNING | `GATE1_APPROVED` | Approval Service (decision) → orchestrator | `approval_decision` (APPROVE); proposal + plan become APPROVED | Valid signature; authenticated approver; bundle hash == request; artifact hashes intact; request was PENDING; nonce unused | Verification failure: decision refused, state unchanged, `security_events` entry |
| T11 | HUMAN_APPROVAL_1 → PROPOSAL_EVALUATION | `GATE1_REJECTED_RECONSIDER` | Approval Service | `approval_decision` (REJECT, RECONSIDER) | Selected proposal marked `REJECTED_BY_HUMAN` with reasons; ≥ 1 other proposal SHORTLISTED/EVALUATED; gate-1 cycles < 3 | No alternative ⇒ T12 |
| T12 | HUMAN_APPROVAL_1 → REJECTED | `GATE1_REJECTED_TERMINATE` | Approval Service | `approval_decision` | REJECT/TERMINATE, or RECONSIDER with no alternatives and no new-ideation budget | Terminal |
| T13 | HUMAN_APPROVAL_1 → FEATURE_IDEATION | `GATE1_MODIFY_PROPOSAL` / `GATE1_NEW_IDEATION` | Approval Service | `approval_decision` (MODIFY scope PROPOSAL, or REJECT with REQUEST_NEW_IDEATION), feedback in decision | Proposal gets new version on revision; gate1 slot → MODIFY_REQUESTED; fresh approval required; `ideation_rounds < 2` for new ideation; MODIFY cycles ≤ 5 | Cap reached → suspend `BUDGET_EXCEEDED` |
| T14 | HUMAN_APPROVAL_1 → PROPOSAL_EVALUATION | `GATE1_MODIFY_PLAN` | Approval Service | `approval_decision` (MODIFY scope PLAN) | Evaluator revises plan only; new plan version; fresh Gate 1 | Cap as T13 |
| T15 | IMPLEMENTATION_PLANNING → DEVELOPMENT | `PLAN_VERIFIED` | Developer (PLANNING) | `dev_task_breakdown` (plan_compatibility COMPATIBLE), initial `commit_log` | Branch exists, `base_sha` ancestor of target tip; worktree clean; gate1 APPROVED and approved plan hash matches | Retry (Developer 3); INCOMPATIBLE ⇒ T16 |
| T16 | IMPLEMENTATION_PLANNING → PROPOSAL_EVALUATION | `PLAN_INCOMPATIBLE` | Developer (BLOCKED) | `dev_task_breakdown` (INCOMPATIBLE) | Findings cite concrete repo facts; `plan_revision_cycles < 2`; gate1 → INVALIDATED, proposal/plan marked superseded for re-approval | Cap → suspend |
| T17 | DEVELOPMENT → TEST_DESIGN | `IMPLEMENTATION_COMPLETE` | Developer | `implementation_report` (ready_for_qa), `commit_log`, `git_diff_patch`, `pr_record`, `sandbox_log` | `head_sha` == remote tip == PR head; all commits recorded; self-validation unit tests PASS backed by execution ids; secret scan clean; draft PR exists with valid provenance | Retry; BLOCKED needing material change ⇒ T18 |
| T18 | DEVELOPMENT → PROPOSAL_EVALUATION | `ARCH_CHANGE_REQUIRED` | Developer (BLOCKED) → orchestrator rule check | `implementation_report` (BLOCKED, escalations) | Engine confirms change is material (public API/dependency/module outside plan); gate1 → INVALIDATED | Not material ⇒ treated as retry |
| T19 | TEST_DESIGN → TEST_EXECUTION | `TESTS_DESIGNED` | QA | `qa_test_design`, `qa_test_suite_patch` | Every approved acceptance criterion mapped to ≥ 1 test/benchmark; patch only touches test paths; applies cleanly at `head_sha` | Retry (QA 3) |
| T20 | TEST_EXECUTION → IMPLEMENTATION_REVIEW | `QA_PASSED` | QA + Developer (`integrate_tests`) + System (dependency audit) | `qa_report` (PASS or REQUIRES_REVIEW, bound to final head), benchmark artifacts if applicable, `dependency_audit_report`, `sandbox_log`* | Substages `execute → integrate_tests → verify_head → report` done; test patch committed by Developer; QA re-run at new head; `qa_report.head_sha` == PR head; benchmark comparability fingerprints equal (`08`); counts match logs | See T21/T22; environment failures retried without consuming QA budget up to 3 infra retries |
| T21 | TEST_EXECUTION → DEVELOPMENT | `QA_FAILED_IMPLEMENTATION` | QA | `qa_report` (FAIL) | ≥ 1 failure with `failure_origin=IMPLEMENTATION`; consumes one Developer retry | Developer exhausted ⇒ suspend |
| T22 | TEST_EXECUTION → TEST_DESIGN | `TEST_DEFECT` | QA | `qa_report` | All failures `TEST_DEFECT`; consumes one QA retry | QA exhausted ⇒ suspend |
| T23 | IMPLEMENTATION_REVIEW → HUMAN_APPROVAL_2 | `GATE2_REQUESTED` | Reviewer → Approval Service (seal) | `review_report`, `quality_gate_result`, `decision_brief_gate2`, `approval_request`, plus all Gate-2 roles (`03`) | Decision APPROVE_FOR_HITL; engine score ≥ 80; every quality gate PASS; no BLOCKER/CRITICAL; fresh `pr.get_status`: head == `reviewed_head_sha`, PR draft, provenance valid | Engine/agent mismatch ⇒ Reviewer retry (2) |
| T24 | IMPLEMENTATION_REVIEW → DEVELOPMENT | `REVIEW_CHANGES_REQUESTED` | Reviewer / Engine | `review_report` | Decision REQUEST_CHANGES or REJECT; consumes one Developer retry | Exhausted ⇒ suspend |
| T25 | IMPLEMENTATION_REVIEW → PROPOSAL_EVALUATION | `SCOPE_DEVIATION` | Reviewer + Engine | `review_report` (scope_compliance FAIL) | Engine confirms material deviation; gate1 → INVALIDATED; fresh Gate 1 required | Not material ⇒ T24 |
| T26 | HUMAN_APPROVAL_2 → PR_READY | `GATE2_APPROVED` | Approval Service → orchestrator | `approval_decision` (APPROVE; includes verification block) | **Live** `pr.get_status` head == `reviewed_head_sha`; all mandatory checks pass; bundle hash and artifact hashes intact; signature valid; PR still open | Head mismatch ⇒ decision refused, request SUPERSEDED, T32 |
| T27 | HUMAN_APPROVAL_2 → DEVELOPMENT | `GATE2_MODIFY_CODE` | Approval Service | `approval_decision` (MODIFY, CODE) | Gate2 → MODIFY_REQUESTED, all gate-2-bound artifacts INVALIDATED; feedback in decision; MODIFY cycles ≤ 5 | Cap ⇒ suspend `BUDGET_EXCEEDED` |
| T28 | HUMAN_APPROVAL_2 → TEST_DESIGN | `GATE2_MODIFY_TESTS` | Approval Service | `approval_decision` (MODIFY, TESTS) | As T27 | As T27 |
| T29 | HUMAN_APPROVAL_2 → IMPLEMENTATION_PLANNING | `GATE2_MODIFY_PLAN` | Approval Service | `approval_decision` (MODIFY, PLAN) | As T27; plan stays within approved proposal | If the change alters the approved plan, orchestrator routes via T30 |
| T30 | HUMAN_APPROVAL_2 → PROPOSAL_EVALUATION | `GATE2_MODIFY_PROPOSAL` / `GATE2_REJECTED_RECONSIDER` | Approval Service | `approval_decision` | Fresh Gate 1 always required; alternative exists for RECONSIDER | No alternative ⇒ T31 |
| T31 | HUMAN_APPROVAL_2 → REJECTED | `GATE2_REJECTED_TERMINATE` | Approval Service | `approval_decision` | REJECT/TERMINATE | Terminal; branch/PR left untouched for the human |
| T32 | HUMAN_APPROVAL_2 → TEST_EXECUTION | `PR_HEAD_CHANGED` | PR watcher (system) | `pr_head_observation` | Observed head ≠ `reviewed_head_sha`; request SUPERSEDED; bound artifacts INVALIDATED | – |
| T33 | PR_READY → MERGED | `PR_MERGED_BY_HUMAN` | PR watcher (read-only) | merge record from `pr.get_status` | State MERGED; `merged_by_is_agent_identity == false`; `merge_commit_sha` present | If merged by agent identity ⇒ `SECURITY_INCIDENT` suspension. If `merged_head_sha ≠ approved head` ⇒ record alert `UNAPPROVED_CONTENT_MERGED` (cannot be prevented, only detected) |
| T34 | PR_READY → TEST_EXECUTION | `PR_HEAD_CHANGED` | PR watcher | `pr_head_observation` | New head ≠ approved head; gate2 → INVALIDATED; artifacts bound to old head INVALIDATED; QA + review + Gate 2 repeat | – |
| T35 | PR_READY → CANCELLED | `PR_CLOSED_UNMERGED` | PR watcher | – | PR CLOSED without merge | Terminal |
| T36 | MERGED → COMPLETED | `FINALIZED` | Orchestrator | `workflow_summary` | Audit chain verified; artifacts archived; worktree cleaned (branch kept) | Retry; cannot fail workflow outcome |
| G1 | * → CANCELLED | `HUMAN_CANCEL` | CLI (authenticated) | – | Non-terminal; running invocations cancelled, sandboxes killed; remote branch/PR untouched | – |
| G2 | * → FAILED | `UNRECOVERABLE_ERROR`, `EXHAUSTED_AFTER_EXTENSION`, `INTEGRITY_VIOLATION_CONFIRMED`, `BUDGET_HARD_LIMIT` | Orchestrator | `failure_diagnostic` | Reason recorded in `terminal_reason` | Terminal |

**Transition rules.** (1) `TransitionService.apply` runs in one DB transaction: CAS on `state_version`, check table row, verify required artifacts and preconditions, update artifact statuses (`ACCEPTED/SEALED/APPROVED/INVALIDATED`), insert `workflow_transitions`, update `workflows`, append `audit_log`, insert outbox events. (2) Idempotent via `idempotency_key = hash(workflow_id, from_state, trigger, evidence)`. (3) Terminal states have no outgoing edges. (4) A transition requested while suspended is rejected except G1/G2. (5) Entering `HUMAN_APPROVAL_n` also requires the approval request to be PENDING and bundle hash recomputation equal.

**DEFER semantics.** `DEFER` is not a transition: decision stored, request status `DEFERRED`, workflow suspended `HUMAN_DEFERRED` in the same gate state. `workflows resume` (authenticated) creates a **new** approval request (`supersedes` = previous, same artifact hashes re-verified) — the human must decide again; nothing resumes without a new decision.

## 6. Persistence (Task 3.4)

### 6.1 Source of truth and checkpointing

* Domain tables (below) are authoritative. The LangGraph checkpoint (`PostgresSaver`) stores graph position and *references only* (artifact refs, ids); never content, secrets or tokens.
* Checkpoint after every node and before/after every interrupt. On startup, if checkpoint and `workflows` disagree, the **domain row wins**; the graph is re-entered at the node registered for `current_stage`.
* Side effects use a transactional **outbox**: intent row written in the same transaction as the state change; a dispatcher executes it with an idempotency key; completion recorded.

### 6.2 Tables

| Table | Key columns | Notes |
|---|---|---|
| `workflows` | `workflow_id` PK, `repository_id`, `current_state`, `current_stage`, `suspended`, `state_version`, `selected_proposal_id`, `state` JSONB (canonical state), timestamps | Writable only via `apply_transition()` / `set_suspension()` / `update_counters()` functions |
| `workflow_transitions` | `(workflow_id, seq)`, `transition_id` (T##), from/to, trigger, actor, `state_version_before/after`, evidence JSONB, `idempotency_key` UNIQUE | Append-only (no UPDATE/DELETE grants) |
| `suspensions` | id, workflow_id, reason, suspended_by, resumed_by, timestamps | History |
| `agent_invocations` | `invocation_id` PK, workflow, proposal, agent, mode, attempt, status (RUNNING, SUCCEEDED, FAILED, TIMED_OUT, ABANDONED, SUSPENDED), input/output artifact refs, error, usage, token `jti`, lease fence, transcript artifact | Agent execution history |
| `tool_invocations` | id, invocation_id, tool, `arguments_sha256`, status, error_code, `result_sha256`, duration, idempotency_key | Tool invocation history; append-only |
| `audit_log` | `seq` bigserial, `prev_hash`, `entry_hash`, payload | Hash chain; append-only |
| `retry_counters`, `retry_events` | `(workflow_id, component, scope_key)` | Counters + immutable event history |
| `proposals`, `proposal_versions` | proposal_id, workflow_id, status, version, artifact ref | |
| `artifact_versions`, `artifact_parents` | see `06` | Metadata only; blobs on artifact store |
| `approval_requests`, `approval_decisions`, `approvers`, `approval_nonces` | `approval_decisions.approval_id` UNIQUE | Human decisions + approval artifacts |
| `git_commits` | `(workflow_id, sha)` PK, branch, parents, tool_invocation_id, created_at | **Every commit SHA** |
| `branches`, `pull_requests`, `pr_head_observations` | branch, base_sha, pr number/url, provenance hash, head history | PR identifiers and head tracking |
| `sandbox_executions` | `execution_id` PK, profile, status, limits, usage, image digest, command hash, log artifact | |
| `test_runs`, `benchmark_runs` | run_id, execution ids, head_sha, totals, coverage / manifest ref, fingerprint, results ref | **Test and benchmark results** |
| `security_events` | id, workflow_id, severity, kind, details | |
| `idempotency_keys` | `(workflow_id, tool, key)` PK, request_hash, response | |
| `workflow_leases` | workflow_id PK, holder, fencing_token, expires_at | |
| `outbox` | id, workflow_id, intent, status, idempotency_key | |
| `langgraph.*` | checkpoint tables | Managed by library |

### 6.3 Leases and concurrency

One orchestrator worker owns a workflow via `workflow_leases` (heartbeat every 15 s, TTL 60 s). Each acquisition increments `fencing_token`; capability tokens, DB writes by workers and gateway checks carry the fence, so a zombie worker cannot act. Optimistic `state_version` prevents lost updates.

## 7. Recovery (resumability)

| Failure | Detection | Persisted state used | Recovery |
|---|---|---|---|
| Process crash / restart | Lease expiry; startup Reconciler | `workflows`, `agent_invocations`, checkpoint | Reconciler acquires leases; marks RUNNING invocations `ABANDONED` (revokes tokens, kills containers by label `imml.workflow`); re-enters the current stage idempotently; infra interruptions do **not** consume agent retries (cap 5 recoveries per stage, then suspend) |
| External API failure | Gateway `UPSTREAM_UNAVAILABLE`/`RATE_LIMITED` | `tool_invocations` | Gateway retries 3× with backoff; then agent sees `retryable` error; persistent outage ⇒ `TRANSIENT_INFRA_BACKOFF` suspension with timer |
| Agent timeout | Invocation deadline | `agent_invocations` | Invocation cancelled, status `TIMED_OUT`, **consumes** one retry; partial DRAFT artifacts ignored |
| Container failure | `INFRA_ERROR` / OOM / node loss | `sandbox_executions` | Infra failure retried (3×) without consuming code-failure budgets; `OOM_KILLED` is reported to the agent as a result |
| Application restart / deploy | As crash | As crash | Same; graceful shutdown drains and checkpoints first |
| Human approval delays (hours–months) | n/a (no timers) | `approval_requests` PENDING, checkpoint at interrupt | Process may be down; on start the interrupt is re-registered; CLI decides any time; artifacts stay sealed; pre-decision verification re-checks hashes and (Gate 2) live PR head |
| DB failover | Connection errors | Postgres durability | Retry with backoff; transitions are CAS-safe |
| Lost/corrupted checkpoint | Mismatch on load | Domain tables | Rebuild from `current_stage` registry |
| Half-written artifact | Hash mismatch or missing sidecar | `artifact_versions` row written last | Version stays DRAFT/unreferenced; atomic rename guarantees no partial content under a final name |
| Half-completed Git/PR side effect | Outbox intent without completion | `git_commits`, `branches`, `pull_requests` | Reconcile by querying remote (branch tip, PR by head branch) and completing idempotently |

### Failure and recovery flowchart

```mermaid
flowchart TD
    A[Event: error / crash / timeout / invalid output] --> B{Classify}
    B -- infrastructure transient --> C[Gateway retries with backoff x3]
    C -- recovered --> Z[Continue stage]
    C -- still failing --> D[Suspend TRANSIENT_INFRA_BACKOFF + timer]
    D --> E{Health check OK?}
    E -- yes --> Z
    E -- no, 5 cycles --> F[Suspend RESOURCE_UNAVAILABLE awaiting human]
    B -- agent failure: timeout, schema or semantic validation --> G{retries_used < max_retries?}
    G -- yes --> H[Increment counter, re-invoke with validation feedback] --> Z
    G -- no --> I[Write failure_diagnostic, suspend RETRY_EXHAUSTED]
    I --> J{Human decision}
    J -- extend once --> K[extensions_granted=1, resume] --> Z
    J -- cancel --> X[CANCELLED]
    J -- no further budget / second exhaustion --> Y[FAILED]
    B -- security or integrity --> L[Revoke tokens, suspend SECURITY_INCIDENT / INTEGRITY_VIOLATION]
    L --> M{Operator review}
    M -- cleared --> Z
    M -- confirmed --> Y
    B -- process crash --> N[Lease expires, Reconciler takes over] --> O[Abandon in-flight invocations, kill containers] --> P[Re-enter current stage idempotently] --> Z
```

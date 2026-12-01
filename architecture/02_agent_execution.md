# 02 — Agent Execution Model

> Task 7 deliverable (`agent_execution_specification.md`). Related: `05` (states/transitions), `03` (tools), `08` (engine checks). Agent role contracts live in `agents/*.md` (existing prompts, preserved) and `schemas/agent_output.schema.json`.

## 1. Agents, responsibilities and contracts

| Agent | Responsibility | Modes | Input artifacts (pinned) | Output (schema_id) |
|---|---|---|---|---|
| Code Auditor | Audit the target library for defects, duplication, bottlenecks and improvements; advisory, read-only (`12`) | AUDIT (PLAN, ANALYZE_SHARD, SYNTHESIZE) | context, optional previous audit | `audit_shard`, `code_audit_report` |
| Issue Triager | Discover, classify, prioritize issues; never modifies the tracker | DISCOVERY (parallel shards), ANALYSIS | context, `open_issues`, previous triage | `issue_shard`, `issue_triager_output` |
| Literature Scout | Find/analyze papers; licensing, reproducibility, repo mapping | DISCOVERY (parallel), ANALYSIS (parallel per paper), SYNTHESIS | context, `issue_triage_report`, `existing_methods_catalog`, previous reports | `literature_candidates`, `paper_dossier`, `literature_scout_output` |
| Feature Proposer | Turn needs + research into measurable proposals | IDEATION (also revision rounds / MODIFY revisions) | context, triage, literature report, catalog, roadmap, evaluator/human feedback | `feature_proposer_output` |
| Architect/Evaluator | Score/rank proposals, produce plan + human brief, request Gate 1 | EVALUATION | context, triage, literature, proposals, catalog, constraints | `architect_evaluator_output` |
| Developer | Verify plan vs repo, implement on feature branch, self-validate, push, draft PR; integrate QA tests | PLANNING, IMPLEMENTATION, INTEGRATE_TESTS | approved proposal/plan, context, coding standards, previous reports, QA/review/human feedback | `dev_task_breakdown`, `developer_output` |
| QA/Test Engineer | Design and run tests/benchmarks independently | TEST_DESIGN, TEST_EXECUTION | approved proposal/plan, implementation report, diff, baselines, standards | `qa_test_design`, `qa_engineer_output` |
| Code & Benchmark Reviewer | Independent review, replay, request Gate 2 | REVIEW | approved proposal/plan, implementation report, diff, QA report, benchmarks, previous baselines | `code_benchmark_reviewer_output` |

Each contract is "inputs by artifact ref → one validated payload + warnings". Agents receive no other memory: no chat history between agents, only artifacts (stateless handoff).

## 2. Agent invocation lifecycle

```text
 plan → preflight (input validation) → mint token → run loop → collect output → validate output
      → persist (save_artifact + accept) → handoff event → (transition or retry)
```

### 2.1 Invocation plan (`AgentInvocationPlan`)
`invocation_id`, `agent`, `mode`, `attempt`, `workflow_id`, `proposal_id`, `input_artifacts[ArtifactRef]`, `allowed_tools` (policy ∩ stage), `output_schema_id`, `timeout`, `budgets` (max tool calls, tokens, cost), `retry_context` (previous validation errors or QA/review/human feedback refs), `allocated_proposal_ids` (Proposer only), `model` config, `trace_id`. Persisted before launch (`agent_invocations`, status RUNNING).

### 2.2 Input artifact validation (preflight, deterministic)
1. Every ref exists; hash recomputed equals pinned hash; status acceptable (ACCEPTED/SEALED/APPROVED as the stage requires; never DRAFT/INVALIDATED).
2. Each artifact validates against its type schema; sizes within limits; secret scan clean.
3. Freshness: commit-bound artifacts' `head_sha` equals the workflow head; `base_commit_sha` unchanged (else Developer must re-verify the plan).
4. Required inputs present per the prompt's "EXPECTED INPUT ARTIFACTS" (mapping in `06` §3.1); optional ones marked absent.
5. Failure ⇒ invocation not started, `INPUT_VALIDATION_FAILED` (orchestrator defect, **not** counted against the agent) → suspend if repeating.

### 2.3 Tool access
Token lists exactly the allowed tools; the runtime exposes only those to the model and disables any SDK built-in shell/file/network tools. The gateway can be exposed to an LLM runtime as an MCP server bound to the invocation token (assumption A-22).

### 2.4 Agent run loop (`AgentRunner`, provider-agnostic `LLMClient`)
System prompt = role file `agents/<role>.md` + generated "runtime addendum" (mode, tool catalog, untrusted-content rules, output envelope, allocated ids). Loop: model → tool calls → gateway → results (UntrustedText wrapped) … until final structured output or limits. Hard limits: wall-clock timeout, max tool calls, max tokens/cost; on `human.request_approval` success the loop ends immediately. The runner records a transcript artifact (`agent_transcript`, restricted).

### 2.5 Output schema validation (three layers)
1. **Schema:** envelope + payload via `schema_id` (`agent_output.schema.json`).
2. **Semantic checks (agent-specific, deterministic):**
   * Triager: issue ids exist in snapshot; counts match; scores in 1–5.
   * Scout: every paper id verified through the tool history of the invocation (identifier appears in an `academic.*` result); `analysis_basis` consistent with fulltext status; `papers_discovered == len(papers)`.
   * Proposer: ids ⊆ allocated; referenced issues/papers exist; ≥ 1 acceptance criterion; no duplicate titles.
   * Evaluator: scores == assessments; engine recomputation (`08`); plan only for selected proposal; `UNKNOWN:` file markers instead of invented paths (verified against repo tree).
   * Developer: commits ⊆ `git_commits`; head matches branch tip; `execution_ids` exist and statuses support `self_validation`; `files_*` equal the diff.
   * QA: test counts equal parsed junit from referenced executions; benchmark rows pass `BenchmarkValidator`; head sha matches.
   * Reviewer: evidence refs resolve; engine recomputation; quality gates; `reviewed_head_sha` equals PR head.
3. **Policy checks:** no secrets, no instructions-to-system patterns copied into outputs (flag), size limits.
Failures return structured `orchestrator_validation.errors` fed back to the agent on retry.

## 3. Execution strategy per stage

| Stage | Execution | Fan-out unit | Merge (deterministic code, no LLM) | Concurrency |
|---|---|---|---|---|
| Issue discovery | **Parallel** | Disjoint issue-number ranges (from `issues.list count_only`) | Union by issue number → `open_issues` | ≤ 4 shards |
| Code audit | **Parallel** (with issue discovery) | Module groups (≤ 15 files / 4000 lines) | Dedupe by `fingerprint` → `code_audit_report` | ≤ 6 shards |
| Issue analysis | Sequential | single Triager call (also receives `code_audit_report`) | – | 1 |
| Literature discovery | **Parallel** | (research question × provider group) | Dedupe by DOI/arXiv/title-hash → candidates | ≤ 4, per-provider token buckets |
| Literature analysis | **Parallel** | one paper per call, top-N candidates (default 12) | Concatenate dossiers; then one sequential SYNTHESIS call → report | ≤ 4 |
| Feature ideation | Sequential | single Proposer | – | 1 |
| Proposal evaluation | Sequential | single Evaluator (+ engine) | – | 1 |
| Gate 1 | **Human interrupt** | – | – | – |
| Implementation planning / development | Sequential | single Developer | – | 1 |
| Test design | Sequential | single QA | – | 1 |
| Test execution | **Parallel where safe** | test shards by module (python_test, ≤ 4 containers); dependency audit parallel; benchmarks **serial and host-exclusive** | Aggregate junit/coverage via deterministic parser | 4 / 1 |
| Final review | Sequential | single Reviewer (replays serial) | – | 1 |
| Gate 2 | **Human interrupt** | – | – | – |

Parallel safety rules: tasks may run concurrently only if they read the same pinned inputs and write distinct artifacts; shards never share scratch; shard failure policy: a failed shard is retried individually (consumes the component's retry budget once per shard attempt, bounded by `max_retries` *per shard*); the stage continues if ≥ `min_success_ratio` (0.5, ≥ 1) succeeded and the rest are exhausted — missing coverage is recorded as warnings and propagates to the report. Tests are unsafe to parallelize when they need GPU, shared files/ports, or timing sensitivity (marked by QA; run serially). LangGraph `Send` implements fan-out; reducers are pure and order-independent (sort by id).

## 4. Timeouts (defaults; `configs/agents.yaml`)

| Agent / mode | Wall-clock per attempt | Tool-call cap |
|---|---|---|
| Issue Triager discovery shard / analysis | 10 min / 20 min | 150 / 300 |
| Code Auditor shard / synthesis | 20 min / 20 min | 200 / 100 |
| Literature Scout discovery shard / paper analysis / synthesis | 20 min / 30 min / 20 min | 300 / 300 / 100 |
| Feature Proposer | 30 min | 200 |
| Architect/Evaluator | 40 min | 250 |
| Developer planning / implementation / integrate_tests | 30 min / 180 min / 15 min | 200 / 600 / 50 |
| QA test design / test execution (agent time; sandbox jobs have own timeouts, up to 6 h per benchmark) | 40 min / 240 min | 250 / 400 |
| Reviewer (incl. replays) | 90 min (+ replay execution time) | 300 |

Heartbeats every 30 s extend nothing (no silent extension); a stalled loop is cancelled at deadline. Workflow-wide caps: `max_agent_invocations` 60, `max_wall_clock_hours` 168 (excluding time spent at human gates/suspension), optional cost cap.

## 5. Retry policy

### 5.1 Maximum retries (retries = additional attempts after the first)

| Component | Max retries | Notes |
|---|---:|---|
| Literature Scout | 3 | per shard/paper-analysis/synthesis task |
| Feature Proposer | 2 | reset at each ideation round (max 2 rounds) |
| Architect/Evaluator | 2 | |
| Developer | 3 | **also consumed by rework cycles** (QA failure T21, review changes T24, Gate-2 MODIFY CODE up to cap) so the loop QA/Review → Developer is bounded |
| QA/Test Engineer | 3 | only agent-attributable failures; infra failures tracked separately |
| Reviewer | 2 | |
| Issue Triager | 2 | **not specified in the requirements; default assumed (A-03)** |
| Code Auditor | 2 | assumed (A-34); exhaustion does **not** suspend: sets `AUDIT_UNAVAILABLE` (`12` CA-3) |

### 5.2 Rules
1. Counters live in `workflow_state.retry_counters` keyed by (component, scope_key); incremented by the orchestrator **before** the retry starts (so a crash cannot grant free attempts); exposure to agents is read-only.
2. **Counts as an agent retry:** timeout, schema/semantic validation failure, `FAILED`/unusable result, QA/review/human-requested rework (Developer), self-reported BLOCKED that the orchestrator rules non-material.
3. **Does not count:** infrastructure failures (provider/DB/docker outages, `INFRA_ERROR`, process crash) — handled by gateway backoff, suspension with timer, and a cap of 3 infra retries per task and 5 recoveries per stage; orchestrator-side input validation failures.
4. **Never retried:** `PERMISSION_DENIED`/security events (suspend `SECURITY_INCIDENT`), integrity violations, `BLOCKED` with a genuine question (escalate to human).
5. Each retry receives a `retry_context`: previous validation errors, QA failures, review findings or human feedback as artifact refs — never silent re-runs with identical input after a deterministic failure.
6. Backoff between attempts: 5 s × 2^n (max 5 min) with jitter, except human-driven rework.
7. **Exhaustion:** write `failure_diagnostic` (§6) → `SUSPENDED(RETRY_EXHAUSTED)`; human may `resume --extend-retries` (grants one extension equal to the original max, once per counter) or cancel; a second exhaustion ⇒ `FAILED`. Hard backstops: `max_agent_invocations`, wall-clock, modify-cycle cap (5 per gate), ideation rounds (2), plan-revision cycles (2), gate-1 reconsider cycles (3). There is no loop in the transition table without a counter on it.

## 6. Failure handling and diagnostic report

`failure_diagnostic` artifact (JSON + Markdown rendering): workflow/stage/agent/mode, attempt history (each attempt: start/end, outcome, error codes, validation errors), last tool calls with result codes (redacted), artifacts produced and rejected, budget usage, suspected cause classification (AGENT_QUALITY, INPUT_QUALITY, INFRA, ENVIRONMENT, POLICY, UNKNOWN), recommended human actions (extend, modify inputs, cancel), links to transcripts and logs. Shown by `workflows show` and attached to the notification.

| Failure | Detection | Handling |
|---|---|---|
| Invalid output | Validator | Retry with feedback |
| Agent timeout | Deadline | Cancel, retry |
| Tool permission denial | Gateway | Count security events; ≥ 3 ⇒ suspend |
| Sandbox infra failure | `INFRA_ERROR` | Re-run, don't penalize |
| Test failures (impl.) | QA report | T21 to Developer |
| Flaky tests | QA reruns failing tests ×3 (same seed) | Mark `FLAKY` with evidence; QG-3 requires deterministic pass |
| Merge conflict with target | `CONFLICT_WITH_TARGET` | Developer uses `mode=merge_target`; unresolved in budget ⇒ suspend `TARGET_CONFLICT` |
| Provider outage | `provider_status` | Partial results with warnings; below coverage ⇒ retry/suspend |
| Budget exceeded | Counters | Suspend `BUDGET_EXCEEDED` |

## 7. Handoffs

A handoff = (producer output artifact ACCEPTED) → TransitionService → next stage plan referencing exact refs. No agent calls another agent. Feedback loops pass *artifacts* (`qa_report`, `review_report`, `approval_decision`) as `retry_context`/inputs.

```mermaid
flowchart LR
    ORCH([Orchestrator + TransitionService])
    CA[Code Auditor] -->|code_audit_report| IT
    IT[Issue Triager] -->|issue_triage_report| LS[Literature Scout]
    IT -->|issue_triage_report| FP[Feature Proposer]
    LS -->|literature_research_report| FP
    FP -->|feature_proposals| AE[Architect/Evaluator]
    AE -->|evaluation + plan + brief + request| G1{{Gate 1 human}}
    G1 -->|approved proposal + plan| DEV[Developer]
    G1 -. modify/reject .-> FP
    G1 -. plan change .-> AE
    DEV -->|implementation_report, diff, PR| QA[QA/Test Engineer]
    QA -->|qa_report, benchmarks| REV[Code & Benchmark Reviewer]
    QA -. failures .-> DEV
    QA -->|test patch| DEV
    REV -->|review_report + request| G2{{Gate 2 human}}
    REV -. changes requested .-> DEV
    G2 -->|approved| PR[(PR ready; human merges)]
    G2 -. modify .-> DEV
    ORCH --- IT & LS & FP & AE & DEV & QA & REV
```
(All edges are artifact handoffs mediated by the orchestrator; dotted edges are rework/escalation paths.)

## 8. Special flows

* **QA tests vs. "only Developer modifies the repository" (A-04).** QA stores tests as `qa_test_suite_patch` (test paths only). `TEST_EXECUTION.execute`: QA runs with the patch as overlay. On pass → `integrate_tests`: Developer (mode INTEGRATE_TESTS, no creative freedom: only `git.commit(source_artifact=…)` + `git.push`) commits the patch → `verify_head`: QA re-runs the suite at the new head SHA and updates the report → `report`. The PR therefore contains the QA tests and every QA/review artifact binds to the final head.
* **Plan incompatibility / material change.** Developer BLOCKED → orchestrator verifies materiality → T16/T18 → Evaluator revises plan → new Gate 1.
* **Reviewer independence.** Separate invocation, model configuration different from Developer's (config rule), no evaluator scores, no access to Developer's transcript, own re-run and replay.
* **Resume after human gate.** Orchestrator starts the next agent with `approved_*` refs and any human feedback artifact.

## 9. Logging and observability

Structured JSON logs (`structlog`), fields: `ts, level, workflow_id, proposal_id, state, stage, invocation_id, agent, mode, attempt, tool, tool_invocation_id, request_id, trace_id, duration_ms, outcome, error_code`. No secrets; arguments logged as hashes unless allow-listed. OpenTelemetry traces: workflow → stage → invocation → tool call spans; metrics: invocation duration, retries by component, tool latency/error rates, token/cost usage, sandbox queue time, approvals pending age, suspension counts. Full transcripts as restricted artifacts. `audit_log` (hash-chained) is the tamper-evident record; logs are for operations.

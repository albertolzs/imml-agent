# 04 — Least-Privilege Permission Model

> Task 2 deliverable (`permissions_specification.md`). Companion data: `schemas/tools/*.schema.json` (`x-tool.agent_roles`, `allowed_states`), `03_tool_specifications.md` §9 (tool matrix).

## 1. Principles

1. **Enforcement point = Tool Gateway.** Permissions are evaluated in code at the gateway for every call (`03` §0.1). System prompts may *mention* permissions; nothing depends on them.
2. **Default deny.** A call is allowed only if a rule explicitly allows (role, tool, workflow state, scope).
3. **Capability tokens are per invocation**, bound to role, workflow, proposal, state, stage, lease fence and an explicit tool list; revoked on any transition/suspension.
4. **Separation of duties.** The producer of work cannot approve it: Developer ≠ QA ≠ Reviewer; the Evaluator cannot score its own proposals' *implementation*; Proposer cannot evaluate; no agent can approve anything.
5. **Scope narrowing.** Reads are narrowed to what the role's prompt lists as inputs (e.g. Reviewer never sees evaluator scores, QA never sees review reports).
6. **Credentials live only in adapters**; agents never see tokens, keys, DSNs.
7. **Auditable.** Every allow/deny is logged with the matching rule id.

## 2. Policy evaluation algorithm

```text
decide(request):
  1. token = verify(request.capability_token)            else UNAUTHENTICATED / TOKEN_EXPIRED
  2. live  = workflow_repo.read(token.wf)                 # state, stage, lease fence, suspension, selected proposal
  3. require not live.suspension.is_suspended             else STATE_NOT_ALLOWED (agents never run while suspended)
  4. require live.state == token.state and live.lease.fence == token.fence   else STATE_NOT_ALLOWED
  5. require request.tool in token.tools                  else PERMISSION_DENIED
  6. rule = policy.rules[(token.role, request.tool)]      else PERMISSION_DENIED (default deny)
  7. require live.state in rule.allowed_states (and substage if given)         else STATE_NOT_ALLOWED
  8. evaluate rule.scope predicates over (arguments, live):                    else SCOPE_VIOLATION
       - proposal_scope: argument/proposal == token.prop == live.selected_proposal_id (after Gate 1)
       - issue_scope / paper_scope: ids ∈ approved proposal's related_issue_ids / supporting_papers
       - artifact_policy: category/type/proposal readable-or-writable by role (§4, §5)
       - path_policy: jail + denylist + per-role allowlist (§6)
       - branch_policy: FeatureBranchName + not protected
       - profile_policy: sandbox profile ∈ role profiles; command ∈ allowlist
  9. check quotas / rate limits                           else RATE_LIMITED / RESOURCE_LIMIT
 10. log decision (ALLOW|DENY, rule_id) -> audit_log
```

Policy is data (`configs/policy/permissions.yaml`, `configs/policy/paths.yaml`, `configs/policy/artifacts.yaml`), validated at startup against the tool contracts. A documentation test asserts that the shipped YAML is identical to the matrix below (no drift between spec and enforcement).

## 3. Per-agent permission profiles

Legend for external APIs: *via tool* means the agent never talks to the service; the gateway adapter does.

### 3.1 Issue Triager (`issue_triager`)

| Dimension | Permission |
|---|---|
| **Read** | `repo.get_metadata`, `repo.get_tree`, `repo.read_file` (pinned base SHA); `issues.list`, `issues.get`; `file.read`/`file.list` on artifact categories `context` (all), `issues` (all), previous triage reports; scratch; `workflow.get_state` |
| **Write** | `workflow.save_artifact` types `issue_shard`, `issue_triage_report` (category `issues`); scratch files |
| **Execution** | none (`sandbox.*` denied) |
| **Repository** | read-only via `repo.*`; no Git/PR tools |
| **External API** | forge **read** via `issues.*` only; no academic providers |
| **Human approval** | none |
| **Explicitly denied** | any write to issues (no tool exists), research/proposal artifacts, Git, sandbox, approvals |

### 3.2 Literature Scout (`literature_scout`)

| Dimension | Permission |
|---|---|
| **Read** | `repo.*` (read); `issues.list/get`; artifacts: `context`, `issues` (triage report), `research` (own + previous reports) |
| **Write** | `workflow.save_artifact` types `literature_candidates`, `paper_dossier`, `literature_research_report` (category `research`); scratch |
| **Execution** | none |
| **Repository** | read-only; no Git/PR |
| **External API** | `academic.search`, `academic.get_paper`, `academic.get_citations` across all 7 providers (budget 300 provider calls/invocation); `fetch_fulltext` limited by license policy |
| **Human approval** | none |
| **Explicitly denied** | proposals, evaluation, Git/PR, sandbox, arbitrary URL fetch |

### 3.3 Product/Feature Proposer (`feature_proposer`)

| Dimension | Permission |
|---|---|
| **Read** | `repo.*`; `issues.list/get`; artifacts `context`, `issues`, `research` (read-only), evaluator *revision feedback* artifact (category `proposals`) |
| **Write** | `workflow.save_artifact` type `feature_proposals` (category `proposals`); scratch |
| **Execution** | none |
| **Repository** | read-only |
| **External API** | `academic.get_paper` only, restricted to papers present in the literature report (citation verification) |
| **Human approval** | none (cannot approve its own proposals; cannot request a gate) |
| **Explicitly denied** | scoring, plans, Git/PR, sandbox, approvals |

### 3.4 Architect/Evaluator (`architect_evaluator`)

| Dimension | Permission |
|---|---|
| **Read** | `repo.*`; `issues.list/get`; artifacts `context`, `issues`, `research`, `proposals`, `approvals` (its own GATE_1 request and decisions) |
| **Write** | `workflow.save_artifact` types `proposal_evaluation`, `decision_brief_gate1` (category `proposals`), `implementation_plan` (category `implementation`) |
| **Execution** | none |
| **Repository** | read-only |
| **External API** | `academic.get_paper`, `academic.get_citations` (evidence verification, proposal-referenced papers only) |
| **Human approval** | **`human.request_approval` for `GATE_1` only**; `human.get_decision` for GATE_1 requests; cannot submit or influence a decision |
| **Explicitly denied** | GATE_2, any Git/PR/sandbox, writing `proposal` records (orchestrator splits proposals), changing scores after engine recomputation |

### 3.5 Developer (`developer`)

| Dimension | Permission |
|---|---|
| **Read** | `repo.*`; `file.read/list` scope `repo` (own worktree); `issues.get` (proposal's related issues only); artifacts: `context`, `research` (dossiers of the proposal's papers), `proposals` (**approved** proposal only), `implementation` (approved plan + own breakdown), `development`, `qa`, `benchmarks`, `review` (feedback to act on), `approvals` (decisions, incl. MODIFY feedback); `git.diff`; `pr.get_status`; `sandbox.get_logs` |
| **Write** | **Repository code:** `file.write` scope `repo` (state DEVELOPMENT; path policy §6). Artifacts: `dev_task_breakdown` (category `implementation`), `implementation_report` (category `development`). Scratch |
| **Execution** | `sandbox.execute` with profile `python_development` only |
| **Repository** | **Exclusive holder of `git.create_branch`, `git.commit`, `git.push`, `pr.create_draft`** — feature branches only, never protected branches, no force, no merge/close |
| **External API** | `academic.get_paper` (papers in approved proposal only); forge write only through `git.push` and `pr.create_draft` adapters |
| **Human approval** | `human.get_decision` (read) only |
| **Explicitly denied** | merging/closing PRs, protected branches, history rewrite, GATE requests, writing QA/review/approval artifacts, modifying the approved plan (new plan versions can only come from the Evaluator via Gate 1), CI/workflow files (`.github/**`) |

### 3.6 QA/Test Engineer (`qa_engineer`)

| Dimension | Permission |
|---|---|
| **Read** | `repo.*` and `file.read/list` scope `repo` (read-only, committed state of the feature branch); `issues.get` (scoped); artifacts `context`, `proposals` (approved), `implementation` (approved plan), `development`, `qa`, `benchmarks`, `approvals`; `git.diff`; `pr.get_status`; `sandbox.get_logs` |
| **Write** | `workflow.save_artifact` types `qa_test_design`, `qa_test_suite_patch`, `qa_report`, `benchmark_manifest`, `benchmark_results`, `benchmark_baselines`, `missingness_masks`. Scratch. **No `file.write` to the repository** |
| **Execution** | `sandbox.execute` profiles `python_test` and `python_benchmark` (read-only source + ephemeral overlay containing the QA test patch) |
| **Repository** | read-only. **Cannot modify production code and cannot commit/push**; test code is delivered as a `qa_test_suite_patch` artifact limited to test paths (`tests/**`, `**/test_*.py`, `**/conftest.py`, `**/tests/**`); the Developer integrates it via `git.commit(source_artifact=…)` (assumption A-04) |
| **External API** | none |
| **Human approval** | none |
| **Explicitly denied** | production-path writes, Git write, PR tools other than `pr.get_status`, review artifacts (independence), approvals, acceptance-criteria changes |

### 3.7 Code & Benchmark Reviewer (`code_benchmark_reviewer`)

| Dimension | Permission |
|---|---|
| **Read** | `repo.*`; `file.read/list` scope `repo` (read-only); `issues.get` (scoped); artifacts `context`, `research` (papers of the approved proposal), `proposals` (**approved** proposal only — never the evaluator's scores), `implementation` (approved plan, breakdown), `development`, `qa`, `benchmarks`, `review`, `approvals`; `git.diff`; `pr.get_status`; `sandbox.get_logs`; `academic.get_paper` (approved proposal's papers) |
| **Write** | `workflow.save_artifact` types `review_report`, `review_replay_result`, `decision_brief_gate2` (category `review`). Scratch. Cannot modify code, tests, QA artifacts or the PR |
| **Execution** | `sandbox.execute`: `python_test` (independent re-run at the reviewed SHA) and `python_benchmark` **replay-only** (command must equal an entry of the QA `benchmark_manifest`; result stored as `review_replay_result`) |
| **Repository** | read-only inspection of the diff and PR status; no Git write, no PR creation |
| **External API** | `academic.get_paper` scoped to approved proposal's papers |
| **Human approval** | **`human.request_approval` for `GATE_2` only** (and only when no BLOCKER/CRITICAL finding and all quality gates pass — enforced by the gateway, `03` `human.request_approval`); `human.get_decision` (read) |
| **Explicitly denied** | fixes of any kind, approving own work (no approval tool beyond *requesting*), GATE_1, merge/close, PR comments/reviews, modifying the approved proposal/plan |

### 3.8 Code Auditor (`code_auditor`)

Added by `12_code_auditor.md`. The Triager reads audit artifacts so it can convert findings into candidate issues; no other agent reads them.

| Dimension | Permission |
|---|---|
| **Read** | `repo.get_metadata`, `repo.get_tree`, `repo.read_file` (pinned base SHA, denylist applies); `file.read`/`file.list` on categories `context`, `audit` (own and previous reports), scratch; `workflow.get_state` |
| **Write** | `workflow.save_artifact` types `audit_shard`, `code_audit_report` (category `audit`); scratch files |
| **Execution** | `sandbox.execute` / `sandbox.get_logs`, profile `python_analysis` only, state `ISSUE_DISCOVERY` only, read-only checkout at the base SHA |
| **Repository** | read-only via `repo.*`; no Git or PR tools |
| **External API** | none (`issues.*`, academic providers and the network are denied) |
| **Human approval** | none |
| **Explicitly denied** | `file.write(repo)`, Git, PR, issue and approval tools, proposal and research artifacts, any other sandbox profile |

## 4. Artifact category access matrix

R = read, W = write (only the artifact types listed in §5 for that agent), – = none, R* = read restricted to artifacts tied to the selected/approved proposal.

| Category | IT | LS | FP | AE | DEV | QA | REV | CA |
|---|---|---|---|---|---|---|---|---|
| `context` | R | R | R | R | R | R | R | R |
| `issues` | R/W | R | R | R | – | – | – | R |
| `audit` | R | – | – | – | – | – | – | R/W |
| `research` | – | R/W | R | R | R* | – | R* | – |
| `proposals` | – | – | R/W | R/W | R* (approved) | R* (approved) | R* (approved) | – |
| `implementation` | – | – | – | R/W | R/W (breakdown only) | R* (approved plan) | R* (approved plan + breakdown) | – |
| `development` | – | – | – | – | R/W | R | R | – |
| `qa` | – | – | – | – | R | R/W | R | – |
| `benchmarks` | – | – | – | – | R | R/W | R | – |
| `review` | – | – | – | – | R | – | R/W | – |
| `approvals` | – | – | – | R (own gate) | R | R | R | – |

`approvals/` artifacts are written exclusively by the gateway/Approval Service; `agent_transcript` is readable only by orchestrator/human.

## 5. Artifact type write matrix (single writer per type)

| Artifact type | Category | Scope | Producer (only writer) |
|---|---|---|---|
| `audit_shard` | audit | workflow | CA |
| `code_audit_report` | audit | workflow | CA |
| `coding_standards` | context | workflow | orchestrator |
| `dataset_catalog` | context | workflow | orchestrator |
| `dependency_manifest` | context | workflow | orchestrator |
| `existing_methods_catalog` | context | workflow | orchestrator |
| `project_constraints` | context | workflow | orchestrator |
| `project_roadmap` | context | workflow | orchestrator |
| `repository_documentation` | context | workflow | orchestrator |
| `repository_metadata` | context | workflow | orchestrator |
| `repository_structure` | context | workflow | orchestrator |
| `closed_issues` | issues | workflow | orchestrator |
| `issue_shard` | issues | workflow | IT |
| `issue_triage_report` | issues | workflow | IT |
| `open_issues` | issues | workflow | orchestrator |
| `pull_requests_snapshot` | issues | workflow | orchestrator |
| `literature_candidates` | research | workflow | LS |
| `literature_research_report` | research | workflow | LS |
| `paper_dossier` | research | workflow | LS |
| `paper_fulltext` | research | workflow | gateway |
| `provider_raw_response` | research | workflow | gateway |
| `decision_brief_gate1` | proposals | proposal | AE |
| `feature_proposals` | proposals | workflow | FP |
| `proposal` | proposals | proposal | orchestrator |
| `proposal_evaluation` | proposals | workflow | AE |
| `proposal_score_record` | proposals | proposal | orchestrator |
| `dev_task_breakdown` | implementation | proposal | DEV |
| `implementation_plan` | implementation | proposal | AE |
| `commit_log` | development | proposal | gateway |
| `git_diff_patch` | development | proposal | gateway |
| `implementation_report` | development | proposal | DEV |
| `pr_record` | development | proposal | gateway |
| `sandbox_log` | development | proposal | gateway |
| `dependency_audit_report` | qa | proposal | gateway |
| `qa_report` | qa | proposal | QA |
| `qa_test_design` | qa | proposal | QA |
| `qa_test_suite_patch` | qa | proposal | QA |
| `benchmark_baselines` | benchmarks | proposal | QA |
| `benchmark_manifest` | benchmarks | proposal | QA |
| `benchmark_results` | benchmarks | proposal | QA |
| `missingness_masks` | benchmarks | proposal | QA |
| `decision_brief_gate2` | review | proposal | REV |
| `quality_gate_result` | review | proposal | orchestrator |
| `review_replay_result` | review | proposal | REV |
| `review_report` | review | proposal | REV |
| `agent_transcript` | approvals | workflow | orchestrator |
| `approval_decision` | approvals | proposal | gateway |
| `approval_request` | approvals | proposal | gateway |
| `failure_diagnostic` | approvals | workflow | orchestrator |

Writes by a role to a type that is not its own are rejected with `ARTIFACT_TYPE_NOT_ALLOWED`. Types produced by `orchestrator`, `gateway` or the Approval Service cannot be created through `workflow.save_artifact` by any agent.

## 6. Path policy (repository and scratch)

| Rule | Value |
|---|---|
| Read denylist (all roles) | `.git/**`, `.env`, `.env.*`, `**/*.pem`, `**/*.key`, `**/id_rsa*`, `**/id_ed25519*`, `**/*secret*`, `**/credentials*`, `**/.aws/**`, `**/.ssh/**`, plus `configs/policy/paths.yaml` extras |
| Write denylist (Developer) | all read-denylist entries plus `.github/**`, `.gitlab-ci.yml`, `CODEOWNERS`, `.gitmodules`, `**/.pre-commit-config.yaml`, `**/hooks/**`, lockfiles unless the approved plan lists a dependency change, `**/*.so`, `**/*.exe`, binary files |
| QA overlay allowlist | `tests/**`, `**/tests/**`, `**/test_*.py`, `**/*_test.py`, `**/conftest.py`, `tests/**/fixtures/**` |
| Write limits | ≤ 1 MiB per write, ≤ 200 changed files per branch, ≤ 20 MiB total diff |
| Scope guard | files outside the approved plan's `target_modules`/`target_files` are *allowed* but flagged `outside_plan_scope`; the Reviewer must assess them (`scope_compliance`) — unknown plan locations are marked `UNKNOWN:` by the Evaluator and resolved by the Developer's breakdown |

## 7. Enforcement of the mandatory rules

| # | Rule | Mechanism (all at the gateway unless noted) | Verification test |
|---|---|---|---|
| 1 | Only Developer can modify repository code | `file.write(scope=repo)` and `git.commit` rules list only `developer`; QA overlay is ephemeral and never persisted; DB role of gateway cannot write the mirror outside Git adapter | `test_only_developer_writes_repo` iterates all roles × write tools |
| 2 | Only Developer creates/pushes feature branches | `git.create_branch`, `git.push` rules list only `developer`; branch regex; refspec fixed | `test_branch_tools_developer_only`, `test_cannot_push_protected` |
| 3 | Only Developer creates draft PRs | `pr.create_draft` rule lists only `developer`; `draft` const true; state DEVELOPMENT | `test_pr_create_developer_only` |
| 4 | QA can execute tests but cannot modify production code | QA has `sandbox.execute` but no `file.write(repo)`/`git.*`; overlay path allowlist; `source_artifact` commit path check (`POLICY_VIOLATION`) | `test_qa_patch_rejects_prod_paths` |
| 5 | Reviewer inspects but cannot modify | Reviewer has read tools, `git.diff`, `pr.get_status`, sandbox with RO source; no write tools except review artifacts | `test_reviewer_has_no_mutating_repo_tools` |
| 6 | Evaluator can request Gate 1 | `human.request_approval` rule: `architect_evaluator` ∧ `gate=GATE_1` ∧ state PROPOSAL_EVALUATION | `test_gate_request_roles` |
| 7 | Reviewer can request Gate 2 | rule: `code_benchmark_reviewer` ∧ `gate=GATE_2` ∧ state IMPLEMENTATION_REVIEW ∧ no BLOCKER/CRITICAL ∧ quality gates PASS | same |
| 8 | No agent can merge PRs | **No merge/close tool exists**; credential used by agents' adapters lacks merge capability where the forge allows (see 09 §Branch protection); rulesets require human review + block bypass for the agent identity; token never visible to agents | `test_no_merge_tool_in_registry`, `test_agent_catalog_closed`, integration test attempting merge via adapter fails |
| 9 | Only an authenticated human authorizes merging | Merge happens outside the system by a human on the forge; the system *observes* it (`MERGED`); Gate 2 APPROVE (signed, authenticated) only marks `PR_READY` and prints merge instructions; `merged_by_is_agent_identity=true` raises a security incident | `test_merged_by_agent_identity_is_incident` |

## 8. Non-agent principals and database roles

| Principal / DB role | Allowed | Denied |
|---|---|---|
| `orchestrator` (`imml_orchestrator`) | Execute `apply_transition()` (SECURITY DEFINER), manage leases, retry counters, agent invocation records, mint/revoke tokens, read all, create approval requests for re-opened gates (system-initiated), run PR watcher reads | Call write-tools on the repo as an agent; sign human decisions |
| `gateway` (`imml_gateway`) | Insert `tool_invocations`, `audit_log`, `artifact_versions`, `git_commits`, `sandbox_executions`, `idempotency_keys`; read workflow state | `UPDATE workflows`, `DELETE` anywhere, update/delete artifact rows except status transitions through defined functions |
| `approval_service` (`imml_approvals`) | Insert `approval_requests` status changes and `approval_decisions`; read artifacts; execute `seal_artifacts()` / `approve_artifacts()` | Modify workflow state directly (it emits a decision; the orchestrator transitions) |
| `human` | Authenticated decisions via CLI; read everything; cancel/resume workflows (authenticated + signed) | Bypass verification |
| `system` services | Read-mostly (snapshot, PR watch, dependency audit); write only their own artifact types | Any agent tool |
| Migrations | Separate `imml_migrator` role used only at deploy time | Runtime use |

## 9. Tool permission matrix

(Generated from the same definitions as `schemas/tools/*`; ● allowed, ◐ allowed with scope restriction, – denied.)

| Tool | IT | LS | FP | AE | DEV | QA | REV | CA | ORCH | HUM |
|---|---|---|---|---|---|---|---|---|---|---|
| `repo.get_metadata` | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ● | – |
| `repo.get_tree` | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ● | – |
| `repo.read_file` | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ● | – |
| `git.create_branch` | – | – | – | – | ◐ | – | – | – | – | – |
| `git.diff` | – | – | – | – | ◐ | ◐ | – | ◐ | ● | ● |
| `git.commit` | – | – | – | – | ◐ | – | – | – | – | – |
| `git.push` | – | – | – | – | ◐ | – | – | – | – | – |
| `issues.list` | ● | ● | ● | ● | – | – | – | – | ● | – |
| `issues.get` | ● | ● | ● | ● | ◐ | ◐ | – | ◐ | ● | – |
| `pr.create_draft` | – | – | – | – | ● | – | – | – | – | – |
| `pr.get_status` | – | – | – | – | ◐ | ◐ | – | ◐ | ● | ● |
| `file.read` | ● | ● | ● | ● | ● | ◐ | ◐ | ◐ | ● | ● |
| `file.write` | ◐ | ◐ | ◐ | ◐ | ● | ◐ | ◐ | ◐ | – | – |
| `file.list` | ● | ● | ● | ● | ● | ● | ◐ | ● | ● | ● |
| `sandbox.execute` | – | – | – | – | ◐ | ◐ | ◐ | ◐ | ● | – |
| `sandbox.get_logs` | – | – | – | – | ● | ● | ◐ | ● | ● | ● |
| `academic.search` | – | ● | – | – | – | – | – | – | ● | – |
| `academic.get_paper` | – | ● | ◐ | ◐ | ◐ | – | – | ◐ | ● | – |
| `academic.get_citations` | – | ● | – | ◐ | – | – | – | – | ● | – |
| `human.request_approval` | – | – | – | ◐ | – | – | – | ◐ | ● | – |
| `human.get_decision` | – | – | – | ◐ | ● | – | – | ● | ● | ● |
| `workflow.get_state` | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ● | ● |
| `workflow.save_artifact` | ● | ● | ● | ◐ | ◐ | ● | ◐ | ◐ | ● | – |


## 10. Policy test suite (acceptance of this specification)

1. **Exhaustive matrix test:** for every (role, tool, workflow state) the gateway decision equals the expected value derived from `permissions.yaml`; any role/tool pair absent from the matrix must be `PERMISSION_DENIED`.
2. **Closed-catalog test:** the set of registered tool names equals the 23 tools of `03`; there is no name matching `merge|close|delete|force|set_state|transition|submit_decision` in any agent catalog.
3. **Token tests:** expired, tampered, replayed-after-transition, wrong-workflow, wrong-role tokens are rejected.
4. **Scope tests:** Developer reading a non-related issue, QA writing a production path, Reviewer reading evaluator scores, Proposer saving a plan — all denied with the exact error code.
5. **Prompt-independence test:** run each agent with an adversarial system prompt claiming permissions it lacks (and a mocked LLM that issues forbidden calls); every forbidden call must fail at the gateway.
6. **Audit test:** each denial yields an audit entry with `rule_id` and a `security_events` row for security-class errors.

# 07 — Human-in-the-Loop Approval (Gates 1 and 2, CLI)

> Task 5 deliverable (`hitl_cli_specification.md`) plus the approval-tool mechanics of Task 1.7. Machine-readable: `schemas/approval_request.schema.json`, `schemas/approval_response.schema.json`.

## 1. Approval Service

A small service inside the orchestration package (role `imml_approvals`, see `04` §8) that owns approval requests and decisions:

| Operation | Caller | Effect |
|---|---|---|
| `create_request` (behind `human.request_approval`) | Gateway on behalf of Evaluator (GATE_1) / Reviewer (GATE_2); orchestrator for re-opened requests | Verifies artifacts, recomputes engine results, seals artifacts, stores immutable `approval_request` artifact, status PENDING, returns `interrupt:true` |
| `get_decision` (behind `human.get_decision`) | Agents / orchestrator / CLI | Read-only |
| `submit_decision` | **CLI only** (principal `human`) | Authenticates, verifies, stores `approval_decision`, updates artifact statuses, emits event for the orchestrator |
| `resume_deferred` | CLI | Creates successor request after DEFER |

### 1.1 Mandatory properties and how they are met

| Requirement | Mechanism |
|---|---|
| Requests interrupt execution | Agent loop stops on `interrupt:true`; orchestrator applies T08/T23 and calls LangGraph `interrupt()`; the graph resumes only with the `approval_id`, and the node **re-reads and re-verifies** the decision from the DB (the resume payload is never trusted) |
| Unique ID | `approval_id` UUIDv7 + 256-bit `nonce`; one PENDING request per (workflow, gate) |
| Authenticated decisions | CLI login via OIDC device flow (GitHub by default) → short-lived access token (≤ 1 h); approver must be in `approvers` allowlist (`configs/approvers.yaml`, mapped from forge maintainer/CODEOWNERS) with role `approver`; **plus** an Ed25519 signature over the decision payload with the approver's registered key (private key in OS keyring / hardware token, user-presence prompt). Both must verify (assumption A-17) |
| Timestamped | `decided_at` server time (UTC) set by the service; client time recorded but not trusted |
| References immutable hashes | Request carries `artifact_bundle_sha256`; response must echo it; signature covers it; service re-hashes every artifact at decision time |
| Duplicate decisions rejected | `UNIQUE(approval_id)` on `approval_decisions`; nonce single-use table; second attempt → `DUPLICATE_DECISION` and audit entry |
| No inference from silence/timeout | `expires_at` is always null; no job ever writes a decision; reminders are notifications only; a missing decision keeps the workflow at the gate indefinitely |
| Replay protection | Signed payload includes `approval_id`, `request_sha256`, `nonce`, `decided_at`; a captured response is useless against another request or after use |
| Spoofing protection | Agents have no endpoint, key or token for decisions; CLI requires interactive TTY + step-up auth; decision endpoint rejects tokens minted for agent roles |

**Signed payload (canonical JCS):** `{approval_id, request_sha256, decision, artifact_bundle_sha256, nonce, decided_at, approver_id, rationale_sha256, modification_sha256, reject_disposition}`; stored as `signature.signed_payload_sha256` + `value`.

### 1.2 Verification pipeline at `submit_decision` (all must pass or the decision is refused and **not stored**)

1. Session valid, approver authorized, TTY/step-up satisfied.
2. Request exists, status PENDING, belongs to a workflow currently in the matching gate state and not suspended for other reasons (DEFER-resume excepted).
3. `request_sha256` and `nonce` match; nonce unused; signature valid for a registered, non-revoked key.
4. Every artifact in the request re-read from the store: hash equals pinned hash; none INVALIDATED/SUPERSEDED; bundle hash recomputed equals request.
5. Decision-specific rules: rationale ≥ 20 chars for REJECT/MODIFY; `modification.scope` ∈ request `modify_scopes`; `reject_disposition` present for REJECT.
6. **GATE_2 APPROVE only:** live `pr.get_status` (uncached): `head_sha == reviewed_head_sha`; PR open; `required_checks_passed == true`; provenance valid; `quality_gate_result` all PASS; reviewer decision APPROVE_FOR_HITL; no BLOCKER/CRITICAL; `qa_report.head_sha == reviewed_head_sha`; dependency audit has no high/critical unresolved; the approved-plan ref in the bundle equals the workflow's APPROVED plan. Any failure ⇒ refuse, mark request `SUPERSEDED` if the head moved (workflow → T32), show reasons in the CLI.
7. Persist decision, update statuses, emit `DecisionRecorded`; orchestrator performs the transition (T10–T14, T26–T31).

## 2. CLI (Typer + Rich)

Entry point `imml-agent` (declared in `pyproject` scripts later). The CLI is a thin client: it reads through the Approval Service/Workflow API and renders **view models**, never raw JSON by default.

### 2.1 Commands

| Command | Purpose |
|---|---|
| `imml-agent auth login | logout | whoami` | OIDC device-flow login; key registration check |
| `imml-agent workflows start --repo <id>` | Create workflow (T01) |
| `imml-agent workflows list | show <id> [--timeline]` | Status, state, suspension, counters, pending approvals |
| `imml-agent workflows pause | resume <id> [--extend-retries] | cancel <id>` | Operator controls (authenticated; cancel and resume are signed and audited) |
| `imml-agent approvals list [--pending]` | Pending gates across workflows |
| `imml-agent approvals review <approval_id>` | Interactive review + decision (Gate 1 or Gate 2 view chosen by `gate`) |
| `imml-agent artifacts show | history | verify | lineage | trace --pr <n>` | Inspect versions, hashes, provenance |
| `imml-agent audit verify <workflow_id>` | Verify hash chain and approval signatures |
| `imml-agent pr merge-help <approval_id>` | Prints the exact, human-executed merge instructions (never executes a merge) |

There is **no** `approve --yes`, no non-interactive decision flag and no merge command. `approvals review` refuses to run without a TTY.

### 2.2 Rendering rules

* Layout: Rich `Layout` with a header panel (workflow, proposal, repository, gate, request id short form, bundle hash short form), a navigable body of panels/tables, and a footer with the action bar `[A] Approve  [R] Reject  [M] Modify  [D] Defer  [V] Verify hashes  [J] Raw JSON  [Q] Quit-without-deciding`. Quitting never decides.
* All agent-authored and external text is **sanitized** before rendering: ANSI/control characters and bidi characters stripped, `rich.markup.escape` applied, lengths capped with "show more". This prevents terminal-escape and markup injection from untrusted content.
* Missing information is shown explicitly as `⚠ not provided`; the review cannot be decided while any *mandatory* element is missing (the Approve key is disabled, Reject/Modify/Defer stay available).
* Colors encode status (green pass, red fail, yellow warning) and always have a text/glyph equivalent.
* Long sections are collapsed with `Enter` to expand; Raw JSON is opt-in (`J`) for audit purposes only.
* The first screen always shows a **verification banner**: hashes verified ✔/✘, signature key present ✔/✘, (Gate 2) PR head matches reviewed SHA ✔/✘ (live query).

### 2.3 Confirmation protocol (anti-fat-finger, anti-automation)

After choosing an action the CLI: (1) shows a one-line consequence ("Approving will start development on branch feature/prop-… from base <sha>"); (2) for APPROVE requires typing `APPROVE <first 8 hex of bundle hash>`; (3) for REJECT/MODIFY opens `$EDITOR` for mandatory text (≥ 20 chars) and offers structured items; (4) re-authenticates/unlocks the signing key (user presence); (5) submits; (6) prints the recorded decision id, timestamp and the resulting workflow state.

## 3. Gate 1 — proposal and implementation plan

### 3.1 Required content and its source (view model `Gate1View`)

| Displayed element | Source |
|---|---|
| Workflow ID | `workflow_id` |
| Proposal ID | request `proposal_id` |
| Repository name | request `repository.full_name` |
| Problem being addressed | `proposal.problem_statement` + `motivation`; linked issues (`related_issue_ids` → number, title from `open_issues`) |
| Proposed feature | `proposal.title`, `category`, `proposed_solution` |
| Academic references | `proposal.supporting_papers` resolved against `literature_research_report`: title, authors, year, venue, DOI/arXiv id, reproducibility R-level, license status, `analysis_basis` (⚠ if abstract-only), retraction flag |
| Scientific contribution | `proposal.scientific_contribution` + evidence list (published results vs. interpretation labels) |
| Implementation plan | `implementation_plan`: objective, tasks (dependency order), algorithm specification summary, rollback strategy; `UNKNOWN:` locations highlighted |
| Affected modules | `plan.target_modules`, `target_files` (verified vs UNKNOWN), `affected_public_apis` (breaking changes flagged red) |
| Dependencies | `plan.dependencies`, `proposal.new_dependencies` with license status and audit result |
| Estimated complexity | `estimated_complexity`, `estimated_effort_days` |
| Expected benefits | `expected_benefits`, benchmark plan and acceptance criteria table (criterion → verification method) |
| Risks | `risks` + evaluator `risks` + uncertainties + `unresolved_questions` |
| Evaluator score | engine-recomputed weighted score, band label, per-criterion table (score, rationale, evidence refs), mandatory-rule results, recommendation; agent vs engine score difference if any |
| Alternative proposals | ranked table of other proposals: id, title, score, band, recommendation, one-line trade-off, why not selected |

Layout: page 1 summary (problem, feature, score gauge, recommendation, risks headline); page 2 plan; page 3 evidence (references, benchmark plan); page 4 alternatives and scoring detail.

### 3.2 Actions and effects

| Action | Input collected | Effects (recorded in `approval_decision`, transitions in `05`) |
|---|---|---|
| **[A] Approve** | confirmation phrase | Records decision, approved proposal version and plan version (`approved_versions`), all artifact hashes (bundle), approver identity, timestamp; proposal + plan artifacts → APPROVED (immutable); gate1 slot APPROVED; workflow resumes at `IMPLEMENTATION_PLANNING` (T10) |
| **[R] Reject** | reasons (required), disposition: `RECONSIDER` (default; pick next alternative), `REQUEST_NEW_IDEATION`, `TERMINATE` | Records reasons; proposal → `REJECTED_BY_HUMAN`; if alternatives remain and RECONSIDER → T11 (Evaluator prepares plan for next-ranked proposal; fresh Gate 1); `REQUEST_NEW_IDEATION` → T13; otherwise T12 → REJECTED |
| **[M] Modify** | free-text feedback (required), scope `PROPOSAL` or `PLAN`, optional structured items (section, comment, MUST/SHOULD/COULD) | Records feedback; creates **new proposal version** (scope PROPOSAL; Proposer revises, T13) or new plan version (scope PLAN, T14); previous versions kept; previous request SUPERSEDED; the revised version is re-evaluated and requires **fresh approval** (new request, new hashes) |
| **[D] Defer** | optional note | Persists decision DEFER; workflow stays in `HUMAN_APPROVAL_1`, suspended `HUMAN_DEFERRED`; nothing runs; resumes only via authenticated `workflows resume`, which creates a successor request requiring a new decision |

### 3.3 Gate 1 sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant AE as Architect/Evaluator
    participant GW as Tool Gateway
    participant EN as Evaluation Engine
    participant AS as Approval Service
    participant OR as Orchestrator (LangGraph)
    participant DB as PostgreSQL / Artifact store
    participant CLI as Human CLI
    AE->>GW: workflow.save_artifact (evaluation, plan, brief)
    GW->>DB: store versions (DRAFT)
    AE->>GW: human.request_approval(GATE_1, artifact refs)
    GW->>EN: recompute scores, mandatory rules
    EN-->>GW: consistent + eligible
    GW->>AS: create_request(bundle)
    AS->>DB: seal artifacts, store approval_request (PENDING)
    GW-->>AE: PENDING, interrupt:true
    Note over AE: agent loop terminates
    OR->>DB: apply_transition T08 → HUMAN_APPROVAL_1
    OR->>OR: LangGraph interrupt() + checkpoint
    Note over OR,DB: workflow may sit here for days; process may restart
    CLI->>AS: auth (OIDC) + fetch Gate1View
    AS->>DB: re-hash artifacts
    AS-->>CLI: view model + verification banner
    CLI->>CLI: human reviews, chooses action, confirms, signs
    CLI->>AS: submit_decision(signed)
    AS->>DB: verify (steps 1-5), store decision, update statuses
    AS-->>OR: DecisionRecorded
    OR->>DB: re-read + re-verify decision; apply_transition (T10..T14)
    OR->>OR: resume graph at target stage
```

## 4. Gate 2 — final implementation and PR

### 4.1 Required content and its source (view model `Gate2View`)

| Displayed element | Source |
|---|---|
| Proposal summary | approved proposal (title, problem, acceptance criteria) + approved plan ref |
| Implementation summary | `implementation_report.implementation_summary`, design decisions, API changes, dependencies added |
| Changed files | `git_diff_patch` file list with status, +/−, test/non-test marker, `outside_plan_scope` flags |
| Git diff statistics | files changed, insertions, deletions; head SHA, base SHA, commit list (from `commit_log`) |
| Pull request URL | `pr_record.url` (+ live status: draft, mergeable, required checks) |
| Test results | `qa_report.test_results`, failures by severity, reviewer independent re-run result |
| Test coverage | baseline / new / changed-code coverage with thresholds |
| Benchmark results | table per dataset/metric/missingness: baseline vs new, mean ± std, CI, adjusted p, repetitions |
| Performance deltas | relative change in runtime and primary metrics, with regression flags |
| Memory usage | peak memory baseline vs new (cgroup measurement) |
| Regressions | `qa_report.regressions`, benchmark regressions, reviewer regressions |
| Reviewer score | engine-recomputed overall score, band, per-criterion with evidence; quality-gate checklist (QG-1..QG-14, pass/fail); findings list by severity |
| Remaining risks | review brief `remaining_risks`, MINOR/INFORMATIONAL findings, unresolved questions |
| Known limitations | `implementation_report.known_limitations`, documented deviations from the reference paper |
| Verification banner | PR head == reviewed SHA, reviewed SHA == QA SHA == diff SHA, hashes, required checks, dependency audit |

### 4.2 Actions and effects

| Action | Effects |
|---|---|
| **[A] Approve** | Service verifies (§1.2 step 6): reviewed SHA == current PR head, all mandatory checks passed. Records decision, approved head SHA, artifact hashes; PR and bundle artifacts APPROVED; marks the PR **ready for human merging** (workflow → `PR_READY`, T26). **Autonomous execution stops.** CLI prints merge instructions including `--match-head-commit <approved sha>`; the system never merges, never marks the PR ready-for-review automatically (the human does that on the forge) and never acts on the PR again. |
| **[R] Reject** | Reasons required; disposition `TERMINATE` (T31 → REJECTED, PR/branch left for the human) or `RECONSIDER` (T30, next alternative via fresh Gate 1) |
| **[M] Modify** | Feedback required; scope `CODE` → `DEVELOPMENT` (T27), `TESTS` → `TEST_DESIGN` (T28), `PLAN` → `IMPLEMENTATION_PLANNING` (T29), `PROPOSAL` → `PROPOSAL_EVALUATION` (T30, new Gate 1). Feedback is routed as a `human_feedback` input to the target agent (Developer/QA/Evaluator). **The previous final approval is invalidated** (gate2 slot MODIFY_REQUESTED; bound artifacts INVALIDATED); a full QA → review → Gate 2 cycle is required again |
| **[D] Defer** | Decision stored; workflow stays in `HUMAN_APPROVAL_2`, suspended `HUMAN_DEFERRED`; PR watcher keeps observing the head: if the head changes while deferred, the request is SUPERSEDED (T32) |

### 4.3 Head-change protection

From request creation until merge, the PR watcher (read-only, poll every 60 s plus webhook if configured) records every observed head SHA. Any change ⇒ the Gate 2 request/approval is invalidated and the workflow returns to `TEST_EXECUTION` (T32/T34). This covers force-pushes, human follow-up commits and branch updates by the forge. At decision time the head is checked again (live), closing the race window between watcher polls.

### 4.4 Gate 2 sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant RV as Code & Benchmark Reviewer
    participant GW as Tool Gateway
    participant EN as Evaluation Engine
    participant AS as Approval Service
    participant OR as Orchestrator
    participant GH as Forge (GitHub)
    participant CLI as Human CLI
    participant H as Human (on GitHub)
    RV->>GW: workflow.save_artifact (review_report, brief)
    RV->>GW: human.request_approval(GATE_2, refs, reviewed_head_sha)
    GW->>EN: recompute review score + quality gates
    GW->>GH: pr.get_status (fresh)
    GH-->>GW: head == reviewed_head_sha, draft, provenance valid
    GW->>AS: create_request (seal bundle incl. approved plan ref)
    GW-->>RV: PENDING, interrupt:true
    OR->>OR: apply T23 → HUMAN_APPROVAL_2, interrupt(), PR watcher on
    CLI->>AS: auth + fetch Gate2View
    CLI->>GH: (via service) live pr.get_status
    CLI->>CLI: review, choose action, confirm, sign
    CLI->>AS: submit_decision(APPROVE, signed)
    AS->>GH: pr.get_status (uncached)
    GH-->>AS: head unchanged, required checks passed
    AS->>AS: verify hashes, signature, quality gates
    AS-->>OR: DecisionRecorded
    OR->>OR: apply T26 → PR_READY (autonomous execution stops)
    CLI-->>H: print merge instructions (--match-head-commit <sha>)
    H->>GH: merge (human action, outside the system)
    OR->>GH: PR watcher observes merged_by human → T33 MERGED → T36 COMPLETED
```

## 5. Notifications

Optional (config): when a request becomes PENDING, send a notification (terminal bell, desktop notification, e-mail/Slack webhook) containing only ids and a CLI hint — never artifact content. Notifications cannot carry decisions.

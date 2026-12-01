# imml-agent — Architecture Documentation Index

Specification only. **No application code has been written**; the repository contains documents, JSON Schemas and nothing executable. Design target: a multi-agent system with a central Tool Gateway, orchestrated by LangGraph on PostgreSQL, with two mandatory human approval gates and no autonomous merge.

## 1. Documents (Task 11 layout) and mapping to per-task deliverable names

| File | Task deliverable name |
|---|---|
| `01_system_architecture.md` | (overview, dependency map, preserved decisions) |
| `02_agent_execution.md` | `agent_execution_specification.md` (Task 7) |
| `03_tool_specifications.md` | Task 1 tool contracts |
| `04_permissions.md` | `permissions_specification.md` (Task 2) |
| `05_workflow_state_machine.md` | `workflow_state_specification.md` (Task 3) |
| `06_artifact_management.md` | `artifact_management_specification.md` (Task 4) |
| `07_hitl_approval.md` | `hitl_cli_specification.md` (Task 5) |
| `08_evaluation_rubrics.md` | `evaluation_engine_specification.md` (Task 6) |
| `09_security.md` | `security_and_quality_specification.md` (Task 8) |
| `10_project_structure.md` | `project_structure.md` (Task 9) |
| `11_implementation_roadmap.md` | `implementation_roadmap.md` (Task 10) |
| `12_code_auditor.md` | Code Auditor addendum (eighth agent) |

Schemas (`../schemas/`): `workflow_state`, `approval_request`, `approval_response`, `artifact_metadata`, `agent_output` (`*.schema.json`) plus `common.defs.schema.json` and 23 tool contracts in `tools/`. All 29 files are valid JSON Schema 2020-12 with every `$ref` resolved, and conditional rules were exercised with positive/negative sample instances.

## 2. Required diagrams

| Diagram | Location |
|---|---|
| Complete state-transition diagram | `05` §4 |
| Agent interaction diagram | `02` §7 (component view: `01` §3) |
| Tool permission matrix | `04` §9 and `03` §9 |
| Gate 1 sequence diagram | `07` §3.3 |
| Gate 2 sequence diagram | `07` §4.4 |
| Failure and recovery flowchart | `05` §7 |
| Complete dependency map | `01` §8 (system) and `10` §3 (modules) |

## 3. Ambiguities, implications and chosen defaults

| ID | Ambiguity | Implication | Default adopted |
|---|---|---|---|
| A-01 | Deliverable file names differ between Tasks 2–10 and Task 11 | Duplicate docs would drift | Task 11 layout canonical; mapping above |
| A-02 | This repo vs. the target repo | Scope of repository tools | `imml-agent` = orchestrator; target (`imml`) reached only via gateway; `agents/*.md` preserved |
| A-03 | Issue Triager retry limit unspecified | Unbounded loops otherwise | 2 |
| A-04 | QA "implements tests" vs. "only Developer modifies repository code" | Contradiction | QA ships a `qa_test_suite_patch` artifact (test paths only); Developer commits it via `git.commit(source_artifact)`; QA re-verifies at the final head (`02` §8) |
| A-05 | Mapping of 1–5 scores to 0–100 | Thresholds shift (all-1 = 20 vs 0) | Linear `(s−1)/4`, integer arithmetic (`08` §1.1) |
| A-06 | "Deterministic" scoring with LLM-assigned criteria | Judgments are not reproducible bit-for-bit | Engine deterministic given scores; anchored rubric, evidence, temperature 0, golden fixtures |
| A-07 | Gate 1 eligibility vs. 5 recommendation bands | Which bands reach a human | ≥ 70 eligible; 40–69 REVISE; < 40 or mandatory rule REJECT |
| A-08 | Gate 2 eligibility vs. reviewer bands | Same | ≥ 80 and all gates; 50–79 REQUEST_CHANGES; < 50 REJECT |
| A-09 | Suspension as state vs. overlay | Lossless resume | Overlay flag (`05` §3.4) |
| A-10 | Meaning of "max retries" and rework loops | Total attempts, infinite QA/review loops | Retries = attempts after first; Developer budget also covers rework |
| A-11 | Action on exhaustion ("suspend or fail") | Operator burden vs. safety | Suspend + diagnostic; one human extension; then FAILED |
| A-12 | Artifact tree has proposal level, but issues/research precede proposals | Where to store | `_shared/` pseudo-proposal; extra `context/` category |
| A-13 | Who creates proposal IDs | Collisions, branch names | Orchestrator allocates `prop-<8hex>` |
| A-14 | State `MERGED` while agents cannot merge | Who triggers | Human merges on forge; read-only watcher observes |
| A-15 | Gate REJECT "terminate or reconsider" | Who chooses | Human selects disposition in CLI |
| A-16 | MODIFY routing "depending on scope" | Needs enumerated scopes | `PROPOSAL`, `PLAN` (G1); `PLAN`, `CODE`, `TESTS`, `PROPOSAL` (G2) |
| A-17 | "Authenticated" human | Mechanism unspecified | OIDC device flow + approver allowlist + Ed25519 signature |
| A-18 | DEFER and "no duplicate decisions" | Re-deciding vs. uniqueness | DEFER consumes the request; resume creates a successor request |
| A-19 | Gateway as library vs. service | Credential isolation | In-process through M4; separate process from M5 |
| A-20 | "GitHub/GitLab" | Double implementation | `ForgeClient` interface; GitHub implemented first |
| A-21 | Providers (Papers With Code availability; IEEE/ACM/GitHub in Scout prompt but not in tool list) | Hard dependency on shaky services | Providers degrade gracefully; unsupported sources reported as "not searched" |
| A-22 | LLM backend and built-in SDK tools unspecified | Bypass of gateway | `LLMClient` interface; built-in tools disabled; gateway via MCP optional |
| A-23 | Missing dependencies, Python 3.14 wheel availability | Build failures | Listed in `01` §2; verify at M1 |
| A-24 | Reviewer independence | Anchoring/self-approval | Different model config; evaluator scores withheld |
| A-25 | Benchmark numeric defaults (reps, datasets, thresholds) | Not given | Defaults in `08` §3, configurable and only tightenable by plans |
| A-26 | "Issue discovery: parallel" with a single Triager agent | What is parallel | Parallel shards of Triager DISCOVERY mode |
| A-27 | Producers of prompt-declared inputs (metadata, catalog, constraints) | Orphan inputs | Deterministic Snapshot Service + curated config (`06` §3.1) |
| A-28 | Resolving target-branch conflicts without history rewrite | Missing tool | `git.commit mode=merge_target` (merge commit) |
| A-29 | PR head change after Gate 2 | Which stage to rerun | `TEST_EXECUTION` (evidence binds to SHA) |
| A-30 | Prompt schema gaps vs. requirements | See §4 | Additive amendments only |
| A-31 | Decision submission is not among the specified tools | Agents must not reach it | `human.submit_decision` exists on the Approval Service only |
| A-32 | `pytest` listed as runtime dependency | Packaging hygiene | Move to dev group |
| A-33 | GitHub credentials that open PRs may technically merge | Requirement 8 | No merge tool/code path + rulesets requiring human review + detection of agent-identity merges; residual risk documented (`09` §3.5) |
| A-34 | Retry limit for the Code Auditor not specified | Unbounded loops | 2, advisory: exhaustion sets `AUDIT_UNAVAILABLE` and does not suspend the workflow (`12` CA-3) |
| A-35 | Audit budget and analyzer set not specified | Cost, scope creep | Audit sub-cap 10 % of token budget; analyzers listed in `12` §3; offline vulnerability DB |
| A-36 | Which package the new agent audits | Scope of the agent | The target library at the pinned base SHA, not `imml-agent` itself; findings feed the Triager (confirmed by the owner) |

## 4. Prompt amendments required before implementation (prompts themselves were not modified)

| Prompt | Amendment | Reason |
|---|---|---|
| `architect_evaluator.md` | Rename `scores.risk` → `risk_control` (5 = best); scores 1–5; add per-criterion `assessments` (rationale + evidence), `mandatory_rejection_flags`; mention `APPROVE_FOR_HITL` threshold 70 | Task 6.1 (weights, evidence); direction ambiguity |
| `code_benchmark_reviewer.md` | Add `reviewed_head_sha`, `score_assessments` (evidence per score); clarify `code_review` is diagnostic; do not request Gate 2 below 80 | Task 6.2; commit binding |
| `feature_proposer.md` | Use orchestrator-allocated `proposal_id`s | A-13 |
| `developer.md` | Mention INTEGRATE_TESTS and PLANNING modes; `commits` are SHAs; add `head_sha`, `execution_ids` | A-04, traceability |
| `qa_engineer.md` | Tests delivered as patch artifact, not written to repo; add `failure_origin`, `head_sha`, `execution_ids`, benchmark statistics fields | A-04, `08` |
| `literature_scout.md` | Add `analysis_basis`, `search_coverage`; sources limited to the 7 providers | A-21 |
| `issue_triager.md` | Add DISCOVERY mode description; warnings in envelope | A-26 |
| All | Add the untrusted-content paragraph and tool-catalog note (runtime addendum is generated, not hand-edited) | `09` |

## 5. Acceptance checklist verification

| Item | Status | Evidence |
|---|---|---|
| All eight agents have clearly defined responsibilities | ✔ | `02` §1, `04` §3 |
| Every agent has explicit input/output contracts | ✔ | `02` §1, `schemas/agent_output.schema.json` |
| Every tool has a documented schema | ✔ | `schemas/tools/*` (23), `03` |
| Tool permissions follow least privilege | ✔ | `04`, `x-tool.agent_roles` per tool |
| Orchestrator owns state transitions | ✔ | `05` §1, DB function enforcement |
| Workflow state is persistent | ✔ | `05` §6 |
| Execution resumes after interruption | ✔ | `05` §7 |
| Artifacts versioned; immutable after approval | ✔ | `06` §4 |
| Both HITL gates fully specified | ✔ | `07` §3–4 |
| Human decisions authenticated | ✔ | `07` §1.1 |
| Approval references immutable artifact hashes | ✔ | `07` §1, `approval_request.schema.json` |
| PR changes after approval invalidate approval | ✔ | `07` §4.3, T32/T34 |
| Autonomous PR merging impossible | ✔ | no merge tool, `04` §7, `09` §3.5 (residual credential risk stated) |
| Proposal evaluation deterministic | ✔ (aggregation/ranking; judgments constrained) | `08` §0–1 |
| Implementation evaluation evidence-based | ✔ | `08` §2 |
| Benchmark methodology reproducible | ✔ | `08` §3 |
| Retry limits enforced | ✔ | `02` §5 |
| Failure loops have exit conditions | ✔ | `02` §5.2 rule 7, `05` T-table |
| Security / prompt-injection protections specified | ✔ | `09` |
| Every milestone has acceptance criteria | ✔ | `11` |
| No application code written | ✔ | Only Markdown and JSON Schema files were added |

## 6. Open items for the human owner
1. Choose the LLM provider/models per agent (A-22) and the reviewer ≠ developer model pairing.
2. Configure forge rulesets/branch protection and register approvers/keys before Milestone 4–5.
3. Decide on retention and optional WORM storage; confirm cost/time budgets.
4. Confirm assumptions A-03, A-05, A-07, A-08, A-25 (numeric defaults) — they are configuration, easy to change.

## Addendum: Code Auditor (eighth agent)

See `12_code_auditor.md`. It adds `agents/code_auditor.md` and `schemas/code_audit_report.schema.json`. The edits listed in `12` §9 have been applied to 01–06, 11 and the schemas. Docs 07–10 needed no change.

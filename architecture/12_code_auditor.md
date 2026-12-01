# 12 — Code Auditor (eighth agent) — design addendum

Status: **addendum to 01–11**. It adds one agent without changing the 20 states, the T01–T36 transitions, the two human gates or the no-merge guarantees. Where this file and 01–11 disagree, this file wins for the Code Auditor only. §9 lists the edits to the other documents and schemas; they have been applied.

## 1. Purpose and decisions

The Code Auditor (`code_auditor`, abbreviation **CA**) inspects the **target library at the pinned base SHA** and reports defects, duplicated code, performance bottlenecks and improvement opportunities. It is read-only and advisory.

| ID | Decision | Rationale |
|---|---|---|
| CA-1 | Findings feed the Issue Triager as candidate issues. The Auditor never creates issues or proposals. | Improvements still pass Gate 1. No new gate or state. |
| CA-2 | Stage `AUDIT` runs **inside `ISSUE_DISCOVERY`**, parallel to the Triager DISCOVERY shards. | Auditor needs only the repo snapshot, not the issues. |
| CA-3 | The audit is **advisory**: failure or exhaustion never blocks T02. The workflow continues with the flag `AUDIT_UNAVAILABLE`. | A flaky analyzer must not stall research. |
| CA-4 | Analysis runs in a new sandbox profile `python_analysis`: read-only checkout, no network, fixed analyzer allowlist. | Least privilege, no host exposure. |
| CA-5 | Every finding carries an `evidence_level`. `LLM_JUDGMENT` alone cannot exceed severity MEDIUM, and a bug claim needs `TOOL_CONFIRMED`, `REPRODUCED` or a cited code path. Performance claims need `MEASURED`, otherwise they are labelled `HYPOTHESIS`. | Scientific integrity, no unverified claims. |
| CA-6 | Repository content is untrusted (prompt-injection surface). Code, comments and docstrings arrive as `UntrustedText`. | Same rule as every other agent. |

## 2. Contract

| Item | Value |
|---|---|
| Agent id / prompt | `code_auditor` / `agents/code_auditor.md` |
| Stage | `AUDIT` in `ISSUE_DISCOVERY` (modes `PLAN`, `ANALYZE_SHARD`, `SYNTHESIZE`) |
| Inputs | `repository_metadata`, `repository_structure`, `dependency_manifest`, `existing_methods_catalog`, `coding_standards`, `project_constraints`, optional previous `code_audit_report` |
| Outputs | `code_audit_report` (schema `schemas/code_audit_report.schema.json`), `audit_shard` per module group, raw analyzer logs as `sandbox_log` |
| Retry limit | 2 (same class as Triager and Evaluator), assumption A-34 |
| Fan-out | One shard per module group (default ≤ 15 files or ≤ 4000 lines per shard), max 6 concurrent, merge node dedupes by `fingerprint` |
| Timeouts | Agent invocation 20 min, sandbox 20 min default / 40 min hard max |

## 3. Analysis methods (deterministic first, LLM second)

The agent must run the tools, read the output, and only then add judgment. Each tool run is a `sandbox.execute` call whose log is stored and referenced by `evidence`.

| Category | Tools (in image, pinned by lockfile) | Output used for |
|---|---|---|
| Errors / bug risk | `ruff` (E,F,B,PL), `mypy` (existing config), `bandit` | `TOOL_CONFIRMED` findings |
| Duplication | `pylint --enable=duplicate-code` or `jscpd`-equivalent shipped in the image; AST clone hash computed by the agent's scratch script | `DUPLICATION` with clone group, similarity, locations |
| Dead code | `vulture` (min confidence 80) | `DEAD_CODE` |
| Complexity | `radon cc/mi` | hotspots, ranking for bottleneck review |
| Dependency risk | `pip-audit` against an **offline vulnerability DB baked into the image** | `SECURITY` (no network) |
| Bottlenecks | (a) static: nested loops over samples/modalities, Python loops over arrays, repeated copies, `.apply`, O(n²) pairwise ops; (b) dynamic: **only** existing test or benchmark entry points under `cProfile`, with `PYTHONHASHSEED` and thread caps fixed | `MEASURED` needs profile artifact + wall time, else `HYPOTHESIS` |
| Domain (ML / incomplete data) | LLM review guided by checklist: train-test leakage in imputation, mask handling (MCAR/MAR/MNAR), missing-modality shape bugs, unseeded randomness, numerical instability (log/div), in-place mutation of inputs, nondeterministic ordering | `LLM_JUDGMENT` unless a failing snippet is **REPRODUCED** in the sandbox |
| Test gaps | coverage run of the existing suite (optional, `python_analysis` has the test deps) | `TEST_GAP` |

Reproduction rule: to mark a bug `REPRODUCED` the agent runs a throwaway script from `/out` inside the sandbox against the read-only checkout. The script is stored as an artifact. It is never committed (the Auditor has no Git tools).

## 4. Finding model (summary; the schema is normative)

`finding_id` (`CA-<8hex>`, assigned by the orchestrator from `fingerprint`), `category` (`BUG_RISK`, `DUPLICATION`, `PERFORMANCE_BOTTLENECK`, `COMPLEXITY`, `DEAD_CODE`, `TYPING`, `TEST_GAP`, `SECURITY`, `API_DESIGN`, `DOCUMENTATION`, `SCIENTIFIC_VALIDITY`, `REPRODUCIBILITY`), `severity` (`CRITICAL`..`INFO`), `confidence` (0–1), `evidence_level`, `evidence[]` (file, line range, `blob_sha`, tool rule id, `sandbox_log` ref, snippet hash), `affected_modules[]`, `description`, `suggested_remedy` (prose, no patches), `estimated_effort` (`S/M/L`), `research_worthy` (bool, hint for the Scout), `fingerprint` (sha256 of category + file + normalized snippet; stable across runs for dedupe and trend tracking).

The report also has `summary` (counts by category and severity), `hotspots[]` (top modules), `tool_runs[]` (tool, version, exit status, log ref), `coverage` (files and lines analyzed vs. total, skipped with reasons), `comparison_to_previous` (new, resolved and persisting fingerprints) and `limitations[]`.

## 5. Permissions (least privilege; enforced at the gateway)

| Dimension | Permission |
|---|---|
| Read | `repo.get_metadata`, `repo.get_tree`, `repo.read_file` (pinned base SHA, denylist applies); `file.read`/`file.list` on `context`, `audit` (own and previous), scratch; `workflow.get_state` |
| Write | `workflow.save_artifact` types `audit_shard`, `code_audit_report` (category `audit`); scratch files |
| Execution | `sandbox.execute` / `sandbox.get_logs`, profile `python_analysis` only, in `ISSUE_DISCOVERY` only, source = commit at base SHA, read-only |
| Repository | none beyond read; no Git, no PR tools |
| External API | none (no forge, no academic providers; `issues.*` denied so it is not anchored on reports) |
| Human approval | none |
| Explicitly denied | `file.write(repo)`, any Git or PR tool, issue tools, proposal/research artifacts, network |

Profile `python_analysis`: hardening identical to the other profiles (03 §sandbox). Repository mount read-only at the pinned SHA; `/inputs` ro; `/out` rw; network **none**; 4 CPU, 8 GiB RAM, 512 PIDs, 5 GiB disk, timeout 20 min / 40 min; allowed states: `ISSUE_DISCOVERY`; executable allowlist: `python`, `ruff`, `mypy`, `bandit`, `vulture`, `radon`, `pip-audit`, `pylint`, `pytest`, `coverage`; env allowlist as `python_test`. The image is built from the target lockfile plus the analyzers, outside agent control.

## 6. Workflow integration

- **T01:** also publishes `audit_scope` in `project_constraints` (include/exclude globs, default excludes `tests/`, `docs/`, vendored code), unless the config disables the Auditor (`agents.code_auditor.enabled=false`).
- **Substages** (add to the stage registry): `ISSUE_DISCOVERY`: `plan_shards`, `fanout`, `merge`, **`audit_plan`, `audit_fanout`, `audit_synthesize`**. Triager and Auditor fan-outs run concurrently; the merge node waits for both.
- **T02 guard (amended):** existing condition AND (`code_audit_report` ACCEPTED **or** audit disabled **or** audit failed/exhausted, which sets the flag `AUDIT_UNAVAILABLE` and records a `failure_diagnostic`). Audit exhaustion does **not** suspend the workflow (exception to the Task 7 rule, CA-3). Triager exhaustion still suspends.
- **ISSUE_ANALYSIS:** the Triager receives `code_audit_report` as an extra input. For each finding it either (a) merges it into an existing issue (`related_audit_findings`), (b) creates a candidate item with `source = CODE_AUDIT` and `audit_finding_ids`, or (c) discards it with a reason. Triager output validation checks every referenced `finding_id` exists. Triager may not raise severity above the finding's evidence ceiling (CA-5) without a stated reason.
- **Downstream:** the Scout and Proposer see the audit only through the triage report, so they cannot treat an unverified finding as established fact. Proposal Evaluation criteria are unchanged. Proposals citing audit findings must list `audit_finding_ids` in `evidence`.
- **Re-runs:** a later workflow reuses the previous report. Shards whose files' `blob_sha` values are unchanged are copied forward (fingerprints preserved), so a re-audit costs only for changed modules.

## 7. Integrity and security

- Findings are claims, not facts. Reports must state `limitations` (unanalyzed files, tools that failed, no profiling data).
- No finding text is trusted by later agents. Descriptions pass the sanitizer and are wrapped as `UntrustedText`.
- Secrets found in code (`bandit`, regex scanner): the finding stores only file, line and rule id, never the value; the redaction layer applies as usual.
- The Auditor cannot influence gates: its output never enters a score. The Evaluator and Reviewer do not receive it unless a proposal cites it.
- Budget: audit tokens and sandbox minutes count against the workflow budget with their own sub-cap (default 10 % of the token budget, A-35).

## 8. Tests and acceptance

1. Policy tests: `code_auditor` denied every tool except those in §5, in every state except `ISSUE_DISCOVERY`; `sandbox.execute` with another profile is denied.
2. Schema: valid report passes; finding without `evidence` fails; `PERFORMANCE_BOTTLENECK` with `evidence_level=MEASURED` and no profile artifact fails; severity above the evidence ceiling fails.
3. Workflow: audit failure leaves T02 enabled with `AUDIT_UNAVAILABLE`; Triager rejects unknown `finding_id`.
4. Sandbox: `python_analysis` has no network, mounts read-only, and rejects an argv[0] outside the allowlist.
5. Fixture repo with seeded defects (a duplicated function, an unused function, an O(n²) loop, a leakage bug): recall ≥ 3 of 4, with no `CRITICAL` finding lacking tool or reproduction evidence.
6. Re-run on an unchanged repo yields the same fingerprints and `comparison_to_previous` all persisting.

## 9. Edits applied to other documents

| File | Change |
|---|---|
| `schemas/common.defs.schema.json` | Add `code_auditor` to the two agent-id enums (lines ~72, ~85); add artifact category `audit` |
| `schemas/agent_output.schema.json` | Add `code_auditor_output` (wrapper of `code_audit_report`); add to the `agent` const/enum and discriminator lists |
| `schemas/workflow_state.schema.json` | Add `code_auditor` to the retry-budget map (line ~310); add flag `AUDIT_UNAVAILABLE` |
| `schemas/tools/*.schema.json` | `sandbox.execute`: add `python_analysis` to both profile enums, `x-tool` permission for `code_auditor`; add the same `code_auditor` row to `sandbox.get_logs`, `repo.*`, `file.*`, `workflow.get_state`, `workflow.save_artifact` (types `audit_shard`, `code_audit_report`) |
| `architecture/01` | Agent count 7 → 8; component diagram node; preserved-decisions note |
| `architecture/02` | Agent contract §1 row; per-stage strategy; retry table (CA 2) |
| `architecture/03` | Profile table (add `python_analysis` column); `sandbox.execute` allowed states and agents; permission matrix row |
| `architecture/04` | New §3.8 profile (copy §5); artifact category and type matrices; DB roles unchanged |
| `architecture/05` | Stage registry substages (§6); T02 guard; flag |
| `architecture/06` | Artifact types `audit_shard`, `code_audit_report`; category `audit`; traceability chain: finding → triage item → proposal evidence |
| `architecture/11` | Add task "Code Auditor + `python_analysis` image" to Milestone 2 (after the Triager task); checklist row |
| `agents/issue_triager.md` | Add optional input `code_audit_report`, output fields `source`, `audit_finding_ids`, `related_audit_findings` |
| `architecture/README.md` | "seven agents" → eight (also in 11 line ~96) |

These edits were made by hand. The throwaway generator in `/tmp/specgen` has **not** been updated, so regenerating 03, 04's matrix or the tool schemas from it would erase them. Persist the generator only after porting this change.

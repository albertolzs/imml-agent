# 06 — Artifact Management

> Task 4 deliverable (`artifact_management_specification.md`). Machine-readable: `schemas/artifact_metadata.schema.json`.

## 1. Directory structure

Root is configurable (`ARTIFACT_ROOT`, default `./artifacts`; production: a path outside the git working tree, contents git-ignored). Artifacts are produced **only** through `workflow.save_artifact` (agents) or by the gateway/orchestrator/Approval Service.

```text
artifacts/
  <workflow_id>/
    _shared/                    # workflow-scoped artifacts created before any proposal exists (assumption A-12)
      context/                  # repository snapshot + ingested project config (extension of the required layout)
      issues/
      audit/                    # audit_shard, code_audit_report (Code Auditor; `12`)
      research/
      proposals/                # aggregate feature_proposals, proposal_evaluation
      approvals/                # failure_diagnostic, agent_transcript
    <proposal_id>/              # prop-xxxxxxxx; created when the proposal is allocated
      research/                 # per-proposal references (dossier copies are NOT made; lineage links are used)
      issues/
      proposals/                # proposal vN, score records, decision_brief_gate1
      implementation/           # implementation_plan vN, dev_task_breakdown
      development/              # implementation_report, git_diff_patch, commit_log, pr_record, sandbox logs
      qa/                       # qa_test_design, qa_test_suite_patch, qa_report, dependency audit
      benchmarks/               # manifest, results, baselines, masks
      review/                   # review_report, replay results, quality_gate_result, decision_brief_gate2
      approvals/                # approval_request, approval_decision
```

* File name: `<name>.v<NNNN>.<ext>` (4-digit zero-padded version) plus sidecar `<name>.v<NNNN>.meta.json`. Location (relative to root) is stored in metadata and matches `^<uuid>/(_shared|prop-xxxxxxxx)/<category>/<name>.vNNNN.<ext>$`.
* Why `_shared`: issue and research artifacts exist before proposals; the required `proposal_id` level is kept for everything proposal-scoped, and proposal artifacts reference shared ones through lineage (`parents`).
* Storage backend interface `ArtifactStore` (local filesystem default; S3-compatible later). Metadata authority is PostgreSQL; sidecars make the tree self-describing and verifiable offline.

## 2. Metadata (every artifact version)

| Field | Description |
|---|---|
| `artifact_id` | UUID, stable across versions of one logical artifact |
| `artifact_type` | Registered type (§3) |
| `category` | One of context, issues, research, proposals, implementation, development, qa, benchmarks, review, approvals |
| `name`, `version` | Logical name; integer version ≥ 1 (new version = previous + 1) |
| `created_at` | UTC timestamp set by the gateway |
| `producing_agent` | Role, or `orchestrator` / `gateway` / `human_approval_service`; plus `producing_invocation_id`, `tool_invocation_id` |
| `workflow_id`, `proposal_id` | `proposal_id` null ⇒ `_shared` |
| `location` | Relative path |
| `content_hash`, `hash_algorithm`, `canonicalization` | `sha256:<hex>`; `JCS-RFC8785` for JSON, `RAW_BYTES` otherwise |
| `status` | DRAFT, ACCEPTED, SEALED, APPROVED, SUPERSEDED, REJECTED, INVALIDATED |
| `parents`, `supersedes`, `superseded_by` | Pinned lineage |
| `approvals` | Approval requests/decisions referencing this exact version |
| `head_sha` | For commit-bound artifacts (diff, qa_report, benchmark_results, review_report) |
| extras | `size_bytes`, `media_type`, `schema_id`, `schema_validated`, `retention_class`, `invalidated{at,reason,by}`, optional `signature` |

## 3. Artifact types

| Type | Category | Scope | Writer |
|---|---|---|---|
| `coding_standards` | context | workflow | orchestrator — coding_standards.md ingested from target repo/config |
| `dataset_catalog` | context | workflow | orchestrator — Registered benchmark datasets with provenance |
| `dependency_manifest` | context | workflow | orchestrator — Declared dependencies + lockfile hash + licenses |
| `existing_methods_catalog` | context | workflow | orchestrator — Public algorithms/classes already in the repository (static scan) |
| `project_constraints` | context | workflow | orchestrator — Human-curated constraints (license, supported Python, API stability) |
| `project_roadmap` | context | workflow | orchestrator — Optional human-curated roadmap |
| `repository_documentation` | context | workflow | orchestrator — Selected documentation files ingested as data |
| `repository_metadata` | context | workflow | orchestrator — Repository facts at the pinned base commit |
| `repository_structure` | context | workflow | orchestrator — File tree summary at the pinned base commit |
| `closed_issues` | issues | workflow | orchestrator — Optional closed-issue snapshot |
| `issue_shard` | issues | workflow | IT — One parallel discovery shard |
| `issue_triage_report` | issues | workflow | IT — Issue Triager final report |
| `audit_shard` | audit | workflow | CA — One audit shard result |
| `code_audit_report` | audit | workflow | CA — Code Auditor merged report; advisory input to the Triager |
| `open_issues` | issues | workflow | orchestrator — Merged, normalized issue snapshot |
| `pull_requests_snapshot` | issues | workflow | orchestrator — Optional existing PR snapshot |
| `literature_candidates` | research | workflow | LS — Discovery shard: deduplicated candidate papers |
| `literature_research_report` | research | workflow | LS — Merged Literature Scout report |
| `paper_dossier` | research | workflow | LS — Analysis of one paper (one element of Scout `papers`) |
| `paper_fulltext` | research | workflow | gateway — Stored full text (only if license permits) |
| `provider_raw_response` | research | workflow | gateway — Raw academic provider payloads (provenance) |
| `decision_brief_gate1` | proposals | proposal | AE — Human decision brief for Gate 1 |
| `feature_proposals` | proposals | workflow | FP — Feature Proposer output (aggregate) |
| `proposal` | proposals | proposal | orchestrator — One proposal split out of feature_proposals (versioned) |
| `proposal_evaluation` | proposals | workflow | AE — Evaluator output (aggregate) |
| `proposal_score_record` | proposals | proposal | orchestrator — Engine-recomputed deterministic score for one proposal |
| `dev_task_breakdown` | implementation | proposal | DEV — Developer breakdown + plan-compatibility check |
| `implementation_plan` | implementation | proposal | AE — Implementation plan (versioned) |
| `commit_log` | development | proposal | gateway — Every recorded commit SHA |
| `git_diff_patch` | development | proposal | gateway — Unified diff bound to head SHA |
| `implementation_report` | development | proposal | DEV — Developer final report |
| `pr_record` | development | proposal | gateway — PR identifiers and provenance block |
| `sandbox_log` | development | proposal | gateway — Immutable sandbox execution log (stdout/stderr) |
| `dependency_audit_report` | qa | proposal | gateway — System-generated vulnerability/license/SBOM audit |
| `qa_report` | qa | proposal | QA — QA final report |
| `qa_test_design` | qa | proposal | QA — QA test design |
| `qa_test_suite_patch` | qa | proposal | QA — Patch containing ONLY test paths |
| `benchmark_baselines` | benchmarks | proposal | QA — Baseline measurements at base SHA |
| `benchmark_manifest` | benchmarks | proposal | QA — Reproducible benchmark specification |
| `benchmark_results` | benchmarks | proposal | QA — Benchmark measurements |
| `missingness_masks` | benchmarks | proposal | QA — Hashed mask sets shared by baseline and candidate |
| `decision_brief_gate2` | review | proposal | REV — Human decision brief for Gate 2 |
| `quality_gate_result` | review | proposal | orchestrator — Engine-evaluated mandatory quality gates |
| `review_replay_result` | review | proposal | REV — Reviewer replay of QA runs |
| `review_report` | review | proposal | REV — Reviewer final report |
| `agent_transcript` | approvals | workflow | orchestrator — Agent run transcript (audit; restricted read) |
| `approval_decision` | approvals | proposal | gateway — Authenticated human decision |
| `approval_request` | approvals | proposal | gateway — Sealed approval request |
| `failure_diagnostic` | approvals | workflow | orchestrator — Diagnostic report on retry exhaustion/failure |

Each type with a `schema_id` is validated on save against its schema (`schemas/agent_output.schema.json#/$defs/*` for agent payloads; other schemas under `schemas/`). Types without a schema (markdown inputs, logs, patches) are validated by media-type and size.

### 3.1 Mapping of prompt-declared input names to artifacts

The agent prompts name inputs as files. The orchestrator resolves each name to a **pinned artifact version** before invocation (`02` §2). Producers that no agent owns are deterministic services (assumption A-27).

| Prompt input name | Artifact type (selector) | Producer |
|---|---|---|
| `repository_metadata.json`, `repository_structure.json`, `dependency_manifest.json`, `existing_methods_catalog.json` | same-named types | Repository Snapshot Service (`repo.*` as `orchestrator`; catalog via static AST scan, no LLM) |
| `project_constraints.json`, `coding_standards.md`, `project_roadmap.json`, `repository_documentation/` | same-named types | Ingested from `configs/projects/<repo>.yaml` and designated target-repo files; hashed at T01 |
| `open_issues.json`, `closed_issues.json`, `pull_requests.json` | `open_issues`, `closed_issues`, `pull_requests_snapshot` | Merge of `issue_shard` results (gateway-normalized) |
| `issue_triage_report.json` | `issue_triage_report` (latest ACCEPTED) | Issue Triager |
| `literature_research_report.json`, `previous_research_reports.json` | `literature_research_report` (latest / earlier versions) | Literature Scout |
| `feature_proposals.json` | `feature_proposals` | Feature Proposer |
| `approved_proposal.json` | `proposal` at the version with status APPROVED | Orchestrator (split) |
| `approved_implementation_plan.json` | `implementation_plan` with status APPROVED | Architect/Evaluator |
| `implementation_report.json`, `previous_implementation_reports.json` | `implementation_report` (latest / earlier) | Developer |
| `git_diff.patch` | `git_diff_patch` bound to current head | Gateway |
| `qa_report.json`, `benchmark_results.json`, `test_logs/` | `qa_report`, `benchmark_results`, `sandbox_log`* | QA / gateway |
| `benchmark_baselines.json`, `previous_benchmark_baselines.json` | `benchmark_baselines` (this workflow / prior workflows referenced via `parent_workflow_id`) | QA |
| `existing_tests/`, `existing_tests` | read via `repo.*` at base SHA | – |

## 4. Versioning, immutability and status machine

### 4.1 Rules

1. **Content is write-once.** A version's bytes never change; any modification creates version N+1 (new `content_hash`), with `supersedes` pointing at N. Previous versions stay readable forever (subject to retention class; approved artifacts are `PERMANENT`).
2. **Approved artifacts are immutable.** Once SEALED or APPROVED the *artifact version* cannot be superseded in place; a new version may be saved as DRAFT but it does not replace the approved one, never inherits approval, and flags dependent approvals for review (§4.3).
3. **Everyone references exact versions.** Every read tool takes `ArtifactRef {artifact_id, version, sha256}`; the hash is verified at read time; invocation plans, handoffs, approval requests, PR provenance and reports all contain refs, never "latest".
4. **Human approvals reference exact hashes** through the approval request `artifact_bundle_sha256` (§6).
5. **Traceability:** `parents` form a DAG: PR provenance block → approved plan/proposal refs → evaluation → research/issue artifacts. The CLI `artifacts lineage <ref>` renders it.

### 4.2 Status transitions

```mermaid
stateDiagram-v2
    [*] --> DRAFT: workflow.save_artifact (agent) / system write
    DRAFT --> ACCEPTED: orchestrator validated output + semantic checks
    DRAFT --> REJECTED: validation failed
    ACCEPTED --> SEALED: human.request_approval (bundle frozen)
    SEALED --> APPROVED: APPROVE decision verified
    SEALED --> ACCEPTED: request SUPERSEDED/CANCELLED before any decision (unsealed)
    SEALED --> REJECTED: REJECT decision
    SEALED --> INVALIDATED: MODIFY decision / head change
    APPROVED --> INVALIDATED: approval invalidated (MODIFY at gate 2, PR head change, scope deviation)
    ACCEPTED --> SUPERSEDED: newer version accepted
    DRAFT --> SUPERSEDED: newer version saved
    INVALIDATED --> SUPERSEDED: replacement accepted
```
Only the orchestrator moves DRAFT→ACCEPTED/REJECTED and ACCEPTED→SUPERSEDED; only the Approval Service seals/approves/invalidates; DB functions `accept_artifact()`, `seal_artifacts()`, `approve_artifacts()`, `invalidate_artifacts()` are the only status writers. Content columns have no UPDATE privilege for any role.

### 4.3 Invalidation cascade

An approval is **invalidated** when: Gate 2 MODIFY, PR head SHA changes, a bound artifact is superseded after approval, scope deviation, integrity failure. Invalidation marks the approval slot `INVALIDATED`, the bound artifacts `INVALIDATED` (content untouched), and the workflow is routed per `05` (T25–T34). A new approval requires a new request over new hashes.

## 5. Hashing (SHA-256)

* Format `sha256:<64 lowercase hex>`.
* JSON artifacts: parse → canonicalize per **RFC 8785 (JCS)** (UTF-8, sorted keys, no insignificant whitespace, normalized numbers) → SHA-256 of the canonical bytes. The stored file contains the canonical bytes so file hash == content hash.
* Other artifacts (Markdown, patches, logs): SHA-256 of raw bytes; text is normalized to UTF-8 with `\n` line endings on write for agent-authored types.
* Patches are hashed over exact bytes and additionally carry `head_sha`.
* Bundle hash for approvals: `sha256( JCS( sorted_by(role, artifact_id, version)[ {role, artifact_id, version, sha256} ... ] ) )`.
* Verification points: on every `file.read(scope=artifact)`, before agent invocation (input validation), at approval request creation, at decision time, in the nightly integrity job, and on `artifacts verify` (CLI). A mismatch raises `HASH_MISMATCH`, a `security_events` record, suspension `INTEGRITY_VIOLATION`, and is never auto-repaired.

## 6. Write protocol

1. Gateway authorizes (type/category/proposal policy, `04` §5) and validates content against the type schema; secret scan; size limit.
2. Canonicalize and hash; compute location; verify parents exist and hashes match; verify `supersedes` is the latest version of the lineage.
3. Write to a temp file in the target directory, `fsync`, set mode `0444`, `rename` to the final name (atomic), write sidecar the same way, `fsync` the directory.
4. In **one DB transaction**: insert `artifact_versions` + `artifact_parents`, `tool_invocations`, `audit_log`. If the DB step fails the file is orphaned; a janitor removes unreferenced files older than 1 h after hash re-check.
5. Return `ArtifactRef`.

Idempotency: same `idempotency_key` returns the same ref; identical content with a new key yields a new version only if `supersedes` is given; otherwise `CONFLICT` (prevents accidental duplicates).

## 7. Approval binding and the traceability chain

```text
 PR provenance block ─► approved implementation_plan vN (APPROVED, sha256) ─► Gate 1 approval_decision (signature over bundle hash)
        │                         ▲                                              │
        ▼                         └── proposal vM (APPROVED) ◄──── evaluation ◄── literature report / issue triage report
 commit_log (every SHA) ─► git_diff_patch (head_sha) ─► qa_report (head_sha) ─► review_report (reviewed_head_sha) ─► Gate 2 approval_decision
```
`artifacts trace --pr <n>` walks this chain and verifies every hash and signature, proving the final PR is traceable to the approved plan. Gate 2 additionally embeds the approved plan ref (role `APPROVED_PLAN`) in its bundle, so a human approves implementation *and* its provenance together.

## 8. Retention and housekeeping

`PERMANENT` (approved artifacts, approvals, commit logs, audit), `LONG` (reports, benchmark results; 2 years), `SHORT` (scratch-derived logs of failed attempts; 90 days). Deleting anything is a manual, audited operator action; approved artifacts cannot be deleted by the system. Nightly job: verify hashes of a rolling sample (100% weekly), verify audit chain, report orphans.

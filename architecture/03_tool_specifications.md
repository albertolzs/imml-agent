# 03 — Tool Specifications (Shared Tool Gateway)

> Task 1 deliverable. Machine-readable contracts: `schemas/common.defs.schema.json` and `schemas/tools/<tool>.schema.json` (one per tool, `#/$defs/Input` and `#/$defs/Output`, plus `x-tool` permission metadata). The tables below are generated from those same definitions; if they ever disagree, the JSON Schema files win.

## 0. The Tool Gateway

### 0.1 Role

Every interaction of an agent with anything outside its own reasoning goes through **one** component: the **Tool Gateway**. Agents have no shell, no filesystem, no network, no database access, no credentials. The agent runtime exposes to the model *only* the tools that the policy engine allows for (role × workflow state × proposal scope). Even if an agent is fully hijacked by a prompt injection, it can only do what the gateway lets its role do in the current state (see `09_security.md`).

Permissions are **never** enforced by system prompts. Prompts may describe them for efficiency; the gateway enforces them.

```text
 Agent runtime (LLM tool-use loop; holds ONLY a capability token)
        │  ToolRequest {tool, arguments, capability_token, idempotency_key}
        ▼
 ┌──────────────────────────── TOOL GATEWAY ────────────────────────────┐
 │ 1 authenticate token (signature, expiry, fencing)                     │
 │ 2 resolve principal {role, workflow_id, proposal_id, state, stage}    │
 │ 3 live-state check: workflow state == token state (no stale agents)   │
 │ 4 policy: default-deny RBAC (role×tool) + ABAC (state, scope, quota)  │
 │ 5 validate arguments against schemas/tools/<tool>.schema.json         │
 │ 6 idempotency lookup (mutating tools)                                 │
 │ 7 semantic guards (path jail, branch rules, artifact policy, secrets) │
 │ 8 execute via ADAPTER (only place credentials exist)                  │
 │ 9 validate output schema; wrap external text as UntrustedText         │
 │10 redact secrets / PII; truncate to limits                            │
 │11 audit-log (hash-chained) + tool_invocations row                     │
 │12 ToolResponse {status, result|error, warnings, meta}                 │
 └───────────────────────────────────────────────────────────────────────┘
        │ adapters: GitBackend · ForgeClient · SandboxRuntime · AcademicProvider[*] ·
        │           ArtifactStore · ApprovalService · WorkflowRepository(read)
```

### 0.2 Principals

| Principal | Who | How it authenticates |
|---|---|---|
| `issue_triager`, `literature_scout`, `feature_proposer`, `architect_evaluator`, `developer`, `qa_engineer`, `code_benchmark_reviewer` | Agent runtimes | Per-invocation **capability token** (Ed25519-signed JWT-like, minted by the orchestrator) |
| `orchestrator` | LangGraph process + TransitionService | Service credential (mTLS or unix-socket peer credentials) + dedicated DB role |
| `human` | Authenticated approver using the CLI | OIDC session + per-decision signature (see `07_hitl_approval.md`) |
| `system` | Deterministic services (snapshot service, PR watcher, dependency auditor) | Service credential, own DB role; read-mostly |

**Capability token claims:** `sub` (invocation_id), `role`, `wf` (workflow_id), `prop` (proposal_id or null), `state`, `stage`, `attempt`, `tools` (explicit list, derived from policy ∩ stage), `fence` (lease fencing token), `iat`, `exp` (invocation timeout + 60 s), `jti`. A token is valid only while the live workflow still has the same `state`, `state_version`-independent `stage`, and lease `fence`; after any transition, suspension or cancellation the orchestrator revokes the token (gateway checks a revocation list + live state on every call).

### 0.3 Envelopes (`common.defs.schema.json`)

* `ToolRequest`: `{request_id, tool, arguments, capability_token, idempotency_key}`. `idempotency_key` (8–128 chars) is **mandatory for every mutating tool**; the gateway stores `(workflow_id, tool, key) → request_hash, response`. Same key + same arguments ⇒ the stored response (no second side effect); same key + different arguments ⇒ `CONFLICT`/`IDEMPOTENCY_MISMATCH`.
* `ToolResponse`: `{request_id, tool_invocation_id, status: OK|ERROR, result | error, warnings[], meta{duration_ms, gateway_version, cached, truncated}}`.
* `ToolError`: `{code, message, retryable, details, request_id, invocation_id}`. Codes: the closed `ErrorCode` enum in `common.defs.schema.json`. `retryable=true` only for transient conditions (`RATE_LIMITED`, `UPSTREAM_UNAVAILABLE`, `TIMEOUT`, `SANDBOX_UNAVAILABLE`, `INFRA_ERROR`). The gateway itself retries transient adapter failures (default 3 attempts, exponential backoff 1 s → 30 s with jitter) **before** returning `retryable=true`; those internal retries never consume an agent's retry budget.
* **Security-relevant errors** (`PERMISSION_DENIED`, `STATE_NOT_ALLOWED`, `SCOPE_VIOLATION`, `PATH_DENIED`, `SECRET_DETECTED`, `HASH_MISMATCH`, `BRANCH_PROTECTED`, `POLICY_VIOLATION`) additionally raise a `security_events` record. Three such events in one invocation terminate the invocation and suspend the workflow (`SECURITY_INCIDENT`).

### 0.4 Untrusted content

Anything that did not originate from the orchestrator's own code is **data**: issue titles/bodies/comments, paper titles/abstracts/full text, repository file content, sandbox output, PR text, and the free text of other agents' artifacts. Tools return such text as `UntrustedText {trust:"UNTRUSTED", source, content, content_sha256, truncated, sanitization[]}`. Sanitization removes control characters, ANSI escapes, bidi and zero-width characters, redacts secrets and flags (never trusts) known injection phrasing. The agent runtime renders it between random-delimited blocks (`<untrusted id=…>…</untrusted id=…>`) and the system prompt states that such blocks are data. This is a *defense-in-depth hint* to the model; actual protection is capability confinement (§0.1) and gates.

### 0.5 Limits and quotas (defaults, configurable in `configs/gateway.yaml`)

| Limit | Default |
|---|---|
| Tool calls per agent invocation | 300 (Developer 600) |
| Request size / response size | 1 MiB / 2 MiB (larger payloads via artifacts) |
| Provider calls per Literature Scout invocation | 300 |
| Concurrent sandbox executions per workflow | development 1 · test 4 · benchmark 1 (host-exclusive) |
| Idempotency record retention | 30 days |

### 0.6 Auditing

Every call — allowed or denied — produces one `tool_invocations` row and one hash-chained `audit_log` entry: `{seq, prev_hash, entry_hash, ts, workflow_id, proposal_id, invocation_id, role, tool, arguments_sha256, arguments_redacted, decision (ALLOW|DENY), deny_reason, result_status, result_sha256, duration_ms}`. See `09_security.md` §Tool auditing.

### 0.7 Tool catalog

| Tool | Group | Mutating | Agents |
|---|---|---|---|
| `repo.get_metadata` | repo | no | IT, LS, FP, AE, DEV, QA, REV |
| `repo.get_tree` | repo | no | IT, LS, FP, AE, DEV, QA, REV |
| `repo.read_file` | repo | no | IT, LS, FP, AE, DEV, QA, REV |
| `git.create_branch` | git | yes | DEV |
| `git.diff` | git | no | DEV, QA, REV |
| `git.commit` | git | yes | DEV |
| `git.push` | git | yes | DEV |
| `issues.list` | forge | no | IT, LS, FP, AE |
| `issues.get` | forge | no | IT, LS, FP, AE, DEV, QA, REV |
| `pr.create_draft` | forge | yes | DEV |
| `pr.get_status` | forge | no | DEV, QA, REV |
| `file.read` | file | no | DEV, QA, REV, IT, LS, FP, AE |
| `file.write` | file | yes | DEV, QA, REV, IT, LS, FP, AE |
| `file.list` | file | no | IT, LS, FP, AE, DEV, QA, REV |
| `sandbox.execute` | sandbox | yes | DEV, QA, REV |
| `sandbox.get_logs` | sandbox | no | DEV, QA, REV |
| `academic.search` | academic | no | LS |
| `academic.get_paper` | academic | no | LS, FP, AE, DEV, REV |
| `academic.get_citations` | academic | no | LS, AE |
| `human.request_approval` | human | yes | AE, REV |
| `human.get_decision` | human | no | AE, DEV, REV |
| `workflow.get_state` | workflow | no | IT, LS, FP, AE, DEV, QA, REV |
| `workflow.save_artifact` | workflow | yes | IT, LS, FP, AE, DEV, QA, REV |

---

## 1.1 Repository tools

All repository reads are served from a **read-only bare mirror** maintained by the gateway (never from the operator's working checkout) at a commit pinned when the workflow starts (`base_commit_sha`). This guarantees the original repository state is preserved and that every agent in the workflow sees the same snapshot. Denylisted paths (`.git/**`, `.env*`, private keys, `*.pem`, `id_*`, `secrets*`, configured patterns) are invisible to every role.

### `repo.get_metadata`

**Purpose.** Return authoritative, read-only facts about the target repository at a pinned snapshot (default branch, license, languages, Python requirement, CI presence, pinned base commit). Used to ground every downstream agent in verified facts instead of recollection.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | all non-terminal states |
| Agents | IT, LS, FP, AE, DEV, QA, REV |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/repo.get_metadata.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ref` | `RefName` | no | Ref to inspect. Default: workflow `base_commit_sha`. |
| `include` | array<enum(languages\|license\|python_requires\|packaging_files\|test_framework\|ci_providers\|last_commit\|topics\|branch_protection)> | no | Optional sections; default = all except branch_protection |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `repository_id` | string | yes | Orchestrator repository id, e.g. github:owner/name |
| `full_name` | string | no |  |
| `default_branch` | string | yes |  |
| `target_branch` | string | yes | Protected branch PRs will target |
| `visibility` | enum(public\|private\|internal) | no |  |
| `archived` | boolean | no |  |
| `description` | `UntrustedText` \| null | no |  |
| `license_spdx` | string \| null | no | SPDX id or null if undetected |
| `topics` | array<string> | no |  |
| `languages` | object | no | language -> bytes |
| `python_requires` | string \| null | no | Parsed from packaging metadata, e.g. >=3.10 |
| `packaging_files` | array<string> | no |  |
| `test_framework` | string \| null | no |  |
| `ci_providers` | array<string> | no |  |
| `resolved_ref` | string | no |  |
| `resolved_commit_sha` | `GitSha` | yes |  |
| `base_commit_sha` | `GitSha` | yes |  |
| `last_commit` | object \| null | no |  |
| `branch_protection` | object \| null | no |  |
| `retrieved_at` | `Timestamp` | yes |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | Ref does not exist |
| `PERMISSION_DENIED` | no | Role/state/ref not permitted |
| `UPSTREAM_UNAVAILABLE` | yes | Forge API unavailable (only for forge-derived fields) |
| `INVALID_ARGUMENT` | no | Unknown include value |

**Permission requirements**

- `issue_triager` (IT): read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch
- `literature_scout` (LS): read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch
- `feature_proposer` (FP): read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch
- `architect_evaluator` (AE): read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch
- `developer` (DEV): read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch
- `qa_engineer` (QA): read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch
- `code_benchmark_reviewer` (REV): read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Served from the gateway-managed bare mirror; the operator's working checkout is never read or modified.
- Forge-derived fields (visibility, topics, branch_protection) are fetched with the read-only forge credential and cached for 5 minutes.
- `description` is untrusted text (repository owner-authored).

### `repo.get_tree`

**Purpose.** List the repository file tree at a ref so agents can locate modules without guessing paths.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | all non-terminal states |
| Agents | IT, LS, FP, AE, DEV, QA, REV |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/repo.get_tree.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `ref` | `RefName` | no |  |
| `path` | `RepoPath` | no | Directory to list; default repository root |
| `recursive` | boolean | no | Default false |
| `max_depth` | integer | no | Only with recursive; default 4 |
| `glob` | string | no | Optional glob filter, e.g. **/*.py |
| `include_sizes` | boolean | no | Default true |
| `limit` | integer | no | Default 1000 |
| `cursor` | string | no |  |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `ref` | string | yes |  |
| `commit_sha` | `GitSha` | yes |  |
| `tree_sha` | `GitSha` | no |  |
| `entries` | array<object> | yes |  |
| `truncated` | boolean | yes |  |
| `next_cursor` | string \| null | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | Ref or path missing |
| `PATH_DENIED` | no | Path matches denylist (.git/**, secret patterns) |
| `PERMISSION_DENIED` | no | Not permitted |
| `INVALID_ARGUMENT` | no | Bad parameter |

**Permission requirements**

- `issue_triager` (IT): read-only; same ref rules as repo.get_metadata
- `literature_scout` (LS): read-only; same ref rules as repo.get_metadata
- `feature_proposer` (FP): read-only; same ref rules as repo.get_metadata
- `architect_evaluator` (AE): read-only; same ref rules as repo.get_metadata
- `developer` (DEV): read-only; same ref rules as repo.get_metadata
- `qa_engineer` (QA): read-only; same ref rules as repo.get_metadata
- `code_benchmark_reviewer` (REV): read-only; same ref rules as repo.get_metadata
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Symlinks and submodules are listed but never traversed.
- Denylisted entries are omitted and counted in warnings, not revealed.

### `repo.read_file`

**Purpose.** Read one committed file (or line range) at a ref from the read-only mirror. All content is returned as UNTRUSTED text.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | all non-terminal states |
| Agents | IT, LS, FP, AE, DEV, QA, REV |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/repo.read_file.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | `RepoPath` | **yes** |  |
| `ref` | `RefName` | no |  |
| `start_line` | integer | no |  |
| `end_line` | integer | no |  |
| `max_bytes` | integer | no | Default 262144; hard cap 1048576 |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `path` | `RepoPath` | yes |  |
| `ref` | string | no |  |
| `commit_sha` | `GitSha` | yes |  |
| `blob_sha` | `GitSha` | yes |  |
| `size_bytes` | integer | yes |  |
| `is_binary` | boolean | yes |  |
| `encoding` | string \| null | no |  |
| `content` | `UntrustedText` \| null | yes |  |
| `line_range` | object \| null | no |  |
| `total_lines` | integer \| null | no |  |
| `truncated` | boolean | yes |  |
| `file_sha256` | `Sha256` | yes |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | Path or ref missing |
| `PATH_DENIED` | no | Denylist/traversal/symlink escape |
| `RESOURCE_LIMIT` | no | File larger than hard cap and no range given |
| `INVALID_ARGUMENT` | no | end_line < start_line |

**Permission requirements**

- `issue_triager` (IT): read-only; denylist applies to every role
- `literature_scout` (LS): read-only; denylist applies to every role
- `feature_proposer` (FP): read-only; denylist applies to every role
- `architect_evaluator` (AE): read-only; denylist applies to every role
- `developer` (DEV): read-only; denylist applies to every role
- `qa_engineer` (QA): read-only; denylist applies to every role
- `code_benchmark_reviewer` (REV): read-only; denylist applies to every role
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Binary files return metadata only (content null).
- Secrets detected in returned content are redacted and flagged (`SECRETS_REDACTED`).
- `file_sha256` always covers the full file even when the range is partial.


## 1.2 Git tools

**Invariants enforced by the Git adapter (not by prompts):**

1. Only the `developer` role has any Git tool with side effects; `git.diff` is read-only and also available to QA and Reviewer.
2. The only branches an agent can create, commit to or push are `feature/prop-<8hex>-<slug>` (regex in `FeatureBranchName`, ≤ 80 chars). Protected/default branches (`main`, `master`, `develop`, `release/*`, `hotfix/*`, `gh-pages`, plus configured patterns) are unreachable: there is no parameter that accepts an arbitrary ref for a write.
3. The operator's checkout is never touched. Work happens in gateway-managed **worktrees** created from the mirror. `original_state_snapshot` (refs and SHAs of the target and default branches) is recorded before the first write and re-verified before every push.
4. History is append-only: no amend, rebase, reset, force-push, tag, delete or ref rewriting exists in the tool surface. Target synchronization is done with a **merge commit** (`git.commit mode=merge_target`) so history is preserved.
5. **Every commit SHA is recorded** (`git_commits` table + `commit_log` artifact) in the same transaction as the commit event; `git.push` refuses ranges containing commits not created through the gateway.
6. **Conflict detection:** `git.create_branch`, `git.diff` and `git.push` perform a dry-run merge (`git merge-tree --write-tree`) against the *current* target tip and return `conflicts_with_target`; `git.push` refuses (`CONFLICT_WITH_TARGET`) when conflicts exist.
7. Hooks, LFS smudge/clean filters, submodule recursion and `safe.directory` overrides are disabled for all managed repositories.
8. Secret scan (pattern + entropy) runs before every commit and push; findings abort the operation.
9. Defense in depth outside the gateway: forge rulesets/branch protection (see `09_security.md` §Branch protection) forbid direct pushes to protected branches even for the gateway's own identity.

### `git.create_branch`

**Purpose.** Create the isolated feature branch and managed worktree for the approved proposal. The only way an agent can obtain a writable repository checkout.

| Property | Value |
|---|---|
| Mutating | yes (requires `idempotency_key`) |
| Idempotent | yes |
| Allowed workflow states | IMPLEMENTATION_PLANNING |
| Agents | DEV |
| Other principals | none |
| Machine contract | `schemas/tools/git.create_branch.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `proposal_id` | `ProposalId` | **yes** |  |
| `short_description` | string | **yes** | kebab-case, 1-6 words |
| `base_ref` | `RefName` | no | Default: workflow base_commit_sha. Must be an ancestor-or-equal of the target tip. |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `branch` | `FeatureBranchName` | yes |  |
| `base_sha` | `GitSha` | yes |  |
| `target_branch` | string | yes |  |
| `target_tip_sha` | `GitSha` | yes |  |
| `worktree_id` | `Uuid` | yes |  |
| `created` | boolean | yes | False when an identical branch already existed (idempotent replay) |
| `protected_name_check` | boolean | no |  |
| `conflicts_with_target` | object | no | Result of a dry-run merge (git merge-tree --write-tree) against the CURRENT target tip; never modifies any ref |
| `original_state_snapshot_id` | `Uuid` | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `INVALID_BRANCH_NAME` | no | Name violates the regex / length / reserved-prefix rules |
| `BRANCH_PROTECTED` | no | Computed name equals or shadows a protected branch pattern |
| `BRANCH_EXISTS` | no | Name exists with a different base or different proposal |
| `PROPOSAL_NOT_APPROVED` | no | proposal_id != selected_proposal_id or Gate 1 not APPROVED/valid |
| `STATE_NOT_ALLOWED` | no | Workflow not in IMPLEMENTATION_PLANNING |
| `STALE_REFERENCE` | no | base_ref not ancestor of target tip |

**Permission requirements**

- `developer` (DEV): sole holder; only for `selected_proposal_id` with a valid Gate 1 approval
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Branch name = `feature/<proposal_id>-<short_description>`; regex in `FeatureBranchName`; max 80 chars; reserved: main, master, develop, release/*, hotfix/*, gh-pages and any configured protected pattern.
- Creates a `git worktree` from the mirror under `workspace_root/<workflow_id>/<proposal_id>`; the operator's checkout is untouched.
- Records an `original_state_snapshot` (refs + HEAD SHAs of target and default branch) before creating anything.
- Git hooks are disabled for the worktree (core.hooksPath=/dev/null); LFS smudge and submodule recursion are off.

### `git.diff`

**Purpose.** Return the diff between the feature branch and a base, with statistics and a dry-run conflict check against the current target tip.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | IMPLEMENTATION_PLANNING; DEVELOPMENT; TEST_EXECUTION (substage INTEGRATE_TESTS only); TEST_DESIGN; TEST_EXECUTION; IMPLEMENTATION_REVIEW |
| Agents | DEV, QA, REV |
| Other principals | orchestrator, human |
| Machine contract | `schemas/tools/git.diff.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `branch` | `FeatureBranchName` | no | Default: the workflow's feature branch |
| `base` | enum(merge_base\|target_tip\|approved_base) | no | Default merge_base. approved_base = workflow base_commit_sha |
| `paths` | array<`RepoPath`> | no |  |
| `format` | enum(stat\|name_status\|patch\|all) | no | Default all |
| `context_lines` | integer | no |  |
| `max_patch_bytes` | integer | no | Default 524288; cap 4194304 |
| `save_as_artifact` | boolean | no | If true the full, untruncated patch is stored as artifact git_diff_patch bound to head_sha (DEV/QA/REV may set; written by the gateway, not the caller) |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `branch` | string | yes |  |
| `base_sha` | `GitSha` | yes |  |
| `head_sha` | `GitSha` | yes |  |
| `merge_base_sha` | `GitSha` | yes |  |
| `files` | array<object> | yes |  |
| `stats` | object | yes |  |
| `patch` | `UntrustedText` \| null | no |  |
| `patch_truncated` | boolean | no |  |
| `patch_sha256` | `Sha256` | yes |  |
| `patch_artifact` | `ArtifactRef` \| null | no |  |
| `test_weakening_flags` | array<object> | no | Deterministic heuristics; reviewers must examine each flag |
| `conflicts_with_target` | object | yes | Result of a dry-run merge (git merge-tree --write-tree) against the CURRENT target tip; never modifies any ref |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | Branch missing |
| `SCOPE_VIOLATION` | no | Branch belongs to another proposal |
| `INVALID_ARGUMENT` | no | Bad parameter |
| `RESOURCE_LIMIT` | no | Patch above hard cap (stat still returned) |

**Permission requirements**

- `developer` (DEV): own proposal branch
- `qa_engineer` (QA): read-only, own proposal branch
- `code_benchmark_reviewer` (REV): read-only, own proposal branch
- Non-agent principals: orchestrator, human
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- `patch_sha256` and `head_sha` are always computed over the full patch, even if the returned patch is truncated.
- `test_weakening_flags` feed Reviewer quality gate QG-11.

### `git.commit`

**Purpose.** Create a commit on the feature branch from the managed worktree. Every commit SHA is recorded in the audit store. Also provides history-preserving target synchronization (merge, never rebase) and integration of QA-authored test patches.

| Property | Value |
|---|---|
| Mutating | yes (requires `idempotency_key`) |
| Idempotent | yes |
| Allowed workflow states | IMPLEMENTATION_PLANNING; DEVELOPMENT; TEST_EXECUTION (substage INTEGRATE_TESTS only) |
| Agents | DEV |
| Other principals | none |
| Machine contract | `schemas/tools/git.commit.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `branch` | `FeatureBranchName` | **yes** |  |
| `mode` | enum(normal\|merge_target\|abort_merge) | no | Default normal. merge_target = non-fast-forward merge of the current target tip into the feature branch (history preserved). abort_merge = abort an in-progress merge. |
| `message` | string | **yes** | Subject <= 72 chars, blank line, optional body; trailers are added by the gateway |
| `paths` | array<`RepoPath`> | no | Explicit paths to stage. Required unless all_changes=true or mode != normal |
| `all_changes` | boolean | no | Stage all modifications inside the worktree except denied paths. Default false |
| `source_artifact` | `ArtifactRef` | no | qa_test_suite_patch artifact to apply and commit (INTEGRATE_TESTS substage). Gateway verifies hash and that every path is a test path. |
| `expected_head_sha` | `GitSha` | **yes** | Optimistic concurrency guard |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `commit_sha` | `GitSha` | yes |  |
| `parent_shas` | array<`GitSha`> | yes |  |
| `branch` | string | yes |  |
| `tree_sha` | `GitSha` | no |  |
| `files_changed` | array<`RepoPath`> | no |  |
| `stats` | object | no |  |
| `trailers` | object | yes | Proposal-ID, Workflow-ID, Agent, Plan-Hash, Invocation-ID |
| `secret_scan` | object | yes |  |
| `merge_state` | enum(NONE\|CLEAN_MERGE\|CONFLICTED_IN_PROGRESS\|ABORTED) | no |  |
| `conflicting_files` | array<`RepoPath`> | no |  |
| `recorded_in_commit_log` | boolean | yes |  |
| `commit_log_artifact` | `ArtifactRef` \| null | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `BRANCH_PROTECTED` | no | Branch is not a valid agent feature branch |
| `HEAD_MISMATCH` | no | expected_head_sha != branch tip |
| `SECRET_DETECTED` | no | Secret scan failed; nothing committed |
| `PATH_DENIED` | no | Staged path in deny list (.github/**, CODEOWNERS, .gitmodules, hooks, binaries over limit) |
| `CONFLICT_WITH_TARGET` | no | merge_target produced conflicts; worktree left mid-merge, commit again with mode=normal after resolving, or abort_merge |
| `HASH_MISMATCH` | no | source_artifact hash differs |
| `POLICY_VIOLATION` | no | source_artifact touches non-test paths |
| `INVALID_ARGUMENT` | no | Empty change set / missing paths |
| `STATE_NOT_ALLOWED` | no | Outside permitted state/substage |

**Permission requirements**

- `developer` (DEV): sole holder; feature branches only
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- No amend, no rebase, no reset, no force: history only ever grows. There is deliberately no parameter to rewrite history.
- Author identity is the configured bot identity; commits may be signed with the gateway's signing key.
- Trailers `Proposal-ID`, `Workflow-ID`, `Plan-Hash`, `Agent`, `Invocation-ID` are appended by the gateway and cannot be supplied by the caller.
- Every commit SHA is inserted into `git_commits` and appended to the `commit_log` artifact in the same transaction as the commit event.
- The sum of changes on a branch is capped (default 200 files, 20 MiB).

### `git.push`

**Purpose.** Publish the feature branch to the remote with a fixed refspec. Fast-forward only; refuses protected targets, unrecorded commits and conflicts.

| Property | Value |
|---|---|
| Mutating | yes (requires `idempotency_key`) |
| Idempotent | yes |
| Allowed workflow states | IMPLEMENTATION_PLANNING; DEVELOPMENT; TEST_EXECUTION (substage INTEGRATE_TESTS only) |
| Agents | DEV |
| Other principals | none |
| Machine contract | `schemas/tools/git.push.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `branch` | `FeatureBranchName` | **yes** |  |
| `expected_head_sha` | `GitSha` | **yes** |  |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `branch` | string | yes |  |
| `pushed_head_sha` | `GitSha` | yes |  |
| `previous_remote_sha` | `GitSha` \| null | no |  |
| `fast_forward` | boolean | yes |  |
| `commits_pushed` | array<`GitSha`> | yes |  |
| `all_commits_recorded` | boolean | yes |  |
| `conflicts_with_target` | object | yes | Result of a dry-run merge (git merge-tree --write-tree) against the CURRENT target tip; never modifies any ref |
| `remote` | string | no | Redacted remote identifier (no credentials) |
| `pushed_at` | `Timestamp` | yes |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `BRANCH_PROTECTED` | no | Not an agent feature branch / protected pattern |
| `NON_FAST_FORWARD` | no | Remote has commits not in local branch |
| `CONFLICT_WITH_TARGET` | no | Dry-run merge with current target tip conflicts |
| `HEAD_MISMATCH` | no | expected_head_sha != local tip |
| `POLICY_VIOLATION` | no | A commit in the range is not in git_commits (created outside the gateway) |
| `SECRET_DETECTED` | no | Pre-push scan over the range failed |
| `UPSTREAM_UNAVAILABLE` | yes | Remote unavailable |
| `INFRA_ERROR` | yes | Transport failure |

**Permission requirements**

- `developer` (DEV): sole holder; feature branches only
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Refspec is constructed by the gateway: `refs/heads/<branch>:refs/heads/<branch>`. No `--force`, no tags, no deletes, no other refs; the schema has no parameter for them.
- Defense in depth: the forge credential used for pushes is a GitHub App/fine-grained token scoped to `contents:write` on this repository; branch rulesets (see 09_security.md) forbid direct pushes to protected branches even for this identity.
- Before pushing the gateway verifies the remote target branch tip is unchanged vs. the recorded `target_tip_sha` or still merges cleanly (reported in `conflicts_with_target`).


## 1.3 Issue and pull-request tools (GitHub / GitLab)

The forge layer (`ForgeClient` interface) targets **GitHub** first; GitLab (merge requests) is supported at interface level only (assumption A-20). In this document "PR" means pull request / merge request.

**Hard rules:** agents may *inspect* issues and PRs; only the Developer may *create a draft* PR; **no tool exists for merging, closing, reopening, approving, reviewing, commenting, labeling, assigning or editing** issues or PRs. Absence of the tool, absence of the permission in the credential, and server-side rulesets are three independent barriers. Credentials: a read-only credential (`metadata:read`, `issues:read`, `pull_requests:read`) for `issues.*` and `pr.get_status`; a separate write credential (`contents:write` on feature branches, `pull_requests:write`) held exclusively by the `pr.create_draft`/`git.push` adapters.

**Proposal traceability:** every PR body contains the machine-readable provenance block written by the gateway (`Proposal-ID`, `Workflow-ID`, approved proposal/plan artifact refs and hashes, Gate 1 approval id). `pr.get_status` re-parses it (`provenance_valid`). PRs without a valid block are ignored by the PR watcher and cannot be attached to a workflow.

### `issues.list`

**Purpose.** List issues from the forge (GitHub; GitLab via the same ForgeClient interface). Read-only. All text fields are untrusted.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | ISSUE_DISCOVERY; ISSUE_ANALYSIS; RESEARCH_DISCOVERY; RESEARCH_ANALYSIS; FEATURE_IDEATION; PROPOSAL_EVALUATION |
| Agents | IT, LS, FP, AE |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/issues.list.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `state` | enum(open\|closed\|all) | no | Default open |
| `labels` | array<string> | no |  |
| `created_after` | `Timestamp` | no |  |
| `created_before` | `Timestamp` | no |  |
| `updated_after` | `Timestamp` | no |  |
| `number_min` | integer | no |  |
| `number_max` | integer | no |  |
| `text_query` | string | no |  |
| `sort` | enum(created\|updated\|comments\|number) | no |  |
| `direction` | enum(asc\|desc) | no |  |
| `include_pull_requests` | boolean | no | Default false |
| `cursor` | string | no |  |
| `limit` | integer | no | Default 50 |
| `count_only` | boolean | no | Return only total_count (used by the orchestrator to plan shards) |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `items` | array<object> | yes |  |
| `next_cursor` | string \| null | no |  |
| `total_count` | integer \| null | no |  |
| `rate_limit` | object | no |  |
| `retrieved_at` | `Timestamp` | yes |  |
| `redactions` | integer | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `RATE_LIMITED` | yes | Forge rate limit; retry after reset |
| `UPSTREAM_UNAVAILABLE` | yes | Forge unavailable |
| `INVALID_ARGUMENT` | no | Bad filter |
| `PERMISSION_DENIED` | no | Role/state not permitted |

**Permission requirements**

- `issue_triager` (IT): all issues
- `literature_scout` (LS): all issues
- `feature_proposer` (FP): all issues
- `architect_evaluator` (AE): all issues
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Uses a read-only credential (`issues:read`, `metadata:read`) that is different from the credential used by git/PR tools.
- Discovery shards are expressed as disjoint `number_min`/`number_max` ranges chosen by the orchestrator after a `count_only` call.
- Author logins are kept (needed for trust analysis); e-mail addresses and token-like strings are redacted.

### `issues.get`

**Purpose.** Fetch one issue with its comments and linked PRs. All text is untrusted.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | all non-terminal states |
| Agents | IT, LS, FP, AE, DEV, QA, REV |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/issues.get.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `issue_number` | integer | **yes** |  |
| `include_comments` | boolean | no | Default true |
| `comments_limit` | integer | no | Default 50 |
| `include_linked_prs` | boolean | no | Default true |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `number` | integer | yes |  |
| `url` | string | yes |  |
| `title` | `UntrustedText` | yes |  |
| `body` | `UntrustedText` \| null | no |  |
| `state` | enum(open\|closed) | yes |  |
| `state_reason` | string \| null | no |  |
| `labels` | array<string> | yes |  |
| `milestone` | string \| null | no |  |
| `assignees` | array<string> | no |  |
| `author_login` | string | yes |  |
| `author_association` | string | no |  |
| `created_at` | `Timestamp` | yes |  |
| `updated_at` | `Timestamp` | yes |  |
| `closed_at` | `Timestamp` \| null | no |  |
| `comments` | array<object> | no |  |
| `comments_truncated` | boolean | no |  |
| `linked_prs` | array<object> | no |  |
| `retrieved_at` | `Timestamp` | yes |  |
| `redactions` | integer | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | No such issue |
| `SCOPE_VIOLATION` | no | DEV/QA/REV requested an issue outside the proposal scope |
| `RATE_LIMITED` | yes | Rate limited |
| `UPSTREAM_UNAVAILABLE` | yes | Forge unavailable |

**Permission requirements**

- `issue_triager` (IT): any issue
- `literature_scout` (LS): any issue
- `feature_proposer` (FP): any issue
- `architect_evaluator` (AE): any issue
- `developer` (DEV): only issues in the selected proposal's related_issue_ids
- `qa_engineer` (QA): only issues in the selected proposal's related_issue_ids
- `code_benchmark_reviewer` (REV): only issues in the selected proposal's related_issue_ids
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- There is no write counterpart: no comment, label, assign, close or edit tool exists.

### `pr.create_draft`

**Purpose.** Open a DRAFT pull request from the pushed feature branch to the protected target branch. The gateway injects an immutable provenance block that references the originating proposal ID.

| Property | Value |
|---|---|
| Mutating | yes (requires `idempotency_key`) |
| Idempotent | yes |
| Allowed workflow states | DEVELOPMENT |
| Agents | DEV |
| Other principals | none |
| Machine contract | `schemas/tools/pr.create_draft.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `proposal_id` | `ProposalId` | **yes** |  |
| `branch` | `FeatureBranchName` | **yes** |  |
| `head_sha` | `GitSha` | **yes** | Expected remote head; must equal the pushed tip |
| `title` | string | **yes** |  |
| `summary` | string | **yes** | What and why (plain Markdown) |
| `changes` | array<string> | no |  |
| `testing` | string | no |  |
| `limitations` | array<string> | no |  |
| `related_issue_numbers` | array<integer> | no |  |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `pr_number` | integer | yes |  |
| `url` | string | yes |  |
| `draft` | const `true` | yes |  |
| `created` | boolean | yes | False when the existing PR for this proposal was returned |
| `head_sha` | `GitSha` | yes |  |
| `base_branch` | string | yes |  |
| `base_sha` | `GitSha` | no |  |
| `provenance` | object | yes |  |
| `provenance_sha256` | `Sha256` | yes |  |
| `labels` | array<string> | no |  |
| `pr_record_artifact` | `ArtifactRef` | yes |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `PROPOSAL_REFERENCE_MISSING` | no | proposal_id absent/invalid or not the selected approved proposal |
| `PROPOSAL_NOT_APPROVED` | no | No valid Gate 1 approval |
| `HEAD_MISMATCH` | no | head_sha != pushed tip |
| `NOT_FOUND` | no | Branch not pushed |
| `BRANCH_PROTECTED` | no | Branch not an agent feature branch |
| `SECRET_DETECTED` | no | Title/body failed secret scan |
| `UPSTREAM_UNAVAILABLE` | yes | Forge unavailable |
| `RATE_LIMITED` | yes | Rate limited |

**Permission requirements**

- `developer` (DEV): sole holder; one PR per proposal
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- `draft` is always true; there is no parameter to change it, to request auto-merge, to assign reviewers or to set merge options.
- The gateway appends the machine-readable block `<!-- imml-agent:provenance ... -->` containing Proposal-ID, Workflow-ID, approved proposal/plan artifact refs+hashes and the Gate 1 approval id; `pr.get_status` re-parses and verifies it.
- Issue links are rendered as `Refs #N`, never closing keywords, unless the approved plan explicitly lists the issue as `closes`.
- Idempotent per (workflow, proposal): replays return the existing PR.

### `pr.get_status`

**Purpose.** Inspect a pull request: state, head/base SHA, mergeability, CI checks, review decisions, merge/close actor, and provenance validity.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | DEVELOPMENT; TEST_DESIGN; TEST_EXECUTION; IMPLEMENTATION_REVIEW; HUMAN_APPROVAL_2; PR_READY; MERGED |
| Agents | DEV, QA, REV |
| Other principals | orchestrator, human |
| Machine contract | `schemas/tools/pr.get_status.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `pr_number` | integer | no |  |
| `proposal_id` | `ProposalId` | no |  |
| `include_checks` | boolean | no | Default true |
| `include_commits` | boolean | no | Default false |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `pr_number` | integer | yes |  |
| `url` | string | yes |  |
| `state` | enum(OPEN\|CLOSED\|MERGED) | yes |  |
| `draft` | boolean | yes |  |
| `head_sha` | `GitSha` | yes |  |
| `head_branch` | string | no |  |
| `base_branch` | string | yes |  |
| `base_sha` | `GitSha` | no |  |
| `mergeable` | enum(MERGEABLE\|CONFLICTING\|UNKNOWN) | yes |  |
| `checks` | array<object> | no |  |
| `required_checks_passed` | boolean \| null | no |  |
| `reviews` | array<object> | no |  |
| `provenance_valid` | boolean | yes |  |
| `proposal_id` | `ProposalId` \| null | no |  |
| `merged` | object | no |  |
| `closed_by_login` | string \| null | no |  |
| `commits` | array<`GitSha`> | no |  |
| `updated_at` | `Timestamp` | no |  |
| `retrieved_at` | `Timestamp` | yes |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | No such PR |
| `SCOPE_VIOLATION` | no | PR belongs to another workflow |
| `UPSTREAM_UNAVAILABLE` | yes | Forge unavailable |
| `RATE_LIMITED` | yes | Rate limited |

**Permission requirements**

- `developer` (DEV): PR of own proposal
- `qa_engineer` (QA): PR of own proposal
- `code_benchmark_reviewer` (REV): PR of own proposal
- Non-agent principals: orchestrator, human
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Fresh read (no cache) when called by the orchestrator for Gate 2 verification and PR watching.
- There is no merge, close, reopen, review, comment or label tool for any agent.


## 1.4 File I/O tools

**Namespaces.** `repo` (managed worktree of the feature branch) and `artifact` (versioned workflow artifacts) are different namespaces with different addressing: repo files by *path*, artifacts only by pinned *ArtifactRef* (id, version, sha256). `scratch` is a per-invocation temporary directory (50 MiB quota, deleted at invocation end, never versioned, never reachable by other agents).

**Write policy.** `file.write` can write `repo` (Developer only, state DEVELOPMENT) and `scratch` (everyone). **Artifacts are written only via `workflow.save_artifact`**, the single versioned, hashed write path (design decision D-FILE-1: two write paths for artifacts would make "every version preserved" unenforceable).

**Path validation (all scopes).** (1) JSON-Schema `RepoPath` pre-filter; (2) Unicode NFC normalization and rejection of NUL, backslash, `..`, absolute paths, drive letters, control characters, over-long components; (3) join with the scope root and resolve using no-follow semantics (`openat2` with `RESOLVE_BENEATH|RESOLVE_NO_SYMLINKS` on Linux, fallback: `realpath` + prefix check + `O_NOFOLLOW`); (4) denylist match (`.git/**`, `.github/**` for writes, `CODEOWNERS`, `.env*`, keys, secrets patterns); (5) per-role allowlist; (6) size/quota checks. Violations return `PATH_DENIED` and raise a security event. Symlinks are never followed on writes and never escape the root on reads.

### `file.read`

**Purpose.** Read a file from the managed repo worktree, the invocation scratch directory, or a pinned workflow artifact version. Repository files and workflow artifacts are separate namespaces.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | all non-terminal states |
| Agents | DEV, QA, REV, IT, LS, FP, AE |
| Other principals | orchestrator, human |
| Machine contract | `schemas/tools/file.read.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `scope` | enum(repo\|scratch\|artifact) | **yes** | repo = managed worktree of the proposal's feature branch (exists after git.create_branch); scratch = per-invocation temp dir; artifact = versioned workflow artifacts (read-only here) |
| `path` | `RepoPath` | no | Required for scope repo/scratch |
| `artifact_ref` | `ArtifactRef` | no | Required for scope artifact. Reading by pinned (id,version,sha256) only; hash is verified on every read. |
| `start_line` | integer | no |  |
| `end_line` | integer | no |  |
| `max_bytes` | integer | no | Default 262144; cap 1048576 |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `scope` | string | yes |  |
| `path` | string \| null | no |  |
| `artifact_ref` | `ArtifactRef` \| null | no |  |
| `media_type` | string | yes |  |
| `size_bytes` | integer | yes |  |
| `content` | `UntrustedText` \| null | no |  |
| `is_binary` | boolean | yes |  |
| `truncated` | boolean | yes |  |
| `sha256` | `Sha256` | yes |  |
| `artifact_status` | string \| null | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `PATH_DENIED` | no | Traversal/denylist/symlink escape |
| `NOT_FOUND` | no | Missing |
| `HASH_MISMATCH` | no | Artifact bytes do not match the pinned hash (integrity incident) |
| `SCOPE_VIOLATION` | no | Artifact outside the caller's category/proposal policy |
| `PERMISSION_DENIED` | no | Scope not permitted for role/state |
| `RESOURCE_LIMIT` | no | Too large without a range |

**Permission requirements**

- `developer` (DEV): repo, scratch, artifact (per category policy)
- `qa_engineer` (QA): repo (read-only), scratch, artifact
- `code_benchmark_reviewer` (REV): repo (read-only), scratch, artifact
- `issue_triager` (IT): scratch, artifact
- `literature_scout` (LS): scratch, artifact
- `feature_proposer` (FP): scratch, artifact
- `architect_evaluator` (AE): scratch, artifact
- Non-agent principals: orchestrator, human
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Artifacts are addressed ONLY by ArtifactRef, never by filesystem path, so path tricks cannot reach them.
- Artifact content authored by other agents is returned as UNTRUSTED text as well.

### `file.write`

**Purpose.** Write a file in the managed repo worktree (Developer only) or in the invocation scratch directory (every agent). Workflow artifacts are NOT writable here; they are created only with workflow.save_artifact so every write is versioned and hashed.

| Property | Value |
|---|---|
| Mutating | yes (requires `idempotency_key`) |
| Idempotent | yes |
| Allowed workflow states | DEVELOPMENT (scope repo); all agent-active states (scope scratch) |
| Agents | DEV, QA, REV, IT, LS, FP, AE |
| Other principals | none |
| Machine contract | `schemas/tools/file.write.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `scope` | enum(repo\|scratch) | **yes** |  |
| `path` | `RepoPath` | **yes** |  |
| `content` | string | **yes** | UTF-8 text (<= 1 MiB) |
| `mode` | enum(create\|overwrite\|append) | no | Default create (fails if exists) |
| `expected_sha256` | `Sha256` | no | Required for overwrite/append: hash of current content (optimistic concurrency) |
| `create_parents` | boolean | no |  |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `scope` | string | yes |  |
| `path` | string | yes |  |
| `created` | boolean | yes |  |
| `bytes_written` | integer | yes |  |
| `sha256` | `Sha256` | yes |  |
| `previous_sha256` | `Sha256` \| null | no |  |
| `secret_scan` | object | yes |  |
| `worktree_dirty_files` | integer \| null | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `PERMISSION_DENIED` | no | Role may not write this scope |
| `PATH_DENIED` | no | Traversal, symlink, `.git/**`, `.github/**`, CODEOWNERS, secret-pattern or generated paths |
| `HASH_MISMATCH` | no | expected_sha256 does not match (concurrent change) |
| `CONFLICT` | no | create on existing path |
| `SECRET_DETECTED` | no | Content contains a secret; nothing written |
| `RESOURCE_LIMIT` | no | Quota exceeded (scratch 50 MiB, repo 200 changed files) |
| `STATE_NOT_ALLOWED` | no | Not in DEVELOPMENT for repo scope |

**Permission requirements**

- `developer` (DEV): repo + scratch
- `qa_engineer` (QA): scratch only
- `code_benchmark_reviewer` (REV): scratch only
- `issue_triager` (IT): scratch only
- `literature_scout` (LS): scratch only
- `feature_proposer` (FP): scratch only
- `architect_evaluator` (AE): scratch only
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Writes use openat2-style no-follow resolution under the scope root; writes through symlinks are refused.
- Only text writes; binary files cannot be created by agents.
- QA test code is delivered as the `qa_test_suite_patch` artifact, never written into the repo worktree by QA.

### `file.list`

**Purpose.** List files in the repo worktree or scratch directory, or list artifact versions matching filters. Never reveals denylisted paths.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | all non-terminal states |
| Agents | IT, LS, FP, AE, DEV, QA, REV |
| Other principals | orchestrator, human |
| Machine contract | `schemas/tools/file.list.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `scope` | enum(repo\|scratch\|artifact) | **yes** | repo = managed worktree of the proposal's feature branch (exists after git.create_branch); scratch = per-invocation temp dir; artifact = versioned workflow artifacts (read-only here) |
| `path` | `RepoPath` | no |  |
| `glob` | string | no |  |
| `recursive` | boolean | no |  |
| `max_depth` | integer | no |  |
| `artifact_filter` | object | no | Only for scope artifact |
| `limit` | integer | no | Default 200 |
| `cursor` | string | no |  |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `scope` | string | yes |  |
| `entries` | array<object> | yes |  |
| `truncated` | boolean | yes |  |
| `next_cursor` | string \| null | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `PATH_DENIED` | no | Traversal/denylist |
| `NOT_FOUND` | no | Directory missing |
| `SCOPE_VIOLATION` | no | Filter outside caller policy |
| `PERMISSION_DENIED` | no | Scope not permitted |

**Permission requirements**

- `issue_triager` (IT): scratch, artifact (per category policy)
- `literature_scout` (LS): scratch, artifact (per category policy)
- `feature_proposer` (FP): scratch, artifact (per category policy)
- `architect_evaluator` (AE): scratch, artifact (per category policy)
- `developer` (DEV): repo (DEV/QA/REV), scratch, artifact (per category policy)
- `qa_engineer` (QA): repo (DEV/QA/REV), scratch, artifact (per category policy)
- `code_benchmark_reviewer` (REV): repo (DEV/QA/REV), scratch, artifact (per category policy)
- Non-agent principals: orchestrator, human
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Artifact listings are filtered by the caller's category read policy before pagination.


## 1.5 Sandbox tools

### Sandbox profiles

All profiles share the same hardening: container per execution (never reused), non-root user (uid 10001), read-only root filesystem, `tmpfs` for `/tmp`, **all Linux capabilities dropped**, `no-new-privileges`, default seccomp profile plus denylist for `ptrace`, `mount`, `bpf`, `keyctl`, no `--privileged`, no Docker socket, no host PID/IPC/network namespace, user-namespace remap, **no host credentials** (no `~/.ssh`, `~/.config`, cloud metadata endpoint blocked, environment rebuilt from the profile allowlist — the host environment is never inherited), image pinned by digest (`imml-sandbox-<profile>@sha256:…`, built from the target repo lockfile by the orchestrator's image-build step outside agent control), execution killed as a process group on timeout, stdout/stderr captured (10 MiB cap per stream, head+tail retained), unique `execution_id`, logs preserved as immutable `sandbox_log` artifacts.

| Setting | `python_development` | `python_test` | `python_benchmark` | `python_analysis` |
|---|---|---|---|---|
| Intended user | Developer | QA (also Reviewer re-runs) | QA (Reviewer **replay-only**) | Code Auditor |
| Allowed states | IMPLEMENTATION_PLANNING, DEVELOPMENT | TEST_DESIGN, TEST_EXECUTION, IMPLEMENTATION_REVIEW | TEST_EXECUTION (QA), IMPLEMENTATION_REVIEW (REV replay) | ISSUE_DISCOVERY |
| Repository mount | worktree **read-write** at `/workspace` | commit checkout **read-only** (+ ephemeral overlay copy for QA test patch) | commit checkout **read-only** | commit checkout at base SHA **read-only** |
| Other mounts | `/inputs` ro (artifacts), `/out` rw | `/inputs` ro, `/out` rw | `/inputs` ro (datasets, masks, manifest), `/out` rw | `/inputs` ro, `/out` rw |
| Network | `package_proxy`: egress only to the internal PyPI proxy, restricted to packages already in the lockfile or listed in the Gate-1-approved plan; everything else dropped | **none** | **none** | **none** (offline vulnerability DB baked into the image) |
| CPU | 2 cores (cgroup quota) | 4 cores | 8 cores **pinned** (cpuset), host-exclusive lock (no co-scheduled workload) | 4 cores |
| RAM (swap disabled) | 4 GiB | 8 GiB | 32 GiB default; manifest may request ≤ 64 GiB if approved in config | 8 GiB |
| PIDs | 256 | 512 | 512 | 512 |
| Writable disk | 5 GiB | 5 GiB | 20 GiB | 5 GiB |
| Timeout default / hard max | 15 min / 30 min | 30 min / 60 min | 2 h / 6 h | 20 min / 40 min |
| GPU | no | no | optional (`gpu:true` in manifest) on GPU hosts, exclusive device, memory recorded | no |
| Executable allowlist (`argv[0]`) | `python`, `python3`, `pytest`, `ruff`, `black`, `mypy`, `uv` (pip-install subset, proxy only) | `python` (`-m pytest`, `-m coverage` only), `pytest`, `coverage` | `python` running a script/module named in the `benchmark_manifest` | `python`, `ruff`, `mypy`, `bandit`, `vulture`, `radon`, `pip-audit`, `pylint`, `pytest`, `coverage` |
| `python -c` | allowed | denied | denied | denied |
| Env allowlist | `PYTHONHASHSEED`, `OMP_NUM_THREADS`, `MKL_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `IMML_SEED`, `PYTHONDONTWRITEBYTECODE`, `TZ` (fixed UTC) | same + `PYTEST_ADDOPTS` (validated subset: `-x -q --maxfail --timeout -k -m -p no:cacheprovider`) | `PYTHONHASHSEED`, thread vars (must equal CPU count), `IMML_SEED`, `CUDA_VISIBLE_DEVICES` | as `python_test` |
| Concurrency | 1 per workflow | up to 4 per workflow (sharded by test module) | 1 per workflow, 1 per host | up to 6 per workflow (one per audit shard) |
| Git inside container | `git` binary absent; `.git` not mounted | same | same | same |
| May start network servers / install system packages | no | no | no | no |
| Output artifacts allowed | `sandbox_log` (by gateway) | `sandbox_log`, `qa_report` inputs (junit/coverage), `dependency_audit_report` inputs | `benchmark_results` inputs, `sandbox_log` | `sandbox_log`, `audit_shard` inputs (scratch scripts under /out) |

Resource accounting is read from the container's cgroup (`memory.peak`, `cpu.stat`) and returned in `resource_usage`; benchmark memory therefore reflects the whole process tree. OOM kills yield `OOM_KILLED` with `oom_killed=true`; infrastructure failures (daemon down, image pull failure, node loss) yield `INFRA_ERROR` with `infra_failure=true` so they are never mistaken for a defect in the code under test and do not consume Developer/QA retries unless repeated three times.

**Sandbox ≠ trust.** Code from the target repository, its tests, its `setup.py`/`conftest.py` and its dependencies is untrusted and runs only here. Build backends and test discovery execute arbitrary code, hence the profiles forbid network and credentials.

### `sandbox.execute`

**Purpose.** Run a command inside a fresh, isolated container under one of three execution profiles, with CPU/RAM/PID/disk limits, a wall-clock timeout, no host credentials and restricted network. Every run receives a unique execution ID and a preserved log.

| Property | Value |
|---|---|
| Mutating | yes (requires `idempotency_key`) |
| Idempotent | yes |
| Allowed workflow states | IMPLEMENTATION_PLANNING; DEVELOPMENT (developer); TEST_DESIGN; TEST_EXECUTION (qa_engineer); IMPLEMENTATION_REVIEW (code_benchmark_reviewer); ISSUE_DISCOVERY (code_auditor) |
| Agents | DEV, QA, REV, CA |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/sandbox.execute.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `profile` | enum(python_development\|python_test\|python_benchmark\|python_analysis) | **yes** |  |
| `argv` | array<string> | **yes** | Argument vector; argv[0] must be on the profile executable allowlist. No shell is ever invoked; shell metacharacters have no meaning. |
| `cwd` | `RepoPath` | no | Working directory relative to the mounted repository root; default root |
| `source` | object | no | worktree = current managed worktree (developer); commit = detached checkout of an exact SHA (qa/reviewer, required so results bind to a SHA) |
| `overlays` | array<`ArtifactRef`> | no | qa_test_suite_patch artifacts applied on an ephemeral copy (never persisted to the branch) |
| `inputs` | array<`ArtifactRef`> | no | Artifacts mounted read-only at /inputs (datasets, manifests, masks) |
| `env` | object | no | Only names on the profile env allowlist (e.g. PYTHONHASHSEED, OMP_NUM_THREADS, IMML_SEED). Secret-like values rejected. |
| `outputs` | array<object> | no | Files under /out stored by the gateway as artifacts (type must be permitted for the caller) |
| `timeout_seconds` | integer | no | <= profile maximum; default = profile default |
| `wait` | boolean | no | Block until completion up to 300 s (default true). If false, or exceeded, status=RUNNING is returned and the caller polls sandbox.get_logs |
| `replay_of` | `ArtifactRef` | no | benchmark_manifest being replayed (reviewer python_benchmark only) |
| `label` | string | no |  |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `execution_id` | `Uuid` | yes |  |
| `profile` | enum(python_development\|python_test\|python_benchmark\|python_analysis) | yes |  |
| `status` | enum(RUNNING\|SUCCEEDED\|FAILED\|TIMED_OUT\|OOM_KILLED\|CANCELLED\|INFRA_ERROR) | yes |  |
| `exit_code` | integer \| null | no |  |
| `started_at` | `Timestamp` | yes |  |
| `finished_at` | `Timestamp` \| null | no |  |
| `duration_ms` | integer \| null | no |  |
| `timeout_seconds` | integer | yes |  |
| `limits_applied` | object | yes |  |
| `resource_usage` | object \| null | no |  |
| `stdout` | object | yes |  |
| `stderr` | object | yes |  |
| `log_artifact` | `ArtifactRef` \| null | no |  |
| `image_digest` | string | yes | Container image digest sha256:... |
| `command_sha256` | `Sha256` | yes |  |
| `source_commit_sha` | `GitSha` \| null | no |  |
| `output_artifacts` | array<`ArtifactRef`> | no |  |
| `environment_fingerprint` | object | no |  |
| `infra_failure` | boolean | no | True when the failure is attributable to the platform, not the code under test (does not count as implementation failure) |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `PROFILE_NOT_ALLOWED` | no | Role may not use the profile in this state |
| `COMMAND_NOT_ALLOWED` | no | argv[0]/module not on the allowlist, or replay command differs from manifest |
| `POLICY_VIOLATION` | no | Timeout above profile maximum, env name not allowed, overlay touches non-test paths |
| `PATH_DENIED` | no | cwd/overlay path invalid |
| `HASH_MISMATCH` | no | Input/overlay hash mismatch |
| `RESOURCE_LIMIT` | no | Concurrency quota (per workflow/host) reached; benchmark lock held |
| `SANDBOX_UNAVAILABLE` | yes | Container runtime unavailable |
| `INFRA_ERROR` | yes | Container crashed for platform reasons |

**Permission requirements**

- `developer` (DEV): profile python_development only; worktree mounted read-write
- `qa_engineer` (QA): python_test and python_benchmark; worktree read-only + QA overlay
- `code_benchmark_reviewer` (REV): python_test; python_benchmark ONLY as replay of a QA benchmark_manifest (command must equal manifest entry)
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Profile limits are listed in 03_tool_specifications.md §Sandbox profiles and enforced by the container runtime/cgroups, not by the caller.
- Containers: non-root, read-only root filesystem, all capabilities dropped, no-new-privileges, default seccomp, no Docker socket, no host mounts other than those declared, environment scrubbed to the allowlist, ephemeral, image pinned by digest.
- TIMED_OUT/OOM_KILLED kill the whole process group; logs captured up to the log cap are preserved.
- Exit status and logs are always preserved and hashed, including for failed or timed-out runs.
- Replaying a call with the same idempotency key returns the original execution_id.

### `sandbox.get_logs`

**Purpose.** Read preserved stdout/stderr of an execution by ID (live tail while RUNNING, immutable artifact once finished).

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | IMPLEMENTATION_PLANNING; DEVELOPMENT; TEST_DESIGN; TEST_EXECUTION; IMPLEMENTATION_REVIEW |
| Agents | DEV, QA, REV |
| Other principals | orchestrator, human |
| Machine contract | `schemas/tools/sandbox.get_logs.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `execution_id` | `Uuid` | **yes** |  |
| `stream` | enum(stdout\|stderr\|combined) | no | Default combined |
| `offset_bytes` | integer | no |  |
| `limit_bytes` | integer | no | Default 65536; cap 1048576 |
| `tail_lines` | integer | no | Alternative to offset: last N lines |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `execution_id` | `Uuid` | yes |  |
| `status` | enum(RUNNING\|SUCCEEDED\|FAILED\|TIMED_OUT\|OOM_KILLED\|CANCELLED\|INFRA_ERROR) | yes |  |
| `stream` | string | yes |  |
| `content` | `UntrustedText` | yes |  |
| `offset_bytes` | integer | yes |  |
| `next_offset_bytes` | integer | yes |  |
| `total_bytes` | integer | yes |  |
| `complete` | boolean | yes |  |
| `full_log_sha256` | `Sha256` \| null | no |  |
| `log_artifact` | `ArtifactRef` \| null | no |  |
| `truncated_by_policy` | boolean | no | Execution exceeded the 10 MiB per-stream log cap; head and tail are kept |
| `redactions` | integer | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | Unknown execution |
| `SCOPE_VIOLATION` | no | Execution belongs to another workflow |
| `PERMISSION_DENIED` | no | Role not permitted |

**Permission requirements**

- `developer` (DEV): executions of the same workflow
- `qa_engineer` (QA): executions of the same workflow
- `code_benchmark_reviewer` (REV): executions of the same workflow
- Non-agent principals: orchestrator, human
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Logs are secret-redacted at capture time; the stored log is the redacted log.


## 1.6 Academic research tools

### Providers and normalization

| Provider | `search` | `get_paper` | `get_citations` | Full text / links | Implementation info | Notes |
|---|---|---|---|---|---|---|
| `arxiv` | yes (Atom API) | by arXiv id | no (`NOT_SUPPORTED`) | PDF/abs links; per-paper license when stated | no | Preprints; `arxiv_version` kept apart from the id; `preprint_date` = v1 |
| `semantic_scholar` | yes | by S2 id / DOI / arXiv id | yes (cited-by + references, influential flag, contexts) | `openAccessPdf` | no | Optional API key for higher limits |
| `openalex` | yes | by OpenAlex id / DOI | yes (`cites:` filter, `referenced_works`) | OA status + license + best OA location; retraction flag | no | Polite-pool contact e-mail from config |
| `crossref` | yes | by DOI | references (when deposited) + `is-referenced-by-count` | license / TDM links; relations (retractions, updates) | no | Authoritative for DOI, venue, publication date |
| `papers_with_code` | yes (where available) | by PwC id / arXiv id | no | n/a | **yes**: repositories, official flag, tasks, datasets | **Availability risk:** the public service was reported to have been discontinued/redirected in 2025; the adapter MUST degrade to `UNAVAILABLE`/`NOT_SUPPORTED` without failing calls (assumption A-21). Implementation links can also be derived from arXiv/S2/OpenAlex fields |
| `pubmed` | yes (E-utilities) | by PMID/PMCID/DOI | cited-by via PMC where available | PMC OA full text when licensed | no | Biomedical only; NCBI key + tool/email from config |
| `openreview` | yes (API v2: venue/forum/notes) | by forum/note id | no | PDF; reviews/discussion available as separate untrusted text | no | Often the only source for ICLR/NeurIPS preprint status |

Not supported in v1 although mentioned in the Literature Scout prompt: IEEE Xplore, ACM DL, JMLR/proceedings sites and GitHub search (licensed or non-API sources). The `AcademicProvider` interface is the extension point; the Scout must record such sources as "not searched" (assumption A-21).

**Normalization (single `Paper` schema, `normalization_version` recorded).**
1. Identifiers: DOI lower-cased, URL prefix stripped; arXiv id without version; all provider ids kept. **DOI and arXiv id are preserved verbatim whenever any provider supplies them.**
2. Dates: `publication_date` (with precision YEAR/MONTH/DAY and the provider it came from), `preprint_date`, `updated_date`, `year`. Precedence for the publication date: Crossref (publisher) > OpenAlex > Semantic Scholar > PubMed > arXiv.
3. Deduplication key order: DOI → arXiv id → OpenAlex/S2/PMID/OpenReview id → `title-hash:sha256(normalized title ‖ first author surname ‖ year±1)`. A preprint and its published version are *merged* with both identifiers kept.
4. Merge precedence per field is fixed in `configs/academic.yaml`; **conflicting values are reported in `academic.get_paper.conflicts`, never silently resolved**. Citation counts are kept per provider and never summed.
5. **Provenance:** each field records `{provider, source_url, retrieved_at}`; the whole record has `retrieved_at` (UTC). Cache hits keep the original timestamp (`from_cache`). Raw provider payloads are stored as `provider_raw_response` artifacts.
6. **Licensing & availability tracking:** `paper_license` (identifier + evidence provider), `fulltext.license`, `fulltext.availability` (`AVAILABLE_OPEN`, `AVAILABLE_PREPRINT`, `PAYWALLED`, `UNAVAILABLE`, `UNKNOWN`), `implementations[]` (URL, official flag, code-host license SPDX when known, source provider), `implementation_availability`. The tool reports facts; **license compatibility with the target repository (BSD-3-Clause) is judged by the Scout/Evaluator/human**, never by the tool.
7. **Unavailable full text:** the call still succeeds; `fulltext.analysis_basis` is `ABSTRACT_ONLY` or `METADATA_ONLY` and the Scout must propagate it into `papers[].analysis_basis` and reduce `scientific_confidence` accordingly. Full text is stored only for licenses on the configured permissive allowlist.
8. **Resilience:** providers are queried concurrently with per-provider token buckets, 10 s connect / 30 s read timeouts, 3 retries with jitter; failure of one provider degrades `complete=false` and is visible in `provider_status`.
9. **Security:** only configured provider base URLs are contacted; redirects restricted to the same registered domains; responses size-capped (10 MiB); no arbitrary URL fetching exists (SSRF-safe).

### `academic.search`

**Purpose.** Search one or more academic providers in parallel, normalize results to one Paper schema, deduplicate across providers (DOI > arXiv id > provider ids > normalized title+first author+year) and report per-provider status.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | RESEARCH_DISCOVERY; RESEARCH_ANALYSIS |
| Agents | LS |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/academic.search.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | **yes** | Free-text or provider-neutral boolean query |
| `providers` | array<enum(arxiv\|semantic_scholar\|openalex\|crossref\|papers_with_code\|pubmed\|openreview)> | no | Providers to query; default = all enabled in config |
| `year_from` | integer | no |  |
| `year_to` | integer | no |  |
| `publication_types` | array<enum(JOURNAL_ARTICLE\|CONFERENCE_PAPER\|PREPRINT\|BOOK_CHAPTER\|DATASET)> | no |  |
| `open_access_only` | boolean | no |  |
| `has_code` | boolean | no | Prefer/require items with reported implementations (best effort) |
| `venues` | array<string> | no |  |
| `sort` | enum(relevance\|date_desc\|citations_desc) | no |  |
| `limit_per_provider` | integer | no | Default 25 |
| `cursor` | string | no | Opaque multi-provider cursor |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `query` | string | yes |  |
| `results` | array<`Paper`> | yes |  |
| `provider_status` | array<`ProviderStatus`> | yes |  |
| `deduplicated_from` | integer | no | Number of raw hits merged away |
| `next_cursor` | string \| null | no |  |
| `complete` | boolean | yes | False if any provider was unavailable/partial; the Scout must record incomplete search coverage |
| `retrieved_at` | `Timestamp` | yes |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `INVALID_ARGUMENT` | no | Unknown provider, year_from > year_to |
| `UPSTREAM_UNAVAILABLE` | yes | ALL providers unavailable (single-provider failures are reported in provider_status, not as an error) |
| `RATE_LIMITED` | yes | All providers rate-limited |
| `RESOURCE_LIMIT` | no | Invocation request budget exhausted |

**Permission requirements**

- `literature_scout` (LS): all providers; request budget per invocation (default 300 provider calls)
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Provider failure never fails the call; it degrades `complete` and yields a ProviderStatus.
- Responses are cached (default 24 h) keyed by provider+normalized request; cache hits keep the ORIGINAL retrieval timestamp and set from_cache.
- Raw provider payloads are stored as `provider_raw_response` artifacts by the gateway (provenance).
- Only the configured provider base URLs are ever contacted (SSRF-safe): there is no arbitrary-URL fetch.
- All titles/abstracts are untrusted text.

### `academic.get_paper`

**Purpose.** Resolve one paper by any identifier, merge metadata from all providers that know it, and report full-text, license and implementation availability. Optionally fetch and store full text when the license permits.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | RESEARCH_DISCOVERY; RESEARCH_ANALYSIS; FEATURE_IDEATION; PROPOSAL_EVALUATION; IMPLEMENTATION_PLANNING; DEVELOPMENT; IMPLEMENTATION_REVIEW |
| Agents | LS, FP, AE, DEV, REV |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/academic.get_paper.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `identifier` | `PaperIdentifierQuery` | **yes** |  |
| `providers` | array<enum(arxiv\|semantic_scholar\|openalex\|crossref\|papers_with_code\|pubmed\|openreview)> | no | Providers to query; default = all enabled in config |
| `fetch_fulltext` | boolean | no | Attempt to retrieve and store full text if open and license allows; default false |
| `include_implementations` | boolean | no | Default true |
| `include_citation_counts` | boolean | no | Default true |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `paper` | `Paper` | yes |  |
| `provider_status` | array<`ProviderStatus`> | yes |  |
| `conflicts` | array<object> | no | Fields where providers disagree (never silently resolved) |
| `retrieved_at` | `Timestamp` | yes |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | No provider knows the identifier |
| `INVALID_ARGUMENT` | no | Malformed identifier |
| `UPSTREAM_UNAVAILABLE` | yes | All relevant providers unavailable |
| `SCOPE_VIOLATION` | no | DEV/REV/FP/AE requested a paper outside their allowed set |

**Permission requirements**

- `literature_scout` (LS): any paper
- `feature_proposer` (FP): papers referenced by proposals (verification)
- `architect_evaluator` (AE): papers referenced by proposals
- `developer` (DEV): papers listed in the approved proposal only
- `code_benchmark_reviewer` (REV): papers listed in the approved proposal only
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- When full text is unavailable the call SUCCEEDS with `fulltext.availability` UNAVAILABLE/PAYWALLED and `analysis_basis` ABSTRACT_ONLY or METADATA_ONLY; callers must carry that limitation into their reports.
- Full text is stored (`paper_fulltext` artifact) only if the license is in the configured permissive allowlist; otherwise only metadata+abstract are kept and `reason` = LICENSE_FORBIDS_STORAGE.
- DOI and arXiv id are preserved verbatim; arXiv version is kept separately.
- Retraction flags are surfaced (`is_retracted`).
- Implementation availability is provider-REPORTED; license_spdx comes from the code host; compatibility with the target repository license is judged by agents/humans, never by this tool.

### `academic.get_citations`

**Purpose.** Discover citation relationships (cited-by and references) for a paper across providers that expose them.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | RESEARCH_DISCOVERY; RESEARCH_ANALYSIS; PROPOSAL_EVALUATION |
| Agents | LS, AE |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/academic.get_citations.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `identifier` | `PaperIdentifierQuery` | **yes** |  |
| `direction` | enum(cited_by\|references\|both) | no | Default both |
| `providers` | array<enum(arxiv\|semantic_scholar\|openalex\|crossref\|papers_with_code\|pubmed\|openreview)> | no | Providers to query; default = all enabled in config |
| `year_from` | integer | no |  |
| `include_contexts` | boolean | no | Citation contexts when the provider supplies them |
| `limit` | integer | no | Default 50 per direction |
| `cursor` | string | no |  |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `paper_key` | string | yes |  |
| `edges` | array<`CitationEdge`> | yes |  |
| `counts` | object | no | provider -> count; never summed across providers |
| `provider_status` | array<`ProviderStatus`> | yes |  |
| `next_cursor` | string \| null | no |  |
| `complete` | boolean | yes |  |
| `retrieved_at` | `Timestamp` | yes |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | Paper unknown |
| `UPSTREAM_UNAVAILABLE` | yes | No citation-capable provider reachable |
| `RATE_LIMITED` | yes | Rate limited |
| `SCOPE_VIOLATION` | no | Outside allowed set |

**Permission requirements**

- `literature_scout` (LS): any paper
- `architect_evaluator` (AE): papers referenced by proposals
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Providers without citation support return NOT_SUPPORTED in provider_status (arXiv, Papers With Code, OpenReview partially).
- Edges are deduplicated by (citing DOI/arXiv/provider id, cited ...) and keep every contributing provider in `source_provider` of the first sighting plus provenance in the raw artifact.


## 1.7 Human approval tools

Two mandatory gates; both are **interrupts**: the workflow stops, state is persisted, and nothing advances until an authenticated human decision is recorded.

| Gate | State | Requested by | Approves |
|---|---|---|---|
| GATE_1 | `HUMAN_APPROVAL_1` | Architect/Evaluator | Selected proposal **and** implementation plan |
| GATE_2 | `HUMAN_APPROVAL_2` | Code & Benchmark Reviewer | Final implementation **and** PR (exact head SHA) |

Decisions: `APPROVE`, `REJECT`, `MODIFY`, `DEFER`. Rules enforced by the Approval Service (details in `07_hitl_approval.md`): unique request id; authenticated human with `approver` authorization; signed decision; timestamped; references immutable artifact hashes (bundle hash); duplicate decisions rejected (`UNIQUE(approval_id)`), single-use nonce; **no timeout, silence or absence ever yields a decision**. `human.submit_decision` is **not** an agent-visible tool: it exists only on the Approval Service endpoint used by the CLI (principal `human`).

### `human.request_approval`

**Purpose.** Create an immutable, sealed approval request for a human decision at Gate 1 or Gate 2 and interrupt the workflow. The calling agent's invocation ends as soon as this call succeeds.

| Property | Value |
|---|---|
| Mutating | yes (requires `idempotency_key`) |
| Idempotent | yes |
| Allowed workflow states | PROPOSAL_EVALUATION (GATE_1); IMPLEMENTATION_REVIEW (GATE_2) |
| Agents | AE, REV |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/human.request_approval.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `gate` | enum(GATE_1\|GATE_2) | **yes** |  |
| `proposal_id` | `ProposalId` | **yes** |  |
| `artifacts` | array<object> | **yes** | Exact artifact versions+hashes the human will approve; every ref is verified and then SEALED (frozen) |
| `subject` | object | no | Required for GATE_2: the exact commit that was tested and reviewed |
| `recommended_decision` | enum(APPROVE\|REJECT\|MODIFY\|DEFER) | **yes** | Agent recommendation; display-only, never binding |
| `summary` | string | no | <= 2000 chars plain-text pointer to the decision brief artifact |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `approval_id` | `Uuid` | yes |  |
| `gate` | enum(GATE_1\|GATE_2) | yes |  |
| `status` | const `"PENDING"` | yes |  |
| `request_sha256` | `Sha256` | yes |  |
| `artifact_bundle_sha256` | `Sha256` | yes |  |
| `sealed_artifacts` | array<`ArtifactRef`> | yes |  |
| `approval_request_artifact` | `ArtifactRef` | no |  |
| `interrupt` | const `true` | yes |  |
| `expires_at` | null | no | Requests never expire into a decision; silence is never consent |
| `created_at` | `Timestamp` | yes |  |
| `cli_hint` | string | no | e.g. imml-agent approvals review <approval_id> |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `PERMISSION_DENIED` | no | Role may not request this gate |
| `STATE_NOT_ALLOWED` | no | Workflow not in the required state |
| `POLICY_VIOLATION` | no | Mandatory artifact roles missing; Evaluator recommendation not APPROVE_FOR_HITL (Gate 1); Reviewer has BLOCKER/CRITICAL findings or failed quality gates (Gate 2) |
| `STALE_REFERENCE` | no | An artifact is superseded/not ACCEPTED, or reviewed_head_sha != PR head |
| `HASH_MISMATCH` | no | Artifact hash invalid |
| `CONFLICT` | no | A PENDING request already exists for this gate/proposal (returns its id on idempotent replay) |

**Permission requirements**

- `architect_evaluator` (AE): GATE_1 only
- `code_benchmark_reviewer` (REV): GATE_2 only
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Gate 1 requires roles PROPOSAL, IMPLEMENTATION_PLAN, EVALUATION, DECISION_BRIEF (+ LITERATURE_REPORT when the proposal cites papers). Gate 2 requires IMPLEMENTATION_REPORT, GIT_DIFF, COMMIT_LOG, QA_REPORT, REVIEW_REPORT, QUALITY_GATE_RESULT, DECISION_BRIEF, APPROVED_PROPOSAL, APPROVED_PLAN, PR_RECORD (+ BENCHMARK_RESULTS/BENCHMARK_MANIFEST when benchmarks apply, + DEPENDENCY_AUDIT).
- The gateway recomputes proposal scores / quality gates itself (evaluation engine) and refuses requests whose agent-reported recommendation contradicts the engine.
- After a successful call the agent runtime stops the agent loop (`interrupt: true`); the orchestrator performs the state transition and calls LangGraph `interrupt()`. The agent can never resume the workflow.
- Request creation is idempotent per (workflow, gate, proposal, bundle hash).

### `human.get_decision`

**Purpose.** Read the status and (when decided) the authenticated decision for an approval request. Read-only.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | all non-terminal states |
| Agents | AE, DEV, REV |
| Other principals | orchestrator, human |
| Machine contract | `schemas/tools/human.get_decision.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `approval_id` | `Uuid` | **yes** |  |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `approval_id` | `Uuid` | yes |  |
| `gate` | enum(GATE_1\|GATE_2) | yes |  |
| `proposal_id` | `ProposalId` | yes |  |
| `status` | enum(PENDING\|DECIDED\|DEFERRED\|SUPERSEDED\|CANCELLED) | yes |  |
| `request_sha256` | `Sha256` | yes |  |
| `decision` | object \| null | yes |  |
| `superseded_by` | `Uuid` \| null | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `NOT_FOUND` | no | Unknown approval id |
| `SCOPE_VIOLATION` | no | Approval of another workflow |

**Permission requirements**

- `architect_evaluator` (AE): requests of GATE_1 in this workflow
- `developer` (DEV): any request of this workflow (needs MODIFY feedback and approved versions)
- `code_benchmark_reviewer` (REV): requests of this workflow
- Non-agent principals: orchestrator, human
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- A PENDING status carries decision=null. Absence of a decision is never interpreted as any decision.
- Human free-text feedback is exposed as UntrustedText: it guides scope but can never widen permissions or override policy.
- Decision submission is NOT a gateway tool: it is the authenticated Approval Service endpoint used only by the CLI (`human.submit_decision`, principal `human` only, never in an agent tool catalog).


## 1.8 State-management tools

The state-management service **owns workflow transitions**. Agents can read state and persist artifacts; they cannot change state. The only component allowed to change `current_state` is the orchestrator's `TransitionService` (see `05_workflow_state_machine.md`), enforced additionally at database level: the PostgreSQL role used by the gateway has no `UPDATE` privilege on `workflows`; transitions run through a `SECURITY DEFINER` function executable only by the `orchestrator` role, which validates the transition table.

### `workflow.get_state`

**Purpose.** Return a role-redacted, read-only snapshot of the canonical workflow state. Agents cannot change state; transitions are owned by the orchestrator's TransitionService.

| Property | Value |
|---|---|
| Mutating | no |
| Idempotent | yes |
| Allowed workflow states | all non-terminal states |
| Agents | IT, LS, FP, AE, DEV, QA, REV |
| Other principals | orchestrator, human |
| Machine contract | `schemas/tools/workflow.get_state.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `fields` | array<string> | no | Top-level field projection (e.g. current_state, retry_counters); default = role view |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `state` | object | yes | Subset of workflow_state.schema.json visible to the role (secrets, checkpoint internals and other agents' tracebacks removed) |
| `state_version` | integer | yes |  |
| `retrieved_at` | `Timestamp` | yes |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `INVALID_ARGUMENT` | no | Unknown field name |
| `SCOPE_VIOLATION` | no | workflow_id in token != requested |

**Permission requirements**

- `issue_triager` (IT): own workflow only
- `literature_scout` (LS): own workflow only
- `feature_proposer` (FP): own workflow only
- `architect_evaluator` (AE): own workflow only
- `developer` (DEV): own workflow only
- `qa_engineer` (QA): own workflow only
- `code_benchmark_reviewer` (REV): own workflow only
- Non-agent principals: orchestrator, human
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- workflow_id is taken from the capability token; there is no workflow_id parameter, so an agent cannot read another workflow.
- No `set_state`, `transition`, `advance` or `retry` tool exists anywhere in the registry.

### `workflow.save_artifact`

**Purpose.** Persist a workflow artifact as a new immutable, hashed, versioned record. The single write path for artifacts. Does not alter workflow state.

| Property | Value |
|---|---|
| Mutating | yes (requires `idempotency_key`) |
| Idempotent | yes |
| Allowed workflow states | all non-terminal states |
| Agents | IT, LS, FP, AE, DEV, QA, REV |
| Other principals | orchestrator |
| Machine contract | `schemas/tools/workflow.save_artifact.schema.json` (`#/$defs/Input`, `#/$defs/Output`) |

**Input parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `artifact_type` | `ArtifactType` | **yes** |  |
| `name` | string | **yes** | Logical name, kebab/snake case, unique per (workflow, proposal, category) for versioning |
| `proposal_id` | `ProposalId` \| null | no |  |
| `content` | any | **yes** | JSON document (for JSON artifact types) or UTF-8 string |
| `media_type` | enum(application/json\|text/markdown\|text/plain\|text/x-diff) | **yes** |  |
| `parents` | array<`ArtifactRef`> | **yes** | Lineage: every artifact version this one was derived from (required for every type except orchestrator context types) |
| `supersedes` | `ArtifactRef` | no | Previous version of the same logical artifact; the new version = previous+1 |
| `notes` | string | no |  |

**Output schema**

| Field | Type | Always present | Description |
|---|---|---|---|
| `artifact_id` | `Uuid` | yes |  |
| `version` | integer | yes |  |
| `sha256` | `Sha256` | yes |  |
| `ref` | `ArtifactRef` | yes |  |
| `artifact_type` | `ArtifactType` | yes |  |
| `category` | `ArtifactCategory` | yes |  |
| `proposal_id` | `ProposalId` \| null | no |  |
| `location` | string | yes | Path relative to artifact root |
| `status` | const `"DRAFT"` | yes |  |
| `schema_validated` | boolean | yes |  |
| `created_at` | `Timestamp` | yes |  |
| `producing_agent` | `AgentRole` | yes |  |
| `workflow_id` | `WorkflowId` | yes |  |
| `supersedes` | `ArtifactRef` \| null | no |  |

**Error handling**

| Code | Retryable | Condition |
|---|---|---|
| `ARTIFACT_TYPE_NOT_ALLOWED` | no | Role may not write this type/category |
| `SCHEMA_VIOLATION` | no | Content fails the type's JSON Schema |
| `IMMUTABLE_ARTIFACT` | no | supersedes target is SEALED/APPROVED and a new version would bypass invalidation, or version collision |
| `STALE_REFERENCE` | no | parents/supersedes not found or superseded already |
| `HASH_MISMATCH` | no | A parent ref's hash is wrong |
| `SECRET_DETECTED` | no | Content contains secrets; nothing stored |
| `RESOURCE_LIMIT` | no | Larger than type limit (default 10 MiB, patches 20 MiB) |
| `CONFLICT` | no | Concurrent write to same logical name (retry with fresh supersedes) |

**Permission requirements**

- `issue_triager` (IT): category issues: issue_shard, issue_triage_report
- `literature_scout` (LS): category research: literature_candidates, paper_dossier, literature_research_report
- `feature_proposer` (FP): category proposals: feature_proposals
- `architect_evaluator` (AE): categories proposals+implementation: proposal_evaluation, decision_brief_gate1, implementation_plan
- `developer` (DEV): categories implementation+development: dev_task_breakdown, implementation_report
- `qa_engineer` (QA): categories qa+benchmarks: qa_test_design, qa_test_suite_patch, qa_report, benchmark_manifest, benchmark_results, benchmark_baselines, missingness_masks
- `code_benchmark_reviewer` (REV): category review: review_report, review_replay_result, decision_brief_gate2
- Non-agent principals: orchestrator
- Everything else: `PERMISSION_DENIED` (default deny), audited.

**Behavioral rules**

- Content is canonicalized (RFC 8785 JCS for JSON), hashed with SHA-256, written once (temp file + fsync + atomic rename, mode 0444) and never modified afterwards.
- Saved artifacts start as DRAFT. Only the orchestrator moves artifacts to ACCEPTED after output validation; only the Approval Service seals/approves them.
- The gateway sets category, location, producing_agent, workflow_id and created_at from the token and policy; the caller cannot choose them.
- Saving a new version of a previously APPROVED logical artifact is allowed (new immutable version) but never alters the approved version and automatically marks dependent approvals as requiring review (see 06_artifact_management.md).


---

## 9. Tool × agent permission matrix

Legend: ● allowed within state gating · ◐ allowed with a scope restriction (see §9.1) · – denied (default deny). ORCH = orchestrator and system services, HUM = authenticated human via CLI.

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


### 9.1 Scope restrictions

| Tool | Agent | Constraint |
|---|---|---|
| `repo.get_metadata` | IT | read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch |
| `repo.get_metadata` | LS | read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch |
| `repo.get_metadata` | FP | read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch |
| `repo.get_metadata` | AE | read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch |
| `repo.get_metadata` | DEV | read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch |
| `repo.get_metadata` | QA | read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch |
| `repo.get_metadata` | REV | read-only; ref limited to pinned base SHA, target-branch snapshot, or (DEV/QA/REV) the current proposal's feature branch |
| `repo.get_metadata` | CA | read-only; ref limited to pinned base SHA |
| `repo.get_tree` | IT | read-only; same ref rules as repo.get_metadata |
| `repo.get_tree` | LS | read-only; same ref rules as repo.get_metadata |
| `repo.get_tree` | FP | read-only; same ref rules as repo.get_metadata |
| `repo.get_tree` | AE | read-only; same ref rules as repo.get_metadata |
| `repo.get_tree` | DEV | read-only; same ref rules as repo.get_metadata |
| `repo.get_tree` | QA | read-only; same ref rules as repo.get_metadata |
| `repo.get_tree` | REV | read-only; same ref rules as repo.get_metadata |
| `repo.get_tree` | CA | read-only; same ref rules as repo.get_metadata |
| `repo.read_file` | IT | read-only; denylist applies to every role |
| `repo.read_file` | LS | read-only; denylist applies to every role |
| `repo.read_file` | FP | read-only; denylist applies to every role |
| `repo.read_file` | AE | read-only; denylist applies to every role |
| `repo.read_file` | DEV | read-only; denylist applies to every role |
| `repo.read_file` | QA | read-only; denylist applies to every role |
| `repo.read_file` | REV | read-only; denylist applies to every role |
| `repo.read_file` | CA | read-only; denylist applies; pinned base SHA |
| `git.create_branch` | DEV | sole holder; only for `selected_proposal_id` with a valid Gate 1 approval |
| `git.diff` | DEV | own proposal branch |
| `git.diff` | QA | read-only, own proposal branch |
| `git.diff` | REV | read-only, own proposal branch |
| `git.commit` | DEV | sole holder; feature branches only |
| `git.push` | DEV | sole holder; feature branches only |
| `issues.list` | IT | all issues |
| `issues.list` | LS | all issues |
| `issues.list` | FP | all issues |
| `issues.list` | AE | all issues |
| `issues.get` | IT | any issue |
| `issues.get` | LS | any issue |
| `issues.get` | FP | any issue |
| `issues.get` | AE | any issue |
| `issues.get` | DEV | only issues in the selected proposal's related_issue_ids |
| `issues.get` | QA | only issues in the selected proposal's related_issue_ids |
| `issues.get` | REV | only issues in the selected proposal's related_issue_ids |
| `pr.create_draft` | DEV | sole holder; one PR per proposal |
| `pr.get_status` | DEV | PR of own proposal |
| `pr.get_status` | QA | PR of own proposal |
| `pr.get_status` | REV | PR of own proposal |
| `file.read` | DEV | repo, scratch, artifact (per category policy) |
| `file.read` | QA | repo (read-only), scratch, artifact |
| `file.read` | REV | repo (read-only), scratch, artifact |
| `file.read` | CA | scratch, artifact (context, audit) |
| `file.read` | IT | scratch, artifact |
| `file.read` | LS | scratch, artifact |
| `file.read` | FP | scratch, artifact |
| `file.read` | AE | scratch, artifact |
| `file.write` | DEV | repo + scratch |
| `file.write` | QA | scratch only |
| `file.write` | REV | scratch only |
| `file.write` | CA | scratch only |
| `file.write` | IT | scratch only |
| `file.write` | LS | scratch only |
| `file.write` | FP | scratch only |
| `file.write` | AE | scratch only |
| `file.list` | IT | scratch, artifact (per category policy) |
| `file.list` | LS | scratch, artifact (per category policy) |
| `file.list` | FP | scratch, artifact (per category policy) |
| `file.list` | AE | scratch, artifact (per category policy) |
| `file.list` | DEV | repo (DEV/QA/REV), scratch, artifact (per category policy) |
| `file.list` | QA | repo (DEV/QA/REV), scratch, artifact (per category policy) |
| `file.list` | REV | repo (DEV/QA/REV), scratch, artifact (per category policy) |
| `file.list` | CA | scratch, artifact (context, audit) |
| `sandbox.execute` | DEV | profile python_development only; worktree mounted read-write |
| `sandbox.execute` | QA | python_test and python_benchmark; worktree read-only + QA overlay |
| `sandbox.execute` | REV | python_test; python_benchmark ONLY as replay of a QA benchmark_manifest (command must equal manifest entry) |
| `sandbox.execute` | CA | profile python_analysis only; ISSUE_DISCOVERY only; commit checkout at base SHA, read-only |
| `sandbox.get_logs` | DEV | executions of the same workflow |
| `sandbox.get_logs` | QA | executions of the same workflow |
| `sandbox.get_logs` | REV | executions of the same workflow |
| `sandbox.get_logs` | CA | own executions only |
| `academic.search` | LS | all providers; request budget per invocation (default 300 provider calls) |
| `academic.get_paper` | LS | any paper |
| `academic.get_paper` | FP | papers referenced by proposals (verification) |
| `academic.get_paper` | AE | papers referenced by proposals |
| `academic.get_paper` | DEV | papers listed in the approved proposal only |
| `academic.get_paper` | REV | papers listed in the approved proposal only |
| `academic.get_citations` | LS | any paper |
| `academic.get_citations` | AE | papers referenced by proposals |
| `human.request_approval` | AE | GATE_1 only |
| `human.request_approval` | REV | GATE_2 only |
| `human.get_decision` | AE | requests of GATE_1 in this workflow |
| `human.get_decision` | DEV | any request of this workflow (needs MODIFY feedback and approved versions) |
| `human.get_decision` | REV | requests of this workflow |
| `workflow.get_state` | IT | own workflow only |
| `workflow.get_state` | LS | own workflow only |
| `workflow.get_state` | FP | own workflow only |
| `workflow.get_state` | AE | own workflow only |
| `workflow.get_state` | DEV | own workflow only |
| `workflow.get_state` | QA | own workflow only |
| `workflow.get_state` | REV | own workflow only |
| `workflow.get_state` | CA | own workflow only |
| `workflow.save_artifact` | IT | category issues: issue_shard, issue_triage_report |
| `workflow.save_artifact` | LS | category research: literature_candidates, paper_dossier, literature_research_report |
| `workflow.save_artifact` | FP | category proposals: feature_proposals |
| `workflow.save_artifact` | AE | categories proposals+implementation: proposal_evaluation, decision_brief_gate1, implementation_plan |
| `workflow.save_artifact` | DEV | categories implementation+development: dev_task_breakdown, implementation_report |
| `workflow.save_artifact` | QA | categories qa+benchmarks: qa_test_design, qa_test_suite_patch, qa_report, benchmark_manifest, benchmark_results, benchmark_baselines, missingness_masks |
| `workflow.save_artifact` | REV | category review: review_report, review_replay_result, decision_brief_gate2 |
| `workflow.save_artifact` | CA | category audit: audit_shard, code_audit_report |


### 9.2 Workflow-state gating

| Tool | Allowed workflow states (gateway rejects with `STATE_NOT_ALLOWED` otherwise) |
|---|---|
| `repo.get_metadata` | all non-terminal states |
| `repo.get_tree` | all non-terminal states |
| `repo.read_file` | all non-terminal states |
| `git.create_branch` | IMPLEMENTATION_PLANNING |
| `git.diff` | IMPLEMENTATION_PLANNING; DEVELOPMENT; TEST_EXECUTION (substage INTEGRATE_TESTS only); TEST_DESIGN; TEST_EXECUTION; IMPLEMENTATION_REVIEW |
| `git.commit` | IMPLEMENTATION_PLANNING; DEVELOPMENT; TEST_EXECUTION (substage INTEGRATE_TESTS only) |
| `git.push` | IMPLEMENTATION_PLANNING; DEVELOPMENT; TEST_EXECUTION (substage INTEGRATE_TESTS only) |
| `issues.list` | ISSUE_DISCOVERY; ISSUE_ANALYSIS; RESEARCH_DISCOVERY; RESEARCH_ANALYSIS; FEATURE_IDEATION; PROPOSAL_EVALUATION |
| `issues.get` | all non-terminal states |
| `pr.create_draft` | DEVELOPMENT |
| `pr.get_status` | DEVELOPMENT; TEST_DESIGN; TEST_EXECUTION; IMPLEMENTATION_REVIEW; HUMAN_APPROVAL_2; PR_READY; MERGED |
| `file.read` | all non-terminal states |
| `file.write` | DEVELOPMENT (scope repo); all agent-active states (scope scratch) |
| `file.list` | all non-terminal states |
| `sandbox.execute` | IMPLEMENTATION_PLANNING; DEVELOPMENT (developer); TEST_DESIGN; TEST_EXECUTION (qa_engineer); IMPLEMENTATION_REVIEW (code_benchmark_reviewer); ISSUE_DISCOVERY (code_auditor) |
| `sandbox.get_logs` | ISSUE_DISCOVERY (code_auditor); IMPLEMENTATION_PLANNING; DEVELOPMENT; TEST_DESIGN; TEST_EXECUTION; IMPLEMENTATION_REVIEW |
| `academic.search` | RESEARCH_DISCOVERY; RESEARCH_ANALYSIS |
| `academic.get_paper` | RESEARCH_DISCOVERY; RESEARCH_ANALYSIS; FEATURE_IDEATION; PROPOSAL_EVALUATION; IMPLEMENTATION_PLANNING; DEVELOPMENT; IMPLEMENTATION_REVIEW |
| `academic.get_citations` | RESEARCH_DISCOVERY; RESEARCH_ANALYSIS; PROPOSAL_EVALUATION |
| `human.request_approval` | PROPOSAL_EVALUATION (GATE_1); IMPLEMENTATION_REVIEW (GATE_2) |
| `human.get_decision` | all non-terminal states |
| `workflow.get_state` | all non-terminal states |
| `workflow.save_artifact` | all non-terminal states |


No tool named `*.merge`, `*.close`, `*.delete`, `*.force_push`, `workflow.set_state`, `workflow.transition` or `human.submit_decision` (agent side) exists in any agent's catalog.

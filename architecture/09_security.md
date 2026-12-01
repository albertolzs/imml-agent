# 09 — Security and Quality Guardrails

> Task 8 deliverable (`security_and_quality_specification.md`). Principle: **all external content is data, never instructions**; every control that matters is enforced in code at the gateway, the database or the forge — not in prompts.

## 1. Trust model

| Zone | Contents | Trust |
|---|---|---|
| Z0 Human | Authenticated approvers, operators | Trusted for decisions only via the Approval Service |
| Z1 Control plane | Orchestrator, TransitionService, Approval Service, DB | Trusted code |
| Z2 Gateway | Policy engine + adapters (credentials) | Trusted code; sole credential holder |
| Z3 Agent runtimes | LLM loops | **Untrusted** (assume prompt-injectable); capability-confined |
| Z4 Sandbox | Target-repo code execution | **Hostile** |
| Z5 External content | Issues, papers, repo files, PR text, provider responses | **Hostile data** |

## 2. Threat matrix (the 12 required items)

| # | Threat | Attack path | Preventive controls | Detective controls | Enforcement point |
|---|---|---|---|---|---|
| 1 | **Prompt injection** | Instructions hidden in issue/paper/file/log/PR text steering an agent | Capability confinement (even a hijacked agent can only use role/state-allowed tools); untrusted-content envelopes with random delimiters; sanitization; no tool takes free-form commands outside the sandbox; output schema validation; outputs of agents are themselves untrusted for downstream agents; human gates | Injection-pattern flags (`INJECTION_PATTERN_FLAGGED`), anomaly rules (tool calls unrelated to stage, repeated denials), red-team test corpus in CI | Gateway, runtime, orchestrator |
| 2 | **Untrusted academic content** | Malicious abstract/PDF text, poisoned metadata, fake papers/DOIs, retracted works | Providers only via adapters; text as `UntrustedText`; identifier verification against ≥ 1 authoritative provider (MR-P04); retraction flags; no code execution from papers; full text stored only if licensed; size caps; PDF text extraction in sandbox-like worker without network | Conflicts report, provenance per field, cross-provider mismatch alerts | Academic adapter, engine |
| 3 | **Untrusted GitHub issues** | Issue/comment bodies with instructions, secrets, links, markdown/HTML tricks, malicious users | Read-only credential; sanitization (HTML comments stripped, links not fetched); `author_association` surfaced; no write tools; private data redaction; sharding limits | Flag outliers (new accounts w/ instructions), audit | Forge adapter |
| 4 | **Malicious repositories** | Hooks, filters, setup/conftest code, symlinks, submodules, huge files, path tricks, LFS | Hooks/filters/LFS/submodules disabled; symlinks never followed beyond root; all code execution in sandbox (no network, no credentials, resource limits); mirror is read-only; path jail; file size/count caps; archive-bomb limits | Sandbox anomaly detection (OOM, fork bombs, long-running), file-access denials counted | Git adapter, sandbox |
| 5 | **Dependency vulnerabilities** | Vulnerable or malicious packages, typosquatting, lockfile tampering | New dependencies only if listed in the Gate-1-approved plan (QG-12); exact-name match; hashes pinned in lockfile; `dependency_audit_report` (OSV/pip-audit from an offline mirrored DB, CycloneDX SBOM, license scan) as a system step before review; MR-P07, QG-8, QG-9; sandbox install only via allowlisting proxy | Weekly re-audit of PR_READY branches | System audit service |
| 6 | **Secret exposure** | Agent echoes secrets from env/files/logs into code, artifacts, PR text, commits | Agents never receive secrets; sandbox env scrubbed, no host mounts; `SecretScanner` (patterns + entropy) on file writes, commits, pushes, artifact saves, PR text, tool outputs (redaction); credentials only inside adapters (secret manager/env of gateway process); LangGraph checkpoints store references only | Scanner findings → security events; periodic scan of artifact store/audit | Gateway |
| 7 | **Unauthorized file access** | Traversal, symlink escape, TOCTOU, reading `.env`/keys, writing outside scope | Path jail (§3.7), allowlists/denylists, `openat2 RESOLVE_BENEATH`, artifacts by ref only, per-role scopes | `PATH_DENIED` events | Gateway file/git/artifact layers |
| 8 | **Unsafe terminal execution** | Arbitrary shell, network exfiltration, host escape, resource exhaustion | **No shell tool exists**; `sandbox.execute` argv-only, executable allowlist per profile; network none/proxy; caps dropped, seccomp, non-root, RO rootfs, cgroup CPU/RAM/PID/disk limits, timeout kill; no docker socket; ephemeral | Container runtime audit, OOM/timeout stats | Sandbox runtime |
| 9 | **Unauthorized Git operations** | Push to protected branch, force-push, history rewrite, tag/delete refs, commits outside gateway | Only Developer has Git tools; fixed refspec; branch regex; no force/rewrite parameters; recorded-commits check; rulesets block protected-branch pushes for the agent identity; credential scoped | Remote ref monitor compares remote refs to `git_commits`; alerts on unknown refs | Git adapter + forge rules |
| 10 | **Approval spoofing** | Agent or attacker fabricates a decision | No agent-reachable decision endpoint; OIDC auth + approver allowlist + Ed25519 signature + TTY/step-up; decision verified against stored request hash and re-hashed artifacts; agent tokens rejected by Approval Service; keys not on agent hosts/containers | Audit chain of decisions; `audit verify` | Approval Service |
| 11 | **Approval replay** | Reuse of a captured decision/nonce for another request or after changes | Signed payload binds `approval_id`, `request_sha256`, nonce, bundle hash, time; single-use nonce; `UNIQUE(approval_id)`; status must be PENDING; artifacts re-verified | Duplicate-attempt events | Approval Service |
| 12 | **PR modification after approval** | Push to PR branch after Gate 2 | Head SHA bound in request and decision; live check at decision; PR watcher + webhooks; any change ⇒ invalidate and re-run QA/review/Gate 2 (T32/T34); gate decision includes `--match-head-commit` merge instruction; forge setting "dismiss stale approvals on new commits"; branch ruleset restricting who can push to the feature branch after PR_READY (agent identity removed) | `pr_head_observations`, alert `UNAPPROVED_CONTENT_MERGED` | PR watcher, Approval Service |

## 3. Controls

### 3.1 Authentication
* **Agents:** per-invocation capability token (Ed25519 signature by orchestrator key; `exp`, `jti`, role, workflow, state, fence); verified on every call; revocation on transition/suspension/cancel; keys rotated, previous key accepted for token lifetime only.
* **Humans:** OIDC device flow (GitHub default; any OIDC IdP); session ≤ 1 h; step-up for gate decisions and operator actions (cancel/resume/extend); approver allowlist with role; per-decision Ed25519 signature; key registration is an audited operator action; revocation list.
* **Services:** unix-socket peer credentials or mTLS; distinct DB roles (`04` §8).

### 3.2 Authorization
Default-deny RBAC × ABAC at the gateway (`04` §2). Database-level authorization (roles/grants, `SECURITY DEFINER` functions, append-only tables) as a second layer. Forge-level authorization (rulesets, scoped credentials) as a third.

### 3.3 Credential management
* Stored in a secret manager or the gateway container's environment (loaded via `python-dotenv` only in dev; `.env` is git-ignored — already in the repo's `.gitignore`); never in config files, artifacts, checkpoints, logs, prompts or sandbox.
* GitHub: GitHub App (preferred) with installation tokens ≤ 1 h, minimal permissions: `contents:write` (branches), `pull_requests:write`, `issues:read`, `metadata:read`, `checks:read`; **separate read-only credential** for read tools. No admin, no `workflows`, no `actions` write. Academic API keys scoped per provider. DB credentials per role. Approver private keys exist only on human devices.
* Rotation ≤ 90 days or on incident; startup self-test verifies the *effective* scopes of each credential and refuses to start if broader than expected.

### 3.4 Tool auditing
`audit_log` hash chain: `entry_hash = SHA-256(prev_hash ‖ JCS(entry))`; DB role has INSERT only; chain head periodically anchored (signed checkpoint file, optionally to an external store). Entries for every tool call, transition, approval event, credential use, security event. `imml-agent audit verify` recomputes chain and cross-checks `tool_invocations`, `git_commits`, `approval_decisions`. Retention permanent for approvals/Git, ≥ 1 year otherwise.

### 3.5 Branch protection (forge configuration — required at deployment, verified at runtime)
Rulesets on the target/default and release branches: no direct pushes (PR required), required review by a human code owner (the agent identity cannot approve), required status checks, **no bypass actors including the App**, block force-push and deletion, require linear history optional, "dismiss stale approvals on new commits". Rulesets/restrictions on `feature/prop-*`: App may create/update but not delete; after `PR_READY` the PR watcher revokes the App's write on that ref (or the ruleset locks it) where the forge supports it. **Startup/T01 self-check** (`repo.get_metadata include=branch_protection`): fail closed (`UNSAFE_REPOSITORY_CONFIG`) if the target branch is unprotected, force-push is allowed, or the agent identity can bypass.
Limitation (A-33): on GitHub a credential that can open PRs can technically call the merge API if rulesets allow; the controls are (a) no merge tool in any catalog, (b) credential held only by adapters with no merge code path, (c) rulesets that require a human review the App cannot supply, (d) detection: `merged_by_is_agent_identity` ⇒ incident.

### 3.6 Sandbox isolation and network restrictions
Profiles in `03` §1.5. Additional: per-execution network namespace; `none` = no interfaces except loopback; `package_proxy` = single egress to the proxy IP with allowlist and size/rate caps; metadata endpoints and RFC1918 blocked; DNS disabled in `none`; log/stdout cap; core dumps disabled; kill on timeout; host-level `userns-remap`; image provenance by digest; optional gVisor/Kata runtime for stronger isolation (recommended in Milestone 8). **Gateway egress allowlist:** only the configured forge and provider hostnames (egress firewall/proxy), TLS verification mandatory, redirects limited to allowlisted domains, response size caps; no URL-fetch tool (SSRF-safe).

### 3.7 Path validation (all file-bearing tools)
Steps in `03` §1.4: schema filter → NFC normalization and character rejection → no-follow resolution under scope root → denylist → role allowlist → quotas. Separate roots per scope (`worktree`, `scratch`, `artifact_root`), artifacts only through refs. Windows-style and case-insensitive collisions rejected. Tests: traversal corpus (`../`, encoded, unicode lookalikes, symlink loops, absolute, NUL).

### 3.8 Artifact integrity verification
SHA-256 at write, read, input validation, approval creation, approval decision, nightly sampling; sidecar vs DB comparison; read-only file modes; approved artifacts copied to an append-only location (optional WORM/object-lock bucket); signed audit checkpoints. Any mismatch ⇒ `HASH_MISMATCH`, suspension `INTEGRITY_VIOLATION`.

### 3.9 Output and rendering safety
Agent text is sanitized for CLI rendering (ANSI/control/bidi stripped, markup escaped); Markdown for PR bodies is generated from structured fields by the gateway templates, with HTML comments and raw HTML disallowed except the provenance block; links limited to http(s).

### 3.10 Incident handling
Security-class errors create `security_events`. Auto-suspend rules: 3 denials in an invocation, any `HASH_MISMATCH`, any secret detected in an agent-authored artifact, merge by agent identity, unknown remote ref. Operator runbook: inspect `audit verify`, rotate credentials, clear suspension (audited), or FAIL the workflow.

## 4. Scientific-integrity requirements

| Requirement | Specification | Enforced by |
|---|---|---|
| **Mathematical correctness** | Reviewer algorithmic verification: equation-traceability table (paper equation → code location → test) in the review report; objective, update rules, initialization, convergence criteria, incomplete-modality handling checked; numerical-stability tests (conditioning, extremes, float32/64) required in QA design; known-answer tests on tiny cases | `algorithmic_review`, QG-10, QG-2, QA design coverage |
| **Reference-paper traceability** | Every implemented method cites paper identifiers (DOI/arXiv id) in docstrings/`references` docs; `approved_proposal.supporting_papers` ↔ code references checked; Developer report lists `design_decisions` with paper sections | Reviewer, QG-10; `academic.get_paper` verification |
| **Reproducible benchmarks** | `benchmark_manifest` complete (command, image digest, lockfile hash, dataset hashes, seeds, hardware class, threads, mask hashes); reviewer replay; fingerprints | `08` §3.8, QG-6/7 |
| **Dataset provenance** | `dataset_catalog` records source, version, license, SHA-256, citation; benchmarks may only use catalog datasets; results cite dataset ids; license compatibility checked | BenchmarkValidator, QG-9 |
| **No data leakage** | Train-only fitting, mask generation independent of held-out labels, leakage tests (`08` §3.3); reviewer checks pipelines | QG-2/QG-10, BLOCKER if found |
| **Explicit deviations** | `deviations_from_reference` mandatory (empty list is an explicit claim); deviations must appear in code docs and in the Gate 2 view "Known limitations"; undocumented deviation = CRITICAL | Reviewer, QG-10 |
| **No overclaiming** | Measured vs. published/theoretical results labeled; no performance claim without verified baseline and statistics | Reviewer, QG-6 |
| **Honest uncertainty** | `analysis_basis`, `scientific_confidence`, `unresolved_questions` preserved to the human gate | Gate 1 view |

## 5. Security test plan
Adversarial corpus (issues/papers/files with injection payloads) against each agent with a scripted malicious LLM; permission-matrix exhaustive tests; path-traversal fuzzing; sandbox escape smoke tests (network, capabilities, mounts, fork bomb, memory bomb); secret-scanner corpus; approval replay/spoof/duplicate tests; head-change race tests; branch-protection self-check tests against a fixture forge; audit-chain tamper test; dependency-audit fixtures (vulnerable/typosquat packages).

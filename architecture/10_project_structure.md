# 10 — Project Structure

> Task 9 deliverable (`project_structure.md`). Layout builds on what already exists: `agents/`, `src/imml_agent/`, `tests/`, `configs/`, `artifacts/`, `pyproject.toml`, `uv.lock`.

## 1. Tree

```text
imml-agent/
├── agents/                      # EXISTING role prompts (data, not code) — preserved
├── architecture/                # this documentation
├── schemas/                     # canonical JSON Schemas (language-neutral contracts)
│   ├── common.defs.schema.json
│   ├── workflow_state.schema.json  approval_request.schema.json  approval_response.schema.json
│   ├── artifact_metadata.schema.json  agent_output.schema.json
│   └── tools/<tool>.schema.json    # 23 tool contracts
├── configs/                     # YAML configuration (no secrets)
│   ├── gateway.yaml  agents.yaml  retries.yaml  academic.yaml  sandbox_profiles.yaml
│   ├── policy/{permissions,paths,artifacts}.yaml
│   ├── rubrics/{proposal_v1,review_v1,benchmark_v1}.yaml
│   ├── projects/imml.yaml       # repository id, target branch, constraints, datasets, license policy
│   └── approvers.yaml
├── artifacts/                   # runtime artifact root (content git-ignored; .gitkeep)
├── src/imml_agent/
│   ├── domain/                  # pure types
│   ├── schemas/                 # Pydantic models + schema loading/validation
│   ├── config/                  # settings loading
│   ├── security/                # sanitizer, secret scanner, signing, path jail, tokens
│   ├── storage/                 # PostgreSQL repositories, migrations, artifact store, checkpointer wiring
│   ├── tools/                   # gateway: registry, policy, pipeline, adapters, client protocol
│   ├── evaluation/              # proposal scorer, review scorer, quality gates, benchmark validator
│   ├── approvals/               # approval service
│   ├── agents/                  # agent runtime + per-agent I/O modules
│   ├── orchestration/           # state machine, transitions, graphs, retries, recovery, watchers
│   ├── observability/           # logging, tracing, metrics
│   └── cli/                     # Typer + Rich app
├── tests/
│   ├── unit/  contract/  integration/  security/  architecture/  failure_injection/  e2e/  fixtures/
├── pyproject.toml  uv.lock  README.md  LICENSE
```

## 2. Directory and file specification

For each: **Responsibility · Depends on · Imported by · Public interfaces**.

### 2.1 `src/imml_agent/domain/`
* **Responsibility:** vocabulary shared by everything: enums (`AgentRole`, `WorkflowState`, `ApprovalDecision`, `ErrorCode`, `ArtifactStatus`), identifier value objects (`WorkflowId`, `ProposalId`, `ArtifactRef`, `Sha256`, `GitSha`), pure helpers (canonical JSON/RFC 8785, SHA-256, branch-name validator, state-transition table as data), exception hierarchy. **No I/O, no third-party imports except stdlib/`rfc8785`.**
* **Depends on:** nothing. **Imported by:** every package.
* **Public interfaces:** types above; `canonical_json(obj) -> bytes`, `sha256_of(bytes) -> Sha256`, `TRANSITION_TABLE` (mirror of `05` §5), `validate_branch_name(name) -> None | error`.
* Key files: `ids.py`, `enums.py`, `hashing.py`, `transitions.py` (data only), `errors.py`.

### 2.2 `src/imml_agent/schemas/`
* **Responsibility:** Pydantic v2 models matching `schemas/*.json` (workflow state, approval request/response, artifact metadata, agent outputs per role, tool inputs/outputs, view models for the CLI); loader for the JSON Schema files; contract test helpers (`model_json_schema()` ⇔ file equivalence).
* **Depends on:** `domain`. **Imported by:** `storage`, `tools`, `evaluation`, `approvals`, `agents`, `orchestration`, `cli`.
* **Interfaces:** `validate_payload(schema_id, data) -> ValidationResult`, `load_schema(name)`, model classes (`WorkflowState`, `ApprovalRequest`, `ApprovalResponse`, `ArtifactMetadata`, `AgentOutputEnvelope`, `ToolRequest/Response`, `Gate1View`, `Gate2View`).
* The JSON files in top-level `schemas/` are canonical; models must validate against them (contract tests), never the reverse.

### 2.3 `src/imml_agent/config/`
* **Responsibility:** typed settings (pydantic-settings style) loading YAML + environment; config hashing (`config_sha256`); secrets resolution *interface* (values only reachable in gateway/orchestrator processes).
* **Depends on:** `domain`, `schemas`. **Imported by:** composition roots (`orchestration`, `tools.gateway_app`, `cli`).
* **Interfaces:** `load_settings() -> Settings`, `Settings.config_hash()`, `SecretProvider.get(name)` (implemented only in credentialed processes).

### 2.4 `src/imml_agent/security/`
* **Responsibility:** cross-cutting primitives: `Sanitizer` (control/bidi/ANSI stripping, injection flags), `SecretScanner`, `PathJail` (canonicalize, no-follow), `TokenService` (mint/verify capability tokens), `Signer/Verifier` (Ed25519), audit-chain hashing.
* **Depends on:** `domain`, `schemas`. **Imported by:** `tools`, `storage`, `approvals`, `orchestration`, `cli` (sanitizer, verifier).
* **Interfaces:** `Sanitizer.wrap(text, source) -> UntrustedText`, `SecretScanner.scan(bytes|str) -> Findings`, `PathJail.resolve(scope_root, rel) -> SafePath`, `TokenService.mint(plan) / verify(token) -> Claims`, `Verifier.verify(payload, signature, key_id)`.

### 2.5 `src/imml_agent/storage/`
* **Responsibility:** persistence only. `postgres/` (connection pool, migrations (`migrations/*.sql` versioned), repositories: `WorkflowRepository`, `TransitionRepository`, `InvocationRepository`, `ToolInvocationRepository`, `AuditLogRepository`, `ApprovalRepository`, `ArtifactRepository`, `GitRecordRepository`, `SandboxRepository`, `RetryRepository`, `LeaseRepository`, `OutboxRepository`), `artifact_store/` (`LocalArtifactStore`, interface for S3), `checkpoint.py` (builds `PostgresSaver`).
* **Depends on:** `domain`, `schemas`, `security` (audit hash), `config`. **Imported by:** `tools`, `approvals`, `orchestration`, `cli` (read-only repos), `evaluation` **never**.
* **Interfaces:** repository protocols (methods named by intent, e.g., `WorkflowRepository.get(workflow_id)`, `TransitionRepository.apply(request) -> state` (calls `apply_transition()`), `ArtifactStore.put(...)/get(ref)/verify(ref)`), unit-of-work `Transaction`. Agents never import this package.

### 2.6 `src/imml_agent/tools/` (the Tool Gateway)
* **Responsibility:** the only code that touches external systems.
  * `client.py` — **`ToolClient` Protocol** (`invoke(tool, arguments, idempotency_key) -> ToolResponse`) — the *only* part of `tools` agents may import.
  * `gateway.py` — request pipeline (`ToolGateway.handle(ToolRequest) -> ToolResponse`), 12 steps of `03` §0.1.
  * `registry.py` — loads `schemas/tools/*.json`, exposes catalogs per role/state.
  * `policy.py` — policy engine (`PolicyEngine.decide(...) -> Decision`); `policy_data.py` loads `configs/policy/*`.
  * `pipeline/` — validation, idempotency, sanitization, redaction, audit steps.
  * `adapters/` — `repo_mirror.py` (read-only mirror), `git_backend.py` (GitPython/CLI worktrees), `forge/github.py`, `forge/base.py` (`ForgeClient`), `files.py`, `sandbox/docker_runtime.py` + `profiles.py`, `academic/{arxiv,semantic_scholar,openalex,crossref,papers_with_code,pubmed,openreview}.py` + `normalizer.py` + `merger.py`, `human.py` (delegates to approvals), `workflow.py` (read state, save artifact).
  * `gateway_app.py` — composition root for the gateway process (the only place secrets are loaded).
* **Depends on:** `domain`, `schemas`, `config`, `security`, `storage`, `evaluation` (request-time recomputation), `approvals` (human adapter). **Imported by:** composition roots; `agents` and `orchestration` import **only `tools.client`**.
* **Interfaces:** `ToolClient`, `ToolGateway.handle`, `AcademicProvider` (`search`, `get`, `citations`, `capabilities`), `ForgeClient` (`list_issues`, `get_issue`, `create_draft_pr`, `get_pr`, `get_branch_protection`), `GitBackend` (`create_branch`, `diff`, `commit`, `push`, `dry_run_merge`), `SandboxRuntime` (`run`, `logs`, `kill`, `reap(label)`).

### 2.7 `src/imml_agent/evaluation/`
* **Responsibility:** pure scoring and validation (`08`): `proposal_scorer.py`, `review_scorer.py`, `quality_gates.py`, `benchmark_validator.py`, `fingerprint.py`, `statistics.py`, `rules/` (MR-P01..12 checkers), `rubrics.py` (load/hash rubric YAML).
* **Depends on:** `domain`, `schemas` only. **Imported by:** `tools` (recompute at request time), `approvals`, `orchestration`.
* **Interfaces:** `ProposalScorer.score(...)`, `ReviewScorer.score(...)`, `QualityGates.evaluate(...)`, `BenchmarkValidator.validate(...)`. No I/O, no clock, no randomness (seeded RNG only inside bootstrap with explicit seed).

### 2.8 `src/imml_agent/approvals/`
* **Responsibility:** `ApprovalService` (`create_request`, `get`, `submit_decision`, `resume_deferred`), verification pipeline (`07` §1.2), view-model builders (`gate1_view.py`, `gate2_view.py`), approver registry.
* **Depends on:** `domain`, `schemas`, `security`, `storage`, `evaluation`, `tools.client` (for live PR status through the gateway under the `human`/`system` principal). **Imported by:** `tools` (human adapter), `orchestration`, `cli`.

### 2.9 `src/imml_agent/agents/`
* **Responsibility:** agent runtime and per-agent glue. `runner.py` (`AgentRunner.run(plan) -> AgentResult`), `llm.py` (`LLMClient` Protocol + provider implementation), `prompts.py` (loads `agents/<role>.md`, builds runtime addendum), `output_validation.py` (layers 1–3 of `02` §2.5), `roles/{issue_triager,literature_scout,feature_proposer,architect_evaluator,developer,qa_engineer,code_benchmark_reviewer}.py` (mode definitions: inputs, output schema id, semantic checks, timeouts — **no tool code, no privileges**).
* **Depends on:** `domain`, `schemas`, `config`, `security.sanitizer`, `tools.client`. **Imported by:** `orchestration` only. **Must not import:** `storage`, `tools` (beyond `client`), `approvals`, `evaluation`.

### 2.10 `src/imml_agent/orchestration/`
* **Responsibility:** `state_machine.py` (loads `domain.transitions`), `transition_service.py` (`TransitionService.apply`), `graph/` (LangGraph graph builders per stage: `intake.py`, `research.py`, `proposal.py`, `gates.py`, `development.py`, `qa.py`, `review.py`, `finalize.py`), `fanout.py` (`Send` helpers + reducers), `retry.py` (`RetryController`), `suspension.py`, `leases.py`, `recovery.py` (`Reconciler`), `pr_watcher.py`, `snapshot_service.py`, `dependency_audit.py`, `invocation.py` (plan builder, preflight), `app.py` (composition root of the orchestrator).
* **Depends on:** all lower layers (`domain`, `schemas`, `config`, `security`, `storage`, `evaluation`, `approvals`, `agents`, `tools.client`). **Imported by:** `cli` (via a narrow API), `app` entrypoints.
* **Interfaces:** `Orchestrator.start(repo_id)`, `.resume(workflow_id)`, `.cancel(workflow_id)`, `TransitionService.apply(request)`, `RetryController.consume(component, scope)`, `Reconciler.recover()`.

### 2.11 `src/imml_agent/observability/`
Logging config (structlog), tracing (OpenTelemetry), metrics. **Depends on:** `domain`. **Imported by:** all runtime packages (not `domain`, `evaluation`).

### 2.12 `src/imml_agent/cli/`
* **Responsibility:** Typer app (`main.py`), command groups (`auth.py`, `workflows.py`, `approvals.py`, `artifacts.py`, `audit.py`, `pr.py`), Rich renderers (`render/gate1.py`, `render/gate2.py`, `render/common.py`), interaction (`prompts.py`, confirmation protocol), `client.py` (API client).
* **Depends on:** `domain`, `schemas`, `security.sanitizer/verifier`, `approvals` (client-facing parts), `storage` read repos or an HTTP API, `observability`. **Must not import:** `agents`, `tools.adapters`, `evaluation` internals. Imported by: nothing (entry point `imml-agent`).

## 3. Layering and import rules (enforced by `import-linter` contracts in `tests/architecture/`)

```text
cli ─────────────► orchestration ─► agents ─► tools.client
 │                      │             │
 │                      ├────────────►│ approvals ─► storage ─► security ─► schemas ─► domain
 │                      ├─► evaluation ───────────────────────────────────► schemas ─► domain
 └─► approvals          └─► storage
tools (gateway impl) ─► storage, security, evaluation, approvals(human adapter), schemas, domain
```

| Rule | Contract |
|---|---|
| R1 | `domain` imports nothing from the project |
| R2 | `schemas` imports only `domain` |
| R3 | `evaluation` imports only `domain`, `schemas` (pure) |
| R4 | `agents` imports only `domain`, `schemas`, `config`, `security.sanitizer`, `tools.client` — never `storage`, `tools.adapters`, `approvals`, `evaluation` |
| R5 | Only `tools.gateway_app` / `tools.adapters.*` may read credentials (`SecretProvider`) |
| R6 | `orchestration` is the only package that imports `agents` and calls `TransitionService` |
| R7 | `cli` imports no agent/adapter code; no network clients other than the service API |
| R8 | No circular imports (lint contract `independence`/`layers`) |
| R9 | Only `storage.postgres` talks SQL; only `tools.adapters.git_backend` runs Git; only `tools.adapters.sandbox` talks to Docker; only `tools.adapters.academic.*` talk to providers; only `tools.adapters.forge.*` talk to the forge |
| R10 | `agents/*.md` prompts are loaded only by `agents.prompts` |

Coupling-avoidance notes: shared contracts are data (JSON Schema/YAML), not shared objects; agents and orchestrator communicate only via artifacts; evaluation has no knowledge of storage; replacing a provider/forge/sandbox runtime touches one adapter module.

## 4. Tests layout

| Directory | Content |
|---|---|
| `tests/unit/` | domain, evaluation (golden/property), sanitizer, path jail, token service, transition table |
| `tests/contract/` | Pydantic ⇔ JSON Schema equivalence; tool contracts; permission matrix vs policy YAML (doc test) |
| `tests/integration/` | Postgres (testcontainers), artifact store, gateway pipeline with fake adapters, LangGraph interrupt/resume, git backend against a local bare repo |
| `tests/security/` | injection corpus, traversal fuzz, approval replay/spoof, sandbox escape smoke tests |
| `tests/architecture/` | import-linter contracts, "no merge tool" closed-catalog test |
| `tests/failure_injection/` | crash/restart, provider outage, container failure, DB failover, head-change race |
| `tests/e2e/` | full workflow with a mock LLM and a fixture repository + fake forge; asserts both gates and no merge |
| `tests/fixtures/` | sample repos, issues, papers, golden artifacts |

## 5. Entry points and packaging
`[project.scripts]`: `imml-agent = imml_agent.cli.main:app`; processes `imml-orchestrator`, `imml-gateway` (module `__main__` entry points). Dockerfiles per process live under `deploy/` (added at Milestone 8). Migrations applied by an explicit `imml-agent db migrate` command using the migrator role.

# 01 — System Architecture

## 1. Purpose and scope

A multi-agent system that autonomously researches, proposes, implements, tests and reviews improvements to a *target* software repository (initially `imml`, an ML library for multi-modal learning with incomplete data), with two mandatory human gates and **no autonomous merge**. This repository (`imml-agent`) holds the **orchestration system**; the target repository is only reached through the Tool Gateway.

## 2. Existing project context and preserved decisions

Inspection of `/home/alberto/PycharmProjects/imml_ai/imml-agent` found:

| Item | Finding | Decision |
|---|---|---|
| `agents/*.md` (7 original files + `code_auditor.md`, see `12`) | Role prompts with expected input artifact names, step lists, **strict output schemas**, guardrails, completion criteria | **Preserved as authoritative role definitions.** Schemas are mirrored 1:1 in `schemas/agent_output.schema.json`; deviations are additive and itemized in `README.md` §Prompt amendments |
| `pyproject.toml` | Python ≥ 3.14; deps: `gitpython`, `langgraph`, `pydantic`, `pytest`, `python-dotenv`, `rich`, `typer` | Preserved. Pydantic = schema models; Typer/Rich = CLI; LangGraph = orchestration. **Gaps** (to add during implementation, not now): `psycopg[binary,pool]`, `langgraph-checkpoint-postgres`, `httpx`, `docker`, `cryptography` (Ed25519), `rfc8785`, `pyyaml`, `structlog`, `opentelemetry-*`, `jsonschema`; dev: `import-linter`, `pytest-asyncio`, `testcontainers`, `ruff`, `mypy`. `pytest` should move to a dev dependency group. Verify wheel availability for Python 3.14 |
| `uv.lock` | Locked environment (langgraph, httpx, … present) | Preserved; `uv` is the package manager |
| `src/imml_agent/`, `tests/`, `configs/`, `artifacts/` | Empty scaffolding directories already created | Preserved as layout roots (`10`) |
| `.gitignore` | Contains `.env`; does not list runtime artifacts | Recommend ignoring `artifacts/*` content (keep `.gitkeep`) |
| Target repo | BSD-3-Clause (from Scout prompt); modules `cluster/ impute/ decompose/ survive/ feature_selection/ model_selection/ ampute/ retrieval/ statistics/ visualize/` | License policy and module hints go to `project_constraints` |
| Prompt conventions | Branch `feature/<proposal-id>-<short-description>`; Developer "open a draft PR if authorized"; Evaluator/Reviewer produce *human decision briefs*; Reviewer "Never merge PRs" | Adopted verbatim; `proposal-id` format fixed as `prop-<8hex>` |

## 3. Components

```mermaid
flowchart TB
    subgraph Human
        CLI[Typer/Rich CLI]
    end
    subgraph ControlPlane[Control plane]
        ORCH[Orchestrator<br/>LangGraph graph per workflow]
        TS[TransitionService]
        AS[Approval Service]
        EVAL[Evaluation Engine<br/>pure functions]
        PRW[PR Watcher / Reconciler]
        SNAP[Repository Snapshot Service]
    end
    subgraph AgentPlane[Agent plane - untrusted]
        RUN[AgentRunner + LLMClient]
        A1[Issue Triager]:::a
        A8[Code Auditor]:::a
        A2[Literature Scout]:::a
        A3[Feature Proposer]:::a
        A4[Architect/Evaluator]:::a
        A5[Developer]:::a
        A6[QA Engineer]:::a
        A7[Reviewer]:::a
    end
    subgraph GW[Tool Gateway - credentials live here]
        POL[Auth + Policy]
        VAL[Schema validation / sanitization / secret scan]
        AUD[Audit]
        AD_G[Git adapter]
        AD_F[Forge adapter]
        AD_S[Sandbox adapter]
        AD_A[Academic adapters x7]
        AD_R[Repo mirror reader]
        AD_AR[Artifact store]
    end
    PG[(PostgreSQL<br/>domain tables + LangGraph checkpoints)]
    FS[(Artifact store)]
    DK[[Docker sandboxes<br/>dev / test / benchmark]]
    GH[(GitHub / GitLab)]
    PROV[(arXiv, S2, OpenAlex, Crossref, PwC, PubMed, OpenReview)]
    CLI --> AS
    CLI --> ORCH
    ORCH --> TS --> PG
    ORCH --> RUN
    RUN --> A1 & A2 & A3 & A4 & A5 & A6 & A7
    A1 & A2 & A3 & A4 & A5 & A6 & A7 & A8 -- ToolRequest + capability token --> POL
    POL --> VAL --> AD_G & AD_F & AD_S & AD_A & AD_R & AD_AR
    POL --> AUD --> PG
    AD_AR --> FS
    AD_G --> GH
    AD_F --> GH
    AD_S --> DK
    AD_A --> PROV
    AS --> PG
    EVAL -.-> ORCH
    EVAL -.-> AS
    PRW --> AD_F
    PRW --> TS
    SNAP --> AD_R
    classDef a fill:#eef,stroke:#446
```

| Component | Responsibility | Trust |
|---|---|---|
| Orchestrator | LangGraph graphs per workflow; stage handlers; fan-out/fan-in; interrupts; retries; invokes agents | Trusted |
| TransitionService | Sole writer of workflow state; validates transition table; atomic with artifact statuses | Trusted |
| Tool Gateway | All agent ↔ world interaction; auth, policy, validation, execution via adapters, audit | Trusted |
| Approval Service | Requests/decisions, verification, sealing; CLI back end | Trusted |
| Evaluation Engine | Deterministic scoring, quality gates, benchmark validation | Trusted (pure) |
| PR Watcher / Reconciler | Read-only observation of PR head/merge; crash recovery | Trusted |
| Repository Snapshot Service | Deterministic context artifacts at pinned SHA | Trusted |
| AgentRunner | LLM tool-use loop with token-bound tool catalog | Untrusted workload |
| Sandbox | Hostile code execution | Hostile |

## 4. Data and control flow (happy path)

1. `workflows start` → T01: snapshot, protection self-check → `ISSUE_DISCOVERY`.
2. Fan-out Issue Triager shards and Code Auditor shards (parallel, advisory) → merge → analysis → triage report.
3. Fan-out Literature Scouts (discovery, per-paper analysis) → synthesis → literature report.
4. Feature Proposer → proposals (ids pre-allocated) → Evaluator + engine → plan + brief → **Gate 1** (interrupt).
5. Human approves → Developer plans (branch), implements in sandbox, commits, pushes, opens **draft** PR.
6. QA designs tests, executes (parallel shards, serial benchmarks), Developer integrates the test patch, QA re-verifies at the final head.
7. Reviewer re-runs/replays, scores, engine verifies gates → **Gate 2** (interrupt).
8. Human approves → `PR_READY`; autonomous execution stops; **human merges on the forge**; watcher records `MERGED` → `COMPLETED`.

## 5. Agent interaction diagram

See `02_agent_execution.md` §7 (artifact handoffs) — all interaction is mediated by the orchestrator through artifacts; agents never communicate directly.

## 6. Deployment topology

| Unit | Container | Network | Secrets |
|---|---|---|---|
| `orchestrator` (+ approval service, PR watcher, snapshot service) | yes | DB, gateway | Orchestrator signing key, DB role creds |
| `gateway` | yes (separate from agent runtimes from Milestone 5, A-19) | DB, forge, providers (egress allowlist), docker API (restricted socket proxy) | Forge credentials, provider keys, DB role creds |
| `agent-workers` | yes (stateless) | Gateway + LLM endpoint only | **None** (only per-invocation tokens) |
| `postgres` | yes / managed | internal | – |
| `sandbox` containers | spawned per execution | none / proxy | none |
| `cli` | on the human's machine | Approval Service API | OIDC session, approver signing key (keyring/hardware) |

Single-host development mode runs orchestrator + gateway + workers in one process behind the same interfaces, with credentialed write adapters disabled until Milestone 5.

## 7. Cross-cutting design decisions

| ID | Decision | Rationale |
|---|---|---|
| D-01 | Gateway is the single choke point; no agent credentials | Least privilege independent of prompts |
| D-02 | Orchestrator alone owns state; DB enforces it | Prevents agents or bugs from forging progress |
| D-03 | Artifacts immutable and hash-pinned; handoffs by reference | Traceability, approval binding |
| D-04 | Engine recomputes anything computable | Deterministic, tamper-resistant evaluation |
| D-05 | Suspension is an overlay | Lossless resume |
| D-06 | Domain DB is authoritative; LangGraph checkpoints are cursors | Recoverable from checkpoint loss |
| D-07 | No merge capability anywhere in the tool surface; merge observed, never executed | Requirement 7/9 |
| D-08 | Everything external is `UntrustedText` | Prompt-injection containment |
| D-09 | Approvals signed, bound to bundle hash and (Gate 2) head SHA | Anti-spoof/replay/modification |
| D-FILE-1 | Artifacts written only by `workflow.save_artifact` | Versioning cannot be bypassed |
| D-10 | History-preserving Git only (merge, no rebase/force) | Requirement: preserve history |

## 8. Complete dependency map (system level)

```mermaid
flowchart LR
    CLI --> approvals
    CLI --> workflow_api[workflow API]
    orchestration --> agents_rt[agents runtime]
    orchestration --> evaluation
    orchestration --> approvals
    orchestration --> storage
    orchestration --> tools_client[tools client protocol]
    agents_rt --> tools_client
    tools_client --> gateway
    gateway --> adapters
    adapters --> GitHub & Providers & Docker & ArtifactStore
    approvals --> storage
    approvals --> evaluation
    evaluation --> schemas
    storage --> schemas
    gateway --> storage
    gateway --> evaluation
    schemas --> domain
    storage --> PostgreSQL
```
The module-level import map is in `10_project_structure.md` §3.

## 9. Requirements traceability (summary)

| Requirement | Where addressed |
|---|---|
| Central tool gateway, 23 tools | `03` |
| Least privilege, gateway enforcement | `04`, `09` |
| LangGraph + PostgreSQL state | `05` |
| Versioned/immutable artifacts, SHA-256 | `06` |
| Two gates, Typer/Rich CLI | `07` |
| Deterministic evaluation, benchmarks | `08` |
| Parallel/sequential execution, retries | `02` |
| Security and scientific integrity | `09` |
| Structure and roadmap | `10`, `11` |

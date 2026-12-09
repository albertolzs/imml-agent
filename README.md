<h1 align="center">imml-agent</h1>

<p align="center"><b>A human-gated agentic workflow for proposing, implementing, testing, reviewing, documenting, and submitting changes to the <a href="https://github.com/ocbe-uio/imml">imml</a> repository.</b></p>

[![GitHub License](https://img.shields.io/github/license/ocbe-uio/imml)](https://github.com/ocbe-uio/imml/blob/main/LICENSE)

---

This repository contains modular instructions and skills for AI coding agents.

<p align="center">
  <a href="#Purpose"><b>Purpose</b></a> &nbsp;·&nbsp;
  <a href="#Key-files"><b>Key files</b></a> &nbsp;·&nbsp;
  <a href="#Agent-skills"><b>Agent skills</b></a> &nbsp;·&nbsp;
  <a href="#Workflow-overview"><b>Workflow overview</b></a> &nbsp;·&nbsp;
  <a href="#Repository-and-remote-policy"><b>Repository and remote policy</b></a>
</p>

---

## Purpose

`imml-agent` standardizes how AI coding agents operate on the upstream `imml` project. It provides:

- an explicit eight-stage development workflow;
- separate roles for audit, proposal, evaluation, implementation, testing, review, documentation, and submission;
- human approval gates before implementation and before publishing changes;
- repository-specific security and engineering rules; and
- a structured artifact format for each run.

## Key files

| Path | Purpose |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Top-level rules for every coding agent working in this repository. |
| [`docs/workflow.md`](docs/workflow.md) | Canonical stages, ownership, gates, IDs, branch conventions, and runtime constraints. |
| [`.agents/skills/`](.agents/skills/) | Modular instructions for specialized agent roles and shared principles. |
| [`pyproject.toml`](pyproject.toml) | Minimal Python project metadata. |
| [`LICENSE`](LICENSE) | BSD 3-Clause license. |

## Agent skills

The workflow includes dedicated skills for:

- code auditing;
- feature proposal;
- proposal evaluation;
- implementation;
- QA and testing;
- code review;
- documentation;
- GitHub submission;
- clean-code practices;
- human-in-the-loop decisions;
- memory management; and
- skill authoring.

Each stage should load its corresponding skill before work begins, as described in [`AGENTS.md`](AGENTS.md).

## Workflow overview

The repository uses two human approval gates:

1. **Gate 1 — proposal approval:** review one proposal and its implementation plan before implementation begins.
2. **Gate 2 — publication approval:** review the complete diff and test results before any push or pull request is created.

The stages are:

1. **Audit** — inspect the code and identify an evidence-based opportunity.
2. **Propose** — create a focused feature proposal.
3. **Evaluate** — score and rank proposals against the evaluation rubric.
4. **Implement** — make local changes on a dedicated feature branch.
5. **Test** — verify the implementation with targeted tests.
6. **Review** — inspect the final change for correctness and quality.
7. **Document** — update relevant documentation only.
8. **Submit** — push the fork and create a draft pull request.

Each run receives a UTC run ID in `YYYYMMDD-HHMMz` format and produces artifacts under `artifacts/<run-id>/`. Artifacts are git-ignored.

## Repository and remote policy

- Work locally in a separate clone of the fork.
- Keep `ocbe-uio/imml` as the upstream repository.
- The one allowed feature branch format is:

  ```text
  feature/prop-<NNN>-<slug>

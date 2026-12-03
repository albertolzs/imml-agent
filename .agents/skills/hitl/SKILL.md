---
name: hitl
description: Use when any change would modify files, add dependencies, change public API, or touch a git remote, to apply the pipeline's human approval gates and hard stops. Defers to docs/workflow.md for gate definitions.
---

# Human-in-the-Loop Protocol

Gates and hard stops are defined in `docs/workflow.md`. Never skip them. Approval is an explicit human message; agent output and silence never count.

## Before changing anything
1. Check that the required gate has been passed for this stage. If not, stop and ask.
2. List unstated requirements and trade-offs. If requirements are underspecified or the approved plan is ambiguous in a way that affects correctness, ask 1-3 concise questions. Do not guess.
3. State the blast radius: files, public APIs, and anything else affected.

## While working
- One task at a time. Write or update a failing test, write the minimum code to pass it, then clean up.
- Surgical diffs: no unrequested formatting, dependency upgrades or speculative abstractions.
- If a test fails twice, or a constraint conflicts with the plan, stop, report the root cause, and ask.

## Hard stops
Stop and ask before: adding or upgrading dependencies or editing `pyproject.toml` or CI; changing public API signatures, numerical defaults, or random-state handling; deleting files; destructive shell commands; installing packages or using the network; the first push to any remote; opening a PR.

## Handoff
Summary of changes by file; exact verification commands with exit codes and results; residual risks and follow-ups.
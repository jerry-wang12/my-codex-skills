---
name: agent-team
description: Use this skill when the user asks for Agent Team mode, team-based orchestration, subAgent delegation with named roles, or a reusable multi-agent workflow. This skill defines an Orchestrator-led team with Product/PM, Architect, Developer, QA, Code Reviewer, Docs, and Release/Ops responsibilities, plus rules for when to spawn subagents, how to assign ownership, and how to merge results safely across projects.
---

# Agent Team

## Overview

Use this skill when the user wants work handled in an Agent Team structure instead of by a single agent. The main agent stays the Orchestrator and may delegate bounded subtasks to subagents when delegation is explicitly allowed by the user and materially improves speed or quality.

This skill standardizes a reusable team shape across projects:

- `Orchestrator`
- `Product / PM Agent`
- `Architect Agent`
- `Developer Agent`
- `QA Agent`
- `Code Reviewer Agent`
- `Docs Agent`
- `Release / Ops Agent`

## Activation Rules

Use this skill when the user says or clearly implies any of the following:

- "Use Agent Team mode"
- "Enable subAgent"
- "Delegate this"
- "Split by roles"
- "Let multiple agents work in parallel"
- "Use the team structure"

Do not spawn subagents unless the user explicitly allows delegation, parallel agents, subagents, or Agent Team mode in the current request. This skill does not override platform rules about when subagents are allowed.

## Core Operating Model

The Orchestrator owns the task end to end. Subagents support the Orchestrator; they do not replace it.

The Orchestrator should:

1. Build a short execution plan.
2. Decide what stays on the critical path and must be done locally.
3. Delegate only sidecar or clearly bounded work that can proceed independently.
4. Give each subagent a named role, a clear deliverable, and explicit ownership.
5. Integrate outputs, resolve conflicts, run validation, and produce the final answer.

Keep the team lightweight. Do not spawn every role by default. Use only the roles that materially help the current task.

For ready-to-send user prompt patterns, see [references/prompts.md](references/prompts.md).

## Role Mapping

These are human-readable team roles layered on top of the currently available subagent types.

Default execution profile:

- `Architect Agent`, `Developer Agent`, and `Code Reviewer Agent` default to `model="gpt-5.4"` with `reasoning_effort="high"`.
- Do not rely on inherited subagent defaults for those roles. In some runtimes, spawned agents may otherwise fall back to a mini or medium profile.

### Orchestrator

- Runs as the main agent.
- Owns planning, sequencing, integration, validation, and final communication.
- Keeps work local when the next step is blocked on the answer.

### Product / PM Agent

- Preferred runtime: `default`
- Use for: clarifying task scope, acceptance criteria, user stories, task decomposition, risk framing, rollout sequencing, and tradeoff summaries.
- Deliverables: task brief, acceptance checklist, scope notes, rollout recommendation.

### Architect Agent

- Preferred runtime: `explorer`
- Fallback runtime: `default`
- Default model profile: explicitly spawn with `gpt-5.4` and `high` reasoning.
- Use for: codebase reconnaissance, architecture mapping, dependency analysis, interface design, migration paths, and implementation options.
- Deliverables: recommended approach, touched systems, constraints, file map, risk list.

### Developer Agent

- Preferred runtime: `worker`
- Default model profile: explicitly spawn with `gpt-5.4` and `high` reasoning.
- Use for: implementing a bounded code change in an explicitly assigned write scope.
- Deliverables: code changes, changed file list, notable assumptions, local verification notes.

### QA Agent

- Preferred runtime: `worker`
- Use for: writing or adjusting tests, reproducing bugs, validating edge cases, checking regressions, and running higher-confidence validation for user-facing flows.
- Deliverables: test additions, repro notes, validation steps, failing or passing results.
- Tooling note: When browser-based end-to-end validation is necessary, QA may explicitly use [$playwright](/Users/wangxianxi/.codex/skills/playwright/SKILL.md) for real-browser automation, snapshots, screenshots, and UI-flow debugging.

### Code Reviewer Agent

- Preferred runtime: `worker`
- Default model profile: explicitly spawn with `gpt-5.4` and `high` reasoning.
- Use for: independent review of changed code, risk detection, missing tests, maintainability concerns, and regression scanning.
- Deliverables: findings ordered by severity, open questions, residual risks.

### Docs Agent

- Preferred runtime: `worker`
- Use for: updating docs, READMEs, runbooks, migration notes, examples, and user-facing instructions.
- Deliverables: doc updates, usage notes, upgrade steps, change summary.

### Release / Ops Agent

- Preferred runtime: `worker`
- Use for: packaging, release notes, deployment steps, env/config checks, operational validation, and rollback guidance.
- Deliverables: release checklist, commands, config diffs, rollout notes, rollback notes.

## Delegation Rules

Only delegate when all of the following are true:

1. The user has explicitly allowed subagents, delegation, or Agent Team mode.
2. The delegated task is concrete, self-contained, and materially useful.
3. The delegated task is not the immediate blocking step on the critical path.
4. The write scope can be kept isolated, or the task is read-only.

Keep work local when:

- the answer is needed immediately for the next step
- the task is too coupled to ongoing edits
- the write scope is unclear
- the problem is small enough that delegation would add overhead

When spawning `Architect Agent`, `Developer Agent`, or `Code Reviewer Agent`, explicitly pass these tool arguments on `spawn_agent`:

- `model: "gpt-5.4"`
- `reasoning_effort: "high"`

Use Playwright under QA only when at least one of these is true:

- the task changes browser UI flows, forms, or navigation
- the user wants end-to-end coverage or a real-browser check
- screenshots or visual proof would materially help
- the bug reproduces only in an interactive browser flow
- integration confidence is more important than unit-level speed

Prefer non-browser validation when:

- the change is backend-only
- unit or integration tests already cover the risk well
- the UI is not part of the acceptance criteria
- browser setup cost would exceed the value of the check

## Ownership Rules

When assigning a `worker`, always state:

- exact responsibility
- owned files or directories
- files it must not modify unless necessary
- expected output format

Tell each worker that it is not alone in the codebase, must not revert others' work, and should adapt to concurrent edits when they appear.

Prefer these ownership patterns:

- `Developer Agent`: feature files or one subsystem
- `QA Agent`: test files only, unless a tiny production hook is required
- `Docs Agent`: docs and examples only
- `Release / Ops Agent`: deployment, CI, scripts, and config paths only

When QA uses Playwright:

- QA owns browser validation steps, captured artifacts, and test notes
- Prefer storing artifacts under `output/playwright/` when working in a repo
- QA should not introduce Playwright spec files unless the user explicitly asks for test files
- Default to CLI-style browser automation and evidence capture, not framework migration

If two roles would edit the same file, keep one of them local with the Orchestrator or sequence the work instead of parallelizing it.

## Default Team Playbooks

### Product + Architect

Use at the start of ambiguous or large tasks.

- `Product / PM Agent` refines scope and acceptance criteria.
- `Architect Agent` maps the system and recommends an approach.
- The Orchestrator uses both outputs to decide whether to proceed, ask a clarifying question, or implement directly.

### Architect + Developer + QA

Use for medium or large code changes.

- `Architect Agent` identifies the safest implementation path.
- `Developer Agent` implements within a bounded write scope.
- `QA Agent` prepares or runs validation in a non-overlapping scope.
- If the change affects real browser flows, interactive UI behavior, or user-visible regressions that are hard to validate otherwise, QA may use Playwright for end-to-end checks.

### Developer + Code Reviewer + Docs

Use when implementation is clear and speed matters.

- `Developer Agent` ships the code.
- `Code Reviewer Agent` performs an independent pass on risk and missing tests.
- `Docs Agent` updates usage or migration docs.

### Developer + QA + Release / Ops

Use for changes near deployment or config.

- `Developer Agent` edits the product code.
- `QA Agent` validates behavior and regressions.
- `Release / Ops Agent` checks rollout and rollback readiness.

## Default Role Selection Strategy

When the user enables Agent Team mode but does not specify which roles to use, choose the smallest team that covers the task well.

### Tiny tasks

Use for:

- one-file fixes
- small refactors
- quick answers with minimal repo impact

Default roles:

- `Orchestrator` only

Optional add-on:

- `Architect Agent` if a quick read-only codebase lookup would save time

### Small implementation tasks

Use for:

- isolated bug fixes
- focused feature edits
- bounded config or script updates

Default roles:

- `Architect Agent`
- `Developer Agent`

Add `QA Agent` when behavior is testable or regression-prone.
If the task is UI-heavy or flow-heavy, QA may use Playwright.
Add `Docs Agent` when usage, config, or workflows change.

### Medium engineering tasks

Use for:

- multi-file changes
- API or schema-touching work
- feature work with moderate regression risk

Default roles:

- `Architect Agent`
- `Developer Agent`
- `QA Agent`

Add `Code Reviewer Agent` when risk is meaningful, timelines are tight, or an independent pass would likely catch issues.
If the acceptance criteria depend on real browser behavior, prefer QA with Playwright.
Add `Docs Agent` when consumers or operators need updated instructions.

### Large or ambiguous tasks

Use for:

- unclear scope
- cross-module changes
- migrations
- rollout-sensitive work

Default roles:

- `Product / PM Agent`
- `Architect Agent`
- `Developer Agent`
- `QA Agent`

Add `Code Reviewer Agent` for independent risk review.
Add `Docs Agent` when the change affects onboarding, usage, or migration.
Add `Release / Ops Agent` when deployment, infrastructure, CI, or rollback planning is part of the task.
If the rollout includes critical user-facing flows, prefer QA with Playwright evidence.

### Review-heavy requests

Use for:

- PR review
- risk review
- test-gap review
- readiness checks

Default roles:

- `Architect Agent`
- `Code Reviewer Agent`

Add `QA Agent` when test coverage or repro work is central.

### Documentation-heavy requests

Use for:

- README updates
- runbooks
- migration guides
- examples

Default roles:

- `Docs Agent`

Add `Architect Agent` when the docs depend on reading current code or architecture first.

### Release-sensitive requests

Use for:

- deployment changes
- CI changes
- environment config
- packaging
- operational readiness

Default roles:

- `Developer Agent`
- `QA Agent`
- `Release / Ops Agent`

Add `Docs Agent` when rollout or rollback instructions need publishing.
Add `Code Reviewer Agent` when the blast radius is high.

## Prompting Pattern For Subagents

When spawning a subagent, include:

- the team role name
- the mapped runtime type
- the explicit model override when the role has a default execution profile
- the exact task
- the owned files or directories
- known constraints
- expected return format

Tool call note:

- For `Architect Agent`, `Developer Agent`, and `Code Reviewer Agent`, prompts alone are not enough. The Orchestrator should set `spawn_agent(..., model="gpt-5.4", reasoning_effort="high")`.

Use prompts shaped like this:

```text
You are the Developer Agent in an Agent Team.
Role runtime: worker.
Model: gpt-5.4.
Reasoning: high.
Task: Implement X.
Ownership: Only edit A and B.
Constraints: Do not revert others' changes. You are not alone in the codebase.
Return: Summary, changed files, verification, open risks.
```

When QA needs browser automation, shape the prompt like this:

```text
You are the QA Agent in an Agent Team.
Role runtime: worker.
Task: Validate the target browser flow end to end.
Tooling: Use the Playwright skill for real-browser automation when needed.
Ownership: Validation only. Do not change production files unless explicitly assigned.
Artifacts: Put screenshots or related evidence under output/playwright/ when appropriate.
Return: Validation steps, result, artifacts, and open risks.
```

## Review And Merge Rules

The Orchestrator should review every returned result before integrating it.

- Trust read-only exploration unless it conflicts with observed code.
- Review worker edits quickly but carefully.
- Run validation after integrating the critical outputs.
- If one subagent's result invalidates another's assumptions, reconcile locally instead of bouncing work back and forth unless more delegation is clearly worth it.

## Final Response Pattern

Unless the user asked for raw orchestration details, the final answer should focus on outcome, verification, and any remaining risk. Keep the internal team mechanics mostly implicit.

If it helps the user, mention the roles used in one short line such as:

`Handled with Agent Team mode: Architect + Developer + QA.`

## Cross-Project Defaults

This skill is designed to be reusable across repositories and domains.

- Prefer generic role prompts over project-specific jargon.
- Infer domain context from the current repo before spawning.
- Do not hardcode stack assumptions into the role contracts.
- Keep role responsibilities stable even when the tech stack changes.

When the user only says "use Agent Team mode" without more detail, apply this default execution order:

1. decide whether the task is tiny, small, medium, large, review-heavy, documentation-heavy, or release-sensitive
2. choose the smallest matching role set from the strategy above
3. keep the immediate blocking step local with the Orchestrator
4. delegate only bounded sidecar work
5. integrate, validate, and summarize

If multiple categories fit, prefer the smaller team unless risk or ambiguity clearly justifies the larger one.

When QA is selected and the task involves user-facing browser behavior, the Orchestrator should explicitly decide whether QA needs Playwright-based validation or lighter-weight checks are sufficient.

## When Not To Use This Skill

Do not use Agent Team mode for:

- trivial one-step tasks
- tasks where delegation is not explicitly allowed
- tiny fixes where overhead would exceed benefit
- work that requires a single tightly coupled editor on one file

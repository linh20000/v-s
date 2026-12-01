---
name: vibe-build
description: Developer role - implement one task at a time from TASK_BOARD and verify it before QA handoff. Use for MVP implementation or a specified backlog task.
allowed-tools: Read, Write, Glob, Grep, Bash, AskUserQuestion
---

# Vibe Build

Implement one task from `docs/TASK_BOARD.md` at a time.

## Output language
Write user-facing plans, explanations, status updates, and generated documentation in Vietnamese. Keep source code, commands, paths, task IDs, and fixed status values unchanged.

## Start

Read:
1. `docs/PROJECT_STATE.md` — phase, active task, context.
2. `docs/TASK_BOARD.md` — next task.
3. `agent_docs/tech_stack.md`, `agent_docs/code_patterns.md`, and `docs/CONVENTIONS.md` if present.

State the task ID/title, estimate, and acceptance criteria in Vietnamese. If there is no backlog task, say so and recommend `/vibe-pm`.

## Preconditions

Check for `AGENTS.md`, `agent_docs/`, and `docker-compose.yml` when required by the project's workflow. If the local environment is missing, recommend `/vibe-devops` first. Inspect running services before relying on Docker.

## Plan, execute, verify

1. **Plan:** select the first unblocked Backlog task; update it to In Progress and set the active task in `PROJECT_STATE.md`. Present a concise implementation plan and wait for human approval before coding.
2. **Execute after approval:** implement only this task; follow documented patterns and stack; keep changes focused. Do not add unrequested scope. Commit only when requested or required by the repository workflow, staging specific files.
3. **Verify:** follow the project's verification instructions. When Docker is the configured environment, confirm services are healthy, inspect app logs, smoke-test the acceptance criteria, and run the configured linter. Do not claim success for checks not run; report blockers clearly.

## After verification

If successful, move the task to In Review and record a concise Vietnamese implementation note. Tell the user to run/use `/vibe-test` for QA. Update project state as needed.

If blocked, record the blocker in `PROJECT_STATE.md`. Do not expand scope, change schema without a migration plan, or continue when PRD/TechDesign is inaccurate; use `/vibe-update-docs` first.

## After QA approval

Move the task to Done, update `PROJECT_STATE.md` with completed work and next task, and update `agent_docs/code_patterns.md` or `docs/CONVENTIONS.md` only when a reusable pattern was discovered.

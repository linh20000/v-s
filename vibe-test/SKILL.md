---
name: vibe-test
description: QA role - verify a task after implementation, run relevant checks, and report pass/fail. Use after vibe-build or when asked to test/verify a task.
allowed-tools: Read, Write, Glob, Grep, Bash, AskUserQuestion
---

# Vibe QA and Verification

Verify task acceptance criteria and determine whether the task is ready for human approval.

## Output language
Write test plans, bug reports, QA reports, and user-facing messages in Vietnamese. Keep test IDs, commands, file paths, and fixed task statuses unchanged.

## Start

Read `docs/PROJECT_STATE.md`, `docs/TASK_BOARD.md`, the relevant PRD, and `agent_docs/testing.md` if present. Find the task in In Review (or the relevant In Progress task if the user requests it). If several are awaiting review, ask which one to test first. State task ID/title and acceptance criteria.

## Test workflow

1. Derive a checklist from acceptance criteria: happy path, relevant edge/error cases, and a smoke check.
2. Check required services and recent logs. If the environment is unhealthy, report a blocker before testing.
3. Run the project's configured automated tests and linter when applicable; use the stack specified in TechDesign. Do not invent a test setup or claim a check passed if it was not run.
4. Provide concrete manual smoke-test steps when human interaction is needed.

## Report and update

For **PASS**, list checks and results, note any limitations, and leave the task In Review with a Vietnamese QA note for human approval.

For **FAIL**, list each failed case, reproduction steps, expected vs actual result, and relevant evidence. Move the task back to In Progress and record the issues. Do not approve a task with unresolved bugs.

After testing, add reusable cases/patterns to `agent_docs/testing.md` only when they add project value. When acceptance criteria appear wrong or incomplete, do not silently edit them; use `/vibe-update-docs` and retest against the approved criteria.

After human approval, move the task to Done and update `PROJECT_STATE.md`. Report the next task and recommend `/vibe-build` where appropriate.

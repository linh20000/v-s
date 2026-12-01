---
name: vibe-tasks
description: Task planner - break PRD features into sequenced tasks with estimates. Use after agent setup or when planning a backlog/sprint.
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Vibe Task Planner

Convert MVP features into small, sequenced tasks with roles, estimates, dependencies, and acceptance criteria.

## Output language
Write questions, task titles/descriptions, acceptance criteria, and reports in Vietnamese. Keep task IDs, file paths, commands, and fixed workflow statuses unchanged.

## Start

Read `docs/PROJECT_STATE.md`, `docs/PRD-*.md`, `docs/TechDesign-*.md`, and `docs/TASK_BOARD.md` if present. Confirm the project is in TaskPlanning or Build. Avoid duplicate tasks. Briefly state how many features will be broken down.

## Break down work

Extract MVP features from the PRD. Assign appropriate roles:

| Role | Typical work |
|---|---|
| Techlead | Data schema, API contracts, architecture decisions |
| Dev | Backend, UI, API integration |
| QA | Test cases and acceptance verification |
| DevOps | Infrastructure, deployment, CI/CD |

Estimate guidance:
- Simple setup/config: 2–4h.
- Single-entity CRUD: 4–8h.
- Complex business logic: 8–16h; split where useful.
- UI + API + database work: split into dependent tasks when that improves delivery.
- No task over 24h; keep a feature story within 48h total.

Include initial project/database setup and local environment setup when needed. Do not create tasks for infrastructure already provided by `vibe-devops` without checking the plan.

## Confirm and save

Show a Vietnamese draft task list before writing it. Ask the user to confirm, change estimates, add/remove tasks, or reprioritize. After confirmation, update `docs/TASK_BOARD.md` with Backlog, In Progress, In Review, and Done sections. Keep the board's established status values.

Update `docs/PROJECT_STATE.md` to Build phase, with sprint goal and next task. Report task count and total estimate in Vietnamese; suggest `/vibe-devops` for local setup, then `/vibe-build`.

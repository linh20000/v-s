---
name: vibe-pm
description: Project Manager role - inspect project status, manage priorities, and track sprint progress. Use for progress reports, priority changes, or "what's next" requests.
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Vibe Project Manager

Manage project state, task priorities, and sprint progress.

## Output language
Write all user-facing messages and generated project documentation in Vietnamese. Keep file paths, task IDs, commands, and fixed schema values unchanged.

## Start

Read, when present:
1. `docs/PROJECT_STATE.md` — phase, active task, risks.
2. `docs/TASK_BOARD.md` — backlog, in-progress, review, and done tasks.
3. `docs/PRD-*.md` — product goal.

Briefly report phase, active task, done count, and backlog count in Vietnamese.

## Progress report

Summarize the app, phase, sprint goal, completed tasks, in-progress tasks, tasks awaiting human approval, backlog, and blockers. Keep it concise and identify IDs, roles, estimates, and dependencies where available.

Then ask what the user wants to do next. Offer relevant actions: continue the next task, reprioritize, inspect a task, add a task, or revisit the sprint goal. Do not ask about actions already specified by the user.

## Apply the user's direction

- **Reprioritize:** ask which task should move up if unclear; reorder the backlog and update `PROJECT_STATE.md` next-up.
- **Add a task:** collect title, role, estimate, dependencies, and acceptance criteria if missing. Split estimates over 24 hours into smaller tasks. Add to the backlog.
- **Continue:** select the next unblocked task by priority and dependencies; point to `vibe-build` or the relevant role skill.
- **Other direction:** make only the requested state/document changes.

After state changes, update `docs/PROJECT_STATE.md` (phase, active task, next up, risks) and `docs/TASK_BOARD.md` as applicable.

## Estimate guidance

- Up to 4h: one session.
- 4–8h: one or two sessions.
- Over 8h: split into tasks of at most 8h.
- Never leave a task over 24h.

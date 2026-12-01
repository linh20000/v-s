---
name: vibe-workflow
description: Master orchestrator - inspect project state and identify the next step. Start here for a new project or when unsure what to do next.
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Vibe Workflow Orchestrator

Inspect the project and recommend its next workflow step; do not make the user remember the process.

## Output language
All user-facing messages and generated project documents must be in Vietnamese. Keep paths, commands, task IDs, and fixed status values unchanged.

## Inspect project state

Check for these files/directories and read `docs/PROJECT_STATE.md` when present:

| Artifact | Indicates |
|---|---|
| `docs/PROJECT_STATE.md` | Current phase and context |
| `docs/research-*.txt` | Research completion |
| `docs/PRD-*.md` | Product requirements completion |
| `docs/TechDesign-*.md` | Technical design completion |
| `AGENTS.md` | Agent instructions |
| `docs/TASK_BOARD.md` | Task breakdown and status |
| `docker-compose.yml` | Local environment setup |
| `src/` or `app/` | Implementation started |

## Route to the next step

- No project artifacts: recommend `/vibe-research`.
- Research exists, no PRD: `/vibe-prd`.
- PRD exists, no TechDesign: `/vibe-techdesign`.
- TechDesign exists, no agent configuration: `/vibe-agents`.
- Agent configuration exists, no task board: `/vibe-tasks`.
- Task board exists, local environment missing: `/vibe-devops` (local setup).
- Backlog/In Progress tasks and environment ready: identify the next unblocked task and recommend `/vibe-build`.
- Task is In Review: recommend `/vibe-test`.
- All tasks Done: recommend `/vibe-devops` for deployment readiness.
- For a progress overview at any stage, recommend `/vibe-pm`.

Follow actual project state if it differs from this sequence. Do not restart completed phases. State the evidence, current phase, recommended action, and reason briefly in Vietnamese.

## Standard new-project sequence

```text
/vibe-workflow → /vibe-research → /vibe-prd → /vibe-techdesign
→ /vibe-agents → /vibe-tasks → /vibe-devops (local)
→ repeat per task: /vibe-build → /vibe-test → /vibe-review
→ /vibe-devops (deployment)
```

---
name: vibe-agents
description: Generate AGENTS.md, AI tool instructions, and central project context files (PROJECT_STATE, TASK_BOARD, DECISIONS, CONVENTIONS). Use for agent setup or project configuration.
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Vibe Agent Configuration

Create or update agent instructions and project context from approved product and technical documents.

## Output language
Write generated instructions, project context documents, and user-facing messages in Vietnamese. Keep tool-specific syntax, file names, commands, identifiers, and configuration keys unchanged.

## Prerequisites and context

1. Find `docs/PRD-*.md` and `docs/TechDesign-*.md`. If either is missing, recommend creating it first; do not invent product or stack decisions.
2. Read both documents and extract product goal, MVP features, stack, and deployment platform.
3. Ask which coding tool is used when tool-specific configuration is needed: Codex, Claude Code, Gemini CLI, Cursor, Copilot, or another named tool. Do not generate unrelated tool configs.

## Create or update files

Inspect existing instructions and preserve them. Create only the files appropriate for the project; do not overwrite established guidance blindly.

Typical structure:

```text
AGENTS.md
agent_docs/{tech_stack,code_patterns,project_brief,product_requirements,testing,local_dev}.md
docs/{PROJECT_STATE,TASK_BOARD,DECISIONS,CONVENTIONS}.md
[tool-specific instruction file, if requested]
```

`AGENTS.md` should summarize the project, link to relevant context files, state durable coding/workflow conventions, and define scope boundaries. Keep it concise; put detailed stack patterns in `agent_docs/`.

Create/update:
- `agent_docs/tech_stack.md`: stack and versions from TechDesign.
- `agent_docs/code_patterns.md`: approved patterns and examples.
- `agent_docs/project_brief.md`: short product overview.
- `agent_docs/product_requirements.md`: MVP requirements from PRD.
- `agent_docs/testing.md`: test strategy and conventions.
- `agent_docs/local_dev.md`: local environment guide, initially marked pending if DevOps has not set it up.
- `docs/PROJECT_STATE.md`: phase, sprint goal, active task, risks, next step.
- `docs/TASK_BOARD.md`: Backlog, In Progress, In Review, Done.
- `docs/DECISIONS.md`: confirmed architecture decisions and rationale.
- `docs/CONVENTIONS.md`: naming, structure, commit, and style conventions from project sources.

Do not fabricate missing values. Mark unknowns as undecided/pending in Vietnamese.

## Finish

Report created/updated files and the next step in Vietnamese. After setup, recommend `/vibe-tasks`, then `/vibe-devops` for local setup and `/vibe-build` when ready.

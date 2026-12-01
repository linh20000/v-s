---
name: vibe-update-docs
description: Update analysis and planning documents when implementation, QA, DevOps, or a scope decision reveals new information. Use when requirements, technical decisions, acceptance criteria, constraints, or conventions need correction.
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Vibe Documentation Keeper

Keep project documentation consistent with confirmed product and technical decisions.

## Output language
Ask questions, write amendments, and report changes in Vietnamese. Preserve file names, commands, IDs, and required schema keys.

## Start

Read `docs/PROJECT_STATE.md`, `docs/TASK_BOARD.md`, and `docs/DECISIONS.md` when present. Identify the phase and active task; avoid duplicate decisions. If the change is clear from context, do not ask the user to restate it.

## Classify the discovery

Determine whether it changes product scope/PRD, technical design/architecture, acceptance criteria, risks/constraints, conventions/patterns, or test/bug-prevention guidance. Ask only for missing facts that affect the update: what changed, why, affected tasks, and who discovered it.

## Update the right files

- **Product scope/features/users:** append a dated amendment to `docs/PRD-[AppName]-MVP.md`, including reason, affected section, old→new behavior, and affected tasks.
- **Technology/architecture:** append an amendment to `docs/TechDesign-[AppName]-MVP.md` and record the decision in `docs/DECISIONS.md` (context, decision, rationale, alternatives, consequences, replaced ADR if any).
- **Acceptance criteria:** update the relevant task in `docs/TASK_BOARD.md`; notify Dev/QA if it is In Progress or In Review.
- **Project convention/pattern:** append to `docs/CONVENTIONS.md` and update `agent_docs/code_patterns.md` when relevant.
- **Recurring bug/test insight:** append the pattern, root cause, and prevention to `agent_docs/testing.md`.

Preserve the historical record: do not silently erase the previous decision or requirement. Use a dated amendment or explicit supersession.

## Check task impact

Check pending tasks for changes to scope, estimate, dependencies, or acceptance criteria. Ask before adding new backlog tasks. Update `PROJECT_STATE.md` risks/blockers where needed.

## Finish

Summarize changed files, task impact, and next step in Vietnamese. Keep amendments short but understandable without the original conversation.

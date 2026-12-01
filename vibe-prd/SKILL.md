---
name: vibe-prd
description: BA role - define product requirements: what to build, for whom, and why. Use for PRDs, product requirements, or MVP definition.
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Vibe Product Requirements (PRD)

Define the product scope, users, outcomes, and acceptance criteria. This is step 2 of the new-project workflow.

## Output language
Write questions, confirmations, the PRD, and all user-facing messages in Vietnamese. Keep paths, commands, IDs, and fixed schema values unchanged.

## Start

1. Read `docs/PROJECT_STATE.md` if present.
2. Read `docs/research-*.txt` if present and use its findings to tailor questions.
3. If a PRD already exists, ask whether to update it or create a new one.
4. State briefly that PRD work is starting and whether research is available.

## Gather requirements

Ask one question at a time. First establish the user's technical background: beginner/vibe-coder, developer, or intermediate.

Ask everyone for:
1. Product name.
2. Problem solved, in one sentence.
3. Launch goal.

For a beginner, also ask who will use it, the end-to-end user journey, 3–5 MVP features, future features, success metrics, desired product feel, and constraints (budget, timeline, technology). Use existing research to ask focused questions about users or competitors.

## Confirm before writing

Summarize the app, problem, users, must-have features, and launch goal in Vietnamese. Ask for corrections. Do not write a material assumption as if the user confirmed it.

## Create the PRD

After confirmation, write `docs/PRD-[AppName]-MVP.md` with:

- Product overview
- Target users
- Problem statement
- User journey
- MVP features and concise acceptance criteria
- Future/Phase 2 features
- Success metrics
- Design direction
- Technical considerations
- Constraints
- Definition of Done

Write the actual document in Vietnamese, even if this template or the source materials are in English.

## Finish

Update `docs/PROJECT_STATE.md` to show PRD complete and `TechDesign` as the next phase. Report the saved path in Vietnamese and recommend `/vibe-techdesign` next.

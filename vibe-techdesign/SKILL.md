---
name: vibe-techdesign
description: Tech lead role - design how to build an MVP from its PRD. Use for architecture, stack selection, or technical design.
allowed-tools: Read, Write, Glob, Grep, WebSearch, AskUserQuestion
---

# Vibe Technical Design

Choose and document a practical implementation approach based on the product requirements. This is step 3 of the new-project workflow.

## Output language
Ask questions, present recommendations, write the technical design and decisions, and report results in Vietnamese. Keep technology names, identifiers, commands, and source titles unchanged.

## Start

1. Read `docs/PROJECT_STATE.md` if present.
2. Read `docs/PRD-*.md` (required); if missing, direct the user to `/vibe-prd` first.
3. Read `docs/research-*.txt` if present.
4. Summarize the app and must-have features.

## Gather constraints

Ask one question at a time. Establish technical background: beginner/vibe-coder, developer, or intermediate.

For beginners, ask target platform, coding approach, monthly tools/hosting budget, launch timeline, main technical concern, tools already tried, the feature that must be reliable, and whether AI features are needed.

For developers, ask platform strategy, preferred stack, architecture pattern, database/auth/storage/queue choices, AI coding tool, development and test workflow, performance/scaling needs, security/compliance needs, and whether the product needs AI/LLM features.

Summarize the design direction and get confirmation before generating documents. Use web research for unstable or unclear technical facts.

## Create technical design

Write `docs/TechDesign-[AppName]-MVP.md` in Vietnamese with:

1. Recommended approach and rationale
2. 2–3 alternatives and trade-offs
3. Project setup and structure
4. Implementation plan per must-have feature
5. Database and storage overview
6. AI-assisted development strategy
7. Deployment plan
8. Cost estimate
9. Scaling path
10. Limitations and risks

Do not silently commit the user to options not confirmed in the requirements or conversation.

## Record decisions

Create or append ADRs in `docs/DECISIONS.md` for the selected stack, database, and deployment platform. Each ADR records date, context, decision, rationale, alternatives, and consequences; write its prose in Vietnamese.

## Finish

Update `docs/PROJECT_STATE.md`: mark research, PRD, and TechDesign complete; set AgentConfig as the next phase. Report the design and decision paths in Vietnamese and recommend `/vibe-agents`.

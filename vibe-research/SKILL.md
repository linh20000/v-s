---
name: vibe-research
description: BA role - research and validate an app idea or market before building. Use for idea validation, market research, or competitor analysis.
allowed-tools: Read, Write, Glob, Grep, WebSearch, WebFetch, AskUserQuestion
---

# Vibe Research

Research and validate an app idea before product definition. This is step 1 of the new-project workflow.

## Output language
Ask questions, present findings, and write generated research documents in Vietnamese. Keep product names, citations, URLs, technical terms, and file paths as written in their sources.

## Start

Read `docs/PROJECT_STATE.md` if present. If `docs/research-*.txt` exists, ask whether the user wants an update or a new research document.

## Define scope

Ask one question at a time. First establish technical background: beginner/vibe-coder, developer, or intermediate.

For a beginner, ask about the idea, ideal users, known alternatives, differentiation, essential features, target platforms, timeline, and budget.

For a developer, ask for the research topic and project context, the 3–5 questions to answer, the decisions the research will inform, scope boundaries, desired depth, preferred sources, technical constraints, and business context.

Summarize the research scope in Vietnamese and get confirmation before researching. Ask only questions whose answers would change the work.

## Research

Use web search when available and appropriate. Compare credible sources, competitors, market trends, user evidence, and constraints. Separate sourced facts from hypotheses and recommendations; cite sources and avoid inventing market numbers.

Write `docs/research-[AppName].txt` in Vietnamese, covering:

- Market overview
- Competitor analysis
- Target-user insights
- Potential differentiators
- Recommendations before building

## Finish

Create or update `docs/PROJECT_STATE.md`: mark research complete, set phase to PRD, and set `/vibe-prd` as the next step. Report the saved path and next step in Vietnamese.

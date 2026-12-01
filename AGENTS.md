# Codex Instructions

## Skill policy

For each request:

1. Inspect the active skill catalog and this repo's `.codex/skills/*/SKILL.md` files.
2. Match the task to all relevant skills; prefer domain-specific skills and skip unrelated ones.
3. Read each selected `SKILL.md` fully before acting. Read linked references when their trigger applies.
4. Follow the selected workflows and constraints. If none applies, use sound general practice. Never claim a skill was used unless you read it.
5. Plan, act, and verify as the task requires. Run tests/builds only when requested or required by the selected workflow.
6. Report the result and the skills actually used.

At task start, briefly state:

```text
Skills discovered: ...
Skills selected: ...
Reason: ...
```

Name only relevant skills, not the full catalog. A user may simply describe the task; select the skill from its description and the routing table below.

## Skill routing

| Task | Skill and use |
|---|---|
| Unsure of project state or next step | `vibe-workflow` — inspect project state and route to the next phase. |
| Validate an idea / market | `vibe-research` |
| Define product requirements | `vibe-prd` |
| Choose architecture and stack | `vibe-techdesign` |
| Create agent/project context files | `vibe-agents` |
| Break features into backlog tasks | `vibe-tasks` |
| Track progress and priorities | `vibe-pm` |
| Set up local environment or deploy | `vibe-devops` |
| Implement a backlog task | `vibe-build` |
| QA a completed task | `vibe-test` |
| Review a phase / enforce its quality gate | `vibe-review` |
| Change scope mid-project | `vibe-change-spec` |
| Update planning docs after new findings | `vibe-update-docs` |
| Plain Java, Maven/Gradle, packaging | `java-development` |
| Existing Spring Boot feature | `java-springboot` |
| JPA/Hibernate entities, queries, mappings | `java-hibernate-jpa` |
| Java unit tests (JUnit) | `java-junit` |
| Diagnose Java runtime/test failures | `java-debugging` |
| Javadoc | `java-docs` |
| Behavior-preserving refactor | `refactor` |
| Review current git changes | `code-review-expert`; use `code-review` for general file/PR review. |
| Learn a topic interactively | `sigma`; use `book-study` for learning from a specific book. |
| Compile sources into a linked wiki | `wiki-ingest` |
| Find or install a skill | `find-skills` |
| Create/update a Claude Code skill | `skill-forge`; use `skill-review` to audit an existing skill. |
| Read, analyze, or extract from Markdown | `read-md-files` — read the whole file, chunking if needed; edit only when asked. |
| Any PostgreSQL schema, SQL, migration, RLS, index, or performance/security task | `supabase-postgres-best-practices` — read before making changes; applies to PostgreSQL beyond Supabase. |
| Open-ended creative/product design | `brainstorming` — clarify intent and approach before implementation; a specific, fully directed small edit can proceed directly. |
| Create system/process diagrams | `archify` — select a native type: `architecture` (components), `workflow` (steps), `sequence` (interactions), `dataflow` (pipelines), `lifecycle` (states), `erd` (schema), `class` (types), `tree` (hierarchy), `timeline` (events), or `waterfall` (durations). For Mermaid, preserve meaning/topology but author a fresh Archify diagram. |
| Explain/diagram a branch diff, PR, or MR | `archify-pr` plus core `archify` — use the PR workflow and three-dot range pinned from `git merge-base`; cite source paths/lines and report evidence, never a risk verdict. |

### Special routing rules

- New project flow: `vibe-workflow → vibe-research → vibe-prd → vibe-techdesign → vibe-agents → vibe-tasks → vibe-devops (local) → [vibe-build → vibe-test → vibe-review per task] → vibe-devops (deploy)`. Use only the next relevant step; `vibe-pm` is available anytime.
- For repo architecture health (coupling, cycles, layer violations, complexity hotspots), use `archify` Code Analysis, not a manually authored diagram. For source-backed diagrams, inspect the repo and read Archify's Repository authoring reference. Deliver native diagrams through `finalize`; default output is `.archify/<type>-<slug>-<timestamp>/` unless the user specifies another path.
- Archify Explainers are not dashboards. Create one when asked; otherwise follow the skill's offer mode and never switch to proactive/always-on without explicit user instruction.
- For ordinary PR creation/summarization, `archify-pr` requires preflight and its materiality filter. Offer diagrams only for material architecture/flow/schema/API changes; stay silent for docs-only, formatting-only, tests-only, or small isolated edits. Attach only after user agreement/request or an explicitly enabled mode. If the core skill is missing, report it; do not install it yourself.

## Working conventions

- Reply in the user's language; default to Vietnamese when the user writes in Vietnamese. Use another language only when requested.
- For vibe-coding projects, read `docs/PROJECT_STATE.md` and `docs/TASK_BOARD.md` when present; resume the current phase/task instead of restarting the workflow.
- Keep work within the requested scope. Preserve existing stack and conventions. Do not silently change dependencies, public contracts, or database formats.
- Treat skill instructions as task-specific guidance; the user's request and higher-priority instructions still govern.

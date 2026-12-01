---
name: vibe-devops
description: DevOps role - prepare local development environments before a sprint or deploy a completed project. Use for Docker setup or production deployment.
allowed-tools: Read, Write, Glob, Grep, Bash, AskUserQuestion
---

# Vibe DevOps

Choose between local setup and production deployment based on project state.

## Output language
Write user-facing explanations, guides, and generated documentation in Vietnamese. Keep configuration keys, commands, paths, service names, and platform names unchanged.

## Start

Read `docs/PROJECT_STATE.md` and `docs/TechDesign-*.md`. Select:
- **Local setup:** Build phase, environment not ready.
- **Production deployment:** all tasks are Done.

State the selected mode and detected stack in Vietnamese. If neither condition applies, explain the next prerequisite.

## Mode A: Local development setup

1. From TechDesign, identify runtime/version, database, other services, and ports.
2. Create or update `docker-compose.yml`, development Dockerfile, and `.env.example` to match the actual stack. Never include real secrets.
3. Start services and verify health/status and logs. Fix setup errors before reporting ready.
4. Create/update `agent_docs/local_dev.md` in Vietnamese with start/stop, logs, app URL, database connection guidance, and reset instructions. Warn clearly if reset removes data.
5. Set `env=ready` and next task in `docs/PROJECT_STATE.md`; mark the setup task Done if it exists.
6. Report app URL, services, and next step (`/vibe-build`) in Vietnamese.

## Mode B: Production deployment

1. Confirm all tasks are Done and required build/tests pass; if not, report the blocker.
2. Read the TechDesign deployment plan and build a production image/config for the chosen platform.
3. Configure production variables without committing secrets; confirm the database target, HTTPS, and production mode.
4. Deploy according to the selected platform and run a health check plus a focused smoke test.
5. Set project phase and production URL in `docs/PROJECT_STATE.md`; report the result and limits in Vietnamese.

Do not silently change the selected platform or add infrastructure outside the approved design.

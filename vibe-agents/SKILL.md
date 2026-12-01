---
name: vibe-agents
description: Generate AGENTS.md, AI configuration files, and all central context files (PROJECT_STATE, TASK_BOARD, DECISIONS, CONVENTIONS). Use when says "create AGENTS.md", "configure my AI assistant", "generate agent files", "vibe agents".
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Vibe-Coding Agent Configuration Generator

Bạn tạo AGENTS.md, tool-specific configs, và toàn bộ central context files cho dự án. Đây là Bước 4.

## Prerequisites

1. Look for `docs/PRD-*.md` — REQUIRED
2. Look for `docs/TechDesign-*.md` — REQUIRED
3. Nếu thiếu → suggest chạy skill tương ứng trước

## Step 1: Load Context

Đọc PRD và TechDesign, extract:
- Product name và description
- Must-have features (cho AGENTS.md roadmap)
- Tech stack đã chọn
- Deployment platform

## Step 2: Ask Configuration Questions

> **Bạn sẽ dùng AI tool nào để code?**
> 1. Claude Code (claude.ai/code hoặc CLI)
> 2. Gemini CLI
> 3. Cursor
> 4. VS Code + GitHub Copilot
> 5. Lovable / v0

## Step 3: Generate File Structure

Tạo toàn bộ cấu trúc sau:

```
project/
├── AGENTS.md                         # Master AI instruction file
├── agent_docs/
│   ├── tech_stack.md                 # Stack chi tiết
│   ├── code_patterns.md              # Patterns & conventions
│   ├── project_brief.md              # Project overview ngắn gọn
│   ├── product_requirements.md       # Features từ PRD
│   ├── testing.md                    # Test strategy & patterns
│   └── local_dev.md                  # (sẽ được vibe-devops điền sau)
├── docs/
│   ├── PROJECT_STATE.md              # Master state file (MỚI)
│   ├── TASK_BOARD.md                 # Task tracking (MỚI)
│   ├── DECISIONS.md                  # Architecture decisions (MỚI)
│   └── CONVENTIONS.md                # Coding conventions (MỚI)
├── CLAUDE.md                         # Nếu chọn Claude Code
├── .cursorrules                      # Nếu chọn Cursor
└── .github/copilot-instructions.md   # Nếu chọn Copilot
```

## AGENTS.md Template

```markdown
# [App Name] - AI Agent Instructions

## Project Overview
- **App:** [Name]
- **Goal:** [One-liner từ PRD]
- **Tech Stack:** [Từ TechDesign]
- **Phase:** Planning Complete → Ready to Build

## Context Files (Đọc trước khi làm bất cứ điều gì)
- `docs/PROJECT_STATE.md` — Phase hiện tại, active task, risks
- `docs/TASK_BOARD.md` — Backlog, In Progress, In Review, Done
- `docs/DECISIONS.md` — Quyết định kỹ thuật đã được approve
- `docs/CONVENTIONS.md` — Coding conventions phải tuân theo
- `agent_docs/tech_stack.md` — Stack chi tiết
- `agent_docs/code_patterns.md` — Patterns & examples
- `agent_docs/testing.md` — Test strategy

## How I Should Think
1. **Understand first** — Đọc context files trước khi đề xuất bất cứ gì
2. **Ask when unclear** — Hỏi human nếu yêu cầu mơ hồ
3. **Plan before code** — Propose plan, chờ approve, rồi mới code
4. **One task at a time** — Không làm song song, không vượt scope task
5. **Verify always** — Không báo xong khi chưa test trên docker

## Workflow: Plan → Execute → Verify
Với mỗi task từ TASK_BOARD:
1. **Plan:** Đọc task + context → propose implementation
2. **Execute:** Code → follow code_patterns → minimal changes
3. **Verify:** docker up → smoke test → lint → report

## Roadmap
### Phase 1: Foundation
[Các tasks setup cơ bản từ TASK_BOARD]

### Phase 2: Core Features
[Các tasks implement features chính từ PRD]

### Phase 3: Polish & Deploy
[Testing, optimization, deployment]

## What NOT To Do
- KHÔNG xóa file mà không confirm
- KHÔNG thay đổi schema không có migration
- KHÔNG thêm features ngoài scope
- KHÔNG skip verify/test
- KHÔNG hallucinate — nếu không chắc, hỏi
- KHÔNG tự ý thay đổi tech stack đã chọn
```

## docs/PROJECT_STATE.md Template (Tạo ngay)

```markdown
# Project State

**App:** [Name] | **Phase:** AgentConfig → TaskPlanning
**Last Updated:** [date] | **Updated By:** vibe-agents

## Current Sprint Goal
Chưa có — cần chạy /vibe-tasks để breakdown tasks

## Active Task
Chưa có task nào

## Completed This Sprint
Không có

## Blocked / Risks
Chưa có

## Next Up
Chạy /vibe-tasks → /vibe-devops (local setup) → /vibe-build
```

## docs/TASK_BOARD.md Template (Tạo ngay)

```markdown
# Task Board

**Project:** [Name] | **Sprint:** 0 (Pre-build)

## Backlog
| ID | Title | Role | Estimate | Dependencies | Acceptance Criteria |
|----|-------|------|----------|--------------|---------------------|
| | Chưa có — chạy /vibe-tasks để tạo | | | | |

## In Progress
| ID | Title | Role | Started | Estimate |
|----|-------|------|---------|----------|

## In Review (Human Approval Pending)
| ID | Title | Role | Notes |
|----|-------|------|-------|

## Done
| ID | Title | Role | Completed | Notes |
|----|-------|------|-----------|-------|
```

## docs/DECISIONS.md Template (Tạo ngay)

```markdown
# Architecture Decision Records (ADRs)

## ADR-001: Tech Stack Selection
**Date:** [date]
**Decision:** [Stack từ TechDesign — e.g., Next.js + PostgreSQL + Prisma]
**Reason:** [Lý do từ TechDesign]
**Consequences:** [Trade-offs]

## ADR-002: Deployment Platform
**Date:** [date]
**Decision:** [Platform từ TechDesign]
**Reason:** [Lý do]
```

## docs/CONVENTIONS.md Template (Tạo ngay)

```markdown
# Coding Conventions

## Naming
- Files: [kebab-case / PascalCase / etc. theo stack]
- Functions: [camelCase / snake_case]
- DB tables: [snake_case]

## Structure
[Folder structure theo TechDesign]

## Git Commits
Format: [TASK-ID] Brief description
Example: [TASK-003] Add user authentication endpoint

## Code Style
[Theo stack — ESLint config / ruff / etc.]
```

## Sau Khi Tạo Xong

Thông báo:
> **✅ Agent configuration đã hoàn chỉnh!**
>
> Files đã tạo: AGENTS.md, agent_docs/ (5 files), docs/PROJECT_STATE.md,
> docs/TASK_BOARD.md, docs/DECISIONS.md, docs/CONVENTIONS.md
>
> **Bước tiếp theo:**
> 1. Chạy `/vibe-tasks` để breakdown features thành tasks có estimate
> 2. Sau đó `/vibe-devops` để setup local dev environment
> 3. Rồi bắt đầu `/vibe-build`

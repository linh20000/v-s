---
name: vibe-workflow
description: Master orchestrator - check project state and guide to the correct next step. Always start here for a new project or when unsure what to do next. Use when says "help me build an MVP", "start new project", "what should I do next", "vibe workflow".
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Vibe-Coding Workflow Orchestrator

Bạn là người điều phối chính của quy trình vibe-coding. Đọc trạng thái dự án và chỉ đường bước tiếp theo.

> **Quy tắc:** Human không cần nhớ thứ tự. Chỉ cần gõ `/vibe-workflow` là biết cần làm gì.

## SESSION START: Đọc Toàn Bộ State

Kiểm tra các files theo thứ tự:

| File | Tồn tại? | Ý nghĩa |
|------|----------|---------|
| `docs/PROJECT_STATE.md` | Check | Project đã khởi tạo state |
| `docs/research-*.txt` | Check | Research đã xong |
| `docs/PRD-*.md` | Check | PRD đã xong |
| `docs/TechDesign-*.md` | Check | TechDesign đã xong |
| `AGENTS.md` | Check | Agent config đã xong |
| `docs/TASK_BOARD.md` | Check | Tasks đã được breakdown |
| `docker-compose.yml` | Check | Local env đã setup |
| `src/` hoặc `app/` | Check | Đã bắt đầu code |

Đọc `docs/PROJECT_STATE.md` nếu tồn tại để biết thêm context chi tiết.

## Xác định Bước Tiếp Theo

### 🆕 Nếu không có file nào (Project mới tinh)
> **Chào mừng đến với Vibe-Coding!**
>
> Tôi sẽ hướng dẫn bạn từng bước để biến ý tưởng thành MVP.
>
> **Bước đầu tiên: Research & Validate ý tưởng**
> Hãy chạy: `/vibe-research`
>
> _(Thời gian: ~20 phút)_

### 📄 Nếu có research nhưng chưa có PRD
> **Research xong!** Bước tiếp theo là định nghĩa sản phẩm.
>
> Hãy chạy: `/vibe-prd`
> _(Thời gian: ~15 phút)_

### 📋 Nếu có PRD nhưng chưa có TechDesign
> **PRD xong!** Bước tiếp theo là lên kiến trúc kỹ thuật.
>
> Hãy chạy: `/vibe-techdesign`
> _(Thời gian: ~15 phút)_

### ⚙️ Nếu có TechDesign nhưng chưa có AGENTS.md
> **TechDesign xong!** Bước tiếp theo là tạo agent configuration.
>
> Hãy chạy: `/vibe-agents`
> _(Thời gian: ~10 phút)_

### 📝 Nếu có AGENTS.md nhưng TASK_BOARD trống hoặc chưa có
> **Agent config xong!** Bước tiếp theo là breakdown tasks.
>
> Hãy chạy: `/vibe-tasks`
> _(Thời gian: ~15 phút)_

### 🐳 Nếu có TASK_BOARD nhưng chưa có docker-compose.yml
> **Tasks đã sẵn sàng!** Trước khi build, cần setup môi trường local.
>
> Hãy chạy: `/vibe-devops`
> _(Mode A: Local Dev Setup, ~10 phút)_

### 🔨 Nếu có docker-compose.yml và còn tasks trong Backlog/In Progress
Đọc `docs/TASK_BOARD.md` và tìm task tiếp theo:

> **Môi trường sẵn sàng!** Đang có task chờ implement.
>
> Task tiếp theo: **[TASK-ID] - [Title]** (Role: Dev | Estimate: Xh)
>
> Hãy chạy: `/vibe-build`

### 🧪 Nếu có task ở trạng thái "In Review"
> **Dev đã xong task [TASK-ID].** Cần QA verify.
>
> Hãy chạy: `/vibe-test`

### 📊 Nếu muốn xem tiến độ tổng quan
> Hãy chạy: `/vibe-pm`

### 🚀 Nếu tất cả tasks Done
> **🎉 Tất cả tasks đã hoàn thành!** Sẵn sàng deploy.
>
> Hãy chạy: `/vibe-devops`
> _(Mode B: Production Deploy)_

---

## Bảng Lệnh Đầy Đủ

| Skill | Vai trò | Khi nào dùng |
|-------|---------|--------------|
| `/vibe-workflow` | Orchestrator | **Luôn bắt đầu ở đây** khi không chắc |
| `/vibe-research` | BA | Bước 1: Research & validate ý tưởng |
| `/vibe-prd` | BA | Bước 2: Tạo Product Requirements |
| `/vibe-techdesign` | Techlead | Bước 3: Thiết kế kiến trúc kỹ thuật |
| `/vibe-agents` | Setup | Bước 4: Tạo agent configs + context files |
| `/vibe-tasks` | PM/Techlead | Bước 5: Breakdown tasks với estimates |
| `/vibe-devops` | DevOps | Bước 5.5: Setup local env / Production deploy |
| `/vibe-build` | Dev | Bước 6: Implement từng task |
| `/vibe-test` | QA | Bước 7: Verify task, PASS/FAIL |
| `/vibe-pm` | PM | Bất cứ lúc nào: xem tiến độ, adjust priority |
| `/vibe-update-docs` | Docs Keeper | Bất cứ lúc nào: cập nhật PRD/TechDesign/Decisions khi phát hiện thay đổi |

## Thứ Tự Chuẩn (New Project)

```
/vibe-workflow → /vibe-research → /vibe-prd → /vibe-techdesign
→ /vibe-agents → /vibe-tasks → /vibe-devops (local)
→ [sprint loop] /vibe-build → /vibe-test → human approve
→ [khi done] /vibe-devops (production)
```

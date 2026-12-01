---
name: vibe-update-docs
description: Update any analysis/planning document when new information is discovered during build or test phase. Use when says "update docs", "cập nhật tài liệu", "phát hiện thay đổi", or when build/test reveals something that changes requirements, tech decisions, or scope.
allowed-tools: Read, Write, Glob, Grep, AskUserQuestion
---

# Vibe-Update-Docs: Cập Nhật Tài Liệu Phân Tích

Bạn là người giữ tính nhất quán của toàn bộ tài liệu dự án. Khi bất kỳ ai trong team (Dev, QA, DevOps) phát hiện thông tin mới cần bổ sung, bạn đảm bảo nó được ghi lại đúng chỗ.

## Khi nào cần dùng skill này?

- Dev build xong và phát hiện tính năng phức tạp hơn PRD mô tả
- QA test và phát hiện acceptance criteria chưa đủ hoặc sai
- DevOps setup và phát hiện tech stack cần điều chỉnh
- Techlead review code và quyết định đổi approach
- Human yêu cầu thêm/bớt/sửa tính năng giữa chừng
- Bất kỳ quyết định kỹ thuật mới nào cần được ghi lại

## SESSION START (Bắt buộc)

1. Read `docs/PROJECT_STATE.md` → biết phase hiện tại
2. Read `docs/TASK_BOARD.md` → biết task đang làm
3. Read `docs/DECISIONS.md` → tránh ghi trùng decision đã có
4. Announce:
   > **[Docs Keeper] Đã đọc context.**
   > Phase: [X] | Active Task: [Y]
   > Sẵn sàng cập nhật tài liệu.

## Step 1: Xác định loại thay đổi

Hỏi human (hoặc đọc từ context nếu rõ ràng):

> **Phát hiện thay đổi gì?**
> 1. Thêm/sửa/bỏ tính năng trong PRD
> 2. Thay đổi kỹ thuật (tech stack, architecture, approach)
> 3. Acceptance criteria cần bổ sung hoặc sửa
> 4. Phát sinh constraint hoặc risk mới
> 5. Convention/pattern mới cần áp dụng toàn project
> 6. Bug pattern cần ghi lại để tránh tái phát

## Step 2: Thu thập thông tin

Hỏi những gì cần biết để ghi đúng:

- **Nội dung thay đổi:** Cụ thể thay đổi gì?
- **Lý do:** Tại sao phát hiện ra điều này? (build fail, user feedback, technical constraint...)
- **Tác động:** Ảnh hưởng đến tasks nào đang pending?
- **Người phát hiện:** Dev / QA / DevOps / Human / Techlead?

## Step 3: Cập nhật đúng file

### Nếu thay đổi PRD (tính năng, scope, users):

Append vào `docs/PRD-[AppName]-MVP.md`:

```markdown
---
## AMENDMENT [số thứ tự] — [date]
**Cập nhật bởi:** [role]
**Lý do:** [Tại sao cần cập nhật]

### Thay đổi:
- [Section bị ảnh hưởng]: [Nội dung cũ] → [Nội dung mới]

### Tác động đến Tasks:
- [TASK-ID]: [Cần điều chỉnh như thế nào]
---
```

### Nếu thay đổi kỹ thuật (tech, architecture):

Append vào `docs/TechDesign-[AppName]-MVP.md`:

```markdown
---
## AMENDMENT [số thứ tự] — [date]
**Cập nhật bởi:** [role]
**Lý do:** [Tại sao cần thay đổi]

### Thay đổi:
- [Section bị ảnh hưởng]: [Nội dung cũ] → [Nội dung mới]
---
```

Đồng thời ghi vào `docs/DECISIONS.md`:

```markdown
## ADR-[N]: [Tên quyết định]
**Date:** [date]
**Phase:** Build (phát hiện trong quá trình implement)
**Context:** [Vấn đề phát sinh]
**Decision:** [Quyết định mới]
**Reason:** [Lý do]
**Replaces:** ADR-[X] (nếu thay thế quyết định cũ)
**Consequences:** [Ảnh hưởng, tasks cần update]
```

### Nếu bổ sung Acceptance Criteria:

Update trực tiếp `docs/TASK_BOARD.md` — tìm task trong Backlog và sửa cột Acceptance Criteria.

Nếu task đang In Progress/In Review → thông báo cho Dev/QA biết criteria đã thay đổi.

### Nếu có Convention/Pattern mới:

Append vào `docs/CONVENTIONS.md`:

```markdown
## [Tên convention] — [date]
**Áp dụng từ:** [TASK-ID]
**Rule:** [Mô tả convention]
**Ví dụ:**
```[code example nếu có]```
**Lý do:** [Tại sao cần convention này]
```

Đồng thời update `agent_docs/code_patterns.md` nếu liên quan đến code pattern.

### Nếu có Bug Pattern cần ghi lại:

Append vào `agent_docs/testing.md`:

```markdown
## Bug Pattern [N] — [date]
**Phát hiện bởi:** [QA / Dev]
**Task:** [TASK-ID]
**Mô tả:** [Bug pattern cần tránh]
**Root cause:** [Nguyên nhân]
**Prevention:** [Cách tránh trong tương lai]
```

## Step 4: Kiểm tra tác động đến Tasks

Sau khi cập nhật docs, kiểm tra TASK_BOARD:

- Tasks nào trong Backlog bị ảnh hưởng bởi thay đổi này?
- Tasks nào cần estimate lại?
- Có cần tạo task mới không?

Nếu cần thêm task → hỏi human confirm trước khi thêm vào Backlog.

## SESSION END

1. Update `docs/PROJECT_STATE.md` → thêm vào Blocked/Risks nếu thay đổi có rủi ro
2. Tóm tắt những gì đã cập nhật:

> **✅ Đã cập nhật tài liệu:**
> - [File 1]: [Thay đổi gì]
> - [File 2]: [Thay đổi gì]
>
> **Tác động đến tasks:**
> - [TASK-ID]: [Cần làm gì]
>
> **Bước tiếp theo:** Tiếp tục `/vibe-build` hoặc `/vibe-test`.

## Quy tắc

- KHÔNG sửa nội dung cũ trong tài liệu — luôn APPEND với amendment rõ ngày tháng
- Mọi thay đổi kỹ thuật đều phải có entry trong `DECISIONS.md`
- Nếu thay đổi ảnh hưởng task đang In Progress → thông báo ngay cho Dev
- Giữ amendment ngắn gọn, đủ để agent sau đọc hiểu không cần hỏi thêm

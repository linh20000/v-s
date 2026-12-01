# Bản đồ sử dụng Skills trong Codex

Tài liệu này mô tả các skill hiện có trong workspace. Gọi skill bằng tên `/tên-skill` nếu giao diện hỗ trợ slash command; nếu không, yêu cầu Codex bằng ngôn ngữ tự nhiên và nêu tên skill. Ví dụ: “Dùng `vibe-workflow` kiểm tra dự án và cho biết bước tiếp theo.”

## Chọn nhanh theo nhu cầu

| Nhu cầu | Skill nên dùng |
|---|---|
| Chưa rõ bắt đầu từ đâu hoặc dự án đang ở bước nào | `vibe-workflow` |
| Đánh giá ý tưởng, người dùng, đối thủ và thị trường | `vibe-research` |
| Viết yêu cầu sản phẩm và tiêu chí nghiệm thu | `vibe-prd` |
| Chọn kiến trúc, công nghệ, cấu trúc hệ thống | `vibe-techdesign` |
| Tạo hướng dẫn cho agent và tài liệu trạng thái dự án | `vibe-agents` |
| Chia tính năng thành task và lập backlog | `vibe-tasks` |
| Xem tiến độ, ưu tiên và việc tiếp theo | `vibe-pm` |
| Cài môi trường local hoặc triển khai | `vibe-devops` |
| Thực thi một task đã có trong backlog | `vibe-build` |
| Kiểm tra task sau khi code | `vibe-test` |
| Review chất lượng và tìm lỗi trong code | `vibe-review` hoặc `code-review` (nếu có trong cấu hình Codex hiện tại) |
| Thay đổi phạm vi hoặc yêu cầu giữa chừng | `vibe-change-spec` |
| Cập nhật PRD/TechDesign/decision khi phát hiện thông tin mới | `vibe-update-docs` |
| Viết Java thuần, Maven/Gradle, cấu trúc và idiom | `java-development` |
| Làm tính năng trong dự án Spring Boot đang có | `java-springboot` |
| Entity, mapping, truy vấn và vấn đề Hibernate/JPA | `java-hibernate-jpa` |
| Viết hoặc sửa unit test Java với JUnit | `java-junit` |
| Điều tra exception, lỗi runtime, test fail Java | `java-debugging` |
| Viết hoặc cải thiện Javadoc | `java-docs` |
| Refactor nhỏ, giữ nguyên hành vi bên ngoài | `refactor` |

## Luồng chuẩn cho dự án mới

```text
vibe-workflow
  → vibe-research
  → vibe-prd
  → vibe-techdesign
  → vibe-agents
  → vibe-tasks
  → vibe-devops (chuẩn bị môi trường local)
  → lặp theo task: vibe-build → vibe-test → vibe-review
  → vibe-devops (triển khai khi sẵn sàng)
```

`vibe-workflow` là điểm vào khi chưa biết trạng thái. Skill này kiểm tra tài liệu hiện có để chọn bước kế tiếp, nên không cần chạy lại toàn bộ quy trình nếu dự án đã bắt đầu.

### Vai trò từng chặng

1. **Khám phá:** `vibe-research` xác thực vấn đề và ý tưởng.
2. **Đặc tả:** `vibe-prd` định nghĩa sản phẩm cần làm gì, cho ai và điều kiện thành công.
3. **Thiết kế:** `vibe-techdesign` xác định cách xây dựng.
4. **Thiết lập ngữ cảnh:** `vibe-agents` tạo `AGENTS.md` và các file state/context theo cấu hình skill.
5. **Lập kế hoạch:** `vibe-tasks` phân rã yêu cầu thành task có thứ tự/ước lượng.
6. **Môi trường:** `vibe-devops` chuẩn bị môi trường phát triển local.
7. **Thực thi:** `vibe-build` làm từng task; `vibe-test` kiểm tra; `vibe-review` rà soát chất lượng.
8. **Phát hành:** `vibe-devops` xử lý triển khai khi backlog hoàn tất và đã sẵn sàng.

## Luồng làm việc thường ngày

| Tình huống | Cách phối hợp |
|---|---|
| Bắt đầu phiên làm việc | `vibe-workflow` hoặc `vibe-pm` để đọc trạng thái và chọn task |
| Làm một task | `vibe-build` → `vibe-test` → `vibe-review` |
| QA phát hiện tiêu chí sai/thiếu | `vibe-update-docs`, sau đó cập nhật task/đặc tả liên quan |
| Người dùng đổi phạm vi | `vibe-change-spec` trước khi sửa các tài liệu hoặc code bị ảnh hưởng |
| Chỉ cần refactor code hiện có | `refactor`; nếu thay đổi ở Java thì phối hợp `java-development` hoặc `java-springboot` |
| Task bị lỗi Java khó hiểu | `java-debugging`; sau khi tìm nguyên nhân dùng skill theo lớp code để sửa |

## Bản đồ skill Java

```text
Loại dự án
├─ Java thuần                 → java-development
├─ Spring Boot                → java-springboot
│  └─ ORM/entity/query JPA    → java-hibernate-jpa
├─ Unit test Java             → java-junit
├─ Lỗi runtime/test           → java-debugging
├─ Javadoc                    → java-docs
└─ Cải thiện cấu trúc an toàn → refactor
```

Có thể kết hợp nhiều skill khi task chạm nhiều lớp. Ví dụ: thêm endpoint Spring Boot có lưu dữ liệu và unit test thì dùng `java-springboot`, `java-hibernate-jpa` nếu có mapping/query, và `java-junit` cho test. Với task theo quy trình backlog, dùng thêm `vibe-build`/`vibe-test` để quản lý trạng thái task.

## Cách yêu cầu Codex

Hãy nêu **mục tiêu + skill (nếu biết) + phạm vi + cách xác nhận hoàn tất**. Ví dụ:

- “Dùng `vibe-workflow` đọc trạng thái repo và đề xuất bước kế tiếp.”
- “Dùng `vibe-build` triển khai task đăng nhập trong TASK_BOARD; giữ nguyên các dependency hiện tại.”
- “Dùng `java-springboot` thêm phân trang cho endpoint danh sách đơn hàng, theo cấu trúc đang có.”
- “Dùng `java-debugging` tìm nguyên nhân test `OrderServiceTest` bị lỗi và sửa lỗi.”
- “Dùng `vibe-change-spec` cập nhật phạm vi: thêm xuất CSV cho báo cáo.”

Nếu chưa biết tên skill, mô tả công việc bằng ngôn ngữ tự nhiên; Codex có thể chọn skill phù hợp từ phần mô tả skill đã được cài trong phiên.

## Phạm vi và lưu ý

- Bản đồ được lập từ các file `SKILL.md` có trong workspace: nhóm `vibe-*`, `java-*` và `refactor`.
- Danh mục skill trong phiên Codex có thể rộng hơn workspace này. Các mục ghi rõ “nếu có” chỉ dùng khi skill đó thực sự được cài/hiển thị trong phiên.
- Skill là hướng dẫn quy trình/chuyên môn; nó không thay thế yêu cầu cụ thể, quyền truy cập công cụ, hoặc quy tắc của repo.
- Với thay đổi code, nêu rõ nếu bạn muốn Codex chạy kiểm tra. Chỉ yêu cầu chạy test/build khi đó là điều bạn muốn xác minh.

# Hướng dẫn Codex và bản đồ skills

## Cách dùng skills trong repo này

- Trước khi bắt đầu việc lớn hoặc khi chưa rõ trạng thái dự án, đọc trạng thái repo và chọn skill phù hợp theo bản đồ bên dưới.
- Khi một skill phù hợp được cài/khả dụng trong phiên, hãy dùng skill đó và đọc `SKILL.md` của nó để theo đúng quy trình. Skills của project nằm tại `.codex/skills/<tên-skill>/SKILL.md`; quét thư mục này để lập bản đồ skill trong repo.
- Nếu skill không khả dụng như một skill có thể gọi trong phiên, đọc hướng dẫn `SKILL.md` tương ứng trong repo nếu cần và tiếp tục theo yêu cầu của người dùng; không khẳng định đã kích hoạt skill nếu chưa có.
- Không chạy toàn bộ quy trình cho một yêu cầu nhỏ. Chọn các skill liên quan trực tiếp, phối hợp với yêu cầu hiện tại và quy tắc của repo.
- Không tự chạy test/build trừ khi người dùng yêu cầu xác minh hoặc đó là điều kiện rõ ràng trong task/skill đang áp dụng.

## Chính sách khám phá và thực thi Skills (bắt buộc)

Trước khi xử lý mỗi yêu cầu của người dùng:

1. Xem danh mục Skills hiện có trong phiên Codex.
2. Xác định lĩnh vực kỹ thuật và loại công việc của yêu cầu.
3. Đối chiếu tên và mô tả skill để tìm skill phù hợp.
4. Chọn tất cả skill liên quan; có thể phối hợp nhiều skill khi cần.
5. Đọc đầy đủ `SKILL.md` của từng skill đã chọn trước khi bắt đầu thực hiện.
6. Làm theo quy trình, giới hạn và tài liệu tham chiếu của các skill đó khi liên quan.

### Quy tắc chọn skill

- Ưu tiên skill chuyên biệt theo lĩnh vực hơn cách làm tổng quát.
- Không đọc skill không liên quan.
- Nếu không có skill phù hợp, tiếp tục theo yêu cầu và thực hành kỹ thuật phù hợp.
- Không nói đã dùng skill nếu chưa đọc `SKILL.md` của skill đó.
- Nếu skill dẫn tới tài liệu tham chiếu bổ sung, đọc tài liệu đó khi cần cho công việc.
- Chưa bắt đầu sửa đổi/triển khai cho đến khi hoàn tất bước khám phá và đọc skill.

### Trình tự xử lý

`DISCOVER → ANALYZE → SELECT → READ → PLAN → IMPLEMENT → VERIFY → REPORT`

- **DISCOVER:** xem danh mục skill có sẵn.
- **ANALYZE:** hiểu yêu cầu và miền kỹ thuật.
- **SELECT:** chọn skill phù hợp theo bản đồ bên dưới và danh mục thực tế của phiên.
- **READ:** đọc toàn bộ `SKILL.md` của từng skill đã chọn.
- **PLAN:** xác định cách thực hiện theo skill và phạm vi yêu cầu.
- **IMPLEMENT:** thực hiện theo hướng dẫn đã đọc.
- **VERIFY:** kiểm tra phù hợp với task và skill; chạy test/build khi người dùng yêu cầu hoặc khi quy trình áp dụng yêu cầu.
- **REPORT:** tóm tắt kết quả và nêu các skill thực sự đã dùng.

### Minh bạch khi bắt đầu

Ở đầu mỗi task, báo ngắn gọn:

```text
Skills discovered: [các skill liên quan trong danh mục]
Skills selected: [các skill sẽ dùng]
Reason: [lý do chọn]
```

Không in toàn bộ danh mục skill; chỉ nêu các skill liên quan. Nếu không có skill phù hợp, nêu rõ điều đó và tiếp tục bằng thực hành kỹ thuật tổng quát.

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
| Review chất lượng và tìm lỗi trong code | `vibe-review`; dùng `code-review` nếu skill đó có trong phiên |
| Review các thay đổi git hiện tại theo góc nhìn senior engineer | `code-review-expert` |
| Thay đổi phạm vi hoặc yêu cầu giữa chừng | `vibe-change-spec` |
| Cập nhật PRD/TechDesign/decision khi phát hiện thông tin mới | `vibe-update-docs` |
| Viết Java thuần, Maven/Gradle, cấu trúc và idiom | `java-development` |
| Làm tính năng trong dự án Spring Boot đang có | `java-springboot` |
| Entity, mapping, truy vấn và vấn đề Hibernate/JPA | `java-hibernate-jpa` |
| Viết hoặc sửa unit test Java với JUnit | `java-junit` |
| Điều tra exception, lỗi runtime, test fail Java | `java-debugging` |
| Viết hoặc cải thiện Javadoc | `java-docs` |
| Refactor nhỏ, giữ nguyên hành vi bên ngoài | `refactor` |
| Học/chinh phục một chủ đề theo lộ trình tương tác | `sigma` |
| Đọc sách có hệ thống, ghi chú, ôn tập hoặc tự kiểm tra | `book-study` |
| Tìm skill phù hợp hoặc tìm skill để cài | `find-skills` |
| Tạo hoặc cải thiện skill cho Claude Code | `skill-forge` |
| Đánh giá cấu trúc và chất lượng skill Claude Code | `skill-review` |
| Tổ chức bài viết/tài liệu thành wiki có liên kết | `wiki-ingest` |
| Thiết kế, truy vấn, migration, bảo mật hoặc tối ưu PostgreSQL | `supabase-postgres-best-practices` |
| Trao đổi để làm rõ lựa chọn trước khi bắt đầu công việc sáng tạo | `brainstorming` |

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

`vibe-workflow` là điểm vào khi chưa biết trạng thái. Hãy để nó kiểm tra tài liệu hiện có và chọn bước kế tiếp, thay vì khởi động lại quy trình từ đầu.

### Vai trò từng chặng

1. **Khám phá:** `vibe-research` xác thực vấn đề và ý tưởng.
2. **Đặc tả:** `vibe-prd` định nghĩa sản phẩm cần làm gì, cho ai và điều kiện thành công.
3. **Thiết kế:** `vibe-techdesign` xác định cách xây dựng.
4. **Thiết lập ngữ cảnh:** `vibe-agents` tạo `AGENTS.md` và tài liệu trạng thái/context theo cấu hình skill. Khi chạy trong repo này, đọc file hiện có và cập nhật có chọn lọc; không ghi đè hướng dẫn đang dùng.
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
| Người dùng đổi phạm vi | `vibe-change-spec` trước khi sửa tài liệu hoặc code bị ảnh hưởng |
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

Có thể phối hợp nhiều skill khi task chạm nhiều lớp. Ví dụ: thêm endpoint Spring Boot có lưu dữ liệu và unit test thì dùng `java-springboot`, `java-hibernate-jpa` nếu có mapping/query, và `java-junit` cho test. Với task theo backlog, phối hợp thêm `vibe-build`/`vibe-test` để quản lý trạng thái task.

## Cách yêu cầu Codex

Nêu **mục tiêu + skill (nếu biết) + phạm vi + cách xác nhận hoàn tất**. Ví dụ:

- “Dùng `vibe-workflow` đọc trạng thái repo và đề xuất bước kế tiếp.”
- “Dùng `vibe-build` triển khai task đăng nhập trong TASK_BOARD; giữ nguyên các dependency hiện tại.”
- “Dùng `java-springboot` thêm phân trang cho endpoint danh sách đơn hàng, theo cấu trúc đang có.”
- “Dùng `java-debugging` tìm nguyên nhân test `OrderServiceTest` bị lỗi và sửa lỗi.”
- “Dùng `vibe-change-spec` cập nhật phạm vi: thêm xuất CSV cho báo cáo.”

Người dùng cũng có thể chỉ mô tả mục tiêu bằng ngôn ngữ tự nhiên; chọn skill phù hợp từ danh mục đã cài/khả dụng.

## Skills theo miền bổ sung

- **Học tập:** `sigma` hướng dẫn học tương tác; `book-study` chuyên cho việc đọc và ôn sách.
- **Quản lý tri thức:** `wiki-ingest` biên soạn nguồn thành wiki; `find-skills` tìm/cài skill phù hợp.
- **Phát triển skills:** `skill-forge` tạo/cải thiện skill Claude Code; `skill-review` kiểm tra chất lượng skill.
- **Cơ sở dữ liệu:** `supabase-postgres-best-practices` áp dụng cho mọi công việc PostgreSQL, không chỉ Supabase; đọc skill trước khi sửa schema, SQL, migration, RLS, index hoặc điều tra hiệu năng/bảo mật.
- **Review:** `code-review-expert` rà soát thay đổi hiện tại; `vibe-review` là cổng review theo phase của quy trình vibe-coding; `code-review` dùng theo phạm vi mô tả skill khi nó có trong phiên.
- **Brainstorming:** dùng khi công việc cần khám phá lựa chọn/định hình giải pháp; với yêu cầu sửa cụ thể, rõ ràng thì không cần kéo dài trao đổi.

## Phạm vi

- Bản đồ này phản ánh các skill có `SKILL.md` trong `.codex/skills/` của repo. Khi repo được cập nhật thêm skill, hãy quét lại thư mục này và cập nhật bảng cùng mục liên quan.
- Các skill khác có thể tồn tại trong phiên Codex. Chỉ đề xuất hoặc gọi chúng khi xác nhận chúng khả dụng.
- Skill cung cấp quy trình/chuyên môn; nó không thay thế yêu cầu cụ thể của người dùng, quyền truy cập công cụ, hoặc hướng dẫn chuyên biệt khác của repo.

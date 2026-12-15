# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Sinh viên AIDD Session 08
- Lớp: AIDD
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): Antigravity (Gemini 4 Hydrogen Medium)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-16

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `src/routes/tasks.js`, `data/tasks.json`. Hỏi: "Hà và chị Linh cần tìm và lọc để làm gì trên app?" | Câu mở | "Hà: App sắp có màn hình 'Việc của nhóm' với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó." | Lời Hà |
| 2 | Ô tìm kiếm tìm theo trường nào và có cần chuẩn hóa tiếng Việt không dấu, chữ hoa/thường, khoảng trắng thừa không? (Phương án A: chỉ tìm `title`, không phân biệt hoa/thường, bỏ dấu tiếng Việt, gộp khoảng trắng; Phương án B: tìm cả `title` và tên người phụ trách). | Lựa chọn | "Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ('dang nhap'), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời Hà |
| 3 | Ngoài `done`, app cần lọc theo những tiêu chí nào nữa và khi bật nhiều nút lọc cùng lúc thì kết hợp kiểu AND hay OR? (Phương án A: `assignee_id` và khoảng hạn `due_from`, `due_to`, kết hợp AND, việc `due_date: null` bị loại khi lọc hạn; Phương án B: lọc hạn gồm cả việc chưa đặt hạn). | Lựa chọn | "Hà: Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn 'từ ngày ... đến ngày ...'. Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời chị Linh |
| 4 | Khi ô tìm rỗng (`q=`), không có kết quả, hoặc client gửi tham số lạ / giá trị sai thì xử lý thế nào? (Đề xuất: `q=` coi như không lọc; không khớp trả `[]`; tham số lạ hoặc giá trị sai trả 400 `INVALID_QUERY`). | Lựa chọn | "Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. Không tìm thấy gì thì trả mảng rỗng. Gửi tham số mà server không hiểu thì báo lỗi giúp mình (400 `INVALID_QUERY`)." | Lời Hà |
| 5 | Đề xuất 2 cách làm: Cách 1: đặt hàm chuẩn hóa chuỗi ở `src/utils/input.js`, kiểm tra tham số và lọc trong `handleListTasks`, giữ nguyên thứ tự mảng và cấu trúc phản hồi; Cách 2: tạo module query builder riêng. Khuyên dùng Cách 1 để gọn và tái sử dụng `parseId`, `parseFlag`, `isValidDate`. | Cách làm | "Cách 1. Chị Linh: Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay. Hà: Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay." | Mình quyết (gọn, tận dụng `src/utils/`) |
| 6 | Trình bày lại thiết kế: `GET /tasks` nhận `q`, `done`, `assignee_id`, `due_from`, `due_to` (snake_case); kết hợp AND; lỗi 400 `INVALID_QUERY`; cập nhật `docs/api.md`. Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng rồi." | Đồng ý đề xuất |
| 7 | Báo đã ghi spec vào `docs/specs/task-search-filter.md` và dừng lại chờ duyệt. | Khác | (Chưa trả lời để commit Brainstorm trước) | Mình quyết (tách commit theo quy trình) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Tên tham số query là `q`, `done`, `assignee_id`, `due_from`, `due_to` theo snake_case và cập nhật vào `docs/api.md` (mình quyết, theo `AGENTS.md`).
- Tìm kiếm `q` chỉ tìm theo một phần `title` (không tìm theo người phụ trách), không phân biệt hoa/thường, bỏ dấu tiếng Việt kể cả `đ`/`Đ`, bỏ khoảng trắng thừa đầu/cuối và gộp khoảng trắng giữa các từ (lời Hà và lời chị Linh).
- `q` rỗng (`q=` hoặc chỉ có khoảng trắng) trả về toàn bộ danh sách như chưa lọc (lời Hà).
- Lọc theo `assignee_id` (số nguyên dương), `done` (`true`/`false`), và khoảng ngày `due_from`..`due_to` (`YYYY-MM-DD`, tính cả hai đầu mút); việc có `due_date: null` bị loại khi có `due_from` hoặc `due_to` (lời Hà và lời chị Linh).
- Bật nhiều bộ lọc cùng lúc thì kết hợp điều kiện AND; không khớp trả HTTP 200 với `[]` (lời Hà).
- Tham số lạ (ngoài `q`, `done`, `assignee_id`, `due_from`, `due_to`), giá trị sai (`done=maybe`, `assignee_id=abc`, ngày không hợp lệ), hoặc `due_from > due_to` đều trả HTTP 400 với mã `INVALID_QUERY` (lời Hà và đề xuất của agent mình đồng ý).
- Giữ nguyên thứ tự danh sách hiện có và cấu trúc JSON của từng việc; chưa thêm sắp xếp hay phân trang (lời chị Linh và lời Hà).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 7/7 mục đạt.
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự kiểm đối chiếu với `requester-notes.md` và `data/tasks.json` (từng việc #1 đến #6); bổ sung rõ trường hợp chữ `đ`/`Đ` (`q=duyet` → `#1`) và kiểm tra đủ 7/7 loại trường hợp biên.
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt (22 tiêu chí chấp nhận, 7/7 loại trường hợp biên, 4 dòng ngoài phạm vi).

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt (4 task, 20/20 tiêu chí có lệnh kiểm).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Các task đã chia nhỏ theo đúng thứ tự phụ thuộc (chuẩn hóa chuỗi → kiểm tra tham số → lọc kết hợp → tài liệu & test); mỗi task đều có dòng `Run:` và `Expected:` cụ thể, dừng đọc diff trước khi commit theo `AGENTS.md`. Khi chạy `check.mjs plan` lần đầu báo tiêu đề Task 2 và Task 4 có chữ "toàn bộ", đã sửa tiêu đề gọn hơn để đạt 7/7.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 6 | 0 | Không |
| Plan | 1 | 0 | Không |

# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Sinh viên AIDD Session 08
- Lớp: AIDD
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu; cho chọn xếp theo tên nữa". | `sed -n 7p docs/specs/sort-tasks.md` in câu User story đủ 3 vế. |
| `docs/specs/sort-tasks.md` dòng 14 (tiêu chí 4: không gửi `sort`) | Yêu cầu | Giữ | Khớp lời chị Linh và giữ nguyên hành vi mặc định của `GET /tasks` (`#1` đến `#6`). | `sed -n 14p docs/specs/sort-tasks.md` và `cat data/tasks.json` có đúng 6 việc `#1`–`#6`. |
| `docs/specs/sort-tasks.md` dòng 11–12 (tiêu chí 1 & 2: `sort=due_date`, `-due_date`) | Dữ liệu | Sửa | Bỏ sót việc `#4` (`due_date: null`); chỉ liệt kê 5 việc `#1, #2, #5, #3, #6`. Đã sửa để việc `due_date: null` luôn xếp cuối (chờ chị Linh duyệt). | `cat data/tasks.json` dòng 24–29: việc `#4` có `"due_date": null`. |
| `docs/specs/sort-tasks.md` dòng 13 (tiêu chí 3: `sort=title`) | Dữ liệu | Sửa | Ghi `#2, #1, #3, #5, #6, #4` là thứ tự mã ASCII vì chữ `Đ` có mã lớn hơn `V`; theo bảng chữ cái tiếng Việt (`localeCompare('vi')`), `#4` ("Đặt phòng họp tầng 3") đứng sau `#1` ("Duyệt...") → `#2, #1, #4, #3, #5, #6` (chờ chị Linh duyệt). | `cat data/tasks.json` dòng 25: việc `#4` có `"title": "Đặt phòng họp tầng 3"`. |
| `docs/specs/sort-tasks.md` thiếu `-title`, `done=false&sort=...` và lỗi `400 INVALID_QUERY` | Mã | Sửa | Trong `agent-session.txt`, Hà yêu cầu dấu trừ xếp ngược (`-title`), hay gọi kèm `done=false`, và gửi `sort` sai báo lỗi như `done=maybe`; mã hiện tại dùng `INVALID_QUERY`. Đã thêm các tiêu chí 4, 5, 7, 8. | `git grep -n "INVALID_QUERY" src` → `src/routes/tasks.js:11: sendError(res, 400, 'INVALID_QUERY', ...)`. |
| `docs/plans/sort-tasks.md` dòng 35 (Task 1 lệnh `Run:`) | Dữ liệu | Sửa | Lệnh `Run:` dùng `.filter(x => x.due_date)` để né việc `#4` (`due_date: null`), nếu bỏ filter chạy thật sẽ crash `localeCompare` trên `null`. Đã sửa thành `sortByDue` xử lý `null` xuống cuối và kiểm trên đủ 6 việc. | `sed -n 35p docs/plans/sort-tasks.md` (bản gốc) có `.filter(x => x.due_date)`. |
| `docs/plans/sort-tasks.md` dòng 43–68 (Task 2 quá to, Task 3 "Kiểm tra lại toàn bộ" mơ hồ) | Đối chiếu | Sửa | Task 2 gộp cả xếp hạn, xếp ngược, xếp tên, xử lý lỗi và sửa `docs/api.md`, `Expected:` mơ hồ ("chạy ổn là xong"); Task 3 không có lệnh `Run:`/`Expected:` cụ thể. Đã tách thành Task 2 (`sortByTitle`), Task 3 (`handleListTasks` + `docs/api.md`) và Task 4 (test + `npm run check`). | `sed -n 58,68p docs/plans/sort-tasks.md` (bản gốc) chỉ có `chạy ổn là xong` và `đảm bảo mọi thứ hoạt động đúng`. |

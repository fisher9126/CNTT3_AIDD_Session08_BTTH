# Spec: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

Ngày: 2026-12-16 · Người viết: Agent · Người duyệt: Nam · Trạng thái: Đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là Hà (người dùng app Todo), mình muốn tìm kiếm theo một phần tên việc và lọc danh sách việc trên `GET /tasks` theo người phụ trách, trạng thái xong/chưa xong và khoảng hạn, để tìm nhanh đúng các việc cần theo dõi trên màn hình "Việc của nhóm".

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).

1. `node scripts/try-request.js GET "/tasks"` → HTTP 200, trả về đủ 6 việc theo thứ tự `#1, #2, #3, #4, #5, #6` (giữ nguyên hành vi cũ).
2. `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, `#1, #5` (không phân biệt chữ hoa, chữ thường).
3. `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, `#1, #5` (tìm theo một phần tên, hỗ trợ gõ không dấu tiếng Việt).
4. `node scripts/try-request.js GET "/tasks?q=duyet"` → HTTP 200, `#1` (chuẩn hóa cả chữ `đ`/`Đ` thành `d`).
5. `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"` → HTTP 200, `#1, #5` (bỏ khoảng trắng thừa đầu, cuối và gộp khoảng trắng giữa các từ).
6. `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, `#1, #2, #3, #4, #5, #6` (tham số `q` rỗng coi như không lọc, trả đủ danh sách).
7. `node scripts/try-request.js GET "/tasks?q=khong ton tai"` → HTTP 200, `[]` (không có kết quả trả mảng rỗng).
8. `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, `#2, #3` (lọc theo người phụ trách).
9. `node scripts/try-request.js GET "/tasks?assignee_id=99"` → HTTP 200, `[]` (mã thành viên hợp lệ nhưng không có việc nào thì trả mảng rỗng).
10. `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, `#2, #3, #5` (lọc khoảng hạn tính cả hai đầu mút; bỏ qua việc #4 có `due_date: null`).
11. `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, `#3, #6` (chỉ có `due_from`, bỏ qua việc `due_date: null`).
12. `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, `#1, #2` (chỉ có `due_to`, bỏ qua việc `due_date: null`).
13. `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"` → HTTP 200, `#5` (kết hợp nhiều bộ lọc theo điều kiện AND).
14. `node scripts/try-request.js GET "/tasks?assignee_id=3&due_from=2026-12-10&due_to=2026-12-16"` → HTTP 200, `#5` (kết hợp `assignee_id` và khoảng hạn).
15. `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false&due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, `#2, #3` (kết hợp `assignee_id`, `done` và khoảng hạn).
16. `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY` (đầu vào sai cho `done`).
17. `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY` (`assignee_id` không phải số nguyên dương).
18. `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã lỗi `INVALID_QUERY` (tham số lọc khác `q` bị để rỗng).
19. `node scripts/try-request.js GET "/tasks?due_from=2026-13-40"` → HTTP 400, mã lỗi `INVALID_QUERY` (ngày không hợp lệ).
20. `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY` (`due_from` lớn hơn `due_to`).
21. `node scripts/try-request.js GET "/tasks?foo=bar"` → HTTP 400, mã lỗi `INVALID_QUERY` (tham số lạ không hỗ trợ).
22. `npm run check` → Kiểm tên: 0 lỗi, toàn bộ test hiện có đều qua (giữ phần cũ chạy đúng).

## Ngoài phạm vi
- Không tìm kiếm theo tên người phụ trách trong ô tìm `q` (để lần sau theo yêu cầu chị Linh).
- Không thêm sắp xếp (`sort`) hay phân trang (`page`, `limit`); giữ nguyên thứ tự danh sách hiện có.
- Không thay đổi cấu trúc JSON của từng việc trong phản hồi `GET /tasks`.
- Không sửa các route khác (`POST /tasks`, `GET /tasks/:id`, `POST /tasks/:id/complete`, `GET /members`, `GET /reports/weekly`).

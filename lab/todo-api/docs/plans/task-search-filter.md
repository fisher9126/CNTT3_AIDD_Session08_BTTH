# Plan: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm trong `src/utils/input.js`

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: Không phụ thuộc task trước.
- Produces: `normalizeSearchText(text)` trả về chuỗi chữ thường, bỏ dấu tiếng Việt (bao gồm chuyển `đ`/`Đ` thành `d`), cắt khoảng trắng đầu/cuối và gộp nhiều khoảng trắng liên tiếp thành một dấu cách; trả `""` nếu không phải chuỗi hoặc chỉ có khoảng trắng.

- [ ] **Step 1:** Trong `src/utils/input.js`, viết hàm `normalizeSearchText(text)`: kiểm tra `typeof text !== 'string'`, chuẩn hóa Unicode NFD, loại bỏ dấu tổ hợp (`[\u0300-\u036f]`), thay `đ`/`Đ` thành `d`, chuyển `toLowerCase()`, `trim()` và `replace(/\s+/g, ' ')`.
- [ ] **Step 2:** Export `normalizeSearchText` trong `module.exports` của `src/utils/input.js`.
- [ ] **Step 3:** Kiểm tra hàm với chữ hoa, tiếng Việt có dấu, chữ `đ` và khoảng trắng thừa.

Run: `node -e "const { normalizeSearchText } = require('./src/utils/input'); console.log(JSON.stringify([normalizeSearchText('  ĐĂNG   nhập  '), normalizeSearchText('Duyệt'), normalizeSearchText('   ')]))"`
Expected: In ra `["dang nhap","duyet",""]`.

### Task 2: Kiểm tra hợp lệ các tham số query của `GET /tasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`normalizeSearchText` từ `src/utils/input.js`), cùng `parseId`, `parseFlag` (`src/utils/input.js`) và `isValidDate` (`src/utils/date.js`).
- Produces: Hàm phụ `parseTaskListQuery(query)` kiểm tra danh sách khóa cho phép (`q`, `done`, `assignee_id`, `due_from`, `due_to`) và định dạng từng giá trị, trả về object lọc đã chuẩn hóa hoặc thông báo lỗi `INVALID_QUERY`.

- [ ] **Step 1:** Định nghĩa tập khóa hợp lệ `ALLOWED_TASK_QUERY_KEYS = new Set(['q', 'done', 'assignee_id', 'due_from', 'due_to'])`. Nếu bất kỳ khóa nào trong `query.keys()` không nằm trong tập này, trả lỗi `400 INVALID_QUERY`.
- [ ] **Step 2:** Kiểm tra từng tham số nếu có mặt trong `query`:
  - `done`: dùng `parseFlag(query.get('done'))`, nếu `undefined` → lỗi `400 INVALID_QUERY`.
  - `assignee_id`: dùng `parseId(query.get('assignee_id'))`, nếu `null` (gồm cả chuỗi rỗng `assignee_id=` hoặc `abc`) → lỗi `400 INVALID_QUERY`.
  - `due_from` và `due_to`: dùng `isValidDate(...)`, nếu `false` → lỗi `400 INVALID_QUERY`; nếu cả hai có mặt và `due_from > due_to` → lỗi `400 INVALID_QUERY`.
  - `q`: dùng `normalizeSearchText(query.get('q'))`; nếu rỗng `""` thì coi như không lọc theo từ khóa.
- [ ] **Step 3:** Gắn `parseTaskListQuery(query)` vào đầu `handleListTasks` và gọi `sendError(res, 400, 'INVALID_QUERY', ...)` khi có lỗi.
- [ ] **Step 4:** Kiểm tra các trường hợp đầu vào sai và tham số lạ bằng `try-request.js`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe" && node scripts/try-request.js GET "/tasks?assignee_id=abc" && node scripts/try-request.js GET "/tasks?assignee_id=" && node scripts/try-request.js GET "/tasks?due_from=2026-13-40" && node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10" && node scripts/try-request.js GET "/tasks?foo=bar"`
Expected: Cả 6 lệnh đều trả HTTP 400 với mã lỗi `INVALID_QUERY`.

### Task 3: Thực hiện tìm kiếm và lọc kết hợp AND trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`normalizeSearchText`), Task 2 (`parseTaskListQuery` trong `src/routes/tasks.js`).
- Produces: `handleListTasks` lọc danh sách việc theo tất cả điều kiện được bật (AND), giữ nguyên thứ tự gốc và cấu trúc JSON của từng việc.

- [ ] **Step 1:** Trong `handleListTasks`, áp dụng lần lượt các bộ lọc trên `tasks` theo cấu trúc đã kiểm từ `parseTaskListQuery`:
  - Nếu có từ khóa `q` khác rỗng: giữ các việc có `normalizeSearchText(t.title).includes(q)`.
  - Nếu có `done`: giữ các việc có `t.done === done`.
  - Nếu có `assignee_id`: giữ các việc có `t.assignee_id === assigneeId`.
  - Nếu có `due_from` hoặc `due_to`: loại ngay việc có `t.due_date === null`; giữ việc có `t.due_date >= dueFrom` (nếu có `due_from`) và `t.due_date <= dueTo` (nếu có `due_to`).
- [ ] **Step 2:** Trả `sendJson(res, 200, tasks)`.
- [ ] **Step 3:** Kiểm tra các tiêu chí tìm kiếm, lọc đơn lẻ, kết hợp nhiều bộ lọc và không có kết quả trên `data/tasks.json`.

Run: `node scripts/try-request.js GET "/tasks" && node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP" && node scripts/try-request.js GET "/tasks?q=dang nhap" && node scripts/try-request.js GET "/tasks?q=duyet" && node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20" && node scripts/try-request.js GET "/tasks?q=" && node scripts/try-request.js GET "/tasks?q=khong ton tai" && node scripts/try-request.js GET "/tasks?assignee_id=2" && node scripts/try-request.js GET "/tasks?assignee_id=99" && node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?due_from=2026-12-14" && node scripts/try-request.js GET "/tasks?due_to=2026-12-10" && node scripts/try-request.js GET "/tasks?q=dang nhap&done=false" && node scripts/try-request.js GET "/tasks?assignee_id=3&due_from=2026-12-10&due_to=2026-12-16" && node scripts/try-request.js GET "/tasks?assignee_id=2&done=false&due_from=2026-12-10&due_to=2026-12-14"`
Expected: Lần lượt trả HTTP 200 với: `#1..#6`; `#1, #5`; `#1, #5`; `#1`; `#1, #5`; `#1..#6`; `[]`; `#2, #3`; `[]`; `#2, #3, #5`; `#3, #6`; `#1, #2`; `#5`; `#5`; `#2, #3`.

### Task 4: Cập nhật `docs/api.md` và viết test mới

**Files:**
- Modify: `docs/api.md`
- Create: `test/tasks-search-filter.test.js`

**Interfaces:**
- Consumes: Task 3 (`GET /tasks` hoàn chỉnh).
- Produces: Hợp đồng API cập nhật trong `docs/api.md` và bộ test tự động bao phủ các tiêu chí chấp nhận trong spec.

- [ ] **Step 1:** Cập nhật dòng `GET /tasks` trong `docs/api.md` liệt kê đủ các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`.
- [ ] **Step 2:** Tạo `test/tasks-search-filter.test.js` dùng `startApp` từ `test/test-helpers.js` để kiểm tra đủ các tiêu chí của spec (không dấu, chữ `đ`, hoa/thường, khoảng trắng thừa, `q` rỗng, `assignee_id`, `due_from`/`due_to` bỏ qua `due_date: null`, kết hợp AND, mảng rỗng `[]`, và các lỗi `400 INVALID_QUERY`).
- [ ] **Step 3:** Chạy kiểm tra toàn repo và dừng lại để người giao việc đọc diff trước khi commit (theo `AGENTS.md`).

Run: `npm run check`
Expected: In `Kiểm tên: 0 lỗi.` và toàn bộ test cũ lẫn test mới đều qua (`0` lỗi).

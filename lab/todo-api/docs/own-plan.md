# Plan tự viết: Tìm kiếm và lọc `GET /tasks`

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Hàm chuẩn hóa chuỗi tìm kiếm trong `src/utils/input.js`

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: Không phụ thuộc task trước.
- Produces: `normalizeSearchText(text)` trả về chuỗi thường, bỏ dấu tiếng Việt (kể cả `đ`/`Đ` → `d`), bỏ khoảng trắng thừa đầu/cuối và gộp khoảng trắng giữa các từ (chuỗi rỗng hoặc không phải chuỗi → `""`).

- [ ] **Step 1:** Thêm hàm `normalizeSearchText(text)` vào `src/utils/input.js` và export cùng `parseId`, `cleanTitle`, `parseFlag`.
- [ ] **Step 2:** Kiểm tra nhanh hàm `normalizeSearchText` bằng Node một dòng.

Run: `node -e "const { normalizeSearchText } = require('./src/utils/input'); console.log(normalizeSearchText('  ĐĂNG   nhập  '))"`
Expected: In ra `dang nhap`.

### Task 2: Kiểm tra tham số query và lọc danh sách trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`normalizeSearchText` từ `src/utils/input.js`), cùng `parseId`, `parseFlag` (`src/utils/input.js`) và `isValidDate` (`src/utils/date.js`).
- Produces: `handleListTasks` hỗ trợ `q`, `done`, `assignee_id`, `due_from`, `due_to`, từ chối tham số lạ hoặc giá trị sai bằng 400 `INVALID_QUERY`.

- [ ] **Step 1:** Kiểm tra mọi khóa trong `query` chỉ nằm trong tập `q`, `done`, `assignee_id`, `due_from`, `due_to`; nếu có khóa khác trả 400 `INVALID_QUERY`.
- [ ] **Step 2:** Kiểm tra từng tham số: `done` dùng `parseFlag`, `assignee_id` dùng `parseId`, `due_from`/`due_to` dùng `isValidDate`, và `due_from <= due_to`; sai trả 400 `INVALID_QUERY`.
- [ ] **Step 3:** Lọc tuần tự (AND) theo `q` (bỏ qua nếu `normalizeSearchText(q) === ''`), `done`, `assignee_id`, `due_from`, `due_to` (loại việc `due_date === null` khi có lọc ngày).
- [ ] **Step 4:** Chạy thử các lệnh `try-request.js` đối chiếu với spec.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false" && node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-10&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?foo=bar"`
Expected: Lệnh 1 trả HTTP 200 với việc `#5`; lệnh 2 trả HTTP 200 với việc `#2, #3`; lệnh 3 trả HTTP 400 với mã `INVALID_QUERY`.

### Task 3: Cập nhật `docs/api.md` và viết test mới

**Files:**
- Modify: `docs/api.md`
- Create: `test/tasks-search-filter.test.js`

**Interfaces:**
- Consumes: Task 2 (`GET /tasks` hỗ trợ các tham số tìm kiếm và lọc).
- Produces: Tài liệu API cập nhật cho Hà và bộ test tự động cho các tiêu chí trong spec.

- [ ] **Step 1:** Cập nhật dòng `GET /tasks` trong `docs/api.md` ghi rõ các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi 400 `INVALID_QUERY`.
- [ ] **Step 2:** Tạo `test/tasks-search-filter.test.js` kiểm tra tìm kiếm không dấu/hoa thường/khoảng trắng thừa, lọc `assignee_id`, khoảng `due_from`/`due_to`, kết hợp AND, kết quả rỗng, và các lỗi 400 `INVALID_QUERY`.
- [ ] **Step 3:** Chạy `npm run check`, dừng để đọc diff trước khi commit.

Run: `npm run check`
Expected: Kiểm tên: 0 lỗi, toàn bộ test cũ và mới đều qua.

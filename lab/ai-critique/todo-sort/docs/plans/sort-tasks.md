# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) để app xếp danh sách việc, kết hợp được với `done` và báo lỗi `400 INVALID_QUERY` khi `sort` không hợp lệ.

**Architecture:** Thêm `src/utils/sort.js` chứa các hàm so sánh theo hạn (xử lý `due_date: null` xuống cuối) và theo tên tiếng Việt; `handleListTasks` kiểm tra `sort`, lọc `done` trước rồi sắp xếp bản sao mảng trước khi trả.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`).
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn có xử lý `due_date: null`

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Consumes: Không phụ thuộc task trước.
- Produces: `sortByDue(tasks, desc)` trả về mảng mới đã xếp theo `due_date` (tăng dần nếu `desc = false`, giảm dần nếu `desc = true`), luôn đưa việc có `due_date === null` xuống cuối.

- [ ] **Step 1: Viết `sortByDue(tasks, desc = false)` trong `src/utils/sort.js`**

Tạo bản sao mảng `[...tasks]`; tách việc có `due_date !== null` (so sánh `a.due_date.localeCompare(b.due_date)`, đảo dấu khi `desc === true`) và đưa các việc `due_date === null` xuống cuối theo thứ tự gốc.

- [ ] **Step 2: Kiểm bằng lệnh trên đủ 6 việc của `data/tasks.json` (gồm cả việc #4 `due_date: null`)**

Run: `node -e "const { sortByDue } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log(sortByDue(t, false).map(x => x.id).join(','), '|', sortByDue(t, true).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6,4 | 6,3,5,2,1,4`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Hàm so sánh theo tên tiếng Việt (`title` và `-title`)

**Files:**
- Modify: `src/utils/sort.js`

**Interfaces:**
- Consumes: `src/utils/sort.js` (Task 1).
- Produces: `sortByTitle(tasks, desc)` trả về mảng mới xếp theo `title.localeCompare(..., 'vi')` (tăng dần A–Z hoặc giảm dần Z–A khi `desc = true`).

- [ ] **Step 1: Viết và export `sortByTitle(tasks, desc = false)` trong `src/utils/sort.js`**

Tạo bản sao mảng `[...tasks]`, so sánh bằng `a.title.localeCompare(b.title, 'vi')` (nhân `-1` khi `desc === true`).

- [ ] **Step 2: Kiểm bằng lệnh với cả chiều tăng và chiều giảm**

Run: `node -e "const { sortByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log(sortByTitle(t, false).map(x => x.id).join(','), '|', sortByTitle(t, true).map(x => x.id).join(','))"`
Expected: `2,1,4,3,5,6 | 6,5,3,4,1,2`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 3: Tích hợp tham số `sort` vào `handleListTasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `sortByDue` (Task 1), `sortByTitle` (Task 2).
- Produces: `GET /tasks?sort=...` hỗ trợ `due_date`, `-due_date`, `title`, `-title`, kết hợp `done`, báo `400 INVALID_QUERY` khi `sort` sai hoặc rỗng; `docs/api.md` ghi rõ tham số `sort`.

- [ ] **Step 1: Kiểm tra `query.has('sort')` trong `handleListTasks`**

Nếu `sort` không nằm trong `['due_date', '-due_date', 'title', '-title']` (kể cả `sort=`), gọi `sendError(res, 400, 'INVALID_QUERY', ...)`.

- [ ] **Step 2: Áp dụng `sortByDue` hoặc `sortByTitle` sau bước lọc `done`**

- [ ] **Step 3: Cập nhật dòng `GET /tasks` trong `docs/api.md` nêu rõ tham số `sort` (`due_date`, `-due_date`, `title`, `-title`)**

- [ ] **Step 4: Kiểm bằng `try-request.js` cho xếp theo hạn, theo tên, kết hợp `done=false` và lỗi `sort` sai**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date" && node scripts/try-request.js GET "/tasks?sort=-due_date" && node scripts/try-request.js GET "/tasks?sort=title" && node scripts/try-request.js GET "/tasks?sort=-title" && node scripts/try-request.js GET "/tasks?done=false&sort=due_date" && node scripts/try-request.js GET "/tasks?sort=priority" && node scripts/try-request.js GET "/tasks?sort="`
Expected: Năm lệnh đầu trả HTTP 200 với thứ tự việc lần lượt là `#1,#2,#5,#3,#6,#4`; `#6,#3,#5,#2,#1,#4`; `#2,#1,#4,#3,#5,#6`; `#6,#5,#3,#4,#1,#2`; `#2,#5,#3,#6,#4`. Hai lệnh cuối trả HTTP 400 với mã `INVALID_QUERY`.

- [ ] **Step 5: Dừng để Nam đọc diff** (không commit)

### Task 4: Viết test tự động cho sắp xếp và kiểm tra quy chuẩn repo

**Files:**
- Create: `test/tasks-sort.test.js`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` (Task 3).
- Produces: Bộ test tự động cho `sort=due_date`, `sort=-due_date`, `sort=title`, `sort=-title`, `done=false&sort=due_date`, giữ nguyên thứ tự khi không có `sort`, và lỗi `400 INVALID_QUERY`.

- [ ] **Step 1: Tạo `test/tasks-sort.test.js` dùng `startApp` từ `test/test-helpers.js` để kiểm tra đủ các tiêu chí của spec**

- [ ] **Step 2: Chạy kiểm tra tên và test trên toàn repo**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, toàn bộ test cũ (6) và test mới trong `test/tasks-sort.test.js` đều qua (`fail 0`).

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

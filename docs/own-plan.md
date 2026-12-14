# Plan tự viết: Tìm kiếm và lọc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm trong `src/utils/input.js`

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: `cleanTitle` (có sẵn trong `src/utils/input.js`).
- Produces: `normalizeSearchText(text) -> string | null` (xuất trong `module.exports` của `src/utils/input.js`).

- [ ] **Step 1:** Trong `src/utils/input.js`, viết hàm `normalizeSearchText(text)` gọi `cleanTitle(text)` (trả `null` nếu rỗng/toàn khoảng trắng), rồi chuẩn hóa NFD, xóa dấu tổ hợp, đổi `đ`/`Đ` thành `d` và chuyển chữ thường. Giữ nguyên `parseId`, `cleanTitle`, `parseFlag`.
- [ ] **Step 2:** Kiểm tra hàm mới và quy ước tên:

Run: `node -e "const { normalizeSearchText } = require('./src/utils/input'); console.log(JSON.stringify([normalizeSearchText('  DANG   NHAP  '), normalizeSearchText('Đặt phòng'), normalizeSearchText('   ')]))"`
Expected: `["dang nhap","dat phong",null]`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3:** Dừng để đọc diff (không commit).

### Task 2: Kiểm tra query, lọc danh sách việc và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `normalizeSearchText` (Task 1); `parseId`, `parseFlag` (`src/utils/input.js`); `isValidDate`, `daysBetween` (`src/utils/date.js`).
- Produces: `handleListTasks` hỗ trợ `done`, `q`, `assignee_id`, `due_from`, `due_to` và trả `400 INVALID_QUERY` cho đầu vào sai/tham số lạ/lặp; dòng `GET /tasks` mới trong `docs/api.md`.

- [ ] **Step 1:** Trong `src/routes/tasks.js`, thêm hàm nội bộ `parseTaskFilters(query)` (không xuất trong `module.exports`) kiểm tra danh sách 5 tham số cho phép, chặn tham số lạ hoặc lặp, kiểm tra `done`, `q`, `assignee_id`, `due_from`, `due_to` và `due_from <= due_to`.
- [ ] **Step 2:** Trong `handleListTasks`, trả `400 INVALID_QUERY` qua `sendError` nếu `parseTaskFilters` báo lỗi; ngược lại lọc danh sách từ `readTasks()` theo logic AND, loại `due_date: null` khi lọc theo hạn, giữ nguyên thứ tự gốc.
- [ ] **Step 3:** Cập nhật dòng `GET /tasks` trong `docs/api.md` ghi rõ 5 tham số `done`, `q`, `assignee_id`, `due_from`, `due_to`.
- [ ] **Step 4:** Chạy kiểm các trường hợp chính và biên bằng `scripts/try-request.js`:

Run: `node scripts/try-request.js GET "/tasks?q=%20%20DANG%20%20%20NHAP%20%20"`
Expected: HTTP 200, 2 việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?q=dat%20phong"`
Expected: HTTP 200, 1 việc `#4`

Run: `node scripts/try-request.js GET "/tasks?q=Linh"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc `#1, #2, #3, #4, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: HTTP 200, 2 việc `#1, #5`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=99"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, 3 việc `#2, #3, #5`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, 2 việc `#3, #6`

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, 2 việc `#1, #2`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-13"`
Expected: HTTP 200, 1 việc `#5`

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap&assignee_id=3&done=false&due_from=2026-12-01&due_to=2026-12-14"`
Expected: HTTP 200, 1 việc `#5`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20"`
Expected: HTTP 200, 1 việc `#3`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-08&due_to=2026-12-14"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?q=android&done=true"`
Expected: HTTP 200, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?foo=bar"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

- [ ] **Step 5:** Dừng để đọc diff (không commit).

### Task 3: Bổ sung test tự động cho tìm kiếm và lọc, kiểm hồi quy

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `handleListTasks` (Task 2), `startApp` (`test/test-helpers.js`).
- Produces: bộ test tự động bao phủ tìm theo `q`, lọc `assignee_id`, `due_from`/`due_to`, kết hợp AND và lỗi `400 INVALID_QUERY` (không sửa các tệp test có sẵn).

- [ ] **Step 1:** Tạo `test/task-search-filter.test.js` dùng `node:test`, `node:assert/strict` và `startApp` để kiểm các ca tìm kiếm, lọc, kết hợp và đầu vào sai (kể cả tham số lạ, tham số lặp, `assignee_id=0`, `due_to=14-12-2026`, `done=`, `q=%20%20%20`).
- [ ] **Step 2:** Chạy kiểm tên, test tự động và xác nhận dữ liệu `data/` không đổi:

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, tất cả test có sẵn và test mới qua hết, `fail 0`

Run: `git status --short data/`
Expected: không in gì (không có thay đổi trong `data/`)

- [ ] **Step 3:** Dừng để đọc diff (không commit).

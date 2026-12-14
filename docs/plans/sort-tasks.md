# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt (đã rà soát và tách nhỏ sau phản biện). Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`), kết hợp với `done`, xếp đúng việc `due_date: null` và thứ tự chữ cái tiếng Việt, báo lỗi `400 INVALID_QUERY` khi `sort` sai hoặc rỗng.

**Architecture:** Thêm `src/utils/sort.js` chứa các hàm so sánh (`compareByDue`, `compareByTitle`) và hàm tra cứu bộ so sánh (`getTaskComparator`); `handleListTasks` trong `src/routes/tasks.js` kiểm tra `sort`, lọc `done`, rồi xếp mảng kết quả trước khi trả JSON.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`).
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Viết hàm `compareByDue` xử lý `due_date: null` và trùng hạn trong `src/utils/sort.js`

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b, desc = false) -> number`: xếp theo `due_date` (`YYYY-MM-DD`); luôn đẩy việc có `due_date === null` xuống cuối danh sách cho cả hai chiều `desc = false` và `desc = true`; khi hai việc cùng `due_date` (hoặc cùng `null`) thì xếp theo `a.id - b.id`.

- [ ] **Step 1: Viết `compareByDue(a, b, desc = false)` trong `src/utils/sort.js`**

Xử lý `null` trước khi đảo chiều: nếu cả `a.due_date` và `b.due_date` đều là `null` thì trả `a.id - b.id`; nếu chỉ `a.due_date === null` thì trả `1` (đẩy xuống cuối); nếu chỉ `b.due_date === null` thì trả `-1`. Khi cả hai đều có hạn, so hai chuỗi `YYYY-MM-DD`, nếu bằng nhau trả `a.id - b.id`, ngược lại nhân dấu `-1` khi `desc === true`.

- [ ] **Step 2: Kiểm trên đủ 6 việc của `data/tasks.json` (không lọc bỏ `null`) và ca trùng hạn**

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); const t = require('./data/tasks.json'); const asc = [...t].sort((a,b) => compareByDue(a,b,false)).map(x => x.id).join(','); const desc = [...t].sort((a,b) => compareByDue(a,b,true)).map(x => x.id).join(','); const ties = [{id:11,due_date:'2026-12-10'},{id:10,due_date:'2026-12-10'},{id:13,due_date:null},{id:12,due_date:null}].sort((a,b) => compareByDue(a,b,false)).map(x => x.id).join(','); console.log('asc=' + asc + ' desc=' + desc + ' ties=' + ties);"`
Expected: `asc=1,2,5,3,6,4 desc=6,3,5,2,1,4 ties=10,11,12,13`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Thêm `compareByTitle` theo tiếng Việt và `getTaskComparator` trong `src/utils/sort.js`

**Files:**
- Modify: `src/utils/sort.js`

**Interfaces:**
- Consumes: `compareByDue` (Task 1).
- Produces: `compareByTitle(a, b, desc = false) -> number` (so tên việc theo bảng chữ cái tiếng Việt bằng `localeCompare(..., 'vi')`, trùng tên thì theo `a.id - b.id`) và `getTaskComparator(sortValue) -> Function | null` (chỉ nhận đúng 4 giá trị `due_date`, `-due_date`, `title`, `-title`; giá trị khác hoặc rỗng trả `null`).

- [ ] **Step 1: Thêm `compareByTitle` và `getTaskComparator` vào `src/utils/sort.js`**

Dùng `a.title.localeCompare(b.title, 'vi')` (đảo dấu khi `desc === true`), tie-break bằng `a.id - b.id`. Viết `getTaskComparator(sortValue)` ánh xạ đúng 4 giá trị hợp lệ sang hàm `(a, b) => ...`, trả `null` với mọi giá trị khác (kể cả chuỗi rỗng hoặc chữ hoa). Xuất `{ compareByDue, compareByTitle, getTaskComparator }`.

- [ ] **Step 2: Kiểm thứ tự tiếng Việt (chữ `Đ` ở `#4`) và kiểm `getTaskComparator` với đầu vào sai**

Run: `node -e "const { getTaskComparator } = require('./src/utils/sort'); const t = require('./data/tasks.json'); const asc = [...t].sort(getTaskComparator('title')).map(x => x.id).join(','); const desc = [...t].sort(getTaskComparator('-title')).map(x => x.id).join(','); console.log('title=' + asc + ' -title=' + desc + ' bad=' + getTaskComparator('priority') + ' empty=' + getTaskComparator('') + ' upper=' + getTaskComparator('DUE_DATE'));"`
Expected: `title=2,1,4,3,5,6 -title=6,5,3,4,1,2 bad=null empty=null upper=null`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 3: Tích hợp tham số `sort` vào `handleListTasks` trong `src/routes/tasks.js`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `getTaskComparator` (Task 2); `parseFlag` (`src/utils/input.js`), `sendJson`, `sendError` (`src/utils/http.js`).
- Produces: `GET /tasks` hỗ trợ `sort=due_date|-due_date|title|-title` kết hợp được với `done=true|false`, trả `400 INVALID_QUERY` khi `sort` sai hoặc rỗng, giữ nguyên thứ tự gốc khi không gửi `sort`.

- [ ] **Step 1: Đọc và kiểm tra `sort` trong `handleListTasks` (`src/routes/tasks.js`)**

Nếu `query.has('sort')`, gọi `getTaskComparator(query.get('sort'))`; nếu kết quả là `null`, gọi `sendError(res, 400, 'INVALID_QUERY', 'Tham số sort chỉ nhận due_date, -due_date, title hoặc -title.')`. Sau khi lọc `done` (nếu có), nếu có comparator thì tạo bản sao và xếp `[...tasks].sort(comparator)`. Giữ nguyên `module.exports` chỉ xuất 4 hàm `handle...`.

- [ ] **Step 2: Chạy kiểm từng tiêu chí của spec bằng `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, 6 việc theo thứ tự `#1, #2, #5, #3, #6, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, 6 việc theo thứ tự `#6, #3, #5, #2, #1, #4`

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, 6 việc theo thứ tự `#2, #1, #4, #3, #5, #6`

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, 6 việc theo thứ tự `#6, #5, #3, #4, #1, #2`

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, 5 việc theo thứ tự `#2, #5, #3, #6, #4`

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=-due_date"`
Expected: HTTP 200, 5 việc theo thứ tự `#6, #3, #5, #2, #4`

Run: `node scripts/try-request.js GET "/tasks?done=true&sort=due_date"`
Expected: HTTP 200, 1 việc `#1`

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET "/tasks?sort=DUE_DATE"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, 6 việc theo thứ tự gốc `#1, #2, #3, #4, #5, #6`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 4: Cập nhật hợp đồng `GET /tasks` trong `docs/api.md`

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: hành vi `GET /tasks?sort=...` (Task 3).
- Produces: dòng `GET /tasks` cập nhật trong `docs/api.md` ghi rõ tham số `sort` (`due_date`, `-due_date`, `title`, `-title`), kết hợp với `done`, và lỗi `400 INVALID_QUERY`.

- [ ] **Step 1: Cập nhật dòng bảng `GET /tasks` trong `docs/api.md`**

Bổ sung mô tả `?sort=due_date|-due_date|title|-title` (kết hợp được với `done`, việc chưa có hạn xếp cuối, tên xếp theo tiếng Việt) và giữ nguyên mã lỗi `400 INVALID_QUERY`.

- [ ] **Step 2: Kiểm tra nội dung dòng `GET /tasks` trong `docs/api.md`**

Run: `node -e "const fs = require('node:fs'); const row = fs.readFileSync('docs/api.md','utf8').split(/\r?\n/).find(l => l.startsWith('| GET |') && l.includes('/tasks') && !l.includes('/tasks/:id')); const ok = row && ['sort','due_date','-due_date','title','-title','INVALID_QUERY'].every(k => row.includes(k)); console.log(ok ? 'docs/api.md: OK' : 'MISSING'); process.exit(ok ? 0 : 1);"`
Expected: `docs/api.md: OK`, mã thoát `0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 5: Thêm tệp test `test/task-sort.test.js` và chạy kiểm hồi quy

**Files:**
- Create: `test/task-sort.test.js`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` (Task 3); `startApp` (`test/test-helpers.js`).
- Produces: tệp test mới `test/task-sort.test.js` dùng `node:test` kiểm tra đủ các kiểu xếp, `due_date: null`, trùng hạn, tiếng Việt chữ `Đ`, kết hợp `done=false`/`done=true`, danh sách rỗng và `400 INVALID_QUERY` (không sửa các tệp test có sẵn).

- [ ] **Step 1: Viết `test/task-sort.test.js` dùng `startApp`**

Bao phủ các ca: `sort=due_date` và `-due_date` có việc `due_date: null` và hai việc trùng ngày; `sort=title` và `-title` có tiêu đề bắt đầu bằng `D`, `Đ`, `G`; kết hợp `done=false&sort=due_date` và `done=true&sort=due_date`; danh sách rỗng `[]`; đầu vào sai `sort=priority`, `sort=`, `sort=DUE_DATE` trả `400 INVALID_QUERY`; không gửi `sort` giữ thứ tự gốc.

- [ ] **Step 2: Chạy kiểm tên, test tự động và xác nhận không sửa `data/`**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, các test cũ (6) và test mới trong `test/task-sort.test.js` đều qua, `fail 0`

Run: `git status --short data/`
Expected: không in gì (thư mục `data/` không đổi)

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

Spec: docs/specs/task-search-filter.md

# Plan: Tìm kiếm và lọc danh sách việc trên `GET /tasks`

Triển khai theo Cách 1 đã chốt trong spec: mở rộng `src/utils/input.js` và `src/routes/tasks.js`, cập nhật hợp đồng `docs/api.md`, và thêm tệp test mới `test/task-search-filter.test.js`. Giữ nguyên mọi tệp ngoài danh sách trên và không thay đổi dữ liệu trong `data/`.

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm normalizeSearchText trong src/utils/input.js

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: Không phụ thuộc task trước (dùng lại hàm `cleanTitle` có sẵn trong `src/utils/input.js`).
- Produces: Xuất hàm `normalizeSearchText(text)` từ `src/utils/input.js` nhận giá trị bất kỳ, trả chuỗi chữ thường không dấu tiếng Việt (kể cả `đ`/`Đ` thành `d`) đã bỏ khoảng trắng đầu/cuối và gom khoảng trắng thừa, hoặc trả `null` nếu không phải chuỗi / rỗng / toàn khoảng trắng; giữ nguyên `parseId`, `cleanTitle`, `parseFlag`.

1. Mở `src/utils/input.js` và thêm hàm `normalizeSearchText(text)` dưới `parseFlag`.
2. Trong `normalizeSearchText(text)`, gọi `cleanTitle(text)`; nếu kết quả là `null` thì trả `null`.
3. Chuẩn hóa chuỗi đã làm sạch theo thứ tự: tách dấu bằng `.normalize('NFD')`, xóa ký tự dấu tổ hợp `/[\u0300-\u036f]/g`, đổi `đ` và `Đ` thành `d` bằng `.replace(/[đĐ]/g, 'd')`, rồi chuyển chữ thường bằng `.toLowerCase()`. Nếu kết quả rỗng thì trả `null`, ngược lại trả chuỗi đã chuẩn hóa.
4. Xuất bổ sung `normalizeSearchText` trong `module.exports` thành `{ parseId, cleanTitle, parseFlag, normalizeSearchText }` và giữ nguyên hoàn toàn nội dung của `parseId`, `cleanTitle`, `parseFlag`.
5. Dừng để người giao việc đọc diff (không `git commit` theo `AGENTS.md`).

Run: `node -e "const assert = require('node:assert/strict'); const { normalizeSearchText, parseId, cleanTitle, parseFlag } = require('./src/utils/input'); assert.equal(normalizeSearchText('  DANG   NHAP  '), 'dang nhap'); assert.equal(normalizeSearchText('Đặt phòng họp tầng 3'), 'dat phong hop tang 3'); assert.equal(normalizeSearchText('Gửi báo cáo tuần'), 'gui bao cao tuan'); assert.equal(normalizeSearchText(''), null); assert.equal(normalizeSearchText('   '), null); assert.equal(normalizeSearchText(null), null); assert.equal(parseId('3'), 3); assert.equal(cleanTitle('  In   tài liệu '), 'In tài liệu'); assert.equal(parseFlag('true'), true); console.log('normalizeSearchText: OK');"`
Expected: In ra dòng "normalizeSearchText: OK" và mã thoát 0 (không phát sinh AssertionError).

### Task 2: Thêm hàm nội bộ parseTaskFilters kiểm tra tham số lạ, lặp lại và done trong src/routes/tasks.js

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Không phụ thuộc task trước (dùng `parseFlag` có sẵn từ `src/utils/input.js`, `sendError`, `sendJson` từ `src/utils/http.js`, `readTasks` từ `src/store.js`).
- Produces: Hằng `ALLOWED_QUERY_KEYS` (`done`, `q`, `assignee_id`, `due_from`, `due_to`) và hàm nội bộ `parseTaskFilters(query)` (không xuất trong `module.exports`) trong `src/routes/tasks.js`, trả `{ error }` khi gặp tham số lạ, tham số lặp lại hoặc `done` sai/rỗng, hoặc trả `{ filters: { done } }`; đã nối vào `handleListTasks` để trả `400 INVALID_QUERY` khi có lỗi và giữ nguyên lọc `done` cùng thứ tự mảng gốc.

1. Khai báo hằng `ALLOWED_QUERY_KEYS = new Set(['done', 'q', 'assignee_id', 'due_from', 'due_to'])` trong `src/routes/tasks.js`.
2. Viết hàm nội bộ `parseTaskFilters(query)` (không thêm vào `module.exports` để giữ quy ước kiểm tên trong `scripts/check-names.js`):
   - Duyệt từng khóa `key` trong `new Set(query.keys())`: nếu `!ALLOWED_QUERY_KEYS.has(key)` thì trả `{ error: ... }` (tham số lạ); nếu `query.getAll(key).length > 1` thì trả `{ error: ... }` (tham số lặp lại).
   - Nếu `query.has('done')`, gọi `parseFlag(query.get('done'))`; nếu kết quả là `undefined` (gồm cả `done=` và `done=maybe`) thì trả `{ error: 'Tham số done chỉ nhận true hoặc false.' }`.
   - Trả `{ filters: { done } }` với `done` là `true`, `false` hoặc `undefined` khi không truyền.
3. Cập nhật `handleListTasks(req, res, params, query)` gọi `parseTaskFilters(query)`: nếu có `error` thì trả `sendError(res, 400, 'INVALID_QUERY', parsed.error)`; ngược lại đọc `readTasks()`, lọc `t.done === parsed.filters.done` khi `parsed.filters.done !== undefined`, rồi trả `sendJson(res, 200, tasks)`.
4. Giữ nguyên `module.exports = { handleListTasks, handleGetTask, handleCreateTask, handleCompleteTask }` và đối chiếu Tiêu chí 1, 2, 19, 20, 28, 29 của spec.
5. Dừng để người giao việc đọc diff (không `git commit` theo `AGENTS.md`).

Run: `node scripts/check-names.js && node scripts/try-request.js GET /tasks && node scripts/try-request.js GET "/tasks?done=true" && node scripts/try-request.js GET "/tasks?foo=bar" && node scripts/try-request.js GET "/tasks?assignee_id=2&assignee_id=3" && node scripts/try-request.js GET "/tasks?done=maybe" && node scripts/try-request.js GET "/tasks?done="`
Expected: In "Kiểm tên: 0 lỗi."; sau đó lần lượt: GET /tasks trả HTTP 200 với mảng 6 việc đúng thứ tự #1, #2, #3, #4, #5, #6 (mỗi việc đủ 5 trường id, title, assignee_id, due_date, done); GET /tasks?done=true trả HTTP 200 với mảng 1 việc [#1]; 4 lệnh foo=bar, assignee_id=2&assignee_id=3, done=maybe và done= đều trả HTTP 400 với JSON chứa error.code là "INVALID_QUERY"; mã thoát 0.

### Task 3: Hỗ trợ tìm kiếm theo từ khóa q trong src/routes/tasks.js

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`normalizeSearchText` từ `src/utils/input.js`); Task 2 (`parseTaskFilters(query)` và luồng xử lý của `handleListTasks` trong `src/routes/tasks.js`).
- Produces: Trường `filters.q` (`string | null`) trong `parseTaskFilters(query)` và bước lọc chuỗi con trên `normalizeSearchText(task.title)` trong `handleListTasks` (chỉ tìm trong `title`, bỏ qua khi `filters.q === null`, giữ nguyên thứ tự gốc).

1. Bổ sung `normalizeSearchText` vào dòng `require('../utils/input')` ở đầu `src/routes/tasks.js`.
2. Trong `parseTaskFilters(query)`, đọc `q`: nếu `query.has('q')` thì gán `q = normalizeSearchText(query.get('q'))` (khi `q=` hoặc toàn khoảng trắng sẽ trả `null` để bỏ qua điều kiện tìm kiếm, không báo lỗi `400`), ngược lại gán `q = null`, rồi đưa `q` vào đối tượng `filters`.
3. Trong `handleListTasks`, sau nhánh lọc `done`, nếu `filters.q !== null` thì lọc `tasks` giữ các việc có `normalizeSearchText(t.title)` khác `null` và `.includes(filters.q)`. Không tra cứu tên người phụ trách trong `readMembers()`.
4. Đối chiếu Tiêu chí 3, 4, 5, 6, 7, 8 của spec trên bản sao dữ liệu `data/tasks.json`.
5. Dừng để người giao việc đọc diff (không `git commit` theo `AGENTS.md`).

Run: `node scripts/try-request.js GET "/tasks?q=%20%20DANG%20%20%20NHAP%20%20" && node scripts/try-request.js GET "/tasks?q=dat%20phong" && node scripts/try-request.js GET "/tasks?q=b%C3%A1o%20c%C3%A1o" && node scripts/try-request.js GET "/tasks?q=Linh" && node scripts/try-request.js GET "/tasks?q=" && node scripts/try-request.js GET "/tasks?q=%20%20%20"`
Expected: Lần lượt 6 phản hồi HTTP 200: q=%20%20DANG%20%20%20NHAP%20%20 trả mảng 2 việc [#1, #5]; q=dat%20phong trả mảng 1 việc [#4]; q=b%C3%A1o%20c%C3%A1o trả mảng 1 việc [#3]; q=Linh trả mảng rỗng []; q= trả mảng đủ 6 việc [#1, #2, #3, #4, #5, #6]; q=%20%20%20 trả mảng đủ 6 việc [#1, #2, #3, #4, #5, #6]; mã thoát 0.

### Task 4: Hỗ trợ kiểm tra và lọc theo assignee_id trong src/routes/tasks.js

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 2 (`parseTaskFilters(query)` trả `{ error }` / `{ filters }` và gọi `sendError` trong `handleListTasks`); Task 3 (chuỗi lọc tuần tự trong `handleListTasks`); hàm `parseId` có sẵn trong `src/utils/input.js`.
- Produces: Trường `filters.assigneeId` (`number | null`) trong `parseTaskFilters(query)` (trả `{ error }` nếu không phải số nguyên dương) và bước lọc `task.assignee_id === filters.assigneeId` trong `handleListTasks` (trả `200 []` nếu không có việc khớp).

1. Trong `parseTaskFilters(query)` của `src/routes/tasks.js`, khởi tạo `assigneeId = null`; nếu `query.has('assignee_id')` thì gọi `parseId(query.get('assignee_id'))`.
2. Nếu kết quả `parseId(...)` là `null` (gồm chuỗi không phải số như `abc`, số `0`, số âm `-1` hoặc giá trị rỗng `assignee_id=`) thì trả `{ error: 'Tham số assignee_id phải là số nguyên dương.' }`.
3. Gán `assigneeId` vào đối tượng `filters` trả về từ `parseTaskFilters(query)` (không kiểm tra tồn tại trong `data/members.json`).
4. Trong `handleListTasks`, thêm bước lọc `if (filters.assigneeId !== null) tasks = tasks.filter(t => t.assignee_id === filters.assigneeId);` giữ nguyên thứ tự gốc và đối chiếu Tiêu chí 9, 10, 21, 22, 23 của spec.
5. Dừng để người giao việc đọc diff (không `git commit` theo `AGENTS.md`).

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3" && node scripts/try-request.js GET "/tasks?assignee_id=99" && node scripts/try-request.js GET "/tasks?assignee_id=abc" && node scripts/try-request.js GET "/tasks?assignee_id=0" && node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: Lần lượt 5 phản hồi: assignee_id=3 trả HTTP 200 với mảng 2 việc [#1, #5]; assignee_id=99 trả HTTP 200 với mảng rỗng []; 3 lệnh assignee_id=abc, assignee_id=0 và assignee_id= đều trả HTTP 400 với JSON chứa error.code là "INVALID_QUERY"; mã thoát 0.

### Task 5: Kiểm tra hợp lệ due_from, due_to và khoảng ngày trong src/routes/tasks.js

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 2 (`parseTaskFilters(query)` và nhánh trả `400 INVALID_QUERY` trong `handleListTasks`); Task 4 (cấu trúc đối tượng `filters` trả về từ `parseTaskFilters`); các hàm `isValidDate`, `daysBetween` có sẵn trong `src/utils/date.js`.
- Produces: Hai trường `filters.dueFrom` và `filters.dueTo` (`string | null`) trong `parseTaskFilters(query)` đã kiểm tra đúng định dạng `YYYY-MM-DD`, ngày có thật và điều kiện `daysBetween(dueFrom, dueTo) >= 0`.

1. Bổ sung `daysBetween` vào dòng `require('../utils/date')` ở đầu `src/routes/tasks.js` (không dùng `new Date()` hay `Date.now()` trong `src/routes/`).
2. Trong `parseTaskFilters(query)`, khởi tạo `dueFrom = null` và `dueTo = null`.
3. Nếu `query.has('due_from')`, lấy `rawDueFrom = query.get('due_from')`; nếu `!isValidDate(rawDueFrom)` (gồm cả `due_from=`, sai định dạng hoặc ngày không có thật như `2026-02-30`) thì trả `{ error: 'Tham số due_from phải là ngày có thật, dạng YYYY-MM-DD.' }`, ngược lại gán `dueFrom = rawDueFrom`.
4. Nếu `query.has('due_to')`, lấy `rawDueTo = query.get('due_to')`; nếu `!isValidDate(rawDueTo)` (gồm cả `due_to=`, sai định dạng như `14-12-2026` hoặc ngày không có thật) thì trả `{ error: 'Tham số due_to phải là ngày có thật, dạng YYYY-MM-DD.' }`, ngược lại gán `dueTo = rawDueTo`.
5. Nếu cả `dueFrom !== null` và `dueTo !== null` mà `daysBetween(dueFrom, dueTo) < 0` thì trả `{ error: 'Tham số due_from không được lớn hơn due_to.' }`.
6. Bổ sung `dueFrom` và `dueTo` vào đối tượng `filters` trả về và đối chiếu Tiêu chí 24, 25, 26, 27 của spec.
7. Dừng để người giao việc đọc diff (không `git commit` theo `AGENTS.md`).

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30" && node scripts/try-request.js GET "/tasks?due_to=14-12-2026" && node scripts/try-request.js GET "/tasks?due_from=" && node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: Cả 4 lệnh đều trả HTTP 400 với JSON chứa error.code là "INVALID_QUERY"; mã thoát 0.

### Task 6: Lọc theo khoảng hạn due_from, due_to và kết hợp AND trong src/routes/tasks.js

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 3 (bước lọc `q`); Task 4 (bước lọc `assigneeId`); Task 5 (`filters.dueFrom`, `filters.dueTo` từ `parseTaskFilters(query)` và `daysBetween` từ `src/utils/date.js`).
- Produces: Hai bước lọc khoảng hạn `dueFrom` và `dueTo` trong `handleListTasks` (loại việc có `due_date === null`, giữ các ngày biên bằng `daysBetween`) kết hợp logic AND cùng `done`, `q`, `assignee_id`, giữ nguyên thứ tự gốc và cấu trúc JSON của mảng việc.

1. Trong `handleListTasks` của `src/routes/tasks.js`, sau bước lọc `assigneeId`, thêm nhánh lọc `dueFrom`: nếu `filters.dueFrom !== null`, giữ các việc có `t.due_date !== null && daysBetween(filters.dueFrom, t.due_date) >= 0`.
2. Thêm nhánh lọc `dueTo`: nếu `filters.dueTo !== null`, giữ các việc có `t.due_date !== null && daysBetween(t.due_date, filters.dueTo) >= 0`.
3. Giữ nguyên phép lọc tuần tự bằng `tasks.filter(...)` trên bản đọc từ `readTasks()` để cả 5 bộ lọc (`done`, `q`, `assignee_id`, `due_from`, `due_to`) áp dụng theo logic AND, giữ đúng thứ tự gốc trong `data/tasks.json` và trả `200 []` khi không có việc khớp.
4. Đối chiếu Tiêu chí 11, 12, 13, 14, 15, 16, 17, 18 của spec trên bản sao dữ liệu `data/tasks.json`.
5. Dừng để người giao việc đọc diff (không `git commit` theo `AGENTS.md`).

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?due_from=2026-12-14" && node scripts/try-request.js GET "/tasks?due_to=2026-12-10" && node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-13" && node scripts/try-request.js GET "/tasks?q=dang%20nhap&assignee_id=3&done=false&due_from=2026-12-01&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20" && node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-08&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?q=android&done=true"`
Expected: Lần lượt 8 phản hồi HTTP 200: due_from=2026-12-10&due_to=2026-12-14 trả mảng 3 việc [#2, #3, #5]; due_from=2026-12-14 trả mảng 2 việc [#3, #6]; due_to=2026-12-10 trả mảng 2 việc [#1, #2]; due_from=2026-12-13&due_to=2026-12-13 trả mảng 1 việc [#5]; tổ hợp đủ 5 tham số trả mảng 1 việc [#5]; assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20 trả mảng 1 việc [#3]; assignee_id=1&due_from=2026-12-08&due_to=2026-12-14 trả mảng rỗng []; q=android&done=true trả mảng rỗng []; mã thoát 0.

### Task 7: Cập nhật hợp đồng API GET /tasks trong docs/api.md

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Task 2, Task 3, Task 4, Task 5, Task 6 (hành vi hoàn chỉnh của 5 tham số `done`, `q`, `assignee_id`, `due_from`, `due_to`, logic AND và lỗi `400 INVALID_QUERY` trên `GET /tasks`).
- Produces: Dòng `GET /tasks` cập nhật trong bảng `docs/api.md` liệt kê đủ 5 tham số query `snake_case`, quy tắc lọc AND và mã lỗi `400 INVALID_QUERY` để app di động của Hà gọi theo.

1. Mở `docs/api.md` và cập nhật duy nhất dòng bảng của `GET /tasks` (dòng 7).
2. Ghi rõ ở cột "Trả về": `200`, mảng việc giữ nguyên cấu trúc và thứ tự gốc; hỗ trợ 5 tham số query kết hợp AND gồm `done` (`true`/`false`), `q` (chuỗi con trong `title`, không phân biệt hoa/thường và dấu tiếng Việt, rỗng thì bỏ qua), `assignee_id` (số nguyên dương), `due_from` và `due_to` (`YYYY-MM-DD`, tính gồm ngày biên, loại việc `due_date: null`).
3. Giữ nguyên cột "Lỗi" là `400 INVALID_QUERY` (áp dụng cho giá trị sai, tham số lạ, tham số lặp lại và `due_from > due_to`) và không thêm mã lỗi mới vào danh sách cuối tệp `docs/api.md`.
4. Dừng để người giao việc đọc diff (không `git commit` theo `AGENTS.md`).

Run: `node -e "const fs = require('node:fs'); const assert = require('node:assert/strict'); const md = fs.readFileSync('docs/api.md', 'utf8'); const row = md.split(/\r?\n/).find(l => l.startsWith('| GET |') && l.includes('/tasks') && l.indexOf('/tasks/:id') === -1); assert.ok(row); for (const token of ['done', 'q', 'assignee_id', 'due_from', 'due_to', 'INVALID_QUERY']) assert.ok(row.includes(token), token); console.log('docs/api.md GET /tasks: OK');"`
Expected: In ra dòng "docs/api.md GET /tasks: OK" và mã thoát 0 (dòng GET /tasks chứa đủ 5 tham số done, q, assignee_id, due_from, due_to và mã lỗi INVALID_QUERY).

### Task 8: Thêm bộ test tự động trong test/task-search-filter.test.js và chạy kiểm hồi quy

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: Task 1 (`normalizeSearchText` từ `src/utils/input.js`); Task 2, Task 3, Task 4, Task 5, Task 6 (hành vi hoàn chỉnh của `GET /tasks`); Task 7 (hợp đồng API trong `docs/api.md`); hàm `startApp` có sẵn trong `test/test-helpers.js`.
- Produces: Tệp test mới `test/task-search-filter.test.js` gồm 7 bài `test(...)` sử dụng `node:test` và `node:assert/strict`, không chỉnh sửa `test/tasks.test.js` và `test/reports.test.js`.

1. Tạo tệp mới `test/task-search-filter.test.js` dùng `node:test`, `node:assert/strict`, `startApp` từ `./test-helpers` và `normalizeSearchText` từ `../src/utils/input`, khai báo dữ liệu mẫu 6 việc khớp các kịch bản trong spec (gồm việc có dấu tiếng Việt, `Đ`, nhiều khoảng trắng, `due_date: null`, `done: true/false` và nhiều `assignee_id`).
2. Viết 7 bài `test(...)` trong `test/task-search-filter.test.js`:
   - Bài 1: kiểm tra đơn vị `normalizeSearchText` (hoa/thường, khoảng trắng thừa, dấu tiếng Việt, `Đ`/`đ` thành `d`, chuỗi rỗng/toàn khoảng trắng/`null` trả `null`).
   - Bài 2: tương thích ngược `GET /tasks` (đủ 6 việc đúng thứ tự và đủ 5 trường `id`, `title`, `assignee_id`, `due_date`, `done`), `GET /tasks?done=true`, kiểm tra `app.readTasks()` giữ nguyên sau khi gọi `GET`.
   - Bài 3: tìm kiếm `q` cho 6 trường hợp: `  DANG   NHAP  ` trả `[#1, #5]`, `dat phong` trả `[#4]`, `báo cáo` trả `[#3]`, `Linh` trả `[]`, `q=` trả đủ 6 việc, `q=%20%20%20` trả đủ 6 việc.
   - Bài 4: lọc `assignee_id` cho `assignee_id=3` trả `[#1, #5]` và `assignee_id=99` trả `[]`.
   - Bài 5: lọc khoảng hạn `due_from`, `due_to` cho cả hai đầu (`2026-12-10`..`2026-12-14` trả `[#2, #3, #5]`, loại `#4`), chỉ `due_from=2026-12-14` trả `[#3, #6]`, chỉ `due_to=2026-12-10` trả `[#1, #2]`, và ngày trùng biên `2026-12-13`..`2026-12-13` trả `[#5]`.
   - Bài 6: kết hợp nhiều bộ lọc (AND) cho 4 trường hợp: đủ 5 tham số trả `[#5]`, `assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20` trả `[#3]`, `assignee_id=1&due_from=2026-12-08&due_to=2026-12-14` trả `[]`, và `q=android&done=true` trả `[]`.
   - Bài 7: đầu vào không hợp lệ đều trả HTTP `400` với `error.code === 'INVALID_QUERY'`: tham số lạ (`foo=bar`), tham số lặp lại (`assignee_id=2&assignee_id=3`, `q=a&q=b`), `assignee_id` sai (`abc`, `0`, `-1`, rỗng), `due_from`/`due_to` sai (`2026-02-30`, `14-12-2026`, `due_from=`, `due_to=`), `due_from > due_to` (`2026-12-20`..`2026-12-10`), `done` sai (`maybe`, rỗng).
3. Không sửa `test/tasks.test.js`, `test/reports.test.js` và không đụng `data/`; chạy lệnh kiểm hồi quy theo Tiêu chí 30 của spec.
4. Dừng để người giao việc đọc diff (không `git commit` theo `AGENTS.md`).

Run: `npm run check && git status --short data/`
Expected: In "Kiểm tên: 0 lỗi.", bộ test báo "ℹ tests 13", "ℹ pass 13", "ℹ fail 0" (6 test cũ + 7 test mới trong test/task-search-filter.test.js), mã thoát 0; lệnh git status --short data/ không in dòng nào.

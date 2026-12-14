# Spec: Tìm kiếm và lọc danh sách việc trên `GET /tasks`

Ngày: 14/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story

- Là Hà (phát triển màn hình "Việc của nhóm" trên app di động), mình muốn `GET /tasks` hỗ trợ tìm việc theo từ khóa trong tên việc và lọc theo người phụ trách, trạng thái xong/chưa xong, và khoảng hạn "từ ngày ... đến ngày ..." (bật nhiều bộ lọc cùng lúc theo kiểu thỏa hết), để người dùng nhanh chóng tìm đúng việc trên điện thoại kể cả khi gõ không dấu, chữ hoa hoặc thừa khoảng trắng.
- Là chị Linh (trưởng nhóm họp sáng thứ Hai), mình muốn lọc danh sách việc theo từng thành viên trong khoảng hạn của tuần đó (không lẫn các việc chưa đặt hạn), để theo dõi tiến độ nhóm chính xác trong buổi họp.

## Hợp đồng API và thiết kế

### Endpoint và định dạng phản hồi

- Endpoint: `GET /tasks` (giữ nguyên đường dẫn, không thêm route mới).
- Phản hồi thành công: HTTP `200`, trả về mảng các object việc giữ nguyên cấu trúc `{ id, title, assignee_id, due_date, done }` và giữ nguyên thứ tự gốc trong `data/tasks.json`. Không có việc nào khớp thì trả `200` với mảng rỗng `[]`. Không làm thay đổi dữ liệu trong `data/`.
- Phản hồi lỗi: HTTP `400`, dùng khuôn chuẩn `{ "error": { "code": "INVALID_QUERY", "message": "..." } }` cho mọi lỗi tham số query (không thêm mã lỗi mới).

### Các tham số query được phép

Chỉ chấp nhận đúng 5 tham số (`snake_case`). Khi bật nhiều tham số cùng lúc, áp dụng logic **AND** (việc phải thỏa mãn tất cả điều kiện đang bật):

| Tham số | Ý nghĩa và quy tắc lọc | Khi giá trị sai hoặc rỗng |
|---|---|---|
| `done` | *(Đã có)* Chỉ nhận `true` hoặc `false`, lọc theo `task.done`. | Giá trị khác hoặc rỗng (`done=`) → `400 INVALID_QUERY`. |
| `q` | Tìm chuỗi con trong `task.title`. Chuẩn hóa cả `q` và `task.title` trước khi so khớp: bỏ khoảng trắng đầu/cuối, gom nhiều khoảng trắng liên tiếp thành 1 dấu cách, bỏ dấu tiếng Việt (kể cả `đ`/`Đ` → `d`), chuyển về chữ thường. Chỉ tìm trong `title`, không tìm theo tên người phụ trách. | Rỗng (`q=`) hoặc chỉ gồm khoảng trắng (`q=%20%20`) → bỏ qua điều kiện tìm kiếm (trả theo các bộ lọc còn lại, HTTP `200`). |
| `assignee_id` | Số nguyên dương là mã thành viên, lọc theo `task.assignee_id === assignee_id`. Nếu là số nguyên dương hợp lệ nhưng không khớp việc nào (kể cả không có trong `data/members.json`) → trả `200 []`. | Không phải số nguyên dương (`abc`, `0`, `-1`) hoặc rỗng (`assignee_id=`) → `400 INVALID_QUERY`. |
| `due_from` | Ngày có thật dạng `YYYY-MM-DD`. Dùng được độc lập hoặc cùng `due_to`. Giữ các việc có `due_date !== null` và `due_date >= due_from` (tính cả ngày biên). | Sai định dạng, ngày không có thật (`2026-02-30`) hoặc rỗng (`due_from=`) → `400 INVALID_QUERY`. |
| `due_to` | Ngày có thật dạng `YYYY-MM-DD`. Dùng được độc lập hoặc cùng `due_from`. Giữ các việc có `due_date !== null` và `due_date <= due_to` (tính cả ngày biên). | Sai định dạng, ngày không có thật hoặc rỗng (`due_to=`) → `400 INVALID_QUERY`. |

### Quy tắc kiểm tra chéo

- **Tham số lạ:** Bất kỳ khóa query nào ngoài 5 tên `done`, `q`, `assignee_id`, `due_from`, `due_to` → `400 INVALID_QUERY`.
- **Tham số lặp lại:** Bất kỳ tham số nào xuất hiện nhiều hơn 1 lần trong cùng URL (ví dụ `?assignee_id=2&assignee_id=3`) → `400 INVALID_QUERY`.
- **Ngược khoảng ngày:** Khi truyền cả `due_from` và `due_to` mà `due_from > due_to` → `400 INVALID_QUERY`.
- **Việc chưa có hạn (`due_date: null`):** Khi có bật `due_from` hoặc `due_to` thì loại khỏi kết quả.

### Cách tổ chức mã nguồn (đã chọn: Cách 1)

- `src/utils/input.js`: thêm và xuất hàm `normalizeSearchText(text)` (tận dụng `cleanTitle` có sẵn, bỏ dấu tiếng Việt kể cả `đ`/`Đ` → `d`, chuyển chữ thường; trả `null` nếu rỗng/toàn khoảng trắng). Giữ nguyên hành vi của `parseId`, `cleanTitle`, `parseFlag`.
- `src/routes/tasks.js`: thêm hàm nội bộ (không xuất trong `module.exports`, tuân thủ `scripts/check-names.js`) để kiểm tra toàn bộ query (tận dụng `parseFlag`, `parseId`, `normalizeSearchText`, `isValidDate`, `daysBetween` có sẵn); `handleListTasks` trả `400 INVALID_QUERY` nếu có lỗi, ngược lại lọc danh sách từ `readTasks()` theo thứ tự gốc và trả `200`.
- `docs/api.md`: cập nhật dòng `GET /tasks` ghi đủ 5 tham số query để làm hợp đồng với app của Hà.
- `test/`: thêm tệp test mới trong `test/` (không sửa các tệp test có sẵn); không sửa `src/server.js`, `src/store.js`, `src/utils/date.js`, `src/utils/http.js`, `data/`, `scripts/`, `tools/task-board/`, `package.json`.

## Tiêu chí chấp nhận

Các lệnh `node scripts/try-request.js` dưới đây chạy trên bản sao của `data/tasks.json` (6 việc: `#1` "Duyệt giao diện màn hình đăng nhập" — Hà `#3`, `2026-12-08`, `done: true`; `#2` "Chuẩn bị dữ liệu demo" — Nam `#2`, `2026-12-10`, `done: false`; `#3` "Gửi báo cáo tuần" — Nam `#2`, `2026-12-14`, `done: false`; `#4` "Đặt phòng họp tầng 3" — Linh `#1`, `due_date: null`, `done: false`; `#5` "Sửa lỗi đăng nhập trên Android" — Hà `#3`, `2026-12-13`, `done: false`; `#6` "Viết hướng dẫn cài đặt" — Bình `#4`, `2026-12-18`, `done: false`).

### Tương thích ngược

1. `node scripts/try-request.js GET /tasks`
   - Kỳ vọng: HTTP `200`, mảng 6 việc đúng thứ tự `#1, #2, #3, #4, #5, #6`, mỗi việc giữ nguyên đủ 5 trường (`id`, `title`, `assignee_id`, `due_date`, `done`).
2. `node scripts/try-request.js GET "/tasks?done=true"`
   - Kỳ vọng: HTTP `200`, mảng 1 việc: `#1` ("Duyệt giao diện màn hình đăng nhập").

### Tìm kiếm theo tên việc (`q`)

3. `node scripts/try-request.js GET "/tasks?q=%20%20DANG%20%20%20NHAP%20%20"`
   - Kỳ vọng: HTTP `200`, mảng 2 việc đúng thứ tự: `#1` ("Duyệt giao diện màn hình đăng nhập"), `#5` ("Sửa lỗi đăng nhập trên Android") — kiểm tra khớp chuỗi con, không dấu, chữ hoa và gom khoảng trắng thừa ở đầu, cuối, giữa.
4. `node scripts/try-request.js GET "/tasks?q=dat%20phong"`
   - Kỳ vọng: HTTP `200`, mảng 1 việc: `#4` ("Đặt phòng họp tầng 3") — kiểm tra chuyển `Đ`/`đ` → `d` và không phân biệt hoa/thường.
5. `node scripts/try-request.js GET "/tasks?q=b%C3%A1o%20c%C3%A1o"`
   - Kỳ vọng: HTTP `200`, mảng 1 việc: `#3` ("Gửi báo cáo tuần") — kiểm tra tìm kiếm có dấu tiếng Việt.
6. `node scripts/try-request.js GET "/tasks?q=Linh"`
   - Kỳ vọng: HTTP `200`, mảng rỗng `[]` — xác nhận chỉ tìm trong `title`, không tìm theo tên người phụ trách.
7. `node scripts/try-request.js GET "/tasks?q="`
   - Kỳ vọng: HTTP `200`, mảng đủ 6 việc `#1, #2, #3, #4, #5, #6` — biên: giá trị `q` rỗng thì bỏ qua điều kiện tìm kiếm.
8. `node scripts/try-request.js GET "/tasks?q=%20%20%20"`
   - Kỳ vọng: HTTP `200`, mảng đủ 6 việc `#1, #2, #3, #4, #5, #6` — biên: `q` chỉ gồm khoảng trắng thì bỏ qua điều kiện tìm kiếm.

### Lọc theo người phụ trách (`assignee_id`)

9. `node scripts/try-request.js GET "/tasks?assignee_id=3"`
   - Kỳ vọng: HTTP `200`, mảng 2 việc đúng thứ tự: `#1` ("Duyệt giao diện màn hình đăng nhập"), `#5` ("Sửa lỗi đăng nhập trên Android").
10. `node scripts/try-request.js GET "/tasks?assignee_id=99"`
    - Kỳ vọng: HTTP `200`, mảng rỗng `[]` — biên: số nguyên dương không có thành viên / không có việc khớp.

### Lọc theo khoảng hạn (`due_from`, `due_to`)

11. `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
    - Kỳ vọng: HTTP `200`, mảng 3 việc đúng thứ tự: `#2` ("Chuẩn bị dữ liệu demo"), `#3` ("Gửi báo cáo tuần"), `#5` ("Sửa lỗi đăng nhập trên Android") — tính gồm cả hai ngày biên và loại bỏ việc `#4` có `due_date: null`.
12. `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
    - Kỳ vọng: HTTP `200`, mảng 2 việc đúng thứ tự: `#3` ("Gửi báo cáo tuần"), `#6` ("Viết hướng dẫn cài đặt") — chỉ truyền đầu `due_from`, tính ngày biên, loại `#4`.
13. `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
    - Kỳ vọng: HTTP `200`, mảng 2 việc đúng thứ tự: `#1` ("Duyệt giao diện màn hình đăng nhập"), `#2` ("Chuẩn bị dữ liệu demo") — chỉ truyền đầu `due_to`, tính ngày biên, loại `#4`.
14. `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-13"`
    - Kỳ vọng: HTTP `200`, mảng 1 việc: `#5` ("Sửa lỗi đăng nhập trên Android") — biên: `due_from` bằng `due_to`.

### Kết hợp nhiều điều kiện (AND)

15. `node scripts/try-request.js GET "/tasks?q=dang%20nhap&assignee_id=3&done=false&due_from=2026-12-01&due_to=2026-12-14"`
    - Kỳ vọng: HTTP `200`, mảng 1 việc: `#5` ("Sửa lỗi đăng nhập trên Android") — kết hợp cả 5 tham số cùng lúc.
16. `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false&due_from=2026-12-14&due_to=2026-12-20"`
    - Kỳ vọng: HTTP `200`, mảng 1 việc: `#3` ("Gửi báo cáo tuần") — tình huống chị Linh lọc việc chưa xong của Nam có hạn trong tuần họp.
17. `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-08&due_to=2026-12-14"`
    - Kỳ vọng: HTTP `200`, mảng rỗng `[]` — việc `#4` của chị Linh chưa có hạn (`due_date: null`) nên không tính là việc có hạn trong tuần.
18. `node scripts/try-request.js GET "/tasks?q=android&done=true"`
    - Kỳ vọng: HTTP `200`, mảng rỗng `[]` — kết hợp nhiều bộ lọc nhưng không có việc nào thỏa đồng thời.

### Trường hợp biên và đầu vào không hợp lệ

19. `node scripts/try-request.js GET "/tasks?foo=bar"`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (tham số lạ không được hỗ trợ).
20. `node scripts/try-request.js GET "/tasks?assignee_id=2&assignee_id=3"`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (tham số lặp lại cùng tên).
21. `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (`assignee_id` không phải số).
22. `node scripts/try-request.js GET "/tasks?assignee_id=0"`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (`assignee_id` không phải số nguyên dương).
23. `node scripts/try-request.js GET "/tasks?assignee_id="`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (`assignee_id` rỗng).
24. `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (`due_from` là ngày không có thật).
25. `node scripts/try-request.js GET "/tasks?due_to=14-12-2026"`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (`due_to` sai định dạng `YYYY-MM-DD`).
26. `node scripts/try-request.js GET "/tasks?due_from="`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (`due_from` rỗng).
27. `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (`due_from` lớn hơn `due_to`).
28. `node scripts/try-request.js GET "/tasks?done=maybe"`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (`done` không phải `true` hoặc `false`).
29. `node scripts/try-request.js GET "/tasks?done="`
    - Kỳ vọng: HTTP `400`, mã lỗi `INVALID_QUERY` (`done` rỗng).

### Giữ phần cũ chạy đúng và bảo toàn dữ liệu

30. `npm run check` (và kiểm tra `git status --short data/`)
    - Kỳ vọng: in `Kiểm tên: 0 lỗi.`, toàn bộ test qua hết, mã thoát `0`; `git status --short data/` không in gì (không đổi dữ liệu trong `data/`).

## Ngoài phạm vi

- Tìm kiếm theo tên người phụ trách (chị Linh: để lần sau).
- Sắp xếp danh sách kết quả (`sort`) và chia trang (`limit`/`offset`) (chị Linh: lần này chưa cần, giữ nguyên thứ tự hiện tại).
- Lọc riêng các việc chưa giao cho ai (`assignee_id: null`).
- Các bộ lọc theo hạn tương đối như `overdue`, "hôm nay", "tuần này" (báo cáo tuần đã có `GET /reports/weekly`).
- Thay đổi cấu trúc JSON trả về của `GET /tasks` (vẫn trả mảng việc, không bọc thêm object hoặc trường tổng số).
- Tạo mã lỗi mới ngoài danh sách hiện có trong `docs/api.md`.

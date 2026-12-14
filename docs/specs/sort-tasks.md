# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt & phản biện: Nam · Trạng thái: đã sửa sau phản biện (một số điểm biên chờ chị Linh duyệt)
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (đủ 6 việc #1 đến #6, trong đó việc #4 có `due_date: null`). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo đúng thứ tự (hoặc mã lỗi).
1. Xếp theo hạn, hạn sớm trước (việc chưa đặt hạn `#4` xếp cuối — chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, đủ 6 việc theo thứ tự `#1, #2, #5, #3, #6, #4`.
2. Xếp theo hạn, hạn muộn trước (việc chưa đặt hạn `#4` vẫn xếp cuối để việc có hạn luôn lên trước — chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, đủ 6 việc theo thứ tự `#6, #3, #5, #2, #1, #4`.
3. Xếp theo tên tiếng Việt A đến Z (`Đ` của `#4` đứng sau `D` của `#1` và trước `G` của `#3` — chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, đủ 6 việc theo thứ tự `#2, #1, #4, #3, #5, #6`.
4. Xếp theo tên tiếng Việt ngược Z đến A (nhất quán quy tắc dấu trừ là xếp ngược của Hà — chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, đủ 6 việc theo thứ tự `#6, #5, #3, #4, #1, #2`.
5. Kết hợp lọc `done=false` với xếp theo hạn sớm trước (tình huống app Hà hay gọi): `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, 5 việc theo thứ tự `#2, #5, #3, #6, #4`.
6. Kết hợp lọc `done=false` với xếp theo hạn muộn trước: `node scripts/try-request.js GET "/tasks?done=false&sort=-due_date"` → HTTP 200, 5 việc theo thứ tự `#6, #3, #5, #2, #4`.
7. Kết hợp lọc `done=true` với xếp theo hạn (biên: danh sách sau lọc chỉ còn 1 việc): `node scripts/try-request.js GET "/tasks?done=true&sort=due_date"` → HTTP 200, 1 việc `#1`.
8. Giá trị `sort` không hợp lệ (như `done=maybe`, lời Hà): `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY`.
9. Giá trị `sort` rỗng (nhất quán với `GET /tasks?done=` hiện trả `400 INVALID_QUERY` — chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, mã lỗi `INVALID_QUERY`.
10. Giá trị `sort` viết hoa sai quy ước `snake_case`: `node scripts/try-request.js GET "/tasks?sort=DUE_DATE"` → HTTP 400, mã lỗi `INVALID_QUERY`.
11. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, như hiện nay, đủ 6 việc `#1, #2, #3, #4, #5, #6` theo số việc.
12. Không ảnh hưởng phần cũ và dữ liệu: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận đúng bốn giá trị chữ thường: `due_date`, `-due_date`, `title`, `-title` (dấu trừ là xếp ngược, lời Hà; bổ sung `-title` để nhất quán quy tắc dấu trừ — chờ chị Linh duyệt).
- Không gửi `sort` thì giữ thứ tự gốc như hiện nay (lời chị Linh).
- Việc chưa đặt hạn (`due_date: null`, ví dụ việc `#4`) không bị loại khỏi danh sách khi xếp theo hạn và luôn đứng ở cuối danh sách cho cả `due_date` lẫn `-due_date` (đề xuất — chờ chị Linh duyệt).
- Xếp theo tên (`title`, `-title`) so sánh theo thứ tự chữ cái tiếng Việt (`localeCompare('vi')`) để chữ `Đ` đứng sau `D`, trước `G` (đề xuất — chờ chị Linh duyệt).
- Trường hợp hai việc có cùng giá trị xếp (trùng `due_date`, cùng `due_date: null`, hoặc trùng `title`): giữ ổn định theo `id` tăng dần (đề xuất — chờ chị Linh duyệt).
- Kết hợp được với `done=true|false`: lọc theo `done` trước, rồi xếp trên mảng kết quả (không làm đổi dữ liệu trong `data/`).
- Giá trị `sort` sai hoặc rỗng (`sort=`) trả `400 INVALID_QUERY` qua `sendError`, giống cách `done=maybe` và `done=` đang báo lỗi (lời Hà; riêng `sort=` trả 400 để nhất quán với `done=` — chờ chị Linh duyệt).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.

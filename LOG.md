# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Sinh viên (chưa điền — cập nhật trước khi nộp)
- Lớp: (chưa điền — cập nhật trước khi nộp)
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 14/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc dự án xong, đưa 4 phương án A–D (khuyên A). Hỏi: "Ngoài `done` đã có, chị Linh và Hà cần `GET /tasks` hỗ trợ những tiêu chí tìm kiếm và lọc nào?" | Lựa chọn | Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn "từ ngày ... đến ngày ...". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay. | Lời Hà |
| 2 | Đưa 3 phương án A–C (khuyên B). Hỏi: "Khi người dùng nhập từ khóa để tìm trong tên việc (`title`), API nên khớp chuỗi con theo quy tắc chữ hoa/thường và dấu tiếng Việt như thế nào?" | Lựa chọn | Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. | Lời Hà |
| 3 | Đưa 3 phương án A–C (khuyên A). Hỏi: "Nếu app gửi từ khóa tìm kiếm rỗng hoặc chỉ toàn khoảng trắng (ví dụ `?q=` hoặc `?q=%20%20`), API nên xử lý thế nào?" | Lựa chọn | Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. | Lời Hà |
| 4 | Đưa 4 phương án A–D (khuyên A). Hỏi: "Với bộ lọc theo hạn 'từ ngày ... đến ngày ...' (định dạng `YYYY-MM-DD`), API nên áp dụng quy tắc nào cho việc truyền một đầu ngày, hai ngày biên và các việc chưa có hạn (`due_date: null`, ví dụ việc #4)?" | Lựa chọn | Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. Về việc cho phép truyền một đầu ngày và tính cả hai ngày biên thì mình đồng ý Phương án A. | Lời chị Linh |
| 5 | Đưa 2 phương án A–B (khuyên A). Hỏi: "Nếu yêu cầu gửi cả 'từ ngày' và 'đến ngày' nhưng 'từ ngày' lớn hơn 'đến ngày' (ví dụ từ `2026-12-20` đến `2026-12-10`), API nên trả về gì?" | Lựa chọn | Đồng ý Phương án A: nếu từ ngày lớn hơn đến ngày thì trả lỗi 400 với mã `INVALID_QUERY`. | Đồng ý đề xuất |
| 6 | Đưa 3 phương án A–C (khuyên A). Hỏi: "Khi lọc theo người phụ trách với một số nguyên dương hợp lệ nhưng không tồn tại trong danh sách thành viên (`data/members.json`, ví dụ `assignee_id=99`), API nên trả về gì?" | Lựa chọn | Hà: Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ "Không tìm thấy việc nào". Mình chọn Phương án A: chỉ kiểm tra định dạng số nguyên dương, không có việc khớp thì trả 200 `[]`. | Lời Hà |
| 7 | Đưa 3 phương án A–C (khuyên A: `q`, `assignee_id`, `due_from`, `due_to`). Hỏi: "Hà và chị Linh muốn đặt tên các tham số query mới trên `GET /tasks` như thế nào (bên cạnh `done` đã có)?" | Lựa chọn | Hà: Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó. Mình đồng ý Phương án A: dùng `q`, `assignee_id`, `due_from`, `due_to` (và ghi vào `docs/api.md` khi làm). | Lời Hà |
| 8 | Đưa 3 phương án A–C (khuyên A: `400 INVALID_QUERY`). Hỏi: "Khi giá trị của `assignee_id` hoặc `due_from`/`due_to` không hợp lệ, API nên trả `400` kèm mã lỗi (`code`) nào trong các mã đã có ở `docs/api.md`?" | Lựa chọn | Hà: App rẽ nhánh theo mã lỗi như bây giờ (`done=maybe` đang trả 400 `INVALID_QUERY`). Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình. Mình chọn Phương án A: dùng thống nhất 400 `INVALID_QUERY` cho mọi lỗi tham số query của `GET /tasks` (kể cả tham số lạ không hỗ trợ). | Lời Hà |
| 9 | Đưa 3 phương án A–C (khuyên A). Hỏi: "Vì `POST /tasks` cho phép tạo việc chưa có người phụ trách (`assignee_id: null`), đợt này `GET /tasks` có cần hỗ trợ lọc riêng các việc chưa giao cho ai không?" | Lựa chọn | Đồng ý Phương án A: đợt này chưa lọc việc chưa giao cho ai (đưa vào mục Ngoài phạm vi), `assignee_id` chỉ nhận số nguyên dương để dùng lại `parseId` có sẵn. | Đồng ý đề xuất |
| 10 | Đưa 3 phương án A–C (khuyên A). Hỏi: "Khác với `q`, nếu các tham số lọc khác được gửi với giá trị rỗng (ví dụ `?assignee_id=`, `?due_from=`, `?due_to=`), API nên xử lý thế nào?" | Lựa chọn | Đồng ý Phương án A: chỉ riêng `q` bỏ qua khi rỗng hoặc toàn khoảng trắng; các tham số lọc khác (`done`, `assignee_id`, `due_from`, `due_to`) nếu gửi rỗng sẽ trả 400 `INVALID_QUERY` để nhất quán với hành vi `done=` hiện tại. | Đồng ý đề xuất |
| 11 | Nêu 3 cách làm (Cách 1: thêm `normalizeSearchText` ở `src/utils/input.js` + `parseTaskFilters` nội bộ ở `src/routes/tasks.js`; Cách 2: viết gộp; Cách 3: tách `src/utils/task-filter.js`), đề xuất Cách 1. Hỏi: "Bạn chọn cách làm nào để mình bắt đầu trình bày chi tiết từng phần của thiết kế?" | Cách làm | Cách 1. | Đồng ý đề xuất |
| 12 | Trình bày Phần 1/3 (User story, Phạm vi và Hợp đồng API `GET /tasks`, đề xuất thêm từ chối tham số lặp). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Hà: Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay (mảng việc, mỗi việc đủ các trường), app đang đọc đúng dạng đó. Chỉnh câu User story theo đúng mẫu "Là ..., mình muốn ..., để ..." (thay cho "Với vai trò..."). Phần còn lại đúng rồi, mời trình bày Phần 2/3. | Lời Hà |
| 13 | Trình bày Phần 2/3 (Cấu trúc mã nguồn theo Cách 1: `normalizeSearchText`, `parseTaskFilters` không export, cập nhật `docs/api.md`, thêm tệp test mới). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Đúng rồi, mời bạn trình bày Phần 3/3. | Đồng ý đề xuất |
| 14 | Trình bày Phần 3/3 (21 tiêu chí chấp nhận chạy `try-request.js` trên `data/tasks.json`). Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Các kết quả đếm đúng, bổ sung 3 điểm: thêm tiêu chí `npm run check` và `git status --short data/`; thêm tiêu chí `GET "/tasks?q=Linh"` → `200 []` (chỉ tìm trong `title`); tách các tiêu chí gộp thành 1 lệnh mỗi dòng rồi ghi spec vào `docs/specs/task-search-filter.md` và dừng. | Mình quyết (đảm bảo kiểm phần cũ, kiểm yêu cầu chỉ tìm tên việc và dễ đối chiếu từng tiêu chí) |
| 15 | Báo đã bổ sung đủ 3 điểm và ghi spec vào `docs/specs/task-search-filter.md`, không sửa tệp nào khác, không commit, dừng chờ duyệt. | Khác | (Chưa gửi câu duyệt ở chặng 2; kiểm spec ở chặng 3 rồi mới xác nhận dừng.) | Mình quyết (commit nhật ký brainstorm trước khi duyệt spec) |

*Ghi chú về trình tự hỏi đáp:* Agent bỏ qua bước đặt "Câu mở" về lý do ban đầu (đi thẳng sang câu hỏi lựa chọn phạm vi), sau đó thực hiện đủ các bước: câu lựa chọn kèm đề xuất → nêu 3 cách làm → trình bày lại 3 phần kèm "Điều gì sai hoặc còn thiếu?" → ghi spec khi đã xác nhận.

## 2. Quyết định đã chốt

- Tìm kiếm bằng tham số `q` chỉ tìm chuỗi con trong tên việc (`title`), không tìm theo tên người phụ trách; không phân biệt hoa/thường, bỏ dấu tiếng Việt (kể cả `đ`/`Đ` → `d`), gom khoảng trắng thừa ở đầu/cuối/giữa (lời Hà và lời chị Linh).
- Bộ lọc gồm 4 tiêu chí kết hợp theo logic AND: `done` (đã có), `assignee_id` (số thành viên), `due_from` và `due_to` (khoảng hạn `YYYY-MM-DD`); tên tham số theo `snake_case` và sẽ cập nhật vào `docs/api.md` (lời Hà, đề xuất của agent mình đồng ý).
- Cho phép truyền một đầu ngày (`due_from` hoặc `due_to`) hoặc cả hai, tính gồm cả hai ngày biên; khi lọc theo hạn thì loại bỏ các việc chưa đặt hạn (`due_date: null`) (lời chị Linh, đề xuất của agent mình đồng ý).
- Khi `q` rỗng (`q=`) hoặc toàn khoảng trắng thì bỏ qua điều kiện tìm kiếm; còn các tham số lọc khác (`done`, `assignee_id`, `due_from`, `due_to`) gửi rỗng đều trả `400 INVALID_QUERY` (lời Hà, đề xuất của agent mình đồng ý).
- Khi lọc hợp lệ nhưng không có việc nào khớp (kể cả `assignee_id=99` không có trong `members.json`) thì trả `200 []`, giữ nguyên cấu trúc mảng việc và thứ tự danh sách hiện tại (lời Hà và lời chị Linh).
- Dùng thống nhất `400 INVALID_QUERY` cho mọi lỗi tham số query: giá trị sai định dạng, ngày không có thật, `due_from > due_to`, tham số lạ không hỗ trợ và tham số lặp lại nhiều lần (lời Hà, đề xuất của agent mình đồng ý).
- Ngoài phạm vi đợt này: tìm theo tên người phụ trách, sắp xếp, chia trang, lọc việc chưa giao (`assignee_id: null`), bộ lọc hạn tương đối (lời chị Linh, đề xuất của agent mình đồng ý).
- Tổ chức mã nguồn theo Cách 1: thêm `normalizeSearchText` vào `src/utils/input.js`, viết `parseTaskFilters` nội bộ trong `src/routes/tasks.js` (không export để đạt `check-names.js`), tái sử dụng `cleanTitle`, `parseFlag`, `parseId`, `isValidDate`, `daysBetween` (đề xuất của agent mình đồng ý).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): `Kết quả: 6/7 mục đạt.` (chưa đạt mục kiểm lệnh cho tiêu chí 30 `git status --short data/`).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự sửa tay (AI-0): (1) thêm dòng đầu ghi ngày, người viết, người duyệt, trạng thái và yêu cầu gốc của chị Linh; (2) bổ sung tiêu chí 17 (`assignee_id=1&due_from=2026-12-08&due_to=2026-12-14` → `200 []`) để kiểm rõ việc `#4` của chị Linh có `due_date: null` bị loại khỏi tuần họp; (3) gộp kiểm tra `git status --short data/` vào cùng tiêu chí 30 với `npm run check` để đạt chuẩn lệnh kiểm. Đã đếm tay đối chiếu toàn bộ 30 tiêu chí với `data/tasks.json` và đối chiếu từng ý với `starter/requester-notes.md`.
- `node check.mjs spec <tệp spec>` sau khi sửa: `Kết quả: 7/7 mục đạt.` (30 tiêu chí, đủ 7/7 loại trường hợp biên).

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Lần đầu (bản agent viết): `Kết quả: 6/7 mục đạt.` (Task 8 ghi "kiểm tra toàn bộ dự án" bị gắn cờ làm/kiểm cả tính năng). Sau khi tự sửa tay: `Kết quả: 7/7 mục đạt.` (8 task, phủ 28/28 tiêu chí truy vấn của spec).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Agent chia 8 task rất nhỏ (mỗi task chạm đúng 1 tệp, phủ 28/28 tiêu chí, không dán sẵn thân hàm, mọi dòng `Expected:` đều so được). Khi đọc phát hiện 2 điểm cần sửa và đã tự sửa tay (AI-0): (1) đổi tên Task 8 từ "...kiểm tra toàn bộ dự án" thành "...chạy kiểm hồi quy" để đúng phạm vi task và đạt `check.mjs plan`; (2) bổ sung bước "Dừng để người giao việc đọc diff (không `git commit` theo `AGENTS.md`)" vào cuối cả 8 task vì bản agent viết ban đầu chưa nhắc rõ quy ước này.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 16 | 0 | Không |
| Plan | 1 | 0 | Không |

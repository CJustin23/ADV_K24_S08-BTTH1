# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 8 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 8 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 27/28 | 28/28 |
| Số dòng của plan | 117 | 159 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Số task và phạm vi mỗi task (tự viết 3, agent 8) | Tự viết: `Task 2`; Agent: `Task 2`–`Task 7` | Plan của agent tốt hơn ở độ chia nhỏ: tách logic trong `src/routes/tasks.js` theo từng nhóm tham số (`Task 2` khung validate và `done`, `Task 3` tìm `q`, `Task 4` lọc `assignee_id`, `Task 5` validate ngày, `Task 6` lọc khoảng ngày + AND) và tách riêng `Task 7` cập nhật `docs/api.md`, mỗi task chỉ sửa 1 tệp; còn `Task 2` tự viết gộp cả 5 tham số lẫn `docs/api.md` vào một task khá to. |
| Độ phủ tiêu chí của spec (tự viết 27/28, agent 28/28) | Tự viết: `Task 2`, `Task 3`; Agent: `Task 2`–`Task 6`, `Task 8` | Plan của agent tốt hơn ở độ phủ máy đo: mọi lệnh `try-request.js` của 28/28 tiêu chí truy vấn (kể cả tìm có dấu `q=b%C3%A1o%20c%C3%A1o` ở `Task 3`) đều có mặt trực tiếp ở dòng `Run:`; còn plan tự viết bỏ sót ca tìm có dấu `q=b%C3%A1o%20c%C3%A1o` và đẩy một vài ca lỗi (`assignee_id=0`, `done=`) sang mô tả test ở `Task 3`. |
| Cách viết lệnh `Run:` và độ gọn (tự viết 117 dòng, agent 159 dòng) | Tự viết: `Task 1`–`Task 3`; Agent: `Task 2`–`Task 6`, `Task 8` | Plan tự viết gọn hơn và mỗi lệnh kiểm trong `Task 2` đứng riêng một dòng `Run:` kèm `Expected:` nên dễ chạy lẻ trên mọi shell (kể cả PowerShell 5.1) và ngay từ đầu đã có bước dừng đọc diff theo `AGENTS.md`; còn agent nối 4–8 lệnh bằng `&&` trong một dòng `Run:` ở `Task 2`–`Task 6`, và bản gốc thiếu bước dừng đọc diff (chỉ bổ sung sau khi duyệt) cùng tên `Task 8` ban đầu dính cụm "toàn bộ dự án". |

## 3. Kết luận

- Cả hai plan đều đạt 0 task kiểm mơ hồ và 0 lỗi sai thứ tự phụ thuộc, nhưng plan của agent chia nhỏ hơn rõ rệt (8 task so với 3 task tự viết) giúp mỗi vòng sửa và đọc diff chỉ tập trung vào đúng 1 tệp và 1 nhóm tham số.
- Plan của agent đạt độ phủ tối đa 28/28 tiêu chí truy vấn của spec trong 159 dòng, nhỉnh hơn bản tự viết đạt 27/28 tiêu chí trong 117 dòng do bản tự viết sót ca tìm kiếm có dấu tiếng Việt (`q=b%C3%A1o%20c%C3%A1o`).
- Dù vậy, bản tự viết ngắn hơn 42 dòng (117 so với 159), tách mỗi lệnh kiểm ra từng cặp `Run:`/`Expected:` độc lập và tuân thủ ngay quy ước dừng đọc diff của `AGENTS.md`, trong khi bản agent viết vẫn cần người duyệt bắt 2 lỗi nhỏ trước khi đạt chuẩn.
- Lần sau tự viết plan, mình sẽ không gộp nhiều bộ lọc và cập nhật tài liệu vào chung 1 task như `Task 2` (3 task hiện hơi ít), mà chia thành khoảng 5–6 task nhỏ theo từng tham số và kiểm chéo đủ 28/28 tiêu chí của spec trước khi chốt.

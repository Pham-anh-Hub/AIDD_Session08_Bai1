# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Phạm Phương Anh
Lớp: HN-KS24-CNTT1

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server bỏ qua (lờ đi) các tham số query không biết và vẫn trả về toàn bộ danh sách việc với mã HTTP 200.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Tiêu chí kiểm tra tìm kiếm theo chuỗi con (substring) trong `title`, chỉ cần khớp một phần tên việc là trả về kết quả. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Tiêu chí chuẩn hóa từ khóa tìm kiếm (bỏ dấu tiếng Việt, không phân biệt hoa/thường, cắt khoảng trắng thừa ở đầu, cuối và giữa). |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Dòng Ngoài phạm vi: tìm kiếm chỉ áp dụng cho `title`, chưa hỗ trợ tìm theo tên người phụ trách ở lần này. |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Tiêu chí lọc theo `assignee_id`, `done` và khoảng `due_date`, kết hợp nhiều bộ lọc bằng phép AND (phải thỏa tất cả điều kiện đang bật). |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Tiêu chí xử lý `due_date: null`: khi lọc theo khoảng ngày hạn, các việc chưa đặt hạn bị loại khỏi kết quả. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Tiêu chí xử lý biên cho ô tìm: khi tham số tìm rỗng (hoặc chỉ toàn khoảng trắng), coi như không lọc theo từ khóa và trả về danh sách. |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Tiêu chí phản hồi khi không có việc khớp: trả về HTTP 200 với mảng rỗng `[]`, không báo lỗi. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Tiêu chí kiểm tra tham số hợp lệ: từ chối các tham số query không được hỗ trợ bằng HTTP 400 và mã lỗi `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Tiêu chí giữ nguyên cấu trúc JSON phản hồi: mảng các việc với đầy đủ các trường hiện tại. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Dòng Ngoài phạm vi: không thêm sắp xếp hay phân trang, giữ nguyên thứ tự danh sách hiện tại. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua hoàn toàn vì là tin nhắn sinh hoạt nội bộ, không liên quan đến yêu cầu tính năng. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các tham số query mới trên `GET /tasks` là gì (ví dụ: `q` hay `search` cho ô tìm, `assignee` hay `assignee_id`, `from`/`to` hay `due_from`/`due_to`)?
- Khi lọc theo khoảng ngày hạn ("từ ngày ... đến ngày ..."), hai mốc ngày đầu và cuối có tính bao gồm cả ngày đó (`>=` và `<=`) không, và định dạng ngày hợp lệ là gì (ví dụ `YYYY-MM-DD`)?
- Nếu chỉ truyền một đầu của khoảng ngày (chỉ có "từ ngày" hoặc chỉ có "đến ngày") thì có cho phép lọc một phía không, hay bắt buộc đủ cả hai và báo lỗi gì nếu thiếu hoặc "từ ngày" lớn hơn "đến ngày"?
- Khi truyền `assignee` không phải số nguyên hợp lệ (ví dụ `assignee=abc`) hoặc truyền trùng tham số nhiều lần (ví dụ `?done=true&done=false`), server xử lý và báo lỗi `400 INVALID_QUERY` như thế nào?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): ...

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [ ] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [ ] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [ ] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.

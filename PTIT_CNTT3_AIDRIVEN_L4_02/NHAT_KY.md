# Nhật ký Bài 3: Giao yêu cầu `undone` cho agent

- Họ tên: Đỗ Thảo Minh
- Lớp: HN-KS24-CNTT3
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: [Điền Có/Không theo thực tế]
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"`; `node todo.js add "Gửi lịch demo"`; `node todo.js done 1`; `node todo.js list > ../ban_luu.txt` | Tạo hai công việc, đánh dấu công việc #1 đã hoàn thành và lưu danh sách ban đầu vào `ban_luu.txt`. |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | 8/8 tình huống đạt, không có tình huống thất bại. |
| Sau khi agent xong: bản sau | `node todo.js undone 1`; `node todo.js list`; `node todo.js undone 99`; `node todo.js done 1`; `node todo.js list > ../ban_sau.txt` | Mở lại công việc #1 thành công, trạng thái chuyển thành `[ ]`. Trường hợp #99 hiển thị `Không có việc #99.`. Sau đó đánh dấu hoàn thành lại công việc #1. |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không có nội dung khác biệt, hai bản giống nhau. |
| Xem agent đã sửa gì | `git status --short`; `git diff --stat`; `git diff -- todo.js` | [Bổ sung kết quả Diff thực tế trước khi commit.] |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` sau khi agent hoàn thành. | 8/8 tình huống đều đạt, bao gồm mở lại công việc, giữ nguyên công việc khác và xử lý các trường hợp lỗi. |
| Diff (tệp nào bị đổi) | Chạy `git status --short`, `git diff --stat` và `git diff -- todo.js`. | [Bổ sung kết quả kiểm tra Git thực tế.] |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list` và `node todo.js undone 99`. | Công việc #1 được mở lại thành công, trạng thái chuyển từ `[x]` thành `[ ]`. Trường hợp #99 hiển thị `Không có việc #99.`. Sau đó chạy `done 1` để khôi phục trạng thái ban đầu. |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chức năng `undone` mở lại công việc đã hoàn thành. | Giữ | Đáp ứng yêu cầu bổ sung chức năng mở lại công việc. |
| Lệnh `undone` in thông báo `Đã mở lại #1: Đặt phòng họp`. | Giữ | Kết quả chạy thực tế đúng định dạng yêu cầu. |
| Sau khi `undone`, trạng thái công việc chuyển từ `[x]` thành `[ ]`. | Giữ | Kết quả `list` xác nhận trạng thái được cập nhật chính xác. |
| Lệnh `undone` chỉ tác động đến công việc được chỉ định. | Giữ | Các công việc khác không bị thay đổi trạng thái trong quá trình kiểm tra. |
| Nhập ID không tồn tại. | Giữ | Lệnh `undone 99` hiển thị `Không có việc #99.`. |
| Nhập ID không hợp lệ hoặc thiếu ID. | Giữ | Bộ kiểm tra xác nhận các tình huống lỗi đều đạt yêu cầu. |
| Thử mở lại công việc chưa hoàn thành. | Giữ | Bộ kiểm tra xác nhận hệ thống báo lỗi, thoát mã 1 và giữ nguyên dữ liệu. |
| So sánh bản lưu và bản sau không có khác biệt. | Giữ | `git diff --no-index` không hiển thị nội dung khác biệt, chứng minh dữ liệu đã được khôi phục đúng. |
| Bộ kiểm tra đạt 8/8 tình huống. | Giữ | Có bằng chứng từ kết quả `node kiem_tra.js`. |

## 4. Số liệu

- Số lượt em gửi cho agent: [Điền số lượt thực tế].
- Bộ kiểm tra ngay khi agent báo xong: 8/8.
- Bộ kiểm tra sau khi em xử lý: 8/8.
- Agent có sửa tệp nào ngoài `todo.js` không: [Đối chiếu kết quả `git status --short` để xác nhận].

## 5. Kết quả cuối cùng

- Đã bổ sung chức năng `undone` để mở lại công việc đã hoàn thành.
- Bộ kiểm tra đạt 8/8 tình huống.
- Đã kiểm tra chức năng bằng cách chạy ứng dụng thực tế.
- Đã kiểm tra trường hợp lỗi với ID không tồn tại.
- Đã khôi phục dữ liệu và so sánh bản lưu trước, sau; kết quả không có khác biệt.
- Đã kiểm tra Diff: [Bổ sung kết quả].
- Đã commit kết quả với thông điệp `Thêm lệnh undone`: [Điền mã commit sau khi thực hiện].
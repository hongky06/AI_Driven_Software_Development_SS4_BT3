# Yêu cầu cho lệnh `undone`

Họ tên: Đỗ Thảo Minh

Lớp: HN-KS24-CNTT3

**Mục tiêu:** Bổ sung lệnh `undone <số>` để mở lại một công việc đã được đánh dấu hoàn thành, chuyển trạng thái từ đã xong `[x]` về chưa xong `[ ]`.

**Bối cảnh:** Ứng dụng Todo chạy bằng Node.js với lệnh `node todo.js`. Tệp cần sửa là `todo.js`, hiện có ba lệnh `add`, `list`, `done`. Dữ liệu được lưu trong tệp `todos.json` cùng thư mục với `todo.js`. Mỗi công việc có ID, tên và trạng thái hoàn thành.

**Ràng buộc:**
- Chỉ sửa tệp `todo.js`.
- Không cài đặt thêm gói npm, chỉ sử dụng các mô-đun có sẵn của Node.js.
- Không thay đổi cấu trúc dữ liệu hoặc cách lưu tệp `todos.json`.
- Không làm thay đổi hành vi của ba lệnh cũ `add`, `list`, `done`.
- Khi lệnh `undone` không thực hiện được, phải in đúng một dòng thông báo lỗi, thoát với mã 1 và giữ nguyên dữ liệu.

**Tiêu chí hoàn thành:**
- Chạy `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, sau đó `node todo.js undone 1`. Kết quả phải in `Đã mở lại #1: Đặt phòng họp`.
- Chạy `node todo.js list` sau khi mở lại công việc. Kết quả phải hiển thị `#1 [ ] Đặt phòng họp`.
- Tạo hai công việc A và B, đánh dấu cả hai đã xong rồi chạy `node todo.js undone 2`. Khi chạy `node todo.js list`, chỉ công việc #2 trở về `[ ]`, công việc #1 vẫn là `[x]`.
- Chạy `node todo.js undone 99` khi không có công việc #99. Lệnh phải in một dòng báo lỗi, thoát mã 1 và giữ nguyên dữ liệu.
- Chạy lần lượt `node todo.js undone abc`, `node todo.js undone` và `node todo.js undone 2` khi công việc #2 chưa xong. Mỗi trường hợp phải in một dòng báo lỗi, thoát mã 1 và giữ nguyên dữ liệu.
- Chạy `node todo.js add "Công việc mới"`, `node todo.js done 1` và `node todo.js list`. Ba lệnh cũ vẫn phải hoạt động theo đúng hành vi ban đầu.
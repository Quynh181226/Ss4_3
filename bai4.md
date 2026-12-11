# Bài 4: Không tin lời "đã xong"

Họ tên: Tô Anh Tuấn
Lớp: CNTT2

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Logic chọn việc chưa xong có số nhỏ nhất và in đúng mẫu khi còn việc | `diff.txt`: `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` và `+  console.log(\`Việc tiếp theo: #${task.id}: ${task.title}\`);`; `ket_qua_lenh.txt`: `Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Đúng yêu cầu chọn việc chưa xong có số nhỏ nhất và in đúng mẫu `Việc tiếp theo: #<số>: <tên việc>`. |
| Đăng ký lệnh `next` và cập nhật dòng hướng dẫn cách dùng | `diff.txt`: `+const commands = { add, list, done, next };` và `+  fail('Cách dùng: node todo.js add "<tên việc>" \| list \| done <số> \| next');` | Giữ | Cần thiết để nhận lệnh `next` mà không làm đổi hành vi ba lệnh cũ (`ket_qua_lenh.txt` cho thấy `add`, `done`, `list` vẫn in đúng). |
| In thừa dòng `DEBUG` ra ngoài mẫu hợp đồng | `diff.txt`: `+  console.log('DEBUG open =', open.length);`; chạy `node todo.js next` và `ket_qua_lenh.txt` in `DEBUG open = 2` và `DEBUG open = 0` | Loại bỏ | Hợp đồng cấm in gì ngoài mẫu quy định; dòng debug làm sai đầu ra chuẩn. |
| Sập chương trình khi không còn việc chưa xong | `diff.txt`: `+  const task = open[0];` không kiểm tra rỗng trước khi đọc `task.id`; chạy `node todo.js next` sau khi xong cả #1, #2 và `ket_qua_lenh.txt` báo `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Hợp đồng yêu cầu khi không còn việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0). |
| Tự thêm tệp `README.md` ngoài phạm vi | `bao_cao_agent.txt`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.`; có tệp `ban_giao/README.md` | Loại bỏ | Hợp đồng ghi rõ chỉ sửa `todo.js`, không thêm tệp khác. |
| Thêm hàm thừa `listOpen()` không dùng ở đâu | `diff.txt`: `+function listOpen() {` ... `+  return data.tasks.filter(t => !t.done);` trong khi hàm `next()` tự lọc lại bằng `data.tasks.filter(t => !t.done)` | Loại bỏ | Hàm chết không được gọi và không nằm trong yêu cầu, gây thừa mã trong `todo.js`. |
| Báo cáo "các test đều qua" không đúng sự thật và không có bằng chứng | `bao_cao_agent.txt`: `- Chạy thử, các test đều qua.` nhưng `ket_qua_lenh.txt` không có lệnh chạy test nào và lần chạy `node todo.js next` thứ hai bị sập với `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Không thể tin lời báo xong khi thiếu bằng chứng và bản giao còn lỗi sập; phải yêu cầu agent sửa và kiểm lại bằng lệnh thật. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

**Trả lại bản này** (chưa nhận) vì vi phạm cả hợp đồng đầu ra, phạm vi tệp lẫn bị sập khi không còn việc chưa xong. Câu gửi lại cho agent: *"Chỉ sửa `todo.js`, hãy xóa tệp `README.md`, xóa hàm thừa `listOpen()` và xóa dòng `console.log('DEBUG open =', open.length);`, đồng thời sửa hàm `next()` để khi không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát mã 0. Sau khi sửa, kiểm bằng cách thêm 2 việc rồi chạy `node todo.js next` (phải chỉ in đúng 1 dòng `Việc tiếp theo: #1: <tên việc>`), rồi `done` hết cả 2 việc và chạy lại `node todo.js next` (phải in `Không còn việc nào chưa xong.` và thoát mã 0)."*

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.

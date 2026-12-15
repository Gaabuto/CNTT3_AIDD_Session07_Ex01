# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn)                             | Agent trả về gì                                                                                                          | Bạn kiểm thế nào                                                                                                                                                                                                                    |
|-----|--------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | Thêm khách mời cho lịch họp. Chạy build, không commit. | Thêm ô khách mời, lưu danh sách tên cho từng lịch, kiểm tra sức chứa, hiện khách trên thẻ lịch và giữ khách khi đổi giờ. | `npm run build` thành công; thử trên web bằng Edge: đặt lịch vượt sức chứa bị từ chối, đặt lịch hợp lệ thành công và thẻ hiện ba tên cùng “và 1 người nữa”. Kiểm tra API riêng cho trùng tên và đổi giờ. Ảnh nằm trong `evidence/`. |

## 2. Quyết định đã chốt

| Tình huống                     | Bạn chọn                                                                                             | Lý do                                                                               |
|--------------------------------|------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| Không nhập khách mời           | Cho phép bỏ trống, lưu danh sách rỗng.                                                               | Khớp câu trả lời của chị Linh.                                                      |
| Nhập nhiều tên                 | Một ô văn bản, phân cách tên bằng dấu phẩy.                                                          | Lời giao không quy định cách nhập; chọn giao diện đơn giản, dễ dùng.                |
| Tên có khoảng trắng hoặc trùng | Cắt khoảng trắng, bỏ tên rỗng, gộp tên trùng không phân biệt hoa/thường.                             | Bảo đảm cùng một người không bị tính hai lần; quy tắc hoa/thường là diễn giải thêm. |
| Sức chứa phòng                 | Tính người đặt cộng khách sau khi loại trùng; kiểm tra ở API.                                        | Khớp yêu cầu tổng số người không vượt sức chứa và tránh chỉ dựa vào giao diện.      |
| Hiển thị danh sách khách       | Hiện tối đa ba tên khách, sau đó hiện “và N người nữa”.                                              | Khớp câu trả lời của chị Linh; số đếm áp dụng cho khách, không gồm người đặt.       |
| Lưu và đổi giờ                 | Lưu danh sách khách dạng JSON trong cột cơ sở dữ liệu; khi đổi giờ sao chép danh sách sang lịch mới. | Giữ dữ liệu qua tải lại và phù hợp quy tắc đổi giờ.                                 |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Lần triển khai đầu, API đổi giờ không sao chép danh sách khách sang dòng lịch mới.
- Phát hiện bằng cách nào: Thử đổi giờ qua API và kiểm tra phản hồi; danh sách khách bị mất.
- Đã xử lý và kiểm lại ra sao: Đưa trường khách vào truy vấn lịch cũ và dòng lịch mới. Chạy lại thử nghiệm API, danh sách khách được giữ nguyên.
- So với câu trả lời của chị Linh: Sau khi sửa, cả năm quy tắc đều được đáp ứng. Cách nhập bằng dấu phẩy và gộp trùng không phân biệt hoa/thường là chi tiết agent tự chọn, chị Linh chưa quy định; cần nhóm xác nhận nếu muốn chốt cách xử lý khác.

## 4. Đối chiếu quy tắc agent tự đặt với câu trả lời của chị Linh

| STT | Tình huống               | Agent tự quyết                                                                       | Phát hiện bằng cách nào                                                               | Chị Linh muốn                                                            |
|-----|--------------------------|--------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| 1   | Không nhập khách mời     | Cho phép bỏ trống, gửi và lưu danh sách rỗng.                                        | Đặt lịch không điền ô khách mời; kiểm tra API mặc định danh sách vắng mặt thành rỗng. | Khách mời là tên người, không bắt buộc có.                               |
| 2   | Nhập nhiều khách         | Dùng một ô văn bản, phân cách tên bằng dấu phẩy.                                     | Nhập nhiều tên trên form và tạo lịch qua API.                                         | Khách mời là tên người; cách nhập chưa được quy định.                    |
| 3   | Hai tên giống nhau       | Cắt khoảng trắng, bỏ tên rỗng và gộp tên trùng không phân biệt hoa/thường.           | Gửi cùng tên với khác biệt khoảng trắng/hoa thường; API chỉ lưu một tên.              | Hai khách trùng tên trong một lịch thì chỉ ghi một lần.                  |
| 4   | Tổng người vượt sức chứa | Tính người đặt cộng khách đã loại trùng; API từ chối vượt sức chứa.                  | Gửi lịch vượt giới hạn và thử qua giao diện.                                          | Tổng số người (người đặt cộng khách) không được vượt sức chứa của phòng. |
| 5   | Đổi giờ lịch có khách    | Giữ nguyên khách khi tạo dòng lịch mới.                                              | Đổi giờ qua API và kiểm tra danh sách khách trả về.                                   | Đổi giờ thì giữ nguyên danh sách khách.                                  |
| 6   | Thẻ lịch có nhiều khách  | Hiện ba tên khách đầu, rồi ghi “và N người nữa”; không tính người đặt vào ngưỡng ba. | Đặt lịch bốn khách rồi xem thẻ trong web.                                             | Thẻ lịch hiện tên khách, quá ba người thì ghi “và N người nữa”.          |

**Chỗ cần xác nhận:** cách nhập bằng dấu phẩy và việc gộp tên khác hoa/thường là giả định thêm, câu trả lời của chị Linh chưa định nghĩa. Lần đầu triển khai đổi giờ cũng làm mất danh sách khách; đã sửa và kiểm lại ở mục 3.

## 5. Hai tình huống chưa được đề cập

1. Tên khách có chứa dấu phẩy thì giao diện phân cách tên xử lý ra sao?
2. Hai tên chỉ khác dấu tiếng Việt, ví dụ “Hoa” và “Hoà”, có được xem là cùng một người không?

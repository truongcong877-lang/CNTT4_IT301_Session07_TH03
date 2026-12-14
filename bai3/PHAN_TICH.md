# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ             | Thông báo trong các bẫy                                               |
| --------- | ------------------- | ------------------------------------ | --------------------------------------------------------------------- |
| 1         | không               | in danh sách đơn                     | danh sách rỗng                                                        |
| 2         | str. int            | thôgn báo thành công                 | sai dạng mã đơn, số tiền không hợp lệ                                 |
| 3         | str                 | in đã huỷ đơn thành công             | mã đơn không tồn tại hoặc khôgn có đơn để huỷ                         |
| 4.1       | str                 | in đã bỏ đơn huỷ thành công          | giữ nguyên thứ tự đơn, danh sách rỗng hoặc huỷ                        |
| 4.2       | str                 | in thông báo đã gộp đơn thành công   | chỉ gộp các đơn giống nhau liền kề                                    |
| 4.3       | str                 | in thông báo đã đảo thứ tự danh sách | dảnh dịa chỉ tại chỗ, danh sách rỗng hoặc có 1 phần tử thì giữ nguyên |
| 5         | str                 | thoát chương trình                   |                                                                       |

## 2. Luồng chương trình

Khởi tạo danh sách đơn mẫu và dùng vòng lặp while để chạy menu cho đến khi chọn thoát
Chức năng 1: duyệt danh sách và in ra các đơn hàng hiện có
Chức năng 2: nhập mã đơn và số tiền, kiểm tra hợp lệ rồi thêm đơn mới trạng thái "MOI" vào danh sách, hoặc in lỗi nếu sai
Chức năng 3: nhập mã đơn, duyệt danh sách đổi các đơn khớp mã đang "MOI" sang "HUY" và in số đơn đã hủy
Chức năng 4: mở menu phụ chọn dọn danh sách: bỏ đơn hủy tại chỗ, gộp đơn trùng liền nhau giữ đơn đầu, hoặc đảo thứ tự bằng hai chỉ số rồi in kết quả tương ứng
Chức năng 5: thoát vòng lặp và kết thúc chương trình

## 3. Chạy tay compact

| Chỉ số đọc      | Chỉ số ghi | Danh sách mã sau bước                              | Số lần gán |
| --------------- | ---------- | -------------------------------------------------- | ---------- |
| 0 (PC1001, MOI) | 0          | ["PC1001", "PC1002", "PC1003", "PC1004", "PC1005"] | 1          |
| 1 (PC1002, HUY) | 1          | ["PC1001", "PC1002", "PC1003", "PC1004", "PC1005"] | 1          |
| 2 (PC1003, MOI) | 1          | ["PC1001", "PC1003", "PC1003", "PC1004", "PC1005"] | 2          |
| 3 (PC1004, HUY) | 2          | ["PC1001", "PC1003", "PC1003", "PC1004", "PC1005"] | 2          |
| 4 (PC1005, MOI) | 2          | ["PC1001", "PC1003", "PC1005", "PC1004", "PC1005"] | 3          |

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách                  | Số phần tử bị dịch                                                         | Big-O  |
| --------------------- | -------------------------------------------------------------------------- | ------ |
| remove trong vòng lặp | mỗi lần xoá ở vị trí i phải dịch các phần tử đằng sau n - i -1             | O(n^2) |
| Dồn tại chỗ           | duyệt qua mảng 1 lần, mỗi đơn hợp lệ thì gán tối đa 1 lần vào vị trí write | O(n)   |

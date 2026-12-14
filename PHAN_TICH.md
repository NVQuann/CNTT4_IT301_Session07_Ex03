# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng         | Dữ liệu nhập (kiểu)  | Kết quả in ra khi hợp lệ                               | Thông báo trong các bẫy                                                                              |
| ----------------- | -------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| 1. Xem đơn        | không                | `<i>. <mã> \| <trạng thái> \| <tiền>`, `Tổng: <n> đơn` | Rỗng: `Chưa có đơn nào`                                                                              |
| 2. Nhận đơn       | mã (str), tiền (str) | `Đã nhận đơn`                                          | `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`, `Lỗi: Số tiền phải là số nguyên dương`                    |
| 3. Hủy đơn        | mã (str)             | `Đã hủy <k> đơn`                                       | `Lỗi: Không có đơn <MÃ> đang chờ`                                                                    |
| 4.1 Bỏ đơn hủy    | `1`                  | `Đã bỏ <k> đơn hủy. Còn <n> đơn`                       | Rỗng: bỏ 0 đơn, không lỗi                                                                            |
| 4.2 Gộp đơn trùng | `2`                  | `Đã gộp <k> đơn trùng. Còn <n> đơn`                    | `A, B, A`: gộp 0 đơn                                                                                 |
| 4.3 Đảo thứ tự    | `3`                  | `Đã đảo thứ tự danh sách`                              | Rỗng hoặc một đơn: giữ nguyên                                                                        |
| 5. Thoát          | không                | `Đã chốt danh sách đơn. Tạm biệt!`                     | không                                                                                                |
| Nhập sai menu     | chuỗi bất kỳ         | không                                                  | Menu phụ: `Lựa chọn không hợp lệ.`, menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5` |

## 2. Luồng chương trình

```
orders = make_orders()
lặp:
    in menu, đọc lựa chọn
    1 -> show_orders
    2 -> đọc mã, đọc tiền, add_order
    3 -> đọc mã, cancel_order
    4 -> đọc thao tác 1/2/3, gọi drop_cancelled / merge_duplicates / reverse_in_place
    5 -> in lời chào, dừng
    khác -> in thông báo sai menu
    gặp ValueError -> in "Lỗi: <thông báo>", quay lại menu
```

## 3. Chạy tay compact

Mã rút gọn (1001 là PC1001), HUY là 1002 và 1004, mỗi lần đổi chỗ tính 2 lần gán

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước                        | Số lần gán |
| ---------- | ---------- | -------------------------------------------- | ---------- |
| 0          | 0          | 1001 1002 1003 1003 1004 1005 1005 1005 1006 | 0          |
| 1          | 1          | không đổi (HUY)                              | 0          |
| 2          | 1          | 1001 1003 1002 1003 1004 1005 1005 1005 1006 | 2          |
| 3          | 2          | 1001 1003 1003 1002 1004 1005 1005 1005 1006 | 4          |
| 4          | 3          | không đổi (HUY)                              | 4          |
| 5          | 3          | 1001 1003 1003 1005 1004 1002 1005 1005 1006 | 6          |
| 6          | 4          | 1001 1003 1003 1005 1005 1002 1004 1005 1006 | 8          |
| 7          | 5          | 1001 1003 1003 1005 1005 1005 1004 1002 1006 | 10         |
| 8          | 6          | 1001 1003 1003 1005 1005 1005 1006 1002 1004 | 12         |

Kết quả: 7 đơn MOI ở đầu, tổng 12 lần gán

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách                  | Số phần tử bị dịch                                       | Big-O                    |
| --------------------- | -------------------------------------------------------- | ------------------------ |
| remove trong vòng lặp | 7 + 5 = 12 trên 9 đơn mẫu, mỗi lần xóa dịch cả phần sau  | O(n × m), xấu nhất O(n²) |
| Dồn tại chỗ           | mỗi phần tử ghi tối đa một lần, 6 lần gán trên 9 đơn mẫu | O(n)                     |

`del orders[k:]` chỉ chạy một lần là chấp nhận được vì cắt đuôi không làm phần tử nào phải dịch chỗ, chi phí chỉ O(k) và không bị nhân với số lần xóa

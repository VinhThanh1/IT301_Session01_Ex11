# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm                                        | Đầu vào (kiểu dữ liệu)                         | Trả về khi hợp lệ                                        | Trả về / báo lỗi trong các bẫy                                              |
| ------------------------------------------ | ---------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------------- |
| `discounted_price(price, percent)`         | `price`: số nguyên; `percent`: số nguyên       | Giá sau giảm, làm tròn xuống nghìn đồng, tối thiểu 1.000 | `percent` ngoài 1–90 thì báo `ValueError`; giá thấp vẫn trả tối thiểu 1.000 |
| `apply_discount_in_place(prices, percent)` | `prices`: list số nguyên; `percent`: số nguyên | `None`, đồng thời sửa trực tiếp list gốc                 | Percent sai báo `ValueError` trước khi sửa; list rỗng vẫn trả `None`        |
| `discounted_copy(prices, percent)`         | `prices`: list số nguyên; `percent`: số nguyên | List mới chứa giá đã giảm, cùng thứ tự                   | Percent sai báo `ValueError`; list rỗng trả `[]`, list gốc không đổi        |
| `total_after_discount(prices, percent)`    | `prices`: list số nguyên; `percent`: số nguyên | Số nguyên là tổng giá sau giảm                           | Percent sai báo `ValueError`; list rỗng trả `0`, không tạo list mới         |

## 2. Công thức làm tròn xuống đến nghìn đồng

Công thức số nguyên: max(1000, (price _ (100 - percent) // 100000) _ 1000)
| Giá gốc | Giảm 15% | Sau làm tròn |
| ------- | -------- | ------------ |
| 259.000 | 220.150 | 220.000 |
| 99.000 | 84.150 | 84.000 |
| 1.500 | 1.275 | 1.000 |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

discounted_price: không tạo list; chỉ tính bằng các biến số
apply_discount_in_place: chỉ có 1 list; prices và biến của bên gọi cùng trỏ tới list gốc, nội dung list được thay đổi trực tiếp
discounted_copy: có 2 list; prices trỏ tới list gốc, preview trỏ tới list mới; list gốc giữ nguyên
total_after_discount: chỉ có 1 list gốc; biến total là một số nguyên cộng dồn, không phải list

## 4. Độ phức tạp

| Hàm                       | Thời gian | Bộ nhớ phụ                |
| ------------------------- | --------- | ------------------------- |
| `discounted_price`        | O(1)      | O(1)                      |
| `apply_discount_in_place` | O(n)      | O(1)                      |
| `discounted_copy`         | O(n)      | O(n), do tạo list kết quả |
| `total_after_discount`    | O(n)      | O(1)                      |

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè:
Với 200.000 sản phẩm, discounted_copy tạo thêm 200.000 phần tử trong list mới. Màn hình áp dụng chỉ cần sửa list gốc nên dùng apply_discount_in_place để tiết kiệm bộ nhớ, tránh giữ đồng thời hai list lớn

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

discounted_copy với 200.000 sản phẩm gọi discounted_price 200.000 lần, nên kiểm tra percent 200.000 lần bên trong hàm này
Số lần kiểm tra tăng theo n nhưng mỗi lần là O(1), tổng thời gian vẫn O(n), không đổi Big-O
apply_discount_in_place kiểm tra percent một lần trước vòng lặp, nên percent sai sẽ báo lỗi trước khi sửa bất kỳ giá nào
Vì vậy list không bị giảm giá một nửa; list giữ nguyên khi percent không hợp lệ

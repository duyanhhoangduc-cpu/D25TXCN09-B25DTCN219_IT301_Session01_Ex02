# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ
prices.sort(reverse=True) sắp xếp ngay trên list gốc nên thứ tự niêm yết bị đổi. Dùng sorted(prices, reverse=True) để sắp xếp bản sao. Cách này dùng O(n) bộ nhớ phụ, nhưng cần thiết để giữ nguyên list.

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)
prices.sort trả về None, nên gán kết quả của nó vào ranked thì ranked là None. Ở đây dùng thẳng sorted(...) để lấy list đã sắp xếp

## 3. Bản sao trong average_price
prices tạo một list mới tốn O(n), nhưng vòng lặp chỉ đọc list thôi nên không cần bản sao. Cộng trực tiếp từng giá, vậy bộ nhớ phụ là O(1)

## 4. ZeroDivisionError và cách sửa
Gian hàng trống có độ dài 0, chia tổng cho độ dài sẽ lỗi. Ktra list rỗng trước rồi trả về None

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết
discounted = prices ko tạo list mới, hai tên trỏ tới cùng list. Gán giá đã giảm vào các vị trí nên làm đổi giá niêm yết luôn

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)
Duyệt từng giá, tính giá sau giảm rồi chỉ giữ lại giá nhỏ nhất hiện tại. Ko tạo list giảm giá mới, nên bộ nhớ phụ O(1). List trống thì trả về None.
##7. Bảng độ phức tạp sau khi sửa
| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |
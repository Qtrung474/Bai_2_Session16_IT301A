# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Mã vé (str, không phân biệt hoa thường, bỏ khoảng trắng hai đầu) | `Mời vào, ghế <ghế>.` | `Lỗi: Vé không thuộc suất chiếu này: <MÃ>` (vé lạ hoặc vé đã hoàn) / `Lỗi: Vé <MÃ> đã quét, ghế <ghế>` (quét lần hai, không đổi số khách đã vào) |
| 2 | Mã vé (str) | `Đã hoàn vé, ghế <ghế> được mở bán lại.` (xóa vé khỏi suất chiếu) | `Lỗi: Vé không thuộc suất chiếu này: <MÃ>` / `Lỗi: Vé đã quét, không hoàn được` |
| 3 (2 thống kê) | Chọn 1 hoặc 2 (str) | 1: `Đã vào k/n khách`; 2: `Chưa vào: <mã (ghế), ...>` theo thứ tự bán | Tất cả đã vào in `Chưa vào: không có`; chọn sai in `Lựa chọn không hợp lệ.` |
| Menu chính | Lựa chọn 1-4 (str) | Chạy đúng chức năng; chọn 4 in `Đã vào k/n khách. Đóng cửa phòng chiếu!` rồi dừng | Nhập sai (chữ, số ngoài 1-4, Enter trống) in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo suất chiếu mẫu gồm 8 vé (`tickets = make_show()`) và tập vé đã quét rỗng (`scanned = set()`).
2. Chạy vòng lặp `while True`:
   - In menu chính 1–4 và đọc lựa chọn từ người dùng.
   - Chọn 1: nhập mã vé, gọi `scan(tickets, scanned, code_text)`. Nếu hợp lệ thì thêm mã vào `scanned` và in mời vào đúng ghế; sai báo `ValueError` thì in `Lỗi: <thông báo>`.
   - Chọn 2: nhập mã vé, gọi `refund(tickets, scanned, code_text)`. Nếu chưa quét thì xóa vé khỏi `tickets` và báo ghế đã mở bán lại; nếu vé lạ hoặc đã quét thì in `Lỗi: <thông báo>`.
   - Chọn 3: hiện menu phụ (1 số khách đã vào, 2 danh sách vé chưa vào), gọi `arrived_line()` hoặc `not_arrived()` và in kết quả.
   - Chọn 4: in tổng số khách đã vào kèm lời đóng cửa rồi `break` thoát.
   - Nhập ngoài 1–4: báo lựa chọn không hợp lệ rồi quay lại menu.

## 3. Sau từng thao tác

| Thao tác | scanned | Số vé của suất | Kết quả |
|---|---|---|---|
| Khởi tạo `make_show()` | `{}` | 8 | Sẵn sàng soát vé |
| Quét `LT1001` | `{"LT1001"}` | 8 | `Mời vào, ghế F07.` |
| Quét `lt1001` (lần 2) | `{"LT1001"}` | 8 | `Lỗi: Vé LT1001 đã quét, ghế F07` |
| Quét `LT2001` (vé lạ) | `{"LT1001"}` | 8 | `Lỗi: Vé không thuộc suất chiếu này: LT2001` |
| Quét `lt1003` | `{"LT1001", "LT1003"}` | 8 | `Mời vào, ghế G01.` |
| Hoàn vé `LT1005` | `{"LT1001", "LT1003"}` | 7 | `Đã hoàn vé, ghế H10 được mở bán lại.` |
| Hoàn vé `LT1003` (đã quét) | `{"LT1001", "LT1003"}` | 7 | `Lỗi: Vé đã quét, không hoàn được` |
| Quét lại `LT1005` (đã hoàn) | `{"LT1001", "LT1003"}` | 7 | `Lỗi: Vé không thuộc suất chiếu này: LT1005` |

## 4. Dict, set và Big-O

Vì sao vé của suất chiếu dùng `dict` còn vé đã quét dùng `set`:
- Vé của suất chiếu cần ánh xạ mỗi `mã vé -> ghế` để biết vị trí ngồi khi soát vé/hoàn vé, đồng thời cần tra và xóa theo mã vé nhanh trong O(1) và giữ nguyên thứ tự bán của vé. Do đó dùng `dict` là phù hợp nhất.
- Vé đã quét chỉ cần ghi nhớ "mã này đã qua cổng hay chưa" (không cần lưu thêm thông tin phụ và không trùng lặp). Dùng `set` giúp kiểm tra `code in scanned` và thêm `scanned.add(code)` đạt O(1) trung bình, tránh bị nghẽn O(n) như khi kiểm tra `in` trên `list` ở sự kiện 100.000 vé.

Big-O thời gian các hàm (n là số vé của suất chiếu):
- `scan`: **O(1)** trung bình — kiểm tra khóa trong `dict`, kiểm tra và thêm vào `set` đều tốn O(1), không duyệt danh sách vé.
- `refund`: **O(1)** trung bình — kiểm tra trong `dict`, `set` và xóa bằng `tickets.pop(code)` đều tốn O(1).
- `not_arrived`: **O(n)** — duyệt một lượt qua tất cả n vé trong `tickets` theo thứ tự bán, mỗi lượt kiểm tra `code not in scanned` trên `set` chỉ tốn O(1).

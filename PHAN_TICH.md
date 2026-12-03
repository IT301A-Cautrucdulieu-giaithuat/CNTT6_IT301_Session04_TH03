# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1.1 Kiểm tra mã | Chuỗi mã vận đơn (`str`) | `Mã <MÃ> hợp lệ.` hoặc `Mã <MÃ> sai chữ số kiểm tra.` | Sai dạng: `Lỗi: Mã vận đơn phải gồm JT và 10 chữ số` |
| 1.2 Tính số kiểm tra | Chuỗi 9 chữ số (`str`) | `Mã đầy đủ: JT<10 chữ số>` | Sai độ dài hoặc có chữ: `Lỗi: Cần đúng 9 chữ số`; chọn menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2. Nhận đơn | Mã vận đơn (`str`), tên người nhận (`str`) | `Đã nhận <MÃ> cho <TÊN>. Có <N> đơn.` | Sai dạng, sai số kiểm tra, trùng mã hoặc tên trống: `Lỗi: <thông báo tương ứng>` |
| 3. Kiểm tra lô mã | Chuỗi các mã cách nhau bởi dấu phẩy (`str`) | `Hợp lệ <a>/<n> mã.` và `Mã sai: ...` | Lô rỗng: `Hợp lệ 0/0 mã.`; không có mã sai thì không in dòng `Mã sai:` |
| 4. Xem đơn đã nhận | Không nhập | Danh sách `<stt>. <MÃ> | <TÊN>` | Chưa có đơn: `Chưa có đơn nào.` |
| 5. Thoát / Menu chính | Số lựa chọn (`str`) | `Đã đóng ca nhận hàng. Tạm biệt!` và thoát | Nhập ngoài 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Tạo danh sách `parcels` ban đầu từ `make_parcels()`.
2. Chạy vòng lặp `while True` in menu chính và đọc lựa chọn của người dùng:
   - Chọn `1`: mở menu phụ để kiểm tra một mã hoặc tính chữ số kiểm tra cho 9 chữ số đầu.
   - Chọn `2`: nhập mã và tên người nhận, gọi `receive()` để thêm đơn; nếu có `ValueError` thì bắt lỗi và in `Lỗi: <thông báo>`.
   - Chọn `3`: nhập chuỗi mã, tách theo dấu phẩy, gọi `invalid_codes()` để lọc mã sai và in kết quả.
   - Chọn `4`: in lần lượt các đơn đang có trong `parcels`.
   - Chọn `5`: in thông báo kết thúc và `break` để dừng chương trình.
   - Nhập khác `1`–`5`: báo lựa chọn không hợp lệ và quay lại menu.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `clean` | `text == ""` trả về `""` | Bỏ qua nếu `text[0]` là `' '` hoặc `'-'`, ngược lại lấy `text[0].upper()` nối với `clean(text[1:])` | Mỗi lần gọi chuỗi ngắn đi 1 ký tự nên sẽ về `""` |
| `luhn_sum` | `digits == ""` trả về `0` | Lấy số cuối `digits[-1]`, gấp đôi (trừ 9 nếu `> 9`) khi `double` là `True`, cộng với `luhn_sum(digits[:-1], not double)` | Mỗi lần gọi chuỗi mất 1 chữ số cuối nên sẽ về `""` |
| `invalid_codes` | `codes == []` trả về `[]` | Xét mã đầu `codes[0].strip()`, nếu sai dạng hoặc sai Luhn thì giữ lại rồi nối với `invalid_codes(codes[1:])` | Mỗi lần gọi danh sách giảm 1 phần tử nên sẽ về `[]` |

Chạy tay `luhn_sum("8402193752", False)` (từ chữ số cuối sang trái):

| Tầng | Chữ số | Gấp đôi? | Giá trị cộng |
|---|---|---|---|
| 1 | `2` | Không (`False`) | `2` |
| 2 | `5` | Có (`True`) | `1` (`5 * 2 = 10`, `10 - 9 = 1`) |
| 3 | `7` | Không (`False`) | `7` |
| 4 | `3` | Có (`True`) | `6` (`3 * 2 = 6`) |
| 5 | `9` | Không (`False`) | `9` |
| 6 | `1` | Có (`True`) | `2` (`1 * 2 = 2`) |
| 7 | `2` | Không (`False`) | `2` |
| 8 | `0` | Có (`True`) | `0` (`0 * 2 = 0`) |
| 9 | `4` | Không (`False`) | `4` |
| 10 | `8` | Có (`True`) | `7` (`8 * 2 = 16`, `16 - 9 = 7`) |
| 11 | `""` | Dừng (cơ sở) | `0` (Tổng = `40`) |

## 4. Chi phí chép chuỗi khi cắt text[1:]

- Với chuỗi dài `n` ký tự: lần đầu cắt `text[1:]` phải chép `n - 1` ký tự, lần tiếp theo chép `n - 2` ký tự, giảm dần tới `0`.
- Tổng số ký tự phải chép là: `(n - 1) + (n - 2) + ... + 1 + 0 = n * (n - 1) / 2`.
- Độ phức tạp thời gian là `O(n^2)`.
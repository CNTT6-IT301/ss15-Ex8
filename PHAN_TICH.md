# Phân tích lỗi QuoteCache

## 1. Chạy tay `quote` của mã hiện tại (key = int(distance_km))

| Lần | Lời gọi | Khóa | Gọi dịch vụ? | `_cache` sau lần đó |
|---|---|---|---|---|
| 1 | quote(5.2, "Bike") | 5 | Có (calls = 1) | {5: 35400} |
| 2 | quote(5.2, "Car") | 5 | Không | {5: 35400} |
| 3 | quote(5.8, "Bike") | 5 | Không | {5: 35400} |
| 4 | quote(5.24, "Bike") | 5 | Không | {5: 35400} |

## 2. Vì sao Car 5,2 km trả giá của Bike?

Khóa chỉ có quãng đường, thiếu loại xe. Bike 5,2 km và Car 5,2 km cùng khóa 5 nên Car lấy giá Bike đã lưu. Khóa phải chứa mọi thông tin làm thay đổi kết quả: ở đây là (quãng đường làm tròn, loại xe).

Không dùng list [quãng đường, loại xe] làm khóa vì list là kiểu thay đổi được (mutable), không hashable, dùng làm khóa sẽ báo `TypeError: unhashable type: 'list'`. Tuple bất biến nên hashable.

## 3. `int(distance_km)` và `round(distance_km, 1)`

| Quãng đường | int() | round(, 1) |
|---|---|---|
| 5,2 | 5 | 5.2 |
| 5,24 | 5 | 5.2 |
| 5,8 | 5 | 5.8 |
| 5,25 | 5 | 5.2 |

- `int`: cả bốn giá trị cùng khóa 5 (bỏ phần thập phân, sai).
- `round(, 1)`: 5,2; 5,24; 5,25 cùng khóa 5.2; 5,8 là khóa riêng 5.8 (đúng đặc tả).
- Lưu ý: `round(5.25, 1)` ra 5.2 vì Python làm tròn về số chẵn khi đúng giữa hai giá trị.

## 4. Gọi dịch vụ với quãng đường gốc

Giá lưu trong bộ nhớ đệm sẽ phụ thuộc vào quãng đường của lần hỏi đầu tiên cho khóa đó, tức phụ thuộc thứ tự hỏi.

Ví dụ với khóa (5.2, "Bike"):

- Hỏi 5,24 km trước rồi 5,2 km: giá lưu là price(5.24) = 35500, lần hỏi 5,2 km cũng nhận 35500.
- Hỏi 5,2 km trước rồi 5,24 km: giá lưu là price(5.2) = 35400, lần hỏi 5,24 km cũng nhận 35400.

Cùng một khóa nhưng hai thứ tự cho hai giá khác nhau. Vì vậy phải gọi dịch vụ với quãng đường đã làm tròn.

## 5. Lỗi `self._cache.clear`

`self._cache.clear` chỉ là biểu thức tham chiếu đến phương thức (một đối tượng hàm), không gọi nó. Cú pháp hợp lệ nên Python không báo lỗi, nhưng không có gì bị xóa. Sửa: thêm dấu ngoặc, `self._cache.clear()`.

## 6. Số lần gọi dịch vụ

- Sau khi sửa: 3 lần (Bike 5,2; Car 5,2; Bike 5,8). Các lần còn lại trúng bộ nhớ đệm.
- Không có bộ nhớ đệm: 1 + 1 + 1 + 1 + 1000 = 1004 lần.
- Mỗi lần 300 ms: không đệm 1004 × 0,3 = 301,2 s; có đệm 3 × 0,3 = 0,9 s. Tiết kiệm 1001 × 0,3 = 300,3 s (khoảng 5 phút).

## 7. Năm bộ dữ liệu thử

| # | Tình huống | Thao tác | Kết quả mong đợi |
|---|---|---|---|
| 1 | Cùng quãng đường, hai loại xe | quote(5.2, "Bike"), quote(5.2, "Car") | 35400 và 90700; calls = 2; size = 2 |
| 2 | Hai quãng đường làm tròn về cùng 0,1 km | quote(5.2, "Bike"), quote(5.24, "Bike") | Cùng 35400; calls = 1; size = 1 |
| 3 | Hỏi lại sau reset() | quote(5.2, "Bike"), reset(), quote(5.2, "Bike") | size sau reset = 0; calls = 2 |
| 4 | Giờ cao điểm đổi mà không reset() | quote(5.2, "Car") = 90700, đặt surge = 1.5, quote(5.2, "Car") | Vẫn 90700 (giá cũ), calls = 1; sau reset() mới ra 136100 |
| 5 | 1.000 lần hỏi cùng khóa | quote(5.2, "Car") × 1000 | Luôn 90700; calls = 1; size = 1 |

## 8. Bộ nhớ đệm có lớn mãi không?

Không, vì khóa bị chặn. Quãng đường từ 0,1 đến 50 km, bước 0,1 km có 500 giá trị; nhân 2 loại xe được tối đa 1.000 khóa, rất nhỏ.

Không đáng dùng khi:

- Ít yêu cầu lặp lại cùng khóa (tỉ lệ trúng thấp).
- Giá thay đổi liên tục (surge đổi thường xuyên) nên phải reset() liên tục.
- Giá phụ thuộc thêm nhiều yếu tố mà khóa không chứa (giờ, khách hàng, khuyến mãi), khiến khóa quá nhiều hoặc dễ sai.
- Dịch vụ tính giá rất nhanh và rẻ, lợi ích không bù được độ phức tạp.

# Nghiên cứu thuật toán RLE (Run-Length Encoding)

**Người thực hiện:** Tú · **Tuần 1:** 25–26/12/2026 · **Người kiểm tra chéo:** Thọ

## 1. Nguyên lý

RLE là thuật toán nén **không mất mát**: mỗi đoạn byte giống nhau đứng liền nhau (gọi là một *run*) được thay bằng cặp **(số lần lặp, giá trị byte)**.

Ví dụ: `AAAAABBBCCCCCCCC` → `(5, A) (3, B) (8, C)`

**Nén:**
1. Đọc byte đầu tiên, đặt biến đếm = 1.
2. Nếu byte tiếp theo giống byte hiện tại và biến đếm < 255 thì tăng biến đếm.
3. Ngược lại, ghi cặp (biến đếm, byte) rồi bắt đầu run mới.
4. Hết dữ liệu thì ghi run cuối cùng.

**Giải nén:** đọc từng cặp (số lần, byte) và ghi byte đó ra đúng số lần.

Cả hai chiều có độ phức tạp thời gian O(n), với n là kích thước dữ liệu gốc.

## 2. Cách biểu diễn số lần lặp và giá trị byte

Đề xuất cho phiên bản chính: mỗi run chiếm đúng **2 byte**.

| Thành phần | Kích thước | Miền giá trị |
|---|---|---|
| Số lần lặp (count) | 1 byte | 1–255 |
| Giá trị byte (value) | 1 byte | 0–255 |

Quy ước:
- Thứ tự ghi: `count` trước, `value` sau.
- Xử lý trên **byte**, không xử lý trên ký tự, để dùng được cho mọi loại tệp. Ký tự tiếng Việt trong UTF-8 có thể chiếm nhiều byte.
- Run dài hơn 255 được tách thành nhiều cặp.
- `count = 0` là không hợp lệ.
- Dữ liệu rỗng cho kết quả rỗng.
- Khi giải nén, nếu số byte của dữ liệu nén là số lẻ hoặc có `count = 0` thì báo lỗi.

**Lý do chọn:** đơn giản, dễ kiểm thử, dễ mô phỏng từng đoạn lặp trên trang trình chiếu.

**Phương án cải tiến để nhóm cân nhắc (kiểu PackBits):** dùng 1 byte điều khiển `h`.
- `h` từ 0 đến 127: chép nguyên `h + 1` byte phía sau.
- `h` từ 129 đến 255: lặp byte phía sau `257 − h` lần.
- `h = 128`: bỏ qua.

Cách này hạn chế phình dữ liệu khi ít lặp (`ABCDEFGH` chỉ thành 9 byte thay vì 16), nhưng cài đặt phức tạp hơn.

## 3. Ví dụ minh họa

Kích thước dưới đây chỉ tính phần dữ liệu nén, **chưa tính header** của tệp. Byte viết dạng thập lục phân.

`Tỉ lệ = kích thước sau nén / kích thước gốc × 100%` (dưới 100% là có lợi)

| # | Dữ liệu gốc | Sau nén | Kích thước | Tỉ lệ | Đánh giá |
|---|---|---|---|---|---|
| 1 | `AAAAABBBCCCCCCCC` | `05 41 03 42 08 43` | 16 → 6 | 37,5% | Tốt |
| 2 | 300 ký tự `A` | `FF 41 2D 41` | 300 → 4 | 1,33% | Rất tốt |
| 3 | 1000 byte `00` | `FF 00 FF 00 FF 00 EB 00` | 1000 → 8 | 0,8% | Rất tốt |
| 4 | `AABBCCDD` | `02 41 02 42 02 43 02 44` | 8 → 8 | 100% | Không lợi |
| 5 | `ABCDEFGH` | `01 41 01 42 ... 01 48` | 8 → 16 | 200% | Kém |

Ở ví dụ 2: 300 = 255 + 45, nên được tách thành `(255, A)` và `(45, A)`.

## 4. Trường hợp nén tốt và kém

Với cách biểu diễn ở mục 2, kích thước sau nén = **2 × số run**. Vì vậy RLE chỉ có lợi khi **độ dài run trung bình lớn hơn 2**.

| Mức độ | Đặc điểm dữ liệu | Ví dụ thường gặp |
|---|---|---|
| Tốt | Nhiều đoạn lặp dài | Ảnh đen trắng, ảnh BMP có mảng màu đồng nhất theo byte, vùng đệm toàn byte 0 |
| Hòa | Run dài trung bình bằng 2 | `AABBCCDD` |
| Kém | Byte thay đổi liên tục | Văn bản thông thường, mã nguồn ít thụt lề, dữ liệu ngẫu nhiên |
| Kém | Dữ liệu đã được nén hoặc mã hóa | ZIP, JPG, MP3, MP4, tệp mã hóa |

**Trường hợp xấu nhất:** không có hai byte liền kề nào giống nhau, dữ liệu sau nén lớn **gấp đôi** dữ liệu gốc.

**Lưu ý:** ảnh màu 24-bit có thể nén kém dù màu đồng nhất, vì ba byte màu của một điểm ảnh thường khác nhau.

## 5. Kết luận và việc cần thống nhất

- RLE nhanh, đơn giản, phù hợp với dữ liệu lặp liên tiếp, không phù hợp làm phương pháp duy nhất.
- Bộ lựa chọn thuật toán nên so sánh kích thước nén thực tế và không chọn RLE nếu kết quả lớn hơn dữ liệu gốc.
- Cần thống nhất với Long: header của tệp nén (mã thuật toán, kích thước gốc) và giao diện module, dự kiến `compress(bytes) -> bytes` và `decompress(bytes) -> bytes`.
- Nhóm cần quyết định dùng cặp (count, value) cơ bản hay kiểu PackBits.

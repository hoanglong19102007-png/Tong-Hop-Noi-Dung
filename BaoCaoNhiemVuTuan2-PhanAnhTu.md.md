# Thiết kế thuật toán RLE

**Người thực hiện:** Tú · **Tuần 2:** 27/12/2026 – 02/01/2027 · **Người kiểm tra chéo:** Thọ

## 1. Quy tắc định dạng RLE

Dữ liệu sau nén là một dãy các cặp, mỗi cặp 2 byte:

```
[count 1][value 1] [count 2][value 2] ... [count k][value k]
```

| Thành phần | Kích thước | Miền giá trị | Ý nghĩa |
|---|---|---|---|
| count (byte số lượng) | 1 byte | 1–255 | Số lần lặp |
| value (byte giá trị) | 1 byte | 0–255 | Byte được lặp |

- `count` đứng trước, `value` đứng sau.
- Xử lý theo byte, không theo ký tự.
- Dữ liệu rỗng cho kết quả rỗng.
- Dữ liệu nén không hợp lệ nếu có số byte lẻ hoặc có `count = 0`.
- Phần này chỉ là payload. Header của tệp nén theo định dạng chung của nhóm.

## 2. Xử lý đoạn lặp dài hơn 255

Một byte chỉ lưu được tối đa 255. Khi biến đếm đạt 255, ghi cặp đó ra rồi bắt đầu đếm lại từ byte tiếp theo.

Ví dụ: 600 byte `A` = 255 + 255 + 90, được lưu thành `FF 41 FF 41 5A 41`.

Một đoạn lặp dài L cần `ceil(L / 255)` cặp.

## 3. Giả mã

Vị trí byte được đánh số từ 0.

### Nén

- Bắt đầu:
    - Nhập dữ liệu
    - Gán kết_quả = rỗng
    - Nếu dữ liệu không rỗng thì
        - Gán hiện_tại = dữ_liệu[0]
        - Gán đếm = 1
        - Lặp i từ 1 đến độ dài dữ liệu − 1, tăng 1
            - Nếu dữ_liệu[i] = hiện_tại và đếm < 255 thì
                - đếm = đếm + 1
            - Ngược lại
                - Thêm đếm và hiện_tại vào kết_quả
                - hiện_tại = dữ_liệu[i]
                - đếm = 1
        - Thêm đếm và hiện_tại vào kết_quả (đoạn cuối)
    - In kết_quả
- Kết thúc chương trình

### Giải nén

- Bắt đầu:
    - Nhập dữ liệu nén
    - Gán kết_quả = rỗng
    - Nếu độ dài dữ liệu nén là số lẻ thì
        - Báo lỗi và dừng chương trình
    - Lặp i từ 0 đến độ dài dữ liệu nén − 2, tăng 2
        - Gán đếm = dữ_liệu_nén[i]
        - Gán giá_trị = dữ_liệu_nén[i + 1]
        - Nếu đếm = 0 thì
            - Báo lỗi và dừng chương trình
        - Lặp j từ 1 đến đếm, tăng 1
            - Thêm giá_trị vào kết_quả
    - In kết_quả
- Kết thúc chương trình

Độ phức tạp thời gian: nén O(n), giải nén O(n), với n là kích thước dữ liệu gốc.

## 4. Ca kiểm thử

### 4.1. Dữ liệu hợp lệ

Mỗi ca phải thỏa: nén ra đúng kết quả mong đợi **và** `rle_decode(rle_encode(data)) = data`.

| Mã | Đầu vào | Kết quả nén mong đợi (hex) | Mục đích |
|---|---|---|---|
| T01 | rỗng | rỗng | Dữ liệu rỗng |
| T02 | `A` | `01 41` | Một byte |
| T03 | `AAAAABBBCCCCCCCC` | `05 41 03 42 08 43` | Nhiều đoạn lặp |
| T04 | `ABCD` | `01 41 01 42 01 43 01 44` | Không lặp, dữ liệu phình gấp đôi |
| T05 | 255 byte `A` | `FF 41` | Đúng giới hạn |
| T06 | 256 byte `A` | `FF 41 01 41` | Vượt giới hạn 1 byte |
| T07 | 510 byte `A` | `FF 41 FF 41` | Đúng 2 lần giới hạn |
| T08 | 600 byte `A` | `FF 41 FF 41 5A 41` | Tách nhiều cặp |
| T09 | byte `00 00 00 FF FF` | `03 00 02 FF` | Giá trị byte nhỏ nhất và lớn nhất |
| T10 | `ạạ` (UTF-8: `E1 BA A1 E1 BA A1`) | `01 E1 01 BA 01 A1 01 E1 01 BA 01 A1` | Tiếng Việt nhiều byte |

### 4.2. Dữ liệu nén bị lỗi

| Mã | Đầu vào giải nén (hex) | Kết quả mong đợi |
|---|---|---|
| E01 | `05` | Báo lỗi vì số byte lẻ |
| E02 | `05 41 03` | Báo lỗi vì số byte lẻ |
| E03 | `00 41` | Báo lỗi vì `count = 0` |

# PHẦN A. THIẾT KẾ KIẾN TRÚC MODULE

## 1. Mục tiêu

1. Tách Huffman, RLE và LZW thành ba module độc lập.
2. Quy định đầu vào/đầu ra giống nhau để các module có thể tích hợp.
3. Hỗ trợ nén/giải nén bằng thuật toán được chỉ định.
4. Hỗ trợ chế độ tự động: thử các thuật toán, so sánh kích thước container thực tế và chọn tệp nhỏ nhất.
5. Khôi phục dữ liệu chính xác từng byte.
6. Python xuất kết quả/trace JSON; HTML chỉ trình chiếu, không thực hiện lõi nén.

## 2. Kiến trúc tổng thể

```text
Người dùng / CLI
       |
       v
    main.py
       |
       v
CompressionManager
   /      |      \
  v       v       v
Huffman  RLE     LZW
 module module  module
   \      |      /
    v     v     v
 Codec Interface chung
       |
       v
Container Reader/Writer
       |
       v
    Tệp .mcmp

Thành phần hỗ trợ:
- Auto Selector: thử và chọn thuật toán.
- Benchmark: đo kích thước, thời gian.
- Integrity Check: kiểm tra dữ liệu khôi phục.
- Trace Exporter: xuất JSON cho HTML trình chiếu.
```

## 3. Hợp đồng đầu vào/đầu ra chung

### 3.1. Quy ước dữ liệu

- Cả ba thuật toán nhận dữ liệu kiểu `bytes`.
- Đọc tệp bằng chế độ nhị phân `rb`, ghi bằng `wb`.
- Tệp UTF-8, tiếng Việt, CSV, LOG... đều được xử lý như dãy byte; không giải mã văn bản trước khi nén.
- Codec chỉ tạo payload và metadata riêng. Container Writer chịu trách nhiệm tạo header chung.

### 3.2. Hai hàm công khai bắt buộc

Mỗi module cần cung cấp giao diện tương đương:

```python
def encode(data: bytes) -> tuple[bytes, dict]:
    # Trả về payload đã mã hóa và metadata cần cho giải mã.
    ...

def decode(payload: bytes, metadata: dict, original_size: int) -> bytes:
    # Giải mã payload và trả về dữ liệu gốc dạng bytes.
    ...
```

Quy tắc:

1. `encode()` không tự ghi tệp `.mcmp`.
2. `decode()` không tự đọc đường dẫn tệp.
3. `decode()` phải trả về `bytes`; dữ liệu trả về phải có độ dài bằng `original_size`.
4. Dữ liệu không hợp lệ phải phát sinh lỗi rõ ràng, ví dụ `ValueError`.
5. Metadata chỉ dùng kiểu dữ liệu chuyển được sang JSON.
6. Không dùng `str(data)` để chuyển bytes thành văn bản và không dùng `pickle` để lưu metadata.

Ví dụ hợp đồng:

```python
from algorithms import huffman

source = b"AAAAABBBCC"
payload, metadata = huffman.encode(source)
restored = huffman.decode(payload, metadata, len(source))

assert restored == source
```

## 4. Luồng xử lý

### 4.1. Nén

1. CLI nhận đường dẫn tệp và thuật toán.
2. Đọc tệp thành `bytes`.
3. Gọi `encode(data)` của codec.
4. Codec trả về `payload` và `metadata`.
5. Container Writer tạo header chung, sau đó ghi header + metadata + payload vào `.mcmp`.
6. Hiển thị thuật toán, kích thước gốc và kích thước tệp nén.

### 4.2. Giải nén

1. Đọc và kiểm tra header.
2. Đọc metadata và payload theo độ dài khai báo.
3. Dựa vào `ALGORITHM_ID`, gọi đúng hàm `decode()`.
4. Kiểm tra độ dài dữ liệu khôi phục bằng `ORIGINAL_SIZE`.
5. Ghi dữ liệu khôi phục.
6. Nếu có SHA-256, tính lại hash và so sánh với hash lưu trong metadata.

### 4.3. Chế độ tự động

1. Đọc dữ liệu nguồn một lần.
2. Chạy `encode()` với cả ba thuật toán.
3. Tạo container hoàn chỉnh cho từng kết quả.
4. So sánh kích thước toàn bộ container, không chỉ payload.
5. Chọn container nhỏ nhất.
6. Nếu bằng kích thước, có thể dùng thời gian nén làm tiêu chí phụ.
7. Ghi tệp cuối cùng và thông báo thuật toán được chọn.

Không được giả định thuật toán luôn giảm dung lượng. Với dữ liệu ngẫu nhiên, tệp nhỏ hoặc dữ liệu vốn đã nén, kết quả có thể lớn hơn do header và metadata.

# PHẦN B. ĐẶC TẢ ĐỊNH DẠNG TỆP NÉN CHUNG

## 5. Mục đích và tên định dạng

Đề xuất phần mở rộng **`.mcmp`** (Multi-Compression). Container giúp chương trình nhận biết tệp được nén bằng Huffman, RLE hay LZW mà không cần người dùng tự chọn thuật toán khi giải nén.

Container chỉ đóng gói thông tin nhận dạng, mã thuật toán, kích thước dữ liệu gốc, metadata và payload. Nó không thay thế thuật toán nén.

## 6. Cấu trúc tổng quát

```text
+------------------------------+
| MAGIC (4 bytes)              | ASCII "MCMP"
+------------------------------+
| VERSION (1 byte)             | Phiên bản: 1
+------------------------------+
| ALGORITHM_ID (1 byte)        | 1=Huffman, 2=RLE, 3=LZW
+------------------------------+
| FLAGS (2 bytes)              | Bản 1 đặt 0
+------------------------------+
| ORIGINAL_SIZE (8 bytes)      | Kích thước dữ liệu gốc
+------------------------------+
| METADATA_LENGTH (4 bytes)    | Độ dài metadata
+------------------------------+
| PAYLOAD_LENGTH (8 bytes)     | Độ dài payload
+------------------------------+
| METADATA (N bytes)           | JSON UTF-8
+------------------------------+
| PAYLOAD (M bytes)            | Dữ liệu nén nhị phân
+------------------------------+
```

### 6.1. Bảng trường header

| Trường | Kích thước | Quy tắc |
|---|---:|---|
| `MAGIC` | 4 byte | ASCII `MCMP` |
| `VERSION` | 1 byte | Unsigned integer, hiện tại `1` |
| `ALGORITHM_ID` | 1 byte | `1` Huffman, `2` RLE, `3` LZW |
| `FLAGS` | 2 byte | Unsigned integer, bản 1 đặt `0` |
| `ORIGINAL_SIZE` | 8 byte | Unsigned integer, số byte dữ liệu gốc |
| `METADATA_LENGTH` | 4 byte | Unsigned integer, độ dài metadata |
| `PAYLOAD_LENGTH` | 8 byte | Unsigned integer, độ dài payload |
| `METADATA` | N byte | JSON UTF-8 |
| `PAYLOAD` | M byte | Payload nhị phân |

**Byte order:** Big-endian cho mọi số nguyên nhiều byte trong header.

**Kích thước header cố định:** 28 byte, chưa bao gồm metadata và payload.

## 7. Mã thuật toán

| ID | Thuật toán | Module |
|---:|---|---|
| 1 | Huffman | `huffman.py` |
| 2 | RLE | `rle.py` |
| 3 | LZW | `lzw.py` |

Nếu ID không thuộc danh sách trên, báo `Unsupported algorithm ID`.

## 8. Metadata theo thuật toán – đề xuất ban đầu

### 8.1. Huffman

```json
{
  "bit_length": 23,
  "frequencies": [
    [65, 5],
    [66, 3],
    [67, 2]
  ]
}
```

- `bit_length`: số bit có ý nghĩa trong payload, vì byte cuối có thể có bit đệm.
- `frequencies`: danh sách `[giá_trị_byte, số_lần_xuất_hiện]`, để decoder tái tạo cây/bảng mã.
- Thọ cần xác nhận quy tắc xử lý tần suất bằng nhau để encoder và decoder tạo cùng mã.

### 8.2. RLE

```json
{
  "run_length_bytes": 4,
  "record_format": "count_u32_be_then_value_u8"
}
```

Payload đề xuất: mỗi đoạn lặp gồm `count` 4 byte Big-endian, tiếp theo là `value` 1 byte. `count` từ 1 đến `2^32 - 1`. Đoạn dài hơn giới hạn phải tách thành nhiều record liên tiếp cùng giá trị byte. Mỗi record dài 5 byte, nên RLE có thể không hiệu quả với dữ liệu ít lặp.

### 8.3. LZW

```json
{
  "initial_dictionary": "byte_values_0_to_255",
  "code_width": 16,
  "max_code": 65535,
  "dictionary_policy": "freeze_when_full"
}
```

Quy ước đề xuất cho bản đầu:
- Từ điển ban đầu gồm 256 giá trị byte từ `0` đến `255`.
- Mã dùng độ rộng cố định 16 bit, Big-endian.
- Mã mới bắt đầu từ `256`.
- Khi từ điển đạt mã tối đa `65535`, tạm ngừng thêm mục mới (freeze); encoder và decoder cùng áp dụng.
- Cách này dễ triển khai/kiểm thử, nhưng có thể kém hiệu quả hơn độ rộng mã biến đổi.
# KẾ HOẠCH BENCHMARK VÀ CHUẨN BỊ BỘ DỮ LIỆU MẪU

**Đề tài:** Xây dựng hệ thống nén và giải nén dữ liệu không mất mát đa thuật toán (Huffman, RLE, LZW), tích hợp cơ chế tự động lựa chọn phương pháp nén phù hợp.  
**Thành viên phụ trách:** Trần Ngọc Phường  
**Giai đoạn:** Tuần 2 – Nghiên cứu sâu và thiết kế quy ước kỹ thuật  
**Tài liệu dự kiến lưu tại:** `docs/design/benchmark-plan.md`  
**Ngôn ngữ sử dụng cho mã hỗ trợ:** Python 3

---

## 1. Mục tiêu và phạm vi

Trong tuần 2, nhiệm vụ của Trần Ngọc Phường là thiết kế tiêu chí benchmark và chuẩn bị tối thiểu các nhóm dữ liệu gồm: dữ liệu có nhiều ký tự lặp, văn bản thông thường, văn bản tiếng Việt UTF-8, dữ liệu ngẫu nhiên và tệp nhỏ.

Tài liệu này xác định cách đo và cách ghi nhận kết quả để sau này có thể so sánh công bằng ba thuật toán Huffman, RLE và LZW. Mục tiêu không phải chứng minh trước thuật toán nào tốt nhất, mà là chuẩn bị một quy trình có thể lặp lại, có dữ liệu đầu vào rõ ràng và có cách tính thống nhất.

**Phạm vi thực hiện trong tuần 2:**

- Xác định các chỉ số cần thu thập khi chạy nén và giải nén.
- Quy định cách tính tỷ lệ nén và tỷ lệ tiết kiệm dung lượng.
- Xác định nguyên tắc đo thời gian và xác minh dữ liệu khôi phục.
- Thiết kế các nhóm dữ liệu và kích thước mẫu.
- Cung cấp mã Python để tạo lại bộ dữ liệu mẫu một cách nhất quán.

**Ngoài phạm vi tuần 2:** Chưa kết luận thuật toán nào có hiệu năng tốt nhất; chưa đưa ra số liệu benchmark thực nghiệm khi các module Huffman, RLE và LZW chưa sẵn sàng; chưa tự đặt ra kết quả chạy giả định.

## 2. Nguyên tắc benchmark

Để kết quả so sánh có ý nghĩa, tất cả thuật toán cần được thử trên cùng một nội dung dữ liệu và trong điều kiện tương đương.

1. **Cùng đầu vào:** Huffman, RLE và LZW phải nhận cùng một dãy byte của cùng một tệp mẫu.
2. **Xử lý theo byte:** Đọc dữ liệu ở dạng `bytes`, không tự ý chuyển nội dung sang ASCII hoặc thay đổi mã hóa. Điều này đặc biệt quan trọng với tiếng Việt UTF-8.
3. **Cùng môi trường:** Ghi lại máy tính, hệ điều hành, phiên bản Python và phiên bản mã nguồn được dùng khi đo.
4. **Tách biệt các phép đo:** Đo thời gian nén và thời gian giải nén riêng; không cộng thời gian đọc tệp, ghi tệp hoặc hiển thị giao diện vào thời gian thuật toán nếu các thuật toán khác không bị tính phần đó.
5. **Tính dung lượng thực tế:** Khi nhóm đã thống nhất định dạng tệp nén chung, kích thước nén dùng để so sánh phải bao gồm header, metadata và payload. Không chỉ lấy kích thước payload để kết luận tệp nào nhỏ nhất.
6. **Kiểm tra tính đúng đắn:** Chỉ xem một lần thử là hợp lệ khi dữ liệu sau giải nén giống hệt dữ liệu ban đầu.
7. **Không suy diễn kết quả:** Dữ liệu ngẫu nhiên hoặc tệp nhỏ có thể không giảm dung lượng; cần ghi nhận trung thực cả trường hợp dung lượng tăng.

## 3. Các chỉ số benchmark

### 3.1. Dung lượng dữ liệu gốc

Là số byte của dữ liệu đầu vào trước khi nén.

```python
original_size = len(original_data)
```

### 3.2. Dung lượng dữ liệu sau nén

Là tổng số byte của tệp nén hoàn chỉnh. Khi định dạng container chung được triển khai, giá trị này phải bao gồm:

- Header nhận diện định dạng và thuật toán.
- Metadata cần thiết để giải nén, ví dụ kích thước dữ liệu gốc hoặc thông tin phụ trợ của thuật toán.
- Payload đã nén.

Trong giai đoạn thử nghiệm trước khi có container chung, nếu chỉ đo payload thì phải ghi nhãn rõ là **kích thước payload tạm thời**, không so sánh trực tiếp với kết quả kích thước tệp nén hoàn chỉnh.

### 3.3. Tỷ lệ nén (Compression Ratio – CR)

Công thức thống nhất:

\[
CR = \frac{\text{compressed\_size}}{\text{original\_size}} \times 100\%
\]

Trong đó:

- `compressed_size`: kích thước tệp nén hoàn chỉnh, tính bằng byte.
- `original_size`: kích thước dữ liệu gốc, tính bằng byte.

Cách đọc kết quả:

- `CR < 100%`: tệp nén nhỏ hơn dữ liệu gốc.
- `CR = 100%`: kích thước không thay đổi.
- `CR > 100%`: tệp nén lớn hơn dữ liệu gốc.

Với tệp rỗng (`original_size = 0`), không tính CR theo phép chia thông thường; ghi `N/A` và đánh giá riêng tính đúng đắn của quá trình nén/giải nén.

### 3.4. Tỷ lệ tiết kiệm dung lượng (Saving)

\[
Saving = 100\% - CR
\]

Giá trị Saving dương thể hiện dung lượng giảm; giá trị âm thể hiện tệp sau nén lớn hơn dữ liệu ban đầu.

### 3.5. Thời gian nén và giải nén

- **Compression time:** thời gian thực hiện thao tác nén dữ liệu.
- **Decompression time:** thời gian thực hiện thao tác giải nén dữ liệu đã nén.

Đơn vị ghi nhận: mili giây (ms). Khi lập trình bằng Python, dùng `time.perf_counter_ns()` hoặc `time.perf_counter()` vì đây là đồng hồ phù hợp để đo khoảng thời gian ngắn.

Đề xuất quy trình đo khi các module đã sẵn sàng:

1. Chạy thử một lượt để khởi tạo và phát hiện lỗi, không dùng lượt này làm kết quả chính.
2. Thực hiện tối thiểu 5 lượt đo cho mỗi thuật toán trên cùng một tệp.
3. Ghi riêng thời gian từng lượt và dùng **trung vị (median)** làm số liệu đại diện để giảm ảnh hưởng của các lần chạy bất thường.
4. Đo nén và giải nén thành hai phép đo độc lập.
5. Không tính thời gian tạo bộ dữ liệu vào thời gian nén/giải nén.

Với tệp rất nhỏ, thời gian thực hiện có thể gần với độ phân giải đo và chịu ảnh hưởng của chi phí gọi hàm. Vì vậy cần ghi nhận kích thước tệp cùng thời gian, không kết luận chỉ dựa trên một lượt đo.

### 3.6. Tính đúng đắn và toàn vẹn dữ liệu

Sau khi giải nén, cần xác minh:

```python
restored_data == original_data
```

Có thể tính SHA-256 của dữ liệu gốc và dữ liệu khôi phục để lưu minh chứng:

```python
import hashlib

original_hash = hashlib.sha256(original_data).hexdigest()
restored_hash = hashlib.sha256(restored_data).hexdigest()
assert original_hash == restored_hash
```

Một ca thử chỉ được đánh dấu **PASS** khi dữ liệu khôi phục giống dữ liệu gốc từng byte và (nếu có dùng checksum) hai mã SHA-256 trùng nhau.

## 4. Thiết kế bộ dữ liệu mẫu

Bộ dữ liệu được chia thành 5 nhóm bắt buộc. Các tệp cần được lưu dưới dạng nhị phân hoặc UTF-8 đúng như mô tả, không chỉnh sửa nội dung giữa các lần thử.

| Mã nhóm | Nhóm dữ liệu | Mục đích kiểm tra | Ví dụ tệp đề xuất |
|---|---|---|---|
| D1 | Nhiều ký tự/byte lặp | Kiểm tra khả năng khai thác các đoạn lặp liên tiếp và mẫu lặp | `repeated_single_byte.bin`, `repeated_phrase.txt`, `alternating_pattern.bin` |
| D2 | Văn bản thông thường | Đánh giá dữ liệu văn bản có cấu trúc tự nhiên, không được tạo từ một ký tự lặp duy nhất | `ordinary_text_short.txt`, `ordinary_text_medium.txt` |
| D3 | Tiếng Việt UTF-8 | Kiểm tra xử lý byte với dấu tiếng Việt, chữ hoa, dấu câu và xuống dòng | `vietnamese_utf8.txt`, `vietnamese_utf8_long.txt` |
| D4 | Dữ liệu ngẫu nhiên | Kiểm tra trường hợp khó khai thác quy luật lặp; quan sát khả năng dung lượng tăng | `random_256b.bin`, `random_4kb.bin`, `random_64kb.bin` |
| D5 | Tệp nhỏ | Kiểm tra ảnh hưởng tương đối của header/metadata và các trường hợp biên | `empty.bin`, `one_byte.bin`, `tiny_text.txt`, `tiny_vietnamese.txt` |

### 4.1. Nhóm D1 – Dữ liệu có nhiều ký tự hoặc byte lặp

Bao gồm các dạng:

- Một byte được lặp liên tục nhiều lần.
- Một cụm ký tự hoặc cụm byte được lặp lại nhiều lần.
- Hai hoặc một số byte luân phiên tạo thành mẫu có chu kỳ.

Nhóm này giúp quan sát cách thuật toán xử lý dữ liệu có tần suất xuất hiện không đồng đều hoặc có các đoạn lặp liên tiếp. Không mặc định trước kết quả của bất kỳ thuật toán nào.

### 4.2. Nhóm D2 – Văn bản thông thường

Sử dụng nội dung văn bản dễ đọc, có nhiều từ khác nhau, khoảng trắng, dấu câu và xuống dòng. Nhóm này đại diện cho dữ liệu văn bản phổ biến, giúp tránh việc chỉ đánh giá thuật toán bằng dữ liệu lặp nhân tạo.

### 4.3. Nhóm D3 – Văn bản tiếng Việt UTF-8

Nội dung cần có chữ tiếng Việt có dấu, chữ hoa, số, dấu câu và xuống dòng. Khi tạo tệp, mã hóa bằng UTF-8. Khi benchmark, đọc nội dung ở dạng byte để không làm mất hoặc thay đổi byte của ký tự có dấu.

Lưu ý: một ký tự tiếng Việt có thể được biểu diễn bằng nhiều byte trong UTF-8. Vì vậy, dung lượng phải được tính bằng `len(data)` trên đối tượng `bytes`, không đếm số ký tự hiển thị.

### 4.4. Nhóm D4 – Dữ liệu ngẫu nhiên

Tạo dữ liệu byte ngẫu nhiên với các kích thước khác nhau. Sử dụng seed cố định để mỗi lần chạy chương trình tạo dữ liệu có thể tái lập. Không dùng nội dung ngẫu nhiên mới cho từng thuật toán vì như vậy các thuật toán sẽ không nhận cùng đầu vào.

### 4.5. Nhóm D5 – Tệp nhỏ

Bao gồm tệp rỗng, tệp chỉ có một byte và một số đoạn văn bản ngắn. Nhóm này dùng để quan sát ảnh hưởng của phần thông tin phụ trợ trong định dạng tệp nén. Đặc biệt, cần kiểm tra giải nén đúng với tệp rỗng và tệp chỉ có một byte.

## 5. Cấu trúc thư mục dữ liệu đề xuất

```text
data/
└── samples/
    ├── repeated/
    ├── ordinary_text/
    ├── vietnamese_utf8/
    ├── random/
    └── small_files/
```

Tên tệp nên mô tả được nhóm và kích thước. Không ghi đè dữ liệu mẫu bằng kết quả nén. Nếu cần lưu kết quả chạy, đặt ở thư mục riêng, ví dụ `data/results/`.

## 6. Mã Python tạo bộ dữ liệu mẫu

Đoạn mã dưới đây chỉ tạo dữ liệu kiểm thử, không cài đặt Huffman, RLE hoặc LZW. Có thể lưu thành `tools/generate_samples.py` trong repository và chạy bằng Python 3.

```python
from pathlib import Path
import random


# Thư mục gốc của bộ dữ liệu mẫu.
OUTPUT_DIR = Path("data/samples")

# Seed cố định giúp dữ liệu ngẫu nhiên có thể tái tạo giống nhau.
RANDOM_SEED = 20261230


def write_bytes(relative_path: str, data: bytes) -> None:
    """Ghi dữ liệu nhị phân và tự tạo thư mục cha nếu chưa tồn tại."""
    output_path = OUTPUT_DIR / relative_path
    output_path.parent.mkdir(parents=True, exist_ok=True)
    output_path.write_bytes(data)
    print(f"Đã tạo: {output_path} ({len(data)} byte)")


def write_text(relative_path: str, text: str) -> None:
    """Ghi văn bản bằng UTF-8 để giữ nguyên nội dung tiếng Việt."""
    write_bytes(relative_path, text.encode("utf-8"))


def generate_repeated_samples() -> None:
    # Một byte lặp liên tục.
    write_bytes("repeated/repeated_single_byte.bin", b"A" * 4096)

    # Một cụm byte lặp nhiều lần.
    phrase = "ABC123-".encode("ascii")
    write_bytes("repeated/repeated_phrase.bin", phrase * 512)

    # Mẫu byte luân phiên.
    pattern = bytes([0x00, 0xFF])
    write_bytes("repeated/alternating_pattern.bin", pattern * 2048)


def generate_ordinary_text_samples() -> None:
    short_text = (
        "Data compression is used to reduce the number of bytes needed "
        "to represent information. Different algorithms may perform "
        "differently depending on the input data.\n"
    )
    medium_text = short_text * 40

    write_text("ordinary_text/ordinary_text_short.txt", short_text)
    write_text("ordinary_text/ordinary_text_medium.txt", medium_text)


def generate_vietnamese_samples() -> None:
    vietnamese_text = (
        "Đồ án cơ sở ngành nghiên cứu hệ thống nén và giải nén dữ liệu.\n"
        "Nhóm thực hiện so sánh Huffman, RLE và LZW trên cùng một bộ dữ liệu.\n"
        "Kết quả cần được kiểm tra để bảo đảm dữ liệu sau giải nén giống hệt dữ liệu ban đầu.\n"
        "Các phép đo gồm dung lượng trước và sau nén, thời gian nén, thời gian giải nén.\n"
    )

    write_text("vietnamese_utf8/vietnamese_utf8.txt", vietnamese_text)
    write_text("vietnamese_utf8/vietnamese_utf8_long.txt", vietnamese_text * 30)


def generate_random_samples() -> None:
    rng = random.Random(RANDOM_SEED)

    for size in (256, 4 * 1024, 64 * 1024):
        random_data = bytes(rng.getrandbits(8) for _ in range(size))
        filename = f"random/random_{size}b.bin"
        write_bytes(filename, random_data)


def generate_small_samples() -> None:
    write_bytes("small_files/empty.bin", b"")
    write_bytes("small_files/one_byte.bin", b"X")
    write_text("small_files/tiny_text.txt", "Hello, RLE and Huffman!\n")
    write_text("small_files/tiny_vietnamese.txt", "Xin chào nhóm đồ án!\n")


def main() -> None:
    generate_repeated_samples()
    generate_ordinary_text_samples()
    generate_vietnamese_samples()
    generate_random_samples()
    generate_small_samples()
    print("\nĐã tạo xong bộ dữ liệu mẫu.")


if __name__ == "__main__":
    main()
```

### 6.1. Cách chạy

Từ thư mục gốc dự án, chạy:

```bash
python tools/generate_samples.py
```

Sau khi chạy, chương trình tạo các thư mục và tệp trong `data/samples/`. Nếu chạy lại với cùng mã nguồn và seed, các tệp ngẫu nhiên sẽ được tạo lại với cùng nội dung.

**Kiểm tra nhanh số lượng và dung lượng tệp:**

```python
from pathlib import Path

sample_dir = Path("data/samples")

for file_path in sorted(sample_dir.rglob("*")):
    if file_path.is_file():
        print(f"{file_path}: {file_path.stat().st_size} byte")
```

## 7. Quy trình benchmark khi các thuật toán sẵn sàng

Quy trình dự kiến cho mỗi tệp mẫu:

1. Đọc nguyên nội dung tệp thành `bytes`.
2. Ghi nhận `original_size`.
3. Đưa cùng dữ liệu đầu vào lần lượt cho Huffman, RLE và LZW.
4. Đo riêng thời gian nén của từng thuật toán.
5. Ghi kích thước tệp nén hoàn chỉnh, bao gồm header, metadata và payload khi định dạng chung đã được tích hợp.
6. Giải nén kết quả và đo riêng thời gian giải nén.
7. So sánh dữ liệu khôi phục với dữ liệu gốc; tính SHA-256 để lưu minh chứng nếu cần.
8. Tính CR và Saving đối với tệp không rỗng.
9. Lặp lại các lượt đo theo quy định và lấy trung vị thời gian.
10. Lưu kết quả vào bảng CSV hoặc JSON trong `data/results/`.

**Lưu ý về giao diện module:** Chữ ký hàm nén/giải nén cụ thể cần được thống nhất với thành viên phụ trách kiến trúc trước khi viết chương trình benchmark hoàn chỉnh. Tài liệu tuần 2 này chưa giả định tên hàm hoặc cấu trúc kết quả cuối cùng của các module.

## 8. Mẫu bảng ghi nhận kết quả

Mỗi dòng tương ứng với một lần chạy của một thuật toán trên một tệp mẫu.

| Tệp mẫu | Nhóm | Thuật toán | Kích thước gốc (byte) | Kích thước nén (byte) | CR (%) | Saving (%) | Nén (ms) | Giải nén (ms) | Khôi phục đúng? |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| `repeated_single_byte.bin` | D1 | Huffman | Chưa đo | Chưa đo | Chưa đo | Chưa đo | Chưa đo | Chưa đo | Chưa đo |
| `repeated_single_byte.bin` | D1 | RLE | Chưa đo | Chưa đo | Chưa đo | Chưa đo | Chưa đo | Chưa đo | Chưa đo |
| `repeated_single_byte.bin` | D1 | LZW | Chưa đo | Chưa đo | Chưa đo | Chưa đo | Chưa đo | Chưa đo | Chưa đo |

Bảng trên là **mẫu biểu**, không phải kết quả thực nghiệm. Khi chạy thật, thay các ô “Chưa đo” bằng số liệu được chương trình ghi nhận và lưu kèm môi trường thử nghiệm.

## 9. Tiêu chí đánh giá và cách trình bày kết quả

- **Tính đúng đắn:** Tất cả dữ liệu thử nghiệm hợp lệ phải giải nén khôi phục chính xác dữ liệu gốc.
- **Dung lượng:** So sánh kích thước tệp nén hoàn chỉnh; thuật toán có CR thấp hơn tạo ra tệp nhỏ hơn trên ca thử tương ứng.
- **Tốc độ:** So sánh trung vị thời gian nén và giải nén trên cùng tệp và cùng môi trường.
- **Tính ổn định:** Ghi nhận lỗi, trường hợp biên và kết quả không nhất quán nếu có.
- **Tính phù hợp theo loại dữ liệu:** Phân tích theo từng nhóm D1–D5, không kết luận chỉ dựa trên một tệp.
- **Tính trung thực:** Nếu tệp sau nén lớn hơn bản gốc, vẫn ghi rõ CR lớn hơn 100% và Saving âm.

Sau khi có đủ số liệu, có thể trình bày bằng bảng tổng hợp và biểu đồ riêng cho dung lượng, thời gian nén và thời gian giải nén. Không gộp các đại lượng khác đơn vị vào cùng một trục nếu làm biểu đồ gây hiểu nhầm.

## 10. Kết quả bàn giao của nhiệm vụ tuần 2

| Hạng mục | Nội dung bàn giao | Trạng thái trong tài liệu |
|---|---|---|
| Tiêu chí benchmark | Các chỉ số dung lượng, CR, Saving, thời gian nén/giải nén và kiểm tra khôi phục | Đã thiết kế |
| Quy trình đo | Quy tắc dùng cùng dữ liệu, cùng môi trường, nhiều lượt đo và lấy trung vị | Đã thiết kế |
| Nhóm dữ liệu mẫu | D1: dữ liệu lặp; D2: văn bản thường; D3: tiếng Việt UTF-8; D4: ngẫu nhiên; D5: tệp nhỏ | Đã xác định |
| Mã Python hỗ trợ | Script tạo dữ liệu mẫu có seed cố định và cách chạy | Đã cung cấp trong tài liệu; cần lưu thành `tools/generate_samples.py` để chạy |
| Số liệu benchmark thực tế | Kết quả chạy Huffman, RLE và LZW | Chưa thực hiện trong tuần thiết kế này |

## 11. Kết luận

Nhiệm vụ tuần 2 của Trần Ngọc Phường tập trung vào việc chuẩn hóa cách đánh giá và chuẩn bị đầu vào cho giai đoạn kiểm thử sau này. Tài liệu đã xác định các chỉ số cần đo, công thức tính, nguyên tắc đo công bằng, cách xác minh dữ liệu khôi phục và năm nhóm dữ liệu mẫu theo yêu cầu của kế hoạch nhóm.

Mã Python đi kèm giúp tạo lại dữ liệu mẫu, trong đó dữ liệu ngẫu nhiên sử dụng seed cố định để có thể tái lập. Khi ba thuật toán và định dạng tệp nén chung được tích hợp, nhóm có thể dùng bộ dữ liệu và quy trình này để thu thập số liệu thực tế, lập bảng/biểu đồ và hỗ trợ đánh giá cơ chế tự động lựa chọn thuật toán.

---

**Người thực hiện:** Trần Ngọc Phường  
**Tài liệu:** `docs/design/benchmark-plan.md`  
**Mã hỗ trợ:** Python 3

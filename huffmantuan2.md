### Tuần 1 (25–26/12/2026) – Deadline: Thứ Bảy, 26/12/2026
## 1.Huffman Coding là thuật toán nén dữ liệu không mất mát (Lossless Compression), được phát triển bởi David A. Huffman vào năm 1952.

Nguyên lý hoạt động:
 Ký tự xuất hiện càng nhiều thì thường được gán mã nhị phân càng ngắn.
 Ký tự xuất hiện càng ít thì thường được gán mã nhị phân càng dài.
 Mỗi ký tự được biểu diễn bằng một chuỗi bit riêng biệt.
 Khi giải nén, hệ thống có thể khôi phục chính xác dữ liệu ban đầu.
## 2.Quy trình hoạt động của Huffman
**Bước 1**: Đếm tần suất xuất hiện của các ký tự 
Hệ thống đọc dữ liệu đầu vào và đếm số lần xuất hiện của từng ký tự.

**Bước 2**: Tạo cây Huffman
Tạo một nút cho mỗi ký tự, giá trị nút bằng tần suất xuất hiện.
Đưa tất cả các nút vào hàng đợi ưu tiên (Priority Queue).
Lấy ra hai nút có tần suất nhỏ nhất.
Tạo một nút cha mới có tần suất bằng tổng hai nút con.
Đưa nút cha trở lại hàng đợi.
Lặp lại cho đến khi chỉ còn một nút duy nhất.
Nút cuối cùng chính là gốc (Root) của cây Huffman.

**Bước 3**: Sinh mã nhị phân cho từng ký tự
Sau khi tạo xong cây Huffman, hệ thống tiến hành gán mã nhị phân theo quy tắc:
Nhánh bên trái: gán bit 0.
Nhánh bên phải: gán bit 1.
Mã của mỗi ký tự là đường đi từ nút gốc đến nút lá chứa ký tự đó.

## 3.Các cấu trúc dữ liệu cần sử dụng trong Python
Để triển khai thuật toán Huffman, cần sử dụng các cấu trúc dữ liệu sau:
| Cấu trúc dữ liệu | Thư viện |	Chức năng |
|---|---|---|
| Counter | collections | Đếm tần suất ký tự |
| Priority Queue | 	heapq |	Lấy hai nút có tần suất nhỏ nhất |
| Node |	Class | tự định nghĩa	Lưu thông tin nút cây |
| Dictionary | dict |	Lưu mã Huffman của từng ký tự |
| String | Có sẵn trong Python |	Lưu chuỗi mã nhị phân |
## 4.Ví dụ minh họa kết quả mã hóa
dữ liệu ban đầu:

ABRACADABRA

Thay từng ký tự bằng mã Huffman:
| Ký tự | Mã |
|---|---|
| A | 0 |
| B | 110 |
| R |	111 |
| A	| 0 |
| C | 100 |
| A |	0 |
| D |	101 |
| A |	0 |
| B	| 110 |
| R	| 111 |
| A	| 0 |

Chuỗi sau khi mã hóa:

01101110100010101101110

Tổng số bit sau mã hóa:

\[
5(1)+2(3)+2(3)+1(3)+1(3)=23
\]

Nếu sử dụng mã ASCII 8 bit cho mỗi ký tự:

\[
11 x 8 = 88 bit
\]

Như vậy, dữ liệu mã hóa cần 23 bit thay vì 88 bit, chưa tính thông tin phụ trợ để giải nén.
### Tuần 2 (27/12/2026–02/01/2027) – Deadline: Thứ Bảy, 02/01/2027

## 1. Giả mã thuật toán Huffman

### 1.1. Đếm tần suất xuất hiện

Mục đích: xác định số lần xuất hiện của từng byte trong dữ liệu đầu vào.

``` text
FUNCTION CountFrequency(data):
    frequency = empty dictionary

    FOR each symbol IN data:
        IF symbol exists in frequency:
            frequency[symbol] += 1
        ELSE:
            frequency[symbol] = 1

    RETURN frequency
```

### 1.2. Xây dựng cây Huffman

Nguyên tắc: luôn lấy hai nút có tần suất nhỏ nhất trong Min-Heap để ghép
thành một nút cha.

``` text
FUNCTION BuildHuffmanTree(frequency):
    heap = empty MinHeap

    FOR each symbol, count IN frequency:
        node = Node(symbol, count)
        INSERT node INTO heap

    WHILE heap.size > 1:
        left = EXTRACT_MIN(heap)
        right = EXTRACT_MIN(heap)

        parent = Node(
            symbol = NULL,
            frequency = left.frequency + right.frequency,
            left = left,
            right = right
        )

        INSERT parent INTO heap

    RETURN EXTRACT_MIN(heap)
```

### 1.3. Sinh mã Huffman

Quy ước: đi sang nhánh trái thêm `0`; đi sang nhánh phải thêm `1`. Khi
đến nút lá, lưu mã tương ứng với byte.

``` text
FUNCTION GenerateCodes(node, code, codes):
    IF node IS NULL:
        RETURN

    IF node IS LEAF:
        IF code IS EMPTY:
            codes[node.symbol] = "0"
        ELSE:
            codes[node.symbol] = code
        RETURN

    GenerateCodes(node.left, code + "0", codes)
    GenerateCodes(node.right, code + "1", codes)
```

### 1.4. Nén dữ liệu

``` text
FUNCTION Compress(data):
    IF data IS EMPTY:
        RETURN empty compressed representation

    frequency = CountFrequency(data)
    root = BuildHuffmanTree(frequency)
    codes = GenerateCodes(root)

    encodedData = EMPTY

    FOR each symbol IN data:
        encodedData += codes[symbol]

    SAVE encodedData AND information needed to rebuild tree

    RETURN compressed representation
```

### 1.5. Giải nén dữ liệu

``` text
FUNCTION Decompress(encodedData, root, bitLength):
    IF root IS NULL:
        RETURN empty data

    IF root IS LEAF:
        CHECK that encodedData contains only valid zero bits
        RETURN root.symbol repeated originalSize times

    decodedData = EMPTY
    current = root

    FOR each bit IN the first bitLength bits:
        IF bit == 0:
            current = current.left
        ELSE IF bit == 1:
            current = current.right
        ELSE:
            RAISE invalid bit error

        IF current IS LEAF:
            decodedData += current.symbol
            current = root

    IF current IS NOT root:
        RAISE incomplete encoded data error

    RETURN decodedData
```
------------------------------------------------------------------------

## 2. Thiết kế cấu trúc dữ liệu bằng Python

### 2.1. Cấu trúc Node

Mỗi Node đại diện cho một byte hoặc một nút trung gian trong cây
Huffman.

  -----------------------------------------------------------------------
  Thuộc tính              Kiểu dữ liệu            Ý nghĩa
  ----------------------- ----------------------- -----------------------
  `symbol`                `int` hoặc `None`       Giá trị byte tại nút
                                                  lá; `None` nếu là nút
                                                  trung gian

  `frequency`             `int`                   Tần suất xuất hiện

  `left`                  `Node` hoặc `None`      Nút con bên trái

  `right`                 `Node` hoặc `None`      Nút con bên phải
  -----------------------------------------------------------------------

Code Python:

``` python
class Node:
    def __init__(self, symbol=None, frequency=0,
                 left=None, right=None):
        self.symbol = symbol
        self.frequency = frequency
        self.left = left
        self.right = right

    def is_leaf(self):
        return self.left is None and self.right is None
```

Sử dụng `int` cho `symbol` vì dữ liệu được xử lý dưới dạng byte, có giá
trị từ 0 đến 255. Cách này hỗ trợ cả file văn bản và file nhị phân.

### 2.2. Cấu trúc Min-Heap

Min-Heap là hàng đợi ưu tiên, trong đó Node có tần suất nhỏ nhất được
lấy ra trước. Python cung cấp thư viện `heapq`.

``` python
import heapq

heap = []
order = 0

def push_node(heap, node, order):
    heapq.heappush(heap, (node.frequency, order, node))
    return order + 1

def pop_node(heap):
    return heapq.heappop(heap)[2]
```

`order` là số thứ tự tăng dần dùng để xử lý trường hợp hai Node có cùng
tần suất, tránh việc Python phải so sánh trực tiếp hai đối tượng Node.
Khi xây dựng cây, cần dùng quy tắc sắp xếp ổn định và nhất quán.

  Thao tác             Chức năng
  -------------------- -------------------------------
  `heapq.heappush()`   Thêm Node vào Heap
  `heapq.heappop()`    Lấy Node có tần suất nhỏ nhất
  `len(heap)`          Kiểm tra số lượng Node

------------------------------------------------------------------------

## 3. Sơ đồ cây Huffman minh họa

Sử dụng dữ liệu đầu vào:

``` text
ABRACADABRA
```

### 3.1. Bảng tần suất

  Byte/ký tự     Tần suất
  ------------ ----------
  A                     5
  B                     2
  R                     2
  C                     1
  D                     1

### 3.2. Quá trình ghép Node

1.  Ghép C(1) và D(1) thành CD(2).
2.  Ghép B(2) và R(2) thành BR(4).
3.  Ghép CD(2) và BR(4) thành CDBR(6).
4.  Ghép A(5) và CDBR(6) thành nút gốc (11).

### 3.3. Sơ đồ cây

Quy ước: nhánh trái là `0`, nhánh phải là `1`.

``` text
                 (11)
                /    \
              0/      \1
              /        \
            A:5         (6)
                       /   \
                     0/     \1
                     /       \
                   (2)       (4)
                  /  \       /  \
                0/    \1   0/    \1
                C:1   D:1  B:2   R:2
```

### 3.4. Bảng mã Huffman

  Ký tự   Mã Huffman
  ------- ------------
  A       `0`
  C       `100`
  D       `101`
  B       `110`
  R       `111`

Mã hóa `ABRACADABRA`:

``` text
A   B    R    A   C    A   D    A   B    R    A
0  110  111   0  100   0  101   0  110  111   0
```

Kết quả:

``` text
01101110100010101101110
```

Độ dài mã sau nén là **23 bit
------------------------------------------------------------------------

## 4. Cách lưu thông tin cần thiết để giải nén

Không thể chỉ lưu chuỗi bit đã mã hóa. Chương trình phải lưu thêm thông
tin để khôi phục cây Huffman.

### 4.1. Cách 1: Lưu bảng tần suất

Lưu từng byte và tần suất xuất hiện của byte đó.

Ví dụ:

``` text
A: 5
B: 2
R: 2
C: 1
D: 1
```

Khi giải nén, chương trình đọc bảng tần suất và xây dựng lại cây
Huffman.

-   Ưu điểm: dễ triển khai và dễ kiểm tra.
-   Nhược điểm: cần bảo đảm quy tắc xử lý các Node có tần suất bằng nhau
    giống hệt lúc nén để tạo lại đúng cây.

### 4.2. Cách 2: Lưu trực tiếp cây Huffman

Lưu cấu trúc cây đã tạo ra trong file nén. Một cách tuần tự hóa cây là
duyệt Preorder:

-   Ghi `0` nếu gặp nút trung gian.
-   Ghi `1` nếu gặp nút lá, sau đó ghi thêm 8 bit biểu diễn byte của nút
    lá.

Ví dụ cấu trúc:

``` text
0
  1 + byte(A)
  0
    0
      1 + byte(C)
      1 + byte(D)
    0
      1 + byte(B)
      1 + byte(R)
```

-   Ưu điểm: khôi phục chính xác cây đã dùng khi nén.
-   Nhược điểm: cần viết thêm hàm tuần tự hóa và khôi phục cây.

**Đề xuất:** Nên dùng cách lưu trực tiếp cây Huffman để việc giải nén
không phụ thuộc vào cách xử lý các trường hợp trùng tần suất.

### 4.3. Cấu trúc file nén đề xuất

Nhóm có thể thiết kế định dạng file `.huf` như sau:

  Thành phần        Nội dung
  ----------------- ---------------------------------------
  Magic Number      Nhận diện file nén Huffman
  Version           Phiên bản định dạng
  Original Size     Kích thước dữ liệu gốc tính bằng byte
  Tree Data         Cây Huffman đã tuần tự hóa
  Bit Length        Số bit mã hóa thực sự có ý nghĩa
  Compressed Data   Dữ liệu đã nén và đóng gói thành byte

Sơ đồ cấu trúc:

``` text
+----------------------+
| Magic Number         |
+----------------------+
| Version              |
+----------------------+
| Original Size        |
+----------------------+
| Huffman Tree         |
+----------------------+
| Bit Length           |
+----------------------+
| Compressed Data      |
+----------------------+
```
------------------------------------------------------------------------

## 5. Danh sách ca kiểm thử Huffman

Mục tiêu quan trọng nhất:

``` python
decompress(compress(data)) == data
```

Nếu kết quả đúng với mọi trường hợp hợp lệ, thuật toán khôi phục được dữ
liệu ban đầu.

  ---------------------------------------------------------------------------
  Mã                Dữ liệu đầu vào       Mục đích kiểm thử Kết quả mong đợi
  ----------------- --------------------- ----------------- -----------------
  TC01              `ABRACADABRA`         Chuỗi thông       Giải nén đúng
                                          thường            

  TC02              `AAAAAA`              Chỉ có một ký tự  Giải nén đúng

  TC03              `AB`                  Chỉ có hai ký tự  Giải nén đúng

  TC04              `ABCDEF`              Các ký tự có tần  Giải nén đúng
                                          suất bằng nhau    

  TC05              Chuỗi rỗng            Dữ liệu không có  Trả về dữ liệu
                                          nội dung          rỗng

  TC06              `AAAAABBBCC`          Tần suất không    Giải nén đúng
                                          đồng đều          

  TC07              `Xin chao Viet Nam`   Có dấu cách       Giải nén đúng

  TC08              `Hệ điều hành`        Dữ liệu tiếng     Giải nén đúng
                                          Việt UTF-8        

  TC09              File ảnh hoặc PDF     Dữ liệu nhị phân  File khôi phục
                                                            giống file gốc

  TC10              File nén bị cắt cụt   Kiểm tra dữ liệu  Báo lỗi phù hợp
                    hoặc sửa đổi          lỗi               
  ---------------------------------------------------------------------------

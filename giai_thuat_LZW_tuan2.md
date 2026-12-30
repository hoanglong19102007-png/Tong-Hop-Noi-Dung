# Nén LZW: giả mã, ví dụ và ca kiểm thử

## 1. Yêu cầu

| Nội dung | Sản phẩm |
|---|---|
| Viết giả mã LZW; xác định từ điển ban đầu, độ rộng mã, giới hạn từ điển và cách đặt lại từ điển khi đầy | Giả mã, ví dụ từ điển từng bước, ca kiểm thử |

## 2. Ý tưởng

LZW là thuật toán nén không mất dữ liệu. Nó thay mỗi chuỗi đã gặp bằng một mã số, và tự xây từ điển trong lúc chạy. Bộ giải nén xây lại đúng từ điển đó, nên không cần gửi kèm từ điển.

## 3. Thông số thiết kế

Đây là các lựa chọn của bài này; chuẩn khác (GIF, TIFF) có quy ước hơi khác.

| Thông số | Giá trị |
|---|---|
| Đơn vị đầu vào | byte (0–255) |
| Từ điển ban đầu | mã 0–255 là 256 byte đơn |
| Mã đặc biệt | 256 = CLEAR (đặt lại từ điển), 257 = EOI (kết thúc) |
| Mã tự do đầu tiên | 258 |
| Độ rộng mã | thay đổi từ 9 đến 12 bit |
| Giới hạn từ điển | 4096 mã (0–4095) |
| Khi đầy | phát CLEAR (12 bit), trở về từ điển ban đầu và độ rộng 9 bit |
| Thứ tự ghi bit | bit cao trước (MSB-first), đệm 0 cho đủ byte |

Đặt lại toàn bộ giúp từ điển thích nghi với dữ liệu mới và giữ bộ nhớ cố định. Đổi lại, tỷ lệ nén giảm tạm thời ngay sau khi đặt lại.

## 4. Giả mã

### 4.1. Khởi tạo

```text
HẰNG: CLEAR = 256, EOI = 257, FIRST = 258
      MIN_W = 9, MAX_W = 12, LIMIT = 2^MAX_W

THỦ TỤC RESET():
    dict  <- ánh xạ 256 byte đơn <-> mã 0..255
    next  <- FIRST
    width <- MIN_W
```

### 4.2. Nén

```text
HÀM NÉN(input):
    RESET()
    w <- chuỗi rỗng
    VỚI MỖI byte c TRONG input:
        NẾU w + c CÓ TRONG dict:
            w <- w + c
        NGƯỢC LẠI:
            GHI(dict[w], width)
            dict[w + c] <- next
            next <- next + 1
            NẾU next = LIMIT:
                GHI(CLEAR, width)
                RESET()
            NGƯỢC LẠI NẾU next > 2^width:
                width <- width + 1
            w <- c
    NẾU w khác rỗng:
        GHI(dict[w], width)
        // bộ giải nén sẽ thêm 1 mục sau mã này, nên phải đồng bộ độ rộng
        NẾU next + 1 > 2^width VÀ width < MAX_W:
            width <- width + 1
    GHI(EOI, width)
    ĐỆM bit 0 cho đủ byte
```

### 4.3. Giải nén

```text
HÀM GIẢI_NÉN(stream):
    RESET()
    prev <- KHÔNG CÓ
    output <- rỗng
    LẶP:
        NẾU stream còn ít hơn width bit: BÁO LỖI "dữ liệu bị cắt"
        k <- ĐỌC(width)
        NẾU k = EOI: TRẢ VỀ output
        NẾU k = CLEAR:
            RESET(); prev <- KHÔNG CÓ; TIẾP TỤC
        NẾU prev = KHÔNG CÓ:
            NẾU k > 255: BÁO LỖI "mã không hợp lệ"
            entry <- dict[k]
        NGƯỢC LẠI:
            NẾU k CÓ TRONG dict:       entry <- dict[k]
            NGƯỢC LẠI NẾU k = next:    entry <- prev + prev[0]     // trường hợp KwKwK
            NGƯỢC LẠI:                 BÁO LỖI "mã không hợp lệ"
            dict[next] <- prev + entry[0]
            next <- next + 1
            NẾU next >= 2^width VÀ width < MAX_W:
                width <- width + 1
        output <- output + entry
        prev <- entry
```

**Vì sao điều kiện tăng độ rộng khác nhau?** Bộ giải nén luôn chậm hơn bộ nén một mục từ điển. Bộ nén dùng `next > 2^width`, còn bộ giải nén dùng `next >= 2^width`, nhờ đó hai bên đổi độ rộng cùng một thời điểm.

## 5. Ví dụ từng bước

Đầu vào: `TOBEORNOTTOBEORTOBEORNOT` (24 byte)

### 5.1. Nén

| Bước | w | c | Mã ghi ra | Mục thêm vào từ điển |
|---|---|---|---|---|
| 1 | T | O | 84 | 258 = TO |
| 2 | O | B | 79 | 259 = OB |
| 3 | B | E | 66 | 260 = BE |
| 4 | E | O | 69 | 261 = EO |
| 5 | O | R | 79 | 262 = OR |
| 6 | R | N | 82 | 263 = RN |
| 7 | N | O | 78 | 264 = NO |
| 8 | O | T | 79 | 265 = OT |
| 9 | T | T | 84 | 266 = TT |
| 10 | TO | B | 258 | 267 = TOB |
| 11 | BE | O | 260 | 268 = BEO |
| 12 | OR | T | 262 | 269 = ORT |
| 13 | TOB | E | 267 | 270 = TOBE |
| 14 | EO | R | 261 | 271 = EOR |
| 15 | RN | O | 263 | 272 = RNO |
| 16 | OT | (hết) | 265 | không thêm |
| 17 | | | 257 (EOI) | không thêm |

Kết quả: 17 mã × 9 bit = 153 bit, đệm thành **20 byte** so với 24 byte ban đầu.

```text
2a 13 c8 44 52 79 48 9c 4f 2a 40 a0 90 68 5c 16 0f 09 80 80
```

### 5.2. Trường hợp đặc biệt KwKwK

Đầu vào `ABABABA` cho các mã `65, 66, 258, 260, 257`.

| Mã đọc | next trước khi đọc | entry | Mục thêm | Đầu ra cộng dồn |
|---|---|---|---|---|
| 65 | 258 | A | không | A |
| 66 | 258 | B | 258 = AB | AB |
| 258 | 259 | AB | 259 = BA | ABAB |
| 260 | 260 | **ABA** (chưa có: prev + prev[0]) | 260 = ABA | ABABABA |
| 257 | 261 | EOI | | dừng |

## 6. Ca kiểm thử

Tiêu chí chung: `GIẢI_NÉN(NÉN(x)) = x`.

### 6.1. Kết quả cụ thể

| # | Đầu vào | Mã mong đợi | Số byte nén |
|---|---|---|---|
| T1 | rỗng | 257 | 2 (`80 80`) |
| T2 | `A` | 65, 257 | 3 (`20 c0 40`) |
| T3 | `AAAAAA` | 65, 258, 259, 257 | 5 |
| T4 | `ABABABA` | 65, 66, 258, 260, 257 | 6 |
| T5 | chuỗi ở mục 5 | 17 mã (bảng 5.1) | 20 |
| T6 | 256 byte từ 0x00 đến 0xFF | 0, 1, …, 255, 257 | 290 |

T6 cho thấy dữ liệu không lặp sẽ **phình ra** (256 byte thành 290 byte).

### 6.2. Biên và lỗi

| # | Tình huống | Mong đợi |
|---|---|---|
| T7 | Dữ liệu sinh đủ hơn 255 mã | Mã thứ 256 là mã đầu tiên rộng 10 bit |
| T8 | Dữ liệu ngẫu nhiên 20.000 byte | Có CLEAR sau mỗi 3838 mã dữ liệu; giải nén đúng |
| T9 | Đặt MAX_W = 9 hoặc 10 | Đặt lại thường xuyên; giải nén vẫn đúng |
| T10 | Độ dài 253–257 byte (ngẫu nhiên, toàn `A`, trộn `A`/`B`) | Giải nén đúng quanh điểm đổi độ rộng |
| T11 | Luồng rỗng hoặc bị cắt mất EOI | Báo lỗi "dữ liệu bị cắt" |
| T12 | Mã đầu tiên lớn hơn 255 (trừ CLEAR, EOI), hoặc mã lớn hơn next | Báo lỗi "mã không hợp lệ" |

## 7. Độ phức tạp

- Thời gian: O(n) trung bình nếu từ điển dùng bảng băm với khóa `(mã của w, c)`.
- Bộ nhớ: O(LIMIT), cố định với tối đa 4096 mục.

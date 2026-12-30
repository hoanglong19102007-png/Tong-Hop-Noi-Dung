# Cài đặt RLE encode/decode

**Người thực hiện:** Tú · **Tuần 3:** 03–09/01/2027

## 1. Nội dung

Cài đặt hàm `rle_encode` và `rle_decode` trên dữ liệu byte trong bộ nhớ, theo định dạng cặp `[count][value]` (count từ 1 đến 255) đã thiết kế ở tuần 2.

## 2. Mã nguồn (`rle.py`)

```python
"""Nén và giải nén RLE trên dữ liệu byte trong bộ nhớ.

Định dạng: các cặp [count][value], mỗi phần 1 byte, count từ 1 đến 255.
"""

MAX_COUNT = 255


def rle_encode(data: bytes) -> bytes:
    """Nén dữ liệu byte bằng RLE."""
    if len(data) == 0:
        return b""

    result = bytearray()
    current = data[0]
    count = 1

    for i in range(1, len(data)):
        if data[i] == current and count < MAX_COUNT:
            count += 1
        else:
            result.append(count)
            result.append(current)
            current = data[i]
            count = 1

    # Ghi đoạn cuối
    result.append(count)
    result.append(current)
    return bytes(result)


def rle_decode(payload: bytes) -> bytes:
    """Giải nén dữ liệu RLE. Báo ValueError nếu dữ liệu không hợp lệ."""
    if len(payload) % 2 != 0:
        raise ValueError("Dữ liệu RLE bị thiếu byte")

    result = bytearray()
    for i in range(0, len(payload), 2):
        count = payload[i]
        value = payload[i + 1]
        if count == 0:
            raise ValueError("count không hợp lệ")
        result.extend([value] * count)
    return bytes(result)


if __name__ == "__main__":
    sample = b"AAAAABBBCCCCCCCC"
    encoded = rle_encode(sample)
    print("Dữ liệu gốc :", sample)
    print("Sau khi nén :", encoded.hex(" ").upper())
    print("Sau giải nén:", rle_decode(encoded))
```

## 3. Kiểm thử encode/decode (`test_rle.py`)

```python
"""Kiểm thử encode/decode RLE (ca T01-T10 và E01-E03 trong tài liệu thiết kế)."""
import unittest

from rle import rle_decode, rle_encode

# (mã ca, đầu vào, kết quả nén mong đợi dạng hex)
VALID_CASES = [
    ("T01", b"", ""),
    ("T02", b"A", "01 41"),
    ("T03", b"AAAAABBBCCCCCCCC", "05 41 03 42 08 43"),
    ("T04", b"ABCD", "01 41 01 42 01 43 01 44"),
    ("T05", b"A" * 255, "FF 41"),
    ("T06", b"A" * 256, "FF 41 01 41"),
    ("T07", b"A" * 510, "FF 41 FF 41"),
    ("T08", b"A" * 600, "FF 41 FF 41 5A 41"),
    ("T09", bytes([0, 0, 0, 255, 255]), "03 00 02 FF"),
    ("T10", "ạạ".encode("utf-8"), "01 E1 01 BA 01 A1 01 E1 01 BA 01 A1"),
]

# (mã ca, dữ liệu nén bị lỗi dạng hex)
ERROR_CASES = [("E01", "05"), ("E02", "05 41 03"), ("E03", "00 41")]


class TestRLE(unittest.TestCase):
    def test_encode(self):
        for name, data, expected in VALID_CASES:
            with self.subTest(name):
                self.assertEqual(rle_encode(data), bytes.fromhex(expected))

    def test_decode_restores_data(self):
        for name, data, _ in VALID_CASES:
            with self.subTest(name):
                self.assertEqual(rle_decode(rle_encode(data)), data)

    def test_decode_invalid(self):
        for name, payload in ERROR_CASES:
            with self.subTest(name):
                with self.assertRaises(ValueError):
                    rle_decode(bytes.fromhex(payload))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

## 4. Cách chạy

Đặt `rle.py` và `test_rle.py` cùng một thư mục:

```
python3 rle.py
python3 test_rle.py
```

## 5. Kết quả chạy

```
Dữ liệu gốc : b'AAAAABBBCCCCCCCC'
Sau khi nén : 05 41 03 42 08 43
Sau giải nén: b'AAAAABBBCCCCCCCC'

test_decode_invalid (__main__.TestRLE.test_decode_invalid) ... ok
test_decode_restores_data (__main__.TestRLE.test_decode_restores_data) ... ok
test_encode (__main__.TestRLE.test_encode) ... ok

----------------------------------------------------------------------
Ran 3 tests in 0.001s

OK
```

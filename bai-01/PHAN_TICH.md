# Phân tích và thiết kế: ghép sách dùng hết phiếu quà tặng Fahasa

## 5.1. Phân tích Input/Output

| Chức năng | Đầu vào | Đầu ra hợp lệ | Dữ liệu không hợp lệ |
|---|---|---|---|
| 1. Xem sách | Không cần nhập | Mỗi dòng `<stt>. <mã> \| <tên> \| <giá>` theo thứ tự nhập, rồi `Có <n> cuốn` | Kho rỗng: in `Có 0 cuốn` |
| 2. Tìm cho một phiếu | Chuỗi số nguyên, cho phép dấu chấm ngăn cách | `Phiếu <giá trị>: <mã1> <tên1> + <mã2> <tên2>` hoặc dòng không có cặp | `Lỗi: Số tiền phải là số nguyên từ 1000 đến 5000000` |
| 3. Tìm cho nhiều phiếu | Chuỗi các phiếu cách nhau dấu `;` | Mỗi dòng kết quả theo đúng thứ tự nhập | Chỉ chứa dấu `;`/trống: `Lỗi: Chưa nhập phiếu nào`; phần tử sai thứ k: `Lỗi: Phiếu thứ k: Số tiền...` và không in kết quả lô |
| 4. Thêm sách | Mã, tên, chuỗi giá | `Đã thêm <mã> \| <tên> \| <giá>` | Mã sai, trùng; tên trống/dài >40; số tiền ngoài khoảng hoặc không phải số; không được thêm dữ liệu sai |
| 5. Thoát | Chọn `5` | `Kho có <n> cuốn. Tạm biệt!` | Lựa chọn khác 1-5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Kho rỗng không phát sinh lỗi chỉ số. Chương trình tiếp tục nhận lựa chọn đến khi người dùng thoát.

## 5.2. Phân tích thuật toán find_pair

**B1.** Nhận danh sách `books` và giá mục tiêu `voucher`.

**B2.** Khởi tạo bảng băm rỗng `seen`, ánh xạ `giá` -> cuốn sách.

**B3.** Với cuốn hiện tại `book = (mã, tên, giá)`, tính `needed = voucher - giá`.

**B4.** Tra `needed` trong `seen` trước khi ghi cuốn hiện tại.

**B5.** Nếu có, cuốn trong `seen` đứng trước cuốn hiện tại nên trả cặp theo thứ tự kho.

**B6.** Nếu không có, ghi `seen[giá] = cuốn hiện tại`, rồi xét cuốn tiếp theo.

**B7.** Hết danh sách mà chưa tìm thấy thì trả `None`.

### Pseudocode

```text
find_pair(books, voucher):
    seen <- từ điển rỗng
    for book in books:
        price <- book[2]
        needed <- voucher - price
        if needed exists in seen:
            return (seen[needed], book)
        seen[price] <- book
    return None
```

### Lưu đồ

```mermaid
flowchart TD
    A[Bắt đầu] --> B[Khởi tạo seen rỗng]
    B --> C{Còn cuốn?}
    C -->|Không| D[Trả None]
    C -->|Có| E[Lấy giá hiện tại]
    E --> F[Tính giá cần tìm]
    F --> G{Giá cần tìm đã có trong seen?}
    G -->|Có| H[Trả seen cần tìm và cuốn hiện tại]
    G -->|Không| I[Ghi giá và cuốn hiện tại]
    I --> C
```

Tìm thấy khi bảng băm đã có cuốn trước đó có giá là phần bù. Không tìm thấy khi duyệt hết kho mà không tồn tại phần bù đã ghi.

## 5.3. Chạy tay phiếu 200.000đ

| Bước | Cuốn đang xét | Giá cần tìm | Đã có trong từ điển? | Từ điển sau bước |
|---|---|---|---|---|
| 1 | FH101 - 65.000đ | 135.000đ | Không | {65000: FH101} |
| 2 | FH102 - 120.000đ | 80.000đ | Không | {65000: FH101, 120000: FH102} |
| 3 | FH103 - 85.000đ | 115.000đ | Không | + {85000: FH103} |
| 4 | FH104 - 135.000đ | 65.000đ | Có FH101 | Trả FH101 + FH104 |

## 5.4. Giải thích trường hợp đặc biệt

Phải tra trước rồi mới ghi để cuốn hiện tại chưa thể ghép với chính nó. Khi lấy giá cần tìm trước, chỉ cuốn đã được xét ở bước trước mới tìm thấy.

**Chạy tay phiếu 240.000đ theo thứ tự ngược:** danh sách chỉ có một cuốn 120.000đ.

| Bước | Cuốn đang xét | Nếu ghi trước | Tra sau khi ghi | Kết quả sai |
|---|---|---|---|---|
| 1 | 120.000đ | {120000: cuốn} | cần 120.000đ có trong bảng | Ghép cuốn với chính nó |

Cách đúng là tra cần 120.000đ trước, bảng rỗng, rồi ghi cuốn. Hết kho và không có cặp.

Hai cuốn cùng giá 85.000đ vẫn ghép được cho phiếu 170.000đ vì cuốn thứ nhất được ghi; cuốn thứ hai tra được phần bù 85.000đ và cặp có hai vị trí/túi khác nhau trong danh sách.

Kho rỗng không đi qua vòng lặp và trả `None`. Với kho có một cuốn 120.000đ cũng không ghép chính nó. Với kho không có tổng phù hợp thì trả `None`.

## 5.5. Phân tích độ phức tạp

Số cặp cần thử của vét cạn:

- Với 8 cuốn: `C(8,2) = 8*7/2 = 28` cặp.
- Với 200.000 cuốn: `C(200000,2) = 200000*199999/2 = 19999900000` cặp.

| Thuật toán | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Vét cạn 2 vòng lặp | O(n²) | O(1) |
| Bảng băm duyệt một lượt | O(n) thời gian trung bình; O(n) bộ nhớ bảng | O(n) |

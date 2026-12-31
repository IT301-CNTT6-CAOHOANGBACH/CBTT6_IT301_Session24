# Phân tích và thiết kế: nhập lô mã đơn Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mã đã nhập | Chọn `1` (chuỗi từ menu) | `<stt>. <mã>` theo đúng thứ tự, sau đó `Có <n> mã` | Không có dữ liệu phụ; danh sách rỗng vẫn in `Có 0 mã` |
| 2. Kiểm tra lô | Chọn `2`; chuỗi nhiều mã cách nhau bởi dấu phẩy, kiểu `str` | `Lô <n> mã: không có mã lặp` hoặc `Lô <n> mã: mã thứ <j> lặp lại mã thứ <i> (<mã>)` | `Lô không có mã nào`, hoặc `Mã đơn không hợp lệ: <chuỗi đã nhập>`; không thay đổi dữ liệu |
| 3. Nhập lô | Chọn `3`; chuỗi nhiều mã cách nhau bởi dấu phẩy, kiểu `str` | `Đã nhập <a> mã, bỏ <b> mã trùng`; nếu bỏ mã thì thêm `Mã bị bỏ: <danh sách>` | Lô rỗng hoặc mã sai: in `Lỗi: ...`; không nhập mã nào |
| 4. Tra một mã | Chọn `4`; một chuỗi mã, kiểu `str` | `Mã <mã> ở vị trí <i>` hoặc `Chưa có mã <mã>` | Mã sai định dạng: `Lỗi: Mã đơn không hợp lệ: <chuỗi đã nhập>` |
| 5. Thoát | Chọn `5` (chuỗi từ menu) | `Hệ thống có <n> mã. Tạm biệt!` | Chọn khác `1`-`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Đầu vào nhập từ bàn phím đều là chuỗi. Mã được bỏ khoảng trắng hai đầu, đổi sang chữ hoa và phải có đúng dạng `AH` cộng 6 chữ số. Khi một phần tử sai, `parse_batch()` ném lỗi trước khi `import_batch()` được gọi nên toàn bộ lô không được cập nhật.

## 2. Luồng chương trình

1. Khởi tạo `stock = make_stock()`, `known = set(stock)` và `positions` với số thứ tự bắt đầu từ 1.
2. In menu và đọc lựa chọn.
3. Chọn 1: duyệt `stock` theo thứ tự.
4. Chọn 2: tách và chuẩn hóa lô bằng `parse_batch()`, rồi gọi `first_duplicate()`; không cập nhật `stock`.
5. Chọn 3: chuẩn hóa toàn bộ lô trước, rồi gọi `import_batch()` để cập nhật `stock` và `known`; đồng bộ `positions` cho các mã mới.
6. Chọn 4: chuẩn hóa mã bằng `normalize()` thông qua `position_of()` và tra trực tiếp trong `positions`.
7. Chọn 5: in tổng số mã hiện có rồi kết thúc.
8. Với lựa chọn ngoài 1-5 hoặc dữ liệu sai, in thông báo lỗi và quay lại menu.

## 3. Các bước, lưu đồ của first_duplicate; chạy tay

### Các bước

- **B1:** Tạo `positions = {}` để ghi mã đã gặp và vị trí xuất hiện đầu tiên.
- **B2:** Duyệt `codes` từ trái sang phải, dùng vị trí bắt đầu từ 1.
- **B3:** Tra mã hiện tại trong `positions`.
- **B4:** Nếu đã tồn tại, trả `(positions[code], vị_trí_hiện_tại)`: đây là lần lặp đầu tiên gặp do duyệt thuận.
- **B5:** Nếu chưa tồn tại, ghi `positions[code] = vị_trí_hiện_tại`.
- **B6:** Sau khi duyệt hết mà không thấy trùng, trả `None`.

### Pseudocode

```text
procedure FIRST_DUPLICATE(codes)
    seen = dictionary rong
    for j from 1 to length(codes):
        code = codes[j - 1]
        if code exists in seen:
            i = seen[code]
            return (i, j)
        seen[code] = j
    return None
end procedure
```

### Lưu đồ Mermaid

```mermaid
flowchart TD
    A[Bắt đầu] --> B[Tạo bảng seen rỗng]
    B --> C[Đọc mã kế tiếp codes]
    C --> D{Còn mã?}
    D -->|Không| E[Trả None]
    D -->|Có| F{Mã đã trong seen?}
    F -->|Có| G[Trả vị trí đầu, vị trí hiện tại]
    F -->|Không| H[Ghi seen với vị trí hiện tại]
    H --> C
```

### Chạy tay

| Bước | Mã đang xét | Mã đã gặp chưa? | Vị trí trước đó | Cấu trúc ghi nhớ sau bước |
|---|---|---|---|
| 1 | AH000201 | Chưa | Không có | `{"AH000201": 1}` |
| 2 | AH000202 | Chưa | Không có | `{"AH000201": 1, "AH000202": 2}` |
| 3 | AH000203 | Chưa | Không có | `{"AH000201": 1, "AH000202": 2, "AH000203": 3}` |
| 4 | AH000202 | Đã gặp | 2 | `{"AH000201": 1, "AH000202": 2, "AH000203": 3}` |

Kết quả là mã thứ 4 lặp lại mã thứ 2. Trước mã thứ 4 không cần duyệt đến mã thứ 5 nên `AH000201` ở mã thứ 5 không phải lần lặp đầu tiên.

## 4. Ba cấu trúc dữ liệu song song

- `stock`: `list`, giữ thứ tự các mã đã nhập và dùng để hiển thị danh sách theo stt.
- `known`: `set`, ghi mã đã tồn tại để kiểm tra có mã trùng hay không theo thời gian trung bình O(1).
- `positions`: `dictionary`, ánh xạ mã đến vị trí trong `stock`, dùng để tra một mã theo thời gian trung bình O(1).

`stock` được cập nhật khi thêm mã mới. Ngay sau đó, `known` cũng được cập nhật để mã không được thêm lần nữa. `positions` cập nhật vị trí cho từng mã mới ở cuối danh sách. Cả ba cần được cập nhật đồng thời để trả lời đúng ba câu hỏi: danh sách/ thứ tự, mã đã tồn tại hay chưa, vị trí của một mã.

Không thay thế toàn bộ bằng list vì kiểm tra trùng và tra vị trí trên list cần duyệt/tìm kiếm nhiều lần. Với 200.000 phần tử, list làm độ phức tạp tăng mạnh; `set` và `dict` dùng bảng băm để tra trực tiếp.

## 5. Số phép so và Big-O

### 5.1 Số phép so sánh của bản cũ

Với lô 200.000 mã không trùng, bản cũ so từng mã mới với mọi mã đứng trước. Tổng phép so sánh của việc duyệt tất cả cặp là:

`0 + 1 + 2 + ... + 199999 = 199999 × 200000 / 2 = 19.999.900.000`

Trong đó phép so so sánh là phép duyệt từng mã của list, không tính chi phí hằng số khác.

### 5.2 Big-O

- Kiểm tra lô bằng `first_duplicate`: O(n) thời gian trung bình, O(n) bộ nhớ cho từ điển.
- Nhập lô bằng `import_batch`: O(n) thời gian trung bình, O(n) tổng bộ nhớ do `stock` và `known`.
- Tra một mã bằng `position_of`: O(1) trung bình nhờ dictionary.
- Tra một mã theo bản cũ bằng duyệt list: O(n).
- So duyệt list của bản cũ kiểm tra lô: O(n²), trong khi cách mới là O(n).

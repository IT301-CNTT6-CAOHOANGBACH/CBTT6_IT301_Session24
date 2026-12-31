# Phân tích và thiết kế: ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Chọn `1` (chuỗi), không nhập dữ liệu khác | Mỗi dòng `<stt>. <mã> | <tên> | <giá>`; cuối `Có <n> phụ kiện` | Danh mục rỗng thì vẫn in `Có 0 phụ kiện` |
| 2. Ghép vừa đúng | Chọn `2`; ngân sách là chuỗi số nguyên, cho phép dấu chấm ngăn cách (vd. `800.000`) | `<ngân sách>: <cặp>, <s> bước` | Không tìm thấy: `<ngân sách>: không có hai món nào vừa đúng, <s> bước`; sai số tiền: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000` |
| 3. Ghép sát ngân sách | Chọn `3`; ngân sách chuỗi số nguyên hợp lệ | `<ngân sách>: <cặp>, còn dư <số tiền>` | Không đủ mua hai món: `<ngân sách>: không đủ mua hai món`; sai số tiền: lỗi số tiền |
| 4. Thêm phụ kiện | Chọn `4`; giá chuỗi số; mã chuỗi dạng `FSxxx`; tên chuỗi 1-40 ký tự sau khi bỏ khoảng trắng hai đầu | `Đã thêm <mã> ở vị trí <i>`; vị trí bắt đầu từ 1 | Giá sai, mã sai, mã trùng, tên rỗng/quá dài lần lượt in đúng lỗi tương ứng; dữ liệu sai không thay đổi danh mục |
| 5. Thoát | Chọn `5` | `Danh mục có <n> phụ kiện. Tạm biệt!` | Không có dữ liệu phụ |
| Lựa chọn khác | Chuỗi rỗng hoặc số khác `1-5` | Tiếp tục vòng lặp menu | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo danh mục bằng `make_catalog()` và tập mã bằng duyệt danh mục ban đầu.
2. In menu chính, đọc lựa chọn bằng `input()`.
3. Chức năng 1 duyệt danh mục theo thứ tự hiện có và in số thứ tự từ 1.
4. Chức năng 2 chuyển chuỗi ngân sách bằng `check_amount()`, sau đó gọi `exact_pair()`.
5. Chức năng 3 chuyển chuỗi ngân sách bằng `check_amount()`, sau đó gọi `closest_pair()`.
6. Chức năng 4 đọc riêng giá, mã và tên, gọi `add_item()` để xác thực và chèn.
7. Chức năng 5 in số phụ kiện hiện có và kết thúc vòng lặp.
8. Mọi `ValueError` được giao diện bắt và in `Lỗi: <thông báo>`. Hàm nghiệp vụ không đọc hay in dữ liệu.

## 3. Các bước, lưu đồ của exact_pair; chạy tay

### Pseudocode

```text
B1. lo <- 0; hi <- độ dài danh mục - 1; bước <- 0
B2. Trong khi lo < hi:
B3.   bước <- bước + 1
B4.   tổng <- giá[catalog[lo]] + giá[catalog[hi]]
B5.   Nếu tổng = ngân sách:
          trả cặp (catalog[lo], catalog[hi]) và bước
B6.   Nếu tổng < ngân sách:
          lo <- lo + 1
       Ngược lại:
          hi <- hi - 1
B7. Sau khi kết thúc, trả (None, bước)
```

### Lưu đồ Mermaid

```mermaid
flowchart TD
    A[lo = 0, hi = n - 1, bước = 0] --> B{lo < hi?}
    B -- Không --> C[Không có cặp, trả bước]
    B -- Có --> D[bước = bước + 1]
    D --> E[tổng = giá[lo] + giá[hi]]
    E --> F{tổng = ngân sách?}
    F -- Có --> G[Trả cặp lo, hi và bước]
    F -- Không --> H{tổng < ngân sách?}
    H -- Có --> I[lo = lo + 1]
    H -- Không --> J[hi = hi - 1]
    I --> B
    J --> B
```

Mỗi lần tính tổng, `lo` hoặc `hi` dịch ít nhất một vị trí. Vì hai con trỏ không bao giờ dịch ra ngoài, thuật toán chỉ dừng khi tìm thấy cặp hoặc `lo >= hi`.

Số bước chính xác là số lần thực hiện phép cộng trong vòng `while`. Với danh mục rỗng hoặc chỉ một món, vòng không chạy nên bước bằng 0.

### Chạy tay ngân sách 800.000đ

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0: FS204 90k | 7: FS205 890k | 980k | Tổng > 800k | hi - 1 |
| 2 | 0: FS204 90k | 6: FS202 650k | 740k | Tổng < 800k | lo + 1 |
| 3 | 1: FS201 150k | 6: FS202 650k | 800k | Bằng ngân sách | Tìm thấy FS201 + FS202 |

### Chạy tay ngân sách 180.000đ

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---:|---:|---|---|
| 1 | 0 | 7 | 980k | > | hi - 1 |
| 2 | 0 | 6 | 740k | > | hi - 1 |
| 3 | 0 | 5 | 580k | > | hi - 1 |
| 4 | 0 | 4 | 480k | > | hi - 1 |
| 5 | 0 | 3 | 340k | > | hi - 1 |
| 6 | 0 | 2 | 340k | > | hi - 1 |
| 7 | 0 | 1 | 240k | > | hi - 1 |

Sau bước 7, `lo = 0`, `hi = 0`, vòng dừng. Không ghép `FS204` với chính nó.

## 4. Vì sao bỏ được một món

Danh mục bắt buộc đã được sắp xếp tăng dần theo giá; nếu cùng giá thì sắp theo mã tăng dần. Với `lo < hi`:

- Nếu tổng tại `lo, hi` nhỏ hơn ngân sách, mọi cặp có món đắt nhất thứ hai hoặc cao hơn cũng không thể làm tổng giảm; trong khi giữ `hi`, mọi món bên trái `lo` đều có giá không lớn hơn món tại `lo`, nên không thể tạo tổng vừa đủ lớn hơn. Do đó bỏ phía `lo` bằng cách tăng `lo`.
- Nếu tổng lớn hơn ngân sách, trong khi giữ `lo`, mọi món bên phải `hi` đều có giá không nhỏ hơn món tại `hi`; bỏ phía `hi` bằng cách giảm `hi` có thể làm tổng nhỏ xuống.
- Điều kiện theo thứ tự là bắt buộc để các kết luận bỏ nửa danh mục còn đúng.
- Hai món cùng giá nhưng khác mã vẫn hợp lệ vì điều kiện ghép không dựa vào trùng mã; chỉ loại trường hợp `lo == hi`, tức là cùng một phần tử.

## 5. Thiết kế closest_pair; chạy tay 1.000.000đ

`closest_pair` dùng hai con trỏ và một vòng `while`. Khi tổng không vượt ngân sách, ghi nhận cặp nếu tổng lớn hơn `best_total`; nếu bằng tổng cũ thì không ghi đè để giữ cặp gặp trước. Tiếp đó tăng `lo` để thử món bên trái lớn hơn.

Khi tổng vượt ngân sách, giảm `hi` để lấy món đắt hơn nhỏ hơn. Mỗi cặp được loại bỏ một cách có căn cứ do tính chất sắp thứ tự. Quá trình này duyệt đủ các cơ hội để các tổng tiềm năng không vượt ngân sách xuất hiện, nên kết quả là tổng lớn nhất.

Chạy tay ngân sách 1.000.000đ:

| Bước | lo | hi | Tổng | Hành động | Cặp tốt nhất |
|---|---|---|---|---|---|
| 1 | 0: 90k | 7: 890k | 980k | ≤; ghi nhận; lo + 1 | FS204 + FS205, 980k |
| 2 | 1: 150k | 7: 890k | 1.040k | >; hi - 1 | 980k |
| 3 | 1: 150k | 6: 650k | 800k | ≤; lo + 1 | 980k |
| 4 | 2: 250k | 6: 650k | 900k | ≤; lo + 1 | 980k |
| 5 | 3: 390k | 6: 650k | 1.040k | >; hi - 1 | 980k |
| 6 | 3: 390k | 5: 490k | 880k | ≤; lo + 1 | 980k |

Các bước tiếp theo không làm tổng vượt 980k. Kết quả là cặp gặp đầu tiên với tổng 980k, còn dư 20k.

## 6. Big-O

| Hàm/thao tác | Thời gian | Không gian bổ sung |
|---|---|---|
| `exact_pair(catalog, budget)` | O(n) | O(1) |
| `closest_pair(catalog, budget)` | O(n) | O(1) |
| `add_item(catalog, codes, ...)` | O(n) để tìm chỗ + O(n) để dịch mảng khi chèn = O(n) | O(1) |
| Vét cạn thử mọi cặp | O(n²) | Thường O(1) hoặc O(k) tùy cách lưu kết quả |

Hai hàm ghép chỉ dịch tối đa n lần và mỗi lần tính tổng O(1). Phương pháp vét cạn dùng hai vòng lặp qua i và j, thử xấp xỉ n(n-1)/2 cặp. Với 300.000 phụ kiện, hai con trỏ có tối đa n-1 lần tính tổng cho mỗi lượt, nên mục tiêu dưới 2 giây là phù hợp.

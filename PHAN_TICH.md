# Phân tích và thiết kế: hoạt động mới nhất trước

## 1. Input / Output

| Hàm                          | Đầu vào (kiểu dữ liệu)                                                                                | Trả về khi hợp lệ                                                                                                                            | Trả về trong các bẫy                                                                                                |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `latest_first_v1(events)`   | `events`: list các sự kiện, xếp từ cũ tới mới (ví dụ `list[str]`)                             | List **mới** chứa các sự kiện theo thứ tự **mới nhất trước**; không làm thay đổi `events`                           | Không có bẫy riêng; nếu `events` rỗng thì trả về `[]`                                                      |
| `latest_first_v2(events)`   | `events`: list các sự kiện, xếp từ cũ tới mới (ví dụ `list[str]`)                             | List **mới** chứa các sự kiện theo thứ tự **mới nhất trước** (cùng kết quả với v1); không làm thay đổi `events` | Không có bẫy riêng; nếu `events` rỗng thì trả về `[]`                                                      |
| `recent_message(events, k)` | `events`: list các sự kiện, xếp từ cũ tới mới; `k`: số nguyên (số sự kiện cần hiển thị) | Chuỗi dạng `"{count} hoạt động gần nhất: {e1}, {e2}, ..."` với `count = min(k, len(events))` (lấy `k` sự kiện mới nhất)       | `k <= 0` → `"Số sự kiện cần hiện phải lớn hơn 0."`; `events` rỗng → `"Chưa có hoạt động nào."` |

## 2. Giải pháp 1

Ý tưởng:

- Tạo danh sách kết quả rỗng.
- Duyệt `events` theo thứ tự từ **cũ tới mới**.
- Với mỗi sự kiện, dùng `insert(0, event)` để chèn vào **đầu** danh sách kết quả. Nhờ vậy phần tử mới đọc được sẽ đứng trước các phần tử đã có, tạo ra thứ tự đảo ngược (mới nhất trước).
- Không sửa `events` vì luôn tạo list mới.

Minh họa trên ví dụ ở mục 1:

- Ví dụ: `events = ["Đặt GrabBike", "Thanh toán 25.000đ", "Đánh giá 5 sao", "Đặt GrabFood", "Nhận ưu đãi"]`
- Bước 1: đọc `"Đặt GrabBike"` → `result = ["Đặt GrabBike"]`
- Bước 2: đọc `"Thanh toán 25.000đ"` → chèn đầu → `["Thanh toán 25.000đ", "Đặt GrabBike"]`
- Bước 3: đọc `"Đánh giá 5 sao"` → `["Đánh giá 5 sao", "Thanh toán 25.000đ", "Đặt GrabBike"]`
- Bước 4: đọc `"Đặt GrabFood"` → `["Đặt GrabFood", "Đánh giá 5 sao", "Thanh toán 25.000đ", "Đặt GrabBike"]`
- Bước 5: đọc `"Nhận ưu đãi"` → `["Nhận ưu đãi", "Đặt GrabFood", "Đánh giá 5 sao", "Thanh toán 25.000đ", "Đặt GrabBike"]`

Mã giả:

```text
Hàm latest_first_v1(events):
    result <- danh sách rỗng
    Với mỗi event trong events (đi từ đầu đến cuối):
        chèn event vào vị trí 0 của result
    Trả về result
```

## 3. Giải pháp 2

Ý tưởng:

- Tạo danh sách kết quả rỗng.
- Duyệt `events` theo chỉ số từ **cuối về đầu** (`n-1` xuống `0`).
- Với mỗi phần tử duyệt được, dùng `append` để thêm vào cuối danh sách kết quả. Vì duyệt ngược nên phần tử mới nhất được thêm trước.
- Dùng `append` tránh việc phải dịch các phần tử như `insert(0, ...)`.

Minh họa trên ví dụ ở mục 1:

- Ví dụ: `events = ["Đặt GrabBike", "Thanh toán 25.000đ", "Đánh giá 5 sao", "Đặt GrabFood", "Nhận ưu đãi"]` (n = 5)
- i = 4: lấy `"Nhận ưu đãi"` → `result = ["Nhận ưu đãi"]`
- i = 3: lấy `"Đặt GrabFood"` → `["Nhận ưu đãi", "Đặt GrabFood"]`
- i = 2: lấy `"Đánh giá 5 sao"` → `["Nhận ưu đãi", "Đặt GrabFood", "Đánh giá 5 sao"]`
- i = 1: lấy `"Thanh toán 25.000đ"` → `["Nhận ưu đãi", "Đặt GrabFood", "Đánh giá 5 sao", "Thanh toán 25.000đ"]`
- i = 0: lấy `"Đặt GrabBike"` → `["Nhận ưu đãi", "Đặt GrabFood", "Đánh giá 5 sao", "Thanh toán 25.000đ", "Đặt GrabBike"]`

Mã giả:

```text
Hàm latest_first_v2(events):
    result <- danh sách rỗng
    n <- độ dài của events
    Với i đi từ n-1 xuống 0:
        thêm events[i] vào cuối result
    Trả về result
```

## 4. Đo thời gian và số thao tác

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số thao tác GP1 | Số thao tác GP2 |
| ------------- | --------------------- | --------------------- | ----------------- | ----------------- |
| 1.000         | 0.000369              | 0.000145              | 2.002             | 2.003             |
| 10.000        | 0.028050              | 0.001324              | 20.002            | 20.003            |
| 50.000        | 0.959335              | 0.004847              | 100.002           | 100.003           |

Phiên bản Python và máy đo:

- Python 3.12.10 (64-bit, MSC v.1943)
- Windows 10
- Đo bằng `timeit.repeat(..., number=1, repeat=3)` lấy giá trị nhỏ nhất; "số thao tác" là số bước đếm đơn giản trong mã (khởi tạo/gán/lặp/chèn hoặc thêm/trả về).

## 5. So sánh

| Tiêu chí                | Giải pháp 1                                                                              | Giải pháp 2                                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Thời gian (Big-O)        | `O(n^2)` do mỗi lần `insert(0, ...)` phải dịch các phần tử đang có sang phải | `O(n)` do duyệt một lần và `append` trung bình `O(1)`                                           |
| Bộ nhớ phụ (Big-O)     | `O(n)` cho danh sách kết quả mới                                                     | `O(n)` cho danh sách kết quả mới                                                                     |
| Kết quả đo             | Chậm hơn rõ rệt khi n lớn (50.000 phần tử ~ 0.959s)                                 | Nhanh hơn rõ rệt (50.000 phần tử ~ 0.0048s)                                                           |
| Dễ đọc, dễ bảo trì  | Dễ đọc, ý tưởng "chèn lên đầu" trực quan                                        | Dễ đọc, ý tưởng "duyệt ngược rồi thêm cuối" cũng rõ ràng                                    |
| Phù hợp với bối cảnh | Chỉ ổn với danh sách nhỏ; không phù hợp khi nhật ký lớn                         | Phù hợp hơn cho màn hình "Hoạt động gần đây" vì dữ liệu có thể lớn và cần xử lý nhanh |

Giải pháp được chọn và lý do:

- Chọn **Giải pháp 2 (`latest_first_v2`)**. Cả hai cho cùng kết quả và cùng bộ nhớ phụ `O(n)`, nhưng GP2 có thời gian `O(n)` và tránh chi phí dịch phần tử của `insert(0, ...)` (`O(n^2)`). Kết quả đo thực tế cũng cho thấy GP2 nhanh hơn nhiều khi kích thước tăng, nên phù hợp hơn với bối cảnh nhật ký hoạt động có thể dài.

## 6. Chạy tay

| Bước     | Giải pháp 1                                                                  | Giải pháp 2                                                      |
| ---------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Đầu vào | `["A", "B", "C"]` (cũ → mới), `result=[]`                               | `["A", "B", "C"]` (cũ → mới), `result=[]`, `n=3`          |
| 1          | Đọc `A`, `insert(0,"A")` → `result=["A"]` (dịch 0 phần tử)         | `i=2`, lấy `"C"`, `append("C")` → `result=["C"]`         |
| 2          | Đọc `B`, `insert(0,"B")` → `result=["B","A"]` (dịch 1 phần tử)     | `i=1`, lấy `"B"`, `append("B")` → `result=["C","B"]`     |
| 3          | Đọc `C`, `insert(0,"C")` → `result=["C","B","A"]` (dịch 2 phần tử) | `i=0`, lấy `"A"`, `append("A")` → `result=["C","B","A"]` |
| Kết quả  | `["C","B","A"]`                                                              | `["C","B","A"]`                                                  |

Số tham chiếu phải dịch: giải pháp 1 tổng cộng 3 lần dịch cho ví dụ 3 phần tử (0 + 1 + 2), tổng quát `n*(n-1)/2`; giải pháp 2 là 0 lần (chỉ thêm vào cuối).

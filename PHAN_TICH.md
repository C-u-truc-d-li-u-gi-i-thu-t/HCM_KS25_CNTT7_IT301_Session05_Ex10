# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

Hàng chờ dùng mảng vòng có đúng `capacity` ô. `_front` là chỉ số ô đầu hàng, `_size` là số đơn đang chờ, và `_capacity` là sức chứa. Các chỉ số được tính theo modulo để quay về đầu mảng khi vượt qua ô cuối.

| Phương thức | Đầu vào | Kết quả thường | Trường hợp biên / bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: số nguyên dương | Tạo hàng rỗng với `_data` gồm đúng `capacity` ô `None`; `_front = 0`, `_size = 0` | Nếu không phải số nguyên dương (kể cả `bool`) thì phát sinh `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | `code`: mã đơn, có thể là giá trị Python bất kỳ | Thêm mã vào cuối hàng và trả `True` | Nếu hàng đầy, trả `False`, không thay đổi dữ liệu. Khi vị trí ghi vượt cuối mảng, chỉ số quay vòng về đầu |
| `dequeue()` | Không có | Trả mã đơn ở đầu hàng, xóa ô đó về `None`, cập nhật đầu hàng và giảm kích thước | Hàng rỗng trả `None`. Khi lấy ở ô cuối mảng, đầu hàng quay về ô 0. Lấy hết đơn phải để mọi ô trong `_data` là `None` |
| `peek()` | Không có | Trả mã đơn đầu hàng, không xóa | Hàng rỗng trả `None` |
| `size()` | Không có | Trả số đơn hiện có | Hàng rỗng trả `0`; hàng đầy trả `capacity` |
| `is_full()` | Không có | Trả `True` nếu `size == capacity`, ngược lại `False` | Hàng rỗng trả `False`; hàng 1 chỗ đang có đơn trả `True` |
| `to_list()` | Không có | Trả một list mới chứa mã đơn từ đầu đến cuối hàng | Hàng rỗng trả `[]`; thứ tự vẫn đúng khi dữ liệu nằm vắt qua cuối và đầu mảng |

## 2. Thông tin lưu thêm và bẫy 2

Ngoài `_data`, cần `_capacity`, `_front` và `_size`. Không cần lưu riêng chỉ số cuối hàng: tính chỉ số đó từ đầu hàng và số đơn đang chờ. Cách này phân biệt được hàng rỗng (`_size == 0`) với hàng đầy (`_size == _capacity`) kể cả khi `_front` trùng chỉ số cuối.

Mô phỏng với sức chứa 3, thêm A, B, C rồi lấy hai đơn và thêm D, E:

| Bước | Thao tác | `_data` | `_front` | `_size` | Hàng theo thứ tự |
|---|---|---|---:|---:|---|
| 1 | Ban đầu | `[None, None, None]` | 0 | 0 | `[]` |
| 2 | Thêm A, B, C | `[A, B, C]` | 0 | 3 | `[A, B, C]` |
| 3 | Lấy A và B | `[None, None, C]` | 2 | 1 | `[C]` |
| 4 | Thêm D | `[D, None, C]` | 2 | 2 | `[C, D]` |
| 5 | Thêm E | `[D, E, C]` | 2 | 3 | `[C, D, E]` |

Hai đơn mới được ghi vào các ô trống ở đầu vùng lưu trữ. Không cần di chuyển C; phép `to_list()` đi theo thứ tự vòng từ chỉ số `_front`.

## 3. Công thức chỉ số

Với `capacity = C`, đầu hàng `front` và kích thước `size`:

- Ô ghi đơn mới: `rear = (front + size) % C`.
- Sau khi lấy một đơn, đầu hàng mới: `front = (front + 1) % C`.
- Ô thứ `i` tính từ đầu hàng khi tạo danh sách: `(front + i) % C`, với `0 <= i < size`.

Phép modulo `% C` đưa chỉ số về khoảng `0` đến `C - 1`. Vì vậy khi chỉ số vượt qua ô cuối `C - 1`, nó quay về ô 0. Trường hợp sức chứa 1 cũng hoạt động: chỉ số luôn là 0; `_size` cho biết ô đó đang rỗng hay có đơn.

## 4. So sánh với list và `pop(0)`

List thường kết hợp `append()` và `pop(0)` có thao tác lấy đầu hàng O(n): sau khi bỏ phần tử đầu, Python phải dịch các phần tử còn lại lên một vị trí. Với hàng tối đa 50 đơn, mỗi lần lấy khi có 41 đơn phải dịch 40 tham chiếu. Trong vòng lặp 200.000 đơn của đề, có 199.960 lần lấy như vậy, tương đương khoảng `199.960 × 40 = 7.998.400` lượt dịch tham chiếu.

Mảng vòng chỉ cập nhật một ô, `_front` và `_size` khi lấy đơn; thêm đơn cũng chỉ ghi vào một ô rồi cập nhật `_size`. Hai thao tác này đều O(1), không phụ thuộc số đơn đang chờ và không làm thay đổi độ dài vùng `_data`.

Nếu sau này cho phép tăng sức chứa, tạo vùng mới lớn hơn rồi chép lần lượt `size` đơn theo thứ tự vòng: `new_data[i] = old_data[(front + i) % old_capacity]` với `i` từ 0 đến `size - 1`. Sau khi chép, đặt `front = 0`; đơn cũ vẫn đứng trước và các đơn mới được nối sau chúng. Việc mở rộng tốn O(size) cho lần mở rộng đó.

## 5. Bộ dữ liệu thử

Các kết quả mong đợi dưới đây được tính theo FIFO và trạng thái mảng vòng. Kết quả thực tế được đối chiếu với triển khai hiện tại; bộ kiểm thử đi kèm đã chạy thành công 8/8 test.

| Dữ liệu / thao tác | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Sức chứa `0`, `-3`, `2.5`, `"3"` | Mỗi lần khởi tạo phát sinh `ValueError("Sức chứa phải là số nguyên dương")` | Khớp; test `test_suc_chua_sai` qua |
| Hàng sức chứa 2: thêm A, B, C; sau đó lấy A, B, lấy thêm lần nữa | Thêm: `True, True, False`; hàng `[A, B]`; lấy: `A, B, None`; hàng rỗng, `peek() is None` | Khớp; test `test_day_va_rong` qua |
| Hàng sức chứa 3: thêm A, B, C; lấy hai; thêm D, E | `_data == [D, E, C]`, `to_list() == [C, D, E]`; lấy tiếp được C, D, E | Khớp; test `test_vong_quanh` qua |
| Hàng sức chứa 1: lặp 5 lần thêm `k`, thử thêm 99, rồi lấy | Mỗi lượt lần lượt trả `True`, `False`, `k`; sau mỗi lượt hàng rỗng | Khớp; test `test_mot_cho` qua |
| Hàng sức chứa 3: thêm A rồi lấy hết | Mọi ô trong `_data` đều là `None` | Khớp; test `test_khong_giu_tham_chieu_thua` qua |
| Hàng sức chứa 50: lặp 200.000 lần, nếu kích thước lớn hơn 40 thì lấy một đơn | Đã nấu `199960` đơn; còn 40 đơn `GF199960` đến `GF199999`; đầu hàng `GF199960` | Khớp; test hiệu năng qua và `pytest -q` báo 8 passed |

## 6. Độ phức tạp

Gọi `C` là sức chứa và `n` là số đơn hiện có (`0 <= n <= C`). Bộ nhớ vùng hàng đợi luôn là O(C); các thuộc tính chỉ số dùng O(1) bộ nhớ phụ.

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---:|---:|
| `enqueue(code)` | O(1) | O(1) |
| `dequeue()` | O(1) | O(1) |
| `peek()` | O(1) | O(1) |
| `size()` | O(1) | O(1) |
| `is_full()` | O(1) | O(1) |
| `to_list()` | O(n) | O(n) cho list kết quả |

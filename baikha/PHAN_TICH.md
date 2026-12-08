# Phân tích và thiết kế: sao kê MB Bank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem sao kê gần nhất | Lựa chọn `"1"` (`str`), số giao dịch `k` (`str`) | In tối đa `k` giao dịch mới nhất trước, mỗi dòng `<mã> \| <nội dung> \| <+/-tiền>` | **Bẫy 1:** `k > len(txs)` thì in toàn bộ lịch sử từ mới đến cũ; lịch sử rỗng `[]` thì không in dòng nào. **Bẫy 4:** `300.000` giao dịch trả kết quả dưới 1 giây, không sửa `txs`. **Bẫy 5:** `k <= 0` hoặc không phải số nguyên dương $\rightarrow$ `Lỗi: Số giao dịch phải là số nguyên dương`. |
| 2. Ghi giao dịch | Lựa chọn `"2"`, nội dung (`str`), số tiền có/không dấu `+`, `-` (`str`) | Tự sinh mã `MB<số thứ tự >= 3 chữ số>`, nối cuối `txs`, in `Đã ghi <mã>: <+/-tiền>.` | **Bẫy 2:** nội dung rỗng hoặc toàn khoảng trắng $\rightarrow$ `Lỗi: Nội dung không được để trống`; số tiền bằng `0`, `-0`, số thực `1.5`, chữ `"abc"`, rỗng hoặc chỉ có dấu `"-"` $\rightarrow$ `Lỗi: Số tiền phải là số nguyên khác 0 (âm là tiền ra)` (`txs` giữ nguyên). |
| 3. Quan sát dung lượng list | Lựa chọn `"3"`, số phần tử `n` từ `1` đến `100` (`str`) | Bảng `số phần tử \| getsizeof (byte)` tại lúc `0` phần tử và mỗi mốc `sys.getsizeof` tăng lên | **Bẫy 3:** đo trực tiếp trên máy đang chạy bằng `sys.getsizeof`. **Bẫy 5:** `n` ngoài đoạn `1..100` hoặc không phải số nguyên $\rightarrow$ `Lỗi: Số phần tử phải là số nguyên từ 1 đến 100`. |
| 4. Đo bản cũ và bản mới | Lựa chọn `"4"` (`str`) | Bảng `n \| insert(0) (ms) \| đọc từ cuối (ms)` cho `n = 20000, 40000, 80000` | Không làm thay đổi danh sách `txs` đang dùng của tài khoản hiện tại. |
| 5. Thoát / Nhập sai menu | Lựa chọn `"5"` hoặc chuỗi bất kỳ (`str`) | Chọn `"5"`: in `Cảm ơn quý khách đã sử dụng MB Bank!` và kết thúc | **Bẫy 5:** nhập ngoài `1..5` (ví dụ `"x"`) $\rightarrow$ in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại menu. |

## 2. Luồng chương trình

1. Khởi tạo lịch sử mẫu `txs = make_txs()` (5 giao dịch `MB001..MB005`).
2. Lặp hiển thị menu chính (`show_menu()`) và đọc `choice`:
   - `choice == "1"`: đọc chuỗi `k_text`; nếu không phải số nguyên dương thì báo lỗi, ngược lại gọi `latest_first(txs, int(k_text))` (duyệt chỉ số lùi từ `len(txs) - 1` và `append`) rồi in từng giao dịch kèm định dạng tiền `money()`.
   - `choice == "2"`: đọc `content` và `amount_text`, gọi `add_tx(txs, content, amount_text)` trong `try...except ValueError`. Nếu hợp lệ in mã và số tiền vừa ghi; nếu sai dữ liệu in `Lỗi: <thông báo>`.
   - `choice == "3"`: đọc `n_text`, kiểm tra số nguyên `1 <= n <= 100`; hợp lệ thì gọi `capacity_steps(n)` và in bảng mốc đổi dung lượng.
   - `choice == "4"`: gọi `benchmark((20000, 40000, 80000))` đo thời gian `statement_slow` và `latest_first`, in bảng so sánh theo đơn vị mili-giây (`ms`).
   - `choice == "5"`: in lời cảm ơn và thoát vòng lặp (`break`).
   - Trường hợp khác: in thông báo lựa chọn không hợp lệ.

## 3. insert(0) và đọc từ cuối

- **Số phần tử bị dịch của `statement_slow`:**
  - Ở lượt thứ `i` (`i = 0, 1, ..., n - 1`), danh sách `result` đang có `i` phần tử; lệnh `result.insert(0, tx)` phải dồn toàn bộ `i` con trỏ hiện có sang phải 1 ô để lấy chỗ trống ở chỉ số `0`.
  - Tổng số phần tử phải dịch cho `n` giao dịch là:
    `0 + 1 + 2 + ... + (n - 1) = n(n - 1) / 2` phần tử.
- **Độ phức tạp Big-O:**
  - **`statement_slow` (`insert(0)`):** Thời gian **`O(n^2)`**, bộ nhớ phụ **`O(n)`** cho danh sách kết quả.
  - **`latest_first(txs, k)` (đọc chỉ số từ cuối + `append`):** Thời gian **`O(min(k, n))`** — khi lấy toàn bộ sao kê (`k = n`) là **`O(n)`** (`0` phần tử bị dịch), bộ nhớ phụ **`O(min(k, n))`** (`O(n)` khi `k = n`).

Phiên bản Python, máy đo: Python 3.14.7 trên Windows 11 (`Windows-11-10.0.26300-SP0`)

| n | insert(0) (ms) | Đọc từ cuối (ms) |
|---|---|---|
| 20.000 | 46.03 | 0.51 |
| 40.000 | 170.81 | 1.18 |
| 80.000 | 754.51 | 2.94 |

- **Nhận xét tốc độ tăng khi `n` gấp đôi:**
  - Với `insert(0)`: từ `20.000` lên `40.000` tăng **`3.71` lần**, từ `40.000` lên `80.000` tăng **`4.42` lần** (xấp xỉ **gấp 4 lần** mỗi khi `n` gấp đôi, khớp lý thuyết bậc hai `O(n^2)`).
  - Với đọc từ cuối + `append`: từ `20.000` lên `40.000` tăng **`2.30` lần**, từ `40.000` lên `80.000` tăng **`2.49` lần** (xấp xỉ **gấp 2 lần** mỗi khi `n` gấp đôi, khớp lý thuyết tuyến tính `O(n)`, nhanh hơn bản cũ hơn **250 lần** ở mức `80.000` giao dịch).

## 4. Mốc dung lượng list (n = 40)

*(Trên CPython 64-bit, khung đối tượng `list` rỗng chiếm `56` byte và mỗi ô tham chiếu con trỏ chiếm `8` byte):*

| Số phần tử | getsizeof (byte) | Tăng thêm |
|---|---|---|
| `0` | `56` | Mốc ban đầu (`0` ô con trỏ, 56 byte header của `PyListObject`) |
| `1` | `88` | `+32` byte (cấp phát `4` ô con trỏ $\rightarrow$ đủ dùng cho phần tử `1..4`) |
| `5` | `120` | `+32` byte (mở rộng lên `8` ô con trỏ $\rightarrow$ đủ dùng cho phần tử `5..8`) |
| `9` | `184` | `+64` byte (mở rộng lên `16` ô con trỏ $\rightarrow$ đủ dùng cho phần tử `9..16`) |
| `17` | `248` | `+64` byte (mở rộng lên `24` ô con trỏ $\rightarrow$ đủ dùng cho phần tử `17..24`) |
| `25` | `312` | `+64` byte (mở rộng lên `32` ô con trỏ $\rightarrow$ đủ dùng cho phần tử `25..32`) |
| `33` | `376` | `+64` byte (mở rộng lên `40` ô con trỏ $\rightarrow$ đủ dùng cho phần tử `33..40`) |

Vì sao append tính trung bình vẫn nhanh:
- `list` trong CPython không mở rộng từng ô một mà **cấp phát dư (over-allocation)** theo tỷ lệ hình học (tăng thêm khoảng `1/8` dung lượng hiện tại cộng hằng số, tạo dãy sức chứa `0 -> 4 -> 8 -> 16 -> 24 -> 32 -> 40 -> 52 -> ...`).
- Phần lớn các lệnh `append` (ví dụ `34/40` lần trong bảng trên) chỉ ghi thẳng con trỏ vào ô trống có sẵn trong **`O(1)`** mà không cấp phát hay chép lại vùng nhớ.
- Các lần phải cấp vùng nhớ mới và chép lại `k` phần tử cũ xảy ra ngày càng thưa dần theo cấp số nhân, nên tổng số phép chép qua `n` lần `append` chỉ cỡ `O(n)`. Chia trung bình (phân tích khấu hao — *amortized analysis*) cho `n` thao tác, mỗi lệnh `append` có chi phí trung bình là **`O(n) / n = O(1)`**.

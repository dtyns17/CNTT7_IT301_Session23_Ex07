# PHAN_TICH.md — Phân tích và sửa lỗi hàm `measure`

## 1. Tính tay thời gian thật tại n = 1.000

- `scan_catalog` xử lý 1.000 mã nên chi phí cơ bản là `0.002 * 1.000 / 1.000 = 0.002` giây = **2 ms**. Đây là thời gian thật cần đo khi không có nhiễu máy.
- `load_catalog` tạo 1.000 mã nên tốn `0.05 * 1.000 / 1.000 = 0.05` giây = **50 ms**.
- Ở mã cũ, khoảng giữa `start = clock()` và `elapsed = clock() - start` chứa cả `make_input(n)` lẫn `func(data)`. Vì vậy phép đo cộng cả 50 ms tạo danh mục, thời gian quét và nhiễu máy; nó không chỉ đo hàm quét.

## 2. Lỗi đặt tạo dữ liệu trong phần bấm giờ

Dòng `data = make_input(n)` nằm sau `start = clock()` và trước `elapsed = clock() - start`, nên thời gian tạo dữ liệu bị tính vào kết quả. Điều này vi phạm **Bước 1** của đặc tả: gọi `make_input(n)` đúng một lần cho mỗi kích thước và gọi ở ngoài phần bấm giờ.

Vòng lặp `for _ in range(repeat)` bao quanh dòng tạo dữ liệu, vì vậy `make_input` bị gọi `repeat` lần cho mỗi kích thước. Với `repeat = 5`, nó bị gọi thừa **4 lần** (đúng ra chỉ gọi 1 lần).

Cách sửa là đưa `data = make_input(n)` lên trước vòng lặp `repeat`, sau đó chỉ đặt hai lệnh đọc đồng hồ bao quanh `func(data)`.

## 3. Lỗi giữ sai lần chạy

Mã cũ khởi tạo `best = 0` rồi cập nhật khi `elapsed > best`. Điều kiện này giữ **lần chạy lâu nhất**. Lần lâu nhất thường bị ảnh hưởng bởi nhiễu hoặc máy bận, nên không đại diện tốt cho chi phí cơ bản của hàm theo đặc tả.

Cần khởi tạo `best = None` (để lần đo đầu tiên luôn được nhận) và cập nhật khi `best is None or elapsed < best`. Như vậy kết quả là thời gian nhỏ nhất trong `repeat` lần.

## 4. Lỗi đổi đơn vị

Đồng hồ trả về giây, nhưng bảng cần mili giây. Phải nhân thời gian nhỏ nhất với **1.000** trước khi lưu vào `rows`: `best * 1000`.

Con số `0.056` ở n = 1.000 của mã cũ thực chất là **0.056 giây = 56 ms**, gồm 50 ms tạo dữ liệu + 2 ms quét + 4 ms nhiễu ở lần đầu. Mã cũ vừa đo thừa thời gian tạo dữ liệu, vừa ghi giá trị giây dưới nhãn `ms` mà không nhân 1.000.

## 5. Tính tay bảng sau khi sửa

Mỗi kích thước tạo dữ liệu một lần ngoài đồng hồ. `RUNS` tăng sau mỗi lần quét; mỗi nhóm 5 lần ứng với một kích thước đều nhận dãy nhiễu `[0.004, 0.0, 0.001, 0.0005, 0.002]` giây. Do đó lần thứ hai trong mỗi nhóm có nhiễu bằng 0 và là lần nhanh nhất.

| n | Thời gian 5 lần quét (ms) | Lần được giữ | Kết quả (ms) | Tỉ lệ |
|---:|---|---:|---:|---:|
| 1.000 | 6, 2, 3, 2.5, 4 | lần 2 | 2.000 | — |
| 2.000 | 8, 4, 5, 4.5, 6 | lần 2 | 4.000 | x2.0 |
| 4.000 | 12, 8, 9, 8.5, 10 | lần 2 | 8.000 | x2.0 |
| 8.000 | 20, 16, 17, 16.5, 18 | lần 2 | 16.000 | x2.0 |

Vì chỉ giữ phần quét và chọn lần có nhiễu bằng 0, thời gian tăng tuyến tính theo n: khi n gấp đôi, thời gian cũng gấp đôi.

## 6. Vì sao nhận tham số `clock`

Tiêm đồng hồ qua tham số `clock` giúp hàm không phụ thuộc trực tiếp vào thời gian thực. Khi chạy thật, mặc định dùng `time.perf_counter` có độ phân giải phù hợp để đo thời gian. Khi kiểm thử, truyền `SimClock.now` để chủ động điều khiển thời gian, tạo nhiễu có thể lặp lại và so sánh kết quả chính xác. Nhờ đó test nhanh, ổn định, không phụ thuộc tốc độ máy chấm hay tải hệ thống.

## 7. Năm tình huống kiểm thử và kết quả chạy

Các test dưới đây dùng đồng hồ giả lập. Thời gian `make_input` được cố tình đặt là 3 giây để xác nhận nó không lọt vào kết quả đo.

| Tình huống | Thiết lập | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|---|
| `repeat = 1` | Hàm tốn 0.25 giây, chạy 1 lần | `[(1, 250.0)]` ms | Đạt: `[(1, 250.0)]` ms |
| `sizes` rỗng | `sizes = []` | `[]`; không gọi tạo dữ liệu hay hàm đo | Đạt: `[]` |
| Lần chậm nhất nằm đầu | Chi phí 0.010 giây; nhiễu `[0.5, 0.2, 0.0, 0.3]` | Giữ lần 3, kết quả 10 ms | Đạt: `[(1, 10.0)]` ms |
| Lần chậm nhất nằm cuối | Chi phí 0.010 giây; nhiễu `[0.0, 0.2, 0.9]` | Giữ lần 1, kết quả 10 ms | Đạt: `[(1, 10.0)]` ms |
| `make_input` rất chậm | Tạo dữ liệu tốn 3 giây; hàm đo tốn 0.001 giây với n=10, 0.002 giây với n=20 | Kết quả `[(10, 10.0), (20, 20.0)]` ms; mỗi kích thước chỉ tạo dữ liệu một lần | Đạt: đúng hai kết quả trên; `make_input` chỉ được gọi với `[10, 20]` |

Ngoài năm tình huống bắt buộc, bộ test còn kiểm tra kịch bản bốn kích thước của đề và việc dùng đồng hồ mặc định. Lệnh `pytest -q` chạy thành công **7 test**.

## 8. Kết luận

Hàm `measure` đã được sửa đúng ba điểm: tạo dữ liệu một lần ngoài vùng bấm giờ, chọn thời gian nhỏ nhất, và đổi giây sang mili giây. Không thay đổi `SimClock`, `load_catalog`, `scan_catalog`, `table` hoặc đoạn chạy thử.

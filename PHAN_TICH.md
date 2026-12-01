# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | `choice` (`str`: `"1"` theo thứ tự bảng, `"2"` xếp hạng doanh số giảm dần) | In danh sách nhân viên có STT (`<stt>. <mã> \| <họ tên> \| <doanh số> triệu`). Chọn `2`: xếp giảm dần, bằng nhau giữ nguyên thứ tự gốc (**Bẫy 1**: `NV02` đứng trước `NV04`). | **Bẫy 3 (bảng rỗng):** in `Chưa có nhân viên nào.` (không hỏi menu phụ). **Bẫy 4 (chọn sai ở menu phụ):** in `Lựa chọn không hợp lệ.` |
| 2 (2 thao tác) | `choice` (`str`: `"1"` cộng doanh số, `"2"` xóa nhân viên); `code` (`str`); `amount_text` (`str`, khi chọn `"1"`) | Chọn `1`: in `Đã cập nhật: <mã> \| <họ tên> \| <doanh số mới> triệu`. Chọn `2`: in `Đã xóa <mã> - <họ tên>. Còn <k> nhân viên.` | **Bẫy 2:** sai/không tồn tại mã in `Lỗi: Không có nhân viên <MÃ>`; doanh số `0`, âm, thập phân, chữ in `Lỗi: Doanh số phải là số nguyên dương`; bảng giữ nguyên. **Bẫy 4:** chọn sai menu phụ in `Lựa chọn không hợp lệ.` |
| 3 (Cao nhất, thấp nhất) | Không cần nhập thêm (dùng bảng `staff: list`) | In 2 dòng: `Cao nhất: ...` và `Thấp nhất: ...`. **Bẫy 1 (bằng nhau):** lấy người đứng trước trong bảng gốc. | **Bẫy 3 (bảng rỗng):** in `Chưa có nhân viên nào.` |
| 4 (2 thống kê) | `choice` (`str`: `"1"` đếm KPI, `"2"` trung bình); `threshold_text` (`str`, khi chọn `"1"`) | Chọn `1`: in `Đạt KPI <ngưỡng> triệu: <đạt>/<tổng> nhân viên.` (tính cả bằng ngưỡng). Chọn `2`: in `Doanh số trung bình: <số với dấu phẩy, 1 chữ số thập phân> triệu.` | **Bẫy 2:** ngưỡng KPI sai in `Lỗi: Ngưỡng KPI phải là số nguyên dương`. **Bẫy 3 (bảng rỗng):** in `Chưa có nhân viên nào.` (không chia cho 0). **Bẫy 4:** chọn sai menu phụ in `Lựa chọn không hợp lệ.` |
| Menu chính, menu phụ | Menu chính: `choice` (`str`: `"1"`–`"5"`). Menu phụ: `choice` (`str`: `"1"`–`"2"`) | Gọi đúng chức năng 1–4; chọn `"5"` in `Đã chốt bảng doanh số. Tạm biệt!` và thoát vòng lặp. | **Bẫy 4:** menu chính nhập sai (`7`, `6`, chữ, rỗng) in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại; menu phụ nhập sai in `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

```text
Khởi tạo staff = make_staff()
Lặp vô hạn:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    Nếu choice == "1":
        Nếu staff rỗng -> in "Chưa có nhân viên nào."
        Ngược lại -> hỏi menu phụ (1: giữ thứ tự gốc, 2: ranking(staff)), in từng dòng hoặc báo "Lựa chọn không hợp lệ."
    Ngược lại nếu choice == "2":
        Hỏi menu phụ (1: cộng doanh số, 2: xóa nhân viên):
            Nếu 1 -> nhập code, amount_text -> thử add_sales(...) -> in kết quả hoặc "Lỗi: <thông báo>"
            Nếu 2 -> nhập code -> thử remove_staff(...) -> in kết quả hoặc "Lỗi: <thông báo>"
            Khác -> in "Lựa chọn không hợp lệ."
    Ngược lại nếu choice == "3":
        Gọi best, worst = best_and_worst(staff)
        Nếu best là None -> in "Chưa có nhân viên nào."
        Ngược lại -> in "Cao nhất: ..." và "Thấp nhất: ..."
    Ngược lại nếu choice == "4":
        Nếu staff rỗng -> in "Chưa có nhân viên nào."
        Ngược lại -> hỏi menu phụ (1: count_kpi, 2: average_sales), in kết quả / "Lỗi: ..." hoặc "Lựa chọn không hợp lệ."
    Ngược lại nếu choice == "5":
        In "Đã chốt bảng doanh số. Tạm biệt!" và thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Xếp hạng: sort() hay sorted()

| Tiêu chí | `staff.sort(...)` | `sorted(staff, ...)` |
|---|---|---|
| Thứ tự bảng gốc `staff` | Làm thay đổi trực tiếp thứ tự các phần tử trong `staff`, vi phạm yêu cầu giữ nguyên bảng chấm công gốc. | Giữ nguyên hoàn toàn thứ tự của `staff` ban đầu. |
| Bộ nhớ phụ | `O(n)` trong Timsort (nhưng sửa tại chỗ trên list gốc). | `O(n)` vì tạo ra một list mới chứa `n` tham chiếu đã sắp xếp. |
| Độ ổn định khi bằng nhau | Ổn định (Timsort), giữ thứ tự trước sau tại thời điểm gọi. | Ổn định (Timsort), giữ đúng thứ tự trong bảng gốc khi doanh số bằng nhau. |

**Lựa chọn:** Chọn `sorted(staff, key=lambda member: member[2], reverse=True)` vì cần giữ nguyên thứ tự gốc của `staff` dùng để chấm công, đồng thời Timsort đảm bảo tính ổn định nên các nhân viên bằng doanh số vẫn giữ đúng thứ tự đứng trước sau như trong bảng gốc.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | `O(n)` | `O(1)` |
| Sắp xếp rồi lấy đầu, cuối | `O(n log n)` | `O(n)` (với `sorted` hoặc vùng đệm Timsort) |

- Khi dữ liệu chuỗi cửa hàng có hàng trăm nghìn nhân viên (`n = 200.000`), cách duyệt một lượt chỉ giữ hai biến `best` và `worst` nên chạy tuyến tính `O(n)` và chỉ tốn `O(1)` bộ nhớ phụ, đồng thời dùng phép so sánh chặt (`>`, `<`) đảm bảo khi bằng nhau luôn giữ người đứng trước. Cách sắp xếp rồi lấy đầu/cuối chậm hơn (`O(n log n)`) và tốn thêm bộ nhớ không cần thiết.

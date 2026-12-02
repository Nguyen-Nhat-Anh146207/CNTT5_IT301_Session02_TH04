# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | `sub: str` (`"1"` theo thứ tự bảng, `"2"` xếp hạng giảm dần) | Danh sách có STT (`1. NV03 \| Lê Phong \| 150 triệu`); bằng nhau giữ thứ tự bảng | Bảng rỗng: `Chưa có nhân viên nào.` |
| 2 (2 thao tác) | - `1`: `code: str`, `amount_text: str`<br>- `2`: `code: str` | - `1`: `Đã cập nhật: <thông tin>`<br>- `2`: `Đã xóa <MÃ> - <tên>. Còn <n> nhân viên.` | - Mã không có: `Lỗi: Không có nhân viên <MÃ>`<br>- Doanh số không phải nguyên dương (`0`, `-5`, `2.5`, `x`): `Lỗi: Doanh số phải là số nguyên dương`, bảng giữ nguyên |
| 3 (Cao/thấp nhất) | Không cần nhập thêm | `Cao nhất: ...` và `Thấp nhất: ...` (bằng nhau lấy người đứng trước) | Bảng rỗng: `Chưa có nhân viên nào.` |
| 4 (2 thống kê) | - `1`: `threshold_text: str`<br>- `2`: không cần nhập thêm | - `1`: `Đạt KPI <ngưỡng> triệu: <k>/<n> nhân viên.`<br>- `2`: `Doanh số trung bình: <x,y> triệu.` (dấu phẩy) | - Ngưỡng KPI sai: `Lỗi: Ngưỡng KPI phải là số nguyên dương`<br>- Bảng rỗng: `Chưa có nhân viên nào.` (không chia cho `0`) |
| Menu chính, menu phụ | `choice: str` | Điều hướng chức năng; `"5"` in `Đã chốt bảng doanh số. Tạm biệt!` và thoát | - Menu phụ sai: `Lựa chọn không hợp lệ.`<br>- Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
KHỞI TẠO staff = make_staff()
LẶP VÔ HẠN:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    NẾU choice == "1":
        Nếu staff rỗng -> in "Chưa có nhân viên nào."
        Ngược lại in menu phụ (1 theo bảng, 2 xếp hạng) -> in danh sách
    NGƯỢC LẠI NẾU choice == "2":
        In menu phụ (1 cộng doanh số, 2 xóa nhân viên)
        Gọi add_sales(...) hoặc remove_staff(...) trong try/except ValueError
    NGƯỢC LẠI NẾU choice == "3":
        Gọi best_and_worst(staff) -> nếu None in "Chưa có nhân viên nào.", ngược lại in Cao nhất / Thấp nhất
    NGƯỢC LẠI NẾU choice == "4":
        Nếu staff rỗng -> in "Chưa có nhân viên nào."
        Ngược lại in menu phụ (1 đếm KPI, 2 trung bình) -> tính và in kết quả (hoặc báo lỗi KPI)
    NGƯỢC LẠI NẾU choice == "5":
        In "Đã chốt bảng doanh số. Tạm biệt!" và thoát vòng lặp
    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Xếp hạng: sort() hay sorted()

- **`staff.sort(...)`:** Sắp xếp trực tiếp tại chỗ (in-place), tốn ít bộ nhớ phụ hơn (Timsort tối đa $O(n)$ tạm), nhưng **làm thay đổi thứ tự của bảng `staff` gốc** dùng để chấm công, vi phạm yêu cầu nghiệp vụ.
- **`sorted(staff, ...)`:** Tạo một **list mới** chứa kết quả xếp hạng, tốn bộ nhớ phụ **$O(n)$**, nhưng **giữ nguyên hoàn toàn thứ tự của `staff` gốc** và vẫn giữ ổn định thứ tự người đứng trước khi doanh số bằng nhau (Timsort là thuật toán ổn định).
- **Lựa chọn:** Chọn **`sorted(staff, key=lambda person: person[2], reverse=True)`** vì bảo toàn được bảng gốc và đảm bảo thứ tự ổn định khi bằng nhau.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | $O(n)$ | $O(1)$ |
| Sắp xếp rồi lấy đầu, cuối | $O(n \log n)$ | $O(n)$ (nếu dùng `sorted` để không đổi bảng gốc) |

- **Nhận xét:** Với chuỗi cửa hàng có hàng trăm nghìn nhân viên, cách duyệt một lượt `best_and_worst` nhanh hơn hẳn ($O(n)$ so với $O(n \log n)$), chỉ dùng hai biến `best` và `worst` ($O(1)$ bộ nhớ phụ) và không làm thay đổi thứ tự bảng gốc.

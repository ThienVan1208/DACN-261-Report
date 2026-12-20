# Kế hoạch định dạng xuống dòng cho Bảng 10 (Đặc tả 12 Use-case)

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Chuyển định dạng Bảng 10 (`tab:usecase_specs` - Đặc tả kịch bản cho 12 Use-case của hệ thống) từ dạng viết liền một khối sang dạng xuống dòng tách bước rõ ràng, dễ đọc trên khổ giấy A4, theo tổ hợp phương án người dùng (Nguyễn Thiên Văn) đã xác nhận (`1C + 2A`).
- **Phạm vi:** Áp dụng thống nhất cho toàn bộ 12 hàng (UC01 đến UC12) trong Bảng 10, giữ nguyên 100% nội dung kỹ thuật của các Use-case (bao gồm cả các UC liên quan Multiplayer để đảm bảo đồng bộ hình thức toàn bảng, không sửa đổi ý nghĩa hay chi tiết kỹ thuật phần của Trần Nhật Đăng).

## 2. Danh sách tệp sẽ thay đổi
1. `main.tex` (dòng 133--136): Khai báo thêm danh sách đánh số gọn `tabenumerate` dùng trong ô bảng, đồng bộ cấu hình với `tabitemize` hiện có.
2. `Content/Lược đồ hệ thống/main.tex` (dòng 17--181): Áp dụng định dạng xuống dòng cho cả 3 cột nội dung của Bảng 10:
   - Cột **Tác nhân và tiền điều kiện**: Tách thành 2 dòng tường minh (`\textbf{Tác nhân:}` và `\textbf{Tiền điều kiện:}`).
   - Cột **Luồng sự kiện chính**: Thay chuỗi `(1) ...; (2) ...` bằng môi trường `tabenumerate` đánh số treo lề (`1.`, `2.`, `3.`...) cho 10 Use-case có trình tự tuần tự, và dùng `tabitemize` cho 2 Use-case mang tính rẽ nhánh lựa chọn độc lập (`UC05`, `UC11`, theo phản biện của giảng viên Khoa học máy tính) để tránh gây nhầm lẫn thành bước nối tiếp; chuẩn hóa dấu chấm cuối mỗi mục.
   - Cột **Luồng ngoại lệ và ràng buộc**: Dùng `tabitemize` tách gạch đầu dòng cho các hàng có từ 2 ý độc lập trở lên (UC02, UC03, UC04, UC05, UC06, UC07, UC09, UC11, UC12); giữ nguyên dạng đoạn đơn cho các hàng chỉ có 1 ý duy nhất (UC01, UC08, UC10).

## 3. Lý do kỹ thuật và báo cáo
- Các bước trong luồng sự kiện chính dài nhiều dòng, khi viết liền bằng `(1) ...; (2) ...` rất khó theo dõi trình tự thao tác khi đọc in ấn hoặc PDF.
- Sử dụng `tabenumerate` (treo lề) kết hợp `tabitemize` đã có sẵn trong `main.tex` giúp đồng bộ hoàn toàn phong cách bảng biểu toàn báo cáo và tránh khoảng trắng thừa đầu/cuối ô bảng trong `longtable`.

## 4. Kiểm tra tác động và kiểm chứng sau khi sửa
- Không thay đổi cấu trúc mục lục, nhãn tham chiếu (`tab:usecase_specs`), số liệu hay nội dung kỹ thuật phần Multiplayer / View Layer của Trần Nhật Đăng.
- Sau khi sửa, chạy biên dịch XeLaTeX (`main.tex` -> `main.pdf`), kiểm tra log không phát sinh lỗi biên dịch hoặc tràn lề mới, đồng thời chuyển các trang chứa Bảng 10 sang ảnh PNG để kiểm tra trực quan bố cục bảng, căn lề và ngắt trang của `longtable`.

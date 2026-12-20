# Kế hoạch bỏ cột Tác nhân và tiền điều kiện trong Bảng 10

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Lược bỏ cột `Tác nhân và tiền điều kiện` khỏi Bảng 10 (`tab:usecase_specs` - Đặc tả kịch bản cho 12 Use-case của hệ thống) theo yêu cầu trực tiếp của người dùng (Nguyễn Thiên Văn), giữ lại 3 cột cốt lõi (`Use-case`, `Luồng sự kiện chính`, `Luồng ngoại lệ và ràng buộc`) và phân bổ lại độ rộng cột cho gọn mắt, hết cảnh báo `Overfull \hbox` và rút ngắn số trang của bảng.
- **Phạm vi:** Chỉ chỉnh sửa Bảng 10 tại `Content/Lược đồ hệ thống/main.tex` (dòng 17--254). Giữ nguyên toàn bộ câu chữ của 3 cột còn lại (không can thiệp nội dung kỹ thuật phần Multiplayer / View Layer của Trần Nhật Đăng).

## 2. Danh sách tệp sẽ thay đổi
1. `Content/Lược đồ hệ thống/main.tex` (dòng 17--254):
   - Đổi cấu trúc cột từ `{|L{2.5cm}|L{2.4cm}|L{5.3cm}|L{4.7cm}|}` (4 cột, tổng nội dung `14.9cm`, từng bị tràn `4.47pt`) sang `{|L{3.0cm}|L{6.6cm}|L{5.5cm}|}` (3 cột, tổng nội dung `15.1cm` + `6\tabcolsep` + `4\arrayrulewidth` vừa khít chiều rộng văn bản `16.5cm`).
   - Gỡ tiêu đề và ô dữ liệu của cột `Tác nhân và tiền điều kiện` ở cả `firsthead`, `head` và 12 hàng (`UC01` đến `UC12`).

## 3. Lý do kỹ thuật và báo cáo
- Thông tin tác nhân tham gia từng Use-case và quan hệ `<<include>>` / `<<extend>>` đã được thể hiện trực quan ở Hình 8 (`fig:usecase_overview`) ngay phía trên Bảng 10.
- Bỏ cột `Tác nhân và tiền điều kiện` giúp mở rộng chiều ngang cho cột `Luồng sự kiện chính` (`5.3cm` -> `6.6cm`) và `Luồng ngoại lệ và ràng buộc` (`4.7cm` -> `5.5cm`), giảm ngắt dòng vụn và rút gọn chiều dài bảng trên khổ giấy A4.

## 4. Kiểm tra tác động và kiểm chứng sau khi sửa
- Không ảnh hưởng đoạn văn dẫn nhập (đoạn dẫn đã nêu rõ Hình 8 trình bày tác nhân và Bảng 10 trình bày kịch bản chi tiết), không thay đổi nhãn tham chiếu `tab:usecase_specs`.
- Sau khi sửa, chạy 2 lượt `xelatex -no-pdf` để đồng bộ số trang mục lục / `LastPage`, xuất `main.pdf` bằng `xdvipdfmx`, kiểm tra log không còn `Overfull \hbox` tại Bảng 10 và soi ảnh PNG từng trang chứa Bảng 10.

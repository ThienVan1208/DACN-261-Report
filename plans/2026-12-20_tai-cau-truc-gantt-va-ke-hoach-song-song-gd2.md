# Kế hoạch tái cấu trúc biểu đồ Gantt và lộ trình song song 2 luồng cho giai đoạn 2 (DATN)

- **Ngày lập kế hoạch:** 2026-12-20
- **Người yêu cầu:** Nguyễn Thiên Văn
- **Trạng thái:** Đã được người dùng duyệt và hoàn tất thực thi, hậu kiểm đầy đủ.

---

## 1. Mục tiêu và phạm vi chỉnh sửa

1. **Loại bỏ phần sửa luật chơi thừa và chuẩn hóa Mục 7.3 thành đúng 5 hạn chế:**
   - Sửa đoạn mở đầu Mục 7.3 (hiện đang thiếu dấu chấm kết câu ở dòng 179), đổi *"sáu hạn chế chính"* thành *"năm hạn chế chính"*, xóa hẳn khối comment `%` cũ về luật hòa lặp thế cờ 3 lần và cân bằng AP (dòng 204--208) do bộ luật 6x6 đã chốt hoàn chỉnh từ Giai đoạn 1.
   - Biên tập lại 5 mục hạn chế theo câu ngắn rõ chủ ngữ, bổ sung đầy đủ các hạng mục nợ thực nghiệm đã hứa ở Chương 6 (đối chứng mạng chính sách tự ra nước đi độc lập với Minimax độ sâu 4, kiểm thử nhiều phòng đồng thời kèm rớt gói 5%--10%, khử bóng đổ đối xứng từ trên xuống và khảo sát định lượng độ giống khuôn mặt).
2. **Vẽ lại biểu đồ Gantt Giai đoạn 2 (`chart_roadmap_gantt`) theo cấu trúc 6 phần chia rõ 2 luồng song song:**
   - Thay cấu trúc 7 phần x 3 tuần nối đuôi bậc thang (gây trống lịch 4 tuần đầu ở mảng AI/SC và 3 tuần 10--12 ở mảng Mạng/Hiển thị) bằng biểu đồ Gantt 6 phần có cột `Phân luồng` tách bạch:
     - **Luồng 1 (Mạng và hiển thị -- 12 tuần liên tục, T1--T12):** Phần 1 (`Tuần 1--4`), Phần 2 (`Tuần 5--8`), Phần 3 (`Tuần 9--12`).
     - **Luồng 2 (AI và Smart Customization -- 12 tuần liên tục, T1--T12):** Phần 4 (`Tuần 1--5`, 5 tuần), Phần 5 (`Tuần 6--12`, 7 tuần).
     - **Hợp lực toàn nhóm (T13--T15):** Phần 6 (`Tuần 13--15`, 3 tuần).
3. **Viết lại bảng kế hoạch chi tiết 15 tuần (`tab:stage2_plan`) ở Mục 7.4:**
   - Mỗi tuần từ `Tuần 1` đến `Tuần 12` trình bày song hành 2 đầu việc của `[Luồng 1 -- Phần X]` và `[Luồng 2 -- Phần Y]`; `Tuần 13` đến `Tuần 15` trình bày đầu việc `[Hợp lực -- Phần 6]`.
   - Đảo lại đúng thứ tự kỹ thuật: chốt gói độ khó AI ở cuối Tuần 5 (trước khi ghép giao diện ở Tuần 9); chốt chuẩn gói dữ liệu ngoại hình 3D ở Tuần 6 (trước khi mở kho lưu trữ đám mây ở Tuần 7); hoàn tất kết nối dịch vụ GPU với kho đám mây ở Tuần 9 (trước khi ghép hiển thị vào phòng đấu trực tuyến ở Tuần 11); đưa khâu tối ưu đồ họa tổng thể và đo nghiệm thu 60 FPS xuống Tuần 12 (sau khi đã tích hợp đủ mô hình kỳ thủ đại diện 3D và hiệu ứng Surge).
   - Chốt kênh phát hành công khai cho Windows trên `itch.io` theo lựa chọn đã xác nhận của người dùng (bỏ cam kết cứng phải qua kiểm duyệt `Steam Demo`).
4. **Phạm vi an toàn:**
   - Chỉ tác động lên Mục 7.3 và Mục 7.4 của [Content/Tiến độ và kế hoạch/main.tex](file:///E:/School/4thYear/Semester%201/DACN/Report/Content/Ti%E1%BA%BFn%20%C4%91%E1%BB%99%20v%C3%A0%20k%E1%BA%BF%20ho%E1%BA%A1ch/main.tex) (giữ nguyên Mục 7.1 và Mục 7.2), sơ đồ `chart_roadmap_gantt` và tab `gantt_stage2` trong tệp gộp Draw.io.
   - Tuyệt đối không chỉnh sửa `Content/Multiplayer/main.tex`, `Content/View Layer/main.tex`, `Content/Core và AI/main.tex`, `Content/Thực nghiệm và đánh giá/main.tex` hay bất kỳ sơ đồ kiến trúc nào khác (`01` đến `11b`).

---

## 2. Danh sách các tệp và mục cụ thể sẽ thay đổi

| STT | Tệp đích | Vị trí và nội dung thay đổi dự kiến |
| :---: | :--- | :--- |
| 1 | `Diagrams/drawio/chart_roadmap_gantt.drawio` | Cập nhật toàn bộ bố cục sang biểu đồ Gantt 6 phần có cột `Phân luồng` bên trái (`Luồng 1`, `Luồng 2`, `Hợp lực toàn nhóm`) và chú thích cơ chế song song ở chân biểu đồ. |
| 2 | `Diagrams/drawio/ConvergenceChess_All_Diagrams.drawio` + Google Drive (`18V4LbjHrrtQ45j0OelKueFXmrkUPrJsk`) | Tải bản mới nhất từ Google Drive về trước, chỉ cập nhật riêng phần tử `<diagram id="gantt_stage2" ...>` cho đồng bộ với `chart_roadmap_gantt.drawio` (giữ nguyên tuyệt đối 9 tab sơ đồ còn lại), sau đó đẩy cập nhật tại chỗ lên Google Drive bằng `gdrive mutate update`. |
| 3 | `Diagrams/images/chart_roadmap_gantt.png` | Xuất lại ảnh PNG độ phân giải 300 DPI đồng bộ từ bố cục biểu đồ Gantt mới. |
| 4 | `Content/Tiến độ và kế hoạch/main.tex` | Cập nhật Mục 7.3 (dòng 174--221: sửa dấu câu dòng 179, chuẩn hóa 5 hạn chế) và Mục 7.4 (dòng 223--360: cập nhật lời dẫn 6 phần 2 luồng song song và bảng `tab:stage2_plan` 15 tuần; dùng môi trường `tabitemize` sẵn có của `main.tex` để căn dòng gọn đẹp trong ô bảng). |
| 5 | `main.pdf` | Biên dịch lại toàn văn báo cáo bằng `xelatex` hai lượt để cập nhật Hình 33, Bảng 17, danh mục hình/bảng và số trang. |

---

## 3. Nội dung thay đổi dự kiến và kết quả phản biện từ subagent giảng viên Khoa học máy tính

### 3.1. Các điểm phản biện từ subagent giảng viên Khoa học máy tính đã được khắc phục

1. **Khắc phục lỗi nhảy số phần đan xen khó theo dõi:** Gom cố định `Phần 1 -> Phần 2 -> Phần 3` cho Luồng 1 và `Phần 4 -> Phần 5` cho Luồng 2, kèm cột `Phân luồng` trên biểu đồ Gantt và tiền tố `[Luồng 1 -- Phần X]` / `[Luồng 2 -- Phần Y]` trong từng dòng tuần của Bảng 17.
2. **Khắc phục lỗ hổng lý thuyết tìm kiếm Alpha-Beta (Tuần 1 & Tuần 3):** Nêu rõ việc kết hợp sắp xếp thứ tự ưu tiên nước đi với cơ chế giảm độ sâu có ngưỡng bảo vệ an toàn, đồng thời đánh giá đối đầu cả ở cùng độ sâu cố định lẫn trong cùng giới hạn thời gian suy nghĩ mỗi nước.
3. **Khắc phục mệnh đề vật lý mạng TCP/WebSockets khi rớt gói 5%--10% (Tuần 4):** Thay cam kết tuyệt đối mọi gói tin `< 150 ms` bằng chỉ tiêu kỹ thuật chuẩn xác trên nền TCP: độ trễ phản hồi nước đi trung vị dưới 150 ms và bảo đảm không mất đồng bộ trạng thái bàn cờ khi rớt gói 5%--10%.
4. **Cân bằng tải giữa các tuần (tránh tuần quá tải, tránh tuần chỉ chờ chạy script):**
   - Tách riêng khâu lưu giữ và khôi phục phiên đấu khi máy chủ khởi động lại sang trọn Tuần 2; chuyển các tùy chọn đấu lại, cầu hòa, đổi phe sang Tuần 3; gộp kiểm thử chịu tải và rớt gói vào Tuần 4.
   - Rút gọn Phần 4 (AI) từ 6 tuần xuống 5 tuần thực chất (`Tuần 1--5`), nhường `Tuần 6--12` (7 tuần) cho Phần 5 (Smart Customization) để chốt chuẩn gói ngoại hình ở Tuần 6 (trước khi dựng kho lưu trữ đám mây ở Tuần 7) và nối xong dịch vụ GPU với đám mây ở Tuần 9 (trước khi ghép hiển thị vào phòng đấu ở Tuần 11).
5. **Làm rõ vai trò mô hình 3D, điều kiện đo 60 FPS và quyền riêng tư ảnh chân dung:**
   - Ghi rõ mô hình nhân vật 3D hiển thị dưới vai trò *mô hình kỳ thủ đại diện 3D của hai bên trong phòng đấu trực tuyến* (tách biệt với 6 mẫu quân cờ Trung cổ trên bàn cờ 6x6).
   - Ghi rõ chỉ tiêu `>= 60` khung hình/giây ở 1080p trên cấu hình phổ thông tham chiếu được đo tại *mức thiết lập đồ họa tiêu chuẩn*.
   - Ghi rõ dịch vụ GPU đóng gói trọn vẹn cả hai nhánh (suy luận hình thái Student ONNX kết hợp chiếu kết cấu, khử bóng và tạo bản đồ pháp tuyến UV), tự xóa ảnh chân dung gốc sau khi trích xuất và khảo sát độ giống khuôn mặt ở Tuần 13 theo thang điểm đánh giá cảm nhận 5 mức.
6. **Chuẩn hóa văn phong báo cáo tiếng Việt:** Loại bỏ hoàn toàn các cụm dịch gượng hoặc khẩu ngữ lập trình (*chưa chịu lỗi*, *giới hạn tốc độ yêu cầu*, *nối nút mở*, *nối dữ liệu*, *giao diện lớp phủ*, *trước Minimax độ sâu 4*, *lưới 3D gốc của Teacher*, *giải quyết triệt để*).

### 3.2. Cấu trúc 6 phần trên biểu đồ Gantt mới (`chart_roadmap_gantt`)

| Phân luồng | Phần công việc | Mốc tuần | Thời lượng |
| :--- | :--- | :---: | :---: |
| **Luồng 1: Mạng và hiển thị** | Phần 1: Hạ tầng máy chủ thường trực và kiểm thử tải | Tuần 1 -- 4 | 4 tuần |
| **Luồng 1: Mạng và hiển thị** | Phần 2: Dữ liệu đám mây Supabase và tính năng xã hội | Tuần 5 -- 8 | 4 tuần |
| **Luồng 1: Mạng và hiển thị** | Phần 3: Giao diện phụ trợ, tân thủ và tối ưu đồ họa | Tuần 9 -- 12 | 4 tuần |
| **Luồng 2: AI và Smart Customization** | Phần 4: Nâng cấp Hybrid Bot và mở rộng thực nghiệm AI | Tuần 1 -- 5 | 5 tuần |
| **Luồng 2: AI và Smart Customization** | Phần 5: Hoàn thiện và đóng gói Smart Customization | Tuần 6 -- 12 | 7 tuần |
| **Hợp lực toàn nhóm** | Phần 6: Thử nghiệm cộng đồng, hoàn thiện và phát hành | Tuần 13 -- 15 | 3 tuần |

### 3.3. Nội dung chi tiết dự kiến đưa vào Mục 7.3 và Mục 7.4

Toàn bộ văn bản Mục 7.3 (5 hạn chế) và bảng 15 tuần Mục 7.4 (`tab:stage2_plan`) giữ đúng nội dung đã được người dùng xem xét và chốt trên bản đối chiếu (phát hành công khai trên `itch.io` ở Tuần 15, định dạng LaTeX chuẩn dấu `--`, số liệu toán học `$...$`, ngắt dòng gọn theo quy chuẩn của tệp `Content/Tiến độ và kế hoạch/main.tex`).

---

## 4. Kiểm tra tác động sang các phần khác và cách kiểm chứng sau khi sửa

1. **Kiểm tra tham chiếu chéo toàn báo cáo:**
   - Giữ nguyên nhãn `\label{fig:roadmap_gantt}` và `\label{tab:stage2_plan}` để không ảnh hưởng bất kỳ tham chiếu nào.
   - Đã quét toàn bộ các tệp `.tex` trong `Content/*/*.tex`: ngoài Chương 7 không có chương nào tham chiếu tới cụm `Steam Demo`, `7 phần công việc` hay cấu trúc tuần cũ của Giai đoạn 2.
2. **Quy trình kiểm chứng sau khi được duyệt thực thi:**
   - Kiểm tra cú pháp XML hợp lệ cho `Diagrams/drawio/chart_roadmap_gantt.drawio` và `Diagrams/drawio/ConvergenceChess_All_Diagrams.drawio` (xác nhận 9 tab sơ đồ khác không thay đổi một dòng nào).
   - Xác nhận đồng bộ Google Drive (`18V4LbjHrrtQ45j0OelKueFXmrkUPrJsk`) thành công theo đúng chiều tải về trước -- gộp tab `gantt_stage2` -- cập nhật tại chỗ.
   - Đọc kiểm tra trực quan tệp ảnh `Diagrams/images/chart_roadmap_gantt.png` để xác nhận không tràn chữ, không vỡ viền.
   - Biên dịch `xelatex -interaction=nonstopmode main.tex` hai lượt tại thư mục gốc `Report`, kiểm tra nhật ký biên dịch (`main.log`) bảo đảm mã thoát bằng `0`, không lỗi LaTeX, không mất hình và bảng `tab:stage2_plan` ngắt trang sạch sẽ.
   - Đọc lại trực tiếp `Content/Tiến độ và kế hoạch/main.tex` trên đĩa (`read_file` / `git diff`) để đối chiếu hậu kiểm 100% với kế hoạch đã duyệt.

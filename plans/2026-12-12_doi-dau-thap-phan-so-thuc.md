# Kế hoạch thống nhất dấu thập phân trong nguồn báo cáo

- **Ngày lập:** 2026-12-12
- **Trạng thái:** Đã được người dùng duyệt và thực hiện; biên dịch thử cùng kiểm tra văn bản PDF thành công.

## 1. Mục tiêu và phạm vi

- Đổi dấu phân cách thập phân từ dấu phẩy sang dấu chấm trong các nội dung LaTeX của báo cáo, theo yêu cầu áp dụng trên toàn bộ nguồn báo cáo.
- Đây là yêu cầu định dạng chung, áp dụng cả các đoạn thuộc phạm vi của Nhật Đăng; chỉ đổi ký hiệu thập phân, không sửa câu chữ, số liệu, đơn vị hay kết luận trong phần của thành viên còn lại.
- Chỉ sửa nguồn `.tex`. Theo xác nhận của người dùng, không cập nhật ảnh, biểu đồ, sơ đồ Draw.io, tệp PDF hay các bản xem trước tương ứng trong đợt này.
- Không tìm thấy workspace mã nguồn Unity hoặc tệp quy tắc/bộ nhớ của workspace đó trong thư mục dự án đã kiểm tra. Việc đối chiếu thuật ngữ dựa trên `GEMINI.md` và các chương báo cáo hiện có.

## 2. Danh sách tệp dự kiến thay đổi

1. `Content/Core và AI/main.tex`
2. `Content/Multiplayer/main.tex`
3. `Content/Nghiên cứu tổng quan/main.tex`
4. `Content/Thực nghiệm và đánh giá/main.tex`
5. `Content/Tiến độ và kế hoạch/main.tex`

## 3. Nội dung thay đổi dự kiến và lý do

- Thay dấu phẩy thập phân bằng dấu chấm, ví dụ `75{,}80` thành `75.80`, `9,00\%` thành `9.00\%`, và `0{,}583` thành `0.583`.
- Giữ nguyên giá trị số, số chữ số thập phân, đơn vị và ngữ cảnh trình bày.
- Không thay dấu phẩy trong số hàng nghìn như `5{,}000`, `10{,}000`, `1{,}297`; cũng không thay dấu phẩy trong cặp tọa độ như `(3,0)` và `(3,5)`.
- Các biểu đồ và sơ đồ đang chứa dấu phẩy thập phân sẽ tạm thời giữ nguyên vì người dùng chưa yêu cầu cập nhật hình ảnh.

## 4. Kiểm tra tác động và xác minh

- Rà soát các số thập phân trong cả năm tệp để chỉ thay dấu phân cách, không làm thay đổi giá trị hoặc ý nghĩa.
- Quét lại nguồn `.tex`, phân biệt số thập phân với số hàng nghìn và cặp tọa độ; xác nhận các trường hợp ngoài phạm vi vẫn nguyên trạng.
- Biên dịch thử báo cáo vào thư mục tạm, không ghi đè `main.pdf`.
- Kiểm tra trạng thái Git để xác nhận không sửa ảnh, sơ đồ, PDF hoặc các tệp ngoài danh sách.

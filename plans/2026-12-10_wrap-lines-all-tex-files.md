# Kế hoạch định dạng ngắt dòng cho toàn bộ các tệp `.tex` trong `Content/`

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Áp dụng cùng quy tắc ngắt dòng tự nhiên (hard-wrap tối đa **96 ký tự/dòng**) như đã làm với `Content/Nghiên cứu tổng quan/main.tex` cho toàn bộ các tệp nội dung `.tex` còn lại trong thư mục `Content/`, giúp dễ đọc và chỉnh sửa trực tiếp trong IDE mà không cần cuộn ngang.
- **Tính chất thay đổi:** Chỉ thay đổi ngắt dòng (whitespace/newline) trong mã nguồn LaTeX; **tuyệt đối không thay đổi** bất kỳ từ ngữ, nội dung, số liệu, trích dẫn, công thức toán hay cấu trúc đoạn văn nào. Kết quả biên dịch PDF giữ nguyên 100%.
- **Lưu ý phạm vi phụ trách (Nhật Đăng / Thiên Văn):**
  - Tệp `Content/Core và AI/main.tex` (và các mục AI/SC trong `Content/Thực nghiệm và đánh giá/main.tex`, `Content/Lược đồ hệ thống/main.tex`) thuộc phạm vi phụ trách của Thiên Văn.
  - Do đây là thao tác **định dạng ngắt dòng thuần túy trên toàn bộ tệp `.tex` theo yêu cầu trực tiếp của người dùng** (không chỉnh sửa nội dung), kế hoạch đề xuất áp dụng cho cả **9 tệp** dưới đây. Nếu bạn muốn giữ nguyên không đụng `Content/Core và AI/main.tex`, vui lòng báo khi duyệt.
- **Loại trừ:** Không đụng vào tệp `main.tex` ở thư mục gốc (cấu hình preamble, chỉ có 1 dòng > 96 ký tự) và các tệp mẫu trong `.agents/skills/`.

## 2. Danh sách tệp sẽ thay đổi (9 tệp trong `Content/`)
1. `Content/Giới thiệu/main.tex` (143 dòng, 46 dòng > 96 ký tự)
2. `Content/Yêu cầu/main.tex` (91 dòng, 34 dòng > 96 ký tự)
3. `Content/Lược đồ hệ thống/main.tex` (144 dòng, 33 dòng > 96 ký tự)
4. `Content/Core và AI/main.tex` (200 dòng, 75 dòng > 96 ký tự — *phạm vi Thiên Văn, chỉ ngắt dòng thuần túy*)
5. `Content/Multiplayer/main.tex` (94 dòng, 38 dòng > 96 ký tự)
6. `Content/View Layer/main.tex` (40 dòng, 16 dòng > 96 ký tự)
7. `Content/Thực nghiệm và đánh giá/main.tex` (154 dòng, 45 dòng > 96 ký tự)
8. `Content/Tiến độ và kế hoạch/main.tex` (116 dòng, 39 dòng > 96 ký tự)
9. `Content/Tài liệu tham khảo/main.tex` (81 dòng, 25 dòng > 96 ký tự)

*(Tệp `Content/Nghiên cứu tổng quan/main.tex` đã hoàn tất ở bước trước.)*

## 3. Quy tắc định dạng áp dụng
1. **Đoạn văn xuôi và mục `\item` / `\bibitem`:**
   - Ngắt dòng tại khoảng trắng sao cho mỗi dòng tối đa **96 ký tự**, giữ nguyên dòng trống giữa các đoạn.
   - Thụt lề thẳng hàng các dòng nối tiếp của `\item` và `\bibitem`.
2. **Bảng biểu (`tabularx`, `tabular`, `longtable`):**
   - Với các hàng dài có ký tự phân tách `&` và kết thúc `\\`, tách từng cột sang dòng riêng có thụt lề và ngắt dòng gọn bên trong các ô dài.
3. **Bảo toàn cú pháp LaTeX:**
   - Không ngắt dòng các dòng chú thích bắt đầu bằng `%` (tránh làm mất dấu `%` ở dòng sau).
   - Không tách đôi các lệnh `\cite{...}`, `\ref{...}`, `\label{...}`, `\url{...}`, `\href{...}{...}`, `\includegraphics{...}`, công thức toán nội dòng `$...$` ngắn hoặc khối `\begin{equation}...\end{equation}`.
   - Giữ nguyên định dạng kết thúc dòng (CRLF/LF) và mã hóa UTF-8 gốc của từng tệp.

## 4. Kiểm tra tác động và cách kiểm chứng sau khi sửa
- **Kiểm tra tác động:** Không chỉnh sửa bất kỳ nội dung văn bản, cấu trúc chương mục, công thức hay tài liệu tham khảo nào; không đụng vào tệp cấu hình `main.tex` gốc hoặc `.agents/`.
- **Cách kiểm chứng tự động trên từng tệp (9/9 tệp):**
  1. Chuẩn hóa khoảng trắng trong từng đoạn văn của bản trước và bản sau chỉnh sửa để xác nhận **khớp 100% từng ký tự** (0 sai khác nội dung).
  2. Đối chiếu số lượng các token LaTeX quan trọng (`\hline`, `\\`, `\item`, `\bibitem`, `{`, `}`, `$`, `&`) trước và sau chỉnh sửa — phải bằng nhau tuyệt đối trên từng tệp.
  3. Báo cáo thống kê số dòng cũ/mới và các dòng đặc biệt còn > 96 ký tự (như đường dẫn ảnh, URL dài hoặc phương trình toán).

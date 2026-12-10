# Kế hoạch định dạng ngắt dòng cho `Content/Nghiên cứu tổng quan/main.tex`

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Ngắt dòng tự nhiên (hard-wrap) các đoạn văn bản dài theo chiều ngang trong tệp `Content/Nghiên cứu tổng quan/main.tex` về độ rộng khoảng **90–100 ký tự/dòng** để dễ đọc và chỉnh sửa trực tiếp trong IDE mà không cần cuộn ngang.
- **Tính chất thay đổi:** Chỉ thay đổi ngắt dòng (whitespace/newline) trong mã nguồn LaTeX; **tuyệt đối không thay đổi** bất kỳ từ ngữ, nội dung, số liệu, trích dẫn, công thức toán hay cấu trúc đoạn văn nào. Kết quả biên dịch PDF giữ nguyên 100%.
- **Lưu ý phạm vi phụ trách:** Tệp `Content/Nghiên cứu tổng quan/main.tex` là chương tổng quan chung của báo cáo, bao gồm:
  - Các mục chung (quy trình phát triển, công cụ quản lý, Game Engine, Blender) và phần giải pháp mạng trực tuyến (**Multiplayer** — phạm vi của Nhật Đăng).
  - Các mục cơ sở lý thuyết kiến trúc lõi, **AI** và **Smart Customization** (phạm vi của Thiên Văn).
  - Do đây là thao tác **định dạng ngắt dòng thuần túy trên toàn tệp theo yêu cầu trực tiếp của người dùng** và không chỉnh sửa bất kỳ nội dung nào thuộc phần của Thiên Văn, kế hoạch đề xuất áp dụng thống nhất trên toàn tệp (nếu người dùng muốn bỏ qua các mục AI/SC, vui lòng xác nhận khi duyệt).

## 2. Danh sách tệp sẽ thay đổi
- `Content/Nghiên cứu tổng quan/main.tex` (toàn bộ 378 dòng hiện tại sẽ được ngắt dòng gọn theo độ rộng 90–100 ký tự/dòng).

## 3. Nội dung thay đổi dự kiến và quy tắc định dạng
1. **Đoạn văn xuôi và mục `\item`:**
   - Ngắt dòng tại khoảng trắng giữa các từ sao cho mỗi dòng không vượt quá ~100 ký tự (trừ trường hợp một lệnh/đường dẫn dài không thể tách).
   - Giữ nguyên dòng trống giữa các đoạn để không làm thay đổi cấu trúc tách đoạn của LaTeX.
   - Giữ nguyên thụt lề tương ứng trong môi trường `\begin{itemize}` (thụt lề các dòng nối tiếp của cùng một `\item` cho thẳng hàng và dễ nhìn).
2. **Bảng biểu (`tabularx`) và ô chứa nhiều chữ:**
   - Giữ nguyên cấu trúc hàng và `\hline`.
   - Với các ô bảng có nội dung dài, ngắt dòng gọn gàng và thụt lề hợp lý theo từng cột/ô để dễ sửa từng ô trong IDE mà không làm thay đổi ký tự phân tách `&` và kết thúc hàng `\\`.
3. **Bảo toàn cú pháp LaTeX:**
   - Không ngắt dòng vào giữa tên lệnh (`\textbf{...}`, `\cite{...}`, `\ref{...}`, `\includegraphics{...}`) hoặc giữa công thức toán nội dòng (`$...$`).
   - Giữ nguyên các môi trường `\begin{figure}`, `\begin{center}`, `\begin{equation}`.

## 4. Kiểm tra tác động và cách kiểm chứng sau khi sửa
- **Kiểm tra tác động:** Không chỉnh sửa tệp nào khác ngoài `Content/Nghiên cứu tổng quan/main.tex`; không làm thay đổi bất kỳ nội dung học thuật hay thuật ngữ nào của cả Nhật Đăng và Thiên Văn.
- **Cách kiểm chứng:**
  1. Chạy kiểm tra đối chiếu chuỗi văn bản sau khi chuẩn hóa khoảng trắng (gộp các dòng đơn thành một khoảng trắng) giữa phiên bản trước và sau chỉnh sửa để chứng minh **0 sai khác về nội dung**.
  2. Kiểm tra độ dài dòng tối đa của các đoạn văn xuôi sau khi ngắt dòng.
  3. Kiểm tra lại cú pháp LaTeX (cân bằng ngoặc nhọn, môi trường, ký tự `&` và `\\` trong bảng).

# Kế hoạch chỉnh sửa: Làm mượt và tách mục nguyên tắc đồng bộ trong Mục 5.4.2

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Chỉnh mượt đoạn mới bổ sung ở dòng 44–47 của `Content/Multiplayer/main.tex` (giải thích lý do trò chơi theo lượt phải tránh xử lý lặp và lệch trạng thái), đồng thời tách phần xử lý phía máy khách thành một mục nguyên tắc riêng cho cân đối và rõ mạch lập luận.
- **Phạm vi phụ trách:** Thuộc hoàn toàn phân hệ **Multiplayer** do **Trần Nhật Đăng** chủ trì. Không đụng chạm bất kỳ nội dung nào thuộc phần của Nguyễn Thiên Văn (Core, AI, Smart Customization).

## 2. Tệp và vị trí thay đổi
- Tệp đích: `Content/Multiplayer/main.tex`
- Vị trí: Mục **5.4.2** (*Kiến trúc Dedicated Server giữ toàn quyền xử lý (ASP.NET Core trên Render)*), dòng **23–24** và dòng **38–51**.

## 3. Nội dung thay đổi dự kiến và lý do

### 3.1. Cập nhật số lượng nguyên tắc (dòng 23–24)
- Đổi `"bốn nguyên tắc thiết kế:"` thành `"năm nguyên tắc thiết kế:"` để khớp sau khi tách phần máy khách ra thành Nguyên tắc 5.

### 3.2. Tách và làm mượt Nguyên tắc 4 & Nguyên tắc 5 (dòng 38–51)
Đã rà soát qua subagent phản biện (`CS Lecturer Reviewer`) và khắc phục 3 điểm logic/văn phong:
1. Đặt rõ giả định nhân–quả (*nếu chỉ gửi sự kiện rời rạc...*) để không tự mâu thuẫn với việc đã có bản sao trạng thái đầy đủ; sắp xếp mạch lập luận một chiều.
2. Đổi từ ngữ gượng (*"Phát tán"* $\rightarrow$ *"Gửi đồng bộ"*, *"game"* $\rightarrow$ *"trò chơi"*, *"xử lí"* $\rightarrow$ *"xử lý"*, *"state sau"* $\rightarrow$ *"các lượt sau"*) và khép kín ý khi phát hiện thiếu gói lúc kết nối lại.
3. Ở Nguyên tắc 5, tách rõ lý do thiết kế (đặc thù theo lượt) khỏi minh chứng thực nghiệm (độ trễ đo được khoảng $76$ mili-giây ở Mục 6.2), đồng thời liên kết nhẹ với lõi logic dùng chung ở Nguyên tắc 1.

**Nội dung đề xuất thay thế cho dòng 38–50:**

```latex
    \item \textbf{Gửi đồng bộ chuỗi sự kiện kèm bản sao trạng thái đầy đủ:} Khác với trò chơi
        thời gian thực vốn liên tục cập nhật trạng thái mới theo từng khung hình, trò chơi theo
        lượt như \textit{Convergence Chess} chỉ cập nhật bàn cờ đúng một lần sau mỗi nước đi.
        Nếu chỉ gửi các sự kiện thay đổi rời rạc mà không có cơ chế đối chiếu, việc xử lý lặp
        hoặc lệch trạng thái ở một lượt sẽ kéo theo sai lệch sang toàn bộ các lượt sau và rất
        khó tự khôi phục. Vì vậy, sau mỗi nước đi hợp lệ, máy chủ tăng số thứ tự cập nhật và
        gửi đồng thời cả \textit{chuỗi sự kiện chi tiết} lẫn \textit{bản sao trạng thái đầy đủ
        của bàn cờ (state snapshot)} tới hai người chơi và khán giả. Chuỗi sự kiện giúp máy
        khách diễn hoạt tuần tự từng hành động (di chuyển, hợp thể, vỡ khiên, tấn công), còn
        bản sao trạng thái đầy đủ dùng để đối chiếu và chốt kết quả cuối cùng; số thứ tự cập
        nhật giúp máy khách bỏ qua bản tin trùng lặp và dùng ngay bản sao trạng thái mới nhất
        để đồng bộ lại nếu phát hiện thiếu gói khi kết nối lại.
    \item \textbf{Xem trước cục bộ và chờ xác nhận ở phía máy khách:} Vì trò chơi diễn ra theo
        lượt và không đòi hỏi phản hồi theo từng khung hình, máy khách chỉ dùng chung lõi logic
        cục bộ để tô sáng các ô đi hợp lệ cho người chơi xem trước, rồi chờ phản hồi chính thức
        từ máy chủ mới diễn hoạt. Cách làm này tránh được cơ chế dự đoán và hoàn tác trạng thái
        phức tạp như ở trò chơi hành động thời gian thực, trong khi kết quả đo thực tế (khoảng
        $76$ mili-giây ở Mục 6.2) cho thấy trải nghiệm chờ phản hồi vẫn liền mạch.
```

## 4. Kiểm tra tác động và cách kiểm chứng
- **Tác động sang phần khác:** Không ảnh hưởng đến các chương/mục khác hay phần của Thiên Văn.
- **Kiểm chứng sau khi sửa:**
  1. Đọc lại toàn bộ Mục 5.4.2 trong `Content/Multiplayer/main.tex` để kiểm tra cấu trúc LaTeX (`\begin{itemize}...\end{itemize}`), ngắt dòng và văn phong.
  2. Kiểm tra biên dịch `main.tex` (nếu cần) để đảm bảo không phát sinh lỗi cú pháp.

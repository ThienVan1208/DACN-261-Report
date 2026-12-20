# Kế hoạch: viết lại ý Định hình phần thưởng theo hàm thế năng ở Mục 3.4.3

Ngày lập: 2026-12-19. Người yêu cầu: Nguyễn Thiên Văn (phạm vi phụ trách: Chương 3 phần AI).

## 1. Mục tiêu và phạm vi chỉnh sửa

- Khắc phục cách diễn đạt gượng ở ý thứ hai Mục 3.4.3 (`Ng và cộng sự chứng minh rằng...` ngay sau `[26]:`, dễ đọc nhầm thành viết tắt tiếng Việt và thiếu song song với ý PPO ngay phía trên).
- Chỉ chỉnh sửa 1 đoạn duy nhất tại `Content/Nghiên cứu tổng quan/main.tex` (dòng 666--673). Không ảnh hưởng các chương khác hay phần của Trần Nhật Đăng.

## 2. Tệp và vị trí thay đổi

- `Content/Nghiên cứu tổng quan/main.tex`, Mục 3.4.3, dòng 666--673.

## 3. Nội dung thay đổi dự kiến và lý do

- **Trước:**
  ```latex
      \item \textbf{Định hình phần thưởng theo hàm thế năng (Potential-Based Reward Shaping)
          \cite{potential_shaping}:} Ng và cộng sự chứng minh rằng việc bổ sung phần thưởng trung
          gian có dạng sai phân chiết khấu của một hàm thế năng $\Phi(s)$:
      \begin{equation}
          F(s_t, s_{t+1}) = \gamma \Phi(s_{t+1}) - \Phi(s_t)
      \end{equation}
      (với $\gamma$ là hệ số chiết khấu) giúp cung cấp tín hiệu thưởng tức thời ở từng bước đi mà
      vẫn bảo toàn tập chính sách tối ưu của bài toán gốc.
  ```
- **Sau (đã qua phản biện subagent giảng viên KHMT):**
  ```latex
      \item \textbf{Định hình phần thưởng theo hàm thế năng (Potential-Based Reward Shaping)
          \cite{potential_shaping}:} Cộng thêm vào phần thưởng gốc một phần thưởng trung gian dựa
          trên chênh lệch có chiết khấu của hàm thế năng $\Phi(s)$ giữa hai trạng thái liên tiếp:
      \begin{equation}
          F(s_t, s_{t+1}) = \gamma \Phi(s_{t+1}) - \Phi(s_t)
      \end{equation}
      trong đó $\Phi(s)$ đo mức độ thuận lợi của trạng thái $s$ và $\gamma \in (0, 1]$ là hệ số
      chiết khấu. Cách định hình này cung cấp tín hiệu dẫn hướng tức thời sau từng nước đi mà không
      làm thay đổi tập chính sách tối ưu của bài toán gốc.
  ```
- **Lý do:** Bỏ cụm `"Ng và cộng sự"` gây ngắt nhịp ngay sau `[26]:`; tạo cấu trúc song song với ý PPO phía trên (`Động từ hành động...` -> công thức -> `trong đó...`); diễn đạt rõ phần thưởng trung gian được cộng thêm vào phần thưởng gốc và giải thích trực quan ý nghĩa $\Phi(s)$.

## 4. Tác động và kiểm chứng

- Không thay đổi khóa `\cite{potential_shaping}`, không thay đổi số thứ tự tài liệu tham khảo hay số phương trình `(2)`.
- Sau khi được duyệt: sửa tệp, đọc lại đoạn đã sửa trên đĩa, biên dịch lại `main.tex` bằng `xelatex` và xác nhận `main.log` không phát sinh lỗi/cảnh báo mới.

# Kế hoạch cập nhật kết quả đối đầu trực tiếp giữa LLM Bot và Hybrid Bot

## 1. Mục tiêu và phạm vi chỉnh sửa
- Cập nhật số liệu đối đầu trực tiếp mới đo được giữa **LLM Bot** (4 mô-đun, độ sâu 4) và **Hybrid Bot** (thế hệ 8, độ sâu 4) từ tệp kết quả `D:\Unity\Projects\ConvergenceChess\Assets\ML-Agents\BenchmarkResults\LLMBot_M4_depth_4_vs_HybridRes_new_enc_gen8_nnue_enc_g8_d4.txt`.
- Xóa bỏ nội dung ghi nhận "chưa tổ chức đối đầu trực tiếp giữa LLM Bot với Hybrid Bot" tại hai vị trí liên quan trong báo cáo (Chương Thực nghiệm và đánh giá; Chương Tiến độ và kế hoạch).
- Lưu ý phân công: Hai tệp đích nằm trong phần AI do Thiên Văn phụ trách; việc chỉnh sửa được thực hiện theo yêu cầu trực tiếp của người dùng ("tôi mới benchmark rồi, hãy sửa").

## 2. Danh sách tệp và mục cụ thể sẽ thay đổi
1. `E:\School\4thYear\Semester 1\DACN\Report\Content\Thực nghiệm và đánh giá\main.tex`
   - Chú thích bảng (`\caption`) của `tab:ai_benchmark_full`.
   - Nội dung bảng `tab:ai_benchmark_full`: bổ sung 1 dòng kết quả đấu giữa `LLM Bot` và `Hybrid Bot`.
   - Đoạn `Ghi chú:` ngay bên dưới bảng `tab:ai_benchmark_full`.
   - Mục 4 trong `\subsubsection{Nhận xét}`.
2. `E:\School\4thYear\Semester 1\DACN\Report\Content\Tiến độ và kế hoạch\main.tex`
   - Mục hạn chế số 3 trong phần đánh giá hạn chế Giai đoạn 1.

## 3. Nội dung thay đổi dự kiến và lý do
### Số liệu gốc từ tệp benchmark (`2026-12-12_00-06-22`)
- Tổng số trận: `100`
- P1 (`LLMBot_M4_depth_4`): thắng `25,00%`, thời gian trung bình/nước `0,014s` (`14 ms`)
- P2 (`HybridRes_new_enc_gen8_nnue_enc_g8_d4`): thắng `50,00%`, thời gian trung bình/nước `0,208s` (`208 ms`)
- Hòa: `25,00%`

### Thay đổi cụ thể trong `Thực nghiệm và đánh giá/main.tex`
1. **Chú thích bảng `tab:ai_benchmark_full`:**
   - Cũ: `Kết quả đối kháng của các cấu hình AI trước Minimax thuần và giữa LLM Bot với Residual NNUE`
   - Mới: `Kết quả đối kháng của các cấu hình AI trước Minimax thuần và giữa LLM Bot với các cấu hình AI khác`
2. **Thêm 1 dòng vào cuối bảng `tab:ai_benchmark_full`:**
   - `LLM Bot, 4 mô-đun (độ sâu 4) & Hybrid Bot, thế hệ 8 (độ sâu 4) & 100 & 25,00\% & 25,00\% & 50,00\% & 14 ms vs 208 ms \\`
3. **Sửa đoạn `Ghi chú:` dưới bảng:**
   - Cũ: `Ghi chú: nhóm chưa đo mạng chính sách thuần ở độ sâu 4 và chưa tổ chức đối đầu trực tiếp giữa LLM Bot với Hybrid Bot (cấu hình đầy đủ có mạng chính sách); hai phép đo này nằm trong kế hoạch Giai đoạn 2.`
   - Mới: `Ghi chú: nhóm chưa đo cấu hình mạng chính sách thuần trước Minimax ở độ sâu 4; phép đo này nằm trong kế hoạch Giai đoạn 2.` (đã chỉnh lại cụm từ theo phản biện để tránh hiểu nhầm mạng không tìm kiếm có độ sâu 4).
4. **Sửa câu cuối mục 4 phần `Nhận xét`:**
   - Cũ: `Riêng cặp đối đầu trực tiếp giữa LLM Bot và Hybrid Bot đầy đủ (có mạng chính sách) vẫn nằm trong kế hoạch Giai đoạn 2.`
   - Mới: `Khi đối đầu trực tiếp với Hybrid Bot thế hệ 8 ở cùng độ sâu 4 ($100$ trận), LLM Bot thắng $25{,}00\%$, hòa $25{,}00\%$ và thua $50{,}00\%$, nhưng phản hồi nhanh hơn gần $15$ lần ($14\text{ ms}$ so với $208\text{ ms}$ mỗi nước).`

### Thay đổi cụ thể trong `Tiến độ và kế hoạch/main.tex`
1. **Sửa mục hạn chế về AI:**
   - Cũ: `\textbf{Hybrid Bot chưa vượt cấu hình Minimax cùng Residual NNUE thuần và chưa đấu trực tiếp với LLM Bot:} Ở thực nghiệm hiện tại, phần mạng chính sách của Hybrid Bot chưa mang lại lợi ích so với Minimax kết hợp Residual NNUE ở cùng độ sâu; LLM Bot mới được đấu thử với cấu hình Minimax cùng Residual NNUE thế hệ 8 ($31\%$ thắng so với $46\%$ trên $100$ trận) chứ chưa đấu trực tiếp với Hybrid Bot đầy đủ có mạng chính sách, và một số phép đo ở độ sâu 5, 6 mới chỉ có $20$ trận nên cần tăng số trận để có kết luận chắc chắn.`
   - Mới: `\textbf{Hybrid Bot chưa vượt cấu hình Minimax kết hợp Residual NNUE và một số phép đo ở độ sâu lớn còn ít trận:} Ở thực nghiệm hiện tại, phần mạng chính sách của Hybrid Bot chưa mang lại lợi ích so với Minimax kết hợp Residual NNUE ở cùng độ sâu; khi đối đầu trực tiếp với LLM Bot ở độ sâu 4 ($100$ trận), Hybrid Bot thắng $50{,}00\%$ so với $25{,}00\%$ của LLM Bot (hòa $25{,}00\%$) nhưng chậm hơn gần $15$ lần ($208\text{ ms}$ so với $14\text{ ms}$ mỗi nước). Ngoài ra, một số phép đo ở độ sâu 5, 6 mới chỉ có $20$ trận nên cần tăng số trận để có kết luận chắc chắn.`

## 4. Kiểm tra tác động và cách kiểm chứng sau khi sửa
- Không chạm vào các phần Multiplayer, View Layer hay Smart Customization.
- Đối chiếu lại toàn bộ số liệu với tệp log benchmark gốc và biên dịch lại LaTeX (`main.tex` -> `main.pdf`) để xác nhận bảng không bị tràn lề và không phát sinh lỗi biên dịch.

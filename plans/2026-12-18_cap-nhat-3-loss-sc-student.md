# Kế hoạch cập nhật hàm mất mát 3 thành phần và số liệu thực nghiệm SC trong báo cáo

- **Ngày lập:** 2026-12-18
- **Người phụ trách:** Nguyễn Thiên Văn (phạm vi Core / AI, Smart Customization và sơ đồ `11b`)
- **Trạng thái:** Đã hoàn tất.

## 1. Mục tiêu và phạm vi chỉnh sửa

- Đồng bộ nội dung báo cáo đồ án (LaTeX và sơ đồ `11b_sc_stage2_student`) với thay đổi kỹ thuật vừa thực hiện trong nhánh huấn luyện mạng Student của phân hệ Smart Customization: rút gọn hàm mất mát từ 6 thành phần xuống còn 3 thành phần (`L_w`, `L_3D`, `L_pose`), loại bỏ 3 thành phần dư thừa/chồng chéo (`L_cos`, `L_mag`, `L_lock`), và huấn luyện lại cặp mô hình ONNX Nam/Nữ.
- Cập nhật các số liệu đo thực tế mới từ cặp mô hình ONNX vừa xuất (250 mẫu kiểm định mỗi giới tính) vào bảng và nhận xét thực nghiệm Chương 6.
- Khắc phục các điểm phản biện từ subagent giảng viên Khoa học máy tính trước khi đưa vào báo cáo (làm rõ cơ chế tính đỉnh lưới 3D khả vi từ 60 thông số, xử lý 48 thông số cố định đồng nhất giữa huấn luyện và suy luận, bỏ ký hiệu nặng mùi mã nguồn `Linear(512 -> 108)`, chuẩn hóa diễn đạt học đa nhiệm cho nhánh góc đầu, siết chặt lập luận ước lượng tổng hai chặng sai số và phân biệt rõ "Giai đoạn 2 của đồ án" với "Giai đoạn 2: Huấn luyện mạng Student").
- Xác nhận toàn bộ chỉnh sửa nằm hoàn toàn trong phạm vi phụ trách của **Nguyễn Thiên Văn** (`Content/Core và AI/main.tex`, `Content/Thực nghiệm và đánh giá/main.tex`, sơ đồ `11b_sc_stage2_student`).

## 2. Danh sách các tệp và mục cụ thể dự kiến thay đổi

1. `Content/Core và AI/main.tex` (dòng 330--366, mục Giai đoạn 2: Huấn luyện mạng Student và xuất mô hình ONNX):
   - Sửa mô tả nhánh chính, nhánh phụ và công thức hàm mất mát tổng hợp từ 6 thành phần xuống 3 thành phần.
2. `Content/Thực nghiệm và đánh giá/main.tex` (dòng 252 và 266, Bảng `tab:sc_benchmark` và Nhận xét mục 1):
   - Cập nhật sai số tái lập lưới 3D Student mới đo được:
     - Nam: `$0.573 \pm 0.265\text{ mm}$ (P90: $0.899\text{ mm}$)` (thay cho `$0.583 \pm 0.271\text{ mm}$ (P90: $0.910\text{ mm}$)`).
     - Nữ: `$0.509 \pm 0.218\text{ mm}$ (P90: $0.802\text{ mm}$)` (thay cho `$0.518 \pm 0.225\text{ mm}$ (P90: $0.810\text{ mm}$)`).
   - Cập nhật ước lượng sơ bộ tổng hai chặng sai số: `2.18 mm` (Nam) và `1.98 mm` (Nữ) (thay cho `2.19 mm` và `1.99 mm`), đồng thời diễn đạt chặt chẽ hơn thay vì khẳng định cứng theo bất đẳng thức tam giác trên hai tập mẫu khác kích thước.
3. Sơ đồ `11b_sc_stage2_student`:
   - `Diagrams/drawio/11b_sc_stage2_student.drawio`: Cập nhật hộp `n_loss` từ "Hàm mất mát 6 thành phần" sang "Hàm mất mát 3 thành phần (Smooth L1 trên 60 thông số, vị trí đỉnh lưới 3D theo mm và 3 góc quay đầu)" và đồng nhất chữ "108 kênh" -> "108 thông số" tại hộp `n_head_main`.
   - `Diagrams/images/11b_sc_stage2_student.png`: Xuất lại ảnh PNG 300 DPI đồng bộ từ tệp `.drawio` đã cập nhật.
   - Đồng bộ tab `11b` vào tệp gộp trên Google Drive (`18V4LbjHrrtQ45j0OelKueFXmrkUPrJsk`) theo đúng quy trình tải bản mới nhất từ Drive về trước, gộp riêng tab `11b`, rồi cập nhật tại chỗ (`gdrive mutate update`) để không ghi đè chỉnh sửa tay của người dùng và giữ nguyên liên kết.

## 3. Nội dung thay đổi dự kiến và lý do kỹ thuật

### 3.1. Trong `Content/Core và AI/main.tex` (dòng 330--362)

Đề xuất thay bằng:

```latex
Đầu ra của mạng tách thành hai nhánh (Hình \ref{fig:sc_stage2_student}):
\begin{itemize}
    \item \textbf{Nhánh chính:} Dự đoán $108$ trọng số hình thái qua phép chiếu tuyến tính kết hợp hàm giới hạn miền giá trị đầu ra $\hat{w} = 0.85 \cdot \tanh(W h + b)$ (với $h \in \mathbb{R}^{512}$ là vector đặc trưng ở tầng ẩn cuối), gồm $60$ thông số được tinh chỉnh ($9$ sọ--trán, $3$ cung mày, $11$ mắt--mí, $20$ mũi, $4$ gò má, $5$ môi khép và $8$ hàm--cằm) và $48$ thông số cố định về mặt giải phẫu (chẳng hạn các thông số độ mở miệng và dáng môi nghỉ nhằm giữ môi khép tự nhiên, tránh hở khe răng). Việc giữ đủ $108$ đầu ra giúp đồng nhất định dạng vector với bộ thanh trượt chỉnh tay của MPFB v2 trong Unity 6 và thuận tiện khi mở khóa thêm thông số ở Giai đoạn 2 của đồ án; trong quá trình chạy thực tế, $48$ thông số cố định luôn được gán trực tiếp về giá trị giải phẫu mặc định sau suy luận.
    \item \textbf{Nhánh phụ (chỉ dùng lúc huấn luyện):} Dự đoán đồng thời $3$ góc quay đầu $[\text{pitch}, \text{yaw}, \text{roll}]$ theo nhãn tư thế thu được từ bộ giải Teacher (học đa nhiệm), giúp tầng biểu diễn chung nhận biết biến dạng phối cảnh do góc nghiêng đầu khi ước lượng hình thái xương mặt 3D.
\end{itemize}

Mạng được huấn luyện trong $60$ chu kỳ (epoch) bằng bộ tối ưu AdamW (giảm tốc độ học theo hàm cosin) theo hàm mất mát tổng hợp ba thành phần:
\[
    \mathcal{L}_{\text{SC}} = \lambda_{w}\,\mathcal{L}_{w} +
    \lambda_{3\text{D}}\,\mathcal{L}_{3\text{D}} +
    \lambda_{\text{pose}}\,\mathcal{L}_{\text{pose}}
\]
trong đó mỗi thành phần đảm nhiệm một mục tiêu rõ ràng (các hệ số $\lambda$ được cân chỉnh thực nghiệm để cân bằng thang đo giữa không gian thông số, không gian hình học $3\text{D}$ và góc quay đầu):
\begin{itemize}
    \item \textbf{$\mathcal{L}_{w}$ (Smooth L1 trên $60$ thông số tinh chỉnh):} Khớp trực tiếp $60$ thông số hình thái với nhãn Teacher, giúp ổn định nghiệm khi nhiều thanh trượt có tác động hình học chồng lấn cục bộ. Cả $\mathcal{L}_{w}$ lẫn $\mathcal{L}_{3\text{D}}$ đều loại trừ $48$ thông số khóa giải phẫu khỏi phép tính mất mát, đồng nhất với việc gán cố định chúng về giá trị mặc định sau suy luận.
    \item \textbf{$\mathcal{L}_{3\text{D}}$ (Smooth L1 theo milimét trên đỉnh lưới 3D):} Từ $60$ thông số dự đoán, hệ thống cộng tuyến tính với ma trận dịch chuyển đỉnh 3D của lưới mẫu MPFB v2 để thu vị trí các đỉnh vùng mặt một cách khả vi, rồi tính Smooth L1 theo từng tọa độ $(x, y, z)$ so với lưới dựng lại từ bộ nhãn $60$ thông số của Teacher, có nhân trọng số ưu tiên các vùng dễ nhận diện (mũi, hàm--cằm, gò má, viền mắt, trán). Thành phần này cần thiết vì mỗi thông số hình thái tạo ra mức dịch chuyển đỉnh 3D rất khác nhau.
    \item \textbf{$\mathcal{L}_{\text{pose}}$ (Smooth L1 trên góc đầu):} Giám sát nhánh phụ $3$ góc quay đầu theo nhãn tư thế từ bộ giải Teacher, hỗ trợ phần thân mạng xử lý tốt hơn các ảnh chân dung chụp nghiêng.
\end{itemize}
```

### 3.2. Trong `Content/Thực nghiệm và đánh giá/main.tex` (dòng 252 và 266)

- Bảng `tab:sc_benchmark`, dòng 252:
  - Mô hình Nam: `$0.573 \pm 0.265\text{ mm}$ (P90: $0.899\text{ mm}$)`
  - Mô hình Nữ: `$0.509 \pm 0.218\text{ mm}$ (P90: $0.802\text{ mm}$)`
- Nhận xét mục 1, dòng 266:
  - Cập nhật số liệu mới (`0.573 mm` / `0.899 mm` cho Nam; `0.509 mm` / `0.802 mm` cho Nữ).
  - Đổi "khâu chuyển đổi và nén mô hình" -> "khâu quy đổi tham số và chưng cất mô hình", "chạy riêng khâu dự đoán hình học" -> "thời gian suy luận riêng mô hình dự đoán hình học".
  - Chỉnh lại câu cuối cho chặt chẽ hơn về mặt toán học: thay vì khẳng định cứng chặn trên theo bất đẳng thức tam giác trên hai tập mẫu khác kích thước (`2.500` vs `250`), nêu rõ ước lượng sơ bộ bằng tổng hai chặng sai số (khoảng `$2.18\text{ mm}$` ở Nam và `$1.98\text{ mm}$` ở Nữ) do hai chặng hiện được đo tách rời trên hai tập mẫu khác nhau; phép đo trực tiếp từ lưới Student tới lưới gốc Teacher trên một tập kiểm thử độc lập hoàn toàn sẽ được thực hiện ở Giai đoạn 2 của đồ án.

### 3.3. Sơ đồ `11b_sc_stage2_student`

- Hộp `n_loss`: `<b>Hàm mất mát 3 thành phần</b><br/>Smooth L1 trên 60 thông số,<br/>vị trí đỉnh lưới 3D (mm)<br/>và 3 góc quay đầu`
- Hộp `n_head_main`: `<b>Nhánh chính: 108 thông số</b><br>60 tinh chỉnh + 48 khóa<br>giải phẫu`

## 4. Kiểm tra tác động và xác minh sau chỉnh sửa

- **Không xâm phạm phạm vi thành viên khác:** Tuyệt đối không đụng vào `Content/Multiplayer/main.tex`, `Content/View Layer/main.tex`, các mục Multiplayer/UI trong Chương 6, hay các sơ đồ `04`, `05`, `06`, `07`.
- **Kiểm chứng sau khi được duyệt và thực thi:**
  1. Đọc lại trực tiếp các đoạn đã sửa trên đĩa (`read_file` / `git diff`) để xác nhận không sót chữ "sáu thành phần", "6 thành phần", `0.583`, `0.518`, `0.910`, `0.810`, `2.19`, `1.99`.
  2. Kiểm tra ảnh `Diagrams/images/11b_sc_stage2_student.png` mới xuất không bị tràn chữ, vỡ khung.
  3. Biên dịch kiểm tra báo cáo LaTeX không phát sinh lỗi cú pháp hoặc cảnh báo thiếu hình ảnh.

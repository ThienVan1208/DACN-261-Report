# Kế hoạch cắt gọn Hình 18 và bổ sung ảnh lưới 6 quân cờ 3D ở Mục 5.3.2

- **Ngày lập:** 2026-12-19
- **Người yêu cầu:** Nguyễn Thiên Văn (`1 ok 2A`)
- **Trạng thái:** Đã hoàn tất (người dùng xác nhận `1ok 2 mẫu 2`: duyệt kế hoạch, xác nhận ngoại lệ cho `Content/View Layer/main.tex` và chọn Bản mẫu 2).

## 1. Mục tiêu và phạm vi chỉnh sửa

1. **Hạng mục 1 (thuộc phạm vi Nguyễn Thiên Văn):**
   - Cắt gọn ảnh `Content/Core và AI/images/unity_core_config_hierarchy.png` để chỉ giữ lại cửa sổ cấu hình `Game Config` (bỏ toàn bộ hai cột Project và Hierarchy bị nhiễu/lộ tên lớp bot cũ).
   - Cập nhật câu dẫn, độ rộng hiển thị và chú thích Hình 18 trong `Content/Core và AI/main.tex` sao cho khớp hoàn toàn với phần nội dung còn lại trên ảnh và khắc phục các điểm lệch pha do subagent giảng viên Khoa học máy tính chỉ ra.
2. **Hạng mục 2A (thuộc phạm vi Trần Nhật Đăng -- cần xác nhận ngoại lệ rõ ràng trước khi sửa):**
   - Chụp trực tiếp trong Unity 6 (qua công cụ `unityMCP`, trên cảnh tạm không lưu để không làm thay đổi dự án Unity) cận cảnh đủ 6 mẫu nhân vật quân cờ 3D Trung cổ từ `Assets/Prefabs/Piece/Medieval/` theo cùng góc nhìn 3/4 trên nền tối sạch.
   - Ghép thành một ảnh lưới $2 \times 3$ có nhãn tiếng Việt chuẩn Sentence case đặt tại `Content/View Layer/images/view_medieval_pieces_grid.png`.
   - Mở lại khối `figure` (đang bị chú thích ẩn ở dòng 37--42) trong `Content/View Layer/main.tex` để chèn ảnh lưới mới, đồng bộ thứ tự 6 quân cờ và bổ sung dẫn chiếu `\ref{fig:unity_view_prefabs}` trong văn bản.

## 2. Danh sách tệp và mục cụ thể dự kiến thay đổi

1. `Content/Core và AI/images/unity_core_config_hierarchy.png` (chỉnh sửa trực tiếp):
   - Cắt chính xác khung cửa sổ `Game Config` theo vùng tọa độ `(10, 12, 691, 589)` (kích thước sau cắt khoảng `681 x 577` px).
2. `Content/Core và AI/main.tex` (Mục 5.1.1, dòng 4--31):
   - Dời dẫn chiếu `\ref{fig:unity_core_config}` từ câu mở đầu xuống cuối gạch đầu dòng 1 (`Nguồn cấu hình cân bằng tập trung`).
   - Bổ sung thông số `$3$ AP khởi đầu`, giải thích ngắn rằng hình minh họa thẻ thiết lập luật chơi chung (`Gameplay`) trong giao diện cấu hình tập trung (còn chi phí điểm/AP từng quân nằm ở thẻ cấu hình quân), giải thích trường `Max Slots in Squad` tương ứng với trần ngân sách $12$ điểm, và nêu cơ chế bật/tắt quân được phép mua trước trận (khóa Hậu; riêng Vua là quân bắt buộc mặc định).
   - Đổi kích thước hiển thị ảnh từ `width=0.98\textwidth` sang `width=0.68\textwidth` và cập nhật chú thích Hình 18.
3. `Content/View Layer/images/view_medieval_pieces_grid.png` (tạo mới):
   - Ảnh lưới $2 \times 3$ chụp trực tiếp trong Unity 6 từ 6 prefab quân cờ Trung cổ (`Pawn`, `Knight`, `Bishop`, `Rook`, `Queen`, `King`), nền tối đồng nhất, góc nhìn 3/4, mỗi ô có nhãn tiếng Việt thống nhất theo thứ tự tăng dần.
4. `Content/View Layer/main.tex` (Mục 5.3.2, dòng 16--43 -- **phạm vi Trần Nhật Đăng, chỉ sửa khi được xác nhận ngoại lệ**):
   - Thay thế đoạn `figure` đang bị ẩn (dòng 37--42) bằng ảnh mới `view_medieval_pieces_grid.png` (`width=0.92\textwidth`) và chú thích mới.
   - Bổ sung dẫn chiếu `\ref{fig:unity_view_prefabs}` ở gạch đầu dòng 2, đồng bộ thứ tự 6 quân cờ theo đúng lưới $2 \times 3$ (`Tốt`, `Mã`, `Tượng`, `Xe`, `Hậu`, `Vua`) và chuẩn hóa viết hoa Sentence case cho tên 6 tạo hình nhân vật; bổ sung dẫn chiếu chéo sang Hình `\ref{fig:ui_ingame_placeholder}` ở gạch đầu dòng 1 cho phần bàn cờ 3D và 3 màu tô sáng.
5. `main.pdf`:
   - Biên dịch lại bằng `xelatex` (2 lượt) để cập nhật số thứ tự hình, danh mục hình ảnh và kiểm tra trực quan bố cục trang.

## 3. Nội dung thay đổi dự kiến và kết quả phản biện subagent giảng viên Khoa học máy tính

### 3.1. Tóm tắt phản biện từ subagent giảng viên Khoa học máy tính
Subagent đóng vai giảng viên Khoa học máy tính đọc độc lập hai chỉnh sửa dự kiến đã chỉ ra các lỗi quan trọng sau (toàn bộ đã được đưa vào phương án sửa bên dưới):
- **Tại Mục 5.1.1:**
  1. Dẫn chiếu Hình 18 ở câu mở đầu gây hẫng vì sau khi cắt bỏ Hierarchy/Project, hình chỉ còn minh họa duy nhất gạch đầu dòng 1 -> chuyển dẫn chiếu xuống cuối gạch đầu dòng 1.
  2. Chữ `Max Slots in Squad: 12` trên ảnh mâu thuẫn ngữ nghĩa với "ngân sách $12$ điểm đội hình" trong văn bản -> cần ghi chú rõ ngay trong văn bản rằng trường `Max Slots in Squad` trong giao diện cấu hình tương ứng với trần ngân sách $12$ điểm (tránh sửa mã nguồn Unity không cần thiết).
  3. Văn bản nhắc tới chi phí điểm/AP từng quân và mức hồi $+2$ AP nhưng thẻ `Gameplay` trên ảnh không hiển thị, trong khi ảnh lại có `Start AP: 3` và bảng bật/tắt 5 quân (thiếu Vua) chưa được nhắc tới -> nói rõ ảnh chụp thẻ thiết lập luật chơi chung (`Gameplay`), đồng thời bổ sung thông số $3$ AP khởi đầu và quy tắc bật/tắt quân (khóa Hậu, Vua mặc định).
- **Tại Mục 5.3.2:**
  1. Thứ tự 6 quân trong văn bản (`Vua, Hậu, Mã, Xe, Tốt, Tượng`) đảo lộn so với lưới $2 \times 3$ (`Tốt, Mã, Tượng, Xe, Hậu, Vua`), và định dạng ghép tên bị đảo ngược (`Tên nhân vật (Tên quân)` vs `Tên quân -- Tên nhân vật`) -> đồng nhất thứ tự và quy ước gọi tên giữa văn bản và ảnh.
  2. Viết hoa tên 6 tạo hình chưa đều (`Pháp sư Tập sự`, `Hiệp sĩ Đại kiếm` viết hoa chữ bổ nghĩa nhưng `Nhà vua`, `Ma cà rồng` viết thường) -> chuẩn hóa Sentence case đồng loạt trên cả ảnh và văn bản (`Pháp sư tập sự`, `Hiệp sĩ đại kiếm`, `Ma cà rồng`, `Hiệp sĩ khiên kiếm`, `Pháp sư hắc ám`, `Nhà vua`).
  3. Mục 5.3.2 nói về cả bàn cờ 3D và 3 màu tô sáng nhưng hình lưới chỉ chụp 6 quân trên nền sạch -> thêm dẫn chiếu chéo sang Hình `\ref{fig:ui_ingame_placeholder}` ở gạch đầu dòng 1 để người đọc thấy bàn cờ thực tế.
  4. Gợi ý tùy chọn về diễn đạt (chỉ áp dụng nếu người dùng đồng ý cho sửa thêm văn phong trong tệp của Nhật Đăng): chỉnh lại câu dẫn mở đầu cho bao quát cả 3 ý, nối rõ lý do gắn biểu tượng nổi 3D để nhận diện nhanh quân cờ Trung cổ, bỏ lặp cụm "bộ chuyển tiếp" và sửa câu "đảm bảo đồng bộ khung hình giữa nhiều mẫu quân cờ khác nhau" cho đúng bản chất kỹ thuật.

### 3.2. Dự kiến nội dung mới tại `Content/Core và AI/main.tex` (dòng 4--31)
- Câu mở đầu: bỏ đoạn `(minh họa tổ chức đối tượng và tài nguyên cấu hình trong Unity tại Hình \ref{fig:unity_core_config})`, giữ ngắn gọn kết thúc bằng `quanh ba khối thành phần chính:`.
- Gạch đầu dòng 1:
  > `\item \textbf{Nguồn cấu hình cân bằng tập trung:} Lưu toàn bộ tham số trò chơi (ngân sách $12$ điểm đội hình, chi phí điểm và chi phí AP của từng loại quân, $3$ AP khởi đầu, mức hồi $+2$ AP mỗi lượt, trần tích lũy $5$ AP, phụ phí hợp thể hiện đặt bằng $0$, giới hạn $3$ lượt bỏ, $60$ lượt đấu và danh sách bật/tắt các quân được phép chọn trước trận như khóa mua Hậu; riêng Vua là quân bắt buộc mặc định) trong một tệp dữ liệu cấu hình riêng và điều chỉnh trực tiếp qua công cụ cấu hình nhiều thẻ trên Unity 6. Hình \ref{fig:unity_core_config} minh họa thẻ thiết lập luật chơi chung (\textit{Gameplay}, trong đó trường \textit{Max Slots in Squad} tương ứng với trần ngân sách $12$ điểm đội hình; thông số chi tiết từng loại quân nằm ở thẻ cấu hình quân). Cách tổ chức này giúp nhóm điều chỉnh cân bằng lối chơi nhanh chóng mà không phải sửa trực tiếp logic xử lý.`
- Khối `figure`:
  ```latex
  \begin{figure}[H]
      \centering
      \includegraphics[width=0.68\textwidth]{Content/Core và AI/images/unity_core_config_hierarchy.png}
      \caption{Giao diện thiết lập các tham số luật chơi chung trong công cụ cấu hình tập trung trên Unity 6}
      \label{fig:unity_core_config}
  \end{figure}
  ```

### 3.3. Dự kiến nội dung mới tại `Content/View Layer/main.tex` (dòng 16--43)
- **Nhãn 6 ô trên ảnh lưới `view_medieval_pieces_grid.png` (từ trái sang phải, trên xuống dưới):**
  - Hàng 1: `Tốt — Pháp sư tập sự` | `Mã — Hiệp sĩ đại kiếm` | `Tượng — Ma cà rồng`
  - Hàng 2: `Xe — Hiệp sĩ khiên kiếm` | `Hậu — Pháp sư hắc ám` | `Vua — Nhà vua`
- **Chỉnh sửa tối thiểu (chỉ đồng bộ hình và nhãn, giữ nguyên văn phong cũ của Nhật Đăng):**
  - Gạch đầu dòng 1: thêm `(minh họa không gian bàn cờ và các ô tô sáng thực tế tại Hình \ref{fig:ui_ingame_placeholder})`.
  - Gạch đầu dòng 2: sắp xếp lại 6 quân khớp thứ tự và Sentence case trên ảnh: `Tốt (Pháp sư tập sự), Mã (Hiệp sĩ đại kiếm), Tượng (Ma cà rồng), Xe (Hiệp sĩ khiên kiếm), Hậu (Pháp sư hắc ám) và Vua (Nhà vua)` và thêm `(minh họa tại Hình \ref{fig:unity_view_prefabs})` ở cuối gạch đầu dòng.
  - Khối `figure`:
    ```latex
    \begin{figure}[H]
        \centering
        \includegraphics[width=0.92\textwidth]{Content/View Layer/images/view_medieval_pieces_grid.png}
        \caption{Tạo hình $6$ mẫu nhân vật quân cờ 3D phong cách Trung cổ trong Unity 6}
        \label{fig:unity_view_prefabs}
    \end{figure}
    ```
- **Gợi ý tùy chọn (nếu người dùng xác nhận áp dụng thêm góp ý văn phong của subagent giảng viên KHMT):**
  - Nối câu giải thích lý do dùng biểu tượng nhận diện nổi trên đầu quân cờ (để người chơi nhận biết nhanh loại quân và phe trên bàn đấu dù tạo hình theo phong cách nhân vật Trung cổ).
  - Rút gọn cụm lặp "bộ chuyển tiếp" và sửa câu "đảm bảo đồng bộ khung hình giữa nhiều mẫu quân cờ khác nhau" thành "giúp hiệu ứng và âm thanh kích hoạt chính xác theo từng khung hình ra đòn trên mỗi mẫu quân cờ mà không phải viết tách rời logic xử lý cho từng nhân vật".

## 4. Kiểm tra tác động và cách kiểm chứng sau khi sửa

- **Bảo toàn dự án Unity:** Quá trình chụp 6 quân cờ 3D bằng `unityMCP` thực hiện trên cảnh tạm (hoặc khôi phục nguyên trạng `BenchmarkScene.unity` mà không lưu thay đổi), đảm bảo `git status` của dự án Unity hoàn toàn sạch sau khi xuất ảnh.
- **Ranh giới phân công:** Chỉ chỉnh sửa `Content/View Layer/main.tex` sau khi người dùng xác nhận ngoại lệ rõ ràng. Không đụng tới các sơ đồ Draw.io hay tệp thuộc phần Multiplayer.
- **Kiểm chứng sau khi thực thi:**
  1. Mở xem trực quan cả hai ảnh: `unity_core_config_hierarchy.png` (sau cắt) và `view_medieval_pieces_grid.png` (lưới $2 \times 3$ mới chụp) để xác nhận độ nét, ánh sáng, bố cục, không mất chữ và không lỗi nhãn.
  2. Đọc lại trực tiếp `Content/Core và AI/main.tex` và `Content/View Layer/main.tex` để xác nhận không sót lỗi cú pháp, không lệch nhãn `\ref`.
  3. Biên dịch `main.tex` bằng `xelatex` (2 lượt) để xác nhận không có lỗi/cảnh báo mới về hình ảnh hay tràn lề (`Overfull \hbox`), đồng thời kiểm tra danh mục hình ảnh (`main.lof`) cập nhật chuẩn xác.

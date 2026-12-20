# Kế hoạch: bỏ Ready Player Me và bổ sung trích dẫn Avatar SDK ở Mục 3.5.1

Ngày lập: 2026-12-19. Người yêu cầu: Nguyễn Thiên Văn (phạm vi phụ trách: Chương 3 phần Smart Customization và Danh mục tài liệu tham khảo).

## 1. Mục tiêu và phạm vi chỉnh sửa

- Loại bỏ tên dịch vụ `Ready Player Me` (đã ngừng cung cấp dịch vụ và SDK công khai từ ngày 31/01/2026, tên miền không còn truy cập được) khỏi Mục 3.5.1.
- Bổ sung trích dẫn `\cite{avatarsdk}` cho `Avatar SDK` (vẫn hoạt động, đường dẫn trả HTTP 200 mở đọc miễn phí) để cả 4/4 hướng tiếp cận ở Mục 3.5.1 đều có nguồn tham khảo cân đối.
- Chèn mục `avatarsdk` vào đúng vị trí `[27]` (trước `deca`) trong `Content/Tài liệu tham khảo/main.tex` để bảo toàn thứ tự xuất hiện `[1]`--`[39]`.
- Không ảnh hưởng phần của Trần Nhật Đăng (`Multiplayer`, `View Layer`) hay các chương khác.

## 2. Danh sách tệp và vị trí thay đổi

1. `Content/Nghiên cứu tổng quan/main.tex`, Mục 3.5.1, dòng 709--712.
2. `Content/Tài liệu tham khảo/main.tex`, chèn `\bibitem{avatarsdk}` trước `\bibitem{deca}` (sau dòng 120).

## 3. Nội dung thay đổi dự kiến và lý do (đã qua phản biện subagent giảng viên KHMT)

- **`Content/Nghiên cứu tổng quan/main.tex` (dòng 709--712):**
  - *Trước:*
    ```latex
        \item \textbf{Dịch vụ tạo nhân vật đóng sẵn (như Ready Player Me, Avatar SDK):} Cho phép
            tích hợp nhanh vào trò chơi và ít tốn công nghiên cứu, nhưng phụ thuộc dịch vụ bên thứ
            ba (mã nguồn đóng), tốn chi phí bản quyền theo lượt sử dụng và khó đồng bộ phong cách
            tạo hình cũng như khung xương riêng của trò chơi.
    ```
  - *Sau:*
    ```latex
        \item \textbf{Dịch vụ tạo nhân vật đóng sẵn (như Avatar SDK \cite{avatarsdk}):} Cho phép
            tích hợp nhanh vào trò chơi và giảm công sức nghiên cứu, nhưng phụ thuộc nhà cung cấp
            bên thứ ba (mã nguồn đóng), tốn chi phí bản quyền thương mại và khó đồng bộ phong cách
            tạo hình cũng như khung xương riêng của trò chơi.
    ```
  - *Lý do:* Bỏ dịch vụ đã đóng cửa; diễn đạt chính xác hơn về mô hình bản quyền thương mại của Avatar SDK (bao gồm cả Cloud API lẫn gói cấp phép thương mại) theo góp ý của subagent giảng viên KHMT.
- **`Content/Tài liệu tham khảo/main.tex` (chèn vị trí `[27]` trước `\bibitem{deca}`):**
  ```latex
  \bibitem{avatarsdk}
  itSeez3D Inc., \textit{Avatar SDK and MetaPerson Documentation -- 3D Avatar Creation from a Photo}.
  Truy cập ngày 19/12/2026 tại: \url{https://avatarsdk.com/} và
  \url{https://docs.metaperson.avatarsdk.com/}
  ```
  - Cả hai đường dẫn đã kiểm tra trực tiếp ngày 19/12/2026: HTTP 200 OK, mở đọc miễn phí.

## 4. Tác động và kiểm chứng sau khi sửa

- Đánh số các mục từ `deca` đến `onnx` dịch tăng 1 đơn vị thành `[28]`--`[39]`; toàn bộ liên kết dùng `\cite{...}` nên tự động cập nhật khi biên dịch LaTeX.
- Sau khi duyệt: sửa 2 tệp, quét kiểm tra `0` undefined / `0` unused / thứ tự `[1]`--`[39]` khớp 1--1 và `0` lần xuất hiện `"Ready Player Me"`, đọc lại thay đổi trên đĩa và biên dịch lại `main.pdf` bằng `xelatex` (2 lượt).

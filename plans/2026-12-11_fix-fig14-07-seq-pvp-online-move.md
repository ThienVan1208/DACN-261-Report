# Kế hoạch sửa lỗi xuất nhầm tệp cho Hình 14 (`07_seq_pvp_online_move`)

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Khắc phục sự cố tệp ảnh PNG bản mới của `07_seq_pvp_online_move` (Dedicated Server + WebSockets + Snapshot + Reconnect 60s + Supabase, kích thước `1192 × 905`, tỉ lệ `1.32:1`) bị lưu nhầm đè lên `Diagrams/drawio/07_seq_pvp_online_move.drawio`, trong khi `Diagrams/images/07_seq_pvp_online_move.png` vẫn giữ bản Photon Fusion 2 cũ (`3933 × 1596`, tỉ lệ `2.46:1`).
- **Phạm vi phụ trách:** Thuộc hoàn toàn phạm vi Multiplayer của **Trần Nhật Đăng** (`07_seq_pvp_online_move`). Không đụng vào bất kỳ tệp hay sơ đồ nào của Thiên Văn.

## 2. Danh sách tệp thay đổi
1. `Diagrams/images/07_seq_pvp_online_move.png`: thay bằng ảnh PNG `1192 × 905` bản mới.
2. `Diagrams/drawio/07_seq_pvp_online_move.drawio`: khôi phục nội dung XML `<mxfile>` thuần tách từ metadata `tEXt` của ảnh PNG Draw.io.
3. `main.pdf`: biên dịch lại bằng `xelatex` để cập nhật Hình 14 (trang 43).

## 3. Nội dung thay đổi dự kiến và lý do
- Sao chép byte nguyên vẹn của `Diagrams/drawio/07_seq_pvp_online_move.drawio` sang `Diagrams/images/07_seq_pvp_online_move.png`.
- Đọc chunk `tEXt` mang khóa `mxfile` trong PNG, giải mã URL-encoding (`Uri.UnescapeDataString`), kiểm tra hợp lệ bằng bộ phân tích `[xml]` của PowerShell, và ghi lại định dạng XML thuần vào `Diagrams/drawio/07_seq_pvp_online_move.drawio`.
- Không cần sửa `Content/Lược đồ hệ thống/main.tex` vì chú thích và nội dung mô tả ở Mục 4.4.2 đã khớp sẵn với bản sơ đồ mới.

## 4. Kiểm tra tác động và cách kiểm chứng
- Kiểm tra ảnh `Diagrams/images/07_seq_pvp_online_move.png` hiển thị đúng sơ đồ Dedicated Server 4 cột, tỉ lệ `1.32:1`.
- Kiểm tra `Diagrams/drawio/07_seq_pvp_online_move.drawio` là XML `<mxfile>` hợp lệ (parse thành công).
- Biên dịch `xelatex` không có lỗi và kiểm tra `git status`.

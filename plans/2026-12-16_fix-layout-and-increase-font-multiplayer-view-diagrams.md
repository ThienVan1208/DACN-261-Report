# Kế hoạch sửa bố cục và tăng cỡ chữ các sơ đồ Draw.io (Multiplayer & View Layer)

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:**
  1. Khắc phục tình trạng tràn chữ, đè khung và rối đường nối trên `04_class_network.drawio` (phát sinh sau khi tăng cỡ chữ thủ công từ `12` lên `16` mà chưa nới khung và khoảng cách) đồng thời sửa lỗi đường nối `HTTPS / REST` cắt ngang tiêu đề khối Dedicated Server.
  2. Tăng cỡ chữ đồng bộ và tái bố cục gọn gàng cho cả 3 sơ đồ Multiplayer (`04_class_network`, `06_seq_pvp_online_lobby`, `07_seq_pvp_online_move`) để khi chèn toàn chiều rộng trang A4 (`\textwidth`), chữ rõ nét, cân đối tương đương `05_class_view_ui` (vốn đã dùng cỡ chữ `17`–`19.5`).
  3. Tinh chỉnh nhẹ chiều cao 2 khung bị sát viền dưới trong `05_class_view_ui.drawio` (`VisualQueueManager` và `BoardView`) để bố cục thoáng hơn (giữ nguyên cỡ chữ `17`–`19.5` vốn đã dễ đọc).
- **Phạm vi phụ trách:** Thuộc hoàn toàn phạm vi **Multiplayer & View Layer** do **Trần Nhật Đăng** phụ trách (`04`, `05`, `06`, `07`). Tuyệt đối không đụng vào bất kỳ sơ đồ nào của Thiên Văn (`01`, `02`, `03`, `08`, `09`, `10`, `11`, `11a`, `11b`) và không chỉnh sửa tệp LaTeX nào.

## 2. Danh sách tệp sẽ thay đổi
1. `Diagrams/drawio/04_class_network.drawio`
2. `Diagrams/drawio/06_seq_pvp_online_lobby.drawio`
3. `Diagrams/drawio/07_seq_pvp_online_move.drawio`
4. `Diagrams/drawio/05_class_view_ui.drawio` *(chỉ nới nhẹ chiều cao 2 ô để chữ không sát viền dưới)*

*(Lưu ý: Máy hiện chưa cài `draw.io.exe` CLI; sau khi cập nhật xong các tệp `.drawio`, Nhật Đăng mở bằng tiện ích Draw.io trên VS Code hoặc `app.diagrams.net` để kiểm tra trực quan và xuất lại `.png` vào `Diagrams/images/`.)*

## 3. Nội dung thay đổi dự kiến và lý do

### Nguyên tắc giữ chữ to thực sự khi in A4
Khi ảnh được co theo `\textwidth` của trang A4, độ dễ đọc phụ thuộc vào tỉ lệ `fontSize / canvasWidth`. Hiện tại `04`, `06`, `07` đang ở mức `11–12 / 1280–1360` (`≈ 0.0086`, rất nhỏ khi in). Kế hoạch sẽ **giữ chiều rộng trang vẽ gọn** (`1320–1460 px`), **nới chiều cao hợp lý** (tỉ lệ khung `1.08:1` đến `1.38:1`, vừa khít một trang A4) và **tăng cỡ chữ lên `15–18 px`** (tăng khoảng **+30% đến +35%** kích thước chữ thực tế khi in).

### 3.1. `Diagrams/drawio/04_class_network.drawio`
- **Khung trang:** Chuyển từ `1360 × 780` sang `1460 × 1060` (tỉ lệ `1.38:1`).
- **Cỡ chữ:**
  - Tiêu đề sơ đồ: `fontSize=19` (đậm).
  - Tiêu đề 3 nhóm lớn (`MÁY KHÁCH UNITY`, `DEDICATED SERVER`, `HỆ SINH THÁI SUPABASE`): `fontSize=17` (đậm).
  - Nội dung các khối thành phần: `fontSize=16` (đủ khoảng đệm trong `spacing=8`, chiều cao mỗi khối `125–155 px` để mọi dòng chữ nằm trọn bên trong, không tràn viền).
  - Nhãn đường nối: `fontSize=14` kèm nền trắng (`labelBackgroundColor=#ffffff`) để không bị vạch đường cắt ngang chữ.
  - Ghi chú cuối khối Server: `fontSize=14` (nghiêng).
- **Sửa bố cục & đường nối:**
  - Mở rộng 2 hành lang giữa 3 cột (`Client ↔ Server`: `140 px`, `Server ↔ Supabase`: `130 px`) để các nhãn `WebSockets (JSON)`, `Kiểm định JWT`, `Đọc Elo`, `Ghi kết quả & Elo`, `Ảnh đại diện` nằm tách bạch hoàn toàn.
  - Nắn lại đường `HTTPS / REST` đi theo hành lang riêng phía dưới ngoài khối Server rồi đi lên cạnh phải vào `Tầng HTTP API` (tuyệt đối không cắt ngang tiêu đề `DEDICATED SERVER` như bản cũ).

### 3.2. `Diagrams/drawio/06_seq_pvp_online_lobby.drawio`
- **Khung trang:** Chuyển từ `1280 × 880` sang `1320 × 1160` (tỉ lệ `1.14:1`).
- **Cỡ chữ:**
  - Tiêu đề sơ đồ: `fontSize=18` (đậm).
  - 4 hộp tác nhân đầu cột lifeline: `fontSize=16`, chiều cao `68 px`.
  - Toàn bộ nhãn mũi tên thông điệp, hộp xử lý (`4`, `6d`, `8`, `10`), khung `alt` và điều kiện nhánh: tăng từ `11` lên **`fontSize=15`**.
- **Sửa bố cục:**
  - Thêm `labelBackgroundColor=#ffffff` cho toàn bộ nhãn mũi tên để chữ không đè lên đường lifeline nét đứt.
  - Ngắt dòng chủ động (`<br>`) cho các nhãn dài (`3`, `5a`, `5b`, `9a`) và nới khoảng cách dọc giữa các bước (`55–75 px`) cũng như chiều cao khung `alt` để các nhánh `[Phòng tùy chỉnh]` và `[Ghép trận tự động]` hoàn toàn thoáng, không chồng chữ.

### 3.3. `Diagrams/drawio/07_seq_pvp_online_move.drawio`
- **Khung trang:** Chuyển từ `1280 × 950` sang `1320 × 1220` (tỉ lệ `1.08:1`).
- **Cỡ chữ:** Đồng bộ hoàn toàn với sơ đồ `06`:
  - Tiêu đề: `fontSize=18` (đậm).
  - 4 hộp tác nhân đầu cột: `fontSize=16`, chiều cao `68 px`.
  - Toàn bộ nhãn mũi tên, hộp xử lý (`1`, `3`, `5`, `6`), khung `alt` / `opt` và điều kiện nhánh: tăng từ `11` lên **`fontSize=15`**.
- **Sửa bố cục:**
  - Thêm `labelBackgroundColor=#ffffff` cho nhãn mũi tên; ngắt dòng gọn cho nhãn dài (`7b`, `8`, `9`) và nới rộng hộp tiêu đề khung `alt` và `opt` để không tràn chữ.
  - Đảm bảo không còn tình trạng nhãn mũi tên `7b` chạm sát lifeline hay chữ trong hộp `3` sát viền.

### 3.4. `Diagrams/drawio/05_class_view_ui.drawio`
- Giữ nguyên toàn bộ cỡ chữ (`17` / `19.5`) và cấu trúc sơ đồ vì đã rất rõ.
- Nới nhẹ chiều cao `VisualQueueManager` (`188 -> 206 px`) và `BoardView` (`188 -> 206 px`), dịch phần hàng dưới xuống `18 px` (và tăng `pageHeight` từ `960` lên `980`) để dòng cuối của hai lớp này không chạm viền dưới.

## 4. Kiểm tra tác động và cách kiểm chứng
- **Tác động:** Không chỉnh sửa bất kỳ tệp LaTeX nào và không chạm vào bất kỳ sơ đồ nào thuộc phạm vi Thiên Văn (`01`, `02`, `03`, `08`, `09`, `10`, `11`, `11a`, `11b`).
- **Kiểm chứng sau khi sửa:**
  1. Kiểm tra cú pháp XML hợp lệ cho cả 4 tệp `.drawio` bằng bộ phân tích `[xml]` trong PowerShell.
  2. Kiểm tra tự động bằng script nhỏ (chạy kiểm toán tọa độ/bounding-box trong XML) để đảm bảo không có hộp nào bị chồng lấn, mọi hộp con nằm gọn trong nhóm cha và đủ diện tích cho cỡ chữ mới.
  3. Nhật Đăng mở kiểm tra trực quan trong VS Code Draw.io và xuất lại ảnh `.png` vào `Diagrams/images/`, sau đó biên dịch lại `main.pdf` nếu cần.

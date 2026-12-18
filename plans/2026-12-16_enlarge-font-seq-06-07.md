# Kế hoạch tăng cỡ chữ lớn hơn nữa cho hai lược đồ tuần tự `06` và `07`

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Tăng cỡ chữ của hai lược đồ tuần tự `06_seq_pvp_online_lobby.drawio` và `07_seq_pvp_online_move.drawio` từ `15` lên **`18`** (tiêu đề `20`, hộp tác nhân `18`), đồng thời thu gọn chiều rộng trang vẽ từ `1320 px` về **`1260 px`** để tỉ lệ `fontSize / canvasWidth` đạt `0.0143` (lớn hơn cả `05_class_view_ui` và lớn hơn **+66%** so với bản gốc), giúp chữ rất to và dễ đọc khi in trên khổ A4.
- **Phạm vi phụ trách:** Chỉ chỉnh sửa 2 tệp sơ đồ Multiplayer thuộc phạm vi của **Trần Nhật Đăng** (`06`, `07`). Không đụng vào `04`, `05`, không đụng vào bất kỳ sơ đồ nào của Thiên Văn hay tệp LaTeX nào.

## 2. Danh sách tệp sẽ thay đổi
1. `Diagrams/drawio/06_seq_pvp_online_lobby.drawio`
2. `Diagrams/drawio/07_seq_pvp_online_move.drawio`

## 3. Nội dung thay đổi dự kiến
- **Cỡ chữ đồng bộ cho cả `06` và `07`:**
  - Tiêu đề sơ đồ: `fontSize=20` (đậm, ngắt 2 dòng gọn nếu cần để không chạm mép).
  - 4 hộp tác nhân đầu cột: `fontSize=18` (cao `76 px`).
  - Toàn bộ nhãn mũi tên, hộp xử lý, tiêu đề khung `alt`/`opt` và điều kiện nhánh: **`fontSize=18`** (kèm `labelBackgroundColor=#ffffff` cho nhãn mũi tên).
- **Bố cục không chồng lấn ở cỡ chữ `18`:**
  - `06_seq_pvp_online_lobby.drawio`: khung `1260 × 1360`, 4 đường lifeline tại `x = 145, 455, 815, 1115`, ngắt dòng chủ động (`<br>`) cho các nhãn dài và nới chiều cao hộp xử lý (`64–98 px`), khung `alt` (`445 px`).
  - `07_seq_pvp_online_move.drawio`: khung `1260 × 1440`, 4 đường lifeline tại `x = 145, 500, 860, 1135`, ngắt dòng chủ động cho các nhãn dài (`2`, `4a`, `4b`, `7b`, `8`, `9`) và nới rộng/cao hộp tiêu đề khung `alt` (`560 px`), `opt` (`780 px`).

## 4. Kiểm tra tác động và cách kiểm chứng
- **Tác động:** Không ảnh hưởng bất kỳ phần nào của Thiên Văn hay tệp LaTeX.
- **Kiểm chứng:** Parse XML hợp lệ bằng `[xml]` trong PowerShell và kiểm tra `git status`. Sau đó Nhật Đăng mở xem trên VS Code Draw.io và xuất lại `.png` vào `Diagrams/images/`.

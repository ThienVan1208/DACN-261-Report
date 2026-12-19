# Kế hoạch tăng cỡ chữ tương đương cho sơ đồ `04_class_network.drawio`

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Tăng cỡ chữ của `Diagrams/drawio/04_class_network.drawio` lên đồng bộ với `06` và `07` (khối thành phần `fontSize=18`, tiêu đề nhóm `19`, tiêu đề sơ đồ `20`, nhãn mũi tên và ghi chú `16`), đồng thời nới chiều cao các khối và khung trang để chữ hoàn toàn không tràn viền và đường nối không chồng chéo.
- **Phạm vi phụ trách:** Chỉ chỉnh sửa duy nhất `Diagrams/drawio/04_class_network.drawio` (thuộc phạm vi Multiplayer của **Trần Nhật Đăng**). Không đụng vào bất kỳ tệp nào khác.

## 2. Danh sách tệp sẽ thay đổi
1. `Diagrams/drawio/04_class_network.drawio`

## 3. Nội dung thay đổi dự kiến
- **Khung trang:** Giữ chiều rộng gọn **`1440 px`**, tăng chiều cao lên **`1240 px`** (tỉ lệ `1.16:1`, vừa khít 1 trang A4).
- **Cỡ chữ:**
  - Tiêu đề sơ đồ: `fontSize=20` (đậm).
  - Tiêu đề 3 nhóm lớn (`MÁY KHÁCH UNITY`, `DEDICATED SERVER`, `HỆ SINH THÁI SUPABASE`): `fontSize=19` (đậm).
  - Nội dung các khối thành phần: **`fontSize=18`** (tăng chiều cao mỗi khối lên `165–205 px`, `spacing=8`, ngắt dòng chủ động gọn gàng).
  - Nhãn đường nối & ghi chú đáy khối Server: **`fontSize=16`** (kèm nền trắng `labelBackgroundColor=#ffffff` hoặc nền xanh nhạt trong khối Server để không bị vạch đường cắt chữ).
- **Đường nối:** Giữ nguyên cơ chế định tuyến sạch (2 hành lang rộng giữa 3 cột, đường `HTTPS / REST` đi vòng ngoài phía dưới ở `y=1195` rồi lên cạnh phải vào `Tầng HTTP API`).

## 4. Kiểm tra tác động và cách kiểm chứng
- **Tác động:** Không ảnh hưởng bất kỳ sơ đồ nào của Thiên Văn hay tệp LaTeX.
- **Kiểm chứng:** Kiểm tra XML hợp lệ bằng `[xml]` trong PowerShell và `git status`. Nhật Đăng mở xem trên VS Code Draw.io và xuất lại `.png` vào `Diagrams/images/04_class_network.png`.

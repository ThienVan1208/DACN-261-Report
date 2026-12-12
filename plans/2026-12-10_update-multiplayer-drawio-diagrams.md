# Kế hoạch cập nhật 3 sơ đồ Draw.io phân hệ Multiplayer

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Thay thế hoàn toàn 3 sơ đồ Draw.io phân hệ Multiplayer đang còn ở phiên bản Photon Fusion 2 cũ (`GameMode.Shared`, `ReliableData 4 bytes`, `Host broadcast`) sang kiến trúc **Dedicated Server ASP.NET Core (.NET 10) + WebSockets JSON + Render + Supabase**, khớp 100% với mô tả trong Chương 4 (`Content/Lược đồ hệ thống/main.tex`) và Chương 5 (`Content/Multiplayer/main.tex`).
- **Phong cách sơ đồ:** Dùng ngôn ngữ tiếng Việt mạch lạc, dễ đọc (không nhồi tên lớp/hàm mã nguồn nội bộ theo đúng quy tắc báo cáo), bố cục rõ ràng, màu sắc hài hòa; hai sơ đồ tuần tự (`06`, `07`) vẽ theo đúng chuẩn UML Sequence Diagram có các cột lifeline và khung `alt`/`opt`.
- **Phạm vi phụ trách:** Chỉ chỉnh sửa **3 sơ đồ thuộc phạm vi Multiplayer của Trần Nhật Đăng** (`04`, `06`, `07`). Tuyệt đối không đụng vào bất kỳ sơ đồ nào của Thiên Văn (`01`, `02`, `03`, `08`, `09`, `10`, `11`, `11a`, `11b`) và chưa sửa `05_class_view_ui.drawio`.

## 2. Danh sách tệp sẽ thay đổi
1. `Diagrams/drawio/04_class_network.drawio`
2. `Diagrams/drawio/06_seq_pvp_online_lobby.drawio`
3. `Diagrams/drawio/07_seq_pvp_online_move.drawio`

*(Lưu ý: Vì máy chưa có `draw.io.exe` CLI trong PATH, sau khi cập nhật xong 3 tệp `.drawio`, người dùng mở trên IDE / `app.diagrams.net` để kiểm tra trực quan và xuất lại 3 ảnh `.png` tương ứng vào `Diagrams/images/`.)*

## 3. Nội dung thiết kế chi tiết từng sơ đồ

### 3.1. `04_class_network.drawio` — Lược đồ thành phần hệ thống nhiều người chơi trực tuyến
Chia thành 3 khối tách lớp rõ ràng:
1. **Máy khách Unity (Client):**
   - Giao diện sảnh chờ, phòng đấu & màn hình trận đấu 3D.
   - Bộ kiểm tra cục bộ gợi ý nước đi (chỉ tô sáng ô hợp lệ để xem trước).
   - Bộ kết nối WebSockets (JSON) & tiếp nhận chuỗi sự kiện đưa vào hàng đợi diễn hoạt.
   - Tầng gọi HTTP API (đăng nhập OAuth 2.0, quản lý hồ sơ và kiểm tra máy chủ sẵn sàng).
2. **Dedicated Server ASP.NET Core (.NET 10 — Docker trên Render):**
   - Cổng WebSockets & Quản lý phiên (mỗi tài khoản 1 phiên duy nhất, Heartbeat 5s / Timeout 15s).
   - Bộ định tuyến bản tin JSON & Tầng HTTP API hồ sơ.
   - Quản lý phòng đấu theo hàng đợi tuần tự (đồng hồ lượt 60s, tạm dừng chờ kết nối lại 60s, tách kênh trò chuyện khán giả).
   - Lõi logic trò chơi C\# thuần dùng chung (kiểm định đội hình 12 điểm, thẩm định luật chơi, phát chuỗi sự kiện + bản sao trạng thái đầy đủ).
   - Hàng đợi ghép trận tự động theo Elo (quét 1s, biên độ ban đầu $\pm 100$, nới $+50$ sau mỗi 10s).
3. **Hệ sinh thái Supabase:**
   - Xác thực OAuth 2.0 (Google, Facebook) & kiểm định mã JWT.
   - Cơ sở dữ liệu PostgreSQL (hồ sơ người chơi, điểm Elo, kết quả trận đấu).
   - Kho lưu trữ ảnh đại diện (Storage).

### 3.2. `06_seq_pvp_online_lobby.drawio` — Lược đồ tuần tự xác thực, phòng đấu, ghép trận và khởi tạo trận
4 cột lifeline: **Người chơi A (Unity)** | **Supabase (Auth + DB)** | **Dedicated Server (ASP.NET Core)** | **Người chơi B (Unity)**
1. Đăng nhập OAuth 2.0 (Google/Facebook) → Supabase trả mã JWT.
2. Mở kết nối WebSockets kèm JWT tới Dedicated Server → Server xác thực JWT, đăng ký phiên duy nhất & bắt đầu Heartbeat (5s).
3. Khung `alt` (chọn chế độ vào phòng):
   - *Phòng tùy chỉnh:* Người chơi A tạo phòng mã 6 ký tự (cầm Trắng) → Người chơi B nhập mã vào phòng (cầm Đen); khán giả có thể vào bằng mã phòng.
   - *Ghép trận tự động:* Cả hai vào hàng đợi Đấu thường/Đấu hạng → Server đọc Elo từ Supabase, quét ghép cặp mỗi 1s ($\pm 100$, nới $+50$/10s) và phân ngẫu nhiên Trắng/Đen.
4. Cả hai gửi đội hình & xác nhận Sẵn sàng.
5. Dedicated Server kiểm định hạn mức 12 điểm bằng lõi C\# thuần, tự sinh 1–2 vật cản trung tuyến, đặt 2 quân Vua và khởi tạo bàn cờ.
6. Server phát gói bắt đầu trận (trạng thái bàn cờ ban đầu + đồng hồ 60s) → Cả hai nạp cảnh thi đấu 3D.

### 3.3. `07_seq_pvp_online_move.drawio` — Lược đồ tuần tự thực thi nước đi, đồng bộ trạng thái và kết nối lại
4 cột lifeline: **Người chơi tới lượt (Unity)** | **Dedicated Server (Phòng + Lõi C\#)** | **Đối thủ & Khán giả (Unity)** | **Supabase (PostgreSQL)**
1. Người chơi chọn quân → Bộ kiểm tra cục bộ tô sáng ô gợi ý (xem trước).
2. Gửi lệnh nước đi dạng JSON qua WebSockets lên Dedicated Server.
3. Hàng đợi tuần tự của phòng kiểm tra đúng lượt → chạy lõi logic C\# thuần thẩm định & cập nhật bàn cờ → tăng số thứ tự sự kiện → đặt lại đồng hồ lượt 60s.
4. Phát tán đồng thời **Chuỗi sự kiện chi tiết** + **Bản sao trạng thái đầy đủ (Snapshot)** + số thứ tự sự kiện cho cả hai người chơi và khán giả.
5. Các máy khách diễn hoạt tuần tự theo chuỗi sự kiện và chốt trạng thái theo Snapshot.
6. Khung `alt` — *Xử lý mất kết nối giữa trận*:
   - Rớt mạng (Timeout 15s) → Server tạm dừng phòng, bật đồng hồ chờ 60s và báo đối thủ.
   - Kết nối lại kịp trong 60s → Hủy đồng hồ chờ, đồng bộ lại Snapshot + thời gian lượt + tối đa 50 tin nhắn gần nhất để tiếp tục.
   - Quá 60s → Xử thua do ngắt kết nối.
7. Khung `opt` — *Khi ván đấu kết thúc*:
   - Server lưu kết quả trận đấu và cập nhật điểm Elo (nếu Đấu hạng) lên Supabase.

## 4. Kiểm tra tác động và cách kiểm chứng
- **Tác động:** Không chỉnh sửa bất kỳ tệp LaTeX nào hay sơ đồ thuộc phạm vi Thiên Văn.
- **Kiểm chứng:** Kiểm tra cú pháp XML hợp lệ cho cả 3 tệp `.drawio` (parse bằng `[xml]` trong PowerShell), kiểm tra không còn sót bất kỳ thuật ngữ Photon Fusion 2 cũ nào trong 3 tệp.

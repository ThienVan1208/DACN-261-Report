# Kế hoạch cập nhật phần Multiplayer sang kiến trúc Dedicated Server (Render + Supabase + WebSockets)

- **Ngày lập kế hoạch:** 2026-12-10
- **Người phụ trách:** Trần Nhật Đăng (Chủ trì phân hệ **Multiplayer** và **View Layer**)
- **Trạng thái:** Chờ người dùng duyệt trước khi chỉnh sửa bất kỳ tệp đích nào

---

## 1. Mục tiêu và phạm vi chỉnh sửa

### Mục tiêu
Cập nhật toàn bộ nội dung **Multiplayer** trong báo cáo Đồ án chuyên ngành và các sơ đồ/biểu đồ thuộc phạm vi của Nhật Đăng để phản ánh đúng thực tế triển khai hiện hành của hệ thống:
1. Ghi nhận đầy đủ lịch sử khảo sát kỹ thuật: nhóm **đã từng khảo sát và thử nghiệm hai cơ chế của Photon Fusion 2** (đồng bộ đối tượng mạng và luồng dữ liệu tin cậy), sau đó **chuyển đổi sang kiến trúc máy chủ chuyên dụng thẩm quyền toàn phần (Dedicated Server — Server-Authoritative)** viết bằng **ASP.NET Core (.NET 10)** chạy trên **Render**, giao tiếp thời gian thực bằng **WebSockets thuần (gói tin JSON)** và kết hợp **Supabase** (Auth, PostgreSQL Database và Storage).
2. Tích hợp kết quả đo thực nghiệm mới từ `benchmark_WebSockets_2026-12-10_06-26-47.csv` để đối chiếu định lượng cả **3 phương pháp** đã thử nghiệm (Photon Fusion Network Object, Photon Fusion Reliable Data và WebSockets Dedicated Server trên Render), thay biểu đồ 2 cột cũ bằng biểu đồ 3 phương pháp và bỏ 2 ảnh chụp bảng Excel thô thay bằng bảng tổng hợp chuẩn LaTeX.
3. Cập nhật thống nhất toàn bộ văn phong của phần Multiplayer theo quy tắc báo cáo đồ án trong `GEMINI.md`: **loại bỏ hoàn toàn tên lớp, tên hàm, tên tệp mã nguồn, đường dẫn, tên khóa bản tin nội bộ và tiếng lóng phát triển phần mềm**; chỉ giữ tên riêng công nghệ và giao thức chuẩn kèm diễn giải tiếng Việt mạch lạc, dễ hiểu.
4. Cập nhật 3 sơ đồ thuộc phạm vi Multiplayer (`04_class_network`, `06_seq_pvp_online_lobby`, `07_seq_pvp_online_move`) và vẽ lại biểu đồ benchmark mạng (`chart_network_benchmark.png`).

### Xác nhận phạm vi phụ trách
- Mọi chỉnh sửa trong kế hoạch này nằm **100% trong phạm vi phụ trách của Trần Nhật Đăng** (`Content/Multiplayer/main.tex`, đoạn giao diện sảnh chờ trong `Content/View Layer/main.tex`, các mục/đoạn liên quan đến Multiplayer trong các chương chung, tài liệu tham khảo mạng, 3 sơ đồ `04`, `06`, `07` và biểu đồ `chart_network_benchmark.png`).
- **Không chỉnh sửa** bất kỳ nội dung, số liệu hay sơ đồ nào thuộc vùng bất khả xâm phạm của Nguyễn Thiên Văn (Core/Logic, AI, Smart Customization và các sơ đồ `01`, `02`, `03`, `08`, `09`, `10`, `11`, `11a`, `11b`).

---

## 2. Danh sách các tệp và mục cụ thể sẽ thay đổi

### A. Tệp nội dung LaTeX
| STT | Tệp | Vị trí / Mục cụ thể | Mức độ thay đổi |
|---|---|---|---|
| 1 | `Content/Multiplayer/main.tex` | Toàn bộ Mục 5.2 (dòng 1–120) | Viết lại trọng tâm theo kiến trúc Dedicated Server (ASP.NET Core trên Render + Supabase + WebSockets), làm sạch toàn bộ văn phong mã nguồn (kể cả phần PvP Offline), cập nhật bảng so sánh & bảng số liệu thực nghiệm 3 phương pháp, bỏ 2 ảnh chụp CSV cũ |
| 2 | `Content/View Layer/main.tex` | Mục 5.3.3 — ý "Màn hình sảnh chờ trực tuyến" (dòng 32) | Cập nhật mô tả giao diện sảnh chờ (bỏ chọn khu vực Photon, bỏ tên lớp `UIPopupLobby`, phản ánh các chế độ đấu thường/đấu hạng/phòng tùy chỉnh và đăng nhập) |
| 3 | `Content/Giới thiệu/main.tex` | Dòng 8 (giới thiệu 3 mảng chính), dòng 74 (mục tiêu Multiplayer), dòng 142 (phân công trách nhiệm của Trần Nhật Đăng) | Cập nhật từ Photon Fusion 2 sang máy chủ chuyên dụng ASP.NET Core + Render + Supabase + WebSockets (giữ lại ý đã khảo sát đối chiếu Photon Fusion 2), loại bỏ tên lớp C# ở dòng 142 |
| 4 | `Content/Yêu cầu/main.tex` | Dòng 30 (US-06), dòng 59–60 (FR-08, FR-09), dòng 83 (NFR-03) | Cập nhật User Story, yêu cầu chức năng (đăng nhập, phòng mã 6 ký tự, ghép trận tự động theo Elo, khán giả vào giữa trận, đồng bộ từ máy chủ thẩm quyền, đếm giờ 60s, đầu hàng, kết nối lại 60s, trò chuyện tách kênh khán giả) và NFR-03 (độ trễ khứ hồi thấp, biến động độ trễ thấp, dung lượng bản tin gọn nhẹ ở mức vài KB và chống gian lận phía máy chủ) |
| 5 | `Content/Nghiên cứu tổng quan/main.tex` | Dòng 134, 150, 175 (cụm nhắc hệ sinh thái mạng của Unity/Godot), dòng 267 (nguyên lý thiết kế tầng mạng), toàn bộ Mục 3.3 (dòng 270–294) | Cập nhật bảng so sánh giải pháp Networking bổ sung cột **Dedicated Server (ASP.NET Core + WebSockets trên Render & Supabase)**; giải thích rõ hành trình thử nghiệm Photon Fusion 2 rồi chuyển sang Dedicated Server nhờ tái sử dụng lõi C# thuần không phụ thuộc Unity |
| 6 | `Content/Lược đồ hệ thống/main.tex` | Bảng 12 Use-case (dòng 4, 33, 35, 37, 43, 47, 49), dòng 54 (cụm nhắc mạng trong kiến trúc tổng thể), dòng 76–84 (`04_class_network`), dòng 96–115 (`06_seq_pvp_online_lobby`, `07_seq_pvp_online_move`) | Cập nhật mô tả các Use-case Multiplayer, mô tả 3 lược đồ Multiplayer tương ứng với kiến trúc mới và loại bỏ toàn bộ tên lớp/mã bản tin nội bộ trong văn bản |
| 7 | `Content/Thực nghiệm và đánh giá/main.tex` | Mục 6.2 (dòng 71–79) và chú thích hình sảnh chờ ở Mục 6.4 (dòng 130–142) | Cập nhật phân tích thực nghiệm 3 phương pháp mạng gắn với biểu đồ 3 cột mới; cập nhật chú thích hình sảnh chờ (sẵn sàng thay tệp ảnh giao diện sảnh chờ mới khi Nhật Đăng gửi) |
| 8 | `Content/Tiến độ và kế hoạch/main.tex` | Chỉ các ý Multiplayer trong Bảng 15 tuần (Tuần 3, 4, 5, 12, 15), dòng 64 (đóng góp của Trần Nhật Đăng), dòng 70 (tóm tắt mảng mạng), dòng 74–75 (Hạn chế 1 & 2), dòng 106–110 (Pha 2.1, 2.2, 2.3) | Cập nhật trung thực những hạng mục Multiplayer đã hoàn thành ở GĐ1 (Dedicated Server thẩm quyền, Supabase Auth/DB/Storage, Matchmaking + Elo, Turn Timer, Đầu hàng, Reconnect 60s, Chat) và chỉ giữ lại các phần thực sự chuyển sang GĐ2 (Rematch, cầu hòa, API/UI lưu đội hình đám mây, API/UI lịch sử đấu & bảng xếp hạng, bạn bè, lưu log chat, nâng cấp hạ tầng xóa cold-start Render Free Tier) |
| 9 | `Content/Tài liệu tham khảo/main.tex` | Giữ `\bibitem{photon_fusion}`, bổ sung tài liệu tham khảo mạng mới | Thêm nguồn chính thức cho ASP.NET Core WebSockets (.NET), giao thức WebSocket (RFC 6455), Supabase và Render |

### B. Sơ đồ và biểu đồ (thuộc phạm vi Nhật Đăng)
| STT | Tệp đích | Thay đổi dự kiến |
|---|---|---|
| 1 | `Diagrams/drawio/04_class_network.drawio` và `Diagrams/images/04_class_network.png` | Thiết kế lại sơ đồ kiến trúc/lớp hệ thống Multiplayer theo 3 vùng trực quan (đồng bộ phong cách màu/bo góc của `03` và `05`): **Máy khách Unity** (giao tiếp WebSockets, xem trước nước đi cục bộ, nhận sự kiện và đồng bộ lại trạng thái), **Máy chủ chuyên dụng ASP.NET Core trên Render** (định tuyến WebSockets, kiểm tra nhịp sống, quản lý phòng và hàng đợi xử lý tuần tự, tái sử dụng lõi C# thuần, hàng đợi ghép trận Elo, dịch vụ trò chuyện và API hồ sơ), **Dịch vụ Supabase** (xác thực JWT/JWKS, PostgreSQL lưu hồ sơ/trận đấu và lưu trữ ảnh đại diện) |
| 2 | `Diagrams/drawio/06_seq_pvp_online_lobby.drawio` và `Diagrams/images/06_seq_pvp_online_lobby.png` | Cập nhật lược đồ tuần tự luồng xác thực Supabase → kết nối WebSockets → hai nhánh vào trận (Phòng tùy chỉnh mã 6 ký tự / Ghép trận tự động theo Elo) + Khán giả → gửi đội hình để máy chủ kiểm định → sẵn sàng và máy chủ sinh vật cản/khởi tạo trận đấu |
| 3 | `Diagrams/drawio/07_seq_pvp_online_move.drawio` và `Diagrams/images/07_seq_pvp_online_move.png` | Cập nhật lược đồ tuần tự luồng đánh một nước đi theo mô hình thẩm quyền máy chủ: người chơi chọn ô (xem trước cục bộ) → gửi lệnh JSON qua WebSockets → hàng đợi tuần tự trong phòng kiểm tra đúng lượt và thực thi trên lõi C# tại máy chủ → đặt lại đồng hồ 60s → phát tán chuỗi sự kiện kèm ảnh chụp đầy đủ trạng thái bàn cờ cho Trắng, Đen và Khán giả → máy khách đối chiếu và diễn hoạt; kèm nhánh ngoại lệ hết giờ / kết nối lại trong 60s |
| 4 | `Diagrams/images/chart_network_benchmark.png` | Vẽ lại biểu đồ định lượng 300 DPI so sánh **3 phương pháp** (`Photon Fusion Network Object`, `Photon Fusion Reliable Data`, `Dedicated Server WebSockets`) gồm 3 chỉ số trực quan: **Độ trễ trung bình (Avg RTT)**, **Biến động độ trễ (Jitter)** và **Tổng dung lượng truyền tải (10 lần thăm dò)** |

---

## 3. Nội dung thay đổi dự kiến và lý do kỹ thuật / báo cáo

### 3.1. Lý do kỹ thuật cho việc chuyển đổi kiến trúc (trình bày trong Chương 3 & Chương 5)
1. **Tái sử dụng trực tiếp lõi C\# thuần để đạt thẩm quyền toàn phần phía máy chủ (Server-Authoritative):** Ở thử nghiệm đầu với Photon Fusion 2 (chế độ chia sẻ phòng), máy khách vẫn tự chạy logic trò chơi nên khó chống gian lận và dễ lệch trạng thái. Nhờ kiến trúc tách biệt logic khỏi đồ họa đã xây dựng ngay từ đầu, toàn bộ khối logic trò chơi (trạng thái bàn cờ, kiểm định đội hình, kiểm định nước đi, xử lý sự kiện) hoàn toàn không phụ thuộc Unity nên có thể đưa trực tiếp lên máy chủ ASP.NET Core (.NET 10) để kiểm soát tập trung mọi luật chơi, đồng hồ lượt, kết quả ván và điểm Elo.
2. **Tích hợp đồng bộ tài khoản, hồ sơ, ghép trận Elo và lưu trữ bền vững qua Supabase:** Photon Fusion không cung cấp sẵn hạ tầng xác thực tài khoản và cơ sở dữ liệu. Kết hợp ASP.NET Core với ba dịch vụ của Supabase (Auth dùng OAuth 2.0 PKCE + JWT/JWKS, PostgreSQL lưu hồ sơ người chơi/Elo/kết quả trận đấu, và Storage lưu ảnh đại diện PNG/WebP tối đa 512 KB) giải quyết trọn gói luồng sản phẩm trực tuyến.
3. **Chủ động vòng đời phòng, kết nối lại và không phụ thuộc nền tảng đóng:** Tự quản lý máy trạng thái phòng (tạm dừng và chờ kết nối lại 60 giây, đồng bộ toàn bộ trạng thái bàn cờ cùng 50 tin nhắn gần nhất, ép duy nhất một phiên đăng nhập mỗi tài khoản, phòng chat tách riêng khán giả), đóng gói bằng Docker trên chuẩn WebSockets thuần để tránh giới hạn số người dùng đồng thời (CCU) của dịch vụ đóng và dễ di chuyển sang hạ tầng khác về sau.
4. **Độ trễ và độ ổn định vượt trội (kèm đánh giá trung thực các đánh đổi):**
   - Thử nghiệm 10 lần thăm dò thực tế cho thấy WebSockets trên máy chủ chuyên dụng đạt độ trễ và độ ổn định tốt nhất.
   - Đánh đổi minh bạch: (i) khung bản tin JSON qua WebSockets tốn dung lượng hơn luồng nhị phân 4-byte của Photon nhưng vẫn rất nhỏ (chỉ khoảng 1,5 KB cho 10 gói thăm dò, không đáng kể với game theo lượt); (ii) trên gói miễn phí của Render hiện tại, máy chủ tự ngủ sau 15 phút không có truy cập và cần 30–60 giây khởi động nguội (được giảm thiểu bằng tín hiệu đánh thức sớm qua điểm kiểm tra tình trạng máy chủ, và sẽ nâng cấp lên hạ tầng chạy thường trực ở Giai đoạn 2).

### 3.2. Cấu trúc nội dung mới của `Content/Multiplayer/main.tex` (Mục 5.2)
1. **Chế độ đấu hai người trên cùng máy (PvP Offline):** Giữ nguyên tinh thần kỹ thuật (nạp đội hình độc lập 12 điểm cho từng phe, tự động xoay bàn cờ $180^\circ$ sau mỗi lượt) nhưng viết lại hoàn toàn bằng văn phong báo cáo tiếng Việt, bỏ toàn bộ tên lớp/sự kiện mã nguồn.
2. **Kiến trúc máy chủ chuyên dụng thẩm quyền toàn phần (ASP.NET Core trên Render):**
   - Tái sử dụng trực tiếp khối logic C\# thuần không phụ thuộc Unity trên máy chủ.
   - Hàng đợi xử lý lệnh tuần tự cho từng phòng đấu để loại bỏ xung đột khi hai bên gửi thao tác đồng thời.
   - Quy trình xử lý một nước đi: máy khách chỉ kiểm tra cục bộ để tô sáng gợi ý; máy chủ kiểm tra đúng lượt, kiểm định và thực thi luật chơi, tăng số thứ tự sự kiện, rồi phát tán chuỗi sự kiện kèm ảnh chụp đầy đủ trạng thái bàn cờ để máy khách hiển thị và đối chiếu chống lệch trạng thái.
3. **Quản lý phiên kết nối, phòng đấu, ghép trận và các cơ chế ổn định ván đấu:**
   - Giao tiếp thời gian thực bằng WebSockets thuần với bản tin JSON, kiểm tra nhịp sống định kỳ (5 giây/lần, quá hạn 15 giây), ngăn đăng nhập trùng phiên và làm mới mã xác thực.
   - Tạo/vào phòng tùy chỉnh bằng mã 6 ký tự (chủ phòng cầm Trắng, người vào sau cầm Đen; ghi nhận trung thực phòng tùy chỉnh hiện chưa có nút đổi vai Trắng/Đen trong phòng chờ) và hỗ trợ vào làm khán giả kể cả khi trận đang diễn ra (nhận ngay gói đồng bộ toàn trạng thái).
   - Ghép trận tự động cho Đấu thường và Đấu hạng: đọc điểm Elo trực tiếp từ cơ sở dữ liệu phía máy chủ, quét ghép mỗi 1 giây với biên độ ban đầu $\pm 100$ Elo và nới rộng $+50$ Elo sau mỗi 10 giây chờ; phân chia ngẫu nhiên phe Trắng/Đen.
   - Đồng bộ đội hình và sẵn sàng (máy chủ tự kiểm định hạn mức 12 điểm, sinh vật cản trung tuyến và khởi tạo bàn cờ), bộ đếm thời gian lượt 60 giây trên máy chủ (hết giờ tự động bỏ lượt nếu còn lượt bỏ hoặc đang ở giai đoạn đòn bồi Surge, hết quyền bỏ lượt thì xử thua), đầu hàng chủ động (và rời phòng giữa trận tính là đầu hàng), cơ chế kết nối lại với thời gian chờ 60 giây kèm đồng bộ toàn bộ trạng thái, và hệ thống trò chuyện trong phòng (giới hạn 250 ký tự, 5 tin/10 giây, lưu vòng 50 tin gần nhất, tách riêng kênh khán giả).
4. **Tích hợp hạ tầng tài khoản và lưu trữ trên Supabase:**
   - Ba dịch vụ đang vận hành thực tế: **Supabase Auth** (đăng nhập Google/Facebook theo OAuth 2.0 PKCE, xác thực JWT bằng khóa công khai lưu đệm 15 phút), **Supabase Database — PostgreSQL** (tự khởi tạo lược đồ bảng khi chạy máy chủ; quản lý hồ sơ người chơi, cập nhật thắng/thua/hòa và tính điểm Elo hệ số $K=32$ cho trận Đấu hạng; tự động lưu kết quả từng trận đấu), và **Supabase Storage** (lưu ảnh đại diện PNG/WebP tối đa 512 KB).
   - Phân tách minh bạch các hạng mục đã tạo sẵn bảng/chỉ mục dữ liệu nhưng chuyển sang hoàn thiện giao diện và API đọc ở Giai đoạn 2: lưu đội hình trên đám mây, xem lịch sử đấu và bảng xếp hạng toàn cục, đấu lại, cầu hòa và lưu lịch sử trò chuyện lâu dài.
5. **So sánh kiến trúc và đánh giá thực nghiệm 3 phương án mạng:**
   - Bảng so sánh kiến trúc 3 phương án (Photon Fusion Network Object, Photon Fusion Reliable Data, Dedicated Server WebSockets + Supabase).
   - Bảng tổng hợp số liệu thực nghiệm chuẩn LaTeX từ 3 tệp đo thực tế (10 lần thăm dò mỗi phương pháp):

| Chỉ số đo lường (10 lần thăm dò) | Photon Fusion — Network Object | Photon Fusion — Reliable Data | Dedicated Server — WebSockets (Render) |
|---|---:|---:|---:|
| Số gói thăm dò hợp lệ | 10 / 10 | 10 / 10 | 10 / 10 |
| Độ trễ nhỏ nhất (Min RTT) | 157 ms | 512 ms | **72 ms** |
| Độ trễ trung bình (Avg RTT) | 194,60 ms | 728,80 ms | **75,80 ms** |
| Độ trễ lớn nhất (Max RTT) | 201 ms | 1.234 ms | **85 ms** |
| Phân vị P50 / P90 / P99 | 199 / 200 / 201 ms | 841 / 856 / 1.234 ms | **74 / 81 / 85 ms** |
| Biến động độ trễ (Jitter) | 5,89 ms | 271,11 ms | **4,78 ms** |
| Tổng dung lượng truyền tải | 320 bytes | **70 bytes** | 1.472 bytes |

### 3.3. Quy trình phản biện văn phong bắt buộc
- Trước khi chốt các đoạn viết mới và sửa đổi trong báo cáo, Agent sẽ tạo subagent **`CS Lecturer Reviewer`** (đóng vai giảng viên Khoa học máy tính chưa biết gì về dự án, chỉ đọc văn bản báo cáo kèm ngữ cảnh liên quan) để phản biện theo 4 tiêu chí: độ dễ hiểu, văn phong không dính mã nguồn, tính nhất quán giữa các chương và các câu hỏi phản biện hội đồng tiềm năng; sau đó chỉnh sửa dứt điểm mọi góp ý trước khi hoàn tất bản cuối.

---

## 4. Kiểm tra tác động sang các phần khác và cách kiểm chứng

### 4.1. Đảm bảo không xâm phạm vùng bất khả xâm phạm của Thiên Văn
- Tuyệt đối giữ nguyên: `Content/Core và AI/main.tex`, các mục AI và Smart Customization trong Chương 1, 2, 3, 6, 7, cùng toàn bộ sơ đồ `01`, `02`, `03`, `08`, `09`, `10`, `11`, `11a`, `11b` và `chart_roadmap_gantt.png`.
- **Điểm cần Nhật Đăng lưu ý và xác nhận (ngoài phạm vi tự động sửa):** Qua kiểm tra ảnh hiện có, có **3 hình ảnh thuộc vùng bất khả xâm phạm / dùng chung** hiện vẫn còn nhãn chữ cũ nhắc đến Photon:
  1. `Diagrams/images/01_usecase_overview.png`: đang ghi `UC04: Chọn khu vực máy chủ (Photon Region)`, `UC05: ... (Photon GameMode.Shared)`, `UC09: Đấu PvP Online (Photon Fusion)`, `UC11: ... (Hoàn thiện GĐ2)`.
  2. `Diagrams/images/02_architecture_hexagonal.png`: ô bên trái đang ghi `Tầng mạng trực tuyến (Photon Fusion Shared)`.
  3. `Diagrams/images/chart_roadmap_gantt.png`: các thanh công việc ghi `GĐ1-T3: Photon Fusion Reliable Data & Lobby`, `GĐ2-T1: Auth...`, `GĐ2-T2: Reconnect/Timeout, Matchmaking & Elo Ranking`.
  - **Phương án mặc định trong kế hoạch này:** **KHÔNG đụng** vào 3 hình này để tuân thủ nghiêm quy tắc vùng bất khả xâm phạm của Thiên Văn; chỉ ghi chú lại để bạn phối hợp với Thiên Văn cập nhật đồng bộ (hoặc chỉ chỉnh sửa phần nhãn Multiplayer trên `01`/`02` nếu bạn ra mệnh lệnh ngoại lệ rõ ràng khi duyệt kế hoạch).
  - **Lưu ý riêng cho bảng Use-case ở Chương 4 (`Content/Lược đồ hệ thống/main.tex`):** Nếu `01_usecase_overview.png` chưa được sửa ngay, mã UC04–UC12 trong bảng vẫn cần khớp tên gọi với hình hoặc ghi chú chuyển tiếp hợp lý để tránh lệch giữa hình và bảng khi hội đồng đọc. Bạn vui lòng xác nhận khi duyệt kế hoạch xem muốn (a) giữ mã UC04 là *Đăng nhập và quản lý phiên trực tuyến* (và cấp ngoại lệ cập nhật nhãn Multiplayer trên `01`/`02`), hay (b) giữ nguyên hình `01`/`02` và ghi chú trong văn bản.
- **Ảnh chụp màn hình sảnh chờ mới (`ui_lobby_custom.png`, `ui_lobby_online_ready.png`):** Kế hoạch sẽ cập nhật chú thích hình trước; khi bạn cung cấp ảnh chụp giao diện sảnh chờ mới, mình sẽ thay ảnh ngay trong bước thực thi.

### 4.2. Cách kiểm chứng sau khi sửa
1. **Rà soát văn phong & phản biện hội đồng:** Chạy subagent `CS Lecturer Reviewer` kiểm duyệt toàn bộ các đoạn văn bản đã sửa/viết mới, kiểm tra không còn sót tên lớp, tên tệp mã nguồn, tên khóa bản tin hay thuật ngữ Photon mâu thuẫn.
2. **Kiểm tra chéo số liệu và tham chiếu:** Đối chiếu thống nhất toàn bộ số liệu RTT (`75,80 ms`, `194,60 ms`, `728,80 ms`), Jitter (`4,78 ms`, `5,89 ms`, `271,11 ms`), dung lượng (`1.472 bytes`, `320 bytes`, `70 bytes`) giữa Chương 2, Chương 5, Chương 6, Chương 7 và biểu đồ `chart_network_benchmark.png`.
3. **Kiểm tra trực quan sơ đồ và biểu đồ:** Mở đọc trực tiếp ảnh xuất ra (`04_class_network.png`, `06_seq_pvp_online_lobby.png`, `07_seq_pvp_online_move.png`, `chart_network_benchmark.png`) để kiểm tra không bị cắt chữ, chồng lấn mũi tên hay mờ nét.
4. **Biên dịch kiểm chứng LaTeX:** Chạy biên dịch `xelatex` hai lượt cho `main.tex` để xác nhận không có lỗi cú pháp, không có cảnh báo thiếu tham chiếu (`??`), không tràn lề bảng biểu.
5. **Kiểm tra phạm vi `git diff`:** Chạy `git status` và `git diff --stat` để xác nhận tuyệt đối không có tệp nào thuộc vùng bất khả xâm phạm của Thiên Văn bị thay đổi ngoài ý muốn.

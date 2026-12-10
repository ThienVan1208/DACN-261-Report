# Kế hoạch cập nhật báo cáo: Chuyển hướng Multiplayer sang Dedicated Server (C# ASP.NET Core + Render)

## 1. Mục tiêu và định hướng chuyển đổi

- **Kịch bản trình bày đã chốt — Kịch bản B (Tiến hóa theo mốc thời gian):**
  - Ghi nhận quá trình nhóm **đã khảo sát, thử nghiệm bản mẫu và đo đạc thực nghiệm** trên **Photon Fusion 2 (`GameMode.Shared` + `Reliable Data Stream`)** trong giai đoạn đầu (tận dụng các kết quả đo đạc đã có làm cơ sở khoa học).
  - Sau quá trình kiểm chứng, nhóm quyết định **chuyển hướng sang Dedicated Server viết bằng C# ASP.NET Core và triển khai (host) trên Render** làm kiến trúc Multiplayer chính thức để khắc phục các giới hạn của mô hình BaaS/Shared Mode và phục vụ định hướng dài hạn.
- **Lợi thế cần làm nổi bật cho hướng Dedicated Server (C# ASP.NET Core + Render):**
  - Tái sử dụng cùng hệ sinh thái ngôn ngữ **C#** với Unity Client (có thể chia sẻ chung mô hình dữ liệu / luật chơi cốt lõi nếu chạy Authoritative Server).
  - Chủ động kiểm soát toàn bộ luồng phòng chơi, thẩm định nước đi phía máy chủ (chống gian lận), quản lý phiên/tái kết nối và dễ mở rộng sang cơ sở dữ liệu, tài khoản, ghép trận, Elo.
  - Không bị ràng buộc bởi giới hạn gói miễn phí (20 CCU) hay phụ thuộc nhà cung cấp (vendor lock-in) như Photon Cloud; dễ triển khai nhanh và kiểm soát chi phí trên Render (nhờ ASP.NET Core chạy đa nền tảng trên Linux/Docker).

---

## 2. Các điểm cần xác nhận trước khi bắt đầu chỉnh sửa

> [!IMPORTANT]
> **Đã chốt:**
> - **Kịch bản B** (trình bày theo dòng tiến hóa: thử nghiệm mẫu trên Photon Fusion → chuyển hướng sang Dedicated Server C# ASP.NET Core trên Render).
> - **Phạm vi quyền sửa:** Người dùng là **Trần Nhật Đăng** (chủ trì Multiplayer và View Layer), đã cập nhật `GEMINI.md` cho phép chỉnh sửa toàn bộ nội dung và sơ đồ thuộc phạm vi Multiplayer/View Layer (giữ nguyên vùng Core/AI/SC của Thiên Văn).
> - **Trạng thái hiện thực:** **Đã hoàn thành Dedicated Server** (C# ASP.NET Core triển khai trên Render) — các chương báo cáo sẽ trình bày ở thì đã hoàn thành thực tế.
>
> **Còn cần xác nhận thêm** để mô tả chính xác kiến trúc và số liệu:

1. **Chi tiết kỹ thuật thực tế của Dedicated Server (ASP.NET Core + Render):**
   - **Giao thức giao tiếp Client–Server:** Dùng **SignalR**, **WebSocket thuần**, **gRPC** hay **REST API + WebSocket**?
   - **Mức độ thẩm quyền (Authority):** Máy chủ chạy trực tiếp khối logic cốt lõi C# để thẩm định nước đi (**Authoritative Server**) hay chỉ đóng vai trò điều phối phòng & chuyển tiếp bản tin (**Relay / Room Server**)?
   - **Định dạng dữ liệu trao đổi:** JSON, MessagePack hay gói tin nhị phân (binary)?
   - **Quản lý phòng & vai trò:** Vẫn giữ mô hình Tạo/Vào phòng bằng mã + 3 vai trò (Trắng, Đen, Khán giả) hay có thay đổi? Đã bỏ tính năng chọn *Region* trên giao diện sảnh chờ chưa?
   - **Hạ tầng Render:** Dùng gói nào (Free / Starter / Standard), có cơ chế xử lý *cold start* hay *health check* không, triển khai bằng Docker hay .NET buildpack?
2. **Dữ liệu thực nghiệm & hình ảnh:**
   - Theo Kịch bản B, các biểu đồ/log đo đạc Photon Fusion cũ (`networkobjectbench.png`, `reliabledatabench.png`, `chart_network_benchmark.png`) có thể **giữ gọn** ở vai trò bằng chứng thực nghiệm của giai đoạn thử nghiệm mẫu đầu tiên.
   - Đã có số liệu đo đạc / kiểm thử mới (RTT, tải phòng, đồng bộ) hoặc ảnh chụp sảnh chờ mới cho Dedicated Server trên Render để bổ sung song song chưa?

---

## 3. Kế hoạch chỉnh sửa chi tiết theo từng tệp nội dung (`.tex`)

### Bước 1: Nghiên cứu tổng quan & Tài liệu tham khảo (Xác lập nền tảng so sánh)
- **[Content/Nghiên cứu tổng quan/main.tex](file:///D:/DH/HK261/DACN-261-Report/Content/Nghi%C3%AAn%20c%E1%BB%A9u%20t%E1%BB%95ng%20quan/main.tex)**
  - **L134, L150, L175 (So sánh Game Engine):** Bỏ câu khẳng định Unity được chọn vì "tích hợp mượt mà với Photon Fusion 2 / Photon Cloud"; điều chỉnh sang lợi thế dùng chung ngôn ngữ **C#** giúp đồng bộ dễ dàng với máy chủ chuyên dụng viết bằng **ASP.NET Core**.
  - **L270–L293 (Bảng `tab:net_solutions` và Kết luận lựa chọn):**
    - Mở rộng bảng so sánh các giải pháp Networking thành 4 phương án: **Unity NGO**, **Mirror Networking**, **Photon Fusion 2** *(phương án đã cân nhắc)* và **Dedicated Server tự xây dựng (C# ASP.NET Core + Render)** *(phương án lựa chọn)*.
    - Bổ sung tiêu chí so sánh phản ánh đúng lý do chuyển hướng: *Kiểm soát logic phía máy chủ (chống gian lận)*, *Khả năng tái sử dụng mã nguồn C#*, *Chi phí & giới hạn CCU / phụ thuộc nhà cung cấp*, *Khả năng mở rộng sang tài khoản, cơ sở dữ liệu và đấu hạng*.
    - Viết lại đoạn **Kết luận lựa chọn**: giải thích rõ vì sao Photon Fusion 2 từng là ứng viên sáng giá nhưng nhóm quyết định chuyển sang **Dedicated Server C# ASP.NET Core triển khai trên Render**.
- **[Content/Tài liệu tham khảo/main.tex](file:///D:/DH/HK261/DACN-261-Report/Content/T%C3%A0i%20li%E1%BB%87u%20tham%20kh%E1%BA%A3o/main.tex)**
  - **Giữ lại** `\bibitem{photon_fusion}` (L6–L7) để trích dẫn ở phần phương án đã cân nhắc.
  - **Bổ sung** tài liệu tham khảo chính thức cho **Microsoft ASP.NET Core** (và SignalR/WebSocket tùy giao thức chốt) và **Render Cloud Platform**.

### Bước 2: Giới thiệu, Yêu cầu và View Layer (Đồng bộ mô tả tổng thể)
- **[Content/Giới thiệu/main.tex](file:///D:/DH/HK261/DACN-261-Report/Content/Gi%E1%BB%9Bi%20thi%E1%BB%87u/main.tex)**
  - **L8:** Đổi "tích hợp chế độ đối kháng trực tuyến qua Photon Fusion 2" thành "tích hợp chế độ đối kháng trực tuyến qua máy chủ chuyên dụng (Dedicated Server) viết bằng C# ASP.NET Core triển khai trên Render".
  - **L74:** Cập nhật mục tiêu/kết quả Multiplayer theo kiến trúc Dedicated Server (có thể ghi ngắn đã khảo sát các giải pháp như Photon Fusion trước khi chốt Dedicated Server).
  - **L142:** Cập nhật mô tả nhiệm vụ của thành viên Trần Nhật Đăng theo kiến trúc server mới.
- **[Content/Yêu cầu/main.tex](file:///D:/DH/HK261/DACN-261-Report/Content/Y%C3%AAu%20c%E1%BA%A7u/main.tex)**
  - **L59–L60 (`FR-08`, `FR-09`):** Bỏ yêu cầu chọn "khu vực máy chủ Photon", `GameMode.Shared` và "Host – Shared Mode Master Client". Viết lại theo mô hình Client kết nối tới **Dedicated Server trên Render**, máy chủ quản lý phòng, phân vai (Trắng/Đen/Khán giả), khởi tạo trận đấu và đồng bộ nước đi.
- **[Content/View Layer/main.tex](file:///D:/DH/HK261/DACN-261-Report/Content/View%20Layer/main.tex)**
  - **L32:** Cập nhật mô tả màn hình sảnh chờ trực tuyến (gỡ chi tiết "chọn khu vực máy chủ Photon" nếu UI mới không còn mục chọn Region).

### Bước 3: Kiến trúc hệ thống & Chương Multiplayer (Cập nhật thiết kế cốt lõi)
- **[Content/Lược đồ hệ thống/main.tex](file:///D:/DH/HK261/DACN-261-Report/Content/L%C6%B0%E1%BB%A3c%20%C4%91%E1%BB%93%20h%E1%BB%87%20th%E1%BB%91ng/main.tex)**
  - **L31 (Bảng đặc tả UC05–UC06):** Viết lại luồng Tạo/Vào phòng Online theo giao tiếp Client ↔ ASP.NET Core Dedicated Server trên Render (bỏ Photon Region, `GameMode.Shared`, Photon Cloud).
  - **L38 (Kiến trúc Hexagonal):** Thay "kết nối mạng Photon Fusion" bằng "kết nối mạng tới máy chủ chuyên dụng (Dedicated Server)".
  - **L60–L66 (Lược đồ lớp Multiplayer):** Cập nhật tiêu đề, đoạn giải thích và caption hình theo kiến trúc lớp mới giữa Unity Client và ASP.NET Core Server.
  - **L82, L92 (Lược đồ tuần tự Lobby & Move):** Cập nhật luồng trao đổi bản tin giữa Client 1 – Dedicated Server (ASP.NET Core / Render) – Client 2 (thay cho Host Shared Mode Master Client – Photon Cloud – Client).
- **[Content/Multiplayer/main.tex](file:///D:/DH/HK261/DACN-261-Report/Content/Multiplayer/main.tex)**
  - **L3:** Cập nhật giới thiệu hai chế độ thành **PvP Offline (Hotseat)** và **PvP Online (Dedicated Server ASP.NET Core trên Render)**.
  - **L12–L23:** Viết lại phần kiến trúc phòng chơi và quản lý phiên trực tuyến theo mô hình Dedicated Server (quản lý phòng trên server, phân vai, khởi tạo trận đấu, đồng bộ trạng thái).
  - **L25–L62:** Cập nhật bảng giao thức bản tin / API trao đổi giữa Unity Client và ASP.NET Core Server theo cài đặt thực tế.
  - **L64–L120 (Theo Kịch bản B đã chốt):** Giữ gọn mục so sánh `Fusion Network Object vs Fusion Reliable Data` cùng kết quả đo đạc ở vai trò **khảo sát & kiểm chứng tiền khả thi ban đầu** (giải thích bài học rút ra về giao thức gọn nhẹ tách khỏi `GameObject`), đồng thời bổ sung/chuyển trọng tâm sang mục **thiết kế và chuyển đổi sang Dedicated Server ASP.NET Core trên Render**.

### Bước 4: Thực nghiệm, Tiến độ và Kế hoạch (Đồng bộ số liệu và lộ trình)
- **[Content/Thực nghiệm và đánh giá/main.tex](file:///D:/DH/HK261/DACN-261-Report/Content/Th%E1%BB%B1c%20nghi%E1%BB%87m%20v%C3%A0%20%C4%91%C3%A1nh%20gi%C3%A1/main.tex)**
  - **L71–L77:** Cập nhật tiểu mục *Đánh giá thực nghiệm hệ thống Multiplayer* sang đánh giá Dedicated Server trên Render (độ trễ RTT, dung lượng bản tin, độ ổn định phòng chơi/đồng bộ nước đi, hành vi cold start nếu có).
  - **L133:** Cập nhật caption ảnh sảnh chờ PvP Online (gỡ chữ "chọn khu vực Photon").
- **[Content/Tiến độ và kế hoạch/main.tex](file:///D:/DH/HK261/DACN-261-Report/Content/Ti%E1%BA%BFn%20%C4%91%E1%BB%99%20v%C3%A0%20k%E1%BA%BF%20ho%E1%BA%A1ch/main.tex)**
  - **L24, L26 (Bảng tiến độ Tuần 3–4):** Cập nhật kết quả khảo sát Photon và chuyển sang hiện thực Dedicated Server ASP.NET Core + Render.
  - **L64 (Bảng đóng góp thành viên):** Cập nhật phần công việc của Trần Nhật Đăng cho khớp với thực tế mới.
  - **L70 (Đánh giá chung):** Cập nhật câu tổng kết mảng Multiplayer.
  - **L74, L108 (Hạn chế & Kế hoạch Giai đoạn 2):** Điều chỉnh các ý liên quan đến "nâng cấp lên Authoritative Server / cơ sở dữ liệu đám mây" cho khớp với việc dự án đã có sẵn nền tảng ASP.NET Core trên Render.

---

## 4. Kế hoạch cập nhật sơ đồ và hình ảnh

### Nhóm 1: Sơ đồ tổng thể (bắt buộc cập nhật đồng bộ)
- **[Diagrams/drawio/01_usecase_overview.drawio](file:///D:/DH/HK261/DACN-261-Report/Diagrams/drawio/01_usecase_overview.drawio)**
  - Cập nhật `UC04` (bỏ/đổi *Chọn khu vực máy chủ Photon Region* nếu không còn), `UC05` (bỏ *Photon GameMode.Shared*), `UC09` (đổi *Photon Fusion* thành *Dedicated Server ASP.NET Core*).
- **[Diagrams/drawio/02_architecture_hexagonal.drawio](file:///D:/DH/HK261/DACN-261-Report/Diagrams/drawio/02_architecture_hexagonal.drawio)**
  - Đổi khối *Tầng mạng trực tuyến (Photon Fusion Shared)* thành *Tầng mạng trực tuyến (ASP.NET Core Dedicated Server)*.
- **[Diagrams/drawio/ConvergenceChess_All_Diagrams.drawio](file:///D:/DH/HK261/DACN-261-Report/Diagrams/drawio/ConvergenceChess_All_Diagrams.drawio)**
  - Đồng bộ lại 2 tab tương ứng, xuất ảnh PNG 300 DPI vào `Diagrams/images/` và cập nhật lại tệp gộp trên Google Drive (giữ nguyên link Draw.io cố định theo `GEMINI.md`).

### Nhóm 2: Sơ đồ chuyên mục Multiplayer (cập nhật khi có xác nhận và thiết kế lớp mới)
- **[Diagrams/drawio/04_class_network.drawio](file:///D:/DH/HK261/DACN-261-Report/Diagrams/drawio/04_class_network.drawio)**: Vẽ lại kiến trúc lớp Client–Server ASP.NET Core.
- **[Diagrams/drawio/06_seq_pvp_online_lobby.drawio](file:///D:/DH/HK261/DACN-261-Report/Diagrams/drawio/06_seq_pvp_online_lobby.drawio)**: Cập nhật luồng tạo/vào phòng qua Dedicated Server trên Render.
- **[Diagrams/drawio/07_seq_pvp_online_move.drawio](file:///D:/DH/HK261/DACN-261-Report/Diagrams/drawio/07_seq_pvp_online_move.drawio)**: Cập nhật luồng gửi/thẩm định/phát tán nước đi qua Dedicated Server.
- *(Tùy chọn)* Dọn hoặc đồng bộ các tệp `.puml` cũ trong `Diagrams/puml/` nếu còn lưu trữ tham chiếu.

---

## 5. Quy trình kiểm tra chất lượng trước khi hoàn tất

1. **Rà soát văn phong báo cáo đồ án:** Đảm bảo các chương ngoài Multiplayer không dùng văn phong tài liệu mã nguồn (không đưa tên tệp, tên lớp/hàm/biến nội bộ, tiếng lóng lập trình).
2. **Phản biện bằng subagent `CS Lecturer Reviewer`:** Sau khi soạn nháp từng cụm chỉnh sửa, gửi qua subagent đóng vai giảng viên Khoa học máy tính để kiểm tra:
   - Độ dễ hiểu của lập luận chuyển từ Photon Fusion sang ASP.NET Core + Render.
   - Tính nhất quán giữa các chương (Giới thiệu ↔ Nghiên cứu tổng quan ↔ Yêu cầu ↔ Lược đồ ↔ Multiplayer ↔ Thực nghiệm ↔ Tiến độ).
   - Chuẩn bị trước cho các câu hỏi phản biện hội đồng (độ trễ khi host trên Render, cold start, xử lý đồng thời nhiều phòng, chi phí vận hành, lý do không dùng BaaS như Photon/Unity Relay).
3. **Kiểm tra chéo & biên dịch LaTeX:** Tìm lại toàn bộ từ khóa `Photon`, `Fusion`, `GameMode.Shared`, `NetworkRunner`, `ReliableData` để chắc chắn chỉ còn xuất hiện đúng ở vị trí *phương án đã khảo sát*; biên dịch `main.tex` ra PDF và kiểm tra lỗi tham chiếu (`\ref`, `\cite`).

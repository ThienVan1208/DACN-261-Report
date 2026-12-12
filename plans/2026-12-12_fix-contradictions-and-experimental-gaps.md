# Kế hoạch sửa các mâu thuẫn nội tại và chuẩn hóa phần thực nghiệm trong báo cáo

- **Ngày lập kế hoạch:** 2026-12-12
- **Phạm vi thực hiện:** Cả hai mảng (Core/AI/Smart Customization/Hình 8, 9 và Yêu cầu/Multiplayer/View Layer/Tiến độ) theo xác nhận trực tiếp của người dùng; đối chiếu đồng bộ với lịch sử git phần Multiplayer do Trần Nhật Đăng phụ trách (`WebSocketOnlineSessionManager`, `ServerConfig`, `UISpectatorOverlay`, `UIGraveyardPanel`, `UIPopupSettings`, các commit ngày 27/11 và chuỗi kế hoạch 10--12/12).
- **Trạng thái:** Chờ người dùng duyệt trước khi chỉnh sửa các tệp đích (`.tex`, `.drawio`, `.png`).

---

## 1. Mục tiêu và phạm vi chỉnh sửa

Khắc phục triệt để toàn bộ $4$ nhóm mâu thuẫn nội tại và $3$ nhóm lỗ hổng diễn giải thực nghiệm đã rà soát, bảo đảm nhất quán từ Chương 2 (Yêu cầu), Chương 4 (Lược đồ hệ thống), Chương 5 (Core/AI, Multiplayer, View Layer), Chương 6 (Thực nghiệm và đánh giá) đến Chương 7 (Tiến độ và kế hoạch), tuân thủ văn phong báo cáo đồ án và đã qua phản biện của subagent `CS Lecturer Reviewer`.

---

## 2. Danh sách tệp và mục cụ thể sẽ thay đổi

| STT | Tệp đích | Vị trí / Mục cụ thể | Nội dung chính |
|---|---|---|---|
| 1 | `Diagrams/drawio/02_architecture_hexagonal.drawio`, `ConvergenceChess_All_Diagrams.drawio`, `Diagrams/images/02_architecture_hexagonal.png` | Hình 9 (`02_architecture_hexagonal`), khối Nguồn nước đi | Đổi nhãn `Tầng mạng trực tuyến (Photon Fusion Shared)` thành `Tầng mạng trực tuyến (Dedicated Server + WebSockets)`; xuất lại ảnh PNG 300 DPI |
| 2 | `Diagrams/drawio/01_usecase_overview.drawio`, `ConvergenceChess_All_Diagrams.drawio`, `Diagrams/images/01_usecase_overview.png` | Hình 8 (`01_usecase_overview`), các nút `UC04`, `UC05`, `UC09` | Cập nhật đồng bộ theo Bảng 10 và hệ thống WebSockets/Supabase hiện hành (bỏ nhãn Photon cũ); xuất lại ảnh PNG 300 DPI |
| 3 | `Content/Yêu cầu/main.tex` | `FR-11` (dòng 139--143), `NFR-03` (dòng 169--174), `NFR-04` (dòng 175--178) | Tách câu dài ở `FR-11` và ghi rõ phần tùy chọn hiển thị/âm thanh ở khung chờ Giai đoạn 2; tách rõ trong `NFR-03` độ trễ trong phiên ($< 150\text{ ms}$) với thời gian khởi động nguội $30$--$60\text{ s}$ của gói miễn phí Render; ghi rõ `NFR-04` đo trên máy tính cá nhân có GPU rời |
| 4 | `Content/Core và AI/main.tex` | Bảng 12 (`tab:ai_pros_cons`, dòng 218--219) | Xóa vế `chưa đấu trực tiếp với Hybrid Bot có mạng chính sách`; cập nhật lại nhận xét nhược điểm LLM Bot khớp với kết quả $100$ trận đối đầu trực tiếp ở Chương 6 |
| 5 | `Content/Thực nghiệm và đánh giá/main.tex` | Mục 6.1.1, Bảng 16 (`tab:ai_benchmark_full`), `chart_ai_ablation.png`, Mục 6.1.2, Mục 6.2, Mục 6.3.1, Bảng 18 (`tab:sc_benchmark`), Mục 6.3.2 | Chuẩn hóa thực nghiệm AI, Multiplayer và Smart Customization theo chi tiết tại Mục 3 |
| 6 | `Content/Tiến độ và kế hoạch/main.tex` | Bảng 20 (`tab:member_contrib`, dòng 170--171), Mục 7.3 (dòng 179--185 và 220--225) | Điều chỉnh mô tả đóng góp của Trần Nhật Đăng khớp Hạn chế 2; bổ sung thành phần mạng chính sách PPO vào định nghĩa Hybrid Bot ở đầu Mục 7.3; đồng bộ điều kiện đo mạng ($n=10$ gói thăm dò) và phần cứng Smart Customization (máy cá nhân có GPU rời) |
| 7 | `Content/Nghiên cứu tổng quan/main.tex` & `Content/Multiplayer/main.tex` | Dòng 524--526 (`Nghiên cứu tổng quan`); dòng 185--195 (`Multiplayer`) | Giữ nguyên số liệu đo của Nhật Đăng, chuẩn hóa câu dẫn về mức độ kết luận của $n=10$ gói thăm dò kết nối so với `NFR-03` (chỉ khẳng định tính khả thi ban đầu, không khẳng định đã kiểm định đủ tải) |
| 8 | `main.pdf` | Biên dịch lại toàn văn bản sau khi sửa | Chạy `xelatex` hai lượt kiểm tra lỗi tham chiếu, bố cục bảng và hình ảnh |

---

## 3. Nội dung thay đổi dự kiến và lý do (đã rà soát qua `CS Lecturer Reviewer`)

### 3.1. Cập nhật sơ đồ tổng thể (Hình 8 và Hình 9)
- **Hình 9 (`02_architecture_hexagonal`):** Sửa ô `netctrl` từ `Tầng mạng trực tuyến (Photon Fusion Shared)` thành `Tầng mạng trực tuyến (Dedicated Server + WebSockets)` (cỡ chữ vừa khít hộp $218 \times 147$).
- **Hình 8 (`01_usecase_overview`):** Sửa 3 nút còn dính nhãn Photon cũ để khớp hoàn toàn với Bảng 10:
  - `uc4`: `UC04: Đăng nhập tài khoản và quản lý phiên`
  - `uc5`: `UC05: Tạo phòng tùy chỉnh và ghép trận theo Elo`
  - `uc9`: `UC09: Đấu PvP Online (Dedicated Server)`
- Xuất lại cả hai ảnh `.png` 300 DPI và đồng bộ `ConvergenceChess_All_Diagrams.drawio` (khi người dùng xác nhận cập nhật Drive nếu cần).

### 3.2. Chương 2 (`Content/Yêu cầu/main.tex`)
- **FR-11:** Tách thành hai câu rõ ràng:
  > Hiển thị rõ ràng lượng điểm hành động hiện có, lượng điểm dự kiến hồi ở lượt sau, số lượt bỏ lượt còn lại, lượt đi hiện tại và thẻ xem nhanh kỹ năng của từng quân cờ. Cung cấp hộp thoại cài đặt cho phép người chơi thiết lập thông tin cơ bản (tên hiển thị), đồng thời bố trí sẵn khung chờ cho các tùy chọn hiển thị và âm thanh để hoàn thiện ở Giai đoạn 2.
- **NFR-03:** Tách bạch hai chỉ tiêu để không bị xem là "né" hạn chế Render:
  > Cần tách riêng hiệu năng tương tác trong phiên đấu đang diễn ra và thời gian khởi tạo hạ tầng. Khi kết nối WebSockets đã thiết lập ổn định, hệ thống đặt mục tiêu độ trễ khứ hồi trung bình dưới $150$ mili-giây và biến động độ trễ dưới $20$ mili-giây, với dung lượng mỗi bản tin ở mức vài trăm byte đến vài kilobyte; toàn bộ luật chơi và tính điểm do máy chủ kiểm soát nhằm ngăn gian lận. Đối với bản thử nghiệm Giai đoạn 1 triển khai trên gói miễn phí của Render, độ trễ khởi động nguội (cold start) $30$--$60$ giây ở lượt truy cập đầu tiên sau khi máy chủ tạm nghỉ được ghi nhận là giới hạn hạ tầng thử nghiệm và đặt mục tiêu rút xuống dưới $3$ giây khi chuyển sang máy chủ chạy thường trực ở Giai đoạn 2.
- **NFR-04:** Ghi rõ ngữ cảnh phần cứng (`trên máy tính cá nhân có GPU rời`) thay cho cụm chung chung `trên máy tính cục bộ`.

### 3.3. Chương 5 (`Content/Core và AI/main.tex` — Bảng 12)
- Sửa cột Nhược điểm của **LLM Bot** tại Bảng 12:
  > Quá trình tiến hóa luật phụ thuộc chất lượng câu lệnh đầu vào (prompt) và chi phí gọi API trong giai đoạn phát triển; sức mạnh đối đầu trực tiếp hiện vẫn thấp hơn Hybrid Bot thế hệ 8 và cấu hình Minimax kết hợp Residual NNUE thế hệ 8 ở cùng độ sâu 4; hiện mới có $4$ mô-đun được giữ lại.

### 3.4. Chương 6 (`Content/Thực nghiệm và đánh giá/main.tex`)
- **Mục 6.1.1 (Phương pháp đánh giá AI):**
  - Giải thích ngắn gọn ý nghĩa của "thế hệ 7" và "thế hệ 8": là các mốc thuộc chuỗi chu kỳ đồng huấn luyện tự đấu tích lũy dữ liệu nhiều thế hệ (trên cùng kiến trúc Residual NNUE $654 \to 128 \to 64 \to 1$).
  - Giải thích ngắn cơ chế giảm độ sâu thăm dò của Hybrid Bot (giữ nguyên độ sâu đầy đủ cho các nước chiến thuật và nhóm ưu tiên từ mạng chính sách PPO, giảm độ sâu thăm dò cho các nước đi tĩnh còn lại).
  - Làm rõ quy tắc đọc thời gian: các đợt đo ở những ngày khác nhau chịu ảnh hưởng bởi tải hệ thống nền tại thời điểm chạy (Minimax độ sâu 4 dao động từ $4\text{ ms}$ ở đợt chạy ngày 20/11 lên $10$--$11\text{ ms}$ ở các đợt chạy từ 25/11 đến 02/12), nên chỉ đối chiếu trực tiếp thời gian phản hồi giữa hai đối thủ nằm trong **cùng một phiên đối đầu**.
- **Bảng 16 (`tab:ai_benchmark_full`) và `chart_ai_ablation.png`:**
  - Bổ sung dòng đo thực tế từ tệp log `HeuristicBot_depth_4_vs_NNUERes_nnue_enc_g8_d4.txt` ($100$ trận, 02/12/2026):
    `Minimax kết hợp Residual NNUE, thế hệ 8 (độ sâu 4) & Minimax độ sâu 4 & 100 & 48,00\% & 31,00\% & 21,00\% & 195 ms vs 11 ms \\`
  - Cập nhật biểu đồ `chart_ai_ablation.png` (bên trái) để hiển thị đủ cột `Minimax + Residual NNUE thế hệ 8` bên cạnh thế hệ 7 và Hybrid Bot.
- **Mục 6.1.2 (Nhận xét AI):**
  - **Nhận xét 2:** Ghi rõ kết quả thế hệ 7 (`51,00%` thắng, `28,00%` hòa, `21,00%` thua; `66 ms vs 4 ms`) và thế hệ 8 (`48,00%` thắng, `31,00%` hòa, `21,00%` thua; `195 ms vs 11 ms`) trước Minimax độ sâu 4; sau đó đối chiếu cặp đấu trực tiếp trong cùng phiên chạy (`100` trận, thế hệ 8 thắng `43%`, hòa `24%`, thế hệ 7 thắng `33%`) với thời gian tương đương nhau (`190 ms` so với `203 ms`), khẳng định mức `66 ms` của thế hệ 7 ở Bảng 16 chỉ phản ánh điều kiện tải khác biệt ở đợt chạy sớm hơn chứ thế hệ 8 không chậm hơn gấp 3 lần.
  - **Nhận xét 4:** Viết tường minh tỷ lệ `thắng / hòa / thua` (tuyệt đối không dùng dấu `--` gây nhầm thành khoảng giá trị). Tách câu rõ ràng:
    - Trong cùng phiên đối đầu với `Minimax + Residual NNUE thế hệ 8` ($100$ trận), `LLM Bot` thắng `31,00%`, hòa `23,00%`, thua `46,00%` (`16 ms` so với `214 ms`, nhanh hơn khoảng $13{,}4$ lần trong phiên này).
    - Trong cùng phiên đối đầu với `Hybrid Bot thế hệ 8` ($100$ trận), `LLM Bot` thắng `25,00%`, hòa `25,00%`, thua `50,00%` (`14 ms` so với `208 ms`, nhanh hơn khoảng $14{,}9$ lần trong phiên này).
    - Giải thích nhất quán về tính thống kê: chênh lệch giữa hai cặp đối đầu này (`4` đến `6` điểm phần trăm) nằm gọn trong biên độ sai số mẫu $\pm 10$ điểm phần trăm ở $N = 100$, nên không kết luận Hybrid Bot mạnh hơn Residual NNUE thuần khi gặp LLM Bot; đồng thời việc Hybrid Bot thua Residual NNUE thuần ở Bảng 17 (`31,00%` thắng, `26,00%` hòa, `43,00%` thua ở độ sâu 4) cho thấy cơ chế giảm độ sâu thăm dò theo mạng chính sách chưa mang lại lợi ích.
- **Mục 6.2 (Đánh giá thực nghiệm Multiplayer):**
  - Ghi rõ Photon Fusion (Shared Mode) được giữ lại ở vai trò mốc đối chứng thử nghiệm ban đầu ở Chương 3, không nằm trong kiến trúc sản phẩm cuối.
  - Gọi đúng bản chất là `gói tin thăm dò kết nối (echo/ping) qua WebSockets` ($n = 10$ lần liên tiếp, không mang tải bản sao trạng thái bàn cờ).
  - Hạ mức kết luận: kết quả $75{,}80\text{ ms}$ (jitter $4{,}78\text{ ms}$) nằm trong vùng mục tiêu tham khảo ($< 150\text{ ms}$), mới mang ý nghĩa kiểm chứng khả thi bước đầu chứ chưa đủ cơ sở thống kê để khẳng định đạt chuẩn `NFR-03` ở tải thực và khi tính đến trễ khởi động nguội $30$--$60\text{ giây}$.
- **Mục 6.3 & Bảng 18 (Đánh giá Smart Customization):**
  - Sửa tiêu đề và cột `Cách đo và ngữ cảnh` của Bảng 18:
    - Dòng 3: `Sai số tái lập lưới 3D (Student -> lưới từ nhãn 60 thông số)` — ghi rõ đo khoảng cách đỉnh lưới 3D (đơn vị `mm`) trên $250$ ảnh kiểm định/giới (đã dùng để chọn trọng số qua $60$ epoch, chưa phải tập kiểm thử độc lập).
    - Dòng 5: `Thời gian suy luận riêng mạng ONNX` — `Chạy trên CPU (chưa tính dò điểm mốc và khâu chiếu kết cấu da trên GPU)`.
    - Dòng 6: `Tổng thời gian xử lý toàn quy trình` — `Chạy cục bộ trên máy tính cá nhân có GPU RTX 4050 Laptop (chiếu kết cấu PyTorch3D dùng GPU; từ ảnh đầu vào đến xuất lưới 3D, kết cấu da và bản đồ pháp tuyến)`.
  - Trong Mục 6.3.2 (Nhận xét 1): vì hai chặng đều đo bằng RMSE đỉnh lưới 3D (`mm`) trên mặt trước, bổ sung giải thích trung thực rằng báo cáo hiện chưa đo trực tiếp sai số tổng hợp từ lưới 3D Student đến lưới 3D Teacher gốc; theo bất đẳng thức tam giác, sai số tổng hợp bị chặn trên bởi tổng hai chặng (khoảng $2{,}19\text{ mm}$ ở nam và $1{,}99\text{ mm}$ ở nữ), và phép đo trực tiếp trên tập kiểm thử độc lập hoàn toàn được đưa vào Giai đoạn 2.

### 3.5. Chương 7 (`Content/Tiến độ và kế hoạch/main.tex`)
- **Bảng 20 (`tab:member_contrib` — Trần Nhật Đăng):** Sửa lại phạm vi hoàn thành cho trung thực với Hạn chế 2 và View Layer:
  > hệ thống giao diện các màn hình chính (sảnh chờ, xây dựng đội hình, thông số trong trận và khung chờ cài đặt âm thanh/đồ họa); tích hợp hiệu ứng va chạm, âm thanh cơ bản và bối cảnh 3D (nối dữ liệu danh sách quân bị tiêu diệt, lớp phủ chuyên biệt cho khán giả, hiệu ứng riêng khi kích hoạt đòn bồi Surge và cài đặt âm thanh/đồ họa chi tiết chuyển sang Giai đoạn 2).
- **Mục 7.3 (`Đánh giá chung và các hạn chế còn tồn tại`):**
  - Câu mở đầu (`L180`): sửa thành `Hybrid Bot (Minimax, mạng chính sách PPO và Residual NNUE)`.
  - Cụm đánh giá mạng (`L181--183`): ghi rõ `đạt độ trễ thăm dò kết nối ban đầu trung bình $75{,}80$ mili-giây ($n = 10$ gói tin ping qua WebSockets khi máy chủ sẵn sàng) cùng biến động $4{,}78$ mili-giây`.
  - Cụm Smart Customization (`L183--184`): sửa `trên máy tính tầm trung` thành `trên máy tính cá nhân có GPU rời`.
  - Hạn chế 6 (`L222--224`): ghi rõ `trong cùng phiên đối đầu` khi nhắc tỷ số thời gian ($208\text{ ms}$ so với $14\text{ ms}$ mỗi nước).

---

## 4. Kiểm tra tác động và cách kiểm chứng sau khi sửa

1. **Đồng bộ giữa các chương và sơ đồ:** Rà soát chéo toàn bộ từ khóa `Photon`, `Hybrid Bot`, `FR-11`, `NFR-03`, `NFR-04`, `Bảng 12`, `Bảng 16`, `Bảng 18`, `Bảng 20` để bảo đảm không còn mâu thuẫn nào.
2. **Kiểm tra trực quan ảnh và biểu đồ:** Đọc lại ảnh `01_usecase_overview.png`, `02_architecture_hexagonal.png`, `chart_ai_ablation.png` sau khi xuất để bảo đảm không đè chữ hay lệch bố cục.
3. **Biên dịch LaTeX:** Chạy `xelatex` hai lượt trên `main.tex` để kiểm tra biên dịch sạch, không lỗi tham chiếu và không tràn lề bảng.

# Kế hoạch vẽ lại biểu đồ Gantt giai đoạn 2 bằng Draw.io và chuyển bảng kế hoạch sang từng tuần

- **Ngày lập kế hoạch:** 2026-12-12
- **Trạng thái:** Chờ người dùng duyệt trước khi chỉnh sửa các tệp đích (`.drawio`, `.png`, `.tex`, `.pdf`).

---

## 1. Mục tiêu và phạm vi chỉnh sửa

1. **Vẽ lại biểu đồ Gantt chỉ cho Giai đoạn 2 (Đồ án tốt nghiệp -- DATN)** bằng **Draw.io** (`Diagrams/drawio/chart_roadmap_gantt.drawio`), đánh số trục thời gian từ **Tuần 1 đến Tuần 15** (15 tuần, đồng bộ với cách đánh số 15 tuần của Giai đoạn 1), chia gọn theo **7 phần công việc lớn** (mỗi phần kéo dài 3 tuần, gối đầu hợp lý giữa hai mảng phụ trách để sơ đồ không bị kéo dài thành 15 dòng rời rạc).
2. **Chuyển đổi bảng kế hoạch chi tiết `tab:stage2_plan`** trong [Content/Tiến độ và kế hoạch/main.tex](file:///E:/School/4thYear/Semester%201/DACN/Report/Content/Tiến%20độ%20v%C3%A0%20k%E1%BA%BF%20ho%E1%BA%A1ch/main.tex) sang dạng **3 cột theo từng tuần** (`Tuần | Hạng mục công việc trọng tâm | Kết quả đầu ra dự kiến`), gồm đủ 15 dòng từ `Tuần 1` đến `Tuần 15`, có gắn nhãn `[Phần X]` ở mỗi đầu việc để liên kết 1-1 với biểu đồ Gantt phía trên.
3. **Phạm vi tác động:** Chỉ chỉnh sửa Mục 7.4 trong [Content/Tiến độ và kế hoạch/main.tex](file:///E:/School/4thYear/Semester%201/DACN/Report/Content/Tiến%20độ%20v%C3%A0%20k%E1%BA%BF%20ho%E1%BA%A1ch/main.tex), tạo tệp Draw.io mới và xuất lại ảnh `Diagrams/images/chart_roadmap_gantt.png`. Không chỉnh sửa các chương Core/AI, Smart Customization, Multiplayer hay các sơ đồ kiến trúc khác.

---

## 2. Danh sách tệp và mục cụ thể sẽ thay đổi

| STT | Tệp đích | Vị trí / Nội dung thay đổi |
|---|---|---|
| 1 | `Diagrams/drawio/chart_roadmap_gantt.drawio` | Tạo tệp Draw.io mới chỉ vẽ biểu đồ Gantt Giai đoạn 2 (Tuần 1--15) gồm 7 phần (3 tuần/phần), sử dụng cùng bảng màu và phong cách chữ của các sơ đồ Draw.io hiện có. |
| 2 | `Diagrams/images/chart_roadmap_gantt.png` | Xuất ảnh PNG độ phân giải cao (300 DPI) từ tệp Draw.io thay cho biểu đồ Matplotlib cũ (vốn vẽ cả GĐ1--GĐ2 và chứa thông tin cũ). |
| 3 | `Content/Tiến độ và kế hoạch/main.tex` | Mục 7.4 (dòng 232--313): cập nhật đoạn dẫn sang `15 tuần, từ Tuần 1 đến Tuần 15`, sửa chú thích `fig:roadmap_gantt`, và viết lại bảng `tab:stage2_plan` theo mẫu 3 cột gồm 15 dòng (`Tuần 1`--`Tuần 15`). |
| 4 | `main.pdf` | Biên dịch lại toàn văn bản bằng `xelatex` hai lượt để cập nhật Hình và Bảng ở Chương 7. |

---

## 3. Nội dung thay đổi dự kiến và kết quả phản biện trước khi chốt

Nội dung đề xuất đã được đưa qua subagent giảng viên Khoa học máy tính (`CS Lecturer Reviewer`) đọc phản biện và đã xử lý triệt để các điểm góp ý sau:
- **Sửa mâu thuẫn thứ tự kỹ thuật:** Đưa phần hoàn thiện luật hòa lặp 3 lần và chạy mô phỏng $10{,}000$ ván cân bằng chi phí AP, điểm đội hình lên **Tuần 5--7 (Phần 3)**, hoàn tất *trước* khi cải thiện Hybrid Bot, mở rộng thực nghiệm AI ở độ sâu 5--6 và phân tầng độ khó AI ở **Tuần 8--10 (Phần 5)**.
- **Bổ sung giải pháp tốc độ cho Hybrid Bot:** Nêu rõ ở Tuần 8 việc tối ưu chi phí suy luận mạng nơ-ron trong tìm kiếm để kéo độ trễ xuống từ mức $208\text{ ms}$/nước đã ghi nhận ở Mục 7.3.
- **Tạo khoảng đệm trước đợt thử nghiệm người dùng:** Đưa phép đo trực tiếp sai số tổng hợp Student--Teacher trên tập kiểm thử độc lập lên **Tuần 10** (đầu Phần 6), tách khỏi Tuần 13 (mở thử nghiệm 50 người chơi) để có thời gian tinh chỉnh mô hình và đóng gói dịch vụ GPU kèm chế độ dự phòng ngoại tuyến trong Tuần 11--12.
- **Chuẩn hóa văn phong báo cáo và chỉ tiêu định lượng:** Loại bỏ văn nói mã nguồn (`nối dữ liệu`, `lớp phủ`, `luật biên`, `meta`, `triệt để`); dùng cụm chuẩn (`giao diện quan sát trận đấu dành cho khán giả`, `gộp lệnh vẽ (batching) và tái sử dụng đối tượng (object pooling)`, `bản thử nghiệm công khai trên itch.io / Steam Demo`, thống nhất `Đồ án tốt nghiệp (DATN)`); gắn KPI cụ thể cho từng hạng mục kiểm thử ($\ge 100$ nước đi/kịch bản ở Tuần 3, $\ge 100$ trận ở độ sâu 5--6 ở Tuần 9, $\ge 60$ FPS ở 1080p trên cấu hình phổ thông tham chiếu ở Tuần 9).
- **Liên kết 1-1 giữa Gantt và bảng 15 tuần:** Gắn nhãn `[Phần X]` vào đầu mỗi hạng mục công việc trong bảng để người đọc theo dõi rõ các luồng chạy song song.

### 3.1. Cấu trúc 7 phần trên biểu đồ Gantt Draw.io (Tuần 1--15)

| Phần | Mốc thời gian | Thời lượng | Nội dung tóm tắt trên thanh Gantt |
|---|---|---|---|
| Phần 1 | Tuần 1 -- 3 | 3 tuần | Hạ tầng máy chủ thường trực và kiểm thử tải |
| Phần 2 | Tuần 4 -- 6 | 3 tuần | Dữ liệu đám mây Supabase và tính năng xã hội |
| Phần 3 | Tuần 5 -- 7 | 3 tuần | Hoàn thiện luật chơi và cân bằng tham số |
| Phần 4 | Tuần 7 -- 9 | 3 tuần | Giao diện phụ trợ, tối ưu đồ họa và tân thủ |
| Phần 5 | Tuần 8 -- 10 | 3 tuần | Nâng cấp Hybrid Bot và thực nghiệm AI trên luật chốt |
| Phần 6 | Tuần 10 -- 12 | 3 tuần | Hoàn thiện và đóng gói mô-đun Smart Customization |
| Phần 7 | Tuần 13 -- 15 | 3 tuần | Thử nghiệm cộng đồng, hoàn thiện và phát hành |

### 3.2. Cấu trúc bảng chi tiết 15 tuần (`tab:stage2_plan`)

Định dạng bảng: `longtable` gồm 3 cột `{|C{1.4cm}|L{8.0cm}|L{5.5cm}|}` (`\textbf{Tuần}`, `\textbf{Hạng mục công việc trọng tâm}`, `\textbf{Kết quả đầu ra dự kiến}`).

1. **Tuần 1:** `[Phần 1]` Chuyển máy chủ đấu trực tuyến sang hạ tầng chạy thường trực để loại bỏ trễ khởi động nguội $30$--$60$ giây; bổ sung giới hạn tốc độ yêu cầu và cơ chế lưu giữ trạng thái phòng khi khởi động lại. -> *Máy chủ trực tuyến vận hành liên tục, không còn trễ khởi động nguội và bảo toàn phiên đấu khi khởi động lại.*
2. **Tuần 2:** `[Phần 1]` Bổ sung tính năng đấu lại ngay sau trận, cầu hòa và đổi phe Trắng/Đen trong phòng tùy chỉnh. -> *Luồng phòng đấu và tương tác trong trận trực tuyến có đầy đủ các tùy chọn thi đấu.*
3. **Tuần 3:** `[Phần 1]` Kiểm thử chịu tải với nhiều phòng đấu đồng thời; đo độ trễ truyền tải gói tin nước đi thực tế (tối thiểu $100$ nước đi cho mỗi kịch bản) kết hợp mô phỏng rớt gói $5\%$--$10\%$. -> *Bộ số liệu kiểm thử chịu tải và độ trễ gói tin nước đi thực tế đạt ngưỡng dưới $150\text{ ms}$.*
4. **Tuần 4:** `[Phần 2]` Thiết kế lược đồ và triển khai đồng bộ, quản lý đội hình đa thiết bị trên cơ sở dữ liệu Supabase; xây dựng danh sách bạn bè và mời đấu trực tiếp. -> *Người chơi đồng bộ được đội hình trên nhiều thiết bị, kết bạn và mời đấu trực tiếp.*
5. **Tuần 5:** `[Phần 2]` Xây dựng giao diện tra cứu lịch sử trận đấu (kèm xem lại diễn biến nước đi) và bảng xếp hạng toàn cục theo điểm Elo. `[Phần 3]` Bổ sung quy tắc hòa lặp thế cờ $3$ lần vào lõi xử lý luật chơi. -> *Người chơi tra cứu được lịch sử đấu và thứ hạng Elo; bộ luật xử lý được tình huống lặp thế cờ $3$ lần.*
6. **Tuần 6:** `[Phần 2]` Hoàn thiện lưu trữ lịch sử trò chuyện lâu dài và kiểm thử đồng bộ đa thiết bị theo các kịch bản chuyển máy và ngắt kết nối. `[Phần 3]` Chạy mô phỏng $10{,}000$ ván tự đấu để khảo sát tỷ lệ thắng đi trước/đi sau và chi phí AP của quân tầm xa (Tượng, Xe). -> *Dữ liệu trò chuyện lưu trữ bền vững, đồng bộ ổn định khi mất mạng; có báo cáo phân tích mất cân bằng AP trên $10{,}000$ ván.*
7. **Tuần 7:** `[Phần 3]` Tinh chỉnh chi phí AP, điểm đội hình và chạy lại kiểm chứng đối xứng trên $10{,}000$ ván để chốt bộ tham số luật chơi. `[Phần 4]` Hoàn thiện giao diện quan sát trận đấu dành cho khán giả, đồng bộ hiển thị danh sách quân bị tiêu diệt và hiệu ứng riêng cho đòn bồi Surge. -> *Chốt bộ tham số luật chơi cân bằng cho giai đoạn huấn luyện AI; hoàn thiện giao diện khán giả và hiệu ứng Surge.*
8. **Tuần 8:** `[Phần 4]` Hoàn thiện hộp thoại cài đặt âm thanh/đồ họa chi tiết và màn hướng dẫn tương tác cho người mới (luật hợp thể và đòn bồi Surge). `[Phần 5]` Cải thiện cơ chế kết hợp mạng chính sách PPO của Hybrid Bot (vượt cấu hình Minimax kết hợp Residual NNUE) và tối ưu chi phí suy luận tìm kiếm để giảm độ trễ từ $208\text{ ms}$/nước xuống ngưỡng phục vụ trực tuyến. -> *Hộp thoại cài đặt và màn hướng dẫn tân thủ hoàn chỉnh; có phiên bản Hybrid Bot cải thiện cả sức mạnh lẫn tốc độ trên bộ luật mới.*
9. **Tuần 9:** `[Phần 4]` Áp dụng kỹ thuật gộp lệnh vẽ (batching) và tái sử dụng đối tượng (object pooling) cho máy cấu hình thấp. `[Phần 5]` Mở rộng thực nghiệm AI ở độ sâu $5$--$6$ lên tối thiểu $100$ trận mỗi cặp (thay mức $20$ trận cũ) và cho Hybrid Bot bản cải tiến đối đầu trực tiếp với LLM Bot. -> *Đạt tối thiểu $60$ khung hình/giây ở độ phân giải 1080p trên cấu hình phổ thông tham chiếu (CPU 4 nhân, đồ họa tích hợp, 8 GB RAM); đủ mẫu thống kê AI ở độ sâu lớn.*
10. **Tuần 10:** `[Phần 5]` Phân tầng các mức độ khó AI cho chế độ đấu với máy dựa trên số liệu đối chứng thực nghiệm của Hybrid Bot và LLM Bot. `[Phần 6]` Tích hợp màn hình tùy biến nhân vật 3D vào sảnh chính và hồ sơ người chơi; đo trực tiếp sai số tổng hợp Student--Teacher trên tập kiểm thử độc lập hoàn toàn. -> *Các mức độ khó AI được phân tầng rõ ràng theo số liệu thực nghiệm; có kết quả kiểm định độc lập sai số tổng hợp 3D.*
11. **Tuần 11:** `[Phần 6]` Tinh chỉnh mô hình (nếu sai số kiểm định vượt ngưỡng); đóng gói bộ xử lý ảnh tùy biến 3D thành dịch vụ chạy trên máy chủ có GPU và xây dựng chế độ dự phòng ngoại tuyến (dùng bộ thanh trượt hình thái ONNX nhẹ cục bộ khi mất mạng hoặc máy chủ quá tải). -> *Quy trình tùy biến 3D vận hành độc lập qua dịch vụ GPU từ xa kèm cơ chế dự phòng ngoại tuyến.*
12. **Tuần 12:** `[Phần 6]` Kiểm thử tích hợp toàn bộ luồng tùy biến nhân vật 3D trong hồ sơ và phòng đấu trực tuyến; hoàn thiện bản dựng thử nghiệm nội bộ trước khi mở cho cộng đồng. -> *Bản dựng ứng dụng ổn định, sẵn sàng cho đợt thử nghiệm người chơi thực tế.*
13. **Tuần 13:** `[Phần 7]` Tổ chức đợt thử nghiệm mở cho tối thiểu $50$ người chơi thực tế và thu thập dữ liệu phản hồi qua bảng hỏi trải nghiệm người dùng. -> *Hoàn tất thu thập dữ liệu sử dụng thực tế và bảng hỏi đánh giá từ tối thiểu $50$ người chơi.*
14. **Tuần 14:** `[Phần 7]` Tổng hợp phân tích phản hồi người chơi, sửa các lỗi phát sinh từ đợt thử nghiệm và nộp kiểm duyệt bản thử nghiệm trên kênh phát hành (itch.io / Steam Demo). -> *Danh sách lỗi sau thử nghiệm được xử lý; bản dựng hoàn tất bước nộp kiểm duyệt phát hành.*
15. **Tuần 15:** `[Phần 7]` Phát hành bản thử nghiệm công khai cho Windows trên itch.io (và hoàn tất trang Steam Demo sau khi qua kiểm duyệt) cùng báo cáo Đồ án tốt nghiệp (DATN) hoàn chỉnh. -> *Bản phát hành thử nghiệm công khai trên itch.io / Steam Demo và báo cáo Đồ án tốt nghiệp (DATN) hoàn chỉnh.*

---

## 4. Kiểm tra tác động và cách kiểm chứng sau khi sửa

1. **Kiểm tra chéo liên chương:** Xác nhận có còn chỗ nào ngoài Mục 7.4 nhắc tới `16 tuần` hay `Tuần 16 -- 31` không (hiện qua tra cứu chỉ có Mục 7.4 dùng các mốc này).
2. **Kiểm tra tệp Draw.io và ảnh PNG:**
   - Parse kiểm tra cú pháp XML hợp lệ cho `Diagrams/drawio/chart_roadmap_gantt.drawio`.
   - Xuất ảnh `Diagrams/images/chart_roadmap_gantt.png` ở độ phân giải cao (lưu ý máy chưa cài `draw.io.exe` CLI; sẽ kết xuất và đọc trực quan bằng công cụ kiểm tra ảnh để bảo đảm không cắt chữ, không đè chữ, đúng 7 thanh Tuần 1--15, đồng thời bạn có thể mở lại tệp `.drawio` trên `app.diagrams.net` nếu muốn tinh chỉnh thêm).
3. **Biên dịch LaTeX:** Chạy `xelatex` hai lượt trên `main.tex` để kiểm tra không lỗi biên dịch, không tràn lề `longtable` và mục lục hình/bảng cập nhật chính xác.

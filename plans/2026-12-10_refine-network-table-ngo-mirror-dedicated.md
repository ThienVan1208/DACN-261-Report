# Kế hoạch tinh gọn Bảng 3.4 và làm rõ điểm khác biệt NGO vs. Mirror cùng trọng tâm Dedicated Server

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Tinh gọn Bảng `tab:net_solutions` (từ 4 hàng xuống **3 hàng tiêu chí sắc nét**, hết lặp ý giữa NGO và Mirror) và chỉnh lại đoạn **"Lộ trình khảo sát và quyết định lựa chọn kiến trúc"** trong `Content/Nghiên cứu tổng quan/main.tex` theo đúng hai nhận định cốt lõi:
  1. Cả **Unity NGO**, **Mirror Networking** và **Photon Fusion 2** đều hỗ trợ cả mô hình chủ phòng/chia sẻ phòng lẫn máy chủ chuyên dụng (Dedicated Server); điểm khác nhau thực sự nằm ở **hệ sinh thái** (NGO gắn hệ sinh thái dịch vụ Unity UGS vs. Mirror mã nguồn mở tự chủ, linh hoạt tầng truyền tải) và **độ gọn nhẹ khi triển khai máy chủ chuyên dụng** (cả ba đều cần đóng gói bản chạy Unity không giao diện, còn ASP.NET Core chạy trực tiếp lõi C\# thuần theo sự kiện).
  2. Thể hiện tự nhiên lộ trình thực tế của nhóm: ban đầu chủ động chưa làm máy chủ chuyên dụng do cân nhắc chi phí phát triển/vận hành ban đầu (thử Photon ở chế độ chia sẻ phòng), sau đó nhận ra nhờ đã tách sẵn lõi C\# thuần nên có thể tự viết một máy chủ chuyên dụng ASP.NET Core nhỏ gọn với công sức triển khai rút gọn đáng kể.
  3. Khắc phục các góp ý từ subagent giảng viên phản biện: bỏ khẩu ngữ *"ngại"*, đổi *"Giai đoạn 1"* thành *"giai đoạn đầu phát triển"*, ghi rõ *"độ biến thiên trễ (jitter)"*, bổ sung đối chiếu dung lượng $320$ byte vs. $70$ byte, dùng *"vượt NAT/tường lửa"*, cân bằng mặt bằng tên dịch vụ giữa NGO (UGS) và ASP.NET Core (Docker/Render/Supabase), và khép vòng ngưỡng NFR-03 ($75{,}80$ mili-giây $< 150$ mili-giây).
- **Phạm vi phụ trách:** Thuộc hoàn toàn phân hệ **Multiplayer** (Nhật Đăng phụ trách), không chạm vào phần của Thiên Văn.

## 2. Danh sách tệp và vị trí thay đổi
- `Content/Nghiên cứu tổng quan/main.tex` (dòng 462–545): Bảng `tab:net_solutions` và đoạn **"Lộ trình khảo sát và quyết định lựa chọn kiến trúc"**.

## 3. Nội dung dự kiến sau chỉnh sửa

### 3.1. Bảng `tab:net_solutions` (3 hàng tiêu chí gọn, phân biệt rõ 4 cột)
1. **Hệ sinh thái và hạ tầng:**
   - *Unity NGO:* Thư viện chính chủ Unity, đi kèm hệ sinh thái dịch vụ UGS (sảnh chờ, máy chủ chuyển tiếp vượt NAT/tường lửa, triển khai máy chủ); tiện khởi đầu nhưng phụ thuộc nền tảng và hạn mức dịch vụ của Unity.
   - *Mirror Networking:* Mã nguồn mở cộng đồng, tự chủ hoàn toàn và linh hoạt thay đổi tầng truyền tải (UDP, TCP, WebSockets); phải tự thuê máy chủ và tự xây dựng hạ tầng sảnh chờ, vượt NAT/tường lửa.
   - *Photon Fusion 2:* Có sẵn cụm máy chủ đám mây toàn cầu giúp dựng nhanh chế độ chia sẻ phòng; gói miễn phí giới hạn $20$ người dùng đồng thời.
   - *Máy chủ chuyên dụng (ASP.NET Core + WebSockets):* Độc lập với Unity; cấu hình triển khai nhóm chọn dùng Docker trên Render (hoặc bất kỳ nền tảng đám mây nào), tự chủ hoàn toàn.
2. **Triển khai máy chủ chuyên dụng:**
   - *Unity NGO:* Hỗ trợ cả mô hình chủ phòng lẫn máy chủ chuyên dụng, nhưng bản máy chủ chuyên dụng phải đóng gói cả Unity không giao diện chạy theo vòng lặp cảnh, nặng tài nguyên cho game theo lượt.
   - *Mirror Networking:* Hỗ trợ cả mô hình chủ phòng lẫn máy chủ chuyên dụng; tương tự NGO, vẫn phải đóng gói bản chạy Unity không giao diện thay vì chạy trực tiếp lõi C\# thuần.
   - *Photon Fusion 2:* Hỗ trợ cả chế độ chia sẻ phòng (máy khách tự chạy luật, khó chống gian lận) lẫn máy chủ chuyên dụng; ở chế độ máy chủ chuyên dụng vẫn cần bản chạy Unity không giao diện.
   - *Máy chủ chuyên dụng (ASP.NET Core + WebSockets):* Không cần bản chạy Unity không giao diện; nạp trực tiếp khối logic C\# thuần, chỉ xử lý theo sự kiện khi có nước đi, gọn nhẹ và giữ toàn quyền kiểm định luật chơi.
3. **Tài khoản, CSDL và mở rộng:**
   - *Unity NGO:* Thuần đồng bộ trận đấu; có thể ghép dịch vụ xác thực và lưu trữ của UGS nhưng phụ thuộc hệ sinh thái đóng.
   - *Mirror Networking:* Thuần đồng bộ trận đấu; phải tự xây dựng hoặc ghép nối hệ thống tài khoản, cơ sở dữ liệu và ghép trận bên ngoài.
   - *Photon Fusion 2:* Không tích hợp sẵn xác thực tài khoản, cơ sở dữ liệu hay ghép trận theo Elo.
   - *Máy chủ chuyên dụng (ASP.NET Core + WebSockets):* Đứng sẵn ở tầng dịch vụ phía máy chủ nên kết nối tập trung, bảo mật với Supabase (OAuth 2.0, PostgreSQL lưu hồ sơ, Elo, trận đấu và ảnh đại diện).

### 3.2. Đoạn "Lộ trình khảo sát và quyết định lựa chọn kiến trúc"
> **Lộ trình khảo sát và quyết định lựa chọn kiến trúc:** Cả ba thư viện mạng phổ biến trên Unity (NGO, Mirror và Photon Fusion 2) đều hỗ trợ từ mô hình chủ phòng hoặc chia sẻ phòng đến máy chủ chuyên dụng, nhưng khác nhau về hệ sinh thái và độ tiện lợi khi triển khai. Ở giai đoạn đầu phát triển, nhóm chủ động **chưa đi theo hướng máy chủ chuyên dụng** do cân nhắc chi phí phát triển và vận hành hạ tầng ban đầu. Nhóm chọn thử nghiệm nhanh trên **Photon Fusion 2** \cite{photon_fusion} ở chế độ chia sẻ phòng (máy chủ đám mây chuyển tiếp, máy khách tự chạy luật) để đo khảo sát hai cơ chế: đồng bộ đối tượng mạng và truyền luồng dữ liệu tin cậy.
>
> Kết quả đo khảo sát sơ bộ trên $10$ lượt gửi gói phản hồi cho thấy mỗi cơ chế đều có đánh đổi rõ rệt. Đồng bộ đối tượng mạng đạt độ trễ tương đối ổn định (trung bình $194{,}60$ mili-giây, độ biến thiên trễ $5{,}89$ mili-giây, tổng dung lượng $320$ byte) nhưng vẫn vượt ngưỡng dưới $150$ mili-giây theo yêu cầu NFR-03 ở Chương 2. Ngược lại, luồng dữ liệu tin cậy tiết kiệm dung lượng hơn (tổng $70$ byte cho $10$ lượt đo) nhưng độ trễ và độ biến thiên trễ lại quá lớn (trung bình $728{,}80$ mili-giây, độ biến thiên trễ $271{,}11$ mili-giây). Bên cạnh đó, chế độ chia sẻ phòng để máy khách tự chạy luật nên khó chống gian lận, bị giới hạn $20$ người dùng đồng thời và thiếu hệ thống tài khoản, cơ sở dữ liệu cùng cơ chế kết nối lại hoàn chỉnh.
>
> Khi chuyển sang cân nhắc máy chủ chuyên dụng, câu hỏi trọng tâm là cách dựng máy chủ nào gọn và tiện nhất cho một trò chơi cờ theo lượt. Nếu dùng NGO, Mirror hay Photon ở chế độ máy chủ chuyên dụng, nhóm vẫn phải đóng gói và vận hành bản chạy Unity không giao diện khá nặng nề. Trái lại, vì toàn bộ khối logic trò chơi đã được viết bằng C\# thuần độc lập hoàn toàn với Unity, nhóm nhận ra có thể **tự viết một máy chủ chuyên dụng ASP.NET Core (.NET 10) nhỏ gọn** \cite{aspnet_websockets} giao tiếp qua **WebSockets thuần** \cite{rfc6455}, đóng gói bằng Docker trên **Render** \cite{render} và kết nối trực tiếp với **Supabase** \cite{supabase}. Nhờ tái sử dụng trực tiếp khối logic C\# thuần, công sức triển khai phía máy chủ được rút gọn đáng kể, đồng thời vẫn giữ toàn quyền kiểm định luật chơi và đáp ứng tốt ngưỡng phản hồi dưới $150$ mili-giây (đạt $75{,}80$ mili-giây trong thực nghiệm); đổi lại, nhóm tự xây dựng các cơ chế quản lý phiên, kiểm tra mất kết nối và khôi phục trận đấu. Chi tiết thiết kế cùng bảng số liệu đo đối chiếu giữa ba cấu hình thực nghiệm (hai cơ chế trên Photon Fusion 2 và máy chủ chuyên dụng ASP.NET Core) sẽ được trình bày ở Chương 5 và Chương 6.

## 4. Kiểm tra tác động và cách kiểm chứng
- Không ảnh hưởng tới bất kỳ tệp nào khác hay phần của Thiên Văn.
- Số liệu ($194{,}60$ ms, $5{,}89$ ms, $320$ byte, $728{,}80$ ms, $271{,}11$ ms, $70$ byte, $75{,}80$ ms, NFR-03 $< 150$ ms) khớp 100% với Chương 2, Chương 5 và Chương 6.
- Giữ chuẩn ngắt dòng tối đa 96 ký tự/dòng.

# Kế hoạch làm rõ phần so sánh giải pháp mạng trực tuyến (NGO, Mirror, Photon Fusion 2, ASP.NET Core)

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Sửa lại cách trình bày ở Bảng `tab:net_solutions` và đoạn **"Lộ trình khảo sát và quyết định lựa chọn kiến trúc"** trong Mục 3.3 (`Content/Nghiên cứu tổng quan/main.tex`) để:
  1. Phản ánh chính xác bản chất kỹ thuật: **Unity NGO, Mirror Networking và Photon Fusion 2 đều hỗ trợ mô hình máy chủ chuyên dụng (Dedicated Server)**, không nên quy chụp là NGO/Mirror chỉ "gắn với đối tượng 3D". Điểm khác biệt thực chất là triển khai máy chủ chuyên dụng bằng các thư viện gắn với Unity đòi hỏi đóng gói và vận hành bản chạy Unity không giao diện, phức tạp và nặng tài nguyên hơn so với phương án tự viết máy chủ ASP.NET Core.
  2. Thể hiện đúng câu chuyện thực tế của nhóm: ban đầu nhóm **chủ động không đi hướng máy chủ chuyên dụng** để đơn giản hóa bài toán (nên thử nghiệm Photon Fusion 2 ở chế độ chia sẻ phòng); sau khi thấy rõ các đánh đổi và giới hạn ở chế độ chia sẻ phòng, nhóm nhận ra nhờ lõi logic đã viết bằng C\# thuần tách rời Unity nên có thể tự xây dựng **một máy chủ chuyên dụng gọn nhẹ, đơn giản và tự quản lý** bằng ASP.NET Core + WebSockets.
  3. Khắc phục các điểm yếu do subagent giảng viên Khoa học máy tính phản biện (bỏ lặp ý giữa bảng và đoạn văn, tách câu dài, thống nhất thuật ngữ "mô hình chủ phòng" / "chế độ máy chủ chuyên dụng", dẫn chiếu yêu cầu NFR-03 cho ngưỡng $150$ mili-giây, làm công bằng lập luận ở hàng Tài khoản/CSDL và sửa "ba phương án" thành "ba cấu hình đo thực nghiệm").
- **Phạm vi phụ trách:** Nằm hoàn toàn trong phân hệ **Multiplayer** do **Trần Nhật Đăng** phụ trách. Không chạm vào bất kỳ phần nào thuộc Core/AI hay Smart Customization của Thiên Văn.

## 2. Danh sách tệp và vị trí thay đổi
- `Content/Nghiên cứu tổng quan/main.tex`:
  - Bảng `tab:net_solutions` (dòng 462–509): cập nhật lại nội dung 4 hàng tiêu chí cho nhất quán và công bằng giữa 4 giải pháp.
  - Đoạn **"Lộ trình khảo sát và quyết định lựa chọn kiến trúc"** (dòng 511–532): viết lại mạch lạc theo đúng lộ trình thực tế (không dùng Dedicated ban đầu -> thử Photon Shared Mode -> chuyển sang tự xây Dedicated gọn nhẹ với ASP.NET Core).

## 3. Nội dung dự kiến sau chỉnh sửa

### 3.1. Bảng `tab:net_solutions`
- **Hạ tầng và triển khai:**
  - *Unity NGO:* Hỗ trợ cả mô hình chủ phòng lẫn máy chủ chuyên dụng; thường cần kết hợp thêm dịch vụ sảnh chờ và chuyển tiếp trung gian của Unity để vượt tường lửa.
  - *Mirror Networking:* Hỗ trợ cả mô hình chủ phòng lẫn máy chủ chuyên dụng; nhóm phải tự triển khai máy chủ hoặc cấu hình tầng truyền tải trung gian.
  - *Photon Fusion 2:* Có sẵn cụm máy chủ đám mây toàn cầu cho chế độ chia sẻ phòng; nếu chuyển sang chế độ máy chủ chuyên dụng vẫn phải tự vận hành bản chạy Unity không giao diện.
  - *Máy chủ chuyên dụng (ASP.NET Core + WebSockets):* Đóng gói gọn nhẹ bằng Docker, triển khai trên Render hoặc bất kỳ nền tảng đám mây nào; tự chủ hạ tầng, không phụ thuộc nền tảng đóng.
- **Tương thích kiến trúc game:**
  - *Unity NGO:* Chạy gắn với vòng lặp cảnh của Unity; triển khai máy chủ chuyên dụng đòi hỏi đóng gói bản chạy Unity không giao diện, phức tạp và nặng tài nguyên hơn so với nhu cầu game theo lượt.
  - *Mirror Networking:* Tương tự NGO, máy chủ vẫn gắn với vòng lặp Unity nên triển khai máy chủ chuyên dụng cồng kềnh hơn so với việc tận dụng trực tiếp lõi C\# thuần.
  - *Photon Fusion 2:* Chế độ chia sẻ phòng gọn lúc thử nghiệm nhưng có đánh đổi lớn giữa đồng bộ đối tượng và truyền luồng tin cậy; chế độ máy chủ chuyên dụng vẫn cần bản chạy Unity không giao diện.
  - *Máy chủ chuyên dụng (ASP.NET Core + WebSockets):* Tận dụng trực tiếp lõi logic C\# thuần không phụ thuộc Unity trên máy chủ gọn nhẹ, chỉ xử lý theo sự kiện khi có nước đi thay vì chạy vòng lặp khung hình.
- **Chống gian lận:**
  - *Unity NGO:* Tốt khi chạy chế độ máy chủ chuyên dụng; hạn chế nếu chạy theo mô hình chủ phòng.
  - *Mirror Networking:* Tốt khi tự vận hành chế độ máy chủ chuyên dụng; hạn chế ở mô hình chủ phòng.
  - *Photon Fusion 2:* Tốt khi chạy chế độ máy chủ chuyên dụng; chế độ chia sẻ phòng để máy khách tự chạy luật nên khó chống gian lận.
  - *Máy chủ chuyên dụng (ASP.NET Core + WebSockets):* Giữ toàn quyền kiểm định đội hình, nước đi, đồng hồ lượt, kết quả ván và tính điểm Elo ngay trên máy chủ.
- **Tài khoản, CSDL:**
  - *Unity NGO:* Thuần đồng bộ trạng thái game; cần dựng thêm tầng dịch vụ và cơ sở dữ liệu bên ngoài.
  - *Mirror Networking:* Thuần đồng bộ trạng thái game; cần tự xây dựng riêng hệ thống tài khoản và cơ sở dữ liệu.
  - *Photon Fusion 2:* Không tích hợp sẵn xác thực tài khoản, cơ sở dữ liệu hay ghép trận theo Elo; giới hạn $20$ người dùng đồng thời ở gói miễn phí.
  - *Máy chủ chuyên dụng (ASP.NET Core + WebSockets):* Đứng sẵn ở tầng dịch vụ phía máy chủ nên kết nối tập trung, bảo mật với Supabase (OAuth 2.0, PostgreSQL lưu hồ sơ, Elo, trận đấu và ảnh đại diện).

### 3.2. Đoạn "Lộ trình khảo sát và quyết định lựa chọn kiến trúc"
> **Lộ trình khảo sát và quyết định lựa chọn kiến trúc:** Ở chặng đầu của Giai đoạn 1, nhóm chủ động **không đi theo hướng máy chủ chuyên dụng** nhằm đơn giản hóa bài toán triển khai và tránh độ phức tạp khi vận hành bản chạy Unity không giao diện (như với Unity NGO, Mirror Networking hay chế độ máy chủ chuyên dụng của Photon). Thay vào đó, nhóm triển khai bản thử nghiệm đối chứng trên **Photon Fusion 2** \cite{photon_fusion} ở chế độ chia sẻ phòng (máy chủ đám mây chỉ chuyển tiếp, máy khách tự chạy luật) để đo đạc hai cơ chế: đồng bộ đối tượng mạng và truyền luồng dữ liệu tin cậy.
>
> Kết quả đo sơ bộ trên $10$ lượt gửi gói phản hồi cho thấy mỗi cơ chế đều có đánh đổi rõ rệt. Cơ chế đồng bộ đối tượng mạng cho độ trễ tương đối ổn định (trung bình $194{,}60$ mili-giây, biến động $5{,}89$ mili-giây) nhưng vẫn vượt ngưỡng phản hồi dưới $150$ mili-giây theo yêu cầu NFR-03 ở Chương 2. Ngược lại, luồng dữ liệu tin cậy rất tiết kiệm dung lượng (tổng $70$ byte cho $10$ lượt đo) nhưng độ trễ và biến động lại quá lớn (trung bình $728{,}80$ mili-giây, biến động $271{,}11$ mili-giây). Quan trọng hơn, những giới hạn cố hữu của chế độ chia sẻ phòng (khó chống gian lận, giới hạn $20$ người dùng đồng thời, thiếu hệ thống tài khoản và khôi phục kết nối trọn vẹn) khiến phương án này không đáp ứng được yêu cầu vận hành hoàn chỉnh.
>
> Khi chuyển sang cân nhắc mô hình máy chủ chuyên dụng, nhóm nhận thấy dù NGO, Mirror và Photon đều hỗ trợ, việc đóng gói và vận hành bản chạy Unity không giao diện vẫn cồng kềnh so với một trò chơi cờ theo lượt. Ngược lại, nhờ toàn bộ khối logic trò chơi đã được viết bằng C\# thuần độc lập hoàn toàn với Unity, nhóm phát hiện có thể tự xây dựng **một máy chủ chuyên dụng gọn nhẹ, đơn giản và tự quản lý** bằng **ASP.NET Core (.NET 10)** \cite{aspnet_websockets} giao tiếp qua **WebSockets thuần** \cite{rfc6455}. Máy chủ này được đóng gói bằng Docker trên **Render** \cite{render} và kết nối trực tiếp với **Supabase** \cite{supabase} cho xác thực, cơ sở dữ liệu và lưu trữ ảnh đại diện. Đổi lại, nhóm tự triển khai các cơ chế quản lý phiên, kiểm tra mất kết nối và khôi phục trận đấu; chi tiết thiết kế cùng bảng số liệu đo đối chiếu giữa ba cấu hình thực nghiệm (hai cơ chế trên Photon Fusion 2 và máy chủ chuyên dụng ASP.NET Core) sẽ được trình bày ở Chương 5 và Chương 6.

## 4. Kiểm tra tác động và cách kiểm chứng
- **Tác động sang phần khác:** Không xâm phạm phần của Thiên Văn; thống nhất 100% số liệu ($194{,}60$ ms, $5{,}89$ ms, $728{,}80$ ms, $271{,}11$ ms, $70$ byte, ngưỡng NFR-03 $< 150$ ms) với Chương 2, Chương 5 và Chương 6.
- **Kiểm chứng sau khi sửa:** Rà soát lại cú pháp bảng `tabularx` và định dạng ngắt dòng tối đa 96 ký tự/dòng cho đoạn vừa cập nhật.

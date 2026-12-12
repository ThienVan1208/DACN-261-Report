# Kế hoạch phân loại, đổi tên và đưa 6 ảnh chụp màn hình mới vào báo cáo

## 1. Mục tiêu và phạm vi chỉnh sửa

- **Mục tiêu:** Rà soát nội dung 6 ảnh chụp màn hình mới do người dùng đặt tạm trong `Diagrams/images/`, di chuyển sang thư mục ảnh giao diện chuẩn của Chương 6 (`Content/Thực nghiệm và đánh giá/images/`) với tên tệp rõ nghĩa, xóa các tệp `Screenshot ...png` tạm trong `Diagrams/images/`, và tích hợp vào Mục 6.4 (*Kết quả giao diện bản thử nghiệm các màn hình trò chơi*) theo đúng trình tự trải nghiệm người dùng.
- **Xác nhận phạm vi phụ trách:** Toàn bộ thay đổi chỉ nằm trong phạm vi phụ trách của **Trần Nhật Đăng** (**Multiplayer** và **View Layer** — giao diện sảnh chờ trực tuyến, xác thực OAuth 2.0, ghép trận tự động và phòng tùy chỉnh tại Mục 6.4). Không chạm vào bất kỳ phần nào thuộc Core, AI hay Smart Customization của Nguyễn Thiên Văn.

## 2. Kết quả phân tích 6 ảnh chụp mới và danh sách tệp thay đổi

### 2.1. Phân loại và ánh xạ 6 ảnh mới

| Tệp hiện tại (`Diagrams/images/`) | Nội dung nhận diện | Đường dẫn đích đề xuất (`Content/Thực nghiệm và đánh giá/images/`) | Hành động |
| :--- | :--- | :--- | :--- |
| `Screenshot 2026-12-11 194308.png` | Sảnh chờ trực tuyến (tab Normal/Ranked, chưa đăng nhập): nút *Sign In With Google*, *Sign In With Facebook*, ô *Enter Name: Đăng Trần Nhật* | `ui_lobby_signin.png` | Di chuyển & đổi tên |
| `Screenshot 2026-12-11 194321.png` | Trang xác thực Google OAuth 2.0 trên trình duyệt chuyển tiếp về `*.supabase.co` | `ui_oauth_google.png` | Di chuyển & đổi tên *(lưu ý: có hiển thị email cá nhân, xem Ghi chú ở Mục 3)* |
| `Screenshot 2026-12-11 195908.png` | Trang xác thực Facebook OAuth 2.0 trên trình duyệt (*Continue as Đăng* cho *Convergence Chess*) | `ui_oauth_facebook.png` | Di chuyển & đổi tên |
| `Screenshot 2026-12-11 194348.png` | Sảnh chờ trực tuyến sau khi đăng nhập thành công: thông báo *Signed in!*, nút *Play* và *Log Out* | `ui_lobby_signed_in.png` | Di chuyển & đổi tên |
| `Screenshot 2026-12-11 194353.png` | Sảnh chờ trực tuyến đang ghép trận tự động: *Searching for Normal match...*, bộ đếm `00:01`, nút *Cancel* | `ui_lobby_matchmaking.png` | Di chuyển & đổi tên |
| `Screenshot 2026-12-11 194313.png` | Tab *Custom* trong sảnh chờ trực tuyến (*Enter Room Code...*, *Join Room*, *Create Room*, *Enter Name: Đăng Trần Nhật*) | `ui_lobby_custom.png` | Thay thế ảnh `ui_lobby_custom.png` cũ (tên cũ là `Player`) để đồng bộ tên người chơi và khung cắt với loạt ảnh mới |

### 2.2. Tệp LaTeX sẽ chỉnh sửa

- `Content/Thực nghiệm và đánh giá/main.tex`: chỉ chỉnh sửa trong phạm vi **Mục 6.4** (`\subsection{Kết quả giao diện bản thử nghiệm các màn hình trò chơi}`, hiện tại từ dòng 261 đến dòng 301).

## 3. Nội dung thay đổi dự kiến và lý do kỹ thuật/báo cáo

Toàn bộ ảnh chụp giao diện thực tế trong trò chơi hiện đang tập trung tại Mục 6.4 (Chương 6), trong khi Chương 5 (`Content/Multiplayer/main.tex`) chỉ trình bày kiến trúc và bảng số liệu đo mạng. Do đó, việc đặt loạt ảnh này vào Mục 6.4 giữ nguyên tính thống nhất của bố cục báo cáo.

### 3.1. Bố cục hình đề xuất trong Mục 6.4 (đã tiếp thu phản biện từ subagent giảng viên KHMT)

Để tránh lặp dài nhiều hình đơn lẻ và đảm bảo đúng trình tự thời gian từ lúc mở sảnh chờ đến khi tìm trận, các ảnh sảnh chờ trực tuyến được nhóm bằng `subfigure` (gói `subcaption` đã nạp sẵn trong `main.tex`) thành 3 cụm hình liên tiếp giữa `ui_squad_builder.png` và `ui_ingame_6x6.png`:

1. **Hình `fig:ui_oauth_flow` — Luồng đăng nhập tài khoản trực tuyến qua OAuth 2.0 (Supabase Auth):**
   - Hàng trên (2 ảnh ngang):
     - (a) `ui_lobby_signin.png`: Màn hình yêu cầu đăng nhập bằng Google (*Sign In With Google*) hoặc Facebook (*Sign In With Facebook*) tại sảnh chờ trực tuyến.
     - (b) `ui_oauth_google.png`: Trang xác thực tài khoản Google trên trình duyệt qua Supabase Auth.
   - Hàng dưới (1 ảnh căn giữa):
     - (c) `ui_oauth_facebook.png`: Trang xác thực tài khoản Facebook trên trình duyệt cho *Convergence Chess*.
   - *Lý do:* Giữ đúng trình tự thời gian (chọn đăng nhập trong game $\rightarrow$ xác thực trên trình duyệt) và đảm bảo chữ trên từng ảnh đủ lớn để đọc rõ trên khổ A4.

2. **Hình `fig:ui_lobby_matchmaking_flow` — Trạng thái sau khi đăng nhập và ghép trận tự động (Đấu thường/Đấu hạng):**
   - Xếp 2 ảnh ngang (`0.46\textwidth` mỗi ảnh):
     - (a) `ui_lobby_signed_in.png`: Trạng thái đã đăng nhập (*Signed in!*), sẵn sàng nhấn *Play* để tìm trận hoặc *Log Out*.
     - (b) `ui_lobby_matchmaking.png`: Trạng thái đang ghép trận tự động chế độ Đấu thường (*Searching for Normal match...*) kèm bộ đếm thời gian chờ và nút *Cancel*.

3. **Hình `fig:ui_lobby_custom_flow` — Giao diện tạo, tham gia và chờ sẵn sàng trong phòng đấu tùy chỉnh bằng mã $6$ ký tự:**
   - Xếp 2 ảnh ngang (`0.46\textwidth` mỗi ảnh), giữ nguyên hai nhãn con `fig:ui_lobby_custom` và `fig:ui_lobby_placeholder`:
     - (a) `ui_lobby_custom.png` (ảnh cập nhật mới): Tạo phòng (*Create Room*) hoặc nhập mã phòng tùy chỉnh (*Join Room*).
     - (b) `ui_lobby_online_ready.png`: Phòng chờ hiển thị mã phòng $6$ ký tự và trạng thái sẵn sàng (*Ready*).

### 3.2. Các điểm đã hiệu chỉnh sau phản biện subagent giảng viên KHMT

- **Trình tự hình hợp lý:** Đặt bước xác thực OAuth trên trình duyệt (`fig:ui_oauth_flow`) **trước** trạng thái đã đăng nhập và tìm trận (`fig:ui_lobby_matchmaking_flow`).
- **Tránh mâu thuẫn kiến trúc với Chương 5:** Không nhấn mạnh cụm *"chọn khu vực"* trong chú thích ảnh tab *Custom* (vì hệ thống hiện dùng một Dedicated Server trên Render; ô *Choose Region* trên giao diện chỉ giữ sẵn cho định hướng mở rộng đa vùng sau này).
- **Trau chuốt văn phong:** Sửa đoạn mở đầu Mục 6.4 tự nhiên hơn (*"hoàn thiện luồng giao diện tương tác giữa các màn hình chính trong Unity 6"*), bỏ lặp từ (*"phòng đấu tùy chỉnh bằng mã $6$ ký tự"*), và gắn đối chiếu tên nút tiếng Anh quan trọng trong chú thích để người đọc dễ dò trên ảnh.
- **Lưu ý bảo mật dữ liệu cá nhân (cần Nhật Đăng xác nhận):** Ảnh `Screenshot 2026-12-11 194321.png` (Google OAuth) đang hiển thị danh sách 5 địa chỉ email cá nhân thật. Khi duyệt kế hoạch, nhờ bạn xác nhận muốn **giữ nguyên ảnh gốc** hay **làm mờ (blur) phần địa chỉ email** trước khi đưa vào báo cáo.

## 4. Kiểm tra tác động và cách kiểm chứng sau khi sửa

- **Kiểm tra tác động:**
  - Không thay đổi bất kỳ tệp, hình ảnh hay đoạn văn nào thuộc phần Core, AI, Smart Customization của Thiên Văn (dòng 1–260 của `Content/Thực nghiệm và đánh giá/main.tex` giữ nguyên hoàn toàn).
  - Các nhãn tham chiếu cũ (`fig:ui_mainmenu`, `fig:ui_squad_placeholder`, `fig:ui_lobby_custom`, `fig:ui_lobby_placeholder`, `fig:ui_ingame_placeholder`) đều được bảo toàn.
- **Cách kiểm chứng sau khi thực hiện:**
  1. Kiểm tra `git status` xác nhận 6 tệp `Screenshot 2026-12-11 *.png` trong `Diagrams/images/` đã được dọn sạch và 6 tệp ảnh đặt đúng vị trí trong `Content/Thực nghiệm và đánh giá/images/`.
  2. Biên dịch lại báo cáo (`xelatex` / `latexmk`) để kiểm tra không có lỗi thiếu ảnh, lỗi tham chiếu (`??`) hoặc tràn lề.
  3. Mở kiểm tra trực quan các trang Mục 6.4 trong `main.pdf` (xuất ảnh trang PDF hoặc kiểm tra log biên dịch) để đảm bảo bố cục 3 cụm hình cân đối và rõ chữ.

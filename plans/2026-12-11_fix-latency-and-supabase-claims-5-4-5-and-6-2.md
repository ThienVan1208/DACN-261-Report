# Kế hoạch chỉnh sửa gộp: Tách bạch Dedicated Server – WebSockets khỏi Supabase, bổ sung Mục 3.3.2 và chuẩn hóa lập luận độ trễ (Mục 3.3.1, 3.3.2, 5.4.5 và 6.2)

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Rà soát và đồng bộ toàn bộ phần Multiplayer theo đúng kiến trúc thực tế và tính khách quan khoa học:
  1. **Tách hoàn toàn dịch vụ xác thực/CSDL (Supabase) khỏi tầng Dedicated Server – WebSockets** trong các phần so sánh và kết luận lựa chọn phương án mạng (Mục 3.3.1, Mục 5.4.5, Mục 6.2). Phần Supabase giữ độc lập ở Mục 5.4.4.
  2. **Diễn đạt đúng bản chất Dedicated Server:** nhấn mạnh vai trò **bên thứ ba trung lập** nằm hoàn toàn ngoài máy của hai người chơi để kiểm định chính xác nước đi và trạng thái trận đấu, ngăn can thiệp hoặc gian lận từ phía máy khách.
  3. **Khách quan về độ trễ mạng:** ghi rõ độ trễ khứ hồi đo được ($75{,}80\text{ ms}$, jitter $4{,}78\text{ ms}$) phản ánh điều kiện đo thực tế từ Việt Nam (tải thấp) so với Photon Fusion 2 chế độ Shared Mode và chịu ảnh hưởng lớn từ vị trí địa lý đặt máy chủ — không khẳng định Dedicated Server luôn thấp trễ hơn Photon ở mọi khu vực.
  4. **Áp dụng đầy đủ góp ý phản biện của `CS Lecturer Reviewer`:** tách câu dài, thống nhất đơn vị (`ms`, `bytes`), cân đối tiêu chí giữa 3 cột trong bảng kiến trúc Mục 5.4.5, và diễn đạt chính xác giới hạn CCU.
- **Phạm vi phụ trách:** Thuộc hoàn toàn phân hệ **Multiplayer** do **Trần Nhật Đăng** chủ trì. Không xâm phạm phần của Nguyễn Thiên Văn (Core, AI, Smart Customization).

## 2. Danh sách tệp và vị trí thay đổi
1. `Content/Nghiên cứu tổng quan/main.tex` — Mục **3.3.1**, dòng **453–460** và dòng **515–534**; bổ sung tiểu mục **3.3.2** ngay sau dòng **534**.
2. `Content/Multiplayer/main.tex` — Mục **5.4.5**, dòng **136**, **153**, **161–165**, **173–179** và **242–251**.
3. `Content/Thực nghiệm và đánh giá/main.tex` — Mục **6.2**, dòng **158–171**.

## 3. Nội dung thay đổi dự kiến

### 3.1. `Content/Nghiên cứu tổng quan/main.tex` (Mục 3.3.1)

**Đoạn mở đầu (dòng 453–460):**
```latex
Trong quá trình khảo sát, nhóm đã xem xét bốn hướng tiếp cận chính để triển khai chế độ đối
kháng trực tuyến cho \textit{Convergence Chess}: ba thư viện mạng phổ biến trong hệ sinh thái
Unity (Unity Netcode for GameObjects -- NGO, Mirror Networking và Photon Fusion 2
\cite{photon_fusion}) và hướng tự xây dựng Dedicated Server bằng ASP.NET Core giao tiếp qua
giao thức WebSockets chuẩn \cite{aspnet_websockets, rfc6455}, triển khai trên nền tảng Render
\cite{render}. Bảng \ref{tab:net_solutions} đối chiếu bốn phương án theo hệ sinh thái hạ tầng
và mức độ phù hợp khi triển khai Dedicated Server cho trò chơi cờ theo lượt.
```

**Hai đoạn chốt lựa chọn (dòng 515–534):**
```latex
Khi buộc phải chuyển sang Dedicated Server để có một bên thứ ba trung lập kiểm định mọi nước đi
và trạng thái trận đấu, vấn đề cốt lõi là chọn cách dựng máy chủ nào gọn nhất cho một trò chơi
cờ theo lượt. Nếu dùng NGO, Mirror hay chế độ Dedicated Server của Photon, máy chủ thực tế vẫn
là một bản game Unity bị tắt đồ họa và âm thanh, nhưng vẫn chạy vòng lặp khung hình và quản lý
cảnh của bộ máy trò chơi. Cách làm này rất cần cho game hành động 3D có vật lý trên máy chủ,
nhưng lại thừa thãi với một trò chơi cờ theo lượt vốn đã tách sạch phần luật chơi ra khỏi
Unity; đồng thời việc quản lý nhiều phòng đấu cùng lúc và triển khai trên hạ tầng web chuẩn sẽ
nặng nề hơn đáng kể.

Ngược lại, vì toàn bộ luật chơi đã được viết bằng C\# thuần độc lập với Unity, nhóm tận dụng
lợi thế này để xây dựng \textbf{một Dedicated Server nhỏ gọn bằng ASP.NET Core (.NET 10)}
\cite{aspnet_websockets} giao tiếp qua \textbf{WebSockets} \cite{rfc6455} và đóng gói bằng
Docker trên \textbf{Render} \cite{render}. Tầng máy chủ trận đấu này chỉ tập trung vào điều
phối phòng và thẩm định luật chơi, tách biệt với các dịch vụ tài khoản, cơ sở dữ liệu và lưu
trữ trên \textbf{Supabase} \cite{supabase}. Nhờ dùng lại trực tiếp lõi C\# thuần, nhóm giảm
đáng kể khối lượng cài đặt phía máy chủ, tránh trùng lặp logic với máy khách, đồng thời bảo đảm
vai trò bên thứ ba trung lập chống gian lận. Trong bài đo thăm dò sơ bộ tại cụm máy chủ triển
khai trên Render, giải pháp này đạt độ trễ khứ hồi trung bình $75{,}80\text{ ms}$ (đáp ứng
ngưỡng NFR-03; lưu ý độ trễ thực tế còn phụ thuộc vị trí địa lý của vùng đặt máy chủ). Phần
đánh đổi là nhóm phải tự cài đặt quản lý phiên, kiểm tra mất kết nối và khôi phục ván đấu. Chi
tiết thiết kế và bảng đối chiếu ba cấu hình đo thực nghiệm sẽ được trình bày ở Chương 5 và
Chương 6.
```

**Bổ sung tiểu mục 3.3.2 (ngay sau dòng 534):**
```latex
\subsubsection{Tách bạch dịch vụ tài khoản và cơ sở dữ liệu bằng Supabase}
Bên cạnh tầng máy chủ trận đấu xử lý giao tiếp thời gian thực qua WebSockets, hệ thống trực
tuyến còn cần các chức năng lưu trữ dữ liệu lâu dài gồm đăng nhập tài khoản, quản lý hồ sơ, lưu
trữ ảnh đại diện, điểm xếp hạng Elo và lịch sử kết quả trận đấu. Thay vì tự xây dựng quy trình
xác thực từ đầu và tự vận hành thêm máy chủ cơ sở dữ liệu riêng, nhóm tách riêng mảng này sang
nền tảng \textbf{Supabase} \cite{supabase}.

Cách tách biệt hai tầng mang lại ba lợi ích thiết thực. Thứ nhất, việc tận dụng sẵn dịch vụ xác
thực theo chuẩn OAuth 2.0/JWT giúp giảm đáng kể rủi ro bảo mật so với tự cài đặt đăng nhập. Thứ
hai, Supabase gom sẵn cơ sở dữ liệu quan hệ PostgreSQL, xác thực và kho lưu trữ tệp tin trên
cùng một nền tảng với mức miễn phí phù hợp giai đoạn thử nghiệm và dễ nâng cấp khi mở rộng quy
mô, giúp giảm công sức bảo trì hạ tầng cơ sở dữ liệu. Thứ ba, việc tách rời giữ cho Dedicated
Server trên Render gọn nhẹ, tập trung hoàn toàn vào điều phối phòng đấu và kiểm định luật chơi;
máy khách đăng nhập qua Supabase để nhận mã JWT gửi kèm khi kết nối trận đấu, còn Dedicated
Server xác thực mã này và chịu trách nhiệm ghi nhận kết quả, điểm Elo sau khi ván đấu kết thúc.
```

### 3.2. `Content/Multiplayer/main.tex` (Mục 5.4.5)

* **Dòng 136:** Đổi `"Dedicated Server trên Render và Supabase"` $\rightarrow$ `"Dedicated Server trên Render"`.
* **Dòng 153 (Bảng `tab:network_arch_compare`, tiêu đề cột 4):** Đổi `\textbf{Dedicated Server -- WebSockets (Render + Supabase)}` $\rightarrow$ `\textbf{Dedicated Server -- WebSockets (Render)}`.
* **Dòng 161–165 (Hàng 2 — Thẩm quyền và chống gian lận, cột 4):**
```latex
            Cao; máy chủ đóng vai trò bên thứ ba trung lập chạy lõi C\# thuần để kiểm định toàn
            bộ đội hình, nước đi và đồng hồ lượt. \\
```
* **Dòng 173–179 (Hàng 4 — đổi tên tiêu chí và cân đối 3 cột, bỏ nhận xét độ trễ trùng với bảng dưới và bỏ Supabase):**
```latex
        Kết nối lại và giới hạn vận hành &
            Chưa có cơ chế kết nối lại trọn vẹn; gói miễn phí giới hạn cứng $20$ người dùng đồng
            thời. &
            Thiếu cơ chế kết nối lại trọn vẹn; gói miễn phí giới hạn cứng $20$ người dùng đồng
            thời. &
            Hỗ trợ kết nối lại trong $60$ giây, không áp đặt ngưỡng cứng $20$ người dùng đồng
            thời như gói miễn phí Photon (phụ thuộc tài nguyên máy chủ); riêng gói miễn phí
            Render có trễ khởi động nguội $30$--$60$ giây. \\
```
* **Dòng 242–251 (Đoạn kết luận sau Bảng `tab:network_bench_summary`):**
```latex
Kết quả tại Bảng \ref{tab:network_bench_summary} cho thấy trong điều kiện đo thực tế từ Việt
Nam, cấu hình \textbf{Dedicated Server -- WebSockets} đặt trên Render đạt độ trễ trung bình
$75{,}80\text{ ms}$ (dao động từ $72$ đến $85\text{ ms}$, jitter $4{,}78\text{ ms}$), thấp và ổn
định hơn so với hai cơ chế thử nghiệm trên Photon Fusion 2 (chế độ Shared Mode). Tuy nhiên, vì
độ trễ mạng phụ thuộc mạnh vào vị trí địa lý và tuyến mạng tới từng cụm máy chủ (cụm Render thử
nghiệm nằm gần người chơi hơn cụm Photon Cloud, bên cạnh khả năng đường truyền trực tiếp ít
chặng trung chuyển hơn), kết quả này không mang ý nghĩa khẳng định Dedicated Server luôn nhanh
hơn Photon ở mọi khu vực. Đổi lại, do sử dụng định dạng văn bản JSON có tên trường tường minh
để dễ đọc và bảo trì thay vì luồng nhị phân nén chặt, tổng dung lượng $10$ lần thăm dò đạt
$1{.}472\text{ bytes}$ (khoảng $147\text{ bytes}$ mỗi lần), cao hơn mức $320\text{ bytes}$ và
$70\text{ bytes}$ của Photon. Với trò chơi chiến thuật theo lượt chỉ trao đổi vài chục nước đi
mỗi ván, chi phí vài kilobyte này là không đáng kể. Yếu tố quyết định để nhóm chuyển sang
Dedicated Server là việc có một bên thứ ba trung lập nằm hoàn toàn ngoài máy của hai người chơi
để kiểm định chính xác mọi nước đi và trạng thái trận đấu, ngăn chặn can thiệp hay gian lận từ
phía máy khách.
```

### 3.3. `Content/Thực nghiệm và đánh giá/main.tex` (Mục 6.2, dòng 158–171)

```latex
    \item \textbf{Độ trễ và độ ổn định đo được trong cấu hình thử nghiệm:} Ở phép đo thăm dò
        bước đầu từ Việt Nam trong điều kiện tải thấp, máy chủ ASP.NET Core trên Render đạt độ
        trễ khứ hồi trung bình \textbf{$75{,}80\text{ ms}$} và biến động độ trễ (jitter)
        \textbf{$4{,}78\text{ ms}$}, thấp hơn mức $194{,}60\text{ ms}$ (jitter $5{,}89\text{ ms}$)
        của đồng bộ đối tượng và $728{,}80\text{ ms}$ (jitter $271{,}11\text{ ms}$) của luồng dữ
        liệu tin cậy trên Photon Fusion (Shared Mode), đáp ứng ngưỡng dưới $150\text{ ms}$ của
        NFR-03. Cần lưu ý sự chênh lệch này chịu ảnh hưởng trực tiếp từ khoảng cách địa lý tới
        vùng đặt máy chủ thử nghiệm (cùng khả năng kết nối trực tiếp Client--Server ít chặng
        trung chuyển hơn), nên độ trễ thực tế sẽ thay đổi tùy vị trí triển khai máy chủ chứ
        không mặc định thấp hơn Photon trong mọi kịch bản.
    \item \textbf{Đánh đổi hợp lý về dung lượng bản tin JSON:} Tổng dung lượng $10$ lần thăm dò
        trên WebSockets đạt $1{.}472\text{ bytes}$ (trung bình khoảng $147\text{ bytes}$/lần),
        cao hơn mức $320\text{ bytes}$ và $70\text{ bytes}$ của hai cơ chế Photon do dùng định
        dạng văn bản JSON có tên trường tường minh giúp dễ mở rộng và gỡ lỗi. Với trò chơi cờ
        chiến thuật theo lượt có tần suất gửi lệnh thấp, chi phí vài kilobyte mỗi ván là đánh
        đổi nhỏ để có một bên thứ ba trung lập nằm ngoài máy người chơi kiểm định chính xác mọi
        nước đi và trạng thái trận đấu, ngăn gian lận từ phía máy khách.
```

## 4. Kiểm tra tác động và cách kiểm chứng
- **Tác động sang phần khác:** Chỉ sửa đúng 3 mục thuộc phạm vi Multiplayer của Nhật Đăng; không ảnh hưởng các mục khác hay phần của Thiên Văn.
- **Kiểm chứng sau khi sửa:**
  1. Đọc lại các đoạn đã sửa ở cả 3 tệp `.tex` để kiểm tra cú pháp LaTeX, cân đối bảng `tabularx`, thống nhất đơn vị (`ms`, `bytes`) và đảm bảo không còn chỗ nào gộp nhầm WebSockets Server với Supabase trong phần so sánh mạng.

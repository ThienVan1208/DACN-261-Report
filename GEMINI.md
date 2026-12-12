# Quy tắc riêng của dự án

- Workspace này là dự án báo cáo cho dự án Convergence Chess của ConvergenceChess.
- Mọi nội dung trao đổi, phân tích, biên soạn và chỉnh sửa trong phạm vi workspace này phải tuân theo ngữ cảnh đây là báo cáo của dự án Convergence Chess thuộc ConvergenceChess.
- **Bắt buộc đọc đồng thời cả quy tắc dự án và quy tắc báo cáo:** Trước mọi thao tác rà soát, soạn mẫu, chỉnh sửa văn bản hoặc cập nhật sơ đồ, Agent BẮT BUỘC đọc đầy đủ tệp quy tắc này (`GEMINI.md` ở thư mục gốc của workspace báo cáo) lẫn quy tắc và bộ nhớ của workspace mã nguồn (nếu có trên máy, ví dụ `GEMINI.md` và `MEMORY.md` của dự án Unity ConvergenceChess), đồng thời đối chiếu thuật ngữ đang dùng thực tế trong các chương báo cáo để tránh sai lệch.

## Quy trình bắt buộc trước mọi chỉnh sửa (Kế hoạch trong `plans/`)

- Từ nay trở đi, trước **mọi** thao tác chỉnh sửa tệp trong workspace (bao gồm nội dung LaTeX, sơ đồ, tài liệu hoặc tệp cấu hình), Agent **BẮT BUỘC** phải viết trước một bản kế hoạch chi tiết lưu vào thư mục `plans/` (ví dụ: `plans/YYYY-MM-DD_<mo-ta-ngan>.md`).
- Mỗi tệp kế hoạch trong `plans/` phải trình bày rõ:
  1. Mục tiêu và phạm vi chỉnh sửa (xác nhận nằm trong phạm vi phụ trách của **Nhật Đăng**).
  2. Danh sách các tệp và mục cụ thể sẽ thay đổi.
  3. Nội dung thay đổi dự kiến và lý do kỹ thuật/báo cáo.
  4. Kiểm tra tác động sang các phần khác (đảm bảo không xâm phạm phần của Thiên Văn) và cách kiểm chứng sau khi sửa.
- **Chờ duyệt trước khi sửa:** Sau khi ghi tệp kế hoạch vào `plans/`, Agent **BẮT BUỘC dừng lại, báo cho người dùng (Nhật Đăng) xem xét và chờ xác nhận duyệt** rồi mới được phép chỉnh sửa các tệp đích. Tuyệt đối không tự ý thực hiện chỉnh sửa khi kế hoạch chưa được duyệt.

## Phân biệt báo cáo đồ án và tài liệu mã nguồn (codebase document)

- Đây là **báo cáo đồ án**, tuyệt đối không viết theo văn phong tài liệu kỹ thuật mã nguồn (codebase document).
- Áp dụng thống nhất cho toàn bộ các phần thuộc phạm vi chỉnh sửa (bao gồm cả **Multiplayer** và **View Layer**), nghiêm cấm đưa các yếu tố đặc thù của tài liệu mã nguồn vào nội dung báo cáo:
  - Không ghi đường dẫn thư mục, tên tệp mã nguồn/cấu hình, tên lớp, tên hàm, tên biến, tên khóa/cờ cấu hình hay mã checkpoint nội bộ.
  - Không dùng tiếng lóng phát triển phần mềm (ví dụ: codebase, repo, HEAD, fallback, race condition, comment đóng băng, Inspector...).
  - Không nhồi nhét thuật ngữ kỹ thuật tiếng Anh dày đặc; mọi khái niệm kiến trúc, thuật toán và xử lý phải được trình bày bằng văn phong báo cáo tiếng Việt mạch lạc, dễ hiểu. Chỉ giữ tên riêng công nghệ hoặc tên ngắn gọn của phương pháp khoa học cần trích dẫn, kèm diễn giải tiếng Việt rõ nghĩa.
  - **Không dịch word-by-word, không viết đao to búa lớn, viết cho con người đọc:** Tuyệt đối không dịch gượng ép từng chữ từ tiếng Anh hay chép nguyên câu chữ từ mã nguồn; không dùng văn phong khoa trương, hàn lâm giả tạo hoặc dồn quá nhiều ý kỹ thuật vào một câu dài khó thở. Ưu tiên câu ngắn rõ chủ ngữ, giải thích thẳng lý do thiết kế và cách hoạt động để người đọc bình thường nắm được ngay.

## Quy trình phản biện bắt buộc bằng subagent giảng viên Khoa học máy tính

- Mỗi khi chuẩn bị đề xuất một đoạn viết mới hoặc đoạn chỉnh sửa cho báo cáo, Agent BẮT BUỘC tạo một subagent (dùng `invoke_subagent`, ví dụ vai trò `CS Lecturer Reviewer`) đóng giả **một giảng viên Khoa học máy tính không biết gì trước về dự án**, chỉ đưa cho subagent đúng đoạn chỉnh sửa kèm ngữ cảnh liên quan trong báo cáo (không mớm thông tin mã nguồn bên ngoài).
- Subagent có nhiệm vụ đọc để tự hiểu đồ án và phản biện thẳng thắn theo 4 tiêu chí:
  1. **Độ dễ hiểu:** Người ngoài dự án đọc có hiểu luồng và bản chất không? Chỗ nào bị nhảy bước, thiếu ngữ cảnh hoặc mơ hồ?
  2. **Văn phong:** Có chỗ nào bị dịch word-by-word gượng gạo, viết đao to búa lớn hoặc nặng mùi tài liệu mã nguồn không?
  3. **Tính nhất quán:** Có mâu thuẫn nào về số liệu, thuật ngữ hoặc lập luận với các phần khác của báo cáo không?
  4. **Câu hỏi phản biện hội đồng:** Nếu giữ nguyên cách viết này, giảng viên phản biện có thể hỏi xoáy điểm nào?
- Agent chính chỉ được trình bày bản đề xuất cuối (hoặc cập nhật vào báo cáo sau khi người dùng duyệt) khi đã rà soát và khắc phục các điểm yếu mà subagent giảng viên chỉ ra.

## Phạm vi tác nhân AI (Agent bot) trong báo cáo

- Về phần tác nhân AI (Agent bot), báo cáo chỉ sử dụng hai hướng tác nhân chính là **Hybrid Bot** và **LLM Bot** (không trình bày dàn trải các lớp bot nội bộ hay tác nhân thử nghiệm rời rạc ngoài hai hướng này).
- Không trình bày Behavioral Cloning, DAgger, NeuralMinimax và NNUE chuẩn; về mạng đánh giá nhanh chỉ dùng **Residual NNUE**.
- Phần thực nghiệm AI trình bày theo khung nghiên cứu cắt bỏ từng thành phần (mạng chính sách thuần, Minimax, Minimax kết hợp Residual NNUE, Hybrid Bot, LLM Bot), trong đó mạng tự quyết định nước đi và Minimax thuần là các mốc đối chứng truyền thống.
- Số liệu thực nghiệm phải lấy từ kết quả đo thực tế, ghi rõ số trận và khoảng tin cậy; không khẳng định vượt trội khi số liệu không chứng minh được (ví dụ không nêu LLM Bot hay Hybrid Bot mạnh hơn nhau khi chưa đối đầu trực tiếp).

## Phân công phụ trách và nguyên tắc chống xung đột `GEMINI.md`

- Tệp `GEMINI.md` này là **quy tắc dùng chung cho cả hai thành viên** (được theo dõi trong Git). **Tuyệt đối không tự ý chỉnh sửa `GEMINI.md` để đổi tên "người dùng hiện tại"** qua lại giữa các phiên làm việc nhằm tránh xung đột Git (merge conflict).
- Thay vào đó, Agent xác định người dùng hiện tại dựa trên tài khoản máy / ngữ cảnh hội thoại (hoặc hỏi xác nhận ngắn gọn nếu chưa rõ) và tuân thủ ranh giới phụ trách sau:
  - **Nguyễn Thiên Văn** phụ trách: **Core / Logic trò chơi**, **AI (Agent bot)** (`Content/Core và AI/main.tex` và các mục liên quan ở Chương 6) và **Smart Customization**, cùng các sơ đồ `01`, `02`, `03`, `08`, `09`, `10`, `11`, `11a`, `11b`.
  - **Trần Nhật Đăng** phụ trách: **Multiplayer** (`Content/Multiplayer/main.tex` và các mục liên quan ở Chương 6) và **View Layer** (`Content/View Layer/main.tex`), cùng các sơ đồ `04_class_network`, `05_class_view_ui`, `06_seq_pvp_online_lobby`, `07_seq_pvp_online_move`.
- **Nguyên tắc không xâm phạm:** Khi làm việc với một thành viên, tuyệt đối không tự ý chỉnh sửa, viết lại hoặc can thiệp vào phần nội dung hay sơ đồ thuộc phạm vi của thành viên còn lại, trừ khi có mệnh lệnh ngoại lệ rõ ràng từ người dùng.

## Định hướng thương mại hóa cho phân hệ Smart Customization (SC)

- Mục tiêu của dự án là hướng tới sản phẩm có thể thương mại hóa, do đó toàn bộ phân hệ **Smart Customization** (từ khâu sinh nhãn trong giai đoạn huấn luyện đến khâu vận hành thực tế) **đã loại bỏ hoàn toàn các mô hình/thành phần phi thương mại** (**IC-Light** và **HRN** đã bị gỡ bỏ triệt để).
- Khâu sinh nhãn trong giai đoạn huấn luyện sử dụng chuỗi công cụ sạch bản quyền thương mại: **FairFace** (`CC BY 4.0`), **Google GNM Head v3.0** (`Apache-2.0`), **Depth Anything V2 Small** (`Apache-2.0`), **MediaPipe** (`Apache-2.0`) và **MPFB v2** (`CC0`).
- Luồng sản phẩm chính thức chỉ sử dụng quy trình Smart Customization do nhóm tự xây dựng (mạng học sinh một nhánh ONNX thuần điểm mốc dự đoán 60 thông số hình thái 3D, chiếu ngược kết cấu PyTorch3D, khử bóng đối xứng và tạo bản đồ pháp tuyến sạch tự cài đặt, vật liệu mắt và hệ thống 14 kiểu tóc 3D dùng chung cho hai giới).
- Các công trình nghiên cứu như **MeInGame**, **HRN**, **IC-Light** chỉ được trình bày ở vai trò **phương pháp tham khảo ngoài thực tế / nghiên cứu liên quan** hoặc các phương án đã khảo sát và loại bỏ vì ràng buộc bản quyền phi thương mại.

## Nguồn sơ đồ hệ thống (Draw.io)

- Sơ đồ thuộc phạm vi của **Trần Nhật Đăng** gồm `04_class_network`, `05_class_view_ui`, `06_seq_pvp_online_lobby`, `07_seq_pvp_online_move`; sơ đồ thuộc phạm vi của **Nguyễn Thiên Văn** gồm `01`, `02`, `03`, `08`, `09`, `10`, `11`, `11a`, `11b`. Tất cả được quản lý bằng tệp Draw.io trong `Diagrams/drawio/` và ảnh PNG 300 DPI trong `Diagrams/images/`. Khi cập nhật sơ đồ thuộc phạm vi được phép, sửa tệp `.drawio` tương ứng và xuất lại `.png` vào `Diagrams/images/`.
- **Quy tắc đồng bộ bắt buộc với Google Drive:** Trước khi chỉnh sửa hoặc gộp tab vào `Diagrams/drawio/ConvergenceChess_All_Diagrams.drawio` để đẩy lên Drive, Agent **BẮT BUỘC tải bản mới nhất từ Google Drive (`18V4LbjHrrtQ45j0OelKueFXmrkUPrJsk`) về trước** để không ghi đè mất các phần người dùng đã chỉnh tay trên web (`Ctrl+S`), sau đó mới gộp thay đổi và dùng `gdrive mutate update 18V4LbjHrrtQ45j0OelKueFXmrkUPrJsk <path>` để giữ nguyên đường link.
- Thông tin tham khảo tệp gộp Draw.io hiện có (tài khoản Google Drive `ngvan12082005@gmail.com`):
  - **Link Draw.io gộp:** `https://app.diagrams.net/#G18V4LbjHrrtQ45j0OelKueFXmrkUPrJsk`
  - **Link Google Drive:** `https://drive.google.com/file/d/18V4LbjHrrtQ45j0OelKueFXmrkUPrJsk/view?usp=drivesdk` (File ID: `18V4LbjHrrtQ45j0OelKueFXmrkUPrJsk`).
  - **Tệp gộp cục bộ:** `Diagrams/drawio/ConvergenceChess_All_Diagrams.drawio`.

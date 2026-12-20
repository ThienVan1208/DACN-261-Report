# Kế hoạch: chuẩn hóa tài liệu tham khảo, trích dẫn và thuật ngữ bảng chuyển vị

Ngày lập: 2026-12-19. Người yêu cầu: Nguyễn Thiên Văn (đã xác nhận ngoại lệ cho phép chỉnh thêm các thẻ `\cite` và tiêu đề mục tài liệu tham khảo liên quan mảng Multiplayer của Trần Nhật Đăng, không sửa nội dung văn bản kỹ thuật của Multiplayer/View Layer).

## 1. Mục tiêu và phạm vi chỉnh sửa

- Chuẩn hóa thuật ngữ tiếng Việt **"bảng hoán vị"** -> **"bảng chuyển vị"** (*transposition table*) trên toàn báo cáo.
- Sửa 3 điểm chuyên môn/ngữ nghĩa được phát hiện qua kiểm tra và phản biện bằng subagent giảng viên Khoa học máy tính:
  1. Tách rạch ròi nguồn NNUE gốc khỏi thiết kế hiệu chỉnh phần dư của nhóm ở Mục 5.2.2 (tránh gây hiểu nhầm Stockfish NNUE học phần dư hay nhóm cài đặt cập nhật gia tăng bộ tích lũy).
  2. Sửa câu mô tả **FLAME** ở Mục 3.5.1 (FLAME là mô hình đầu 3D tham số, DECA là phương pháp tái tạo từ ảnh đơn lẻ xây dựng trên FLAME).
  3. Nêu rõ khái niệm **hiệu ứng chân trời** (*horizon effect*) trước `\cite{berliner1973}` ở Mục 3.4.2.
- Bổ sung các trích dẫn còn thiếu cho các công trình nghiên cứu và công cụ lõi đã nêu đích danh (Transposition Table, LMR, AlphaZero, DECA, FLAME, Blender, ONNX, Gemini API, Unity NGO, Mirror Networking; gắn lại `\cite{unity6}` và `\cite{cockburn}` đúng vị trí giới thiệu đầu tiên).
- Cắt các vị trí `\cite` bị lặp quá dày trong cùng một tiểu mục (MPFB v2 ở Mục 3.1.4, cụm mạng ở Mục 3.3.1, MeInGame ở Mục 5.3.3).
- Nâng cấp các nguồn Wiki có bản gốc mở miễn phí (Minimax -> Shannon 1950 PDF miễn phí; Zobrist -> Zobrist 1970 PDF miễn phí ĐH Wisconsin; Transposition Table -> Greenblatt et al. 1967 MIT DSpace miễn phí), giữ nguồn web mở miễn phí cho LMR (`Chess Programming Wiki -- Late Move Reductions`) để bảo đảm **100% các link thêm mới/thay thế đều mở đọc liền không tốn phí**.
- Chuẩn hóa hình thức `Content/Tài liệu tham khảo/main.tex`: thống nhất rút gọn `et al.` cho mọi bài từ 7 tác giả trở lên, bỏ ngoặc viết tắt tự thêm khỏi tiêu đề in nghiêng `\textit{...}`, bổ sung số tập/trang còn thiếu, đồng bộ ngày truy cập và sắp xếp lại toàn bộ danh mục theo **thứ tự xuất hiện lần đầu `[1]`--`[38]`**.
- **Ranh giới phạm vi:** Không chỉnh sửa bất kỳ nội dung kỹ thuật hay tệp nào trong `Content/Multiplayer/main.tex`, `Content/View Layer/main.tex` hoặc sơ đồ `.drawio` (các sơ đồ hiện chỉ dùng tiếng Anh `Transposition`, không có chữ "bảng hoán vị").

## 2. Danh sách tệp và mục cụ thể sẽ thay đổi

1. `Content/Nghiên cứu tổng quan/main.tex`:
   - Mục 3.1.3.a (dòng 185, 270): gắn `\cite{unity6}` ở câu giới thiệu URP trong Unity 6 và bỏ lặp ở câu kết luận (hoặc giữ gọn 1 lần tại lần đầu).
   - Mục 3.1.4.a--d (dòng 283, 290, 306, 351, 368): gắn `\cite{blender}` ở câu giới thiệu Blender; giữ `\cite{mpfb2}` ở dòng 290 (và dòng 728), bỏ 3 lần lặp ở dòng 306, 351, 368.
   - Mục 3.2.2 (dòng 420): gắn `\cite{cockburn}` ngay lần đầu giới thiệu kiến trúc Hexagonal (Ports and Adapters).
   - Mục 3.3.1 (dòng 449--536, chỉ chỉnh thẻ `\cite`, không đổi câu chữ nội dung Multiplayer): thêm `\cite{unity_ngo}` sau `NGO`, `\cite{mirror_docs}` sau `Mirror Networking` ở dòng 449; gỡ các `\cite` lặp dày trong cùng tiểu mục ở dòng 497, 519--522 (giữ `\cite{supabase}` ở dòng 522, bỏ lặp ở dòng 536).
   - Mục 3.4.1 Bảng 9 (dòng 585): gắn `\cite{alphazero}` cho dòng `AlphaZero`.
   - Mục 3.4.2 (dòng 626--649): đổi `cpw_minimax` -> `shannon1950`, đổi `bảng hoán vị` -> `bảng chuyển vị`, đổi `cpw_zobrist` -> `zobrist1970`, bổ sung `\cite{greenblatt1967}` cho bảng chuyển vị, thêm cụm *hiệu ứng chân trời (\textit{horizon effect})* trước `\cite{berliner1973}`, bổ sung `\cite{cpw_lmr}` ở cuối câu LMR.
   - Mục 3.5.1 (dòng 712): sửa câu mô tả FLAME/DECA/HRN kèm `\cite{deca}`, `\cite{flame}`, `\cite{hrn}`.
2. `Content/Core và AI/main.tex`:
   - Mục 5.2.2 (dòng 114, 131): đổi `bảng hoán vị` -> `bảng chuyển vị`.
   - Mục 5.2.2 (dòng 132): viết lại câu mở đầu mục Residual NNUE cho chính xác chuyên môn và đặt `\cite{nnue, nnue_stockfish}` đúng chỗ.
   - Mục 5.2.3 (dòng 174): gắn `\cite{gemini_api}` tại lần đầu nhắc `Gemini API`.
   - Mục 5.3.1 (dòng 362): gắn `\cite{onnx}` tại lần đầu mô tả xuất định dạng ONNX.
   - Mục 5.3.3 (dòng 411): bỏ 1 lần lặp `\cite{meingame}` (đã trích ở dòng 382 ngay phía trên).
3. `Content/Tài liệu tham khảo/main.tex`:
   - Thay `cpw_minimax` -> `shannon1950`, `cpw_zobrist` -> `zobrist1970`.
   - Thêm 10 mục mới: `blender`, `unity_ngo`, `mirror_docs`, `alphazero`, `greenblatt1967`, `cpw_lmr`, `deca`, `flame`, `gemini_api`, `onnx`.
   - Chuẩn hóa các mục cũ (`photon_fusion`, `aspnet_websockets`, `mlagents`, `nnue`, `funsearch`, `cockburn`, `mediapipe`, `iclight`, `hrn`, `pytorch3d`, `gnm`, `depthanythingv2`) theo đúng quy tắc rút gọn `et al.` từ 7 tác giả trở lên, tiêu đề nguyên gốc và sắp xếp lại đúng thứ tự xuất hiện `[1]`--`[38]`.

## 3. Kiểm chứng đường dẫn đọc miễn phí (không tốn phí) cho các nguồn mới và thay thế

Toàn bộ các link mới/cập nhật đã được kiểm tra trực tiếp ngày 19/12/2026:

| Mã khóa | Nguồn | Đường dẫn mở miễn phí đã xác thực | Kết quả kiểm trực tiếp |
|---|---|---|---|
| `shannon1950` | Shannon (1950) -- Minimax / cờ máy | `https://vision.unipv.it/IA1/ProgrammingaComputerforPlayingChess.pdf` | HTTP 200, PDF 180 KB mở đọc liền miễn phí |
| `zobrist1970` | Zobrist (1970 / tái bản 1990) -- Zobrist Hashing | `https://research.cs.wisc.edu/techreports/1970/TR88.pdf` | HTTP 200, PDF 786 KB ĐH Wisconsin mở đọc liền miễn phí |
| `greenblatt1967` | Greenblatt, Eastlake & Crocker (1967) -- Transposition Table (Mac Hack VI) | `https://hdl.handle.net/1721.1/6176` | MIT DSpace chính thức, mở xem/tải PDF miễn phí (thay vì Marsland 1986 bị tường phí SAGE) |
| `cpw_lmr` | Chess Programming Wiki -- Late Move Reductions | `https://www.chessprogramming.org/Late_Move_Reductions` | HTTP 200, mở đọc liền miễn phí (thay vì Hoki & Muramatsu 2012 bị tường phí Elsevier) |
| `alphazero` | Silver et al. (2017) -- AlphaZero | `https://arxiv.org/abs/1712.01815` | HTTP 200, arXiv mở PDF miễn phí (thay vì *Science* có tường phí) |
| `deca` | Feng et al. (2021) -- DECA | `https://arxiv.org/abs/2012.04012` | HTTP 200, arXiv mở PDF miễn phí |
| `flame` | Li et al. (2017) -- FLAME | `https://download.is.tue.mpg.de/flame/flame_paper.pdf` và `https://flame.is.tue.mpg.de/` | Cả hai HTTP 200, PDF 40 MB + trang dự án Viện Max Planck miễn phí |
| `gnm` | Ploumpis et al. (2026) -- GNM Head v3.0 | `https://arxiv.org/abs/2607.23687` và `https://github.com/google/GNM` | Cả hai HTTP 200, arXiv PDF + mã nguồn Apache-2.0 miễn phí |
| `blender` | Blender Reference Manual | `https://docs.blender.org/manual/en/latest/` | HTTP 200, tài liệu chính thức miễn phí |
| `onnx` | ONNX Standard | `https://onnx.ai/` | HTTP 200, trang chính thức miễn phí |
| `gemini_api` | Gemini API Documentation | `https://ai.google.dev/gemini-api/docs` | HTTP 200, tài liệu Google chính thức miễn phí |
| `unity_ngo` | Unity Netcode for GameObjects | `https://docs-multiplayer.unity3d.com/netcode/current/about/` | HTTP 200, tài liệu Unity chính thức miễn phí |
| `mirror_docs` | Mirror Networking Documentation | `https://mirror-networking.gitbook.io/docs` | HTTP 200, tài liệu chính thức miễn phí |
| `aspnet_websockets` | ASP.NET Core & WebSockets Docs | `https://learn.microsoft.com/en-us/aspnet/core/` và `https://learn.microsoft.com/en-us/aspnet/core/fundamentals/websockets` | Cả hai HTTP 200, Microsoft Learn miễn phí |

*Lưu ý minh bạch:* Trong các mục **đã có sẵn từ trước**, 3 bài kinh điển (`knuth1975` Elsevier, `akl1977` ACM DL, `schaeffer1989` IEEE Xplore) trỏ tới DOI nhà xuất bản (đọc miễn phí phần tóm tắt, toàn văn PDF yêu cầu tài khoản thư viện). Toàn bộ 35/38 mục còn lại (bao gồm 100% mục mới/cập nhật và `funsearch` Open Access trên *Nature*) đều mở đọc toàn văn miễn phí.

## 4. Nội dung thay đổi chi tiết dự kiến

### 4.1. Sửa câu văn kỹ thuật (3 đoạn đã qua phản biện subagent giảng viên KHMT)

1. **`Content/Nghiên cứu tổng quan/main.tex` (Mục 3.4.2, dòng 637--649):**
   - Đổi `Bảng hoán vị Zobrist` -> `Bảng chuyển vị Zobrist`, `bảng hoán vị (\textit{transposition table})` -> `bảng chuyển vị (\textit{transposition table} \cite{greenblatt1967})`, `\cite{cpw_zobrist}` -> `\cite{zobrist1970}`, bổ sung `hiệu ứng chân trời (\textit{horizon effect})` trước `\cite{berliner1973}`, gắn `\cite{cpw_lmr}` cuối câu mục LMR.
   - Đổi `\cite{cpw_minimax}` ở dòng 626 -> `\cite{shannon1950}`.
2. **`Content/Nghiên cứu tổng quan/main.tex` (Mục 3.5.1, dòng 712):**
   - Sửa thành: `\item \textbf{Tái tạo lưới 3D theo cấu trúc lưới riêng từ ảnh đơn lẻ (như DECA \cite{deca} dựa trên mô hình đầu tham số FLAME \cite{flame}, hay HRN \cite{hrn}):}`
3. **`Content/Core và AI/main.tex` (Mục 5.2.2, dòng 114, 131, 132):**
   - Dòng 114, 131: đổi `bảng hoán vị` -> `bảng chuyển vị`.
   - Dòng 132: sửa thành: `\item \textbf{Mạng đánh giá nhanh hiệu chỉnh phần dư (Residual NNUE):} Lấy cảm hứng từ kiến trúc mạng đánh giá nông đầu vào thưa trên CPU của NNUE \cite{nnue, nnue_stockfish}, nhóm xây dựng mô hình hiệu chỉnh phần dư: thay vì dự đoán toàn bộ điểm thế cờ từ đầu, mạng giữ điểm đánh giá viết tay $V_{\text{base}}(s)$ làm nền (\textit{baseline}) và chỉ học phần hiệu chỉnh nhỏ cho các tình huống chiến thuật tinh tế mà luật viết tay khó mô tả.`

### 4.2. Thứ tự đánh số mới `[1]`--`[38]` trong `Content/Tài liệu tham khảo/main.tex` (theo thứ tự xuất hiện lần đầu)

1. `unity6` -> 2. `mlagents` -> 3. `aspnet_websockets` -> 4. `blender` -> 5. `mpfb2` -> 6. `cockburn` -> 7. `unity_ngo` -> 8. `mirror_docs` -> 9. `photon_fusion` -> 10. `rfc6455` -> 11. `render` -> 12. `supabase` -> 13. `alphazero` -> 14. `nnue` -> 15. `nnue_stockfish` -> 16. `funsearch` -> 17. `shannon1950` -> 18. `knuth1975` -> 19. `akl1977` -> 20. `schaeffer1989` -> 21. `zobrist1970` -> 22. `greenblatt1967` -> 23. `berliner1973` -> 24. `cpw_lmr` -> 25. `ppo` -> 26. `potential_shaping` -> 27. `deca` -> 28. `flame` -> 29. `hrn` -> 30. `meingame` -> 31. `iclight` -> 32. `gnm` -> 33. `depthanythingv2` -> 34. `fairface` -> 35. `mediapipe` -> 36. `pytorch3d` -> 37. `gemini_api` -> 38. `onnx`.

Quy tắc tác giả thống nhất áp dụng cho toàn bộ 38 mục: bài từ 1--5 tác giả ghi đầy đủ; bài từ 7 tác giả trở lên rút gọn dạng `Họ, T., et al.` (áp dụng đồng nhất cho `mlagents`, `alphazero`, `funsearch`, `gnm`, `depthanythingv2`, `mediapipe`, `pytorch3d`).

## 5. Kiểm tra tác động và kiểm chứng sau khi sửa

- **Tác động sang phần khác:** Không sửa `Content/Multiplayer/main.tex`, `Content/View Layer/main.tex`, hay các sơ đồ. Toàn bộ khóa `\cite` cũ mà `Multiplayer/main.tex` đang gọi (`aspnet_websockets`, `render`, `rfc6455`, `supabase`, `photon_fusion`) được giữ nguyên tên khóa để bảo đảm biên dịch không lỗi.
- **Kiểm chứng sau khi thực thi:**
  1. Quét tự động toàn bộ thư mục `Content/` bảo đảm `0` undefined citation, `0` unused bibitem, `0` lần xuất hiện còn sót của cụm `"bảng hoán vị"`, và thứ tự xuất hiện đầu tiên khớp tuyệt đối `[1]`--`[38]`.
  2. Biên dịch lại `main.tex` bằng `xelatex` (2 lượt để cập nhật `.aux` và số trích dẫn) và kiểm tra `main.log` không phát sinh cảnh báo citation/reference.
  3. Đọc lại các đoạn đã sửa trên đĩa để đối chiếu với kế hoạch trước khi báo cáo kết quả.

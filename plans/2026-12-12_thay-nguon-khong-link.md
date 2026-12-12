# Kế hoạch: thay nguồn không có link và chỉnh các câu dẫn chứng

Ngày lập: 2026-12-12. Người yêu cầu: Nguyễn Thiên Văn (phương án 2: thay bằng nguồn có link nói cùng nội dung).

## 1. Phạm vi

- `Content/Tài liệu tham khảo/main.tex`: bỏ 3 mục không có link, thêm 4 mục mới, thêm link cho Ng et al.
- `Content/Nghiên cứu tổng quan/main.tex`: sửa 4 chỗ trích dẫn (dòng 626, 631, 636, 640).
- `Content/Core và AI/main.tex` dòng 126: không đổi nội dung, mục Ng et al. được giữ.

## 2. Nguồn thay thế (đã kiểm tra truy cập)

| Cũ | Mới | Link | Kết quả kiểm |
|---|---|---|---|
| `russell2020` (Minimax) | `cpw_minimax` | https://www.chessprogramming.org/Minimax | 200; trang nêu Minimax cho trò chơi tổng bằng 0, đối thủ chọn nước tốt nhất |
| `russell2020` (Alpha-Beta) | `knuth1975` Knuth & Moore, Artificial Intelligence 6(4), tr. 293--326, 1975 | https://doi.org/10.1016/0004-3702(75)90019-3 | DOI chuyển hướng thành công; thông tin xuất bản đối chiếu qua tìm kiếm |
| `schaeffer1983` | `schaeffer1989` Schaeffer, IEEE TPAMI 11(11), tr. 1203--1212, 1989 | https://doi.org/10.1109/34.42858 | DOI phản hồi 202 (IEEE chặn tự động); thông tin xuất bản đối chiếu qua tìm kiếm, cần bạn mở bằng tay |
| `zobrist1970` | `cpw_zobrist` | https://www.chessprogramming.org/Zobrist_Hashing | 200; trang nêu mã vị trí là XOR mã các quân, 64 bit là cỡ phổ biến |
| `potential_shaping` | giữ nguyên, thêm link | https://people.eecs.berkeley.edu/~russell/papers/icml99-shaping.pdf | Đã tải về, trang đầu đúng tiêu đề và tác giả; 10 trang, khớp số trang 278--287 |

Giữ `akl1977` (đã có DOI) và `berliner1973` (đã có link IJCAI).

## 3. Chỉnh từ ngữ ở các chỗ trích dẫn

Chỉ đổi khóa trích dẫn và một cụm cho khớp nguồn mới.

- Dòng 626: `\cite{russell2020}` thành `\cite{cpw_minimax}`.
- Dòng 631: `\cite{russell2020}` thành `\cite{knuth1975}`.
- Dòng 636: `\cite{schaeffer1983}` thành `\cite{schaeffer1989}`.
- Dòng 638--640: câu về mã băm đổi thành: "trạng thái bàn cờ được nén thành mã băm 64-bit bằng phép XOR các khóa ngẫu nhiên gán cho từng quân cờ ở từng ô (kỹ thuật \textit{Zobrist hashing} \cite{cpw_zobrist})". Nêu rõ đây là kỹ thuật, còn việc dùng 64-bit là lựa chọn phổ biến của nhóm.

## 4. Rủi ro và hạn chế

- Chess Programming Wiki là nguồn cộng đồng, không phải bài bình duyệt. Chỉ dùng cho khái niệm cơ bản (Minimax, Zobrist), không dùng cho số liệu.
- Mục `schaeffer1989` thay `schaeffer1983`: bài 1989 là bản mở rộng, vẫn nói về history heuristic nhưng không phải bài gốc. Câu trong báo cáo không khẳng định "bài gốc".
- Không còn mục nào chưa có link ngoài `akl1977` (có DOI chưa tự xác minh được vì ACM chặn).

## 5. Kiểm chứng sau khi sửa

- Kiểm tra mọi `\cite` đều có `\bibitem` và ngược lại.
- Biên dịch bản sao sạch bằng XeLaTeX, không còn cảnh báo citation undefined.
- Chạy subagent giảng viên phản biện các câu đã đổi.

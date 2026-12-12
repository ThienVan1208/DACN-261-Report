# Kế hoạch: rà soát và bổ sung link cho tài liệu tham khảo

Ngày lập: 2026-12-12. Người yêu cầu: Nguyễn Thiên Văn (xác nhận ngoại lệ cho vùng Core, AI, Smart Customization).

## 1. Mục tiêu và phạm vi

- Mọi mục trong tài liệu tham khảo phải có nguồn kiểm chứng được (URL hoặc DOI chính thức), hoặc ghi rõ là không có bản trực tuyến.
- Không bịa: chỉ ghi thông tin đã đối chiếu với trang gốc. Mục nào chưa xác minh được thì để nguyên và báo lại.
- Chỉ sửa `Content/Tài liệu tham khảo/main.tex`. Không đụng vào thân các chương.

## 2. Các mục đã xác minh bằng trang gốc (an toàn để thêm)

| Mã | Link sẽ thêm | Cách đã xác minh |
|---|---|---|
| `ppo` | https://arxiv.org/abs/1707.06347 | API arXiv: tiêu đề, 5 tác giả, 2017 khớp |
| `mediapipe` | https://arxiv.org/abs/1906.08172 | API arXiv: 14 tác giả khớp |
| `pytorch3d` | https://arxiv.org/abs/2007.08501 | API arXiv: 7 tác giả khớp |
| `mlagents` | https://arxiv.org/abs/1809.02627 | API arXiv. Lưu ý: arXiv ghi 11 tác giả, mục hiện tại đang ghi 11 tên nhưng thứ tự cần đối chiếu lại; bản đầu 2018 |
| `hrn` | https://arxiv.org/abs/2302.14434 | API arXiv: 5 tác giả (Lei, Ren, Feng, Cui, Xie) khớp |
| `iclight` | https://openreview.net/forum?id=u1cQYxRI1H | Truy cập trả về 200; ICLR 2025 |
| `funsearch` | https://doi.org/10.1038/s41586-023-06924-6 | DOI trả về 200; Nature 625, 468-475 |
| `fairface` | https://openaccess.thecvf.com/content/WACV2021/html/Karkkainen_FairFace_Face_Attribute_Dataset_for_Balanced_Race_Gender_and_Age_WACV_2021_paper.html | 200; trang 1548-1558 khớp |
| `depthanythingv2` | https://arxiv.org/abs/2406.09414 | API arXiv: 7 tác giả khớp. Giữ link Hugging Face làm nguồn phụ cho trọng số mô hình |
| `nnue` | https://official-stockfish.github.io/docs/nnue-pytorch-wiki/docs/nnue.html | 200. Tách thành hai mục: Nasu 2018 và tài liệu Stockfish |
| `meingame` | giữ https://arxiv.org/abs/2102.02371, thêm mã nguồn https://github.com/FuxiCV/MeInGame | 200 |
| `gnm`, `mpfb2`, `cockburn`, `rfc6455` | giữ nguyên link hiện tại | Đều trả về 200 |

## 3. Các mục cần xử lý riêng

- **Tài liệu web chỉ có trang chủ** (`unity6`, `photon_fusion`, `supabase`, `render`): đổi sang trang cụ thể đúng nội dung được trích trong thân chương, và thay "2025--2026" bằng ngày truy cập thật (ghi ngày thực hiện sửa). Phải đọc câu trích trong thân chương để chọn đúng trang. Đây là bước cần thêm một lượt tra cứu, chưa thực hiện.
- **`aspnet_websockets`**: link đã đúng, chỉ thay ngày truy cập.
- **`nnue`**: tách mục, cần cập nhật các `\cite` tại Core và AI dòng 132 và Nghiên cứu tổng quan dòng 598, 681 để trỏ đúng mục.
- **`gnm`**: kiểm năm "2026" với trang repo và bài báo arXiv. Chưa xác minh được năm và mã arXiv một cách chắc chắn, nên chưa sửa.

## 4. Các mục không có bản trực tuyến đã xác minh

Chưa tra được nguồn chính thức, sẽ không tự thêm link:
`russell2020` (sách), `akl1977`, `schaeffer1983`, `zobrist1970`, `berliner1973`, `potential_shaping`.

Cách xử lý: tra thêm DOI/trang lưu trữ chính thức khi thực hiện. Mục nào không có thì giữ nguyên thông tin xuất bản và thêm ghi chú "không có bản trực tuyến chính thức". Với sách có thể thêm ISBN sau khi đối chiếu trang nhà xuất bản.

## 5. Tác động và kiểm chứng

- Phần thân các chương không bị sửa. Chỉ tên `\bibitem` mới (từ việc tách `nnue`) cần cập nhật `\cite` tại 3 vị trí.
- Sau khi sửa: biên dịch `main.tex`, kiểm tra không còn cảnh báo "undefined citation", đọc lại file để đối chiếu.
- Chạy subagent giảng viên Khoa học máy tính phản biện bản chỉnh sửa trước khi áp dụng, theo quy tắc workspace.
- Không đụng vào phần của Nhật Đăng (Multiplayer, View Layer) ngoài việc thêm link và ngày truy cập cho 4 mục tài liệu web mà các chương đó đang trích dẫn.

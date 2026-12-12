# Kế hoạch cập nhật ảnh sơ đồ báo cáo từ Google Drive

- **Ngày lập:** 2026-12-12
- **Trạng thái:** Chờ người dùng duyệt; chưa sửa các tệp đích.

## 1. Mục tiêu và phạm vi

- Xuất lại ảnh PNG từ phiên bản mới nhất của tệp `ConvergenceChess_All_Diagrams.drawio` trên Google Drive, rồi cập nhật các ảnh tương ứng đang được báo cáo sử dụng.
- Người yêu cầu xác nhận là Nguyễn Thiên Văn và chọn cập nhật tất cả các tab. Tệp Drive hiện có 10 trang: `01`, `02`, `03`, `05`, `08`, `09`, `10`, `11a`, `11b` và biểu đồ Gantt.
- Các sơ đồ `01`, `02`, `03`, `08`, `09`, `10`, `11a`, `11b` thuộc phạm vi Thiên Văn. Trang `05` thuộc phạm vi Nhật Đăng; chỉ cập nhật ảnh PNG tương ứng theo ngoại lệ được người dùng yêu cầu rõ ràng, không chỉnh sửa nội dung sơ đồ hay tệp nguồn của trang này.
- Các sơ đồ `04`, `06`, `07` không có trong tệp Drive hiện mở nên không nằm trong đợt xuất này và sẽ được giữ nguyên.
- Workspace mã nguồn Unity và các tệp quy tắc/bộ nhớ của workspace đó không tìm thấy trong các vị trí mã nguồn đã kiểm tra. Vì vậy, việc đối chiếu thuật ngữ dựa trên quy tắc tại `GEMINI.md` của workspace báo cáo và nội dung các chương liên quan.

## 2. Danh sách tệp dự kiến thay đổi

Chỉ cập nhật 10 ảnh PNG được các chương báo cáo tham chiếu:

1. `Diagrams/images/01_usecase_overview.png`
2. `Diagrams/images/02_architecture_hexagonal.png`
3. `Diagrams/images/03_class_core_ai.png`
4. `Diagrams/images/05_class_view_ui.png`
5. `Diagrams/images/08_state_piece_and_match.png`
6. `Diagrams/images/09_pipeline_ai_training.png`
7. `Diagrams/images/10_pipeline_smart_customization.png`
8. `Diagrams/images/11a_sc_stage1_teacher.png`
9. `Diagrams/images/11b_sc_stage2_student.png`
10. `Diagrams/images/chart_roadmap_gantt.png`

Không sửa các tệp `.tex`, các tệp sơ đồ `.drawio` cục bộ, tệp sơ đồ gộp cục bộ hoặc `main.pdf`. Cách làm này giới hạn thay đổi vào yêu cầu làm mới ảnh và tránh ghi đè các thay đổi đang stage sẵn trong workspace.

## 3. Nội dung và lý do

- Dùng trực tiếp bản trên Drive đã được người dùng cấp quyền làm nguồn xuất ảnh; xuất từng trang thành PNG độ phân giải cao, giữ đúng tỷ lệ và nội dung của trang.
- Thay ảnh cũ trong `Diagrams/images/` bằng ảnh vừa xuất, để hình trong báo cáo đồng nhất với sơ đồ hiện hành trên Drive.
- Đối chiếu nhãn và thuật ngữ với phần mô tả tương ứng trong báo cáo trước khi thay ảnh. Ví dụ, UC06 trên trang Drive hiện ghi “Xác nhận đội hình và sẵn sàng vào trận”, phù hợp với tên UC06 trong bảng đặc tả; bản ảnh cục bộ hiện tại còn nhãn cũ.
- Không thay đổi nội dung sơ đồ hoặc lời văn báo cáo. Nếu phát hiện mâu thuẫn mới giữa một trang Drive và phần mô tả liên quan, dừng cập nhật trang đó và xin ý kiến thay vì tự sửa nội dung.

## 4. Kiểm tra tác động và xác minh

- Trước khi xuất, xác nhận lại đủ 10 trang và ánh xạ đúng mỗi trang tới ảnh báo cáo tương ứng.
- Kiểm tra ảnh sau khi xuất: nội dung không bị cắt, chữ dễ đọc, đúng tỷ lệ và đúng trang; bảo đảm không sửa ảnh giao diện, ảnh thực nghiệm hoặc các sơ đồ không có trong tệp Drive.
- Biên dịch thử báo cáo vào thư mục tạm để kiểm tra các ảnh được nạp đúng và không phát sinh lỗi LaTeX; không ghi đè `main.pdf` hiện có.
- So sánh trạng thái Git trước và sau để xác nhận chỉ 10 PNG trong danh sách thay đổi. Giữ nguyên các thay đổi đã stage khác; ba ảnh `01`, `02` và `chart_roadmap_gantt` đang stage sẽ chỉ được thay sau khi kế hoạch này được duyệt.

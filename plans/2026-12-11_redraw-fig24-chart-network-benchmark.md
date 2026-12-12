# Kế hoạch vẽ lại Hình 24 (`chart_network_benchmark.png`)

## 1. Mục tiêu và phạm vi chỉnh sửa
- **Mục tiêu:** Thay thế ảnh cũ [Diagrams/images/chart_network_benchmark.png](file:///D:/DH/HK261/DACN-261-Report/Diagrams/images/chart_network_benchmark.png) (hiện chỉ vẽ 2 phương án Photon Fusion cũ, thiếu hoàn toàn Dedicated Server WebSockets và biểu đồ biến động độ trễ Jitter) bằng biểu đồ 3 khung (3-panel) khớp 100% với Bảng `tab:network_bench_summary` (Chương 5) và chú thích Hình 24 (Mục 6.2).
- **Phạm vi phụ trách:** Thuộc hoàn toàn phạm vi **Multiplayer** của **Trần Nhật Đăng**. Không đụng vào bất kỳ tệp hay hình ảnh nào của Thiên Văn.

## 2. Danh sách tệp thay đổi
1. `Diagrams/images/chart_network_benchmark.png`: xuất lại ảnh PNG độ phân giải cao (300 DPI, 3 biểu đồ cột ngang hàng).
2. `main.pdf`: biên dịch lại bằng `xelatex` để cập nhật Hình 24 (trang 70).

## 3. Dữ liệu và thiết kế biểu đồ (khớp Bảng `tab:network_bench_summary`, $n = 10$ gói thăm dò)

| Phương án mạng | Độ trễ TB (Avg RTT) | Biến động độ trễ (Jitter) | Tổng dung lượng ($10$ gói) |
| :--- | :---: | :---: | :---: |
| Photon Fusion -- Network Object | `194,60 ms` | `5,89 ms` | `320 bytes` |
| Photon Fusion -- Reliable Data | `728,80 ms` | `271,11 ms` | `70 bytes` |
| Dedicated Server -- WebSockets (Render) | `75,80 ms` | `4,78 ms` | `1.472 bytes` |

- **Khung 1:** *Độ trễ trung bình Avg RTT (ms)* — kèm đường đứt nét mốc `NFR-03 (150 ms)` để thấy rõ Dedicated Server đạt ngưỡng.
- **Khung 2:** *Biến động độ trễ Jitter (ms)* — thể hiện rõ độ ổn định (`4,78 ms` so với `271,11 ms`).
- **Khung 3:** *Tổng dung lượng truyền tải (bytes)* — thể hiện trung thực đánh đổi băng thông của JSON (`1.472 bytes` so với `320` và `70 bytes`).
- **Màu sắc thống nhất:** Xám xanh (Photon Network Object), Cam (Photon Reliable Data), Xanh ngọc đậm (Dedicated Server WebSockets -- Render).

## 4. Kiểm tra tác động và kiểm chứng
- Kiểm tra trực quan ảnh PNG vừa xuất (đảm bảo không cắt chữ, không đè nhãn số, hiển thị dấu tiếng Việt rõ nét).
- Biên dịch lại `main.pdf` bằng `xelatex` không lỗi.

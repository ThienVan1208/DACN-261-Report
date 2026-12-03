# Hướng dẫn phím tắt SyncTeX và lệnh build TeX

Tài liệu này tổng hợp thao tác nhảy từ file PDF về đúng vị trí mã nguồn `.tex` (Reverse SyncTeX) và các lệnh biên dịch (build) cho file `main.tex` của dự án báo cáo.

## Điều kiện bắt buộc để nhảy từ PDF sang mã TeX

Để tính năng đồng bộ giữa PDF và `.tex` hoạt động, quá trình build bắt buộc phải sinh ra file `main.synctex.gz` bằng cờ `-synctex=1`. Nếu thiếu file `.synctex.gz`, việc bấm vào chữ bên PDF sẽ không thể định vị dòng code tương ứng.

## Phím tắt nhảy qua lại giữa PDF và mã TeX (VS Code / LaTeX Workshop)

### Từ PDF sang mã TeX (bấm vào một từ bên PDF để hiện dòng code `.tex`)

1. Mở file `main.pdf` bằng trình xem PDF tích hợp của LaTeX Workshop (`Ctrl + Alt + V`, hoặc bấm nút View LaTeX PDF ở góc trên bên phải khi đang mở file `.tex`).
2. Giữ phím **`Ctrl`** và **nhấp chuột trái** vào từ hoặc dòng bất kỳ trên trang PDF (`Ctrl + Click`).
3. Trình soạn thảo sẽ tự động mở đúng file `.tex` (kể cả các file con trong thư mục `Content/`) và đưa con trỏ tới dòng tương ứng.

Nếu muốn đổi từ `Ctrl + Click` sang **nhấp đúp chuột** (`double-click`), chỉnh cấu hình trong `settings.json` của VS Code:

```json
"latex-workshop.view.pdf.internal.synctex.keybinding": "double-click"
```

### Từ mã TeX sang PDF (Forward SyncTeX)

- **`Ctrl + Alt + J`**: Đưa khung xem PDF đến đúng đoạn tương ứng với vị trí con trỏ hiện tại trong file `.tex`.

### Các phím tắt thường dùng khác trong LaTeX Workshop

| Phím tắt mặc định | Phím tắt thay thế (altKeymap) | Chức năng |
| --- | --- | --- |
| `Ctrl + Alt + B` | `Ctrl + L`, sau đó `Alt + B` | Biên dịch (build) tài liệu LaTeX |
| `Ctrl + Alt + V` | `Ctrl + L`, sau đó `Alt + V` | Mở trình xem PDF tích hợp |
| `Ctrl + Alt + J` | `Ctrl + L`, sau đó `Alt + J` | Đồng bộ từ vị trí con trỏ `.tex` sang PDF |
| `Ctrl + Alt + C` | `Ctrl + L`, sau đó `Alt + C` | Xóa các file phụ trợ tạm (`.aux`, `.log`, ...) |
| `Ctrl + Alt + X` | `Ctrl + L`, sau đó `Alt + X` | Mở thanh công cụ bên của LaTeX Workshop |

Lưu ý: Nếu đang mở một file con (ví dụ trong `Content/.../main.tex`) và bấm `Ctrl + Alt + B` nhưng không build được hoặc báo lỗi thiếu preamble, hãy mở tab `main.tex` ở thư mục gốc rồi mới nhấn `Ctrl + Alt + B` (hoặc chọn `Recipe: latexmk (xelatex)` trong bảng điều khiển LaTeX Workshop).

## Lệnh build file TeX bằng dòng lệnh (PowerShell / Terminal)

File `main.tex` của dự án sử dụng gói `fontspec` cùng phông chữ hệ thống (`Times New Roman`, `Arial`, `Consolas`) và đã khai báo `%!TEX program = xelatex` ở dòng đầu tiên, vì vậy bắt buộc phải biên dịch bằng **XeLaTeX** (không dùng `pdflatex`).

### Cách 1: Dùng `latexmk` (khuyên dùng)

`latexmk` tự động chạy `xelatex` đủ số lần để cập nhật mục lục, danh mục hình/bảng, tham chiếu chéo và tổng số trang (`LastPage`), đồng thời tạo sẵn file `.synctex.gz`:

```powershell
latexmk -xelatex -synctex=1 -interaction=nonstopmode main.tex
```

Dọn các file tạm sau khi build (giữ lại PDF):

```powershell
latexmk -c
```

### Cách 2: Dùng trực tiếp `xelatex`

Chạy tối thiểu 2 lần khi có thay đổi mục lục, danh mục hình ảnh, danh mục bảng biểu hoặc số trang:

```powershell
xelatex -synctex=1 -interaction=nonstopmode main.tex
xelatex -synctex=1 -interaction=nonstopmode main.tex
```

Nếu chỉ sửa nhanh nội dung văn bản và cần xem lại ngay (không đổi mục lục/số trang), chạy 1 lần:

```powershell
xelatex -synctex=1 -interaction=nonstopmode main.tex
```

## Xử lý nhanh khi bấm PDF không nhảy sang TeX

- Kiểm tra trong thư mục gốc đã có file `main.synctex.gz` chưa. Nếu chưa có, hãy build lại với cờ `-synctex=1`.
- Đảm bảo đang xem PDF bằng **trình xem PDF tích hợp của LaTeX Workshop** bên trong trình soạn thảo, không phải trình duyệt web hay trình đọc PDF thông thường (trừ khi đã cấu hình riêng Reverse Search với SumatraPDF).
- Đóng các tab PDF cũ mở từ lần trước bằng `Ctrl + Alt + V` để tải lại phiên bản PDF khớp với `main.synctex.gz` mới nhất.

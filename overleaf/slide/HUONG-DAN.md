# Đưa slide NT533 lên Overleaf

## Cách nhanh nhất

1. Giữ nguyên file `NT533-Overleaf.zip`.
2. Trong Overleaf, chọn **New Project → Upload Project**, rồi tải ZIP lên.
3. Mở phần cài đặt dự án, chọn **Compiler → XeLaTeX**. Nếu cần chọn tài liệu chính, đặt **Main document** thành `main.tex`.
4. Bấm **Recompile**. Bản trình chiếu có 20 slide.

## Tải riêng file LaTeX và ảnh

Tạo dự án trống, thay file `main.tex` mặc định bằng file được cung cấp. Ở cùng cấp với `main.tex`, tạo thư mục `images` và ba thư mục con. Tải từng ảnh vào đúng đường dẫn dưới đây, giữ nguyên tên và chữ thường. Chép thư mục `fonts/` từ ZIP dự án vào cùng cấp với `main.tex` để dùng đúng font tiếng Việt.

| Đường dẫn từ thư mục gốc | Slide sử dụng |
| --- | --- |
| `images/branding/uit-logo.png` | Logo UIT ở đầu mỗi slide |
| `images/cloudstack/dashboard.png` | 06 · Tổ chức tài nguyên CloudStack |
| `images/demo/cap-phat-vm.png` | 11 · Demo 1 |
| `images/demo/danh-sach-instance.png` | 13 · Demo 2 |
| `images/demo/trang-thai-host.png` | 15 · Demo 3 |
| `images/demo/cau-hinh-force-ha.png` | 15 · Demo 3 |

```text
main.tex
fonts/
images/
  branding/
    uit-logo.png
  cloudstack/
    dashboard.png
  demo/
    cap-phat-vm.png
    danh-sach-instance.png
    trang-thai-host.png
    cau-hinh-force-ha.png
```

## Sửa slide hoặc thêm ảnh

- Tìm chú thích như `% Slide 11` trong `main.tex`. Mỗi slide nằm trong một khối `frame`.
- Nếu thay ảnh hiện có, tải ảnh mới vào cùng đường dẫn hoặc sửa đường dẫn trong lệnh `\slideimage`.
- Nếu thêm ảnh, tải ảnh vào thư mục tương ứng rồi chèn lệnh sau vào trong khối `frame`. Hai tham số đầu giới hạn chiều rộng và chiều cao. Ảnh giữ nguyên tỉ lệ.

```latex
\centering
\slideimage{0.85\linewidth}{4cm}{images/demo/anh-moi.png}
```

Ảnh logo và ảnh chụp màn hình lấy từ PowerPoint của nhóm. Sơ đồ kiến trúc ở slide 04 được vẽ bằng TikZ trong `main.tex`, nên có thể sửa nhãn và địa chỉ IP ngay trong LaTeX.

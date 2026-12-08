# Báo cáo NT533 Nhóm 2 trên Overleaf

1. Tải nguyên ZIP bằng **New Project → Upload Project**.
2. Chọn **XeLaTeX** trong phần **Compiler**. Chọn **main.tex** làm tài liệu chính nếu cần.
3. Bấm **Recompile**.

## Cập nhật liên kết Google Drive

Mở thong-tin.tex và sửa URL trong lệnh \newcommand{\DriveFolderURL}{...}. File đã dùng lại URL DEMO tìm thấy trong báo cáo gốc. Bạn có thể tải các video lên thư mục cũ hoặc thay bằng URL thư mục mới và cấp quyền xem cho người chấm. Báo cáo dùng cùng một URL ở phần Tóm tắt.

Trước khi chia sẻ, hãy che đoạn demo4.mp4 hiện mật khẩu Grafana quanh 03:10, gồm các khung liên tiếp còn hiển thị mật khẩu. Nếu đây là mật khẩu vẫn đang dùng, hãy đổi nó. Vùng đó đã được cắt khỏi ảnh trong báo cáo.

## Thư mục ảnh

- images/branding/ chứa logo UIT.
- images/ha-tang/ chứa sơ đồ, màn hình VMware và CloudStack.
- images/demo-01/, demo-02/, demo-03/ lần lượt chứa minh chứng cấp phát, Stop/Start và Remove Host.
- images/demo-04/ chứa minh chứng Kubernetes, OpenFaaS, Kafka, Prometheus và Grafana.

Muốn thay ảnh, giữ nguyên đường dẫn và tên file hoặc sửa lệnh \reportfigure trong file chương tương ứng. Giữ thư mục fonts/ để XeLaTeX dùng được đúng font tiếng Việt.

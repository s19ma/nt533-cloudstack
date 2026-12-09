# NT533.R11 — Private Cloud đa nút với Apache CloudStack

Đồ án Hệ tính toán phân bố của Nhóm 2, UIT. Nhóm triển khai private cloud bằng Apache CloudStack 4.22.1.1 trên VMware Workstation, sau đó chạy Kubernetes và thử nghiệm xử lý sự kiện trên hạ tầng này.

## Báo cáo, slide và kịch bản

- [Báo cáo hoàn chỉnh (PDF)](tai-lieu/bao-cao-nt533.pdf) · [ZIP tải lên Overleaf](tai-lieu/bao-cao-overleaf.zip) · [Mã LaTeX và hình minh chứng](overleaf/bao-cao)
- [Bài trình chiếu Canva đã bổ sung hai slide Demo 4](https://canva.link/5pnvwyvskqinylp)
- [Slide Beamer về hạ tầng IaaS (PDF)](tai-lieu/slide-beamer.pdf) · [ZIP tải lên Overleaf](tai-lieu/slide-overleaf.zip) · [Mã Beamer](overleaf/slide)
- [Kịch bản thuyết trình bốn demo (HTML)](trinh-bay/kich-ban-4-demo.html)
- [Tải bốn video demo từ GitHub Releases](https://github.com/s19ma/nt533-cloudstack/releases/tag/demo-v1). Bản Demo 4 giữ thời lượng gốc và thay đoạn chứa thông tin đăng nhập bằng hình minh chứng Kafka đã cắt.
- [Tài liệu lab Kubernetes](tai-lieu/huong-dan-kubernetes.html)

Để dùng Overleaf, tải ZIP tương ứng bằng **New Project → Upload Project**, chọn **XeLaTeX** và biên dịch `main.tex`. Để mở kịch bản, tải file HTML về và mở bằng trình duyệt. Liên kết thư mục video nằm trong phần **Tóm tắt** của báo cáo và có thể cập nhật ở [thong-tin.tex](overleaf/bao-cao/thong-tin.tex).

## Source config của đồ án

[Cấu hình CloudStack, KVM, MySQL và NFS](config/README.md) gồm các tệp cấu hình mạng, mẫu tham số Management và agent, cùng dữ liệu CloudStack API đã lọc từ hai gói đồ án của nhóm.

## Hạ tầng

| Thành phần | Vai trò |
| --- | --- |
| `cloud-mgmt` · `10.53.0.10` | CloudStack Management, MySQL và lưu trữ NFS |
| `kvm-01` · `10.53.0.11` | Host KVM thực thi máy ảo |
| `kvm-02` · `10.53.0.12` | Host KVM thứ hai trong cùng cluster |
| `NT533-Basic` / `Pod-01` / `KVM-Cluster-01` | Phân cấp tài nguyên CloudStack |
| `nt533-k8s` | Cụm Kubernetes do CKS triển khai, gồm control plane và worker |

Các máy hạ tầng dùng Ubuntu 24.04 trên VMware Workstation. Hai host dùng chung Primary Storage qua NFS. Mô hình lab chạy trên một máy vật lý.

## Bốn demo

| Demo | Nội dung | Kết quả quan sát |
| --- | --- | --- |
| 1 · `DEMO_A.mp4` | Cấp phát Guest Ubuntu từ template | Hai VM Running. Nhóm đối chiếu Host, IP và domain qua CloudStack và libvirt. |
| 2 · `demo2.mp4` | Đổi Host thực thi bằng Stop/Start | `nt533-demo-a1` chuyển từ `kvm-02` sang `kvm-01`, giữ domain `i-2-3-VM` và IP `10.53.0.76`. |
| 3 · `demo3.mp4` | Khảo sát sau khi loại bỏ Host | Sau Remove Host, CloudStack hiển thị ba Instance Running trên `kvm-01`. Xác nhận HA tự động cần phép thử mất nguồn riêng. |
| 4 · `demo4.mp4` | Kubernetes, Nginx, xử lý sự kiện và giám sát | Nginx trả HTTP 200 qua Service. Deployment tạo Pod thay thế. OpenFaaS trả HTTP 200 và 400 trong phép gọi trực tiếp. Kafka consumer lag bằng 0 khi truy vấn. Grafana hiển thị số liệu HTTP. |

### Demo 4 hoạt động ra sao

- **Kubernetes** điều phối ứng dụng. Service cung cấp địa chỉ ổn định để truy cập Nginx và ReplicaSet duy trì số Pod mong muốn.
- **Kafka** lưu JSON thử nghiệm trong topic `nt533.events` để consumer đọc. `event-consumer` là chương trình đọc bản tin và chuyển sang hàm xử lý theo thiết kế.
- **OpenFaaS** chạy hàm `process-event`. Hàm kiểm tra `event_id` và loại sự kiện, rồi trả kết quả qua HTTP.
- **Prometheus và Grafana** thu thập và hiển thị số liệu HTTP. Cần đồng bộ đồng hồ trước khi dùng chuỗi số liệu để tính hiệu năng.

Nhóm gửi thủ công bản tin mô phỏng `vm.created`. Để xác nhận một bản tin cụ thể đã đi từ Kafka tới OpenFaaS, cần đối chiếu cùng `event_id` trong log consumer và log của hàm. Ảnh đã cắt trong mã báo cáo minh họa kết quả của từng phép thử.

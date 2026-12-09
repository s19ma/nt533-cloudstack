# Cấu hình hạ tầng đồ án NT533

Các tệp trong thư mục này được trích từ hai gói đồ án của Nhóm 2, `NT533-CloudStack_conf.zip` và `kvm-01-conf.zip`. Chúng ghi lại cấu hình Apache CloudStack 4.22.1.1, mạng VMware, MySQL và NFS của lab.

| Tệp hoặc thư mục | Nội dung và nơi dùng |
| --- | --- |
| [cloud-mgmt/netplan.yaml](cloud-mgmt/netplan.yaml) | Mạng của CloudStack Management tại `10.53.0.10/24`. Tham khảo khi chỉnh cấu hình trong `/etc/netplan/` trên máy quản lý. |
| [cloud-mgmt/mysql/nt533.cnf](cloud-mgmt/mysql/nt533.cnf) | Tham số MySQL của lab, trích từ `/etc/mysql/mysql.conf.d/nt533.cnf`. |
| [cloud-mgmt/nfs-exports.example](cloud-mgmt/nfs-exports.example) | Ba export Primary, Secondary và Backup. Đối chiếu với đường dẫn và quyền trên máy NFS trước khi hợp nhất vào `/etc/exports`. |
| [cloud-mgmt/cloudstack/](cloud-mgmt/cloudstack/) | Các tham số Management và MySQL để đối chiếu sau khi CloudStack tạo cấu hình trong `/etc/cloudstack/management/`. |
| [kvm-01/netplan.yaml](kvm-01/netplan.yaml) | Bridge `cloudbr0` trên `ens35` tại `10.53.0.11/24`, với `ens33` nhận địa chỉ qua DHCP. |
| [kvm-01/agent.properties.example](kvm-01/agent.properties.example) | Các tham số bridge và agent để đối chiếu với `/etc/cloudstack/agent/agent.properties` sau khi thêm host. |
| [cloudstack-api/](cloudstack-api/) | Dữ liệu CloudStack API đã lọc để đọc và đối chiếu topology, trạng thái của VM, mạng, kho lưu trữ, template và offering. Host inventory phản ánh thời điểm xuất dữ liệu. |

## Dùng lại trong lab

1. Đối chiếu tên card mạng, IP, gateway và DNS trước khi chỉnh Netplan. Thử qua console VMware bằng `sudo netplan try` để có thể hoàn tác nếu mất kết nối. Bản Netplan KVM trong thư mục là của `kvm-01`. Khi tham khảo cho host thứ hai, dùng IP riêng của host đó, ví dụ `10.53.0.12/24` theo sơ đồ của nhóm.
2. Dùng cấu hình MySQL và NFS làm ví dụ cho máy quản lý. Các export dùng `no_root_squash` theo cấu hình gốc của lab. Giữ các export trong mạng lab cô lập và kiểm tra quyền truy cập trước khi chia sẻ. Tạo các thư mục lưu trữ tương ứng trước khi nạp export.
3. Khởi tạo cơ sở dữ liệu bằng công cụ cài đặt CloudStack và thêm từng KVM host qua Management. Dùng các tệp `.properties.example` để đối chiếu từng tham số trong tập tin do CloudStack tạo. Khai báo thông tin xác thực trên máy lab và để CloudStack cấp khóa và định danh cho từng host.
4. Dùng các JSON để kiểm tra Zone, Pod, Cluster, Host và Storage trong giao diện CloudStack. Đây là dữ liệu xuất để đối chiếu. Khi dựng lab mới, tạo các tài nguyên trong CloudStack với thông số mạng và lưu trữ phù hợp.

Hai gói gốc chỉ chứa cấu hình và dữ liệu CloudStack, vì vậy mã của `event-consumer` Kafka, hàm OpenFaaS `process-event` và manifest Kubernetes của Demo 4 chưa có trong thư mục này.

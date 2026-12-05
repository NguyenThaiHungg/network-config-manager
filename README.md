# NetOps Automation & Configuration Management Platform

> **Trạng thái:** Tài liệu mô tả mục tiêu và kế hoạch triển khai. Các tính năng bên dưới là phạm vi dự kiến, chưa được xem là đã triển khai trong repo.

## 1. Giới thiệu

NetOps Automation là ứng dụng quản lý thiết bị mạng, tự động sao lưu cấu hình và theo dõi thay đổi cấu hình.

Ứng dụng cung cấp một nơi để quản lý inventory, kiểm tra kết nối SSH, lưu lịch sử cấu hình, so sánh các phiên bản và phát hiện cấu hình lệch khỏi bản chuẩn. Thiết kế ưu tiên chạy được trong môi trường lab, có chế độ mô phỏng để trình diễn khi không có thiết bị thật.

## 2. Vấn đề cần giải quyết

Sao lưu cấu hình thủ công dễ bị bỏ sót, khó theo dõi phiên bản và mất thời gian khi cần tìm nguyên nhân thay đổi. Khi số lượng thiết bị tăng, việc kiểm tra kết nối, thu thập trạng thái và ghi lại kết quả từng thiết bị cũng khó quản lý.

Dự án tự động hóa những việc trên, đồng thời ghi nhận thiết bị nào thành công, thiết bị nào lỗi và nội dung nào đã thay đổi.

## 3. Mục tiêu

- Quản lý danh sách thiết bị mạng và thông tin kết nối.
- Kiểm tra khả năng truy cập thiết bị qua SSH.
- Sao lưu cấu hình thủ công hoặc theo nhóm thiết bị.
- Chỉ tạo phiên bản backup mới khi nội dung cấu hình thay đổi.
- So sánh hai phiên bản và kiểm tra độ lệch với Golden Config.
- Chuẩn hóa một số dữ liệu vận hành thành JSON.
- Ghi lại lịch sử tác vụ và kết quả theo từng thiết bị.
- Cung cấp chế độ mock để demo và phát triển không cần lab.

## 4. Phạm vi sản phẩm

### MVP

MVP tập trung vào luồng **inventory → kết nối → backup → versioning → diff**:

1. Quản lý thiết bị, nhóm/role, địa chỉ IP quản trị, cổng SSH và loại thiết bị.
2. Nhập inventory từ YAML.
3. Kiểm tra SSH và báo lỗi kết nối theo từng thiết bị.
4. Backup `running-config` cho một thiết bị hoặc một nhóm thiết bị.
5. Tính SHA-256 và bỏ qua phiên bản mới nếu cấu hình không đổi.
6. Xem lịch sử backup, tải cấu hình và so sánh hai phiên bản.
7. Đánh dấu một phiên bản làm Golden Config và phát hiện drift.
8. Ghi job log gồm trạng thái, thời gian chạy và lỗi đã loại bỏ thông tin nhạy cảm.
9. Hỗ trợ mock mode để chạy demo khi không có thiết bị.

### Phần mở rộng

- Backup theo lịch.
- Thu thập thêm thông tin phần cứng, phiên bản hệ điều hành, interface, route và VLAN.
- Parse CLI bằng TextFSM/ntc-templates cho các nền tảng đã kiểm chứng.
- Giao diện dashboard và trang xem diff.
- Provisioning bằng Jinja2, có preview và xác nhận trước khi áp dụng.
- PostgreSQL, worker riêng và triển khai Docker Compose.
- Mở rộng hỗ trợ Juniper, NX-OS và Fortinet sau khi MVP ổn định.

## 5. Luồng hoạt động

1. Người vận hành thêm thiết bị hoặc nhập inventory YAML.
2. Ứng dụng kiểm tra dữ liệu đầu vào và thông tin xác thực.
3. Người vận hành chạy health check hoặc tạo job backup.
4. Worker kết nối tới từng thiết bị bằng SSH, thu thập cấu hình và trạng thái.
5. Ứng dụng ghi kết quả thành công/thất bại riêng cho từng thiết bị.
6. Dịch vụ backup tính hash, lưu phiên bản mới nếu nội dung thay đổi.
7. Người vận hành xem lịch sử, tạo diff hoặc so sánh với Golden Config.

## 6. Kiến trúc dự kiến

```mermaid
flowchart LR
    User["Người vận hành / Web UI"] --> API["FastAPI REST API"]
    API --> Inventory["Inventory và validation"]
    API --> Jobs["Job manager"]
    Jobs --> Workers["ThreadPoolExecutor có giới hạn"]
    Workers --> Driver["Netmiko platform drivers"]
    Driver --> Lab["PNETLab / thiết bị mạng"]
    Workers --> Backup["Backup, hash và parser services"]
    API --> Diff["Diff và drift services"]
    Inventory --> DB["SQLAlchemy + SQLite / PostgreSQL"]
    Backup --> DB
    Diff --> DB
    Jobs --> DB
```

Các thao tác SSH dùng thư viện đồng bộ nên được chạy ngoài event loop của API. MVP dùng một pool có giới hạn để kiểm soát số kết nối đồng thời. Nornir có thể được chọn thay cho `ThreadPoolExecutor` nếu dự án cần thể hiện cách tổ chức automation theo inventory; không cần triển khai đồng thời cả hai cơ chế.

## 7. Công nghệ

| Lĩnh vực | Công nghệ | Vai trò |
|---|---|---|
| Ngôn ngữ | Python 3.10+ | Backend và automation |
| API | FastAPI, Uvicorn, Pydantic | REST API và kiểm tra dữ liệu |
| Kết nối thiết bị | Netmiko | Giao tiếp SSH đa nền tảng |
| Chạy tác vụ | `ThreadPoolExecutor` giới hạn số worker | Backup nhóm thiết bị trong MVP |
| Database | SQLAlchemy, Alembic, SQLite | Lưu inventory, backup và job log |
| Database mở rộng | PostgreSQL | Dùng khi triển khai Docker/deploy |
| Parse CLI | TextFSM, ntc-templates | Chuyển output đã hỗ trợ thành dữ liệu có cấu trúc |
| Diff | `difflib` | So sánh nội dung cấu hình |
| Template cấu hình | Jinja2 | Sinh lệnh cấu hình trong phần mở rộng |
| Mã hóa bí mật | `cryptography` / Fernet | Mã hóa thông tin xác thực lưu trong DB |
| Đóng gói | Docker, Docker Compose | Chạy ứng dụng và database nhất quán |

## 8. Thành phần dữ liệu chính

- **Device:** hostname, IP quản trị, cổng, loại thiết bị, role, username, thông tin xác thực đã mã hóa và trạng thái hoạt động.
- **ConfigBackup:** thiết bị, nội dung cấu hình, SHA-256, cờ Golden Config và thời điểm tạo.
- **JobLog:** loại tác vụ, thiết bị, trạng thái, chi tiết kết quả, thời gian thực thi và người thực hiện.

## 9. API dự kiến

| Method | Endpoint | Mục đích |
|---|---|---|
| `GET` / `POST` | `/api/v1/devices/` | Liệt kê hoặc thêm thiết bị |
| `PUT` / `DELETE` | `/api/v1/devices/{id}` | Cập nhật hoặc xóa thiết bị |
| `POST` | `/api/v1/devices/{id}/test-connection` | Kiểm tra SSH |
| `POST` | `/api/v1/backups/device/{id}` | Backup một thiết bị |
| `POST` | `/api/v1/backups/run-all` | Tạo job backup cho inventory |
| `GET` | `/api/v1/backups/device/{id}` | Xem lịch sử backup |
| `GET` | `/api/v1/backups/diff` | So sánh hai phiên bản |
| `POST` | `/api/v1/backups/{id}/set-golden` | Đặt Golden Config |
| `GET` | `/api/v1/backups/device/{id}/drift-check` | Kiểm tra config drift |
| `GET` | `/api/v1/logs/` | Xem lịch sử tác vụ |

Các endpoint provisioning và monitoring sẽ được bổ sung khi MVP hoàn tất và command/parser đã được xác minh trên lab.

## 10. Bảo mật và độ tin cậy

- Không lưu mật khẩu SSH hoặc `enable secret` ở dạng plaintext trong database.
- Đặt khóa Fernet trong biến môi trường hoặc secret store; không commit `.env` hay khóa vào Git. Khóa cần được giữ tách khỏi database và có quy trình sao lưu an toàn.
- Cấu hình thiết bị cũng có thể chứa mật khẩu, khóa VPN hoặc chuỗi SNMP. Cần giới hạn quyền truy cập, thời hạn lưu và cân nhắc mã hóa hoặc che các giá trị nhạy cảm.
- Không trả thông tin xác thực trong response API và không ghi chúng vào log.
- Đặt timeout cho từng kết nối. Lỗi hoặc timeout ở một thiết bị không làm dừng job của các thiết bị còn lại.
- Ghi actor cho tác vụ để đáp ứng yêu cầu audit; nếu triển khai giao diện/API có truy cập mạng, cần xác định cơ chế xác thực người dùng.
- Với provisioning, bắt buộc có preview, xác nhận thao tác và backup cấu hình trước khi thay đổi thiết bị.

Mục tiêu hiệu năng cần được xác nhận bằng benchmark trên lab với số worker và timeout được ghi rõ; không mặc định bảo đảm thời gian cố định cho mọi môi trường mạng.

# Tài liệu Yêu cầu - Hệ thống Logging & Monitoring Tập trung

## Giới thiệu

Hệ thống Logging & Monitoring Tập trung được thiết kế để thu thập, tổng hợp và giám sát log cùng tài nguyên từ tất cả các VM trong môi trường PROD (VM-PROD-01 đến VM-PROD-04). Hệ thống sử dụng **Rust Collector** — một binary tĩnh duy nhất (~5MB, không phụ thuộc runtime) — được triển khai trên mỗi VM PROD qua Folder Deploy và chạy tự động bằng Task Scheduler (cron/Task Scheduler). Collector thọc sâu vào hệ thống để thu thập metrics chi tiết nhất có thể, ghi dữ liệu dạng JSON Lines ra sFTP PROD. My Computer chạy Docker Compose (Aggregator + Grafana + SQLite) đọc dữ liệu từ sFTP PROD để hiển thị dashboard.

## Ràng buộc Hạ tầng

Hệ thống PROD có các ràng buộc sau:

- **Các VM PROD (VM-PROD-01 đến 04) KHÔNG thể kết nối trực tiếp với nhau** (mạng bị hạn chế)
- **KHÔNG có Docker** trên các VM PROD
- **Docker CÓ SẴN** trên My Computer
- **KHÔNG thể thêm route mạng mới** hoặc mở port giữa các VM
- **VM PROD CÓ THỂ chạy Task Scheduler** (cron trên Linux, Task Scheduler trên Windows)
- **Collector CÓ THỂ được triển khai trên VM PROD** — viết bằng Rust (single static binary, zero dependencies) hoặc shell script
- **Chỉ sử dụng các đường kết nối hiện có** để truyền dữ liệu

### Các đường kết nối khả dụng

| Nguồn | Đích | Phương thức | Quyền |
|-------|------|-------------|-------|
| My Computer | My VDI | Browser | Truy cập |
| My VDI | VM-PROD-01/02/03/04 | Remote Desktop | Truy cập tương tác |
| My Computer | Folder Deploy | File system | Read/Write |
| Folder Deploy | VM-PROD-01/02/03/04 | Shared folder | Read/Write |
| VM-PROD-01/02/03/04 | sFTP PROD | sFTP | Read/Write |
| My Computer | sFTP PROD | sFTP | Read only |

### Sơ đồ kết nối

```mermaid
graph LR
    PC["My Computer<br/>(Docker available)"]
    VDI["My VDI"]
    FD["Folder Deploy<br/>(Binary + Config)"]
    SFTP["sFTP PROD<br/>(Data Sink)"]
    VM1["VM-PROD-01<br/>(Rust Collector + Cron)"]
    VM2["VM-PROD-02<br/>(Rust Collector + Cron)"]
    VM3["VM-PROD-03<br/>(Rust Collector + Cron)"]
    VM4["VM-PROD-04<br/>(Rust Collector + Cron)"]

    PC -->|Browser| VDI
    VDI -->|Remote Desktop| VM1
    VDI -->|Remote Desktop| VM2
    VDI -->|Remote Desktop| VM3
    VDI -->|Remote Desktop| VM4

    PC -->|R/W| FD
    FD -->|Read binary+config| VM1
    FD -->|Read binary+config| VM2
    FD -->|Read binary+config| VM3
    FD -->|Read binary+config| VM4

    VM1 -->|Write metrics/logs/alerts| SFTP
    VM2 -->|Write metrics/logs/alerts| SFTP
    VM3 -->|Write metrics/logs/alerts| SFTP
    VM4 -->|Write metrics/logs/alerts| SFTP
    PC -->|Read only| SFTP

    VM1 -.->|KHÔNG kết nối| VM2
    VM2 -.->|KHÔNG kết nối| VM3
    VM3 -.->|KHÔNG kết nối| VM4
```

### Luồng triển khai và dữ liệu

```
Folder Deploy (My Computer R/W, VM R/W):
  monitoring/bin/collector          ← Rust binary (~5MB, static linked)
  monitoring/config/collector.yml   ← Cấu hình chung
  monitoring/config/processes.yml   ← Danh sách process giám sát
  moni toring/config/alert-rules.yml ← Alert rules (regex, threshold)

VM PROD (Task Scheduler chạy collector mỗi 30-60s):
  collector đọc config từ Folder Deploy
  collector thu thập: system metrics, process metrics, log tailing
  collector đánh giá alert rules locally
  collector ghi JSON Lines ra sFTP PROD
  collector buffer locally khi sFTP không khả dụng

sFTP PROD (Data Sink):
  /monitoring/metrics/{VM-NAME}/YYYY-MM-DD_metrics.jsonl
  /monitoring/logs/{VM-NAME}/YYYY-MM-DD_{log-type}.jsonl
  /monitoring/alerts/{VM-NAME}/YYYY-MM-DD_alerts.jsonl
  /monitoring/status/{VM-NAME}_heartbeat.json

My Computer (Docker Compose):
  Aggregator container → đọc từ sFTP PROD → SQLite DB
  Grafana container → query SQLite DB → Dashboard localhost:3000
```

## Thuật ngữ

- **Rust_Collector**: Binary Rust tĩnh (~5MB) chạy trên mỗi VM PROD, thu thập system metrics, process metrics, tail log files, đánh giá alert rules, ghi kết quả ra sFTP PROD dạng JSON Lines
- **Task_Scheduler**: Cron job (Linux) hoặc Windows Task Scheduler chạy Rust_Collector theo chu kỳ 30-60 giây trên mỗi VM PROD
- **sFTP_PROD**: Máy chủ sFTP dùng chung — VM PROD ghi dữ liệu monitoring vào, My Computer đọc ra (read only)
- **Folder_Deploy**: Thư mục chia sẻ — My Computer ghi binary + config, VM PROD đọc binary + config
- **Aggregator**: Service chạy trong Docker container trên My Computer, đọc JSON Lines từ sFTP PROD, import vào SQLite DB
- **Dashboard**: Giao diện web (Grafana) chạy trong Docker container trên My Computer (localhost:3000)
- **VM_PROD**: Các máy ảo trong môi trường Production: VM-PROD-01 đến VM-PROD-04
- **System_Metrics**: Metrics hệ thống chi tiết: CPU per core, RAM (total/used/free/buffers/cached/available), Swap, Load average, Disk usage per mount, Disk I/O, Network I/O, file descriptors, system uptime
- **Process_Metrics**: Metrics per-process: CPU%, RSS/VSS memory, open FDs, thread count, IO read/write bytes, status, uptime, command line, user
- **Log_Event**: Bản ghi sự kiện từ log files trên VM, được Collector tail với offset tracking và phân loại severity
- **Heartbeat**: File JSON nhỏ ghi mỗi lần Collector chạy thành công, dùng để phát hiện VM offline
- **JSON_Lines**: Định dạng dữ liệu — mỗi dòng là một JSON object hoàn chỉnh, dễ append, dễ parse streaming

## Yêu cầu

### Yêu cầu 1: Rust Collector — Thu thập System Metrics chi tiết

**User Story:** Là một kỹ sư vận hành, tôi muốn thu thập metrics hệ thống chi tiết nhất có thể từ mỗi VM PROD một cách tự động, để tôi có thể phát hiện sớm mọi vấn đề về hiệu năng, dung lượng và tài nguyên.

#### Tiêu chí chấp nhận

1. THE Rust_Collector SHALL được biên dịch thành single static binary (~5MB) không phụ thuộc runtime, có thể chạy trực tiếp trên VM PROD mà không cần cài đặt thêm bất kỳ thứ gì
2. THE Rust_Collector SHALL thu thập CPU metrics chi tiết: usage per core (user/system/idle/iowait), tổng CPU usage, và số lượng CPU cores
3. THE Rust_Collector SHALL thu thập RAM metrics chi tiết: total, used, free, buffers, cached, available (MB và %), Swap total/used/free
4. THE Rust_Collector SHALL thu thập Load average: 1 phút, 5 phút, 15 phút
5. THE Rust_Collector SHALL thu thập Disk usage per mount point: total, used, available, percent, filesystem type, inodes total/used
6. THE Rust_Collector SHALL thu thập Disk I/O per device: read bytes/s, write bytes/s, read IOPS, write IOPS
7. THE Rust_Collector SHALL thu thập Network I/O per interface: bytes in/out per second, packets in/out, errors in/out, drops in/out
8. THE Rust_Collector SHALL thu thập system uptime và tổng số open file descriptors của hệ thống
9. THE Rust_Collector SHALL ghi tất cả metrics dưới dạng JSON Lines vào sFTP_PROD theo đường dẫn `/monitoring/metrics/{VM-NAME}/YYYY-MM-DD_metrics.jsonl`
10. THE Rust_Collector SHALL đọc cấu hình từ file YAML trên Folder_Deploy, bao gồm: danh sách log files cần tail, danh sách process cần giám sát, alert rules, và thông tin kết nối sFTP

### Yêu cầu 2: Rust Collector — Thu thập Process Metrics chi tiết

**User Story:** Là một kỹ sư vận hành, tôi muốn giám sát chi tiết từng process/service quan trọng trên VM PROD, để tôi có thể phát hiện process crash, memory leak, hoặc CPU spike ở mức process.

#### Tiêu chí chấp nhận

1. THE Rust_Collector SHALL thu thập danh sách process đang chạy với thông tin chi tiết: PID, user, CPU%, RSS memory (MB), VSS memory (MB), open file descriptors, thread count, IO read/write bytes, status (running/sleeping/zombie/stopped), uptime, command line đầy đủ
2. THE Rust_Collector SHALL so sánh danh sách process đang chạy với danh sách process cấu hình giám sát (đọc từ `processes.yml` trên Folder_Deploy)
3. WHEN Rust_Collector phát hiện một process được cấu hình giám sát không còn running, THE Rust_Collector SHALL tạo alert record ngay tại VM và ghi vào file alerts trên sFTP_PROD
4. THE Rust_Collector SHALL phát hiện zombie processes và tạo alert nếu số lượng zombie vượt ngưỡng cấu hình
5. THE Rust_Collector SHALL ghi process metrics dưới dạng JSON Lines vào sFTP_PROD theo đường dẫn `/monitoring/metrics/{VM-NAME}/YYYY-MM-DD_metrics.jsonl` (cùng file với system metrics, phân biệt bằng trường `type`)

### Yêu cầu 3: Rust Collector — Thu thập Log với Offset Tracking

**User Story:** Là một kỹ sư vận hành, tôi muốn Collector tự động tail các log files quan trọng trên VM PROD, phân loại severity, và gửi về trung tâm, để tôi có thể tra cứu log từ một nơi duy nhất mà không cần RDP vào từng VM.

#### Tiêu chí chấp nhận

1. THE Rust_Collector SHALL tail nhiều log files đồng thời theo cấu hình, theo dõi offset (vị trí đọc cuối cùng) cho mỗi file trong state file local
2. THE Rust_Collector SHALL phát hiện log file rotation (file bị truncate hoặc inode thay đổi) và tự động reset offset để đọc từ đầu file mới
3. THE Rust_Collector SHALL parse mỗi log line và phân loại severity (DEBUG, INFO, WARNING, ERROR, CRITICAL) dựa trên regex patterns cấu hình
4. THE Rust_Collector SHALL chuẩn hóa mỗi log entry thành JSON với đầy đủ: timestamp, hostname, severity, source application, log file path, và nội dung log
5. THE Rust_Collector SHALL ghi log entries dưới dạng JSON Lines vào sFTP_PROD theo đường dẫn `/monitoring/logs/{VM-NAME}/YYYY-MM-DD_{log-type}.jsonl`
6. THE Rust_Collector SHALL đánh giá alert rules trên mỗi log entry ngay tại VM (severity match, regex pattern match, count threshold trong time window) và ghi alerts vào file riêng trên sFTP_PROD

### Yêu cầu 4: Rust Collector — Độ tin cậy và Triển khai

**User Story:** Là một kỹ sư vận hành, tôi muốn Collector hoạt động ổn định ngay cả khi sFTP không khả dụng, và việc triển khai/cập nhật Collector phải đơn giản qua Folder Deploy.

#### Tiêu chí chấp nhận

1. THE Rust_Collector SHALL được triển khai bằng cách copy binary vào Folder_Deploy, VM PROD đọc binary từ đó và chạy qua Task_Scheduler
2. THE Task_Scheduler SHALL chạy Rust_Collector theo chu kỳ cấu hình (mặc định mỗi 30 giây trên Linux cron, 60 giây trên Windows Task Scheduler)
3. WHEN sFTP_PROD không khả dụng, THE Rust_Collector SHALL buffer dữ liệu vào thư mục local trên VM và tự động gửi lại khi sFTP khôi phục
4. THE Rust_Collector SHALL ghi heartbeat file (`{VM-NAME}_heartbeat.json`) vào sFTP_PROD mỗi lần chạy thành công, chứa timestamp và trạng thái collector
5. THE Rust_Collector SHALL hoàn thành mỗi lần chạy trong thời gian ngắn (target < 5 giây) để phù hợp với Task_Scheduler chu kỳ 30-60 giây
6. THE Rust_Collector SHALL đọc cấu hình từ Folder_Deploy mỗi lần chạy, cho phép cập nhật cấu hình mà không cần restart hay redeploy binary

### Yêu cầu 5: Aggregator — Tổng hợp dữ liệu từ sFTP PROD

**User Story:** Là một kỹ sư vận hành, tôi muốn dữ liệu từ tất cả VM PROD được tổng hợp vào một database duy nhất trên My Computer, để Dashboard có thể query và hiển thị.

#### Tiêu chí chấp nhận

1. THE Aggregator SHALL chạy trong Docker container trên My Computer, đọc JSON Lines files từ sFTP_PROD theo chu kỳ cấu hình (mặc định mỗi 60 giây)
2. THE Aggregator SHALL parse và import tất cả metrics (system + process), logs, và alerts từ JSON Lines files vào SQLite database
3. THE Aggregator SHALL theo dõi vị trí đọc cuối cùng (offset) cho mỗi file trên sFTP_PROD để tránh import lại dữ liệu đã xử lý
4. THE Aggregator SHALL lập chỉ mục dữ liệu trong SQLite để hỗ trợ tìm kiếm nhanh theo: thời gian, hostname, severity, source application, từ khóa nội dung
5. THE Aggregator SHALL kiểm tra heartbeat files từ mỗi VM và đánh dấu VM là "offline" nếu heartbeat cũ hơn ngưỡng cấu hình (mặc định 5 phút)
6. THE Aggregator SHALL gửi thông báo qua email khi phát hiện alert mới hoặc VM offline

### Yêu cầu 6: Dashboard Giám sát Tổng hợp

**User Story:** Là một kỹ sư vận hành, tôi muốn có một dashboard tổng hợp hiển thị trạng thái tất cả VM PROD với metrics chi tiết, để tôi có cái nhìn toàn cảnh về hệ thống từ một giao diện duy nhất.

#### Tiêu chí chấp nhận

1. THE Dashboard SHALL hiển thị tổng quan trạng thái (online/offline) của tất cả 4 VM_PROD trên một trang duy nhất, dựa trên heartbeat
2. THE Dashboard SHALL hiển thị System Metrics chi tiết: CPU per core, RAM breakdown (used/buffers/cached/available), Swap, Load average, Disk I/O, Network I/O — dưới dạng biểu đồ time series với độ phân giải 30-60 giây
3. THE Dashboard SHALL hiển thị Process Metrics: danh sách process được giám sát, trạng thái, CPU%, RSS memory, thread count — dưới dạng bảng và biểu đồ
4. THE Dashboard SHALL hiển thị log gần nhất từ tất cả VM_PROD với khả năng lọc theo hostname, severity, source application, và từ khóa
5. THE Dashboard SHALL truy cập được qua trình duyệt web từ My Computer tại localhost:3000
6. WHEN có alert mới hoặc VM offline, THE Dashboard SHALL hiển thị cảnh báo nổi bật trên trang tổng quan

### Yêu cầu 7: Bảo mật và Quản lý Truy cập

**User Story:** Là một quản trị viên hệ thống, tôi muốn hệ thống logging và monitoring được bảo mật, để đảm bảo chỉ người có quyền mới truy cập được dữ liệu.

#### Tiêu chí chấp nhận

1. THE Dashboard SHALL yêu cầu xác thực (authentication) trước khi cho phép truy cập
2. THE Rust_Collector SHALL sử dụng kết nối sFTP (SSH-based) để ghi dữ liệu, đảm bảo mã hóa trên đường truyền
3. THE Aggregator SHALL sử dụng kết nối sFTP (SSH-based) để đọc dữ liệu từ sFTP_PROD
4. NEITHER Rust_Collector NOR Aggregator SHALL lưu trữ credentials dạng plaintext trong file cấu hình (sử dụng SSH key hoặc biến môi trường)
5. THE Dashboard SHALL ghi lại audit log cho mỗi truy vấn tìm kiếm log, bao gồm: user, thời gian, và nội dung truy vấn

### Yêu cầu 8: Lưu trữ và Quản lý Dữ liệu

**User Story:** Là một kỹ sư vận hành, tôi muốn dữ liệu được lưu trữ có tổ chức và tự động dọn dẹp, để hệ thống không bị đầy dung lượng.

#### Tiêu chí chấp nhận

1. THE Aggregator SHALL lưu trữ log với thời gian giữ lại (retention) có thể cấu hình, mặc định là 90 ngày
2. WHEN dữ liệu vượt quá thời gian retention, THE Aggregator SHALL tự động xóa dữ liệu cũ trong SQLite database để giải phóng dung lượng
3. THE Aggregator SHALL hỗ trợ cấu hình retention khác nhau cho từng severity level (ví dụ: ERROR/CRITICAL giữ lâu hơn INFO/DEBUG)
4. IF dung lượng SQLite database đạt ngưỡng cấu hình (mặc định 85% dung lượng cho phép), THEN THE Aggregator SHALL gửi cảnh báo qua email
5. THE Aggregator SHALL hỗ trợ export dữ liệu theo khoảng thời gian ra định dạng file (CSV hoặc JSON) để lưu trữ dài hạn
6. THE Aggregator SHALL tự động dọn dẹp JSON Lines files cũ trên sFTP_PROD sau khi đã import thành công và vượt quá retention period

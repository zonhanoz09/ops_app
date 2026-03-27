# Thiết kế Kỹ thuật - Hệ thống Logging & Monitoring Tập trung

## Tổng quan (Overview)

Hệ thống Logging & Monitoring được thiết kế theo mô hình **Collector-on-VM** — triển khai Rust Collector binary trực tiếp trên mỗi VM PROD, chạy tự động qua Task Scheduler. Collector thọc sâu vào hệ thống để thu thập metrics chi tiết nhất có thể (CPU per core, RAM breakdown, Disk I/O, Network I/O, per-process stats, log tailing), đánh giá alert rules locally, và ghi dữ liệu dạng JSON Lines ra sFTP PROD. My Computer chạy Docker Compose (Aggregator + Grafana + SQLite) đọc dữ liệu từ sFTP PROD.

### Quyết định thiết kế chính

1. **Rust Collector — Single static binary**: Biên dịch thành binary tĩnh ~5MB, zero runtime dependencies. Copy vào Folder Deploy, VM đọc từ đó. Không cần cài đặt runtime, package manager, hay bất kỳ dependency nào trên VM.
2. **Task Scheduler chạy Collector**: Cron (Linux) hoặc Task Scheduler (Windows) chạy Collector mỗi 30-60 giây. Mỗi lần chạy là một execution ngắn (< 5s), không phải daemon.
3. **sFTP PROD làm data sink**: Collector ghi metrics, logs, alerts dạng JSON Lines vào sFTP PROD. My Computer đọc từ sFTP PROD (read only).
4. **Folder Deploy làm distribution channel**: Binary + config files được deploy qua Folder Deploy. VM đọc binary và config từ đó mỗi lần chạy.
5. **Docker Compose trên My Computer**: Aggregator + Grafana + SQLite chạy trong Docker containers.
6. **Local buffering**: Khi sFTP không khả dụng, Collector buffer dữ liệu vào thư mục local trên VM, tự động flush khi sFTP khôi phục.

### Lý do chọn Rust Collector

| Tiêu chí | Rust | Shell Script | Python |
|-----------|------|-------------|--------|
| Dependencies | Zero — static binary | Cần bash + coreutils | Cần Python runtime |
| System access depth | Đọc trực tiếp /proc, /sys | Gọi lệnh rồi parse text | Cần psutil package |
| Performance | < 5ms cho metrics collection | ~500ms (fork nhiều process) | ~200ms (import overhead) |
| Binary size | ~5MB static linked | N/A (text file) | N/A |
| Cross-platform | Compile per target OS | Linux only (hoặc cần rewrite) | Cross-platform nhưng cần runtime |
| Reliability | Type-safe, no runtime errors | Fragile text parsing | Runtime exceptions |
| Deployment | Copy 1 file | Copy 1 file | Copy folder + install deps |

### Phương thức triển khai

| Thành phần | Môi trường | Phương thức |
|------------|-----------|-------------|
| Rust Collector | VM PROD | Static binary từ Folder Deploy, chạy qua Task Scheduler |
| Collector Config | Folder Deploy | YAML files, VM đọc mỗi lần Collector chạy |
| Aggregator | My Computer | Docker container (Python), Docker Compose |
| Grafana Dashboard | My Computer | Docker container (Grafana OSS), Docker Compose |
| SQLite DB | My Computer | Shared Docker volume |


## Kiến trúc (Architecture)

### Sơ đồ triển khai

```mermaid
graph TB
    subgraph "My Computer (Docker Compose)"
        subgraph "Docker Network"
            Aggregator["aggregator container<br/>(Python — đọc sFTP PROD)"]
            Grafana["grafana container<br/>(Dashboard — Port 3000)"]
        end
        LocalDB["SQLite DB<br/>(Shared Docker Volume)"]
    end

    subgraph "Folder Deploy (Distribution Channel)"
        Binary["monitoring/bin/<br/>collector (Rust binary ~5MB)"]
        Config["monitoring/config/<br/>collector.yml<br/>processes.yml<br/>alert-rules.yml"]
    end

    subgraph "sFTP PROD (Data Sink)"
        SFTPMetrics["monitoring/metrics/{VM}/"]
        SFTPLogs["monitoring/logs/{VM}/"]
        SFTPAlerts["monitoring/alerts/{VM}/"]
        SFTPStatus["monitoring/status/{VM}_heartbeat.json"]
    end

    subgraph "VM-PROD-01"
        Cron1["Task Scheduler<br/>(mỗi 30-60s)"]
        Collector1["Rust Collector"]
        Buffer1["Local Buffer<br/>(khi sFTP down)"]
        State1["State File<br/>(log offsets)"]
    end

    subgraph "VM-PROD-02"
        Cron2["Task Scheduler"]
        Collector2["Rust Collector"]
    end

    subgraph "VM-PROD-03"
        Cron3["Task Scheduler"]
        Collector3["Rust Collector"]
    end

    subgraph "VM-PROD-04"
        Cron4["Task Scheduler"]
        Collector4["Rust Collector"]
    end

    %% Distribution: My Computer → Folder Deploy → VMs
    Binary -->|"VM đọc binary"| Collector1
    Config -->|"VM đọc config"| Collector1
    Binary -->|"VM đọc binary"| Collector2
    Binary -->|"VM đọc binary"| Collector3
    Binary -->|"VM đọc binary"| Collector4

    %% Task Scheduler triggers
    Cron1 -->|"Trigger"| Collector1
    Cron2 -->|"Trigger"| Collector2
    Cron3 -->|"Trigger"| Collector3
    Cron4 -->|"Trigger"| Collector4

    %% Collector writes to sFTP
    Collector1 -->|"Write JSON Lines"| SFTPMetrics
    Collector1 -->|"Write JSON Lines"| SFTPLogs
    Collector1 -->|"Write JSON Lines"| SFTPAlerts
    Collector1 -->|"Write heartbeat"| SFTPStatus
    Collector1 -->|"Fallback"| Buffer1
    Collector1 -->|"Save offsets"| State1

    Collector2 -->|"Write"| SFTPMetrics
    Collector3 -->|"Write"| SFTPMetrics
    Collector4 -->|"Write"| SFTPMetrics

    %% Aggregator reads from sFTP
    Aggregator -->|"sFTP Read"| SFTPMetrics
    Aggregator -->|"sFTP Read"| SFTPLogs
    Aggregator -->|"sFTP Read"| SFTPAlerts
    Aggregator -->|"sFTP Read"| SFTPStatus
    Aggregator -->|"Write"| LocalDB
    Grafana -->|"Query"| LocalDB
```

### Luồng dữ liệu chi tiết

```mermaid
sequenceDiagram
    participant CRON as Task Scheduler
    participant COL as Rust Collector
    participant PROC as /proc /sys filesystem
    participant LOGS as Log Files (/var/log/*)
    participant STATE as State File (local)
    participant BUF as Local Buffer
    participant FD as Folder Deploy
    participant SFTP as sFTP PROD
    participant AGG as Aggregator (Docker)
    participant DB as SQLite DB
    participant GF as Grafana

    Note over CRON,COL: Mỗi 30-60 giây
    CRON->>COL: Trigger execution

    Note over COL,FD: Đọc cấu hình
    COL->>FD: Đọc collector.yml, processes.yml, alert-rules.yml

    Note over COL,PROC: Thu thập System Metrics
    COL->>PROC: Đọc /proc/stat (CPU per core)
    COL->>PROC: Đọc /proc/meminfo (RAM chi tiết)
    COL->>PROC: Đọc /proc/loadavg (Load average)
    COL->>PROC: Đọc /proc/diskstats (Disk I/O)
    COL->>PROC: Đọc /proc/net/dev (Network I/O)
    COL->>PROC: Đọc /proc/{pid}/stat,status,io (Process metrics)

    Note over COL,LOGS: Thu thập Logs
    COL->>STATE: Đọc offsets từ state file
    COL->>LOGS: Tail từ offset → cuối file
    COL->>COL: Parse severity, đánh giá alert rules
    COL->>STATE: Lưu offsets mới

    Note over COL,SFTP: Ghi dữ liệu
    alt sFTP khả dụng
        COL->>SFTP: Append metrics.jsonl
        COL->>SFTP: Append logs.jsonl
        COL->>SFTP: Append alerts.jsonl (nếu có)
        COL->>SFTP: Write heartbeat.json
        COL->>BUF: Flush buffered data (nếu có)
    else sFTP không khả dụng
        COL->>BUF: Buffer tất cả dữ liệu locally
    end

    Note over AGG,SFTP: Aggregator (mỗi 60s)
    AGG->>SFTP: Đọc JSON Lines files mới
    AGG->>DB: Import metrics, logs, alerts
    AGG->>AGG: Kiểm tra heartbeats → phát hiện VM offline
    AGG->>AGG: Gửi email nếu có alert mới

    Note over GF,DB: Dashboard
    GF->>DB: Query metrics, logs, alerts
```

### Docker Compose Configuration

```yaml
# docker-compose.yml
version: "3.8"

services:
  aggregator:
    build:
      context: ./aggregator
      dockerfile: Dockerfile
    container_name: monitoring-aggregator
    restart: unless-stopped
    volumes:
      - monitoring-data:/data
      - ./config/aggregator.yml:/app/config/aggregator.yml:ro
      - ~/.ssh/sftp_readonly_key:/app/.ssh/id_rsa:ro
    environment:
      - TZ=Asia/Ho_Chi_Minh
      - SFTP_HOST=${SFTP_HOST}
      - SFTP_PORT=${SFTP_PORT:-22}
      - SFTP_USER=${SFTP_USER}
      - SMTP_HOST=${SMTP_HOST:-}
      - SMTP_PORT=${SMTP_PORT:-587}
      - SMTP_FROM=${SMTP_FROM:-}
      - SMTP_TO=${SMTP_TO:-}
    networks:
      - monitoring-net

  grafana:
    image: grafana/grafana-oss:10.4.0
    container_name: monitoring-grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - monitoring-data:/data:ro
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - grafana-storage:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD:-changeme}
      - GF_INSTALL_PLUGINS=frser-sqlite-datasource
      - TZ=Asia/Ho_Chi_Minh
    depends_on:
      - aggregator
    networks:
      - monitoring-net

volumes:
  monitoring-data:
    driver: local
  grafana-storage:
    driver: local

networks:
  monitoring-net:
    driver: bridge
```


## Thành phần và Giao diện (Components and Interfaces)

### 1. Rust Collector (Binary trên VM PROD)

**Triển khai:** Rust, biên dịch static với `musl` target (Linux) hoặc MSVC (Windows). Single binary ~5MB, zero dependencies.

**Crate dependencies (compile-time only):**
- `serde` + `serde_json` — JSON serialization
- `serde_yaml` — đọc config YAML
- `ssh2` hoặc `suppaftp` — sFTP client
- `chrono` — timestamp handling
- `regex` — log pattern matching
- `glob` — file path matching

**Execution model:** Không phải daemon. Mỗi lần Task Scheduler trigger, Collector chạy một lần rồi exit. Workflow mỗi lần chạy:

```
1. Đọc config từ Folder Deploy (collector.yml, processes.yml, alert-rules.yml)
2. Đọc state file local (log offsets, previous CPU/disk/net counters cho delta calculation)
3. Thu thập system metrics (đọc /proc/*, /sys/*)
4. Thu thập process metrics (đọc /proc/{pid}/*)
5. Tail log files từ saved offsets
6. Đánh giá alert rules trên log entries mới
7. Kết nối sFTP PROD → append JSON Lines vào files tương ứng
8. Nếu sFTP fail → buffer vào thư mục local
9. Nếu có buffered data + sFTP OK → flush buffer
10. Ghi heartbeat file
11. Lưu state file (new offsets, new counters)
12. Exit
```

**System metrics collection (Linux — đọc /proc):**

| Metric | Source | Cách đọc |
|--------|--------|----------|
| CPU per core | `/proc/stat` | Parse `cpu0`, `cpu1`, ... lines. Delta với previous reading để tính % |
| RAM chi tiết | `/proc/meminfo` | Parse MemTotal, MemFree, MemAvailable, Buffers, Cached, SwapTotal, SwapFree |
| Load average | `/proc/loadavg` | Parse 3 giá trị đầu tiên |
| Disk usage | `statvfs()` syscall per mount | Từ `/proc/mounts` lấy mount points, gọi statvfs |
| Disk I/O | `/proc/diskstats` | Parse read/write sectors, IO time. Delta với previous reading |
| Network I/O | `/proc/net/dev` | Parse bytes, packets, errors, drops per interface. Delta với previous |
| Open FDs | `/proc/sys/fs/file-nr` | Parse allocated file descriptors |
| System uptime | `/proc/uptime` | Parse uptime seconds |
| Inodes | `statvfs()` syscall | f_files, f_ffree per mount |

**Process metrics collection (Linux — đọc /proc/{pid}):**

| Metric | Source |
|--------|--------|
| CPU% | `/proc/{pid}/stat` — utime + stime, delta với previous |
| RSS memory | `/proc/{pid}/stat` hoặc `/proc/{pid}/status` — VmRSS |
| VSS memory | `/proc/{pid}/status` — VmSize |
| Open FDs | Count entries in `/proc/{pid}/fd/` |
| Thread count | `/proc/{pid}/status` — Threads |
| IO bytes | `/proc/{pid}/io` — read_bytes, write_bytes |
| Status | `/proc/{pid}/status` — State (R/S/Z/T/...) |
| Uptime | `/proc/{pid}/stat` — starttime, tính từ system boot time |
| Command line | `/proc/{pid}/cmdline` |
| User | `/proc/{pid}/status` — Uid, map qua /etc/passwd |

**Cấu hình Collector (`collector.yml`):**
```yaml
# Thông tin VM
vm_name: "VM-PROD-01"

# sFTP connection
sftp:
  host: "sftp-prod.example.com"
  port: 22
  username: "monitoring-writer"
  key_file: "/path/to/ssh/key"  # Hoặc đọc từ Folder Deploy

# Paths trên sFTP
sftp_paths:
  metrics: "/monitoring/metrics/{vm_name}"
  logs: "/monitoring/logs/{vm_name}"
  alerts: "/monitoring/alerts/{vm_name}"
  heartbeat: "/monitoring/status/{vm_name}_heartbeat.json"

# Local paths
local:
  state_file: "/var/tmp/collector_state.json"
  buffer_dir: "/var/tmp/collector_buffer"

# Log files cần tail
log_files:
  - path: "/var/log/syslog"
    type: "system"
    severity_patterns:
      error: "\\b(ERROR|error|ERR)\\b"
      warning: "\\b(WARNING|WARN|warning)\\b"
      critical: "\\b(CRITICAL|CRIT|FATAL|PANIC)\\b"
  - path: "/var/log/auth.log"
    type: "security"
  - path: "/var/log/nginx/error.log"
    type: "application"
    source: "nginx"
  - path: "/var/log/apps/**/*.log"
    type: "application"
    glob: true

# Network interfaces cần monitor (để trống = tất cả non-loopback)
network_interfaces: []

# Disk devices cần monitor (để trống = tất cả)
disk_devices: []
```

**Cấu hình Process giám sát (`processes.yml`):**
```yaml
processes:
  - name: "nginx"
    match: "nginx"
    alert_on_stop: true
  - name: "java-app"
    match: "java.*myapp"
    alert_on_stop: true
  - name: "postgresql"
    match: "postgres"
    alert_on_stop: true

zombie_threshold: 5  # Alert nếu > 5 zombie processes
```

**Cấu hình Alert Rules (`alert-rules.yml`):**
```yaml
rules:
  - name: "critical_error"
    severity_match: ["ERROR", "CRITICAL"]
    action: "alert"

  - name: "oom_killer"
    pattern: "Out of memory|OOM|oom-killer"
    severity_override: "CRITICAL"
    action: "alert"

  - name: "disk_full"
    pattern: "No space left on device"
    severity_override: "CRITICAL"
    action: "alert"

  - name: "auth_failure"
    source_match: "security"
    pattern: "Failed password|authentication failure"
    count_threshold: 5
    window_seconds: 300
    action: "alert"

  - name: "service_restart"
    pattern: "Started|Stopped|Restarting"
    source_match: "system"
    action: "alert"
```

**Giao diện:**
- **Input:** /proc/*, /sys/*, log files, config từ Folder Deploy
- **Output:** JSON Lines files trên sFTP PROD, heartbeat file, state file local

### 2. Task Scheduler Setup

**Linux (cron):**
```bash
# Crontab entry — chạy mỗi phút (cron minimum interval)
# Collector tự hoàn thành trong < 5s
* * * * * /path/to/folder-deploy/monitoring/bin/collector \
    --config /path/to/folder-deploy/monitoring/config/collector.yml \
    >> /var/log/collector.log 2>&1

# Nếu cần 30s interval, dùng trick:
* * * * * /path/to/folder-deploy/monitoring/bin/collector --config /path/to/config/collector.yml
* * * * * sleep 30 && /path/to/folder-deploy/monitoring/bin/collector --config /path/to/config/collector.yml
```

**Windows (Task Scheduler):**
```xml
<!-- Tạo qua schtasks hoặc Task Scheduler GUI -->
<!-- Trigger: mỗi 1 phút, repeat indefinitely -->
<!-- Action: Run collector.exe --config \\folder-deploy\monitoring\config\collector.yml -->
```

### 3. Aggregator (Docker container trên My Computer)

**Triển khai:** Docker container chạy Python daemon, quản lý bằng Docker Compose.

**Chức năng:**
- Kết nối sFTP PROD (read only) theo chu kỳ
- Đọc JSON Lines files mới từ tất cả VM directories
- Parse và import vào SQLite DB (metrics, logs, alerts)
- Theo dõi file offsets trên sFTP để tránh re-import
- Kiểm tra heartbeat files → phát hiện VM offline
- Gửi email notification cho alerts mới và VM offline
- Retention cleanup trên SQLite DB
- Export dữ liệu theo yêu cầu (CSV/JSON)
- Dọn dẹp JSON Lines files cũ trên sFTP PROD

**Aggregator config (`aggregator.yml`):**
```yaml
database:
  path: /data/monitoring.db

sftp:
  # Credentials từ environment variables
  base_path: /monitoring

polling:
  interval_seconds: 60

vms:
  - VM-PROD-01
  - VM-PROD-02
  - VM-PROD-03
  - VM-PROD-04

heartbeat:
  offline_threshold_seconds: 300  # 5 phút

email:
  enabled: true
  # SMTP config từ environment variables

retention:
  default_days: 90
  severity_overrides:
    ERROR: 180
    CRITICAL: 180
    WARNING: 90
    INFO: 30
    DEBUG: 30
  metrics_days: 90
  sftp_cleanup_days: 7  # Xóa files trên sFTP sau 7 ngày đã import

db_size_alert_percent: 85
```

**Giao diện:**
- **Input:** JSON Lines files từ sFTP PROD
- **Output:** SQLite DB, email alerts

### 4. Grafana Dashboard (Docker container trên My Computer)

**Triển khai:** Grafana OSS Docker container. Plugin `frser-sqlite-datasource` tự động cài đặt.

**Dashboard panels:**

| Panel | Loại | Dữ liệu |
|-------|------|----------|
| VM Status Overview | Stat | Online/Offline dựa trên heartbeat |
| CPU Usage per Core | Time series | `system_metrics` — cpu_cores JSON array |
| CPU Total | Time series | `system_metrics` — cpu_total_percent |
| RAM Breakdown | Stacked area | `system_metrics` — used/buffers/cached/free |
| Swap Usage | Time series | `system_metrics` — swap_used/total |
| Load Average | Time series | `system_metrics` — load_1/5/15 |
| Disk Usage per Mount | Gauge | `system_metrics` — disk_usage array |
| Disk I/O | Time series | `system_metrics` — disk_io read/write bytes/s |
| Network I/O | Time series | `system_metrics` — net_io bytes/packets per interface |
| Process Status | Table | `process_metrics` — name, status, CPU%, RSS, threads |
| Process CPU History | Time series | `process_metrics` — CPU% per process over time |
| Process Memory History | Time series | `process_metrics` — RSS per process over time |
| Recent Logs | Table | `logs` ordered by timestamp DESC |
| Active Alerts | Table | `alerts` where resolved = false |
| Data Freshness | Stat | Last heartbeat per VM |

**Grafana datasource provisioning:**
```yaml
apiVersion: 1
datasources:
  - name: MonitoringDB
    type: frser-sqlite-datasource
    access: proxy
    isDefault: true
    jsonData:
      path: /data/monitoring.db
    editable: false
```

### 5. Folder Deploy Structure

```
/folder-deploy/monitoring/
├── bin/
│   ├── collector                    # Rust binary (Linux, static linked)
│   └── collector.exe                # Rust binary (Windows, nếu cần)
├── config/
│   ├── collector-VM-PROD-01.yml     # Config per VM (hoặc dùng chung + override vm_name)
│   ├── collector-VM-PROD-02.yml
│   ├── collector-VM-PROD-03.yml
│   ├── collector-VM-PROD-04.yml
│   ├── processes.yml                # Danh sách process giám sát (chung)
│   └── alert-rules.yml             # Alert rules (chung)
└── setup/
    ├── install-cron.sh              # Script setup cron trên Linux VM
    └── install-task-scheduler.ps1   # Script setup Task Scheduler trên Windows VM
```

### 6. sFTP PROD Structure

```
/monitoring/
├── metrics/
│   ├── VM-PROD-01/
│   │   ├── 2024-01-15_metrics.jsonl    # System + process metrics
│   │   └── 2024-01-16_metrics.jsonl
│   ├── VM-PROD-02/
│   ├── VM-PROD-03/
│   └── VM-PROD-04/
├── logs/
│   ├── VM-PROD-01/
│   │   ├── 2024-01-15_system.jsonl
│   │   ├── 2024-01-15_application.jsonl
│   │   └── 2024-01-15_security.jsonl
│   ├── VM-PROD-02/
│   ├── VM-PROD-03/
│   └── VM-PROD-04/
├── alerts/
│   ├── VM-PROD-01/
│   │   └── 2024-01-15_alerts.jsonl
│   ├── VM-PROD-02/
│   ├── VM-PROD-03/
│   └── VM-PROD-04/
└── status/
    ├── VM-PROD-01_heartbeat.json
    ├── VM-PROD-02_heartbeat.json
    ├── VM-PROD-03_heartbeat.json
    └── VM-PROD-04_heartbeat.json
```


## Mô hình Dữ liệu (Data Models)

### 1. System Metrics Record (JSON Line — ghi bởi Rust Collector)

```json
{
  "type": "system_metrics",
  "timestamp": "2024-01-15T10:30:15Z",
  "hostname": "VM-PROD-01",
  "cpu": {
    "total_percent": 45.2,
    "cores": [
      {"core": 0, "user": 30.1, "system": 10.2, "idle": 55.5, "iowait": 4.2},
      {"core": 1, "user": 25.0, "system": 8.3, "idle": 62.1, "iowait": 4.6}
    ],
    "num_cores": 2
  },
  "memory": {
    "total_mb": 8192,
    "used_mb": 4096,
    "free_mb": 512,
    "buffers_mb": 256,
    "cached_mb": 3328,
    "available_mb": 4096,
    "percent": 50.0,
    "swap_total_mb": 2048,
    "swap_used_mb": 128,
    "swap_free_mb": 1920
  },
  "load_average": {
    "load_1": 1.25,
    "load_5": 0.98,
    "load_15": 0.75
  },
  "disk_usage": [
    {
      "mount": "/",
      "device": "/dev/sda1",
      "fs_type": "ext4",
      "total_gb": 100.0,
      "used_gb": 65.0,
      "available_gb": 35.0,
      "percent": 65.0,
      "inodes_total": 6553600,
      "inodes_used": 245000
    }
  ],
  "disk_io": [
    {
      "device": "sda",
      "read_bytes_per_sec": 1048576,
      "write_bytes_per_sec": 524288,
      "read_iops": 150,
      "write_iops": 75
    }
  ],
  "network_io": [
    {
      "interface": "eth0",
      "bytes_in_per_sec": 1048576,
      "bytes_out_per_sec": 524288,
      "packets_in_per_sec": 1500,
      "packets_out_per_sec": 800,
      "errors_in": 0,
      "errors_out": 0,
      "drops_in": 0,
      "drops_out": 0
    }
  ],
  "system": {
    "uptime_seconds": 864000,
    "open_file_descriptors": 3456
  }
}
```

### 2. Process Metrics Record (JSON Line — ghi bởi Rust Collector)

```json
{
  "type": "process_metrics",
  "timestamp": "2024-01-15T10:30:15Z",
  "hostname": "VM-PROD-01",
  "processes": [
    {
      "pid": 1234,
      "name": "nginx",
      "user": "www-data",
      "cpu_percent": 12.5,
      "rss_mb": 256.0,
      "vss_mb": 512.0,
      "open_fds": 45,
      "thread_count": 4,
      "io_read_bytes": 1048576,
      "io_write_bytes": 524288,
      "status": "running",
      "uptime_seconds": 86400,
      "cmdline": "nginx: worker process"
    }
  ],
  "zombie_count": 0,
  "total_processes": 142
}
```

### 3. Log Entry Record (JSON Line — ghi bởi Rust Collector)

```json
{
  "type": "log_entry",
  "timestamp": "2024-01-15T10:30:15Z",
  "hostname": "VM-PROD-01",
  "severity": "ERROR",
  "source": "nginx",
  "log_type": "application",
  "log_file": "/var/log/nginx/error.log",
  "message": "upstream timed out (110: Connection timed out)",
  "raw_line": "2024/01/15 10:30:15 [error] upstream timed out..."
}
```

### 4. Alert Record (JSON Line — ghi bởi Rust Collector hoặc Aggregator)

```json
{
  "type": "alert",
  "timestamp": "2024-01-15T10:30:15Z",
  "hostname": "VM-PROD-01",
  "alert_id": "a1b2c3d4-e5f6-7890",
  "severity": "CRITICAL",
  "rule_name": "oom_killer",
  "source": "system",
  "message": "Out of memory: Kill process 1234 (java) score 950",
  "origin": "collector"
}
```

### 5. Heartbeat Record (JSON — ghi bởi Rust Collector mỗi lần chạy)

```json
{
  "hostname": "VM-PROD-01",
  "timestamp": "2024-01-15T10:30:15Z",
  "collector_version": "0.1.0",
  "execution_time_ms": 1250,
  "metrics_collected": true,
  "logs_tailed": 5,
  "alerts_generated": 0,
  "buffer_pending": 0,
  "sftp_status": "ok"
}
```

### 6. Collector State File (JSON — local trên VM)

```json
{
  "last_run": "2024-01-15T10:30:15Z",
  "log_offsets": {
    "/var/log/syslog": {"offset": 1048576, "inode": 12345},
    "/var/log/nginx/error.log": {"offset": 524288, "inode": 67890}
  },
  "previous_cpu": {
    "total": {"user": 100000, "system": 50000, "idle": 800000, "iowait": 5000},
    "cores": [
      {"user": 50000, "system": 25000, "idle": 400000, "iowait": 2500}
    ]
  },
  "previous_disk_io": {
    "sda": {"read_sectors": 1000000, "write_sectors": 500000, "timestamp_ms": 1705312215000}
  },
  "previous_net_io": {
    "eth0": {"bytes_in": 10000000, "bytes_out": 5000000, "timestamp_ms": 1705312215000}
  },
  "alert_windows": {
    "auth_failure": {"count": 3, "window_start": "2024-01-15T10:25:00Z"}
  }
}
```

### 7. SQLite Schema (Aggregator — My Computer)

```sql
-- System metrics (flattened từ JSON cho query hiệu quả)
CREATE TABLE system_metrics (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    hostname TEXT NOT NULL,
    cpu_total_percent REAL,
    cpu_cores_json TEXT,          -- JSON array of per-core stats
    num_cores INTEGER,
    ram_total_mb INTEGER,
    ram_used_mb INTEGER,
    ram_free_mb INTEGER,
    ram_buffers_mb INTEGER,
    ram_cached_mb INTEGER,
    ram_available_mb INTEGER,
    ram_percent REAL,
    swap_total_mb INTEGER,
    swap_used_mb INTEGER,
    load_1 REAL,
    load_5 REAL,
    load_15 REAL,
    disk_usage_json TEXT,         -- JSON array of disk usage per mount
    disk_io_json TEXT,            -- JSON array of disk I/O per device
    network_io_json TEXT,         -- JSON array of network I/O per interface
    uptime_seconds INTEGER,
    open_fds INTEGER
);
CREATE INDEX idx_sysmetrics_ts_host ON system_metrics(timestamp, hostname);

-- Process metrics
CREATE TABLE process_metrics (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    hostname TEXT NOT NULL,
    pid INTEGER,
    name TEXT NOT NULL,
    user TEXT,
    cpu_percent REAL,
    rss_mb REAL,
    vss_mb REAL,
    open_fds INTEGER,
    thread_count INTEGER,
    io_read_bytes INTEGER,
    io_write_bytes INTEGER,
    status TEXT,
    uptime_seconds INTEGER,
    cmdline TEXT
);
CREATE INDEX idx_procmetrics_ts_host ON process_metrics(timestamp, hostname);
CREATE INDEX idx_procmetrics_name ON process_metrics(name);

-- Log entries
CREATE TABLE logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    hostname TEXT NOT NULL,
    severity TEXT NOT NULL,
    source TEXT NOT NULL,
    log_type TEXT NOT NULL,
    log_file TEXT,
    message TEXT NOT NULL
);
CREATE INDEX idx_logs_ts ON logs(timestamp);
CREATE INDEX idx_logs_host_sev ON logs(hostname, severity);
CREATE INDEX idx_logs_source ON logs(source);

-- Alerts
CREATE TABLE alerts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    hostname TEXT NOT NULL,
    alert_id TEXT UNIQUE NOT NULL,
    severity TEXT NOT NULL,
    rule_name TEXT NOT NULL,
    source TEXT,
    message TEXT NOT NULL,
    origin TEXT NOT NULL,         -- 'collector' hoặc 'aggregator'
    resolved INTEGER DEFAULT 0,
    notified INTEGER DEFAULT 0
);
CREATE INDEX idx_alerts_ts ON alerts(timestamp);
CREATE INDEX idx_alerts_unresolved ON alerts(resolved) WHERE resolved = 0;

-- VM status (heartbeat tracking)
CREATE TABLE vm_status (
    hostname TEXT PRIMARY KEY,
    last_heartbeat TEXT,
    collector_version TEXT,
    last_execution_time_ms INTEGER,
    sftp_status TEXT,
    status TEXT NOT NULL DEFAULT 'offline'  -- 'online' / 'offline'
);

-- sFTP file read tracking (Aggregator offset tracking)
CREATE TABLE sftp_file_offsets (
    file_path TEXT PRIMARY KEY,
    last_offset INTEGER NOT NULL DEFAULT 0,
    last_read_timestamp TEXT NOT NULL
);

-- Audit log
CREATE TABLE audit_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    user TEXT NOT NULL,
    action TEXT NOT NULL,
    query_content TEXT,
    ip_address TEXT
);
```


## Thuộc tính Đúng đắn (Correctness Properties)

*Thuộc tính đúng đắn (property) là một đặc điểm hoặc hành vi phải luôn đúng trong mọi lần thực thi hợp lệ của hệ thống — về bản chất là một phát biểu hình thức về những gì hệ thống phải làm. Các property đóng vai trò cầu nối giữa đặc tả dễ đọc cho con người và đảm bảo tính đúng đắn có thể kiểm chứng bằng máy.*

### Property 1: System metrics parsing — invariants

*Cho bất kỳ* nội dung `/proc/stat`, `/proc/meminfo`, `/proc/loadavg`, `/proc/uptime`, `/proc/sys/fs/file-nr` hợp lệ nào, system metrics parser phải extract các giá trị thỏa mãn: CPU percentages per core nằm trong [0, 100] và user+system+idle+iowait ≈ 100%; RAM used + free + buffers + cached <= total, available <= total, swap_used <= swap_total; Load average >= 0; Disk usage percent trong [0, 100], used + available <= total, inodes_used <= inodes_total; uptime > 0; open FDs >= 0.

**Validates: Requirements 1.2, 1.3, 1.4, 1.5, 1.8**

### Property 2: I/O delta calculation — non-negative deltas

*Cho bất kỳ* hai readings liên tiếp nào từ `/proc/diskstats` và `/proc/net/dev`, delta calculation phải trả về giá trị >= 0 cho tất cả metrics: disk read/write bytes per second, disk read/write IOPS, network bytes in/out per second, packets in/out per second, errors, drops. Nếu counter wrap-around (new < old), delta phải được xử lý đúng (reset về 0 hoặc tính wrap-around).

**Validates: Requirements 1.6, 1.7**

### Property 3: Process metrics parsing — invariants

*Cho bất kỳ* nội dung `/proc/{pid}/stat`, `/proc/{pid}/status`, `/proc/{pid}/io`, `/proc/{pid}/cmdline` hợp lệ nào, process metrics parser phải extract: CPU% trong [0, 100 * num_cores]; RSS >= 0 và VSS >= RSS; open_fds >= 0; thread_count >= 1; status thuộc tập {running, sleeping, zombie, stopped, idle, dead}; uptime_seconds >= 0; cmdline không rỗng (hoặc fallback về process name).

**Validates: Requirements 2.1**

### Property 4: JSON serialization round-trip

*Cho bất kỳ* record hợp lệ nào thuộc các loại: system_metrics, process_metrics, log_entry, alert, hoặc heartbeat — serialize thành JSON string rồi deserialize lại phải trả về object tương đương với object gốc. Mỗi JSON Line phải là một JSON object hoàn chỉnh (parseable independently).

**Validates: Requirements 1.9, 2.5, 3.5**

### Property 5: YAML config round-trip

*Cho bất kỳ* config object hợp lệ nào (collector config, process list, alert rules), serialize thành YAML rồi deserialize lại phải trả về object tương đương với object gốc.

**Validates: Requirements 1.10, 4.6**

### Property 6: Log offset tracking round-trip

*Cho bất kỳ* file path, offset, và inode nào, nếu lưu bookmark (path, offset, inode) vào state file (Collector) hoặc database (Aggregator) rồi đọc lại, giá trị trả về phải bằng chính xác giá trị đã lưu. Lần đọc file tiếp theo phải bắt đầu từ đúng offset đã lưu.

**Validates: Requirements 3.1, 5.3**

### Property 7: Log rotation detection

*Cho bất kỳ* file nào với saved state (inode, offset), nếu inode thay đổi (file mới) hoặc file size < saved offset (file bị truncate), Collector phải phát hiện rotation và reset offset về 0. Nếu inode giữ nguyên và file size >= saved offset, Collector phải tiếp tục đọc từ saved offset.

**Validates: Requirements 3.2**

### Property 8: Severity classification accuracy

*Cho bất kỳ* log line nào chứa severity keyword (ERROR, WARN, WARNING, CRITICAL, CRIT, FATAL, PANIC, DEBUG, INFO hoặc biến thể viết thường) và bất kỳ tập regex patterns cấu hình nào, Collector phải classify đúng severity level tương ứng trong tập chuẩn {DEBUG, INFO, WARNING, ERROR, CRITICAL}. Log line không chứa keyword nào phải được gán severity mặc định (INFO).

**Validates: Requirements 3.3**

### Property 9: Log entry completeness

*Cho bất kỳ* raw log line nào được Collector parse, output JSON record phải chứa đầy đủ các trường bắt buộc: `timestamp` (ISO 8601 hợp lệ), `hostname` (không rỗng), `severity` (thuộc tập hợp lệ), `source` (không rỗng), `log_type` (thuộc tập {system, application, security}), `message` (không rỗng), và `type` = "log_entry".

**Validates: Requirements 3.4**

### Property 10: Alert rule evaluation accuracy

*Cho bất kỳ* log entry nào và bất kỳ tập alert rules nào, nếu entry match rule (severity nằm trong severity_match list, HOẶC message match regex pattern, HOẶC count trong time window vượt threshold), thì phải tạo đúng một alert record với đúng rule_name và severity. Nếu entry không match bất kỳ rule nào, không được tạo alert.

**Validates: Requirements 3.6**

### Property 11: Missing process detection và alert creation

*Cho bất kỳ* danh sách process cấu hình giám sát (với `alert_on_stop: true`) và bất kỳ danh sách process đang chạy nào, mỗi process trong cấu hình mà không match với bất kỳ running process nào (theo regex match field) phải tạo đúng một alert. Process có match trong running list không được tạo alert. Tổng số alerts = số missing processes.

**Validates: Requirements 2.2, 2.3**

### Property 12: Zombie process threshold alerting

*Cho bất kỳ* danh sách process nào với random statuses và bất kỳ zombie_threshold nào, nếu count(status == "zombie") > threshold thì phải tạo alert, ngược lại không tạo alert.

**Validates: Requirements 2.4**

### Property 13: sFTP buffer flush round-trip

*Cho bất kỳ* tập records nào được buffer locally (khi sFTP không khả dụng), khi sFTP khôi phục và flush thành công, tất cả buffered records phải xuất hiện trên sFTP PROD và thư mục buffer local phải trống. Không được mất record nào trong quá trình buffer → flush.

**Validates: Requirements 4.3**

### Property 14: Search filter accuracy

*Cho bất kỳ* tập records nào trong SQLite database và bất kỳ tổ hợp filter nào (khoảng thời gian, hostname, severity, source, từ khóa nội dung), kết quả query phải là tập con chính xác của các records thỏa mãn TẤT CẢ điều kiện filter đồng thời, và không bỏ sót record nào thỏa mãn.

**Validates: Requirements 5.4**

### Property 15: VM offline detection

*Cho bất kỳ* heartbeat timestamp nào của một VM và bất kỳ ngưỡng offline_threshold nào, nếu (now - heartbeat_timestamp) > threshold thì VM phải được đánh dấu "offline", ngược lại "online". Không có trạng thái trung gian.

**Validates: Requirements 5.5**

### Property 16: No plaintext credentials in config

*Cho bất kỳ* config object nào (Collector hoặc Aggregator), trường kết nối sFTP phải sử dụng `key_file` (đường dẫn SSH key) hoặc environment variable reference, và KHÔNG được chứa trường `password` dạng plaintext string.

**Validates: Requirements 7.4**

### Property 17: Audit log completeness

*Cho bất kỳ* search query nào được thực hiện trên Dashboard, audit log record phải chứa đầy đủ: `user` (không rỗng), `timestamp` (ISO 8601 hợp lệ), `action` (không rỗng), và `query_content` (không rỗng).

**Validates: Requirements 7.5**

### Property 18: Retention cleanup correctness

*Cho bất kỳ* tập records nào trong SQLite DB với timestamps khác nhau và bất kỳ retention config nào (per severity), sau khi chạy retention cleanup: tất cả records có timestamp cũ hơn retention period tương ứng (theo severity của record) phải bị xóa, và tất cả records trong retention period phải được giữ nguyên.

**Validates: Requirements 8.2**

### Property 19: Retention ordering invariant

*Cho bất kỳ* retention config hợp lệ nào, retention period của ERROR/CRITICAL phải >= retention period của WARNING, và WARNING phải >= retention period của INFO/DEBUG. Giá trị mặc định khi không cấu hình phải là 90 ngày.

**Validates: Requirements 8.1, 8.3**

### Property 20: Data export round-trip

*Cho bất kỳ* tập records nào trong database, export ra CSV hoặc JSON rồi import lại phải trả về tập records tương đương với tập gốc (cùng số lượng, cùng giá trị các trường).

**Validates: Requirements 8.5**


## Xử lý Lỗi (Error Handling)

### 1. Lỗi Rust Collector (trên VM PROD)

| Tình huống | Xử lý |
|------------|--------|
| Config file không tìm thấy trên Folder Deploy | Log error ra stderr (captured bởi cron), exit code 1. Task Scheduler chạy lại lần tiếp theo |
| Config file YAML không hợp lệ | Log error chi tiết (dòng lỗi, lý do), exit code 1 |
| /proc file không đọc được (permission) | Skip metric đó, log warning, tiếp tục thu thập các metrics khác |
| Log file không tồn tại hoặc không có quyền đọc | Skip file đó, log warning, tiếp tục tail các file khác |
| Log file bị rotate giữa chừng | Phát hiện qua inode change hoặc size < offset, reset offset, đọc từ đầu file mới |
| Log line không parse được | Ghi raw line với severity = "INFO" (default), không crash |
| sFTP connection failed | Buffer tất cả dữ liệu vào local buffer directory, exit code 0 (không phải lỗi fatal) |
| sFTP write timeout | Retry 2 lần với backoff (1s, 3s), nếu vẫn fail → buffer locally |
| Local buffer directory đầy | Log critical error, ghi heartbeat với `buffer_pending` count, tiếp tục thu thập nhưng drop oldest buffered data |
| State file corrupt | Reset state (tất cả offsets về 0, counters về 0), log warning. Lần chạy đầu tiên sẽ đọc lại từ đầu |
| Process /proc/{pid} biến mất giữa chừng | Skip process đó (process đã exit), không crash |
| Collector chạy quá lâu (> 30s) | Không có timeout tự động — Task Scheduler sẽ start instance mới. Collector nên dùng file lock để tránh concurrent execution |

### 2. Lỗi Aggregator (trên My Computer)

| Tình huống | Xử lý |
|------------|--------|
| sFTP PROD không kết nối được | Log error, retry lần tiếp theo (60s). Dashboard hiển thị "Last sync: X minutes ago" |
| sFTP timeout | Retry với exponential backoff (max 3 lần per cycle) |
| SSH key không hợp lệ | Log error rõ ràng với hướng dẫn fix, cần admin thay key |
| JSON Line không parse được | Log warning với raw line, skip line đó, tiếp tục import |
| Duplicate record (alert_id đã tồn tại) | Skip silently (idempotent import) |
| SQLite DB bị lock | Retry với backoff. Aggregator là writer duy nhất, Grafana chỉ read |
| SQLite DB quá lớn | Chạy retention cleanup ngay lập tức. Gửi email cảnh báo |
| SQLite DB bị corrupt | Log critical error. Cần manual recovery — recreate DB, re-import từ sFTP files |
| Email SMTP connection failed | Log warning, queue alert cho lần gửi tiếp theo. Không block main loop |
| Heartbeat file không tìm thấy cho VM | Đánh dấu VM = "offline", tạo alert |

### 3. Lỗi Docker

| Tình huống | Xử lý |
|------------|--------|
| Aggregator container crash | `restart: unless-stopped` tự khởi động lại. sFTP file offsets trong DB giữ trạng thái |
| Grafana container crash | `restart: unless-stopped` tự khởi động lại. Grafana storage trên persistent volume |
| Docker volume bị mất | Cần recreate DB. JSON Lines files trên sFTP PROD vẫn còn, có thể re-import toàn bộ |
| Disk đầy trên My Computer | Aggregator log error khi write DB fail. Cần manual cleanup |

### 4. Concurrent Execution Protection (Collector)

Vì Task Scheduler có thể trigger instance mới trong khi instance cũ chưa xong:

```rust
// File lock để tránh concurrent execution
let lock_file = "/var/tmp/collector.lock";
let lock = File::create(lock_file)?;
if lock.try_lock_exclusive().is_err() {
    eprintln!("Another collector instance is running, exiting");
    std::process::exit(0);
}
// ... collector logic ...
// Lock tự động release khi process exit
```

## Chiến lược Kiểm thử (Testing Strategy)

### Phương pháp kiểm thử kép

Hệ thống sử dụng kết hợp **unit test** và **property-based test** để đảm bảo tính đúng đắn toàn diện:

- **Unit tests**: Kiểm tra các ví dụ cụ thể, edge cases, và điều kiện lỗi
- **Property-based tests**: Kiểm tra các thuộc tính phổ quát trên nhiều input ngẫu nhiên
- Cả hai bổ sung cho nhau: unit tests bắt lỗi cụ thể, property tests verify tính đúng đắn tổng quát

### Ngôn ngữ và Công cụ

**Rust Collector:**
- **Unit test framework:** `#[cfg(test)]` built-in + `cargo test`
- **Property-based testing library:** `proptest` crate
- **Mỗi property test chạy tối thiểu 100 iterations** (`proptest! { #![proptest_config(ProptestConfig::with_cases(100))] ... }`)

**Aggregator (Python):**
- **Unit test framework:** pytest
- **Property-based testing library:** Hypothesis
- **Mỗi property test chạy tối thiểu 100 iterations** (`@settings(max_examples=100)`)

**Chung:**
- Mỗi property test phải có comment tham chiếu đến property trong design document
- Tag format: `Feature: centralized-logging-monitoring, Property {number}: {title}`
- Mỗi correctness property được implement bởi MỘT property-based test duy nhất

### Property-Based Tests — Rust Collector

| Test | Property | Mô tả |
|------|----------|--------|
| `test_prop_system_metrics_invariants` | Property 1 | Cho random /proc content, verify parsing thỏa mãn invariants |
| `test_prop_io_delta_non_negative` | Property 2 | Cho random consecutive readings, verify delta >= 0 |
| `test_prop_process_metrics_invariants` | Property 3 | Cho random /proc/{pid} content, verify parsing invariants |
| `test_prop_json_serialization_roundtrip` | Property 4 | Cho random records, verify JSON serialize/deserialize round-trip |
| `test_prop_yaml_config_roundtrip` | Property 5 | Cho random config objects, verify YAML round-trip |
| `test_prop_offset_tracking_roundtrip` | Property 6 | Cho random paths + offsets, verify save/load round-trip |
| `test_prop_log_rotation_detection` | Property 7 | Cho random (inode, offset, size) tuples, verify rotation detection |
| `test_prop_severity_classification` | Property 8 | Cho random log lines + patterns, verify classification |
| `test_prop_log_entry_completeness` | Property 9 | Cho random log lines, verify output có đầy đủ required fields |
| `test_prop_alert_rule_evaluation` | Property 10 | Cho random entries + rules, verify matching accuracy |
| `test_prop_missing_process_detection` | Property 11 | Cho random config + running lists, verify detection + alerts |
| `test_prop_zombie_threshold_alerting` | Property 12 | Cho random process lists + thresholds, verify alerting |
| `test_prop_buffer_flush_roundtrip` | Property 13 | Cho random records, verify buffer → flush preserves all data |
| `test_prop_no_plaintext_credentials` | Property 16 | Cho random config objects, verify no password plaintext |

### Property-Based Tests — Aggregator (Python)

| Test | Property | Mô tả |
|------|----------|--------|
| `test_prop_search_filter_accuracy` | Property 14 | Cho random records + filters, verify query accuracy |
| `test_prop_vm_offline_detection` | Property 15 | Cho random timestamps + thresholds, verify status detection |
| `test_prop_audit_log_completeness` | Property 17 | Cho random queries, verify audit log đầy đủ |
| `test_prop_retention_cleanup` | Property 18 | Cho random records + retention config, verify cleanup |
| `test_prop_retention_ordering` | Property 19 | Cho random retention configs, verify ordering invariant |
| `test_prop_data_export_roundtrip` | Property 20 | Cho random records, verify export/import round-trip |

### Unit Tests — Rust Collector

| Test | Mô tả | Yêu cầu |
|------|--------|----------|
| `test_parse_real_proc_stat` | Parse actual /proc/stat sample | Req 1.2 |
| `test_parse_real_proc_meminfo` | Parse actual /proc/meminfo sample | Req 1.3 |
| `test_parse_real_proc_diskstats` | Parse actual /proc/diskstats sample | Req 1.6 |
| `test_parse_real_proc_net_dev` | Parse actual /proc/net/dev sample | Req 1.7 |
| `test_parse_real_proc_pid_stat` | Parse actual /proc/{pid}/stat sample | Req 2.1 |
| `test_counter_wraparound_handling` | Verify delta = 0 khi counter wraps | Edge case |
| `test_missing_proc_file_graceful` | Verify skip khi /proc file không tồn tại | Edge case |
| `test_empty_log_file_handling` | Verify không crash khi log file trống | Edge case |
| `test_corrupt_state_file_reset` | Verify reset state khi file corrupt | Edge case |
| `test_concurrent_lock_prevents_double_run` | Verify file lock ngăn concurrent execution | Req 4.5 |
| `test_sftp_retry_on_timeout` | Verify retry logic khi sFTP timeout | Req 4.3 |
| `test_heartbeat_contains_required_fields` | Verify heartbeat JSON đầy đủ | Req 4.4 |
| `test_glob_pattern_matching` | Verify glob matching cho log file paths | Req 3.1 |

### Unit Tests — Aggregator (Python)

| Test | Mô tả | Yêu cầu |
|------|--------|----------|
| `test_import_system_metrics_jsonl` | Import actual metrics JSONL file | Req 5.2 |
| `test_import_process_metrics_jsonl` | Import actual process metrics JSONL | Req 5.2 |
| `test_import_logs_jsonl` | Import actual logs JSONL file | Req 5.2 |
| `test_duplicate_alert_skipped` | Verify duplicate alert_id bị skip | Edge case |
| `test_corrupt_json_line_skipped` | Verify dòng JSON lỗi bị skip | Edge case |
| `test_email_sent_on_new_alert` | Verify email gửi khi có alert mới (mock SMTP) | Req 5.6 |
| `test_email_sent_on_vm_offline` | Verify email gửi khi VM offline (mock SMTP) | Req 5.6 |
| `test_grafana_accessible_localhost_3000` | Verify Grafana chạy trên localhost:3000 | Req 6.5 |
| `test_grafana_requires_auth` | Verify truy cập không auth bị từ chối | Req 7.1 |
| `test_retention_default_90_days` | Verify retention mặc định là 90 ngày | Req 8.1 |
| `test_db_size_alert_threshold` | Verify cảnh báo khi DB đạt ngưỡng | Req 8.4 |
| `test_sftp_cleanup_old_files` | Verify xóa files cũ trên sFTP sau import | Req 8.6 |

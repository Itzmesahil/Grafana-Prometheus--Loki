# Centralized Monitoring & Logging Setup using Grafana, Prometheus, Loki & Promtail

Created By: **Sahil Shaikh**
Email: **[itzmesahilshaikh@gmail.com](mailto:itzmesahilshaikh@gmail.com)**

---

# Project Overview

This project demonstrates a complete centralized observability setup using:

* Grafana
* Prometheus
* Alertmanager
* Node Exporter
* Loki
* Promtail

This setup collects:

* Infrastructure metrics
* Linux logs
* Service logs
* Alerts

and visualizes everything centrally in Grafana.

---

# Architecture

```text
                    +----------------------+
                    |      GRAFANA        |
                    | Dashboards & Logs   |
                    +----------+----------+
                               |
               +---------------+----------------+
               |                                |
               v                                v
       +---------------+               +---------------+
       |  Prometheus   |               |     Loki      |
       | Metrics Store |               |  Log Storage  |
       +-------+-------+               +-------+-------+
               |                               ^
               |                               |
               v                               |
      +----------------+               +---------------+
      | Node Exporter  |               |   Promtail    |
      | Metrics Agent  |               |  Log Shipper  |
      +----------------+               +---------------+

                               |
                               v
                     +----------------+
                     | Alertmanager   |
                     | Alert Routing  |
                     +----------------+
```

---

# Server Architecture

## Node 1 (Monitoring Server)

Install:

* Grafana
* Prometheus
* Alertmanager
* Loki

---

## Node 2 (Client Server)

Install:

* Node Exporter
* Promtail

---

# Monitoring vs Logging

## Metrics Flow

```text
Node Exporter --> Prometheus --> Grafana
```

---

## Logs Flow

```text
Promtail --> Loki --> Grafana
```

---

## Alerting Flow

```text
Prometheus --> Alertmanager
```

---

# Prerequisites

* Ubuntu/Debian Linux
* sudo access
* Internet connectivity
* Open ports:

| Port | Service       |
| ---- | ------------- |
| 3000 | Grafana       |
| 9090 | Prometheus    |
| 9093 | Alertmanager  |
| 3100 | Loki          |
| 9100 | Node Exporter |
| 9080 | Promtail      |

---

# Install Grafana

Official Documentation:

[https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/](https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/)

---

## Step 1 — Add Grafana Repository

```bash
sudo apt update

sudo apt install -y software-properties-common wget apt-transport-https

sudo mkdir -p /etc/apt/keyrings/

wget -q -O - https://apt.grafana.com/gpg.key | \
gpg --dearmor | \
sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null

echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | \
sudo tee /etc/apt/sources.list.d/grafana.list
```

---

## Step 2 — Install Grafana

```bash
sudo apt update
sudo apt install grafana -y
```

---

## Step 3 — Start Grafana

```bash
sudo systemctl enable --now grafana-server
```

---

## Step 4 — Verify

```bash
systemctl status grafana-server
```

---

## Access Grafana

```text
http://<SERVER-IP>:3000
```

Default credentials:

```text
admin
admin
```

---

# Install Prometheus

Official Documentation:

[https://computingforgeeks.com/install-prometheus-ubuntu-2604/](https://computingforgeeks.com/install-prometheus-ubuntu-2604/)

---

## Step 1 — Create User

```bash
sudo useradd --system --no-create-home --shell /bin/false prometheus
```

---

## Step 2 — Create Directories

```bash
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
```

---

## Step 3 — Download Prometheus

```bash
cd /tmp

PROM_VER="3.11.3"

wget https://github.com/prometheus/prometheus/releases/download/v${PROM_VER}/prometheus-${PROM_VER}.linux-amd64.tar.gz
```

---

## Step 4 — Extract

```bash
tar xzf prometheus-${PROM_VER}.linux-amd64.tar.gz
```

---

## Step 5 — Move Binaries

```bash
sudo cp prometheus-${PROM_VER}.linux-amd64/prometheus /usr/local/bin/
sudo cp prometheus-${PROM_VER}.linux-amd64/promtool /usr/local/bin/
```

---

## Step 6 — Copy Files

```bash
sudo cp -r prometheus-${PROM_VER}.linux-amd64/consoles /etc/prometheus
sudo cp -r prometheus-${PROM_VER}.linux-amd64/console_libraries /etc/prometheus
```

---

## Step 7 — Create Configuration

```bash
sudo vi /etc/prometheus/prometheus.yml
```

Paste:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - localhost:9093

scrape_configs:
  - job_name: "prometheus"

    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node_exporter"

    static_configs:
      - targets:
          - "localhost:9100"
          - "<NODE2-IP>:9100"
```

---

## Step 8 — Permissions

```bash
sudo chown -R prometheus:prometheus /etc/prometheus
sudo chown -R prometheus:prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /usr/local/bin/prometheus
sudo chown prometheus:prometheus /usr/local/bin/promtool
```

---

## Step 9 — Create Service File

```bash
sudo vi /etc/systemd/system/prometheus.service
```

Paste:

```ini
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
Group=prometheus
Type=simple

ExecStart=/usr/local/bin/prometheus \
 --config.file=/etc/prometheus/prometheus.yml \
 --storage.tsdb.path=/var/lib/prometheus/

Restart=always

[Install]
WantedBy=multi-user.target
```

---

## Step 10 — Start Prometheus

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
```

---

## Step 11 — Validate Configuration

```bash
promtool check config /etc/prometheus/prometheus.yml
```

---

## Step 12 — Verify

```bash
systemctl status prometheus
```

---

## Access Prometheus

```text
http://<SERVER-IP>:9090
```

---

# Install Alertmanager

Official Documentation:

[https://prometheus.io/docs/alerting/latest/alertmanager/](https://prometheus.io/docs/alerting/latest/alertmanager/)

---

## Step 1 — Create User

```bash
sudo useradd --system --no-create-home --shell /bin/false alertmanager
```

---

## Step 2 — Create Directories

```bash
sudo mkdir /etc/alertmanager
sudo mkdir /var/lib/alertmanager
```

---

## Step 3 — Download Alertmanager

```bash
cd /tmp

ALERT_VER="0.28.1"

wget https://github.com/prometheus/alertmanager/releases/download/v${ALERT_VER}/alertmanager-${ALERT_VER}.linux-amd64.tar.gz
```

---

## Step 4 — Extract

```bash
tar xzf alertmanager-${ALERT_VER}.linux-amd64.tar.gz
```

---

## Step 5 — Move Binaries

```bash
sudo cp alertmanager-${ALERT_VER}.linux-amd64/alertmanager /usr/local/bin/
sudo cp alertmanager-${ALERT_VER}.linux-amd64/amtool /usr/local/bin/
```

---

## Step 6 — Create Configuration

```bash
sudo vi /etc/alertmanager/alertmanager.yml
```

Paste:

```yaml
route:
  receiver: 'default-receiver'

receivers:
  - name: 'default-receiver'
```

---

## Step 7 — Permissions

```bash
sudo chown -R alertmanager:alertmanager /etc/alertmanager
sudo chown -R alertmanager:alertmanager /var/lib/alertmanager
sudo chown alertmanager:alertmanager /usr/local/bin/alertmanager
sudo chown alertmanager:alertmanager /usr/local/bin/amtool
```

---

## Step 8 — Create Service File

```bash
sudo vi /etc/systemd/system/alertmanager.service
```

Paste:

```ini
[Unit]
Description=Alertmanager
After=network.target

[Service]
User=alertmanager
Group=alertmanager
Type=simple

ExecStart=/usr/local/bin/alertmanager \
  --config.file=/etc/alertmanager/alertmanager.yml \
  --storage.path=/var/lib/alertmanager

Restart=always

[Install]
WantedBy=multi-user.target
```

---

## Step 9 — Start Alertmanager

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now alertmanager
```

---

## Step 10 — Verify

```bash
systemctl status alertmanager
```

---

## Access Alertmanager

```text
http://<SERVER-IP>:9093
```

---

# Configure Alert Rules

Create:

```bash
sudo vi /etc/prometheus/alert_rules.yml
```

Paste:

```yaml
groups:
  - name: node_alerts

    rules:
      - alert: HighCPUUsage

        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 80

        for: 1m

        labels:
          severity: warning

        annotations:
          summary: "High CPU Usage"
          description: "CPU usage is above 80%"
```

---

## Validate Rules

```bash
promtool check rules /etc/prometheus/alert_rules.yml
```

---

## Restart Prometheus

```bash
sudo systemctl restart prometheus
```

---

# Install Node Exporter

Install on Node 2.

---

## Step 1 — Create User

```bash
sudo useradd --system --no-create-home --shell /bin/false node_exporter
```

---

## Step 2 — Download

```bash
cd /tmp

NODE_VER="1.9.1"

wget https://github.com/prometheus/node_exporter/releases/download/v${NODE_VER}/node_exporter-${NODE_VER}.linux-amd64.tar.gz
```

---

## Step 3 — Extract

```bash
tar xzf node_exporter-${NODE_VER}.linux-amd64.tar.gz
```

---

## Step 4 — Move Binary

```bash
sudo cp node_exporter-${NODE_VER}.linux-amd64/node_exporter /usr/local/bin/
```

---

## Step 5 — Permissions

```bash
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

---

## Step 6 — Service File

```bash
sudo vi /etc/systemd/system/node_exporter.service
```

Paste:

```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple

ExecStart=/usr/local/bin/node_exporter

Restart=always

[Install]
WantedBy=multi-user.target
```

---

## Step 7 — Start Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
```

---

## Verify

```bash
systemctl status node_exporter
```

---

## Access

```text
http://<NODE2-IP>:9100/metrics
```

---

# Install Loki

Install on Node 1.

---

## Step 1 — Create User

```bash
sudo useradd --system --no-create-home --shell /bin/false loki
```

---

## Step 2 — Download Loki

```bash
cd /tmp

wget https://github.com/grafana/loki/releases/download/v3.5.0/loki-linux-amd64.zip
```

---

## Step 3 — Install unzip

```bash
sudo apt install unzip -y
```

---

## Step 4 — Extract

```bash
unzip loki-linux-amd64.zip
```

---

## Step 5 — Move Binary

```bash
mv loki-linux-amd64 loki
chmod +x loki

sudo mv loki /usr/local/bin/
```

---

## Step 6 — Directories

```bash
sudo mkdir -p /etc/loki
sudo mkdir -p /data/loki/chunks
sudo mkdir -p /data/loki/rules
```

---

## Step 7 — Configuration

```bash
sudo vi /etc/loki/loki-config.yaml
```

Paste:

```yaml
auth_enabled: false

server:
  http_listen_port: 3100
  http_listen_address: 0.0.0.0

common:
  path_prefix: /data/loki

  storage:
    filesystem:
      chunks_directory: /data/loki/chunks
      rules_directory: /data/loki/rules

  replication_factor: 1

  ring:
    instance_addr: 127.0.0.1

    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2025-01-01
      store: tsdb
      object_store: filesystem
      schema: v13

      index:
        prefix: index_
        period: 24h

limits_config:
  allow_structured_metadata: false

ruler:
  alertmanager_url: http://localhost:9093
```

---

## Step 8 — Permissions

```bash
sudo chown -R loki:loki /etc/loki
sudo chown -R loki:loki /data/loki
sudo chown loki:loki /usr/local/bin/loki
```

---

## Step 9 — Service File

```bash
sudo vi /etc/systemd/system/loki.service
```

Paste:

```ini
[Unit]
Description=Loki
After=network.target

[Service]
User=loki
Group=loki

ExecStart=/usr/local/bin/loki -config.file=/etc/loki/loki-config.yaml

Restart=always

[Install]
WantedBy=multi-user.target
```

---

## Step 10 — Start Loki

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now loki
```

---

## Verify

```bash
systemctl status loki
```

---

## Check Ready

```bash
curl http://localhost:3100/ready
```

Expected:

```text
ready
```

---

# Install Promtail

Install on Node 2.

---

## Step 1 — Create User

```bash
sudo useradd --system --no-create-home --shell /bin/false promtail
```

---

## Step 2 — Download

```bash
cd /tmp

wget https://github.com/grafana/loki/releases/download/v3.5.0/promtail-linux-amd64.zip
```

---

## Step 3 — Extract

```bash
unzip promtail-linux-amd64.zip
```

---

## Step 4 — Move Binary

```bash
mv promtail-linux-amd64 promtail
chmod +x promtail

sudo mv promtail /usr/local/bin/
```

---

## Step 5 — Directories

```bash
sudo mkdir -p /etc/promtail
sudo mkdir -p /data/promtail
```

---

## Step 6 — Configuration

```bash
sudo vi /etc/promtail/config.yml
```

Paste:

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /data/promtail/positions.yaml

clients:
  - url: http://<NODE1-IP>:3100/loki/api/v1/push

scrape_configs:
  - job_name: system

    static_configs:
      - targets:
          - localhost

        labels:
          job: varlogs
          host: node2
          __path__: /var/log/*.log
```

---

## Step 7 — Permissions

```bash
sudo chown -R promtail:promtail /etc/promtail
sudo chown -R promtail:promtail /data/promtail
sudo chown promtail:promtail /usr/local/bin/promtail
```

---

## Step 8 — Service File

```bash
sudo vi /etc/systemd/system/promtail.service
```

Paste:

```ini
[Unit]
Description=Promtail
After=network.target

[Service]
User=root
Group=root

ExecStart=/usr/local/bin/promtail -config.file=/etc/promtail/config.yml

Restart=always

[Install]
WantedBy=multi-user.target
```

---

## Step 9 — Start Promtail

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now promtail
```

---

## Verify

```bash
systemctl status promtail
```

---

# Configure Grafana Datasources

## Add Prometheus Datasource

URL:

```text
http://localhost:9090
```

---

## Add Loki Datasource

URL:

```text
http://localhost:3100
```

---

# Import Dashboard

## Node Exporter Dashboard ID

```text
1860
```

---

# Loki Queries

## All Logs

```text
{job="varlogs"}
```

---

## Errors Only

```text
{job="varlogs"} |= "error"
```

---

## Auth Logs

```text
{filename="/var/log/auth.log"}
```

---

## NGINX Logs

```text
{filename="/var/log/nginx/access.log"}
```

---

# Useful Commands

## Check Services

```bash
systemctl status prometheus
systemctl status grafana-server
systemctl status alertmanager
systemctl status node_exporter
systemctl status loki
systemctl status promtail
```

---

## Check Logs

```bash
journalctl -u prometheus -f
journalctl -u loki -f
journalctl -u promtail -f
journalctl -u alertmanager -f
```

---

# Important Interview Concepts

| Concept                | Explanation                     |
| ---------------------- | ------------------------------- |
| Pull Model             | Prometheus scrapes metrics      |
| Push Model             | Promtail pushes logs            |
| Metrics                | Numeric monitoring data         |
| Logs                   | Text-based events               |
| Centralized Monitoring | One monitoring server           |
| Exporters              | Expose metrics                  |
| Log Shippers           | Send logs                       |
| Alerting               | Prometheus rules + Alertmanager |
| Log Aggregation        | Loki centralizes logs           |

---

# Final Architecture Summary

```text
Metrics:
Node Exporter --> Prometheus --> Grafana

Logs:
Promtail --> Loki --> Grafana

Alerts:
Prometheus --> Alertmanager
```

---

# Author

**Sahil Shaikh**
Email: **[itzmesahilshaikh@gmail.com](mailto:itzmesahilshaikh@gmail.com)**

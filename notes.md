# NOTES.md — Monitoring & Observability Quick Notes

Created By: **Sahil Shaikh**
Email: **[itzmesahil@gmail.com](mailto:itzmesahil@gmail.com)**

---

# 1. What is Monitoring?

Monitoring means continuously checking:

* server health
* CPU
* RAM
* disk
* services
* applications
* logs
* alerts

Purpose:

* troubleshooting
* uptime monitoring
* issue detection
* performance analysis

---

# 2. Observability Stack Used

| Tool          | Purpose                       |
| ------------- | ----------------------------- |
| Grafana       | Visualization & dashboards    |
| Prometheus    | Metrics collection & storage  |
| Node Exporter | Linux server metrics          |
| Alertmanager  | Alert routing & notifications |
| Loki          | Log storage                   |
| Promtail      | Sends logs to Loki            |

---

# 3. Architecture

```text
Metrics Flow:
Node Exporter --> Prometheus --> Grafana

Logs Flow:
Promtail --> Loki --> Grafana

Alerting Flow:
Prometheus --> Alertmanager --> Email
```

---

# 4. Node Architecture

## Node 1 (Monitoring Server)

Installed:

* Grafana
* Prometheus
* Alertmanager
* Loki

---

## Node 2 (Client Server)

Installed:

* Node Exporter
* Promtail

---

# 5. Prometheus

## Purpose

Collects and stores metrics.

---

## Works on Pull Model

Prometheus pulls metrics from exporters.

Example:

```text
Prometheus --> Node Exporter
```

---

## Important Port

```text
9090
```

---

## Main Config File

```bash
/etc/prometheus/prometheus.yml
```

---

## Rule File

```bash
/etc/prometheus/alert_rules.yml
```

---

## Important Commands

### Validate Config

```bash
promtool check config /etc/prometheus/prometheus.yml
```

---

### Validate Rules

```bash
promtool check rules /etc/prometheus/alert_rules.yml
```

---

### Restart

```bash
sudo systemctl restart prometheus
```

---

## Important URLs

### Targets

```text
http://SERVER-IP:9090/targets
```

---

### Alerts

```text
http://SERVER-IP:9090/alerts
```

---

### Rules

```text
http://SERVER-IP:9090/rules
```

---

# 6. Node Exporter

## Purpose

Provides Linux metrics:

* CPU
* RAM
* disk
* network
* filesystem

---

## Important Port

```text
9100
```

---

## Metrics URL

```text
http://SERVER-IP:9100/metrics
```

---

## Service Name

```bash
node_exporter
```

---

## Restart

```bash
sudo systemctl restart node_exporter
```

---

# 7. Grafana

## Purpose

Visualization platform.

Used for:

* dashboards
* metrics
* logs
* alert visualization

---

## Important Port

```text
3000
```

---

## URL

```text
http://SERVER-IP:3000
```

---

## Default Login

```text
admin
admin
```

---

## Datasources Added

### Prometheus

```text
http://localhost:9090
```

---

### Loki

```text
http://localhost:3100
```

---

## Important Dashboard

### Node Exporter Dashboard

```text
1860
```

---

# 8. Loki

## Purpose

Centralized log storage.

Stores logs from:

* Linux
* applications
* services

---

## Important Port

```text
3100
```

---

## Important Config

```bash
/etc/loki/loki-config.yaml
```

---

## Important URL

### Health Check

```bash
curl http://localhost:3100/ready
```

Expected:

```text
ready
```

---

## Service

```bash
loki
```

---

## Restart

```bash
sudo systemctl restart loki
```

---

# 9. Promtail

## Purpose

Collects logs and pushes them to Loki.

---

## Works on Push Model

```text
Promtail --> Loki
```

---

## Important Config

```bash
/etc/promtail/config.yml
```

---

## Service

```bash
promtail
```

---

## Restart

```bash
sudo systemctl restart promtail
```

---

## Example Scrape Config

```yaml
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

# 10. Alertmanager

## Purpose

Handles alerts from Prometheus.

Used for:

* email alerts
* Slack alerts
* Teams alerts
* routing
* grouping

---

## Important Port

```text
9093
```

---

## URL

```text
http://SERVER-IP:9093
```

---

## Config File

```bash
/etc/alertmanager/alertmanager.yml
```

---

## Restart

```bash
sudo systemctl restart alertmanager
```

---

## Alert Flow

```text
Prometheus
   ↓
Alertmanager
   ↓
Email
```

---

# 11. Gmail SMTP Configuration

## Important

Use:

* Google App Password
  NOT:
* normal Gmail password

---

## SMTP Settings

```yaml
smtp_smarthost: 'smtp.gmail.com:587'
```

---

## Requirement

Enable:

```text
2-Step Verification
```

---

## App Password URL

[https://myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)

---

# 12. Alert Rules

## High CPU Alert

```yaml
- alert: HighCPUUsage

  expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 40

  for: 30s

  labels:
    severity: critical

  annotations:
    summary: "High CPU Usage"
```

---

## Server Down Alert

```yaml
- alert: InstanceDown

  expr: up == 0

  for: 1m

  labels:
    severity: critical
```

---

# 13. Test Alerts

## CPU Stress Test

```bash
stress --cpu 4 --timeout 180
```

---

## Stop Node Exporter

```bash
sudo systemctl stop node_exporter
```

---

## Start Node Exporter

```bash
sudo systemctl start node_exporter
```

---

# 14. Important Linux Commands

## Service Status

```bash
systemctl status prometheus
systemctl status grafana-server
systemctl status alertmanager
systemctl status node_exporter
systemctl status loki
systemctl status promtail
```

---

## Follow Logs

```bash
journalctl -u prometheus -f
journalctl -u alertmanager -f
journalctl -u loki -f
journalctl -u promtail -f
```

---

## Listening Ports

```bash
ss -ntlp
```

---

# 15. Common Troubleshooting

## Prometheus Rules Not Showing

Check:

```yaml
rule_files:
  - "alert_rules.yml"
```

---

## YAML Errors

Use:

```bash
promtool check config
```

---

## Loki Not Reachable

Check:

* port 3100
* security group
* loki service
* ss -ntlp

---

## Promtail Permission Errors

Run Promtail as root:

```ini
User=root
Group=root
```

---

## Gmail SMTP Error

Error:

```text
535 5.7.8 Username and Password not accepted
```

Fix:

* use App Password
* enable 2FA
* remove spaces

---

# 16. Important Interview Questions

## Difference Between Metrics and Logs

### Metrics

* numeric
* lightweight
* dashboards
* alerting

Example:

* CPU
* RAM

---

### Logs

* text data
* troubleshooting
* debugging

Example:

* nginx logs
* auth logs

---

# 17. Pull vs Push Model

## Pull Model

```text
Prometheus --> Node Exporter
```

Prometheus pulls metrics.

---

## Push Model

```text
Promtail --> Loki
```

Promtail pushes logs.

---

# 18. Real Production Architecture

```text
Node Exporter --> Prometheus --> Grafana

Promtail --> Loki --> Grafana

Prometheus --> Alertmanager --> Email
```

---

# 19. Strong Interview Statement

> Implemented centralized observability using Grafana, Prometheus, Loki, Promtail, Node Exporter, and Alertmanager with infrastructure monitoring, log aggregation, and email-based alerting.

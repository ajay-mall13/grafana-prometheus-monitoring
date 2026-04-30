# 📊 Grafana Monitoring Stack — Docker Setup

> **Complete monitoring solution using Grafana + Prometheus + cAdvisor + Node Exporter via Docker Compose**

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     MONITORING STACK                            │
│                                                                 │
│  🐳 Docker     ──►  ⚙️ cAdvisor    ──►                          │
│                                        📡 Prometheus ──► 📊 Grafana
│  💻 System     ──►  📦 NodeExporter ──►  + Storage             │
└─────────────────────────────────────────────────────────────────┘
```
<img width="1278" height="711" alt="Screenshot 2026-04-30 183437" src="https://github.com/user-attachments/assets/f4a4edde-63f0-4308-abcf-a6e45adabc88" />


| Component        | Role                                      | Port  |
|------------------|-------------------------------------------|-------|
| **Grafana**      | Dashboard & Visualization UI              | 3000  |
| **Prometheus**   | Metrics Collection & Time-Series DB       | 9090  |
| **cAdvisor**     | Docker Container Metrics Scraper          | 8080  |
| **Node Exporter**| Host System Metrics (CPU, RAM, Disk, Net) | 9100  |

---

## 📋 Prerequisites

- [Docker](https://docs.docker.com/get-docker/) `>= 20.10`
- [Docker Compose](https://docs.docker.com/compose/install/) `>= 2.0`
- Minimum **2 GB RAM** and **10 GB disk space**

```bash
# Verify installations
docker --version
docker compose version
```

---

## 🚀 Quick Start

### Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/grafana-monitoring.git
cd grafana-monitoring
```

### Step 2 — Create Project Structure

```bash
mkdir -p grafana-monitoring
cd grafana-monitoring
mkdir -p prometheus grafana/provisioning/datasources grafana/provisioning/dashboards
```

### Step 3 — Create `docker-compose.yml`

```yaml
version: '3.8'

networks:
  monitoring:
    driver: bridge

volumes:
  prometheus_data: {}
  grafana_data: {}

services:

  # ─── Prometheus ─────────────────────────────────────────────
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'
    ports:
      - "9090:9090"
    networks:
      - monitoring

  # ─── Grafana ────────────────────────────────────────────────
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin123
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning/datasources:/etc/grafana/provisioning/datasources
      - ./grafana/provisioning/dashboards:/etc/grafana/provisioning/dashboards
    ports:
      - "3000:3000"
    networks:
      - monitoring
    depends_on:
      - prometheus

  # ─── cAdvisor ───────────────────────────────────────────────
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    restart: unless-stopped
    privileged: true
    devices:
      - /dev/kmsg:/dev/kmsg
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
      - /cgroup:/cgroup:ro
    ports:
      - "8080:8080"
    networks:
      - monitoring

  # ─── Node Exporter ──────────────────────────────────────────
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    ports:
      - "9100:9100"
    networks:
      - monitoring
```

### Step 4 — Create `prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets: []

rule_files: []

scrape_configs:

  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'cadvisor'
    scrape_interval: 5s
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'node-exporter'
    scrape_interval: 5s
    static_configs:
      - targets: ['node-exporter:9100']
```
<img width="1047" height="555" alt="Screenshot 2026-04-30 163651" src="https://github.com/user-attachments/assets/01bfa681-7e6e-4663-b430-a43617f3dc87" />

### Step 5 — Create Grafana Datasource Provisioning

Create `grafana/provisioning/datasources/datasource.yml`:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true
```
<img width="449" height="458" alt="Screenshot 2026-04-30 170030" src="https://github.com/user-attachments/assets/f01be03e-a7f6-4d5d-9e1a-e4adfb260f28" />

### Step 6 — Start the Stack

```bash
# Start all services in detached mode
docker compose up -d

# Verify all containers are running
docker compose ps
```
<img width="1123" height="279" alt="Screenshot 2026-04-30 165936" src="https://github.com/user-attachments/assets/0598060d-7170-4e17-adc2-a099d88634dd" />

Expected output:
```
NAME            IMAGE                          STATUS
prometheus      prom/prometheus:latest         Up
grafana         grafana/grafana:latest         Up
cadvisor        gcr.io/cadvisor/cadvisor       Up
node-exporter   prom/node-exporter:latest      Up
```

---

## 🌐 Accessing the Services

| Service       | URL                          | Credentials          |
|---------------|------------------------------|----------------------|
| Grafana       | http://localhost:3000        | admin / admin123     |
| Prometheus    | http://localhost:9090        | —                    |
| cAdvisor      | http://localhost:8080        | —                    |
| Node Exporter | http://localhost:9100/metrics| —                    |

---

## 📊 Setting Up Grafana Dashboards

### Option A — Import Pre-built Dashboards

1. Login to Grafana → `http://localhost:3000`
2. Go to **Dashboards → Import**
3. Use these popular Dashboard IDs:

| Dashboard                        | ID     |
|----------------------------------|--------|
| Node Exporter Full               | `1860` |
| Docker & System Monitoring       | `893`  |
| cAdvisor Exporter                | `14282`|
| Prometheus 2.0 Stats             | `3662` |

4. Select **Prometheus** as the data source → Click **Import**

### Option B — Verify Data Flow in Prometheus

```
http://localhost:9090/targets
```
All targets should show **State: UP** ✅

---
<img width="1558" height="741" alt="Screenshot 2026-04-30 171943" src="https://github.com/user-attachments/assets/7b0e0f49-ee72-4a25-bb2c-42333362ec89" />

## 📁 Final Project Structure

```
grafana-monitoring/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   └── provisioning/
│       ├── datasources/
│       │   └── datasource.yml
│       └── dashboards/
└── README.md
```

---

## 🔧 Useful Commands

```bash
# View logs of all services
docker compose logs -f

# View logs of a specific service
docker compose logs -f grafana
docker compose logs -f prometheus

# Restart a specific service
docker compose restart grafana

# Stop the stack (data is preserved)
docker compose stop

# Stop and remove containers (data is preserved in volumes)
docker compose down

# ⚠️  Stop and delete ALL data including volumes
docker compose down -v

# Reload Prometheus config without restart
curl -X POST http://localhost:9090/-/reload

# Check Prometheus metrics endpoint
curl http://localhost:9100/metrics

# Check container resource usage
docker stats
```

---

## 🔐 Security Best Practices

> **Change default credentials before exposing to any network!**

```yaml
# In docker-compose.yml, update these environment variables:
environment:
  - GF_SECURITY_ADMIN_USER=your_secure_username
  - GF_SECURITY_ADMIN_PASSWORD=your_strong_password_here
```

- Use a **reverse proxy** (Nginx/Traefik) with **SSL/TLS** for production
- Restrict Prometheus and cAdvisor ports — expose only Grafana publicly
- Enable Grafana **SMTP** for alert notifications

---

## 🐛 Troubleshooting

| Problem                          | Solution                                                  |
|----------------------------------|-----------------------------------------------------------|
| Container not starting           | `docker compose logs <service-name>`                      |
| Prometheus targets DOWN          | Check network name matches in compose file                |
| Grafana shows "No data"          | Verify datasource URL: `http://prometheus:9090`           |
| cAdvisor permission denied       | Run with `privileged: true` in compose                    |
| Port already in use              | Change port mapping e.g. `"3001:3000"`                    |
| Metrics not updating             | Check `scrape_interval` in `prometheus.yml`               |

---

## 📜 License

MIT License — Feel free to use and modify.

---

> 🔗 **Next**: For AWS EC2 deployment, see [README-EC2.md](./README-EC2.md)

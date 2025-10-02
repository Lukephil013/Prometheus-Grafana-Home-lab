# Monitoring Stack – Prometheus + Grafana + Node Exporter

A home lab project demonstrating system monitoring with **Prometheus** (metrics database), **Node Exporter** (host metrics), and **Grafana** (dashboards & alerting). Metrics such as CPU, memory, disk, and network usage are collected, stored, visualized, and can trigger alerts.

---

## Monitoring Stack (Ubuntu Server)
- **OS:** Ubuntu Server 22.04 LTS  
- **Metrics Collector:** Node Exporter  
- **Database & Scraper:** Prometheus  
- **Visualization:** Grafana Dashboards  
- **Alerts:** Prometheus & Grafana alert rules  

---

## Screenshots  

### Prometheus  
- **Prometheus Running (systemd service status)**  
  ![Prometheus Running](./screenshots/prometheus-running.png)  

- **Prometheus Dashboard – Targets**  
  ![Prometheus Dashboard](./screenshots/prometheus-dashboard.png)  

- **Prometheus Alert (High CPU Usage test)**  
  ![Prometheus Alert](./screenshots/testing-alert.png)  

---

### Node Exporter  
- **Node Exporter Running (systemd service status)**  
  ![Node Exporter Running](./screenshots/node_exporter-running.png)  

---

### Grafana  
- **Grafana – Prometheus Integration (Data Source config)**  
  ![Grafana Prometheus Integration](./screenshots/grafana-prometheus-integration.png)  

- **Grafana – Node Exporter Dashboard (ID 1860)**  
  ![Grafana Node Exporter Dashboard](./screenshots/Grafana-node_exporter-dashboard.png)  

- **Grafana Alert (CPU threshold test)**  
  ![Grafana Alert](./screenshots/testing-alert-grafana.png)  

---

## Features Demonstrated
- Installation and configuration of Prometheus on Ubuntu  
- Deployment of Node Exporter to expose system metrics  
- Integration of Prometheus with Grafana  
- Import of Node Exporter dashboard (ID **1860**) for visualization  
- Verification of Prometheus scraping targets (`localhost:9090`, `localhost:9100`)  
- Creation of a **Prometheus alert rule** for high CPU usage  
- Setup of a **Grafana alert rule** to demonstrate alerting at the visualization layer  

---

## How to Reproduce
1. Install Ubuntu Server in VirtualBox with 2 vCPU and 4GB+ RAM.  
2. Install and configure **Prometheus** (`/etc/prometheus/prometheus.yml`).  
3. Install **Node Exporter** on the same VM (default port `9100`).  
4. Install **Grafana** and add Prometheus as a data source (`http://localhost:9090`).  
5. Import Grafana dashboard ID **1860** (Node Exporter Full).  
6. Verify targets are **UP** in Prometheus (`http://localhost:9090/targets`).  
7. Confirm Grafana dashboards display CPU, memory, disk, and network metrics.  
8. (Optional) Create and test a Prometheus alert rule (e.g., CPU > 90%).  
9. (Optional) Create a Grafana alert rule to demonstrate visualization-layer alerting.  

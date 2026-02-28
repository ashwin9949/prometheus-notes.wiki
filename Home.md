Welcome to the prometheus-notes wiki!

Prometheus Monitoring – Architecture & Hands-On Lab








🚀 Overview

This repository contains structured notes and a hands-on lab for understanding Prometheus architecture, monitoring concepts, and practical setup.

Prometheus is an open-source monitoring and alerting toolkit designed for cloud-native environments and widely used with Kubernetes.

📌 What You’ll Learn

Prometheus Architecture

Time-Series Data Model

Exporters & Targets

PromQL Queries

Alerting Workflow

Prometheus + Grafana

Hands-on Local Setup using Docker

🏗️ Prometheus Architecture
                    +------------------+
                    |   Alertmanager   |
                    +---------+--------+
                              ^
                              |
+-------------+       +-------+--------+       +----------------+
|  Exporters  | ----> |  Prometheus    | ----> |   Grafana      |
| (Node/App)  |       |    Server      |       |  Dashboards    |
+-------------+       +----------------+       +----------------+
        ^
        |
     Targets
🔄 How It Works

Applications expose metrics at /metrics

Prometheus scrapes targets at defined intervals

Metrics are stored in a time-series database (TSDB)

PromQL is used for querying

Alerts are sent via Alertmanager

Grafana visualizes metrics

🧠 Core Concepts
🔹 What is Prometheus?

Prometheus is:

A pull-based monitoring system

Time-series database optimized

Cloud-native friendly

PromQL-powered querying system

🔹 Key Components
1️⃣ Prometheus Server

Scrapes metrics

Stores time-series data

Evaluates alert rules

2️⃣ Exporters

Expose system/app metrics
Example: Node Exporter

3️⃣ Targets

Endpoints that expose /metrics

4️⃣ Alertmanager

Handles alert routing and notifications

📊 Sample Prometheus Configuration
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]
📈 Basic PromQL Queries
up
rate(http_requests_total[5m])
node_cpu_seconds_total
🧪 Hands-On Lab: Run Prometheus Locally with Docker
🐳 Step 1: Install Docker

Download and install Docker from:
👉 https://www.docker.com/

Verify installation:

docker --version
🐳 Step 2: Run Prometheus Container
docker run -d \
  -p 9090:9090 \
  --name prometheus \
  prom/prometheus

Access UI:

http://localhost:9090
🐳 Step 3: Run Node Exporter
docker run -d \
  -p 9100:9100 \
  --name node_exporter \
  prom/node-exporter
🐳 Step 4: Configure Prometheus

Create prometheus.yml:

scrape_configs:
  - job_name: "node"
    static_configs:
      - targets: ["host.docker.internal:9100"]

Restart container with mounted config:

docker run -d \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
📊 Step 5: Connect Grafana

Run Grafana:

docker run -d \
  -p 3000:3000 \
  --name grafana \
  grafana/grafana

Access:

http://localhost:3000

Default login:

admin / admin

Add Prometheus as data source:

http://host.docker.internal:9090
🎯 Real-World Use Cases

Kubernetes Cluster Monitoring

Application Latency Tracking

Infrastructure Monitoring

SLA Alerting

Auto-scaling Metrics

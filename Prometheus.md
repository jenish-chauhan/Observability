# Prometheus – Complete DevOps Guide (Monitoring & Observability)

## What is Prometheus?

**Prometheus** is an **open-source monitoring and alerting tool** designed for:

- Cloud-native applications
- Microservices
- Kubernetes environments

It mainly works with **metrics** and is a core part of **observability**.

> In short:  
> **Prometheus collects, stores, and queries time-series metrics.**

---

## Why Prometheus is Important in DevOps

Modern DevOps systems are:

- Distributed
- Dynamic
- Auto-scaling
- Containerized

Prometheus is built specifically for:

- Kubernetes
- Containers
- Cloud-native workloads

That is why Prometheus is **industry standard** and heavily used in India.

---

## What Problem Does Prometheus Solve?

Traditional monitoring tools:

- Depend on static servers
- Push-based monitoring
- Hard to scale

Prometheus solves:

- Dynamic service discovery
- Pull-based metrics collection
- Label-based filtering
- Easy Kubernetes integration

---

## Core Concepts of Prometheus

### 1. Metrics (Time-Series Data)

Prometheus stores data as:

Example:

This means:

- Metric name: `http_requests_total`
- Labels: method=GET, status=200
- Value: 1200 requests

---

### 2. Pull-Based Model (Very Important)

Prometheus **pulls metrics** from targets at regular intervals.

Benefits:

- Better control
- Easy failure detection
- No dependency on application pushing data

---

### 3. Targets & Scraping

A **target** is anything Prometheus monitors:

- Application
- Node
- Container
- Kubernetes component

Prometheus **scrapes** targets using HTTP.

Example:

---

### 4. Exporters

Most systems do not expose metrics by default.

**Exporters** convert system data into Prometheus metrics.

Common exporters:

- Node Exporter → CPU, memory, disk
- Kube-State-Metrics → Kubernetes objects
- Blackbox Exporter → Endpoint checks

---

## Prometheus Architecture

### Main Components:

1. **Prometheus Server**
   - Scrapes metrics
   - Stores time-series data
   - Executes queries

2. **Exporters**
   - Expose metrics from systems

3. **TSDB (Time Series Database)**
   - Stores metrics locally
   - Uses labels for indexing

4. **Alertmanager**
   - Handles alerts
   - Sends notifications (Slack, Email, PagerDuty)

5. **Grafana (Optional but common)**
   - Visualization and dashboards

---

## PromQL (Prometheus Query Language)

PromQL is used to query metrics.

Examples:

Used for:

- Dashboards
- Alerts
- Troubleshooting

---

## Prometheus in Kubernetes (Very Important)

Prometheus automatically discovers:

- Pods
- Services
- Nodes
- Endpoints

Using:

- Kubernetes API
- Labels & annotations

### Typical Kubernetes Metrics:

- Pod CPU / memory
- Node health
- Pod restarts
- Deployment replicas
- HPA metrics

---

## Prometheus & HPA (Real DevOps Use Case)

HPA uses metrics to scale pods.

Flow:

Application Load ↑
→ Metrics ↑
→ Prometheus collects
→ HPA reads metrics
→ Pods scale automatically

This is why Prometheus is critical in Kubernetes environments.

---

## Alerting with Prometheus

Prometheus uses **Alertmanager**.

Alert flow:

Example alert:

---

## Prometheus Strengths

- Kubernetes native
- Label-based metrics
- Pull-based model
- Open-source
- Strong community support
- Industry standard

---

## Prometheus Limitations

- Long-term storage is limited
- No built-in UI for advanced visualization
- Mainly metrics-focused (logs & traces need other tools)

---

## Prometheus vs Traditional Monitoring

| Feature            | Prometheus |
| ------------------ | ---------- |
| Data Type          | Metrics    |
| Model              | Pull-based |
| Cloud Native       | Yes        |
| Kubernetes Support | Excellent  |
| Cost               | Free       |
| Scalability        | High       |

---

## Interview One-Liners (Important)

- **Prometheus is a metrics-based monitoring tool designed for cloud-native and Kubernetes environments.**
- **Prometheus uses a pull-based model to scrape metrics from targets.**
- **Prometheus stores data as time-series metrics with labels.**

---

## When to Use Prometheus

- Kubernetes monitoring
- Microservices
- Auto-scaling (HPA)
- Infrastructure monitoring
- DevOps & SRE workflows

---

## Key Takeaways (Quick Revision)

- Prometheus = Metrics monitoring
- Pull-based architecture
- Uses exporters
- Strong Kubernetes integration
- Uses PromQL for queries
- Works best with Grafana

---

## Learning Recommendation (For Freshers)

1. Learn Prometheus basics
2. Install Prometheus on Kubernetes
3. Use Node Exporter
4. Connect Prometheus to Grafana
5. Create alerts
6. Use metrics for HPA

---

**End of Prometheus Notes**

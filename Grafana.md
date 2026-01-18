# Grafana – Complete DevOps Visualization Guide

## What is Grafana?

**Grafana** is an **open-source visualization and analytics tool** used to:

- Visualize metrics
- Create dashboards
- Monitor system health
- Analyze trends and performance

> In simple words:  
> **Prometheus collects metrics, Grafana shows them in beautiful dashboards.**

Grafana is a **core part of observability**, but it does **not collect data itself**.

---

## Why Grafana is Important in DevOps

Prometheus data is:

- Raw
- Numerical
- Hard to read directly

Grafana converts this data into:

- Graphs
- Charts
- Heatmaps
- Tables
- Alerts

This makes it easy for:

- DevOps engineers
- SRE teams
- Developers
- Managers

---

## Grafana’s Role in Observability

Grafana helps you:

- Understand system behavior visually
- Detect anomalies
- Debug performance issues
- Track SLIs & SLOs
- Monitor production in real time

Grafana mainly works with:

- Metrics (Prometheus)
- Logs (Loki)
- Traces (Tempo, Jaeger)

---

## Grafana Architecture (Simple View)

Grafana acts as a **single pane of glass**.

---

## Grafana Data Sources

Grafana supports multiple data sources:

- Prometheus (most common)
- Loki (logs)
- Elasticsearch
- InfluxDB
- CloudWatch
- Azure Monitor

In Kubernetes, **Prometheus + Grafana** is the standard combo.

---

## Dashboards in Grafana

A **dashboard** is a collection of panels.

### Panels can show:

- CPU usage
- Memory usage
- Disk I/O
- Network traffic
- Pod restarts
- Request latency
- Error rate

Dashboards can be:

- Imported (community dashboards)
- Custom-built

---

## Grafana Panels Explained

Common panel types:

- Time-series graph
- Bar chart
- Gauge
- Table
- Heatmap

Each panel:

- Uses a query (PromQL)
- Has visualization settings
- Can be filtered using variables

---

## Grafana Variables (Very Important)

Variables make dashboards **dynamic**.

Example variables:

- Namespace
- Pod name
- Node name
- Environment (dev, prod)

Benefits:

- One dashboard for many services
- Easy filtering
- Cleaner UI

---

## Grafana with Prometheus (Real DevOps Flow)

Example:

- Prometheus metric: `container_cpu_usage_seconds_total`
- Grafana graph shows CPU usage per pod

---

## Grafana Alerts

Grafana can create alerts based on metrics.

Example alert:

- CPU usage > 80% for 5 minutes
- Pod restart count increasing
- Request latency above threshold

Alert notifications:

- Slack
- Email
- PagerDuty
- Webhooks

Note:

- Prometheus Alertmanager is preferred for complex alerting
- Grafana alerts are simpler and UI-driven

---

## Grafana in Kubernetes (Very Important)

Grafana is commonly used to monitor:

- Cluster health
- Nodes
- Pods
- Deployments
- HPA behavior
- Resource utilization

Common Kubernetes dashboards:

- Node exporter dashboard
- Kubernetes cluster overview
- Pod-level metrics
- Namespace-level metrics

---

## Grafana vs Prometheus (Clear Difference)

| Feature        | Grafana       | Prometheus         |
| -------------- | ------------- | ------------------ |
| Role           | Visualization | Metrics collection |
| Data storage   | No            | Yes (TSDB)         |
| Query language | Uses PromQL   | Uses PromQL        |
| Alerts         | Yes (basic)   | Yes (advanced)     |
| Kubernetes     | Yes           | Yes                |

**Important:**  
Grafana depends on Prometheus for metrics.

---

## Grafana Strengths

- Excellent visualization
- Easy dashboards
- Multiple data sources
- Strong community dashboards
- Production-ready UI

---

## Grafana Limitations

- Cannot collect metrics
- Depends on external data sources
- Alerting is less powerful than Alertmanager

---

## Interview One-Liners (Very Important)

- **Grafana is a visualization tool used to create dashboards from Prometheus metrics.**
- **Grafana does not store metrics; it only visualizes data.**
- **Prometheus + Grafana is a common observability stack in Kubernetes.**

---

## Real-World DevOps Use Case

### Scenario:

- Pods are restarting
- CPU looks fine
- Users report slowness

### Using Grafana:

- Dashboard shows latency spike
- Error rate graph increases
- Pod restart panel identifies problematic pod

Result:

- Faster root cause analysis
- Less downtime

---

## Key Takeaways (Quick Revision)

- Grafana = visualization layer
- Prometheus = metrics backend
- Dashboards = panels + queries
- Variables make dashboards dynamic
- Essential for Kubernetes observability

---

## Learning Recommendation (For Freshers)

1. Connect Grafana with Prometheus
2. Import Kubernetes dashboards
3. Learn PromQL basics
4. Create custom dashboards
5. Configure alerts

---

**End of Grafana Notes**

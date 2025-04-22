# Monitoring

This document explains the monitoring setup in the Kubernetes cluster.

## Overview

The cluster includes several components for monitoring system health, performance metrics, and application status:

- **Node Exporter**: Collects system-level metrics from each node
- **Grafana**: Visualizes metrics with customizable dashboards
- **Kubernetes Dashboard**: Web UI for cluster management

## Node Exporter

Node Exporter collects hardware and OS metrics such as CPU usage, memory, disk I/O, and network statistics.

### Deployment

The Node Exporter is deployed as a DaemonSet to ensure it runs on every node:

```
manifests/node-exporter/
```

### Metrics

Node Exporter exposes metrics at `/metrics` endpoint on port 9100, including:
- CPU usage statistics
- Memory usage
- Disk I/O and usage
- Network statistics
- Many other system metrics

For more details, see the [Node Exporter documentation](https://github.com/prometheus/node_exporter).

## Grafana

Grafana provides visualization dashboards for metrics.

### Deployment

Grafana is deployed via the Grafana Operator:

```
manifests/grafana-operator/
```

### Dashboards

Standard dashboards are included for:
- Node statistics
- Kubernetes pod resources
- Longhorn storage metrics
- Custom application metrics

### Access

Access Grafana through its Ingress route, typically at:
```
https://grafana.k8s.home.example.com
```

For more information, see the [Grafana documentation](https://grafana.com/docs/).

## Kubernetes Dashboard

The Kubernetes Dashboard provides a web UI for managing the cluster.

### Deployment

The dashboard is deployed from:

```
manifests/kubernetes-dashboard/
```

### Authentication

The dashboard requires authentication with a bearer token. Create a token with:

```shell
kubectl apply -f manifests/kubernetes-dashboard/account.yaml
kubectl -n kubernetes-dashboard describe secret $(kubectl -n kubernetes-dashboard get secret | grep admin-user | awk '{print $1}')
```

### Access

Access the dashboard at its Ingress route, typically:
```
https://kubernetes.k8s.home.example.com
```

For more details, see the [Kubernetes Dashboard documentation](https://github.com/kubernetes/dashboard).

## Setting Up Alerts

While not included by default, you can configure alerts:

1. Deploy Prometheus Alertmanager
2. Define alert rules
3. Configure notification channels (email, Slack, etc.)

## Viewing Logs

For centralized logging, consider adding:
- Elasticsearch
- Fluentd/Fluent Bit
- Kibana

## Performance Monitoring

To monitor application performance:
1. Deploy Prometheus ServiceMonitors for your applications
2. Import or create application-specific Grafana dashboards
3. Set up resource usage alerts

## Documentation Links

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [Kubernetes Dashboard Documentation](https://github.com/kubernetes/dashboard)
- [Monitoring Kubernetes](https://kubernetes.io/docs/tasks/debug-application-cluster/resource-usage-monitoring/)

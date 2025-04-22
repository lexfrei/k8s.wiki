# Applications

This document provides an overview of the applications deployed in this Kubernetes cluster.

## Application Categories

The applications in this cluster are organized into several categories:

### Infrastructure Components
- **Traefik**: Ingress controller
- **MetalLB**: Load balancer
- **Cert-Manager**: Certificate management
- **CoreDNS**: DNS service
- **Longhorn**: Distributed storage

### Monitoring and Management
- **Kubernetes Dashboard**: Cluster management UI
- **Node Exporter**: System metrics collection
- **Grafana**: Metrics visualization
- **System Upgrade Controller**: K3s upgrades

### Smart Home
- **Home Assistant**: Home automation platform
- **Mainsail**: 3D printer control interface

### Media and Entertainment
- **PaperMC**: Minecraft server
- **Transmission**: BitTorrent client

### Custom Applications
- **Estimator**: Custom application
- **Job Countdown**: Custom application
- **NST**: Custom application

## Application Details

### Home Assistant

Home Assistant is an open-source home automation platform:

```
manifests/homeassistant/
```

- **Purpose**: Control and automate smart home devices
- **Access**: Via Ingress (https://homeassistant.k8s.home.example.com)
- **Storage**: Persistent volume for configuration
- **Documentation**: [Home Assistant Documentation](https://www.home-assistant.io/docs/)

### PaperMC

PaperMC is a high-performance Minecraft server:

```
manifests/papermc/
```

- **Purpose**: Minecraft gaming server
- **Access**: Via dedicated IP from mc-pool
- **Storage**: Persistent volume for world data
- **Documentation**: [PaperMC Documentation](https://docs.papermc.io/)

### Transmission

Transmission is a BitTorrent client:

```
manifests/transmission/
```

- **Purpose**: Download and share files via BitTorrent
- **Access**: Via dedicated IP from transmission-pool
- **Storage**: Persistent volume for downloads
- **Documentation**: [Transmission Documentation](https://transmissionbt.com/help/)

### Mainsail

Mainsail is a web interface for 3D printer control:

```
manifests/mainsail/
```

- **Purpose**: Monitor and control 3D printers running Klipper
- **Access**: Via Ingress (https://mainsail.k8s.home.example.com)
- **Documentation**: [Mainsail Documentation](https://docs.mainsail.xyz/)

## Deploying New Applications

To deploy a new application:

1. Create manifest files in a new directory under `manifests/`
2. Create an ArgoCD application definition in the appropriate directory under `argocd/`
3. Commit and push changes
4. ArgoCD will automatically deploy the application

Example ArgoCD application definition:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: newapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/lexfrei/k8s.git
    targetRevision: HEAD
    path: manifests/newapp
  destination:
    server: https://kubernetes.default.svc
    namespace: newapp
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## Application Best Practices

When deploying applications:

1. **Resource Limits**: Always define CPU and memory limits
2. **Health Checks**: Include liveness and readiness probes
3. **Persistent Storage**: Use PVCs for data that should survive pod restarts
4. **Network Policies**: Define network policies to restrict traffic
5. **Configuration**: Use ConfigMaps and Secrets for configuration

## Documentation Links

Each application typically has its own documentation. For general guidance:

- [Kubernetes Workloads](https://kubernetes.io/docs/concepts/workloads/)
- [ArgoCD Application Configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/application.yaml)

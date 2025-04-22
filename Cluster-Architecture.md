# Cluster Architecture

This document outlines the architecture of the Kubernetes cluster deployed in this project.

## Overview

This is a Kubernetes cluster designed to run on ARM64 systems like Raspberry Pi or any other compatible hardware. It uses K3s as the Kubernetes distribution, which is lightweight and well-suited for edge and IoT environments.

## Hardware Requirements

The cluster can be run on various hardware configurations:

- **Minimum**: Single Raspberry Pi 4 (4GB+ RAM) or equivalent ARM64 device
- **Recommended**: 3+ nodes (1 master, 2+ workers) with 4GB+ RAM each
- **Storage**: SD cards or SSDs for OS (SSDs recommended for production)
- **Network**: Wired Ethernet connections (required for MetalLB functionality)

## Node Types

The cluster supports two types of nodes:

1. **Master Nodes**:
   - Run control plane components
   - Can be configured for high availability with multiple masters
   - Handle API server, etcd, scheduler, and controller functions

2. **Worker Nodes**:
   - Run application workloads
   - Can be heterogeneous in terms of compute resources
   - Can be scaled horizontally by adding more nodes

## Core Components

The cluster includes the following core components:

### Base Kubernetes (K3s)

K3s is installed with specific configurations to disable built-in components that will be replaced with custom solutions:

```
--disable traefik,local-storage,servicelb,metrics-server,coredns
--cluster-domain k8s.home.example.com
--disable-network-policy
--flannel-backend=none
```

### Networking

- **Calico (via Tigera Operator)**: Provides pod networking with VXLAN encapsulation
- **CoreDNS**: Handles internal DNS resolution
- **MetalLB**: Provides load balancing for bare metal environments
- **Traefik**: Serves as the ingress controller

### Storage

- **Longhorn**: Provides distributed block storage across the cluster

### GitOps

- **ArgoCD**: Manages application deployment using the GitOps workflow

### Monitoring

- **Node Exporter**: Collects system metrics
- **Grafana**: Provides dashboards for visualization

## Logical Architecture Diagram

```
                                    ┌───────────────┐
                                    │  External     │
                                    │  Network      │
                                    └───────┬───────┘
                                            │
                          ┌─────────────────▼─────────────────┐
                          │  Router + Port Forwarding         │
                          └─────────────────┬─────────────────┘
                                            │
                          ┌─────────────────▼─────────────────┐
                          │  MetalLB External IPs              │
                          └─────────────────┬─────────────────┘
                                            │
                          ┌─────────────────▼─────────────────┐
                          │  Traefik Ingress Controller       │
                          └───────┬───────────────────┬───────┘
                                  │                   │
          ┌─────────────────────┬─┘                   └─┬─────────────────────┐
          │                     │                       │                     │
┌─────────▼────────┐   ┌───────▼───────┐     ┌─────────▼────────┐   ┌────────▼─────────┐
│ Core Services    │   │ Applications  │     │ Monitoring       │   │ System Components │
│ - ArgoCD         │   │ - HomeAssistant│     │ - Node Exporter  │   │ - CoreDNS        │
│ - Kubernetes     │   │ - Transmission │     │ - Grafana        │   │ - Calico         │
│   Dashboard      │   │ - PaperMC     │     └──────────────────┘   │ - System Upgrade │
└──────────────────┘   └───────────────┘                            └──────────────────┘
                                │
                                │
                     ┌──────────▼──────────┐
                     │ Longhorn Storage    │
                     └─────────────────────┘
```

## Namespaces

The cluster organizes resources into several namespaces:

- **kube-system**: Core Kubernetes components
- **argocd**: ArgoCD GitOps controller
- **tigera-operator**: Calico networking components
- **longhorn-system**: Longhorn storage components
- **metallb-system**: MetalLB load balancer components
- **monitoring**: Monitoring tools
- **default**: Default namespace for applications without explicit namespace
- Various application-specific namespaces

## High Availability Considerations

For a high-availability setup:

1. **Multiple Master Nodes**: Deploy 3+ master nodes
2. **Etcd Cluster**: K3s will automatically configure etcd for HA
3. **Load Distribution**: Ensure even distribution of pods across worker nodes
4. **Storage Redundancy**: Configure Longhorn with appropriate replica count

## Further Reading

- [K3s Documentation](https://docs.k3s.io/)
- [Network Configuration](Network-Configuration)
- [Storage Configuration](Storage-Configuration)
- [ArgoCD Configuration](ArgoCD-Configuration)

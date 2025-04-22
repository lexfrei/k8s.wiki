# K3s Configuration

This document explains the K3s setup used in this cluster and why certain built-in components were disabled in favor of custom deployments.

## What is K3s?

K3s is a lightweight Kubernetes distribution designed for edge computing, IoT, and resource-constrained environments. It packages Kubernetes with several integrated components.

For more information, visit the [K3s documentation](https://docs.k3s.io/).

## Installation Command Explained

The K3s installation command includes several flags to disable built-in components:

```shell
curl -sfL https://get.k3s.io | INSTALL_K3S_CHANNEL=latest INSTALL_K3S_EXEC="--disable traefik,local-storage,servicelb,metrics-server,coredns --cluster-domain k8s.home.example.com --disable-network-policy --flannel-backend=none --cluster-init" sh -
```

Let's break down why each component is disabled:

### Disabled Components

1. **Traefik**
   - **Why disabled**: To use a custom Traefik deployment with customized configuration
   - **Replacement**: Custom Traefik deployment in `manifests/traefik/`
   - **Benefits**: Better control over Traefik version, configuration, and integration with cert-manager

2. **local-storage**
   - **Why disabled**: Limited functionality compared to alternatives
   - **Replacement**: Longhorn for distributed storage and NFS CSI Driver for external storage
   - **Benefits**: High availability, snapshots, backups, and a management UI

3. **servicelb (Klipper Load Balancer)**
   - **Why disabled**: Limited functionality compared to alternatives
   - **Replacement**: MetalLB for bare metal load balancing
   - **Benefits**: More control over IP allocation, BGP support, and broader community adoption

4. **metrics-server**
   - **Why disabled**: To use a custom metrics deployment integrated with monitoring stack
   - **Replacement**: Custom metrics-server with Prometheus integration
   - **Benefits**: Better integration with the monitoring stack

5. **coredns**
   - **Why disabled**: To use a custom CoreDNS deployment with customized configuration
   - **Replacement**: Helm-deployed CoreDNS with custom configuration
   - **Benefits**: Control over DNS configuration, integration with external DNS systems

6. **Network Policy**
   - **Why disabled**: `--disable-network-policy` to use Calico network policies instead
   - **Replacement**: Calico network policies via Tigera Operator
   - **Benefits**: More advanced network policy features and integration with Calico CNI

7. **Flannel CNI**
   - **Why disabled**: `--flannel-backend=none` to use Calico instead
   - **Replacement**: Calico via Tigera Operator
   - **Benefits**: Advanced networking features, network policies, and better performance

### Additional Flags

- **--cluster-domain k8s.home.example.com**: Sets a custom domain for cluster services
- **--cluster-init**: Initializes the cluster for high availability (required for multi-master setups)

## Benefits of Custom Components

Using custom deployments for these components provides several advantages:

1. **Version Control**: Control over component versions
2. **Configuration**: More granular configuration options
3. **GitOps Ready**: All components defined in Git and managed via ArgoCD
4. **Feature Access**: Access to advanced features not available in default K3s components
5. **Learning**: Better understanding of Kubernetes internals

## Master vs Worker Setup

Different installation parameters are used for different node types:

- **First Master**: Uses `--cluster-init` to initialize the cluster
- **Additional Masters**: Connect to the first master with `--server https://master01:6443`
- **Workers**: Use `K3S_URL` and `K3S_TOKEN` to join the cluster

## Documentation Links

- [K3s Documentation](https://docs.k3s.io/)
- [K3s Networking](https://docs.k3s.io/networking)
- [K3s Architecture](https://docs.k3s.io/architecture)

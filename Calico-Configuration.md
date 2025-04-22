# Calico Configuration via Tigera Operator

This Kubernetes cluster uses Project Calico for networking, deployed and managed through the Tigera Operator.

## Overview

Calico is a networking and security solution for containers, virtual machines, and native host-based workloads. It provides a highly scalable networking fabric for Kubernetes clusters and implements the Kubernetes network policy API.

## Installation

Calico is installed via the Tigera Operator using Helm:

```shell
helm repo add projectcalico https://projectcalico.docs.tigera.io/charts
helm repo update
helm install tigera-operator projectcalico/tigera-operator --version v3.29.0 --namespace tigera-operator -f values/tigera-operator.yaml --create-namespace
```

## Configuration

The configuration for the Tigera Operator is defined in `values/tigera-operator.yaml`:

```yaml
installation:
  calicoNetwork:
    ipPools:
      - allowedUses:
          - Workload
          - Tunnel
        blockSize: 26
        cidr: 10.42.0.0/16
        disableBGPExport: false
        encapsulation: VXLAN
        name: default-ipv4-ippool
        natOutgoing: Enabled
        nodeSelector: all()
    containerIPForwarding: "Enabled"
```

Key configuration details:

1. **IP Pool**:
   - CIDR: 10.42.0.0/16 - This is the IP range used for pods
   - Block Size: 26 - Determines how many IPs are allocated to each node
   - Encapsulation: VXLAN - Packets are encapsulated in VXLAN for routing between nodes
   - NAT Outgoing: Enabled - Provides outbound NAT for pods

2. **Container IP Forwarding**: Enabled - Allows pods to route traffic

## Why VXLAN Over BGP

This configuration uses VXLAN encapsulation rather than BGP for several reasons:

1. **Simplicity**: VXLAN is easier to set up in home environments
2. **Compatibility**: Works well with consumer-grade networking equipment
3. **No Router Support Needed**: BGP would require router support for peering

## Integration with K3s

When deploying K3s, several flags are set to disable the default networking components and prepare for Calico:

```shell
--disable-network-policy --flannel-backend=none
```

These settings:
- Disable K3s's built-in network policy controller
- Disable Flannel (K3s's default CNI)

## Verification

To verify Calico is running correctly:

```shell
kubectl get pods -n calico-system
```

All pods should be in the Running state.

## Troubleshooting

Common issues and solutions:

1. **Pod-to-Pod Communication Failures**:
   ```shell
   kubectl exec -it <pod-name> -- ping <other-pod-ip>
   ```
   
2. **MTU Issues**:
   If you encounter packet fragmentation issues, you may need to adjust the MTU in the Calico configuration.

3. **Node Not Ready**:
   Check Calico node status:
   ```shell
   kubectl get pods -n calico-system | grep calico-node
   ```

## Further Reading

- [Calico Documentation](https://docs.tigera.io/calico/latest/about/)
- [Tigera Operator GitHub](https://github.com/tigera/operator)
- [Calico VXLAN Mode](https://docs.tigera.io/calico/latest/networking/vxlan-ipip/)

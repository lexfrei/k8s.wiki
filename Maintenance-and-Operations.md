# Maintenance and Operations

This guide covers day-to-day operations and maintenance tasks for the Kubernetes cluster.

## Cluster Updates

### K3s Updates

The cluster uses system-upgrade-controller to automate K3s updates:

```
manifests/system-upgrade-controller/
```

This controller watches for new K3s releases and automatically upgrades the cluster while maintaining availability. The controller:

1. Cordons a node (marks it unschedulable)
2. Drains workloads
3. Performs the upgrade
4. Uncordons the node
5. Moves to the next node

For more information, see the [system-upgrade-controller documentation](https://github.com/rancher/system-upgrade-controller).

### Application Updates

Application updates are handled through GitOps:

1. Update the manifests in the repository
2. Commit and push changes
3. ArgoCD automatically deploys the updates

For Helm-based installations, update the values in the `values/` directory.

## Monitoring

The cluster includes several monitoring components:

1. **Node Exporter**: Collects system metrics from each node
2. **Grafana**: Visualizes metrics with custom dashboards
3. **Kubernetes Dashboard**: Provides a web UI for cluster management

Access the dashboards through their respective Ingress routes.

## Backup and Restore

### Etcd Backup

K3s automatically takes snapshots of the etcd database. Find them at:

```
/var/lib/rancher/k3s/server/db/snapshots/
```

To manually create a snapshot:

```shell
k3s etcd-snapshot save --name pre-upgrade-snapshot
```

### Application Data

1. **Longhorn Volumes**: Use Longhorn's built-in backup functionality
2. **NFS Volumes**: Back up at the NFS server level
3. **Application-specific**: Some applications have their own backup mechanisms

## Common Operations

### Adding a Node

1. Run the K3s installation command with the appropriate token
2. The node will automatically join the cluster
3. Verify with `kubectl get nodes`

### Removing a Node

1. Drain the node: `kubectl drain <node-name> --ignore-daemonsets`
2. Delete the node: `kubectl delete node <node-name>`
3. On the node itself, run: `k3s-uninstall.sh`

### Accessing Logs

View container logs:

```shell
kubectl logs -n <namespace> <pod-name>
```

For persistent logs, consider setting up a centralized logging system.

## Troubleshooting

### Node Issues

1. Check node status: `kubectl get nodes`
2. View node details: `kubectl describe node <node-name>`
3. Check system logs: `journalctl -u k3s`

### Pod Issues

1. Check pod status: `kubectl get pods -n <namespace>`
2. View pod details: `kubectl describe pod -n <namespace> <pod-name>`
3. Check logs: `kubectl logs -n <namespace> <pod-name>`

### Network Issues

1. Test pod connectivity: `kubectl exec -it <pod-name> -- ping <target>`
2. Check Calico status: `kubectl get pods -n calico-system`
3. Inspect MetalLB: `kubectl get pods -n metallb-system`

### Storage Issues

1. Check PVC status: `kubectl get pvc -A`
2. View PV details: `kubectl describe pv <pv-name>`
3. Inspect Longhorn UI for volume status

## Resource Management

### Monitoring Resource Usage

View node resource usage:

```shell
kubectl top nodes
```

View pod resource usage:

```shell
kubectl top pods -A
```

### Setting Resource Limits

Ensure all deployments have appropriate resource requests and limits:

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "100m"
  limits:
    memory: "128Mi"
    cpu: "200m"
```

## Documentation Links

- [K3s Documentation](https://docs.k3s.io/)
- [Kubernetes Troubleshooting](https://kubernetes.io/docs/tasks/debug-application-cluster/troubleshooting/)
- [Longhorn Operations](https://longhorn.io/docs/latest/snapshots-and-backups/backup-and-restore/)
- [ArgoCD User Guide](https://argo-cd.readthedocs.io/en/stable/user-guide/)

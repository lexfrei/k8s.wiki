# GitOps Workflow

This repository uses the GitOps methodology with ArgoCD to manage deployments to the Kubernetes cluster.

## What is GitOps?

GitOps is a set of practices where the entire system configuration is stored in Git, and automated processes ensure the system state matches the declared configuration. In this repository, ArgoCD serves as the GitOps controller.

## ArgoCD Setup

ArgoCD is installed via Helm:

```shell
helm install argocd argo/argo-cd --namespace argocd -f values/argocd.yaml --create-namespace
kubectl apply -f argocd/meta/meta.yaml
```

The main configuration happens in these directories:
- `values/argocd.yaml` - Helm values for ArgoCD installation
- `argocd/` - Application definitions

## Repository Structure

The ArgoCD applications are organized in the `argocd/` directory by functional area:

```
argocd/
├── default/      # Default applications
├── infra/        # Infrastructure components
├── meta/         # ArgoCD bootstrap configuration
├── monitoring/   # Monitoring applications
├── smarthome/    # Smart home applications
└── workloads/    # General workloads
```

Each application is defined in a YAML file that points to its source manifests in the `manifests/` directory.

## App of Apps Pattern

This setup uses the "App of Apps" pattern where:

1. A root ArgoCD application (`meta/meta.yaml`) is deployed manually
2. This root app automatically deploys other ArgoCD applications
3. These applications then deploy the actual workloads

This pattern enables managing the entire cluster from a single Git repository.

## Deployment Process

1. **Change Detection**: When changes are pushed to the repository, ArgoCD detects them
2. **Diff Generation**: ArgoCD compares the declared state (in Git) with the actual cluster state
3. **Synchronization**: ArgoCD applies the changes to bring the cluster to the desired state
4. **Health Checking**: ArgoCD monitors the health of deployed applications

## Making Changes

To deploy or update applications:

1. Modify the relevant manifests in the `manifests/` directory
2. Commit and push changes to the repository
3. ArgoCD automatically detects and applies the changes

For new applications:
1. Create manifests in the `manifests/` directory
2. Create an ArgoCD application definition in the appropriate `argocd/` subdirectory
3. The application will be automatically deployed

## Manual Controls

While the system is automated, manual controls are available:
- Sync an application immediately: `argocd app sync <app-name>`
- View differences: `argocd app diff <app-name>`
- Pause syncing: `argocd app set <app-name> --sync-policy none`

## Documentation Links

- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [GitOps Principles](https://www.gitops.tech/)
- [App of Apps Pattern](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/)

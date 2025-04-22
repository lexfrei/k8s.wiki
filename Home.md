# Kubernetes Cluster Documentation

Welcome to the documentation wiki for this Kubernetes cluster configuration. This repository serves as both a production GitOps repository and a learning resource for Kubernetes.

## Contents

### Core Infrastructure
1. [Cluster Architecture](Cluster-Architecture)
2. [K3s Configuration](K3s-Configuration) - Why components are disabled and custom-deployed
3. [GitOps Workflow](GitOps-Workflow) - How ArgoCD is used for deployments

### Networking
4. [Network Configuration](Network-Configuration) - Overall networking design
5. [Calico Configuration](Calico-Configuration) - Pod networking with Tigera operator
6. [MetalLB Configuration](MetalLB-Configuration) - Load balancing setup
7. [External Access](External-Access) - Cloudflare and Tor integration

### Storage
8. [Storage Configuration](Storage-Configuration) - Longhorn and NFS storage options

### Workloads
9. [Application Deployment](Application-Deployment) - How applications are structured and deployed
10. [Applications](Applications) - Overview of deployed applications
11. [Monitoring](Monitoring) - Monitoring stack configuration

### Operations
12. [Maintenance and Operations](Maintenance-and-Operations) - Day-to-day cluster management
13. [Security Considerations](Security-Considerations) - Security best practices

## Getting Started

If you're new to this repository:

1. Start with the [README.md](https://github.com/lexfrei/k8s) for installation basics
2. Review the [Cluster Architecture](Cluster-Architecture) for an overview
3. Explore the [GitOps Workflow](GitOps-Workflow) to understand how changes are deployed

## Learning Kubernetes

This repository can be used as a learning resource for Kubernetes concepts:

- **Networking**: See how CNI (Calico), load balancing (MetalLB), and ingress (Traefik) work together
- **Storage**: Learn about persistent storage with Longhorn and NFS
- **GitOps**: Understand declarative configuration with ArgoCD
- **Security**: Explore network policies, RBAC, and other security considerations

## Production Use

While this repository is configured for a specific environment, it can be adapted for your needs:

1. Fork the repository
2. Update references to domains and IP addresses
3. Modify application choices and configurations
4. Follow the installation steps in the README

## External Documentation

Rather than duplicating comprehensive documentation for each component, refer to the original documentation:

- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [K3s Documentation](https://docs.k3s.io/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Calico Documentation](https://docs.tigera.io/calico/latest/)
- [MetalLB Documentation](https://metallb.universe.tf/)
- [Traefik Documentation](https://doc.traefik.io/traefik/)
- [Longhorn Documentation](https://longhorn.io/docs/)

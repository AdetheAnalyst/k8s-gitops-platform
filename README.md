# Kubernetes GitOps Platform

> Production-grade K8s setup with ArgoCD, Helm chart library, HPA/KEDA autoscaling, Istio service mesh, and Prometheus/Grafana observability — all managed via GitOps.

## Architecture

```
GitHub (source of truth)
        │
        ▼
    ArgoCD (sync)
   ┌────┴────┐
   │  Apps   │
   └────┬────┘
        │  Helm Deploys
   ┌────▼──────────────────────┐
   │        Kubernetes         │
   │  ┌─────────┐ ┌─────────┐ │
   │  │  Istio  │ │  KEDA   │ │
   │  │  Mesh   │ │ Scaler  │ │
   │  └────┬────┘ └─────────┘ │
   │  ┌────▼────────────────┐ │
   │  │ Prometheus + Grafana│ │
   │  └─────────────────────┘ │
   └───────────────────────────┘
```

## Tech Stack
| Component | Tool |
|---|---|
| GitOps | ArgoCD 2.10 |
| Packaging | Helm 3 |
| Service Mesh | Istio 1.21 |
| Autoscaling | KEDA 2.13 + HPA |
| Observability | Prometheus + Grafana + Loki |
| Certificates | cert-manager |

## Getting Started
```bash
# Bootstrap ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Apply root app (app-of-apps pattern)
kubectl apply -f argocd/root-app.yaml

# Access ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

## Key Design Decisions
- **App-of-apps pattern**: Single ArgoCD root application manages all child apps declaratively.
- **Helm library chart**: Shared `app-template` chart reduces per-service boilerplate by 80%.
- **Progressive delivery**: Argo Rollouts with canary + analysis templates for zero-downtime deployments.
- **KEDA over HPA**: Event-driven scaling from Kafka consumer lag, SQS queue depth, and Prometheus metrics.

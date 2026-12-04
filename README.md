# Kubernetes Workload Resilience & Autoscaling Demo

Manifests for deploying a resilient `Deployment` with rolling updates, liveness/readiness probes, `ConfigMap`, `Service`, and `HorizontalPodAutoscaler`.

## Deploy & Inspect
```bash
kubectl apply -f configmap.yaml -f deployment.yaml -f service.yaml -f hpa.yaml
kubectl get pods -l app=web-demo -o wide
kubectl describe deployment web-demo
```

## Test Self-Healing
```bash
POD_NAME=$(kubectl get pods -l app=web-demo -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD_NAME"
kubectl get pods -l app=web-demo -w
```

## Interview Talking Points & Troubleshooting
- **Zero-Downtime Rolling Updates**: Setting `maxUnavailable: 0` and `maxSurge: 1` alongside a `readinessProbe` prevents routing traffic to unready pods during rollouts.
- **Resource Guardrails**: Defining both `requests` and `limits` aids scheduler placement and prevents runaway memory usage from triggering node-wide instability.

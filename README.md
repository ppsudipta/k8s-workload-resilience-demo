# Kubernetes Workload Resilience & Autoscaling — Technical Lab

Kubernetes manifests demonstrating workload deployment, controlled rolling updates, health probes, configuration injection, service discovery and Horizontal Pod Autoscaling.

> **Project classification:** Independent hands-on technical lab. It supports a claim of Kubernetes learning and practical experimentation. It does not establish production EKS ownership or Kubernetes operations for an employer.

## Engineering objectives

- Declare an application workload through a Kubernetes Deployment.
- Control rollout availability during updates.
- Separate process liveness from readiness to receive traffic.
- Externalize application configuration through a ConfigMap.
- Expose the workload through a Service.
- Demonstrate Horizontal Pod Autoscaling (HPA).

## Workload design

| Resource | Responsibility |
|---|---|
| Deployment | Maintains the desired number of application pods and defines rolling-update behaviour |
| Readiness probe | Determines when a pod should receive traffic |
| Liveness probe | Detects an unhealthy container process and allows kubelet restart behaviour |
| ConfigMap | Supplies non-secret application configuration |
| Service | Provides a stable in-cluster endpoint for selected pods |
| HorizontalPodAutoscaler | Adjusts desired replica count based on configured metrics |

The Deployment's documented rollout settings use `maxUnavailable: 0` and `maxSurge: 1`, together with readiness checks, to avoid intentionally reducing available replicas during a rollout. Actual availability still depends on capacity, probe correctness, application behaviour and cluster health.

## Deploy and inspect

```bash
kubectl apply -f configmap.yaml -f deployment.yaml -f service.yaml -f hpa.yaml
kubectl get pods -l app=web-demo -o wide
kubectl describe deployment web-demo
kubectl get hpa
kubectl get events --sort-by=.lastTimestamp
```

## Exercise pod replacement

The repository documents a simple self-healing exercise:

```bash
POD_NAME=$(kubectl get pods -l app=web-demo -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD_NAME"
kubectl get pods -l app=web-demo -w
```

Observe the Deployment controller creating a replacement pod and check that the new pod becomes Ready before considering the exercise complete.

## Engineering considerations

### Readiness is not liveness
Readiness controls traffic eligibility; liveness is intended to detect a process that cannot recover without restart. Overly aggressive probes can create restart loops or remove healthy-but-busy pods from service.

### Resource requests and limits
The manifests use resource requests and limits as scheduler and resource guardrails. Requests influence scheduling; limits constrain resource consumption. Values should be selected from measured workload behaviour rather than copied blindly.

### Autoscaling prerequisites
HPA behaviour depends on metrics availability and correctly configured resource requests. Validate that the cluster exposes the metrics API and that the target workload has meaningful resource requests before interpreting scaling behaviour.

### Configuration and secrets
ConfigMaps are for non-sensitive configuration. Credentials and tokens belong in a secret-management workflow; do not commit production secrets into manifests.

## Validation checklist

- Confirm all resources are accepted by the API server.
- Inspect pod events and probe failures with `kubectl describe pod`.
- Observe rollout status with `kubectl rollout status deployment/web-demo`.
- Verify service endpoints and pod readiness.
- Confirm HPA metrics are available before expecting scale decisions.
- Delete a pod and observe controller reconciliation.

## Current scope and next engineering increments

This repository demonstrates baseline workload resilience primitives. Possible future extensions—not represented as completed features—include PodDisruptionBudgets, NetworkPolicies, non-root security contexts, image pinning and scanning, Helm packaging, GitOps deployment, resource-pressure tests and restore/recovery exercises.

## Repository

https://github.com/ppsudipta/k8s-workload-resilience-demo

# Kubernetes Workload Resilience & Autoscaling

[![CI](https://github.com/ppsudipta/kubernetes-workload-resilience/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/ppsudipta/kubernetes-workload-resilience/actions/workflows/validate.yml)

Production-oriented reference architecture for resilient HTTP workloads: declarative rollout, resource isolation, readiness, availability and automated recovery exercises.

## System overview

```mermaid
flowchart TD
A[Service] --> B[Ready pods]
C[Deployment] --> D[ReplicaSet]
D --> B
E[CPU autoscaler] --> C
F[Disruption budget] --> G[Voluntary eviction checks]
G --> B
```

## Reliability controls
- Two replicas, readiness-aware rolling updates, maxUnavailable=0.
- Non-root Nginx, read-only root filesystem, dropped capabilities, seccomp and no mounted service-account token.
- CPU/memory requests and limits, HPA, PodDisruptionBudget and best-effort node spreading.
- Ingress policy for same-namespace or approved namespace callers, denied egress, HPA stabilization, Kustomize packaging and automated kind rollout, HTTP smoke test and pod replacement verification.

## Deploy to a disposable cluster
```sh
kind create cluster --name resilience
kubectl --context kind-resilience create namespace resilience
kubectl --context kind-resilience -n resilience apply -k .
kubectl --context kind-resilience -n resilience rollout status deployment/web-demo
kubectl --context kind-resilience -n resilience port-forward svc/web-demo-svc 8080:80
```

HPA requires the metrics API (not installed by this repository). A PDB protects voluntary disruptions, not node failure. Ensure scheduling capacity and an network policy enforcement by your chosen CNI; pin reviewed image digests, configure ingress/TLS, and test SLOs before adapting this to a shared cluster.

## Incident response
Inspect events, readiness and resource metrics. For a bad rollout, review the revision and use `kubectl rollout undo deployment/web-demo` in the intended namespace, then verify rollout and HTTP responses. For GitOps, revert the desired-state commit.

CI is configured for an ephemeral cluster; status depends on the actual Actions run. No employer production cluster or measured availability is claimed.

[Operations and release contract](docs/operations.md) · [Validation workflow](.github/workflows/validate.yml)

## Decision record

Require a ready replacement before removing an old replica. This preserves capacity during a normal rollout but needs headroom for the surge pod. A disruption budget alone cannot prevent a failed deployment.

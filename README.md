# Hardened Kubernetes Cluster

Security-hardened Kubernetes cluster with RBAC, network policies,
and pod security controls applied and verified.

## Security controls implemented
- RBAC least-privilege role — read-only pod access
- Network policy — deny all traffic by default (Zero Trust)
- Pod security — restricted namespace preventing root containers

## CIS Benchmark Results
- 57 checks PASS
- 14 checks FAIL (expected on local minikube — not a production cluster)
- 60 checks WARN

## Tools used
- Kubernetes / minikube
- kubectl
- kube-bench (CIS benchmark scanner)
- RBAC
- NetworkPolicy
- Pod Security Admission
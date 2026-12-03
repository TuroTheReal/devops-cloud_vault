---
tags:
  - moc
  - kubernetes
  - k3s
  - orchestration
created: 2026-12-03
status: active
---

# MOC - Kubernetes Fundamentals

> **What**: From cluster architecture to workloads, networking and GitOps delivery on Kubernetes (K3s / K3d)
>
> **Who**: DevOps engineers coming from Docker / Swarm who move to Kubernetes
>
> **Why**: Deploy, expose, update and debug apps on a Kubernetes cluster, delivered by git

---

## 🎯 Learning Objective

Understand how a Kubernetes cluster decides and runs workloads, how traffic reaches a pod (Ingress → Service → Pod), how rollouts and probes keep prod safe, and how Argo CD delivers from git. After this path, you can build a cluster from scratch, deploy several apps behind one IP, ship v1 → v2 with a `git push`, and debug the usual failures (404/502/503, CrashLoopBackOff, OutOfSync).

**Real-world use case**: a team ships through git; a release is merged but prod still serves the old version, or goes down. You find which hop or which Argo setting broke, mitigate, and fix it in git.

---

## 📚 Learning Path

<!-- Time rules:
     - (Xh) = the concept's time-to-learn: same value in every MOC that lists it
     - Phase total = sum of its items; Total estimated time = sum of phases
     - No "completed" status: a time means it was studied. Only mark future work: "(planned)" -->

### Phase 1: Cluster Foundations (9h total)

**Goal**: Know what a cluster is made of and where objects live

1. **[[k8s-architecture]]** ⭐⭐⭐ (6h)
   - **Why now**: Everything else is "desired state + a controller": learn who decides and who executes
   - **You'll learn**: control plane vs nodes, controllers and CRDs, K3s vs K3d, k3d port publishing

2. **[[k8s-namespaces]]** ⭐ (3h)
   - **Why now**: Every command needs the right `-n`
   - **You'll learn**: logical cut vs node, DNS `<svc>.<ns>.svc`, non-namespaced objects, namespace = part of identity

**✅ Checkpoint**: You can build a K3s (VMs) or K3d cluster and find any object with `-n` / `-A`.

---

### Phase 2: Workloads (12h total)

**Goal**: Run and update apps safely

3. **[[k8s-controllers]]** ⭐⭐⭐ (8h)
   - **Why now**: Pods are never created by hand
   - **You'll learn**: Deployment → ReplicaSet → Pods, immutable selector, RollingUpdate vs Recreate

4. **[[k8s-probes]]** ⭐⭐ (4h)
   - **Why now**: Rollouts depend on readiness
   - **You'll learn**: readiness vs liveness vs rollout, Running ≠ Ready, CrashLoopBackOff

**✅ Checkpoint**: You can ship a new image and tell from `get rs -o wide` / `rollout status` why it's stuck.

---

### Phase 3: Networking (13h total)

**Goal**: Get traffic from outside to the right pod

5. **[[k8s-services]]** ⭐⭐⭐ (8h)
   - **Why now**: Pods move; Services give them a stable entry
   - **You'll learn**: selector = subset of labels, port / targetPort, endpoints, ClusterIP / NodePort / LoadBalancer

6. **[[k8s-ingress]]** ⭐⭐⭐ (5h)
   - **Why now**: Several HTTP apps behind one IP
   - **You'll learn**: host routing with Traefik, 404/502/503, default route masking failures

**✅ Checkpoint**: You can serve 3 apps by Host on one IP and locate any broken hop.

---

### Phase 4: GitOps Delivery (8h total)

**Goal**: Deploy by `git push` only

7. **[[gitops-principles]]** ⭐⭐⭐ (8h)
   - **Why now**: Manual `kubectl apply` doesn't scale and drifts
   - **You'll learn**: pull vs push, Argo CD Application (path vs namespace), automated / prune / selfHeal

**✅ Checkpoint**: v1 → v2 by a commit, and you can read an `OutOfSync` / `Unknown` Application.

---

### Phase 5: Production Topics (54h total, planned)

**Goal**: What a real cluster needs beyond the IoT scope

8. **[[k8s-config-secrets]]** ⭐⭐ (6h, planned): ConfigMaps, Secrets, sealed/external secrets
9. **[[k8s-storage]]** ⭐⭐⭐ (8h, planned): PV / PVC / StorageClass (used for GitLab in the bonus)
10. **[[k8s-statefulsets-daemonsets]]** ⭐⭐⭐ (6h, planned): stable identity, one pod per node
11. **[[k8s-rbac]]** ⭐⭐⭐ (6h, planned): ServiceAccounts, Roles, least privilege
12. **[[k8s-network-policies]]** ⭐⭐⭐ (6h, planned): real isolation between namespaces
13. **[[helm-basics]]** ⭐⭐⭐ (10h, planned): charts, values, releases
14. **[[k8s-observability]]** ⭐⭐⭐⭐ (12h, planned): kube-prometheus-stack, ServiceMonitors, logs

---

## 🛠️ Practice Project

**Apply your knowledge**: [[2026-10-iot-kubernetes-gitops]]

**What you'll build**: K3s on 2 VMs (P1), 3 apps behind Traefik by Host (P2), K3d + Argo CD from GitHub (P3), then from a self-hosted GitLab in the cluster (bonus).

**Why this project**: covers phases 1 to 4 end to end, plus 5 Game Days on real failures.

---

## 🔧 Troubleshooting

**Start here (no clue yet)**: [[KUBERNETES-TROUBLESHOOTING]]

- [[service-selector-extra-pods]]: intermittent 502, the Service selector also catches another workload's pods

**Commands**: [[kubectl-commands]]

---

## 📊 Progress Tracking

| Phase | Time |
|-------|------|
| Phase 1: Cluster Foundations | 9h |
| Phase 2: Workloads | 12h |
| Phase 3: Networking | 13h |
| Phase 4: GitOps Delivery | 8h |
| Phase 5: Production Topics (planned) | ~54h |
| **TOTAL** | **96h** (42h studied + ~54h planned) |

```yaml
Total estimated time: 96h
Difficulty: ⭐⭐⭐⭐ (4/5)
Prerequisites: [[MOC-Docker-Production]] (containers, Swarm services, Traefik), [[MOC-Networking-Fundamentals]] (ports, IPs, DNS), [[MOC-Linux-Security]] (shell, SSH)
```

---

## 🔄 Next Steps

After completing this path, you'll be ready for:
- **[[MOC-CICD-Pipeline]]**: build and test before Argo CD delivers
- **[[MOC-Monitoring-Observability]]**: kube-prometheus-stack, alerts on cluster and apps
- **[[MOC-Infrastructure-as-Code]]**: provision clusters with Terraform
- **CKA** certification (see [[roadmap]])

---

## 📖 Quick Reference

**Core concepts to remember**:
1. **Desired state**: you declare, controllers reconcile. An object that "does nothing" = read its status / its controller's logs.
2. **Chain**: Ingress (host → svc:port) → Service (port → targetPort, selector) → Pod (labels, containerPort).
3. **Readiness gates traffic and rollouts; liveness restarts**.
4. **Namespace = logical folder**, not a machine, not a firewall.
5. **GitOps**: fix in git, not with `kubectl edit` (selfHeal reverts it).

**Common pitfalls**:
- 200 with the wrong app behind a default route (check content, not code)
- Service selector catching another workload (endpoints ≠ replicas)
- Liveness on the wrong port (CrashLoopBackOff, empty logs)
- Argo `path` that doesn't exist (silent: old version keeps running)
- Namespace changed in a PR + `prune` (delete + failed create)

---

**Created**: 2026-12-03
**Last updated**: 2026-12-03

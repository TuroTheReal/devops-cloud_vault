---
tags:
  - project
  - kubernetes
  - k3s
  - k3d
  - argocd
  - gitops
  - vagrant
  - 2026-10
started: 2026-10-01
duration: ~40h
status: completed
---

# Inception-of-Things (IoT) - Kubernetes & GitOps - Learning Report

**Technologies**: Vagrant, VirtualBox, K3s, K3d, Traefik, Argo CD, GitLab (self-hosted in K8s)
**Goal**: Build Kubernetes clusters from scratch and deliver an app by GitOps (42 project).
**Repo**: [github.com/TuroTheReal/kubernetes-gitops-lab](https://github.com/TuroTheReal/kubernetes-gitops-lab) · app repo: [kubernetes-gitops-lab-config](https://github.com/TuroTheReal/kubernetes-gitops-lab-config) (renamed on 2026-12-18 from `Kubernetes-GitOps_platform` / `artberna-Kubernetes-GitOps_platform`; folders P1, P2, P3, bonus are now `01-k3s-multinode`, `02-ingress-routing`, `03-argocd-gitops`, `04-selfhosted-gitlab`)

---

## 🎯 Project Context

### Objective
Learn Kubernetes beyond Docker Swarm: a K3s cluster on VMs, several apps behind one Ingress, then continuous delivery with Argo CD from GitHub and from a GitLab running inside the cluster.

### Architecture

```
P1  PC ── VirtualBox ── k3s-server (K3s server, .56.110) + k3s-agent (K3s agent, .56.111)
P2  PC ── VirtualBox ── k3s-server: Traefik Ingress ── app1.com / app2.com (3 replicas) / default app3
P3  PC ── Vagrant VM "gitops-lab" (.57.10) ── k3d cluster "gitops-lab" (-p 8888)
                                         ├── ns argocd: Argo CD ──pull── GitHub app repo
                                         └── ns dev: app (wil42/playground v1 → v2)
Bonus  same + ns gitlab: GitLab CE (PVC, Recreate, Ingress gitlab.192.168.57.10.nip.io)
                                         Argo CD ──pull── http://gitlab.gitlab.svc/root/...
```

### Tech Stack
- **Infrastructure**: Vagrant + VirtualBox (P1/P2 on the PC, one host VM for P3/bonus)
- **Containers**: K3s (VMs), K3d (K3s in Docker)
- **CI/CD**: Argo CD (GitOps, pull), GitHub then self-hosted GitLab
- **Networking**: Traefik Ingress (K3s embedded), klipper ServiceLB, nip.io

---

## 📚 What I Learned

### 1. Cluster architecture (K3s / K3d)
- **Difficulty**: ⭐⭐⭐ (3/5)
- **Key insight**: control plane decides, nodes execute; K3d nodes are containers and ports go through the serverlb.
- **Extracted to**: [[k8s-architecture]], [[k8s-namespaces]]

### 2. Workloads and probes
- **Difficulty**: ⭐⭐⭐ (3/5)
- **Key insight**: one ReplicaSet per version; readiness gates traffic and rollouts, liveness restarts.
- **Extracted to**: [[k8s-controllers]], [[k8s-probes]]

### 3. Service / Ingress chain
- **Difficulty**: ⭐⭐⭐ (3/5)
- **Key insight**: Ingress → Service port → targetPort → pod; 404/502/503 point at the broken hop.
- **Extracted to**: [[k8s-services]], [[k8s-ingress]]

### 4. GitOps with Argo CD
- **Difficulty**: ⭐⭐⭐⭐ (4/5)
- **Key insight**: git is the truth, Argo pulls; `path` is on the git side, `namespace` on the cluster side; a sync failure can be silent.
- **Extracted to**: [[gitops-principles]]

---

## ⚠️ Challenges & Solutions

### Challenge 1: Nested virtualization on 42 workstations

**Problem**: host freeze or nested VM kernel panic at boot.

**Root Cause**: nested virtualization unstable on the school PCs.

**Solution**: P1/P2 directly on the PC with VirtualBox; P3/bonus in one Vagrant VM with K3d (containers, no nested VM). `vmsetup/clean.sh` removes ghost VMs after a PC change.

**Lesson**: K3d sidesteps nested virtualization.

---

### Challenge 2: GitLab Helm chart

**Problem**: the official chart (v10) no longer bundles PostgreSQL/Redis and defaults to Gateway API (CRD conflict with K3s traefik-crd).

**Solution**: GitLab CE omnibus as plain manifests: PVC + Deployment (`strategy: Recreate`) + readinessProbe `/users/sign_in` + Service + Ingress nip.io.

**Lesson**: a chart is not always simpler than 4 manifests you understand.

---

### Challenge 3: Docker group in a script

**Problem**: `usermod -aG docker` only applies at the next login, so `k3d` fails in the same script.

**Solution**: `sg docker -c 'k3d cluster create ...'`.

**Lesson**: group membership is read at login.

---

## 🔧 Reusable Assets

**Scripts**:
- `03-argocd-gitops/scripts/install.sh`: idempotent install (docker, kubectl, k3d, cluster, namespaces, Argo CD server-side, wait, Application, password)
- `vmsetup/`: one Vagrant host VM + `clean.sh` for ghost VMs

**Updated**: [[kubectl-commands]]

---

## 📊 Mastery Audit

<!-- Fill during the project (Game Days) and at closure. Rules: [[project-workflow]] Phase 6-7 -->

### Game Days

| Date | Milestone | Detect | Fix | Hints | Root cause | Missed / check first next time |
|------|-----------|--------|-----|-------|------------|--------------------------------|
| 2026-12-02 | P2 Ingress | - | < 5 min (total) | 0 | Ingress host typo `appl.com`, masked by the default route (200 with app3) | Check the content, not only the code |
| 2026-12-02 | P2 Service | - | ~5 min (total) | 0 | Service `targetPort: 8000`, app on 8080 → 502 | 502 = port; endpoints show IP:port |
| 2026-12-02 | P2 release | - | 30 min (total) | 0 | Image tag `1.110` (rollout stuck) + exporter pods with `app: app2` caught by the selector → intermittent 502 | Quantify with a curl loop; endpoints count vs replicas |
| 2026-12-03 | P2 probes | - | 22 min (total) | 0 | Liveness on port 8081 → CrashLoopBackOff | Empty logs → read `describe` events |
| 2026-12-03 | P3 GitOps | - | 35 min (total) | guided | Argo `path: manifests` (silent: v1 kept running), then release PR moved to `namespace: development` (prune deleted dev/app) | Check the Application status after a merge; re-measure after each fix; mitigate first |

### Components (from memory, no repo open)

<!-- To fill at closure, without notes or Claude -->

| Component | Level | Rework |
|-----------|-------|--------|
| Vagrant / VM networking (P1) | | |
| K3s server/agent + token | | |
| Deployment / ReplicaSet / probes | | |
| Service / Ingress chain | | |
| K3d ports (serverlb, -p) | | |
| Argo CD Application + sync policy | | |
| GitLab in cluster (bonus flow) | | |

---

## 🎯 Outcomes

### Success Metrics
- ✅ P1, P2, P3 and bonus working, P3 re-tested from scratch on a new PC
- ✅ v1 → v2 by `git push` (GitHub and self-hosted GitLab)
- ✅ 5 Game Days solved, debug flow written in [[KUBERNETES-TROUBLESHOOTING]]

### What Worked Well
1. **Swarm → K8s bridge**: mapping known Swarm concepts made Deployments/Services fast to learn.
2. **Game Days**: breaking the project on purpose taught the debug flow better than reading.

### What Could Be Improved
1. **Read every command's output** before chaining the next one.
2. **Mitigate first** (revert) before diagnosing, even in a lab.

---

## 📝 Extractions TODO

- [x] Extract K8s concepts ([[MOC-Kubernetes-Fundamentals]])
- [x] Extract [[gitops-principles]] ([[MOC-CICD-Pipeline]])
- [x] Create [[kubectl-commands]]
- [x] Argo CD lines in [[KUBERNETES-TROUBLESHOOTING]]
- [ ] Fill the Components audit at closure (from memory)

---

**Completed**: TBD (defense)
**Last updated**: 2026-12-03

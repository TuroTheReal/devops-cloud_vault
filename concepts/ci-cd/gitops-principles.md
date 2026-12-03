---
tags:
  - concept
  - ci-cd
  - gitops
  - argocd
  - status/learning
created: 2026-12-03
difficulty: 3
time-to-learn: 8h
---

<!-- time-to-learn = the (Xh) shown for this concept in every MOC (keep them equal) -->

# GitOps - Principles (Argo CD)

**Prerequisites**: [[ci-cd-basics]], [[git-github-fundamentals]], [[k8s-controllers]]
**Related to**: [[k8s-namespaces]], [[k8s-architecture]]

---

## 🎯 TL;DR (30 seconds)

GitOps = **git is the single source of truth** for the desired state, and an **agent inside the cluster pulls** it and reconciles reality with it, in a loop. GitOps is the practice; Argo CD and Flux are tools. You deploy with `git push`, never with `kubectl apply` by hand.

**Analogy**: the recipe book (git) says what must be on the counter. A kitchen porter (Argo CD) checks the counter every few minutes against the book and fixes any gap. Nobody rearranges the counter by hand: you edit the book.

---

## 🤔 When to Use?

### ✅ Good for
1. **Kubernetes deploys with audit and rollback**: every change is a commit; rollback = revert.
2. **Drift control**: manual changes in the cluster are detected (and undone with selfHeal).

### ❌ Bad for
- **Imperative one-shot tasks** (DB migration run once, debugging) → a Job or a CI step
- **Secrets in plain git** → sealed/external secrets (planned)

---

## 📚 Key Concepts

### 1. Push CD vs pull GitOps

**My understanding**:
Classic CD (GitHub Actions, Jenkins): the pipeline **pushes** to the cluster from outside, so CI holds cluster credentials. GitOps: an agent **in** the cluster **pulls** git (~every 3 min, or Refresh / webhook) and applies. No cluster credentials in CI, drift corrected, git = history.

The 4 OpenGitOps principles: declarative, versioned and immutable, pulled automatically, continuously reconciled.

---

### 2. The Application (Argo CD CRD)

**My understanding**:
An `Application` is the order slip read by Argo's controller. It answers two questions, one about git and one about the cluster:

```
source:              WHERE TO READ (git)
  repoURL            which book
  targetRevision     which edition (branch, tag, SHA)
  path               which page, relative to the repo ROOT ("." = root)
destination:         WHERE TO COOK (cluster)
  namespace          which shelf
```

Argo clones the repo itself (repo-server pod): local files that are not pushed don't exist for it.

---

### 3. Sync policy: automated, prune, selfHeal

| Option | Does |
|---|---|
| `automated` | applies new commits without a manual Sync |
| `prune` | deletes objects that disappeared from git |
| `selfHeal` | undoes manual changes in the cluster (a `kubectl scale` comes back to the git value) |

Status: **Sync** (Synced / OutOfSync / Unknown = can't compare) and **Health** (Healthy / Progressing / Degraded / Missing). Argo changes the recipe; the K8s Deployment controller replaces the pods.

---

## 💻 Minimal Example

### Context
IoT P3: Argo CD deploys the app repo into `dev`, v1 → v2 by a `git push`.

### Code
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: app
  namespace: argocd          # the Application lives with Argo, not with the app
spec:
  project: default
  source:
    repoURL: https://github.com/TuroTheReal/artberna-Kubernetes-GitOps_platform.git
    targetRevision: main
    path: .                  # manifests at the repo root
  destination:
    server: https://kubernetes.default.svc
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```bash
kubectl get applications -A                         # Sync / Health
kubectl describe application app -n argocd          # Conditions, Sync Result: the why
kubectl annotate application app -n argocd argocd.argoproj.io/refresh=hard --overwrite   # don't wait 3 min
```

---

## ⚠️ Pitfalls Experienced

### Pitfall 1: path that doesn't exist = silent failure (Game Day #5, layer 1)

**Symptom**: v2 merged, app still answers v1. Event `Synced -> Unknown`.

**Root cause**: `path: manifests` in the Application; `app path does not exist`. Argo stops deploying, the old version keeps running.

**Lesson**: in GitOps an outage can be silent. After a merge, check the Application status, not only curl.

---

### Pitfall 2: namespace change + prune = deletion (Game Day #5, layer 2)

**Symptom**: after fixing the path, the app goes fully down; `OutOfSync / Missing`.

**Root cause**: the release PR also changed `namespace: dev` → `development` (doesn't exist). `prune` deleted `dev/app`, creation failed.

**Solution**: restore `namespace: dev` in the app repo, keep v2, push, refresh.

**Time wasted**: 35 min (guided)
**Lesson**: fixing one layer can reveal a worse one: re-measure after each action; in prod, mitigate first (revert). Prevention: an AppProject that only allows `dev` as destination.

---

### Pitfall 3: no access to the app repo

**Lesson**: mitigate with what you own: pin `targetRevision` to the last good SHA (or disable auto-sync + rollback), then escalate to the repo owners with the Argo error and the faulty commit.

---

## 🧠 Retrieval Practice

<details>
<summary><strong>Q1:</strong> Push CD vs pull GitOps: what changes for security?</summary>

**Answer**: In pull mode the agent runs inside the cluster, so CI never holds cluster credentials; drift is detected and git keeps the history.
</details>

<details>
<summary><strong>Q2:</strong> `path` vs `destination.namespace`?</summary>

**Answer**: `path` = a folder in git, relative to the repo root. `namespace` = where objects go in the cluster. One breaks on the git side, the other on the cluster side.
</details>

<details>
<summary><strong>Q3:</strong> You `kubectl scale --replicas=5` with selfHeal on. What happens?</summary>

**Answer**: Argo sees drift and brings replicas back to the git value. Change it in git instead.
</details>

---

## 📊 Stats

```yaml
Total time: 8h
Mastery check: not yet
Used in: [[2026-10-iot-kubernetes-gitops]]
```

**Sources**: [OpenGitOps principles](https://opengitops.dev/) · [Argo CD docs](https://argo-cd.readthedocs.io/) · [Automated sync policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)

---

**Last update**: 2026-12-03
**Next review**: 2027-01-03 (+1 month)

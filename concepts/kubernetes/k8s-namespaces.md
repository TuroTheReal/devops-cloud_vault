---
tags:
  - concept
  - kubernetes
  - namespaces
  - status/learning
created: 2026-12-03
difficulty: 1
time-to-learn: 3h
---

<!-- time-to-learn = the (Xh) shown for this concept in every MOC (keep them equal) -->

# Kubernetes - Namespaces

**Prerequisites**: [[k8s-architecture]]
**Related to**: [[k8s-services]], [[gitops-principles]]

---

## 🎯 TL;DR (30 seconds)

A namespace is a **folder inside the cluster** to group objects (`argocd`, `dev`, `monitoring`...). Same nodes, same network: it's a logical cut (names, permissions, quotas), not a physical one. Without `-n`, kubectl looks in `default`.

**Analogy**: the cluster is the building (the real machines), a namespace is a folder to put objects away. Same building for every folder: a pod of `dev` can run on the same node as a pod of `argocd`.

---

## 🤔 When to Use?

### ✅ Good for
1. **Separating tools from apps**: `argocd` (the platform) vs `dev` (the app).
2. **Bulk delete / permissions / quotas**: `kubectl delete ns dev` removes everything inside; RBAC and ResourceQuota apply per namespace.

### ❌ Bad for
- **Network isolation** → namespaces don't block traffic; use a NetworkPolicy (planned)
- **Separating environments that need real isolation** (prod vs dev) → separate clusters

---

## 📚 Key Concepts

### 1. What a namespace does (and doesn't)

**My understanding**:
It scopes **names** (two `app` Services in two namespaces = OK), **RBAC**, **quotas**, **bulk delete**, and **DNS**: a Service is reachable at `<svc>.<ns>.svc` (e.g. `db.backend.svc`). It does **not** isolate the network, and it does not choose the node.

**Mental model**: namespace = logical cut (which shelf), node = physical cut (which machine). Independent.

---

### 2. Not everything has a namespace

**My understanding**:
Nodes, PersistentVolumes, CRDs and namespaces themselves are cluster-wide. `kubectl get nodes -n dev` ignores the `-n`. Check with `kubectl api-resources --namespaced=false`.

---

### 3. The namespace is part of the identity

**My understanding**:
An object = kind + namespace + name. `dev/app` and `development/app` are two different objects. If a manifest's `metadata.namespace` changes, a GitOps tool with `prune` deletes the old one and tries to create the new one ([[gitops-principles]]).

**Why important**:
A one-line namespace change in a PR = delete + create, not a move.

---

## 💻 Minimal Example

### Context
A tool and an app in separate namespaces, created idempotently (safe to re-run).

### Code
```bash
kubectl get namespace dev >/dev/null 2>&1 || kubectl create namespace dev   # idempotent
kubectl get pods -n dev            # one namespace
kubectl get pods -A                # all namespaces (first column = NAMESPACE)
kubectl get application app -n argocd   # the Application lives in argocd, not in dev
```

---

## ⚠️ Pitfalls Experienced

### Pitfall 1: "NotFound" on an object that exists

**Symptom**: `Error from server (NotFound): applications.argoproj.io "app" not found`

**What I did wrong**: `kubectl get application app` without `-n` → searched `default`.

**Solution**: read the NAMESPACE column of `get events -A` / `get ... -A`, then `-n argocd`.

**Lesson**: NotFound = first check the namespace.

---

### Pitfall 2: manifest moved to a namespace that doesn't exist (Game Day #5)

**Symptom**: app down, Argo `OutOfSync / Missing`, `namespaces "development" not found`.

**Root cause**: a release PR changed `namespace: dev` → `development`; Argo pruned `dev/app` and could not create `development/app`.

**Solution**: restore `namespace: dev` in git (the source of truth), not create the namespace.

**Time wasted**: part of a 35 min incident
**Lesson**: a namespace change is a delete + create; review it like one.

---

## 🧠 Retrieval Practice

<details>
<summary><strong>Q1:</strong> Do two pods in different namespaces run on different machines?</summary>

**Answer**: Not necessarily. Namespace = logical folder; the scheduler places pods on any node.
</details>

<details>
<summary><strong>Q2:</strong> How does a pod in `argocd` reach the Service `git` in namespace `tools`?</summary>

**Answer**: Internal DNS `git.tools.svc` (`<svc>.<ns>.svc`). Namespaces don't block it.
</details>

<details>
<summary><strong>Q3:</strong> Name 3 objects without namespace.</summary>

**Answer**: Node, PersistentVolume, CRD (and Namespace itself).
</details>

---

## 📊 Stats

```yaml
Total time: 3h
Mastery check: not yet
Used in: [[2026-10-iot-kubernetes-gitops]]
```

**Sources**: [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)

---

**Last update**: 2026-12-03
**Next review**: 2027-01-03 (+1 month)

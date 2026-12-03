---
tags:
  - concept
  - kubernetes
  - deployment
  - replicaset
  - status/learning
created: 2026-12-03
difficulty: 3
time-to-learn: 8h
---

<!-- time-to-learn = the (Xh) shown for this concept in every MOC (keep them equal) -->

# Kubernetes - Controllers (Deployment, ReplicaSet)

**Prerequisites**: [[k8s-architecture]], [[docker-swarm-deployment-strategies]]
**Related to**: [[k8s-probes]], [[k8s-services]], [[gitops-principles]]

---

## 🎯 TL;DR (30 seconds)

You don't create pods, you create a **Deployment** ("I want 3 copies of this image"). It creates one **ReplicaSet per version**, and each ReplicaSet keeps its pod count. Changing the image = a new ReplicaSet + a rolling update from the old one to the new one.

**Analogy**: the Deployment's `template` is the **mold** for each pod; `replicas` says how many to make. Change the mold = a new batch (ReplicaSet) replaces the old one, piece by piece.

---

## 🤔 When to Use?

### ✅ Good for
1. **Stateless apps** (web, API): Deployment + RollingUpdate.
2. **A single-volume app that can't run twice** (e.g. a self-hosted GitLab on one volume): Deployment with `strategy: Recreate`.

### ❌ Bad for
- **Databases / stable identity per pod** → StatefulSet (planned)
- **One pod per node** (log agent) → DaemonSet (planned)

---

## 📚 Key Concepts

### 1. Deployment → ReplicaSet → Pods

**My understanding**:
The Deployment holds the template (image, labels, ports, probes) and `replicas`. Its controller creates a ReplicaSet named after a hash of the template. Same template = same ReplicaSet; any template change = new ReplicaSet. `kubectl get rs -o wide` shows one line per version, with its image and READY count.

**Mental model** (Swarm bridge): `docker service` ≈ Deployment, `--replicas` ≈ `replicas:`, rolling update ≈ `update_config`.

---

### 2. Selector and labels (immutable)

**My understanding**:
`spec.selector.matchLabels` must match `template.metadata.labels`: that's how the Deployment knows which pods are its own. The selector is **immutable**: to change it, delete and re-apply the Deployment (Argo CD: `Replace=true`).

**Why important**:
Labels also link pods to Services ([[k8s-services]]): a label typo breaks both.

---

### 3. Rollout strategies

**My understanding**:
- **RollingUpdate** (default): start a new pod, wait for it to be **Ready** (readiness), remove an old one, repeat. A new version that never becomes Ready blocks the rollout and the old pods keep serving.
- **Recreate**: kill all old pods first, then start new ones. Downtime, but never two pods on the same volume (one app + one PVC).
- `minReadySeconds`: a new pod must stay Ready X seconds before it counts.

---

## 💻 Minimal Example

### Context
A stateless web app with 3 replicas.

### Code
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web               # which pods are mine (immutable)
  template:                  # the mold for each pod
    metadata:
      labels:
        app: web             # must equal matchLabels
    spec:
      containers:
      - name: web
        image: nginx:1.27
        ports:
        - containerPort: 8080
```

```bash
kubectl rollout status deploy/web     # stuck = new pods never Ready
kubectl rollout history deploy/web    # revisions
kubectl get rs -o wide                 # one RS per version: image + READY
kubectl rollout undo deploy/web       # back to the previous RS (mitigation)
```

---

## ⚠️ Pitfalls Experienced

### Pitfall 1: image tag that doesn't exist (Game Day #3)

**Symptom**: new pod `ImagePullBackOff`, rollout never ends, old pods still serve the old version.

**What I did wrong**: `image: ...:1.110` instead of `1.11`.

**Solution**: fix the tag in git; `get rs -o wide` shows the two versions side by side.

**Lesson**: RollingUpdate protects prod when the new version never becomes Ready: the bug is "nothing changed", not "down".

---

### Pitfall 2: selfHeal undoes a manual scale

**Symptom**: `kubectl scale --replicas=5`, then back to the git value a few seconds later.

**Lesson**: with Argo CD selfHeal, change `replicas` in git, not with kubectl ([[gitops-principles]]).

---

## 🧠 Retrieval Practice

<details>
<summary><strong>Q1:</strong> Why does an image change create a new ReplicaSet?</summary>

**Answer**: The ReplicaSet is tied to a hash of the pod template. New template = new ReplicaSet; the Deployment then scales the new one up and the old one down.
</details>

<details>
<summary><strong>Q2:</strong> Why Recreate for an app that owns a single volume?</summary>

**Answer**: One PVC (ReadWriteOnce) for one pod: RollingUpdate would start a second pod on the same volume while the old one still holds it.
</details>

<details>
<summary><strong>Q3:</strong> How do you change a Deployment's selector?</summary>

**Answer**: You can't patch it (immutable): delete and re-apply the Deployment (Argo CD: sync option `Replace=true`).
</details>

---

## 📊 Stats

```yaml
Total time: 8h
Mastery check: not yet
Used in: [[2026-10-iot-kubernetes-gitops]]
```

**Sources**: [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

---

**Last update**: 2026-12-03
**Next review**: 2027-01-03 (+1 month)

---
tags:
  - concept
  - kubernetes
  - services
  - networking
  - status/learning
created: 2026-12-03
difficulty: 3
time-to-learn: 8h
---

<!-- time-to-learn = the (Xh) shown for this concept in every MOC (keep them equal) -->

# Kubernetes - Services

**Prerequisites**: [[k8s-controllers]], [[networking-fundamentals]], [[docker-swarm-overlay-networks]]
**Related to**: [[k8s-ingress]], [[k8s-probes]], [[k8s-namespaces]]

---

## 🎯 TL;DR (30 seconds)

Pods come and go with changing IPs. A **Service** = a fixed address in front of pods. It has a stable name and IP, and sends traffic to every **Ready** pod whose labels match its **selector**. `port` = where the Service listens, `targetPort` = where the app listens in the pod.

**Analogy**: the pass between the dining room and the cooks. Waiters always go to the same pass; the pass hands the order to any cook wearing the right apron (label) who said "ready".

---

## 🤔 When to Use?

### ✅ Good for
1. **ClusterIP** (default): internal only, behind an Ingress (web apps).
2. **LoadBalancer**: expose a port directly (K3s: klipper opens it on the node).

### ❌ Bad for
- **HTTP routing by host/path** → [[k8s-ingress]] in front of ClusterIP Services

---

## 📚 Key Concepts

### 1. Selector = subset of labels

**My understanding**:
The Service sends to **every** pod that carries **at least** its selector labels, from any Deployment. A pod with `app: api, role: exporter` matches selector `app: api`.

**Why important**:
Selector too wide = foreign pods receive traffic (intermittent errors). Selector with a typo = no pods (503).

---

### 2. port / targetPort / containerPort

**My understanding**:
Ingress → Service `port` (80) → `targetPort` (8080) → the app listening on `containerPort` (8080). `targetPort` must equal the port the app really listens on; `containerPort` is mostly informative.

---

### 3. Endpoints = the truth

**My understanding**:
`kubectl get endpoints <svc>` lists the `IP:port` of the Ready pods selected. Empty = selector/labels or nothing Ready. Count ≠ replicas = someone else matches. Wrong port listed = targetPort.

### 4. Types

| Type | Reachable from | Typical use |
|---|---|---|
| ClusterIP | inside the cluster only | apps behind an Ingress |
| NodePort | node IP + port 30000-32767 | quick tests |
| LoadBalancer | external IP (K3s: klipper `svclb` pod opens the port on the node) | one app on its own port |

---

## 💻 Minimal Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api               # = internal DNS name, targeted by the Ingress
spec:
  selector:
    app: api              # every Ready pod with this label
  ports:
    - port: 80            # 1st door: where the Service listens (the one you call)
      targetPort: 8080    # 2nd door: where the app listens in the pod
```

```bash
kubectl get endpoints api          # 3 IPs:8080 for 3 replicas?
kubectl get pods --show-labels     # who else matches?
```

---

## ⚠️ Pitfalls Experienced

### Pitfall 1: wrong targetPort (Game Day #2)

**Symptom**: `502 Bad Gateway` on app2.com only.

**What I did wrong**: `targetPort: 8000`, app listens on 8080.

**Solution**: `targetPort: 8080`. Endpoints showed `IP:8000`.

**Time wasted**: ~5 min
**Lesson**: 502 = a backend exists but refuses → port.

---

### Pitfall 2: selector catches another workload (Game Day #3)

**Symptom**: intermittent 502 (some requests OK).

**Root cause**: an exporter Deployment's pods also had `app: app2`; endpoints count > replicas.

**Solution**: distinct labels on the exporter. See [[service-selector-extra-pods]].

**Lesson**: measure with a curl loop + `uniq -c`, then compare endpoints count with replicas.

---

## 🧠 Retrieval Practice

<details>
<summary><strong>Q1:</strong> 502 vs 503 behind an Ingress: which part of the Service do you suspect?</summary>

**Answer**: 502 = backend exists but refuses (targetPort, app down). 503 = no backend (selector, nothing Ready, replicas 0).
</details>

<details>
<summary><strong>Q2:</strong> The Ingress backend says `port: number: 80`: is that `port` or `targetPort`?</summary>

**Answer**: The Service `port`. The Service then forwards to `targetPort` (where the app listens).
</details>

<details>
<summary><strong>Q3:</strong> Endpoints show 4 IPs, Deployment has 3 replicas. Next command?</summary>

**Answer**: `kubectl get pods --show-labels`: another pod matches the selector.
</details>

---

## 📊 Stats

```yaml
Total time: 8h
Mastery check: not yet
Used in: [[2026-10-iot-kubernetes-gitops]]
```

**Sources**: [Service](https://kubernetes.io/docs/concepts/services-networking/service/) · [K3s ServiceLB](https://docs.k3s.io/networking/networking-services)

---

**Last update**: 2026-12-03
**Next review**: 2027-01-03 (+1 month)

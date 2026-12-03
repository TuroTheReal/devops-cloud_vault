---
tags:
  - concept
  - kubernetes
  - probes
  - healthcheck
  - status/learning
created: 2026-12-03
difficulty: 2
time-to-learn: 4h
---

<!-- time-to-learn = the (Xh) shown for this concept in every MOC (keep them equal) -->

# Kubernetes - Probes (readiness, liveness)

**Prerequisites**: [[k8s-controllers]], [[docker-compose-healthchecks]]
**Related to**: [[k8s-services]]

---

## 🎯 TL;DR (30 seconds)

A probe is a check the **kubelet** runs on a schedule (HTTP request, TCP connection or command). **Readiness** fails → the pod is removed from the Service, not killed. **Liveness** fails → the container is killed and restarted. Rolling updates only listen to readiness.

**Analogy**: a pod is a cook, the Service is the pass sending orders.
- Readiness = "ready to take orders?" A cook getting changed is there but not ready: send nothing, don't fire him.
- Liveness = "still alive?" No answer = presumed dead = replaced.

---

## 🤔 When to Use?

### ✅ Good for
1. **Readiness**: apps that take time to boot (e.g. GitLab: ready only when `/users/sign_in` answers), so no traffic hits them too early.
2. **Liveness**: apps that can hang without crashing (deadlock), so K8s restarts them.

### ❌ Bad for
- **Liveness that checks a dependency** (DB) → a DB outage restarts every pod in a loop
- **Liveness without enough initial delay** → killed while still booting

---

## 📚 Key Concepts

### 1. Readiness vs liveness vs rollout

| | Fails → | Effect |
|---|---|---|
| Readiness | removed from Service endpoints | no traffic, pod keeps running |
| Liveness | container killed + restarted | RESTARTS climbs, CrashLoopBackOff |
| Rolling update | waits for readiness only | new pod never Ready = rollout stuck, old pods stay |

**Running ≠ Ready**: Running = the container process is up; Ready = readiness passes.

---

### 2. Broken image vs broken liveness

**My understanding**:
Broken image → the new pod never becomes Ready → old pods stay → **prod protected**. Broken liveness → the pod becomes Ready, then gets killed in a loop → old pods are already gone → **prod down**.

---

### 3. CrashLoopBackOff

**My understanding**:
After each crash, K8s waits longer before restarting (10s, 20s, 40s... up to 5 min). The outage gets worse on its own. `logs --previous` = app crash; `describe` showing "Liveness probe failed" = killed by K8s.

---

## 💻 Minimal Example

### Context
An HTTP app listening on 8080.

### Code
```yaml
readinessProbe:
  httpGet:
    path: /
    port: 8080             # the port the app listens on (= containerPort)
  periodSeconds: 5
livenessProbe:
  httpGet:
    path: /
    port: 8080
  initialDelaySeconds: 10  # let it boot before judging
  periodSeconds: 5
  failureThreshold: 3      # 3 failures in a row = restart
```

```bash
kubectl get pods -w                         # live: Running → CrashLoopBackOff
kubectl describe pod <pod> | grep -i probe  # "Liveness probe failed: ... connection refused"
```

---

## ⚠️ Pitfalls Experienced

### Pitfall 1: liveness on the wrong port (Game Day #4)

**Symptom**: pods Ready then restarted in a loop, CrashLoopBackOff, intermittent errors then outage.

**What I did wrong**: `livenessProbe.httpGet.port: 8081` while the app listens on 8080.

**Solution**: probe port = containerPort, fixed in git.

**Time wasted**: 22 min
**Lesson**: CrashLoopBackOff with empty app logs → read `describe` events before suspecting the app.

---

## 🧠 Retrieval Practice

<details>
<summary><strong>Q1:</strong> Readiness fails: is the pod killed?</summary>

**Answer**: No. It's removed from the Service endpoints (no traffic) and keeps running.
</details>

<details>
<summary><strong>Q2:</strong> Why is a broken liveness worse than a broken image during a rollout?</summary>

**Answer**: A broken image never becomes Ready, so old pods stay. A broken liveness passes readiness, the rollout replaces the old pods, then the new ones get killed in a loop.
</details>

<details>
<summary><strong>Q3:</strong> Who sends the probe?</summary>

**Answer**: The kubelet on the pod's node, at each `periodSeconds` (HTTP, TCP or exec), not a network ping.
</details>

---

## 📊 Stats

```yaml
Total time: 4h
Mastery check: not yet
Used in: [[2026-10-iot-kubernetes-gitops]]
```

**Sources**: [Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

---

**Last update**: 2026-12-03
**Next review**: 2027-01-03 (+1 month)

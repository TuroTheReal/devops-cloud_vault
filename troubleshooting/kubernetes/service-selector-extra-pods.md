---
tags:
  - troubleshooting
  - kubernetes
  - service
  - labels
  - status/documented
created: 2026-12-03
updated: 2026-12-03
severity: "🟠 High"
time-to-fix: 30min
---

# Service Selector Catches Extra Pods - Intermittent 502

**Tech entry (no clue yet? start there)**: [[KUBERNETES-TROUBLESHOOTING]]
**Related concept**: [[MOC-Kubernetes-Fundamentals]]
**Affected versions**: Kubernetes, any version

---

## 🔍 Symptom

> **A fraction of requests fail (502), the rest work. Refreshing "fixes" it.**

```bash
for i in $(seq 100); do curl -s -o /dev/null -w "%{http_code}\n" -H "Host: app2.com" <ip>; done | sort | uniq -c
#  74 200
#  26 502        ← ~1 request out of N endpoints

kubectl get endpoints app2
# 4 IPs while the Deployment has 3 replicas
```

**Common scenarios where this occurs**:
- A new workload (exporter, sidecar app, canary) copy-pasted with the same `app:` label
- Service selector too broad (one label only)

---

## 🎯 Root Cause

> A Service sends traffic to **every Ready pod whose labels include its selector** (subset match), whatever Deployment owns it.

**Why this happens**:
- The extra pod carries `app: app2` (+ other labels): it matches `selector: {app: app2}`
- The Service talks to it on `targetPort` (8080) while it listens on another port (80) → connection refused → 502
- Failure rate ≈ extra pods / total endpoints

---

## ✅ Quick Fix

### Solution 1 (Recommended): take the extra pods out of the selector

```bash
# In the extra workload's manifest: change its labels (template AND selector)
#   app: app2  →  app: app2-exporter

# Deployment spec.selector is IMMUTABLE → delete, then re-apply
kubectl delete deployment app2-exporter
kubectl apply -f <dir>

# Verify
kubectl get endpoints app2            # back to 1 IP per replica
```

**Explanation**: the selector defines which pods a Deployment owns; changing it would orphan pods, so the API refuses (`field is immutable`). With Argo CD, use the `Replace=true` sync option on that resource.

---

### Solution 2: make the Service selector more specific

```bash
# Service selector:  app: app2  +  component: web
# and add component: web to the web pods' template labels
```

**When to use**: several workloads legitimately share the `app` label (frontend, exporter, worker...).

---

## 🔬 Diagnosis Steps

```bash
# 1. Quantify: intermittent failure rate
for i in $(seq 100); do curl -s -o /dev/null -w "%{http_code}\n" -H "Host: <x>" <ip>; done | sort | uniq -c

# 2. Endpoints vs replicas
kubectl get endpoints <svc>
kubectl get deploy

# 3. Who else matches the selector?
kubectl get pods -o wide --show-labels
```

---

## 🛡️ Prevention

**Best practices**:
- Service selectors with at least two labels (`app` + `component`, or `app.kubernetes.io/*`)
- Review labels on every new Deployment (copy-paste is the usual source)
- Post-deploy smoke test that loops (catches partial failures) and checks the body, not only the status code

---

## 🔗 Related Issues

- [[KUBERNETES-TROUBLESHOOTING]] - step 3: endpoints ≠ replicas

**For deep understanding**: See [[MOC-Kubernetes-Fundamentals]]

---

## 📊 Stats

```yaml
Encountered: 1 time (Game Day)
Last occurrence: 2026-12-03
Typical fix time: 30min
Projects affected: Kubernetes-GitOps_platform (P2, Game Day #3)
```

---

**Last update**: 2026-12-03

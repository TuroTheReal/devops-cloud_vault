---
tags:
  - concept
  - kubernetes
  - ingress
  - traefik
  - status/learning
created: 2026-12-03
difficulty: 3
time-to-learn: 5h
---

<!-- time-to-learn = the (Xh) shown for this concept in every MOC (keep them equal) -->

# Kubernetes - Ingress

**Prerequisites**: [[k8s-services]], [[traefik-integration]]
**Related to**: [[networking-fundamentals]], [[request-lifecycle-dns-tcp-tls-http]]

---

## 🎯 TL;DR (30 seconds)

An Ingress is a **sorting table for HTTP**: "Host site-a.com → Service site-a port 80". It does nothing by itself: an **Ingress controller** (Traefik, embedded in K3s) reads it and routes. One IP, many sites, chosen by the `Host` header.

**Analogy**: the maître d'hôtel (head waiter) at the restaurant door reads the name on the reservation (Host) and sends the guest to the right room (Service). No reservation = the default room.

---

## 🤔 When to Use?

### ✅ Good for
1. **Several HTTP apps on one IP/port 80**, by host or path (site-a.com, site-b.com, a default site).
2. **Friendly names without DNS setup** with nip.io (`gitlab.<ip>.nip.io` resolves to `<ip>`).

### ❌ Bad for
- **Non-HTTP traffic** (TCP/UDP) → Service LoadBalancer/NodePort

---

## 📚 Key Concepts

### 1. The chain

```
Ingress (host → svc:port) → Service (port → targetPort, selector) → Pod (labels, containerPort)
```

**My understanding**:
Debug outside → in and stop at the first broken hop. The Ingress backend points to the Service **name** and Service **port** (not targetPort).

---

### 2. Status codes tell which hop is broken

| Code | Meaning | Look at |
|---|---|---|
| 404 | no rule matches the Host/path | Ingress host (typo?) |
| 502 | a backend exists but refuses | targetPort, app down |
| 503 | no backend | selector, nothing Ready, replicas 0 |

---

### 3. Default rule hides failures

**My understanding**:
A rule without `host` catches everything else . A typo in a host then answers **200 with the wrong app**. Check the **content**, not only the code.

---

## 💻 Minimal Example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: sites
spec:
  rules:
  - host: site-a.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: site-a
            port:
              number: 80     # the Service "port:", not targetPort
  - http:                    # no host = default
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: default-site
            port:
              number: 80
```

```bash
curl -H "Host: site-a.com" <node-ip>                   # test a host without DNS
curl -s -H "Host: site-a.com" <node-ip> | grep site-a   # who answered?
kubectl logs -n kube-system deploy/traefik          # a rule is ignored? the controller says why
```

---

## ⚠️ Pitfalls Experienced

### Pitfall 1: host typo masked by the default route (Game Day #1)

**Symptom**: `app1.com` returns 200, but shows app3's page.

**What I did wrong**: `host: appl.com` (letter l instead of 1).

**Solution**: fix the host; verify with `grep` on the content.

**Lesson**: 200 ≠ OK when a default route exists.

---

## 🧠 Retrieval Practice

<details>
<summary><strong>Q1:</strong> Why does an Ingress need a controller?</summary>

**Answer**: The Ingress is only a declaration; the controller (Traefik in K3s) reads it and actually routes traffic.
</details>

<details>
<summary><strong>Q2:</strong> 404 vs 503 from Traefik?</summary>

**Answer**: 404 = no matching rule (host/path). 503 = a rule matches but the Service has no Ready endpoint.
</details>

<details>
<summary><strong>Q3:</strong> Why nip.io instead of /etc/hosts?</summary>

**Answer**: Public wildcard DNS (`x.<ip>.nip.io` → `<ip>`): no root needed, nothing to configure on each machine.
</details>

---

## 📊 Stats

```yaml
Total time: 5h
Mastery check: not yet
Used in: [[2026-10-iot-kubernetes-gitops]]
```

**Sources**: [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [K3s Traefik](https://docs.k3s.io/networking/networking-services#traefik-ingress-controller)

---

**Last update**: 2026-12-03
**Next review**: 2027-01-03 (+1 month)

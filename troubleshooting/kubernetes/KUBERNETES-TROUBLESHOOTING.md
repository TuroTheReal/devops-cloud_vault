---
tags:
  - troubleshooting
  - kubernetes
  - incident-response
  - index
created: 2026-12-02
updated: 2026-12-04
---

# Kubernetes Troubleshooting - Start Here

> Where to start debugging Kubernetes when you have no clue yet.
> Step numbers = the general flow in [[TROUBLESHOOTING]]. Specific incidents live next to this file.

**Related**: [[MOC-Kubernetes-Fundamentals]] · [[kubectl-commands]]

---

## 0. Monitoring first (if any)

Alerts, dashboards, centralized logs (logs of killed pods survive there, `--previous` only keeps the last one). Since when? What scope? What changed just before? See [[TROUBLESHOOTING]] step 0bis and [[MOC-Monitoring-Observability]].

## 1. What changed, and when?

```bash
kubectl rollout history deploy/<name>                           # deployment revisions
kubectl rollout status deploy/<name>                            # stuck? new pods never Ready = old version still served
kubectl get rs -o wide                                          # one ReplicaSet per version: image + READY of each
kubectl get rs,pods -A --sort-by=.metadata.creationTimestamp    # newest last = recent deploy/restart
kubectl get <kind> <name> -o yaml --show-managed-fields         # who modified it (kubectl, argocd...) and when
kubectl apply -f <dir>                                          # if you deploy: configured = changed, unchanged = same
kubectl get applications -A                                     # GitOps: Synced/Healthy? Unknown = can't read git, OutOfSync/Missing = can't apply
```

Also: config history (VCS/PRs), deploy history (CI/CD, Argo CD sync history).

## 2. Big picture

```bash
kubectl get nodes -o wide          # all Ready? right INTERNAL-IP?
kubectl get pods -A                # anything not Running/Completed? RESTARTS climbing?
kubectl get pods -w                # live transitions (Running → CrashLoopBackOff...), Ctrl+C to stop
```

## 3. Follow the request, outside → in. Stop at the first broken hop.

```bash
curl -v -H "Host: <x>" <ip>        # refused/timeout = network/proxy | 404 = no rule | 502 = backend refuses (wrong port, app down) | 503 = no backend (selector, not Ready, replicas 0)
kubectl get ingress                # host, service, port as expected?
kubectl get endpoints <svc>        # empty = selector/labels or pod not Ready | count = replicas? | IP:port listed = port must match the app's port
kubectl get pods --show-labels     # endpoints ≠ replicas: who else matches the Service selector?
kubectl describe pod <pod>         # Events: where does Scheduled→Pulled→Started stop?
kubectl logs <pod> [--previous]    # what the app says (empty if never Started → read events)
kubectl logs -n kube-system deploy/traefik   # an object 'does nothing' (rule ignored)? its controller says why
kubectl describe application <app> -n argocd # app not updated? Conditions / Sync Result say why (path, namespace...)
```

**Verify by measuring, not by eye:**

```bash
for i in $(seq 20); do curl -s -o /dev/null -w "%{http_code}\n" -H "Host: <x>" <ip>; done | sort | uniq -c   # intermittent? quantify first
curl -s -H "Host: <x>" <ip> | grep <expected>                                                          # 200 ≠ OK: who answered? (a default route also says 200)
```

```
Ingress (host → svc:port) → Service (port → targetPort, selector) → Pod (labels, containerPort)
```

**Pod status**: Pending = scheduling/volume | ImagePullBackOff = image | CrashLoopBackOff = app crash (`logs --previous`) or liveness kill (`describe`: "failed liveness probe") | Running not Ready = probe

## 4. Events

```bash
kubectl get events -A --sort-by=.lastTimestamp   # keep: COUNT rising, LAST SEEN recent, or matches symptom start
```

Startup warnings that resolved (FailedMount, probe failed at boot) are noise.

## 5-6. Fix and verify

```bash
kubectl get <kind> <name> -o yaml  # real state, not what you think you applied
kubectl apply -f <dir>             # after fixing in the source of truth
```

Fix in git, not with `kubectl edit` only (drift; Argo CD selfHeal reverts it).

---

## Specific incidents

- [[service-selector-extra-pods]] - Intermittent 502: the Service selector also catches another workload's pods

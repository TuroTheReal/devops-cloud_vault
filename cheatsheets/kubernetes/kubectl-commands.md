---
tags:
  - cheatsheet
  - kubernetes
  - kubectl
  - k3d
  - argocd
created: 2026-12-03
---

# kubectl - Cheatsheet

**Official docs**: https://kubernetes.io/docs/reference/kubectl/
**Related concepts**: [[k8s-architecture]], [[k8s-namespaces]], [[k8s-controllers]], [[k8s-probes]], [[k8s-services]], [[k8s-ingress]], [[gitops-principles]]

---

## 📚 Table of Contents

1. [Quick Start](#-quick-start)
2. [Reading Objects](#-reading-objects)
3. [Applying Changes](#-applying-changes)
4. [Workloads & Rollouts](#-workloads--rollouts)
5. [Networking](#-networking)
6. [Argo CD](#-argo-cd)
7. [k3d](#-k3d)
8. [Useful One-Liners](#-useful-one-liners)

---

## 🚀 Quick Start

```bash
# Install kubectl (Linux)
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl

kubectl get nodes -o wide          # cluster up? nodes Ready, right IP
kubectl get pods -A                # everything, all namespaces
kubectl apply -f <file|dir>        # send desired state
kubectl describe <kind> <name>     # details + events
kubectl logs <pod>                 # app output
```

---

## 🔎 Reading Objects

```bash
kubectl get <kind>                       # list (pods, svc, ingress, rs, ns...)
kubectl get <kind> -n <ns>               # in a namespace (default: "default")
kubectl get <kind> -A                    # all namespaces
kubectl get <kind> -o wide               # more columns (IP, node, image)
kubectl get <kind> <name> -o yaml        # real stored object (check a field's true value)
kubectl get all -n <ns>                  # pods + services + deployments + rs
kubectl get pods -w                      # watch live transitions, Ctrl+C to stop
kubectl get pods --show-labels           # labels (who matches a selector?)
kubectl describe <kind> <name>           # readable details + Events at the bottom
kubectl get events -A --sort-by=.lastTimestamp   # newest last
kubectl api-resources --namespaced=false # kinds without namespace (nodes, pv, crd...)
kubectl get crd                          # kinds added by tools (argoproj.io...)
```

`get` = which one is red; `describe` = why; `-o yaml` = exact value.

---

## 📦 Applying Changes

```bash
kubectl apply -f <file|dir>              # create or update (configured / unchanged)
kubectl delete -f <file>                 # delete what the file created
kubectl create namespace <ns>            # one-shot create
kubectl create ns <ns> --dry-run=client -o yaml | kubectl apply -f -   # idempotent create
kubectl get ns <ns> >/dev/null 2>&1 || kubectl create ns <ns>          # idempotent (script)
kubectl wait --for=condition=available deployment --all -n <ns> --timeout=300s
```

---

## 🔁 Workloads & Rollouts

```bash
kubectl rollout status deploy/<name>     # stuck = new pods never Ready
kubectl rollout history deploy/<name>    # revisions
kubectl rollout undo deploy/<name>       # previous revision (mitigation)
kubectl get rs -o wide                   # one ReplicaSet per version: image + READY
kubectl scale deploy/<name> --replicas=3 # reverted by Argo selfHeal: change git instead
kubectl logs <pod> --previous            # logs of the crashed container
kubectl logs -n kube-system deploy/traefik   # a controller's logs
kubectl exec -it <pod> -- sh             # shell inside a container
kubectl exec -n gitlab deploy/gitlab -- grep 'Password:' /etc/gitlab/initial_root_password
```

---

## 🌐 Networking

```bash
kubectl get svc -n <ns>                  # type, ClusterIP, EXTERNAL-IP, ports
kubectl get endpoints <svc>              # Ready pod IP:port behind a Service
kubectl get ingress -A                   # hosts → services
kubectl port-forward svc/<svc> -n <ns> <local>:<svc-port> --address 0.0.0.0   # reach a ClusterIP Service
curl -H "Host: app1.com" <ip>            # test an Ingress host without DNS
```

---

## 🐙 Argo CD

```bash
kubectl get applications -A                                  # Sync / Health
kubectl describe application <app> -n argocd                 # Conditions, Sync Result: why
kubectl get application <app> -n argocd -o jsonpath='{.status.operationState.message}{"\n"}'
kubectl annotate application <app> -n argocd argocd.argoproj.io/refresh=hard --overwrite   # re-read git now
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
kubectl port-forward svc/argocd-server -n argocd 8080:443 --address 0.0.0.0   # UI on https://<vm-ip>:8080
```

---

## 🧊 k3d

```bash
k3d cluster create <name> -p "8888:8888@loadbalancer"   # publish a port through the serverlb
k3d cluster create <name> --agents 2                    # + worker nodes
k3d cluster list
k3d cluster delete <name>
sg docker -c '<cmd>'                                    # use the docker group right after usermod (script)
```

---

## 🎯 Useful One-Liners

```bash
# Intermittent? quantify status codes
for i in $(seq 20); do curl -s -o /dev/null -w "%{http_code}\n" -H "Host: <x>" <ip>; done | sort | uniq -c

# 200 is not OK: who answered?
curl -s -H "Host: <x>" <ip> | grep <expected>

# Resources tracked by an Argo Application (kind/namespace/name status)
kubectl get application <app> -n argocd -o jsonpath='{range .status.resources[*]}{.kind}/{.namespace}/{.name} {.status}{"\n"}{end}'
```

---

## 🆘 Troubleshooting

**Debugging Kubernetes?** Start at [[KUBERNETES-TROUBLESHOOTING]].

---

## 💡 Personal Notes

**Mistakes made**:
- **`get application app` → NotFound** → Fix: `-n argocd` (the namespace is the first column of `-A` outputs)
- **`-n dev` on nodes** → nodes have no namespace, the flag is ignored
- **Pasted a block with a `# edit the file` line** → the shell ignores comments; read each command's output

---

**Last update**: 2026-12-03
**Tool version**: kubectl v1.35 (k3s v1.35.5+k3s1)

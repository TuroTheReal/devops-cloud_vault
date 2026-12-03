---
tags:
  - concept
  - kubernetes
  - k3s
  - k3d
  - status/learning
created: 2026-12-03
difficulty: 3
time-to-learn: 6h
---

<!-- time-to-learn = the (Xh) shown for this concept in every MOC (keep them equal) -->

# Kubernetes - Architecture (K3s / K3d)

**Prerequisites**: [[docker-why-containers]], [[docker-swarm-basics]], [[networking-fundamentals]]
**Related to**: [[k8s-controllers]], [[k8s-namespaces]], [[gitops-principles]]

---

## 🎯 TL;DR (30 seconds)

A cluster = a **control plane** (the brain: API server, scheduler, controllers, etcd) + **nodes** (machines that run pods). You never talk to nodes: you send a desired state to the API (`kubectl apply`), and controllers make reality match it. K3s = a light K8s in one binary; K3d = K3s run inside Docker containers.

**Analogy**: a restaurant. The control plane is the head chef who reads orders and assigns work, nodes are the kitchen stations, pods are the cooks. You hand an order to the head chef, never to a cook.

---

## 🤔 When to Use?

### ✅ Good for
1. **K3s on VMs/servers**: real multi-node cluster with real networking (P1/P2 style, edge, homelab).
2. **K3d**: disposable local or CI cluster in seconds (P3 style), one command to create, one to delete.

### ❌ Bad for
- **A single container on one host** → plain Docker or Compose ([[docker-compose-basics]])
- **K3d in production** → nodes are containers on one host: no real HA

---

## 📚 Key Concepts

### 1. Control plane vs nodes

**My understanding**:
The control plane (K3s `server`) stores the desired state and decides. Each node runs a **kubelet** (starts the containers through containerd) and joins the cluster with a token. A K3s `agent` = a worker. One machine can be server AND worker (single-node cluster).

**Why important**:
"Kubernetes decides, containerd executes": when a pod is stuck, you check who failed (scheduling = control plane, image pull/start = node).

**Mental model** (Swarm bridge):
| Swarm | Kubernetes |
|---|---|
| manager / worker | control plane (server) / node (agent) |
| `docker service` | Deployment |
| task | pod |

---

### 2. Desired state + controllers (+ CRDs)

**My understanding**:
Every object (`kind:`) has a **controller** watching it in a loop: compare desired vs real, fix the gap. Deployment controller → pods; Argo CD application-controller → the `Application` kind. A **CRD** (Custom Resource Definition) adds a new `kind` to the API: after installing Argo CD, `kubectl get applications` works like `kubectl get pods`.

**Why important**:
An object that "does nothing" = its controller is down, or refuses it. Its `describe` / status says why.

---

### 3. K3d = nodes are containers, ports go through the serverlb

**My understanding**:
`k3d cluster create iot` creates Docker containers: `k3d-iot-server-0` (the node) and `k3d-iot-serverlb` (an nginx in front). Agents only with `--agents N`; `--servers 3` = HA control plane (odd number). `-p "HOST:CONTAINER@NODEFILTER"` always publishes through the serverlb; the nodefilter (`@loadbalancer`, `@server:0`, `@agent:*`) only chooses which nodes it forwards to.

**Why important**:
Two doors are needed: `-p 8888:8888` (VM → cluster) AND a Service that listens on 8888 inside (cluster → app). One without the other = no answer.

---

## 💻 Minimal Example

### Context
IoT P3: a disposable cluster in a VM, port 8888 reachable from the VM.

### Code
```bash
k3d cluster create iot -p "8888:8888@loadbalancer"   # serverlb publishes 8888 on the VM
docker ps --format '{{.Names}}'                      # k3d-iot-server-0, k3d-iot-serverlb
kubectl get nodes -o wide                            # 1 node, Ready, control-plane
kubectl get crd | grep argoproj                      # kinds added by Argo CD
```

P1 equivalent (K3s on 2 VMs, real network): `INSTALL_K3S_EXEC="server --node-ip=192.168.56.110 --flannel-iface=eth1"` on the server, agent joins with the token from `/var/lib/rancher/k3s/server/node-token`.

**Output**: a cluster that answers `kubectl`, with Traefik and klipper (svclb) already embedded by K3s.

---

## ⚠️ Pitfalls Experienced

### Pitfall 1: K3s uses the wrong network card

**Symptom**: nodes join but pods on different nodes can't talk; `kubectl get nodes -o wide` shows `10.0.2.15` (NAT) as INTERNAL-IP.

**What I did wrong**: no `--node-ip` / `--flannel-iface` → K3s picks eth0 (NAT, same IP on every VM).

**Solution**: `--node-ip=192.168.56.110 --flannel-iface=eth1` (the private network).

**Lesson**: on Vagrant VMs, always pin K3s to the private interface.

---

### Pitfall 2: nested virtualization on 42 workstations

**Symptom**: host freeze or nested VM kernel panic at boot.

**Solution**: P1/P2 directly on the PC with VirtualBox; P3/bonus inside one Vagrant VM with K3d (containers, no nested VM).

**Lesson**: K3d avoids nested virtualization entirely: nodes are containers.

---

## 🧠 Retrieval Practice

<details>
<summary><strong>Q1:</strong> Who decides and who executes when you apply a Deployment?</summary>

**Answer**: The control plane (API server stores it, controllers + scheduler decide where pods go); the kubelet on the node starts the containers through containerd.
</details>

<details>
<summary><strong>Q2:</strong> What does a CRD change, concretely?</summary>

**Answer**: It adds a new `kind` to the API (e.g. Argo CD's `Application`), so kubectl can get/describe it; a controller (here Argo's) gives it behavior.
</details>

<details>
<summary><strong>Q3:</strong> `-p 8888:8888@server:0` vs `@loadbalancer`: does traffic skip the serverlb?</summary>

**Answer**: No. The port is always published by the serverlb container; the nodefilter only chooses which nodes it forwards to.
</details>

---

## 📊 Stats

```yaml
Total time: 6h
Mastery check: not yet
Used in: [[2026-10-iot-kubernetes-gitops]]
```

**Sources**: [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/) · [K3s docs](https://docs.k3s.io/) · [k3d docs](https://k3d.io/)

---

**Last update**: 2026-12-03
**Next review**: 2027-01-03 (+1 month)

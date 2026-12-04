---
tags:
  - index
---

# CONCEPTS

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen.svg"/>
  <img src="https://img.shields.io/badge/Updated-2026--12-blue.svg"/>
  <img src="https://img.shields.io/badge/Documents-51-purple.svg"/>
</p>

<p align="center">
  <i>Deep understanding of DevOps and Cloud technologies - the "why" behind the tools</i>
</p>

---

## 📑 Table of Contents

- [📌 About](#-about)
- [📁 Content Structure](#-content-structure)
- [🚀 Quick Start](#-quick-start)
- [📂 Categories](#-categories)
- [📖 Usage Guide](#-usage-guide)
- [✅ Best Practices](#-best-practices)
- [🔗 Related Resources](#-related-resources)

---

## 📌 About

**Concepts** contains in-depth explanations of fundamental DevOps and Cloud technologies. Focus on theoretical knowledge - understanding how things work internally.

### Purpose

- Deep understanding, not just commands
- Mental models for decision making
- Interview preparation
- Avoid common pitfalls

### Scope

| Included | Not Included |
|----------|--------------|
| How things work | Quick command reference |
| Why to use them | Project-specific context |
| When to apply | Date-stamped learnings |

---

## 📁 Content Structure

```
concepts/
├── docker/           # 11 concepts
├── kubernetes/       # 6 concepts
├── cloudflare/       # 5 concepts
├── cloud/            # 2 concepts
├── linux/            # 5 concepts
├── monitoring/       # 5 concepts
├── terraform/        # 3 concepts
├── terramate/        # 1 concept
├── networking/       # 4 concepts
├── git/              # 2 concepts
├── aws/              # 2 concepts
├── ansible/          # 1 concept
├── traefik/          # 1 concept
├── deployment/       # 1 concept
├── ci-cd/            # 2 concepts
└── README.md
```

### Organization

| Folder | Contains |
|--------|----------|
| `docker/` | Containerization, Swarm, Compose |
| `kubernetes/` | Architecture, workloads, Services, Ingress |
| `linux/` | Security, SSH, Firewall, Systemd |
| `monitoring/` | Prometheus, Grafana, Loki, ELK |
| `git/` | Fundamentals, Semantic versioning |
| `networking/` | TCP/IP, DNS fundamentals |

---

## 🚀 Quick Start

### Learning Path

```mermaid
graph LR
    A[1. Docker] --> B[2. Linux]
    B --> C[3. Networking]
    C --> D[4. Cloud/IaC]
```

### By Level

| Level | Start Here | Goal |
|-------|------------|------|
| Beginner | [[docker-why-containers]] | Understand containerization |
| Intermediate | [[terraform-fundamentals]] | Master IaC |
| Advanced | [[docker-swarm-basics]] | Orchestration |

---

## 📂 Categories

### 🐳 Docker (11)

**Focus**: Containerization fundamentals

| Document | Description | Status |
|----------|-------------|--------|
| [[docker-why-containers]] | Why use containers | ✅ |
| [[docker-containers-lifecycle]] | Container lifecycle | ✅ |
| [[docker-images-layers]] | Image layers | ✅ |
| [[docker-volumes-persistence]] | Data persistence | ✅ |
| [[docker-network-isolation]] | Network isolation | ✅ |
| [[docker-compose-basics]] | Compose fundamentals | ✅ |
| [[docker-compose-healthchecks]] | Healthchecks | ✅ |
| [[docker-swarm-basics]] | Swarm introduction | ✅ |
| [[docker-swarm-overlay-networks]] | Overlay networks | ✅ |
| [[docker-swarm-deployment-strategies]] | Deployment strategies | ✅ |
| [[docker-backup-strategies]] | Backup strategies | ✅ |

**Prerequisites**: Basic Linux

---

### ☸️ Kubernetes (6)

**Focus**: Cluster, workloads, networking

| Document | Description | Status |
|----------|-------------|--------|
| [[k8s-architecture]] | Control plane, nodes, CRDs, K3s/K3d | 🚧 |
| [[k8s-namespaces]] | Logical folders, DNS, scope | 🚧 |
| [[k8s-controllers]] | Deployment, ReplicaSet, rollouts | 🚧 |
| [[k8s-probes]] | Readiness, liveness, CrashLoopBackOff | 🚧 |
| [[k8s-services]] | Selector, ports, endpoints, types | 🚧 |
| [[k8s-ingress]] | Host routing, Traefik, 404/502/503 | 🚧 |

**Prerequisites**: [[MOC-Docker-Production]]

---

### 🐧 Linux (5)

**Focus**: System administration and security

| Document | Description | Status |
|----------|-------------|--------|
| [[linux-basics]] | Linux fundamentals | ✅ |
| [[linux-ssh-hardening]] | SSH security | ✅ |
| [[linux-firewall-ufw]] | UFW firewall | ✅ |
| [[linux-fail2ban]] | Intrusion prevention | ✅ |
| [[linux-systemd-socket]] | Systemd sockets | ✅ |

---

### 📊 Monitoring (5)

**Focus**: Observability stack

| Document | Description | Status |
|----------|-------------|--------|
| [[prometheus-grafana-basics]] | Metrics basics | ✅ |
| [[loki-alloy-basics]] | Log aggregation | ✅ |
| [[golden-signals-slo]] | Golden signals, SLO | ✅ |
| [[alerting-best-practices]] | Alert design | ✅ |
| [[elk-stack-basics]] | ELK stack | ✅ |

---

### 🔀 Git (2)

**Focus**: Version control

| Document | Description | Status |
|----------|-------------|--------|
| [[git-github-fundamentals]] | Git & GitHub basics | ✅ |
| [[git-semantic-versioning]] | SemVer | ✅ |

---

### 🌐 Networking (4)

**Focus**: Network fundamentals

| Document | Description | Status |
|----------|-------------|--------|
| [[networking-fundamentals]] | TCP/IP, DNS, OSI | ✅ |
| [[dns-resolution-and-domain-ownership]] | Registry/registrar, resolver walk, TTL | 🚧 |
| [[request-lifecycle-dns-tcp-tls-http]] | TCP, TLS, HTTP, where encryption starts | 🚧 |
| [[first-party-tagging-edge-gateway]] | First-party tagging via edge rewrite | 🚧 |

---

### ☁️ AWS / Terraform / Ansible

**Focus**: Cloud and IaC concepts

| Document | Description | Status |
|----------|-------------|--------|
| [[aws-fundamentals]] | AWS basics | ✅ |
| [[aws-cloud-practitioner-clf-c02]] | CLF-C02 key concepts cheat sheet | ✅ |
| [[terraform-fundamentals]] | IaC workflow | ✅ |
| [[terraform-ignore-changes-partial-ownership]] | Partial resource ownership | 🚧 |
| [[terraform-reconcile-manual-drift]] | Cutover → align → decommission | 🚧 |
| [[ansible-fundamentals]] | Configuration mgmt | ✅ |

---

### 🧩 Terramate (1)

**Focus**: Terraform stack orchestration

| Document | Description | Status |
|----------|-------------|--------|
| [[terramate]] | Stacks, code-gen, change detection | 🚧 |

---

### 🔄 Traefik (1)

**Focus**: Reverse proxy

| Document | Description | Status |
|----------|-------------|--------|
| [[traefik-integration]] | Traefik setup | ✅ |

---

### ☁️ Cloud (2)

**Focus**: Cloud service models and edge compute fundamentals (provider-agnostic)

| Document | Description | Status |
|----------|-------------|--------|
| [[cloud-fundamentals]] | Compute/storage, IaaS/PaaS/SaaS | 🚧 |
| [[edge-computing-fundamentals]] | Edge vs origin, CDN, serverless edge | 🚧 |

---

### 🌩️ Cloudflare (5)

**Focus**: Edge compute, Workers routing, DNS

| Document | Description | Status |
|----------|-------------|--------|
| [[cloudflare-custom-domain-vs-route]] | Custom Domain vs Route (Worker as origin) | 🚧 |
| [[cloudflare-origin-rules]] | Origin rewrites per path | 🚧 |
| [[cloudflare-dns-proxied-records-and-placeholders]] | Proxied records, placeholders | 🚧 |
| [[cloudflare-request-traffic-sequence]] | Product order of operations | 🚧 |
| [[cloudflare-workers-vs-pages]] | Edge compute models | 🚧 |

---

### 🚀 Deployment (1)

**Focus**: Release / cutover strategies

| Document | Description | Status |
|----------|-------------|--------|
| [[deployment-strategies]] | Big-bang, rolling, blue-green, canary | 🚧 |

---

### 🔁 CI/CD (2)

**Focus**: Build/test/deploy automation

| Document | Description | Status |
|----------|-------------|--------|
| [[ci-cd-basics]] | CI vs CD, pipeline stages, gates | 🚧 |
| [[gitops-principles]] | Pull vs push, Argo CD, prune/selfHeal | 🚧 |

---

## 📖 Usage Guide

### Navigation

- **By Topic**: Browse category folders
- **By Search**: Use `Ctrl+P` in Obsidian
- **By Links**: Follow `[[wikilinks]]`

### Conventions

| Type | Format | Example |
|------|--------|---------|
| Files | `topic-name.md` | `docker-networks.md` |
| Folders | `technology/` | `docker/` |
| Links | `[[file-name]]` | `[[docker-networks]]` |

### Status Legend

```
✅ Complete    - Ready to use
🚧 In Progress - Being written
📝 Planned     - Scheduled
🔄 Review      - Needs update
```

---

## ✅ Best Practices

### Writing Standards

- **Clarity**: Explain in your own words
- **Structure**: TL;DR, concepts, examples, pitfalls
- **Links**: Cross-reference related concepts
- **Sources**: Cite official documentation

### Contributing

1. Use template from `meta/templates/concept.md`
2. Write in your own words (no copy-paste)
3. Include real examples
4. Add to category table above

### Quality Checklist

```
□ Clear explanation
□ Real examples included
□ Common pitfalls documented
□ Related concepts linked
```

---

## 🔗 Related Resources

### Internal

- [[CHEATSHEETS]] - Quick command reference
- [[PROJECTS]] - Apply concepts in practice
- [[TROUBLESHOOTING]] - Debug with understanding

### External

- [Docker Docs](https://docs.docker.com/)
- [Terraform Docs](https://terraform.io/docs/)
- [AWS Docs](https://docs.aws.amazon.com/)

---

## 📊 Stats

- **Documents**: 51
- **Categories**: 15
- **Last Updated**: 2026-12-04
- **Completion**: 100%

---

<p align="center">
  Part of <a href="../README.md">DevOps Cloud Vault</a>
</p>

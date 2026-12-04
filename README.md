---
tags:
  - readme
---

# DEVOPS CLOUD VAULT

<p align="center">
  <img src="https://img.shields.io/badge/DevOps-Learning-blue.svg"/>
  <img src="https://img.shields.io/badge/Cloud-AWS%20%7C%20Azure%20%7C%20GCP-orange.svg"/>
  <img src="https://img.shields.io/badge/Status-Active-success.svg"/>
  <img src="https://img.shields.io/badge/License-CC%20BY%204.0-yellow.svg"/>
</p>

<p align="center">
  <i>A comprehensive knowledge vault for DevOps and Cloud technologies - from fundamentals to production-ready skills</i>
</p>

<p align="center">
  aliases: [devops-cloud-vault]
</p>

---

## Table of Contents
- [About](#about)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Learning Paths](#learning-paths)
- [Technologies Covered](#technologies-covered)
- [How to Use This Vault](#how-to-use-this-vault)
- [Learning Philosophy](#learning-philosophy)
- [Progress Tracking](#progress-tracking)
- [Coming Next](#coming-next)
- [Statistics](#statistics)
- [Resources](#resources)
- [📝 Related Articles](#-related-articles)
- [Contact](#contact)

## About

**DevOps Cloud Vault** is a personal knowledge base for mastering DevOps and Cloud technologies. This repository serves as a structured learning environment combining theory, practice, and real-world problem-solving.

> **Note**: Personal learning notes written in my own words — for my own understanding and skill traceability, not as a tutorial for others. Public for transparency. Feel free to reuse or adapt, but don't expect polished pedagogy: it's how *I* understood things, not necessarily the canonical way to explain them.

### Why This Vault?

In the rapidly evolving DevOps landscape, having organized, searchable, and actionable knowledge is crucial. This vault provides:

- **📚 Structured Learning**: Organized by concepts, tools, and difficulty levels
- **⚡ Quick Reference**: Cheatsheets for instant command lookup
- **🛠️ Hands-On Practice**: Real projects to build portfolio-worthy work
- **🔧 Problem Solving**: Troubleshooting guides for common issues
- **📈 Progress Tracking**: Document learning journey and retention
- **🎯 Career Ready**: Skills aligned with industry requirements

**Target Audience:**
- DevOps engineers building foundational knowledge
- System administrators transitioning to cloud
- Developers adopting DevOps practices
- Students preparing for cloud certifications
- Teams building shared knowledge bases

## Repository Structure

```
devops-cloud_vault/
│
├── 📖 cheatsheets/           # Quick reference cheatsheets/guides
│   ├── ansible/              # Ansible commands
│   ├── aws/                  # AWS CLI commands
│   ├── cloudflare/           # Cloudflare API (Workers, routes, DNS)
│   ├── docker/               # Docker, Compose, Swarm
│   ├── github/               # Git & GitHub
│   ├── kubernetes/           # kubectl, Argo CD, k3d
│   ├── linux/                # Linux basics & security
│   ├── loki/                 # Loki log aggregation
│   ├── prometheus/           # Prometheus metrics
│   ├── taskfile/             # Task automation
│   ├── terraform/            # Terraform commands
│   └── traefik/              # Reverse proxy
│
├── 💡 concepts/              # Deep dives and theory
│   ├── ansible/              # Configuration management
│   ├── aws/                  # AWS fundamentals + Cloud Practitioner CLF-C02
│   ├── cloud/                # Cloud + edge computing fundamentals (2 concepts)
│   ├── cloudflare/           # Workers vs Pages, Custom Domain vs Route, Origin Rules, DNS (5 concepts)
│   ├── docker/               # 11 concepts (containers, networks, swarm, backup)
│   ├── git/                  # 2 concepts (fundamentals, semantic versioning)
│   ├── kubernetes/           # 6 concepts (architecture, namespaces, controllers, probes, services, ingress)
│   ├── linux/                # Security, firewall (5 concepts)
│   ├── monitoring/           # Observability (5 concepts: Prometheus, Grafana, Loki, ELK, golden signals)
│   ├── ci-cd/                # CI/CD basics + GitOps principles (2 concepts)
│   ├── deployment/           # release / cutover strategies (blue-green, canary)
│   ├── networking/           # Fundamentals, OSI, ICMP, DNS ownership, request lifecycle + first-party edge tagging (4 concepts)
│   ├── terraform/            # IaC provisioning, ignore_changes, drift reconcile (3 concepts)
│   ├── terramate/            # Terraform stack orchestration (1 concept)
│   └── traefik/              # Reverse proxy concepts
│
├── 🚀 projects/              # Real-world learning reports
│   ├── 2024-11-ft-ping-traceroute/      # Network programming (C, ICMP)
│   ├── 2024-07-transcendence-monitoring/# Observability (ELK, Prometheus, Grafana)
│   ├── 2025-01-aws-terraform-ansible/   # IaC WordPress deployment on AWS
│   ├── 2025-12-glasck-deployment/       # Docker Swarm production deployment
│   ├── 2025-12-vps-hetzner-init-setup/  # VPS setup & hardening
│   ├── 2026-07-cloudflare-pages-to-workers-migration/  # Pages→Workers edge migration
│   └── 2026-10-iot-kubernetes-gitops/   # K3s/K3d, Ingress, Argo CD GitOps (42 IoT)
│
├── 🗺️ MOCs/                   # Maps of Content (learning paths)
│   ├── MOC-Docker-Production.md         # Container orchestration
│   ├── MOC-Kubernetes-Fundamentals.md   # K8s cluster, workloads, networking, GitOps
│   ├── MOC-CICD-Pipeline.md             # Git, CI/CD, GitOps
│   ├── MOC-Linux-Security.md            # System hardening
│   ├── MOC-Networking-Fundamentals.md   # OSI, ICMP, Docker networks
│   ├── MOC-Monitoring-Observability.md  # Prometheus, Grafana, Loki
│   ├── MOC-Cloud-AWS.md                 # AWS cloud services
│   ├── MOC-Infrastructure-as-Code.md    # Terraform & Ansible
│   └── MOC-Cloudflare-Edge.md           # Workers, DNS, Origin Rules, cutover
│
├── 🔧 troubleshooting/       # Debug guides (7 entries, one UPPERCASE entry file per tech)
│   ├── kubernetes/           # K8s entry file (start here)
│   ├── docker/               # Docker issues & resolutions
│   ├── monitoring/           # Observability debug notes
│   └── cloudflare/           # Workers/DNS routing incident
│
└── 📋 meta/                  # Templates and guides
    ├── guides/               # Usage guides
    ├── templates/            # Document templates
    └── workflows/            # Learning workflows
```

### Section Overview

| Section | Purpose | Use When |
|---------|---------|----------|
| [**MOCs**](MOCs/) | Structured learning paths | Starting a new topic, need roadmap |
| [**Concepts**](concepts/) | Deep understanding | Learning how things work internally |
| [**Cheatsheets**](cheatsheets/) | Quick command reference | Need syntax fast, daily operations |
| [**Projects**](projects/) | Real-world learnings | Want to see practical applications |
| [**Meta**](meta/) | Templates & guides | Creating new content |

## Getting Started

### Choose Your Path

```bash
# New to DevOps / Starting with containers?
Start with: MOCs/MOC-Docker-Production.md
Then explore: concepts/docker/ + cheatsheets/docker/

# Want to understand networking?
Start with: MOCs/MOC-Networking-Fundamentals.md
Then explore: concepts/networking/ + projects/2024-11-ft-ping-traceroute/

# Moving from Docker to Kubernetes?
Start with: MOCs/MOC-Kubernetes-Fundamentals.md
Then explore: concepts/kubernetes/ + projects/2026-10-iot-kubernetes-gitops/

# Setting up a VPS / Linux hardening?
Start with: MOCs/MOC-Linux-Security.md
Then explore: concepts/linux/ + projects/2025-12-vps-hetzner-init-setup/

# Learning from real projects?
Browse: projects/ folder for real-world learning reports
```

### Clone and Explore

```bash
# Clone this repository
git clone https://github.com/TuroTheReal/devops-cloud_vault.git
cd devops-cloud_vault

# Explore structure
ls -la
tree -L 2  # if tree is installed

# Start with a cheatsheet
cat cheatsheets/docker/docker-commands.md

# Read a concept
cat concepts/docker/docker-why-containers.md
```

## Learning Paths

### 🐳 Path 1: Docker Production

**Goal**: Master containerization from basics to production

**Covered**:
- Docker fundamentals (containers, images, layers, volumes)
- Multi-container orchestration with Docker Compose
- Production clustering
- Overlay networks, service discovery, rolling updates
- Traefik reverse proxy with automatic SSL

**Estimated time**: 79h (see MOC)
**Projects**: [Glasck Deployment](projects/2025-12-glasck-deployment/2025-12-glasck-deployment.md), [Docker concepts](concepts/docker/)
**MOC**: [MOC-Docker-Production](MOCs/MOC-Docker-Production.md)

---

### 🌐 Path 2: Networking Fundamentals

**Goal**: Understand network protocols from Layer 3 to application layer

**Covered**:
- OSI Model (Layer 3, 4, 7)
- ICMP protocol implementation (ping, traceroute)
- TCP/IP, DNS, ports, firewalls
- Docker networking (bridge, overlay, service mesh)

**Estimated time**: 40h (see MOC)
**Projects**: [ft_ping & ft_traceroute](projects/2024-11-ft-ping-traceroute/2024-11-ft-ping-traceroute.md)
**MOC**: [MOC-Networking-Fundamentals](MOCs/MOC-Networking-Fundamentals.md)

---

### 🔐 Path 3: Linux Security

**Goal**: Secure and harden Linux VPS for production use

**Covered**:
- SSH hardening (key-based auth, fail2ban)
- UFW firewall configuration
- User management and sudo hardening
- System monitoring and log analysis
- VPS initial setup (Hetzner)

**Estimated time**: 24h (see MOC)
**Projects**: [VPS Hetzner Init Setup](projects/2025-12-vps-hetzner-init-setup/2025-12-vps-hetzner-init-setup.md)
**MOC**: [MOC-Linux-Security](MOCs/MOC-Linux-Security.md)

---

### ☁️ Path 4: Cloud AWS (will dive deeper soon)

**Goal**: Master AWS core services for production workloads

**Covered**:
- AWS fundamentals (EC2, IAM, Security Groups)
- Basic service overview (S3, VPC, RDS, ECS, Lambda)

**Estimated time**: ~70h incl. ~50h planned (see MOC)
**Projects**: [AWS-Terraform-Ansible](projects/2025-01-aws-terraform-ansible/2025-01-aws-terraform-ansible.md)
**MOC**: [MOC-Cloud-AWS](MOCs/MOC-Cloud-AWS.md)

---

### 🏗️ Path 5: Infrastructure as Code (will dive deeper soon)

**Goal**: Automate infrastructure provisioning and configuration

**Covered**:
- Terraform workflow (init/plan/apply, tfstate, providers)
- Ansible basics (playbooks, inventory, idempotence, modules)

**Estimated time**: ~57h incl. ~30h planned (see MOC)
**Projects**: [AWS-Terraform-Ansible](projects/2025-01-aws-terraform-ansible/2025-01-aws-terraform-ansible.md)
**MOC**: [MOC-Infrastructure-as-Code](MOCs/MOC-Infrastructure-as-Code.md)

---

### ☸️ Path 6: Kubernetes Fundamentals

**Goal**: Run, expose, update and debug apps on Kubernetes, delivered by git

**Covered**:
- Cluster architecture (control plane, nodes, controllers, CRDs), K3s on VMs, K3d in Docker
- Namespaces, Deployments / ReplicaSets, rolling updates, readiness / liveness probes
- Services (selector, ports, endpoints, LoadBalancer), Traefik Ingress by host
- GitOps with Argo CD (GitHub and self-hosted GitLab)

**Estimated time**: 96h incl. ~54h planned (see MOC)
**Projects**: [IoT Kubernetes & GitOps](projects/2026-10-iot-kubernetes-gitops/2026-10-iot-kubernetes-gitops.md)
**MOC**: [MOC-Kubernetes-Fundamentals](MOCs/MOC-Kubernetes-Fundamentals.md)

---

### 🔄 Path 7: CI/CD Pipeline

**Goal**: Ship every change the same safe way, from commit to production

**Covered**:
- Git workflow, PRs, semantic versioning
- CI vs CD, pipeline stages, blocking gates
- Push CD vs pull GitOps (Argo CD)

**Estimated time**: 21h + planned (see MOC)
**Projects**: [IoT Kubernetes & GitOps](projects/2026-10-iot-kubernetes-gitops/2026-10-iot-kubernetes-gitops.md), [Cloudflare migration](projects/2026-07-cloudflare-pages-to-workers-migration/2026-07-cloudflare-pages-to-workers-migration.md)
**MOC**: [MOC-CICD-Pipeline](MOCs/MOC-CICD-Pipeline.md)

## Technologies Covered

### 🐳 Containerization & Orchestration
- **Docker**: Container lifecycle, images, layers, volumes, networks
- **Docker Compose**: Multi-container apps, healthchecks
- **Docker Swarm**: Clustering, overlay networks, rolling updates, secrets
- **Best Practices**: Security, optimization, multi-stage builds

### ☸️ Kubernetes (started)
- **Clusters**: K3s (VMs), K3d (Docker), control plane / nodes, CRDs
- **Workloads**: Deployments, ReplicaSets, rolling updates, probes
- **Networking**: Services, endpoints, Traefik Ingress, nip.io
- **GitOps**: Argo CD, automated / prune / selfHeal

### 🌐 Networking
- **Fundamentals**: TCP/IP, DNS, ports, firewalls
- **OSI Model**: Layer 3 (ICMP), Layer 4 (TCP/UDP), Layer 7 (HTTP)
- **Network Programming**: Raw sockets, ICMP protocol (ping, traceroute)
- **Docker Networking**: Bridge, overlay, service discovery, routing mesh

### 🔐 Linux & Security
- **System Administration**: UFW firewall, SSH hardening, Fail2ban
- **User Management**: Permissions, sudo configuration
- **Monitoring**: System metrics, log analysis
- **VPS Setup**: Hetzner deployment, security baseline

### 🔄 Version Control & Collaboration
- **Git Fundamentals**: Local vs remote, branching, merging, rebasing
- **GitHub Workflows**: Feature branches, pull requests, stash management
- **Best Practices**: Force push safety, commit conventions, conflict resolution
- **Advanced Git**: Cherry-pick, reflog, detached HEAD recovery

### 🔄 Reverse Proxy & Load Balancing
- **Traefik**: Automatic SSL (Let's Encrypt), service discovery, path-based routing
- **Layer 7 routing**: HTTP load balancing across containers

### ☁️ Cloud AWS (started)
- **EC2**: Instance types, AMIs, key pairs
- **IAM**: Users, Groups, Roles, Policies (least privilege)
- **Security Groups**: Instance-level firewall (ingress/egress)
- **Services Overview**: S3, VPC, RDS, ECS, Lambda basics
- **Cloud Practitioner CLF-C02**: [Key concepts cheat sheet](concepts/aws/aws-cloud-practitioner-clf-c02.md)

### 🏗️ Infrastructure as Code (started)
- **Terraform**: init/plan/apply workflow, tfstate, providers, resources
- **Ansible**: Playbooks, inventory, idempotence, modules, handlers
- **Best Practices**: Separation of concerns (Terraform provisions, Ansible configures)

### 🌩️ Cloudflare Edge (started)
- **Workers**: edge functions, static assets, Custom Domain vs Route (Worker as origin)
- **Routing**: Origin Rules (per-path origin rewrite), request traffic sequence
- **DNS**: proxied vs DNS-only, placeholder records, CNAME flattening
- **Ops**: Pages→Workers migration, blue-green cutover with pre-written rollback

### 📊 Observability (started)
- **Prometheus**: Metrics collection, exporters — [cheatsheet](cheatsheets/prometheus/)
- **Loki**: Log aggregation, LogQL — [cheatsheet](cheatsheets/loki/)

### 📝 Learning & Documentation ✅
- **MOCs**: Structured learning paths for complex topics
- **Project Learnings**: Real-world experience extraction
- **Templates**: Reusable documentation patterns

### 📋 Planned (Not Yet Started)
- ☸️ **Kubernetes**: Helm, RBAC, NetworkPolicies, StatefulSets (planned)
- 🔄 **CI/CD**: GitHub Actions pipelines (planned)
- 📊 **Advanced Observability**: Grafana dashboards, distributed tracing (planned)

## How to Use This Vault

> *Note: paths below are illustrative — refer to the [Repository Structure](#repository-structure) section for actual file locations.*

### 1. Quick Command Lookup
```bash
# Need a Docker command fast?
→ cheatsheets/docker/

# Terraform syntax?
→ cheatsheets/terraform/
```

### 2. Learning New Technology
```bash
# Start with concept to understand WHY
→ concepts/terraform/

# Then quick reference for HOW
→ cheatsheets/terraform/

# Finally practice with project
→ projects/2025-01-aws-terraform-ansible/
```

### 3. Debugging Issues
```bash
# No clue yet: general flow, then the tech entry file
→ troubleshooting/TROUBLESHOOTING.md → troubleshooting/docker/DOCKER-TROUBLESHOOTING.md

# Search for error in troubleshooting
→ troubleshooting/docker/

# Understand root cause in concepts
→ concepts/docker/

# Verify fix with cheatsheet commands
→ cheatsheets/docker/
```

## Learning Philosophy

### I Write, Claude Reviews
- **Core infra** (K8s, IaC, networking, CI/CD, observability): written by me, Claude reviews and explains
- **Game Days** (for chaos engineering purposes): Claude breaks a lab project, I diagnose and fix alone
- Rules: `meta/guides/claude-guide.md`

### Active Learning Cycle
```
1. Understand concept → 2. Try it → 3. Break it → 4. Fix it → 5. Document it
         ↑                                                            ↓
         └────────────────────── Repeat with variations ─────────────┘
```

### Retention Strategy
- **Day 0**: Initial learning
- **Day 1**: Quick review
- **Day 3**: Practice variation
- **Day 7**: Retention test
- **Day 30**: Full review

### Documentation Standards
Every document includes:
- Clear objectives
- Prerequisites
- Hands-on examples
- Common pitfalls
- Personal notes and learnings

## Progress Tracking

### Learning Metrics

Track your progress in each document:
- **Time Invested**: Total hours spent
- **Mastery Check**: explain, example and debug from memory, no Claude
- **Projects Built**: Practical applications
- **Errors Fixed**: Troubleshooting experience

### Status Indicators
```
⏳ Learning      - Active study phase
✅ Learned       - Hands-on application
🎓 Mastered      - Can teach and apply
```

### Certification Prep
This vault will support preparation for:
- **AWS Certified Cloud Practitioner (CLF-C02)** — [cheat sheet available](concepts/aws/aws-cloud-practitioner-clf-c02.md)
- **AWS Certified Solutions Architect**
- **Certified Kubernetes Administrator (CKA)**
- **Terraform Hashicorp Associate**

## Coming Next

- [x] Create Kubernetes learning path MOC
- [ ] Start AWS VPC networking concepts
- [ ] Add CI/CD concepts (GitHub Actions)

## Statistics

- **Total Documents**: 93 active documents (excluding meta/templates)
- **Cheatsheets**: 15 files across 12 folders (ansible, aws, cloudflare, docker × 3, github, kubernetes, linux × 2, loki, prometheus, taskfile, terraform, traefik)
- **Concepts**: 51 files across 15 folders (ansible, aws, ci-cd × 2, cloud × 2, cloudflare × 5, deployment, docker × 11, git, kubernetes × 6, linux, monitoring, networking × 4, terraform × 3, terramate, traefik)
- **Projects**: 7 real-world learning reports (~340h documented)
- **MOCs**: 9 learning paths (Docker, Kubernetes, CI/CD, Linux Security, Networking, Cloud AWS, IaC, Monitoring, Cloudflare Edge)
- **Troubleshooting**: 7 entries (kubernetes × 2, docker × 3, monitoring × 1, cloudflare × 1)
- **Last Updated**: 2026-12-03

## Resources

### Official Documentation
- [Docker Docs](https://docs.docker.com/)
- [Kubernetes Docs](https://kubernetes.io/docs/)
- [Terraform Docs](https://terraform.io/docs/)
- [Ansible Docs](https://docs.ansible.com/)
- [AWS Docs](https://docs.aws.amazon.com/)

### Learning Platforms
- [KillerCoda](https://killercoda.com/) - Interactive scenarios
- [A Cloud Guru](https://acloudguru.com/) - Video courses
- [Linux Academy](https://linuxacademy.com/) - Hands-on labs

### Community
- [r/devops](https://reddit.com/r/devops)
- [DevOps Stack Exchange](https://devops.stackexchange.com/)
- [CNCF Slack](https://cloud-native.slack.com/)

## 📝 Related Articles

Blog posts documenting the learning process and context behind this project:

- 📝 [Building a Learning System with Obsidian + Claude](https://arthurbernard.dev/en/blog/obsidian-claude-learning-system) — How I structure my DevOps/Cloud knowledge vault using Obsidian and Claude AI
- 📝 [My DevOps/Cloud Engineer Roadmap](https://arthurbernard.dev/en/blog/devops-roadmap) — 6-month learning plan from 42 common core to DevOps/Cloud Engineer

## Contact

- **GitHub**: [@TuroTheReal](https://github.com/TuroTheReal)
- **Email**: arthurbernard.dev@gmail.com
- **LinkedIn**: [Arthur Bernard](https://www.linkedin.com/in/arthurbernard92/)

---

<p align="center">
  <b>⭐ Star this repo if you find it useful!</b>
</p>

<p align="center">
  <i>Built for continuous learning and career skills</i>
</p>

<p align="center">
  Made by <a href="https://github.com/TuroTheReal">Arthur Bernard</a>
</p>

---

**License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) - Free to use and adapt with attribution
**Version**: 2.3
**Last Updated**: 2026-12-02

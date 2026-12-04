---
tags:
  - index
---

# TROUBLESHOOTING

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen.svg"/>
  <img src="https://img.shields.io/badge/Updated-2026--12-blue.svg"/>
  <img src="https://img.shields.io/badge/Documents-7-purple.svg"/>
</p>

<p align="center">
  <i>Debug guides, common errors, and solutions for DevOps and Cloud technologies - fix issues fast</i>
</p>

---

## 📑 Table of Contents

- [🧭 Start Here](#-start-here)
- [📌 About](#-about)
- [📁 Content Structure](#-content-structure)
- [📂 Categories](#-categories)
- [📖 Usage Guide](#-usage-guide)
- [✅ Best Practices](#-best-practices)
- [🔗 Related Resources](#-related-resources)

---

## 🧭 Start Here

**0. Note** time, exact symptom/error, who is affected. Log every action you take.

**0bis. Monitoring first, if there is any**: active alerts, service dashboard, centralized logs. Answer 3 questions before touching the system:

- **Since when?** match the symptom start with a graph, deploy or sync
- **What scope?** one pod/container, one node/host, everything
- **What changed just before?** deploy, GitOps sync, config, traffic

No monitoring → same 3 questions with the tools of step 1. Monitoring says *what* and *when*, the flow below finds *why*.

**Route yourself:**

| You have... | Go to |
|---|---|
| An exact error message / known symptom | Search the vault for it → specific incident note in the tech folder |
| A tech, but no clue yet | That tech's entry file: [[KUBERNETES-TROUBLESHOOTING]], [[DOCKER-TROUBLESHOOTING]] |
| No idea which tech | Follow the general flow below: step 3 tells you which layer/tech is broken |

**General flow** (tool-agnostic, tech entry files reuse these step numbers):

```
1. What changed, and when?   config history (VCS/PRs), deploy history (CI/CD, GitOps),
                             recent objects in the system → compare with symptom start
2. Big picture               is the platform itself healthy?
3. Follow the request        outside → in, test each hop, stop at the first broken one
                             refused/timeout = network | 404 = routing | 502/503 = backend
4. Events / alerts           keep only what repeats now or started with the symptom
5. One hypothesis            → one change → re-test. Verify with tools, not eyes.
6. Fix in source of truth    → deploy → re-test every route (non-regression)
7. Recurring / non-obvious?  write a specific incident note in the tech folder
```

**Incident phases** (production): detect → assess impact → **mitigate first** (rollback, restart) → diagnose root cause → fix → blameless post-mortem.

Sources: Google SRE book, *Managing Incidents* and *Postmortem Culture* (sre.google/sre-book) · PagerDuty Incident Response (response.pagerduty.com)

---

## 📌 About

**Troubleshooting** contains systematic debugging guides, common errors, and proven solutions for DevOps and Cloud technologies. Each guide includes symptoms, root causes, diagnostic steps, and fixes.

### Purpose

- Fast resolution of common problems
- Learn from mistakes - understand root causes
- Prevent issues before they become problems
- Build systematic debugging skills

### Scope

| Included | Not Included |
|----------|--------------|
| Error messages & solutions | General tutorials |
| Diagnostic steps | Configuration guides |
| Prevention strategies | Tool documentation |

---

## 📁 Content Structure

```
troubleshooting/
├── TROUBLESHOOTING.md                      # this file: general flow + router
├── kubernetes/
│   ├── KUBERNETES-TROUBLESHOOTING.md       # entry: where to start on K8s
│   └── service-selector-extra-pods.md
├── docker/
│   ├── DOCKER-TROUBLESHOOTING.md           # entry: where to start on Docker
│   ├── restart-config-not-applied.md
│   └── disk-full-logs.md
├── monitoring/
│   └── grafana-no-data.md
└── cloudflare/
    └── cloudflare-worker-shadows-origin-rule.md
```

### Organization

| Folder | Contains |
|--------|----------|
| `kubernetes/` | Cluster, workload, routing issues |
| `docker/` | Container runtime errors |
| `monitoring/` | Grafana, Prometheus issues |
| `cloudflare/` | Workers / DNS routing issues |

**Two levels per tech**: an UPPERCASE entry file (`<TECH>-TROUBLESHOOTING.md`) = where to start when you have no clue yet; other files = specific incidents.

---

## 📂 Categories

### ☸️ Kubernetes (2)

**Focus**: Cluster health, workloads, Service/Ingress routing

| Document | Description | Status |
|----------|-------------|--------|
| [[KUBERNETES-TROUBLESHOOTING]] | Entry: commands for each step of the general flow | ✅ |
| [[service-selector-extra-pods]] | Intermittent 502: Service selector catches extra pods | ✅ |

**Quick Diagnostic**:
```bash
kubectl get nodes                    # all Ready?
kubectl get pods -A                  # not Running? restarts climbing?
kubectl get events -A --sort-by=.lastTimestamp
```

---

### 🐳 Docker (3)

**Focus**: Container runtime and build issues

| Document | Description | Status |
|----------|-------------|--------|
| [[DOCKER-TROUBLESHOOTING]] | Entry: commands for each step of the general flow | ✅ |
| [[restart-config-not-applied]] | Config changes not applied after restart | ✅ |
| [[disk-full-logs]] | Disk full due to container logs | ✅ |

**Quick Diagnostic**:
```bash
docker ps -a                     # Container status
docker logs <container>          # View logs
docker inspect <container>       # Details
```

---

### 📊 Monitoring (1)

**Focus**: Observability stack issues

| Document | Description | Status |
|----------|-------------|--------|
| [[grafana-no-data]] | Grafana shows no data | ✅ |

**Quick Diagnostic**:
```bash
curl localhost:9090/api/v1/targets  # Prometheus targets
docker logs grafana                  # Grafana logs
```

---

### 🌩️ Cloudflare (1)

**Focus**: Workers / DNS routing issues

| Document | Description | Status |
|----------|-------------|--------|
| [[cloudflare-worker-shadows-origin-rule]] | Worker Custom Domain shadows an Origin Rule | ✅ |

**Quick Diagnostic**:
```bash
curl -sI https://example.com/ | head -1                 # expect 200
curl -s -o /dev/null -w '%{content_type}\n' "https://example.com/<origin-rule-path>"
```

---

### 🚨 Severity Levels

| Level | Impact | Response |
|-------|--------|----------|
| 🔴 Critical | Production down | Immediate |
| 🟠 High | Major feature broken | < 1 hour |
| 🟡 Medium | Some features affected | < 4 hours |
| 🔵 Low | Minor issues | < 24 hours |

---

## 📖 Usage Guide

### Navigation

- **No clue yet**: [🧭 Start Here](#-start-here) → tech entry file
- **By Error**: Search exact error message
- **By Technology**: Browse category folders
- **By Severity**: Filter by impact level

### Conventions

| Type | Format | Example |
|------|--------|---------|
| Tech entry file | `<TECH>-TROUBLESHOOTING.md` | `KUBERNETES-TROUBLESHOOTING.md` |
| Incident files | `error-type.md` | `disk-full-logs.md` |
| Folders | `technology/` | `docker/` |
| Links | `[[file-name]]` | `[[disk-full-logs]]` |

A new tech folder starts with its entry file ([[troubleshooting-entry-template]], same step numbers as the general flow); specific incidents ([[troubleshooting-template]]) are added next to it.

### Document Structure

Each incident guide follows [[troubleshooting-template]]:
- **Error Signature**: Exact message
- **Root Cause**: Why it happens
- **Diagnostic Steps**: How to investigate
- **Solution**: Step-by-step fix
- **Prevention**: How to avoid

### Status Legend

```
✅ Solved     - Working solution verified
🚧 Investigating - Issue under research
📝 Planned   - Scheduled for documentation
⚠️ Known Issue - No fix yet
```

---

## ✅ Best Practices

### Writing Standards

- **Exact Errors**: Include exact error messages
- **Tested Solutions**: Only document verified fixes
- **Root Cause**: Always explain why it happens (5 whys: go past the technical cause)
- **Prevention**: Include how to avoid in future

### Contributing

1. Use standard document structure
2. Include exact error messages
3. Test solutions before documenting
4. Add prevention strategies
5. Update category table above and the stats below

### Quality Checklist

```
□ Exact error message included
□ Root cause explained
□ Diagnostic steps documented
□ Solution tested and verified
□ Prevention strategy added
```

---

## 🔗 Related Resources

### Internal

- [[CONCEPTS]] - Understand underlying technology
- [[CHEATSHEETS]] - Quick command reference
- [[PROJECTS]] - Practice scenarios

### External

- [Google SRE book](https://sre.google/sre-book/table-of-contents/)
- [PagerDuty Incident Response](https://response.pagerduty.com/)
- [Stack Overflow](https://stackoverflow.com/)
- [Server Fault](https://serverfault.com/)
- [DevOps Stack Exchange](https://devops.stackexchange.com/)

---

## 📊 Stats

- **Documents**: 7
- **Categories**: 4
- **Last Updated**: 2026-12-04
- **Completion**: 10%

---

<p align="center">
  Part of <a href="../README.md">DevOps Cloud Vault</a>
</p>

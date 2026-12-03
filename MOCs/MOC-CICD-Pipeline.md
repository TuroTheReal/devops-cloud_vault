---
tags:
  - moc
  - ci-cd
  - git
  - gitops
created: 2026-12-03
status: active
---

# MOC - CI/CD Pipeline

> **What**: From git workflow to automated build, test and delivery (CI pipelines, GitOps)
>
> **Who**: DevOps engineers who want every change to reach prod the same safe way
>
> **Why**: Ship changes by commit, with gates that block bad ones and a history to roll back

---

## 🎯 Learning Objective

Master the path of a change: branch, PR, version, pipeline (build → test → gates), then delivery. Understand the two delivery models: CI pushes to the target (classic CD) or an agent pulls from git (GitOps). After this path, you can design a pipeline and choose push or pull for a given target.

**Real-world use case**: a PR merges a new release; CI tests and tags it, Argo CD picks up the new manifest and rolls it out, and a bad release is reverted by a commit.

---

## 📚 Learning Path

<!-- Time rules:
     - (Xh) = the concept's time-to-learn: same value in every MOC that lists it
     - Phase total = sum of its items; Total estimated time = sum of phases
     - No "completed" status: a time means it was studied. Only mark future work: "(planned)" -->

### Phase 1: Git Workflow (8h total)

**Goal**: Every change goes through a branch, a PR and a version

1. **[[git-github-fundamentals]]** ⭐⭐ (6h)
   - **Why now**: Pipelines start from commits and PRs
   - **You'll learn**: branches, PRs, merge vs rebase, recovery (reflog)

2. **[[git-semantic-versioning]]** ⭐⭐ (2h)
   - **Why now**: Releases need versions people and tools understand
   - **You'll learn**: MAJOR.MINOR.PATCH, conventional commits

---

### Phase 2: Pipelines (5h total)

**Goal**: A machine builds, tests and ships, not a human

3. **[[ci-cd-basics]]** ⭐⭐ (5h)
   - **Why now**: Automate what you did by hand in Phase 1
   - **You'll learn**: CI vs CD, stages, blocking gates

---

### Phase 3: Delivery (8h total)

**Goal**: Deliver to Kubernetes from git

4. **[[gitops-principles]]** ⭐⭐⭐ (8h)
   - **Why now**: Push CD gives CI the cluster credentials; GitOps reverses it
   - **You'll learn**: pull vs push, Argo CD Application, prune / selfHeal, silent sync failures

---

### Phase 4: Advanced Pipelines (planned)

5. **[[concepts/terraform/terraform-cicd]]** ⭐⭐⭐⭐ (planned): plan/apply in CI

---

## 🛠️ Practice Project

**Apply your knowledge**: [[2026-10-iot-kubernetes-gitops]] (GitOps with Argo CD, GitHub then self-hosted GitLab) · [[2026-07-cloudflare-pages-to-workers-migration]] (CI deploy / promote)

---

## 🔧 Troubleshooting

**Start here (no clue yet)**: [[KUBERNETES-TROUBLESHOOTING]] (Argo CD: step 1 and 3)

---

## 📊 Progress Tracking

| Phase | Time |
|-------|------|
| Phase 1: Git Workflow | 8h |
| Phase 2: Pipelines | 5h |
| Phase 3: Delivery | 8h |
| Phase 4: Advanced Pipelines (planned) | (planned) |
| **TOTAL** | **21h** + planned |

```yaml
Total estimated time: 21h + planned
Difficulty: ⭐⭐⭐ (3/5)
Prerequisites: [[MOC-Docker-Production]] (images), [[MOC-Kubernetes-Fundamentals]] Phase 1-2 for GitOps
```

---

## 🔄 Next Steps

After completing this path, you'll be ready for:
- **[[MOC-Infrastructure-as-Code]]**: run Terraform through the same pipeline
- **[[MOC-Kubernetes-Fundamentals]]**: Phase 5 (Helm, secrets) for real GitOps repos

---

## 📖 Quick Reference

**Core concepts to remember**:
1. **CI** = build + test every change; **CD** = ship what passed (delivery = to a gate, deployment = to prod).
2. **A gate that only warns is not a gate**.
3. **Push vs pull**: CI applies from outside vs agent in the cluster pulls git.
4. **Git is the source of truth**: rollback = revert.

**Common pitfalls**:
- Merging without reading "Files changed" (a release also changed the namespace)
- Checking only curl after a merge: a GitOps failure can be silent
- Local changes not pushed: Argo only reads git

---

**Created**: 2026-12-03
**Last updated**: 2026-12-03

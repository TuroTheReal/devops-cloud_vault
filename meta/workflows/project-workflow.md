# Project Workflow: Claude + Obsidian + Git

## 🎯 Overview

```
Design (Claude.ai) → Implementation (me, Claude Code reviews) → Docs (Obsidian) → Git
                                   ↓ each milestone
                              Game Day (Claude breaks, I fix)
```

### Role split (who writes the code?)

Test: **"Will I have to defend, debug or rebuild this for a client or in an interview?"**

| Zone | Examples | Who writes | Claude's role |
|------|----------|------------|---------------|
| Core infra | K8s manifests, Terraform/OpenTofu, networking, CI/CD, observability | **Me** | Review, challenge, explain |
| Periphery | Boilerplate YAML, front, throwaway scripts, docs formatting | Claude | Generate, I check |

Slower short term on core infra: that time is the skill I sell.

---

## 📋 PHASE 1: Preparation (15 min)

### Key questions
```
- Goal? [Lab / Portfolio / Production]
- Stack? [AWS/Azure, K8s/ECS, Terraform, etc.]
- Constraints? [Budget, timeline, complexity]
```

### Local structure
```bash
mkdir -p ~/projects/[project-name]/{infra,k8s,apps,docs,scripts}
cd ~/projects/[project-name]
git init
```

---

## 📋 PHASE 2: Design (Claude.ai, 30-60 min)

### 1. Create Claude Project
```
Project → Create
Name: "Infrastructure - [Project]"
Custom Instructions: See template below
```

### 2. Custom Instructions
```markdown
CONTEXT
Project: [Name]
Type: [Lab/Portfolio/Prod]
Stack: [Technologies]
Constraints: Budget [X€/month], Timeline [X weeks]

MODE
Assume DevOps/Cloud basics (post-42).
Focus: production-ready, security, costs.

REVIEW
- Security (secrets, SG, permissions)
- Performance (resources, caching)
- Costs (monthly estimate)
- Maintainability (DRY, docs)
```

### 3. Upload Knowledge Base
```
To upload:
✅ docs/architecture.md (empty template OK)
✅ docs/conventions.md (your standards)
❌ No code at start
```

### 4. Design Session
```markdown
Prompt:

"Project: [NAME]

GOAL
[Clear description]

CONSTRAINTS
- Budget: [X€/month]
- Timeline: [X weeks]

STACK
- Cloud: AWS
- Compute: [ECS/EKS/EC2]
- Database: [RDS/DynamoDB]

NEED
1. Propose architecture with alternatives
2. Estimate monthly costs per option
3. Identify risks
4. Recommend MVP

Don't generate code, let's validate the approach first."
```

### 5. Document decisions (Obsidian)
```markdown
# projects/[project]/decisions.md

## ADR-001: Compute choice (2025-12-23)

**Options**
1. ECS Fargate: ~100€/month, simple
2. EKS: ~150€/month, flexible
3. EC2: ~50€/month, complex

**Decision**: ECS Fargate

**Rationale**
- Lab/Portfolio, focus app not infra
- Budget OK
- Quick start

**Trade-offs**
+ Simplicity
- AWS lock-in
```

---

## 📋 PHASE 3: Implementation (me, Claude Code reviews, 1-3h)

### 1. Create architecture.md (Obsidian)
```markdown
# [Project] - Architecture

## ASCII Diagram
[Simple diagram]

## Components
- Frontend: S3 + CloudFront (~5€/month)
- Backend: ECS Fargate (~80€/month)
- Database: RDS (~25€/month)
- Total: ~110€/month

## Security Groups
[Main rules]

## Phases
- [ ] Phase 1: Infrastructure (Week 1)
- [ ] Phase 2: Application (Week 2)
- [ ] Phase 3: CI/CD (Week 3)
```

### 2. Implement (me first, Claude Code reviews)
Core infra: I write it from the docs, then ask for a review.
```bash
cd ~/projects/[project]/infra/terraform/

# J'écris main.tf, network.tf, etc. moi-même (docs officielles + notes du vault)
# Puis review :
claude "Review the Terraform in this folder against docs/architecture.md.
Don't rewrite it. List: bugs, security issues, best-practice gaps,
and for each one the why + the doc link. I'll fix it myself."
```
Periphery only (boilerplate, scripts): Claude Code can generate, I read every line before commit.

### 3. Validate and apply the review
```bash
terraform init
terraform validate
terraform plan

# Je corrige moi-même chaque point de la review, puis je relance plan
```

### 4. Commit
```bash
git add infra/
git commit -m "feat(infra): Add Terraform AWS infra

- VPC with subnets
- ECS Fargate cluster
- RDS PostgreSQL
- Estimated: ~110€/month"
git push
```

---

## 📋 PHASE 4: Documentation (Obsidian, 45-60 min with simplified templates)

### projects/[project]/README.md
```markdown
# [Project]

## Status
🟢 Phase 1 done
🟡 Phase 2 in progress

## Quick Start
```bash
cd infra/terraform
terraform apply
```

## Monitoring
- Dashboard: [URL]
- App: [URL]

## Troubleshooting
See [[troubleshooting/[project]-issues]]
```

### projects/[project]/conventions.md
```markdown
# Conventions

## Naming
Format: [project]-[env]-[resource]-[name]
Ex: myapp-prod-vpc-main

## Git Commits
feat(scope): description
fix(scope): description

## Terraform
- Required variables
- Standard tags
- FR comments for logic
```

### Upload to Claude KB
```
Re-upload to Project:
- architecture.md (updated)
- conventions.md
```

---

## 📋 PHASE 5: Daily Workflow

### For each feature

```
1. DESIGN (Claude.ai, 15 min)
   "Feature [X], propose approach"

2. CODE (me, 1-2h)
   Implement + local tests (core infra: no generation, see Role split)

3. REVIEW (Claude Code or Claude.ai, 15 min)
   Review my code, security checklist, I apply the fixes myself

4. DOC (Obsidian, 15 min)
   Update architecture.md
   Document learnings

5. COMMIT (Git, 5 min)
   Clear message, push
```

### If blocked
```
0-30 min: debug alone (same loop as a Game Day)
   TROUBLESHOOTING.md → [TECH]-TROUBLESHOOTING.md, step by step
1. Create troubleshooting/[tech]/[issue].md ([[troubleshooting-template]])
2. Ask Claude WITH my hypotheses and what I already ruled out
   (not "it doesn't work, fix it")
3. Apply the solution myself, understand the why
4. Update troubleshooting note
```

---

## 📋 PHASE 6: Game Day (each milestone + project end, 1-2h)

> For chaos engineering purposes, we run Game Days: a planned exercise where a failure is injected in a lab and I detect and fix it alone.

**Goal**: practice the debug workflow alone before delegating to AI, and really understand my own project.

### Rules
```
0. Scope: lab or my own non-client environment only.
   Never a client environment, never Suiton prod.
1. Claude prepares 1 failure WITHOUT telling me what it is
2. Delivery: a commit on a branch I merge without reading
   (with Argo CD: the failure syncs like a real bad deploy)
   or a script I run blind.
   Neutral commit message, or git log gives it away.
   My Game Day request = approval for that commit only.
3. Timebox: 1h. Allowed: docs, my vault notes, kubectl/logs/metrics.
   Forbidden: asking Claude what's broken
4. Over timebox → ask for ONE hint, not the answer
5. After: Claude reveals the failure, we compare with my diagnosis,
   then git revert (or rerun the script's undo) to restore the lab
```

### Failure ideas by milestone
| Milestone | Failure examples |
|-----------|------------------|
| Workloads | wrong image tag, bad readiness probe, OOMKilled limits |
| Networking | Service selector mismatch, wrong port, NetworkPolicy deny |
| Config/secrets | deleted Secret, wrong ConfigMap key |
| GitOps | out-of-sync app, manual drift with selfHeal off |
| Observability | broken scrape target, silent alert |

### Log
One row in the "Mastery Audit" section of the project report ([[project-template]]).
If the root cause is a reusable fix, it also becomes a troubleshooting guide:
`troubleshooting/<technology>/<error-type>.md`.

---

## 📋 PHASE 7: Closure (Retrospective)

Before the retro: **final Game Day** + mastery audit of each component:
- Redraw the architecture from memory (no repo open)
- Explain the why of each component out loud
- Classify: 🟢 mastered / 🟠 know what, not why / 🔴 don't know
- Rework only 🟠 and 🔴 (no full redo)

### projects/[project]/retrospective.md
```markdown
# Retrospective

Date: 2026-01-23
Duration: 4 weeks
Hours: ~80h

## Goals vs Achieved
- [x] App deployed AWS
- [x] Automated CI/CD
- [ ] Multi-region (deprioritized)

## What worked well
✅ Claude + Obsidian workflow
✅ ECS Fargate = simple
✅ Documentation as we go

## What went wrong
❌ Underestimated networking (2 days lost)
❌ Budget exceeded: 130€ vs 110€ planned

## Technical learnings
- [[aws-vpc-advanced]] truly mastered
- [[terraform-modules]] reusable

## Concepts to deepen
- [ ] [[eks-basics]] for next project
- [ ] [[aws-cost-optimization]]

## Reusable
- Terraform modules → ~/terraform-modules/
- Scripts → ~/scripts-library/
- CI template → ~/ci-templates/

## Next Steps
- [ ] Multi-region setup
- [ ] Auto-scaling
- [ ] CDN for assets
```

---

## ✅ Complete Checklist

### Setup
- [ ] Define scope & constraints
- [ ] Filesystem structure + Git
- [ ] Claude.ai Project created
- [ ] Custom Instructions configured
- [ ] Initial KB uploaded

### Design
- [ ] Design session with Claude
- [ ] Documented decisions (ADR)
- [ ] architecture.md created
- [ ] Costs validated

### Implementation
- [ ] Core infra written by me (periphery can be generated)
- [ ] Local tests OK
- [ ] Claude review, fixes applied by me
- [ ] Commit with clear message

### Game Days
- [ ] One Game Day per milestone, logged in the project report (Mastery Audit)
- [ ] Final Game Day + mastery audit (🟢/🟠/🔴) before closure

### Documentation (simplified templates = 65% time saved)
- [ ] Project file (YYYY-MM-name.md) filled (45-60 min with project-template)
- [ ] Concepts extracted (30-40 min/concept with concept-template)
- [ ] Optional cheatsheet updated (20-30 min with cheatsheet-template)
- [ ] architecture.md synchronized
- [ ] Claude KB up to date

### Closure
- [ ] Reusable code extracted
- [ ] Portfolio updated
- [ ] Project archived

---

**Average time simple project: 40-60h over 2-3 weeks**
**Average time complex project: 80-120h over 4-6 weeks**

**Post-project documentation**:
- **Before**: 7h30 (complex templates)
- **After**: 1h30 (simplified templates)
- **Gain**: 80% time saved ✅

**See**: [[templates-usage-guide]] for quick reference

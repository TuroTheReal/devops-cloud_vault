# Using Claude Without Becoming Dependent

## 🎯 Core Principle

**Claude = learning accelerator, NOT a crutch.**

- **Without Claude**: competent (I can build, explain and debug my projects)
- **With Claude**: faster, on top of that baseline

If I can't explain or debug something I shipped, it's not mastered, whoever wrote it.

---

## 1. Role split: I write, Claude reviews

| Zone | Who writes | Claude's role |
|------|------------|---------------|
| Core infra (K8s, IaC, networking, CI/CD, observability) | **Me** | Review, challenge, explain |
| Periphery (boilerplate, front, throwaway scripts) | Claude | Generate, I read every line |

Test: **"Will I have to defend, debug or rebuild this for a client or in an interview?"** Yes → I write it.
Details: [[project-workflow]], section "Role split".

---

## 2. Prompt triggers

| Start of message | Mode |
|------------------|------|
| `apprendre : X` | Full mode: fundamentals + official docs summary → I explain back → exercise |
| (nothing) | Direct answer, no exercise |
| `review : ` + my code | Review only, no rewrite, why + doc link per point |

One framing sentence beats 3 back-and-forths: **goal + constraint + level**.
Related questions go in one message (batch), with the project context.

End of each learning session: "résume en note pour le vault" → concept note (concept-template).

---

## 3. Mastery check (before moving to the next concept)

Without notes, without Claude:
- [ ] Explain it in 2 min, with 1 concrete use case
- [ ] Name 2 common pitfalls and 1 alternative
- [ ] Write a minimal working example from memory
- [ ] Debug an artificial problem on it
- [ ] Concept note written in the vault

Missing one → not mastered yet, go back to docs + practice. Retest a few days later.

---

## 4. Game Day (each milestone)

Claude breaks one of my projects without telling me what. I detect, diagnose and fix alone (1h timebox, 1 hint max).

Why: train the debug workflow myself BEFORE delegating it to AI, and really understand my own projects.
Full rules, safety limits and failure ideas: [[project-workflow]], Phase 6.

---

## 5. No Claude Day (optional, when I feel dependent)

1 day on a real feature with only official docs + my vault notes.
Blocked → log it, keep searching; Claude review the next day only.
Signal to do one: I reach for Claude before opening the docs.

---

## 6. Autonomy validation (before interviews / freelance missions)

| Test | Format | Passed if |
|------|--------|-----------|
| Mock interview | 60 min, no notes: architecture, troubleshooting, concepts | Clear answers, logical debug process |
| Project explain | Redraw + explain one of my projects from memory | All components 🟢 (see Closure audit) |
| Architecture design | 2-4h, no Claude: diagram, ADR, cost estimate, security and failure modes | Defensible choices, alternatives named |
| Game Days | Last 3 | Fixed without hint |

---

## Optional, later

Teaching a concept to someone (best mastery test), OSS contributions, blog posts. Only once the above is solid; not tracked as KPIs.

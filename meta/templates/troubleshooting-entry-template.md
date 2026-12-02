---
tags:
  - troubleshooting
  - tech-placeholder
  - incident-response
  - index
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# [Tech] Troubleshooting - Start Here

<!-- File: troubleshooting/<tech>/<TECH>-TROUBLESHOOTING.md (UPPERCASE = entry file)
     One per tech folder. Same step numbers as the general flow in TROUBLESHOOTING.md.
     Format: command + "# what it tells you". Also add the tech to TROUBLESHOOTING.md (router + Categories). -->

> Where to start debugging [Tech] when you have no clue yet.
> Step numbers = the general flow in [[TROUBLESHOOTING]]. Specific incidents live next to this file.

**Related**: [[MOC-<Tech>]] · [[<tool>-commands]]

---

## 1. What changed, and when?

```bash
command                            # what it tells you
```

Also: config history (VCS/PRs), deploy history (CI/CD).

## 2. Big picture

```bash
command                            # is the platform itself healthy?
```

## 3. Follow the request, outside → in. Stop at the first broken hop.

```bash
command                            # hop 1: what "broken" looks like here
command                            # hop 2
```

## 4. Events

```bash
command                            # keep what repeats now or matches symptom start
```

## 5-6. Fix and verify

```bash
command                            # real state, not what you think you applied
```

---

## Specific incidents

_None yet._

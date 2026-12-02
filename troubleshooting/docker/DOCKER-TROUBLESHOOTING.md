---
tags:
  - troubleshooting
  - docker
  - incident-response
  - index
created: 2026-12-02
updated: 2026-12-02
---

# Docker Troubleshooting - Start Here

> Where to start debugging Docker when you have no clue yet.
> Step numbers = the general flow in [[TROUBLESHOOTING]]. Specific incidents live next to this file.

**Related**: [[MOC-Docker-Production]] · [[docker-commands]]

---

## 1. What changed, and when?

```bash
docker ps -a                       # CREATED / STATUS: recently recreated or restarted?
docker images                      # new image pulled/built?
docker events --since 1h --until 0s   # what happened recently (start, die, kill...)
```

Also: config history (VCS/PRs: compose file, .env), deploy history (CI/CD).

## 2. Big picture

```bash
docker ps -a                       # anything Exited / Restarting / unhealthy?
docker system df                   # disk usage by images, containers, volumes
df -h                              # host disk full?
```

## 3. Follow the request, outside → in. Stop at the first broken hop.

```bash
curl -v <host>:<port>              # refused/timeout = network/port | 404 = routing | 502/503 = backend
docker port <container>            # published ports as expected?
docker network inspect <network>   # containers on the same network?
docker inspect <container>         # State, ExitCode, Health, Mounts, Env
docker logs --tail 100 <container> # what the app says
```

## 4. Events

```bash
docker events --since 1h --until 0s --filter container=<name>   # keep what repeats now or matches symptom start
journalctl -u docker.service                        # daemon-side errors
```

## 5-6. Fix and verify

```bash
docker compose up -d               # apply config changes (restart does NOT re-read compose)
docker inspect <container>         # real state, not what you think you applied
```

---

## Specific incidents

- [[restart-config-not-applied]] - Config changes not applied after restart
- [[disk-full-logs]] - Disk full due to container logs

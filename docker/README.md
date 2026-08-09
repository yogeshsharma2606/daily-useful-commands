# Docker Commands for Production Troubleshooting

## 1) List running containers with key details
**Scenario:** You need immediate visibility of running services, ports, and uptime.

```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
```

**Notes:** Good first command during any container incident.

## 2) Include exited/restarting containers
**Scenario:** Service died recently and is no longer in active list.

```bash
docker ps -a
```

**Notes:** Check `Exited` codes and restart loops.

## 3) Follow logs live with recent context
**Scenario:** App is erroring now and you need current logs without huge backlog.

```bash
docker logs --tail 200 -f <container_name_or_id>
```

**Notes:** Increase `--tail` for deeper context.

## 4) Check container restart count quickly
**Scenario:** Container keeps flapping and you need proof of instability.

```bash
docker inspect -f "{{.Name}} restart={{.RestartCount}} status={{.State.Status}}" <container_name_or_id>
```

**Notes:** High restart count usually points to crash loops.

## 5) Inspect container state details
**Scenario:** You need exact exit code, error message, health status, and started/finished timestamps.

```bash
docker inspect <container_name_or_id>
```

**Notes:** Focus on `State`, `Config.Env`, `Mounts`, `NetworkSettings`.

## 6) Open shell inside container
**Scenario:** You must validate runtime files, env vars, DNS resolution, or process state.

```bash
docker exec -it <container_name_or_id> sh
```

**Notes:** Use `bash` if present.

## 7) Check process list inside container
**Scenario:** Main process is alive but workers or side processes may be dead.

```bash
docker top <container_name_or_id>
```

**Notes:** Fast way to spot zombie or missing expected processes.

## 8) Monitor CPU/memory/network in real time
**Scenario:** Latency spike or OOM suspicion during production load.

```bash
docker stats
```

**Notes:** Watch for memory near limit and sustained CPU saturation.

## 9) Check healthcheck status only
**Scenario:** Container is running but traffic fails; healthcheck may be unhealthy.

```bash
docker inspect -f "{{.State.Health.Status}}" <container_name_or_id>
```

**Notes:** Also inspect `Health.Log` in full `docker inspect`.

## 10) Confirm port mappings and bindings
**Scenario:** Service is up but inaccessible externally.

```bash
docker port <container_name_or_id>
```

**Notes:** Verify host port and IP binding are correct.

## 11) Inspect network configuration
**Scenario:** Containers cannot communicate with each other.

```bash
docker network ls
docker network inspect <network_name>
```

**Notes:** Validate attached containers and subnet config.

## 12) Test container DNS/network from same network
**Scenario:** You need to reproduce connectivity issue with a clean debug container.

```bash
docker run --rm -it --network <network_name> alpine sh
```

**Notes:** Inside shell, test with `wget`, `nslookup`, or `ping` (if available).

## 13) Copy logs/artifacts from container
**Scenario:** You need app logs, dumps, or generated reports for investigation.

```bash
docker cp <container_name_or_id>:/path/in/container ./local-path
```

**Notes:** Works even if container is stopped.

## 14) Check local image inventory and size
**Scenario:** Node disk usage grows or old images consume storage.

```bash
docker images
```

**Notes:** Remove unneeded old tags after validation.

## 15) Investigate image layers for bloat
**Scenario:** Build artifacts are too large and pull/deploy is slow.

```bash
docker history <image:tag>
```

**Notes:** Use to find oversized layers in Dockerfile.

## 16) Build image without stale cache
**Scenario:** Build behaves inconsistently due to cached layers.

```bash
docker build --no-cache -t my-app:debug .
```

**Notes:** Slower but reliable for debugging build issues.

## 17) Pull fresh image explicitly
**Scenario:** Host may be running old image digest with same tag.

```bash
docker pull <image:tag>
```

**Notes:** Compare digest to expected release.

## 18) Check image digest and metadata
**Scenario:** You need to prove exactly which image version is deployed.

```bash
docker image inspect <image:tag>
```

**Notes:** Useful for release audits and rollback verification.

## 19) Prune stopped containers only
**Scenario:** Host cleanup is needed but you want to avoid aggressive deletion.

```bash
docker container prune
```

**Notes:** Safer first cleanup step than full system prune.

## 20) Prune unused images only
**Scenario:** Disk pressure from dangling/unused images.

```bash
docker image prune -a
```

**Notes:** Validate no required cached image is removed.

## 21) Full cleanup (careful)
**Scenario:** Severe disk pressure and you need broad Docker cleanup.

```bash
docker system prune -a --volumes
```

**Notes:** Destructive for unused volumes/images; confirm before running.

## 22) Docker events stream for timeline
**Scenario:** You need real-time event timeline (start/stop/restart/oom) during incident.

```bash
docker events
```

**Notes:** Run in separate terminal while reproducing problem.

## 23) Compose service status
**Scenario:** Multi-service stack has partial outage and you need service-level state.

```bash
docker compose ps
```

**Notes:** Check unhealthy or exited services first.

## 24) Compose logs across all services
**Scenario:** Incident spans app, db, queue, and proxy; central log view is needed.

```bash
docker compose logs --tail 200 -f
```

**Notes:** Add service name to focus, e.g. `docker compose logs -f api`.

## 25) Restart one compose service with dependencies preserved
**Scenario:** A single service is unhealthy and needs restart without full stack recycle.

```bash
docker compose restart <service_name>
```

**Notes:** Faster and safer than `down`/`up` during active debugging.

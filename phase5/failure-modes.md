# Phase 5, item 7: common failure modes (cheat sheet)

| STATUS | Meaning | First command | What you look for | Typical fix |
|---|---|---|---|---|
| CrashLoopBackOff | container starts, exits, K8s retries with growing delay | `logs <pod> --previous` | stack trace, missing env/config, DB unreachable; `describe` for exit code | fix config/secret/dependency; if exit 137 see OOMKilled |
| ImagePullBackOff / ErrImagePull | node cannot fetch the image | `describe pod` (Events) | exact registry error: tag not found, auth (ECR), network | fix tag, imagePullSecret / node role ECR access, or NAT/network |
| OOMKilled | memory limit exceeded, kernel killed it (exit 137) | `describe pod` (Last State) | Reason: OOMKilled | raise limit and/or set JVM MaxRAMPercentage so heap fits the limit |
| Pending | scheduler cannot place the Pod | `describe pod` (Events) | FailedScheduling: Insufficient cpu/memory, taints | lower requests, add nodes (autoscaler), fix taints/selectors |

Also seen: READY 0/1 while Running = readiness probe failing (`describe` shows "Unhealthy", check /actuator/health/readiness).
Always read the full Events message; the STATUS name alone can mislead.

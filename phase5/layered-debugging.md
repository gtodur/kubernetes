# Phase 5, item 6: layered debugging (read-only notes)

Rule: start at the layer the symptom points to, then move OUTWARD only when that layer is clean.

| Layer | Typical symptom | First thing to check | Command / place |
|---|---|---|---|
| Java (JVM) | OOMKilled, exit 137, slow GC, high latency | memory limit vs heap setting (MaxRAMPercentage) | `describe pod` (Last State), `/actuator/metrics/jvm.memory.used` |
| Spring Boot | CrashLoopBackOff, startup exception, wrong config, health DOWN | the stack trace and the failing health component | `logs --previous`, `/actuator/health`, `/actuator/env` |
| Kubernetes | Pending, ImagePullBackOff, READY 0/1, no endpoints, 503 from Ingress | Events at the bottom, then Service selector vs Pod labels | `describe pod`, `get endpoints <svc>`, `get events` |
| AWS | ALB 502/503, unhealthy targets, AccessDenied, nodes NotReady, can't pull from ECR | target group health, IRSA trust policy, security groups, NAT route | AWS console / CLI |

## Walk-down for "service is down"
1. `get pods`: what STATUS / READY?
2. `describe pod`: Events say scheduling / pull / probe failure?
3. `logs` (and `--previous`): what did the app say?
4. `exec`: can it reach its dependencies (curl the Service, nslookup)?
5. Still clean? Look outside the cluster: ALB target health, security groups, IAM.

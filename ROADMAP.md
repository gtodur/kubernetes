# Kubernetes learning roadmap (interview-oriented, app-side depth)

Goal: as a senior tech lead, be able to answer interview questions where Kubernetes is the deployment target for Spring Boot microservices. The framing is "I deploy my Spring Boot microservices on EKS using Helm with a CI/CD pipeline", not "I know Kubernetes".

How to use: pick the next unchecked item and run `/learn kubernetes <item>`.

Legend: `[x]` learned and can use / explain / debug it · `[ ]` not started

## The Depth Rule (applies to every item)
Stop when you can: (1) **use** it, (2) **explain** it in one sentence, (3) **debug** a basic failure with it.

If you catch yourself reading about how it works internally, how to tune it, how to configure it for HA, or how to write a custom controller for it, you have gone too deep. Close the tab, move to the next item. Each item below lists a **Stop here** boundary; respect it.

## Principles
- **App-side, not platform-side.** Cluster-level configuration is out of scope. If an interviewer probes past this line, it is a Platform/DevOps question: "That's more in the platform team's domain; my focus is on the application side."
- **Hands-on on `kind` first, EKS later.** Phases 0 to 3 run locally on kind; Phase 4 is the real cluster.
- **Stack under test:** one 3-service Spring Boot stack (e.g. `api-gateway`, `order-service`, `payment-service`) carried through every phase.
- **Retrieval over memorisation.** Explain out loud, unscripted.

---

## Phase 0: Mental model
Declarative thinking and the cluster map. No cluster needed yet.

- [x] **Declarative vs imperative**: "I write YAML that says what I want; K8s figures out how." Contrast with `docker run`.
  - Stop here: reconciliation loop internals, informers, watch APIs.
- [x] **Cluster anatomy**: Cluster = Control Plane + Worker Nodes. Node = a machine (VM/bare metal).
  - Stop here: etcd internals, API Server architecture, Scheduler scoring algorithms.
- [x] **Pod as the unit**: 1+ containers sharing network namespace and storage. In practice 1 Pod = 1 container (your Spring Boot app).
  - Stop here: init containers, sidecar patterns, `shareProcessNamespace`.
- [x] **The control plane's job**: API Server = front door · Scheduler = "which node?" · Controller Manager = "is reality matching YAML?" · etcd = where desired state is stored.
  - Stop here: HA control plane, etcd tuning, API Server rate limiting.

✅ **Action item:** explain in 60 seconds to a non-technical person: "Why do I need Kubernetes if I already have Docker Compose?"
- [x] Action item done

## Phase 1: Core objects, hands-on
Hand-written YAML on kind.

- [x] **Pod spec**: `image`, `env`, `ports`, `command`, `args`. A Pod is ephemeral (can be deleted/rescheduled any time).
  - Stop here: volumes in depth (ConfigMap/Secret mounts only), lifecycle hooks (Phase 2).
- [x] **Deployment**: `replicas`, `selector`, `template`, `strategy` (RollingUpdate is default). Run `kubectl set image` and watch the rollout.
  - Stop here: `maxSurge` / `maxUnavailable` beyond knowing they exist, Recreate strategy.
- [x] **Service (ClusterIP)**: `order-service` calls `payment-service` by Service name (`payment-service.default.svc.cluster.local`). Virtual IP + label selector.
  - Stop here: NodePort, LoadBalancer, ExternalName, `sessionAffinity`, kube-proxy vs iptables vs IPVS.
- [x] **ConfigMap**: as env var (`valueFrom.configMapKeyRef`) or as a file. Non-sensitive config such as `DB_URL`, `FEATURE_FLAGS`.
  - Stop here: `subPath` mounts, immutable flag, the 1 MiB size limit.
- [x] **Secret**: same mechanics as ConfigMap, for passwords/tokens. Base64-encoded, **not** encrypted at rest by default. On EKS you would use AWS Secrets Manager + IRSA instead.
  - Stop here: sealed-secrets, external-secrets-operator, encryption-at-rest configuration.
- [x] **Namespace**: dev / staging / prod. Resources are namespace-scoped; Services are reachable by short name only within the same namespace.
  - Stop here: namespace ResourceQuotas, LimitRanges.
- [x] **Ingress**: one Ingress routes external HTTP to the `api-gateway` Service on a path. Needs an Ingress Controller (NGINX) to actually work.
  - Stop here: Ingress annotations, TLS termination, NGINX controller internals, Gateway API.
- [x] **Resource requests and limits**: requests = what the scheduler uses to place the Pod. Limits = hard cap; exceed memory → OOMKilled, exceed CPU → throttled. Set both for the Spring Boot app.
  - Stop here: QoS classes beyond knowing the names (Guaranteed/Burstable/BestEffort), CPU CFS quota mechanics.
- [x] **JVM in a container**: `-XX:MaxRAMPercentage=75` (or `-XX:MaxRAM=768m` for a 1 GB container). Total process memory ≠ heap.
  - Stop here: `UseContainerSupport` internals, deprecated `MaxRAMFraction` history.

✅ **Action item:** 3-service stack on kind, hand-written YAML, reachable via Ingress. You can point at any YAML and explain every field in one sentence.
- [x] Action item done

## Phase 2: Probes, scaling, graceful shutdown

- [x] **Liveness probe**: "Is the process alive?" Failure → container restart. Map to `/actuator/health/liveness`. Params: `initialDelaySeconds`, `periodSeconds`, `failureThreshold`.
  - Stop here: gRPC health checks, exec probes (HTTP only).
- [x] **Readiness probe**: "Can it take traffic?" Failure → removed from Service endpoints, no restart. Map to `/actuator/health/readiness`. Matters most for the DB-outage scenario.
  - Stop here: `successThreshold` (always 1 in practice).
- [x] **Startup probe**: "Has it finished starting?" Delays liveness/readiness until it passes. Critical for Spring Boot apps that take 30 to 60 s to start.
  - Stop here: how the three probes interact at the kubelet level.
- [x] **HPA**: scale replicas on CPU/memory. K8s creates/destroys Pods, so your DB connection pool is now N× larger. Fields: `minReplicas`, `maxReplicas`, `targetCPUUtilizationPercentage`.
  - Stop here: custom metrics (Prometheus adapter), HPA controller internals, metrics server, VPA, KEDA.
- [x] **Graceful shutdown**, in order: Pod marked Terminating (removed from Service endpoints, in parallel) → `preStop` hook runs first (e.g. `sleep 5` so the ALB can drain) → then SIGTERM → Spring Boot `server.shutdown=graceful` → in-flight requests complete → `terminationGracePeriodSeconds` expires (clock started at the very beginning, includes preStop) → SIGKILL. (Corrected: the original draft had SIGTERM before preStop.)
  - Stop here: kubelet termination internals, finalizers.
- [x] **The "DB outage" scenario**: liveness must NOT depend on the DB; readiness SHOULD. A DB blip with DB-dependent liveness causes mass restarts (thundering herd). Liveness = JVM alive; readiness = DB connectivity.
  - Stop here: circuit breakers (Resilience4j). That is application design, not K8s.

✅ **Action item:** all three probes on your Spring Boot app, an HPA scale event demonstrated on kind, graceful shutdown sequence explained in order without notes.
- [x] Action item done

## Phase 3: Helm + CI/CD pipeline

- [x] **Helm chart structure**: `Chart.yaml` (name, version), `values.yaml` (image tag, replicas, resources, env), `templates/` (`deployment.yaml`, `service.yaml`, `ingress.yaml` using `{{ .Values.* }}`).
  - Stop here: library functions, `tpl`, `toYaml`, custom helpers, subcharts.
- [x] **Helm commands**: `helm install`, `upgrade`, `rollback`, `get values`, `list`. `helm upgrade` is a rolling update under the hood.
  - Stop here: hooks, `--atomic`, `--wait`, release secrets in `kube-system`.
- [x] **Values per environment**: `values-dev.yaml`, `values-staging.yaml`, `values-prod.yaml` (image tags, replica counts, resource limits).
  - Stop here: Helmfile, Flux, Argo CD.
- [x] **GitHub Actions pipeline**: push → `docker build` → `docker push` to ECR → `helm upgrade --install my-app ./chart -f values-prod.yaml --kubeconfig <EKS>`. Know the `ecr-login` step and `--set image.tag=$GITHUB_SHA`.
  - Stop here: Jenkins, Argo CD, GitOps operators, multi-stage Dockerfiles beyond basics.
- [x] **What "GitOps-style" means**: Git is the source of truth for what is deployed; the pipeline is the mechanism. No operator needed to call it GitOps-style.
  - Stop here: Argo CD, Flux, GitOps methodology in depth.

✅ **Action item:** GitHub repo with Helm chart + GitHub Actions workflow that builds, pushes to ECR, and deploys to kind. You can walk through it in under 2 minutes.
- [x] Action item done

## Phase 4: AWS EKS

- [x] **EKS architecture**: AWS runs API Server, Scheduler, Controller Manager, etcd (control plane, across 3 AZs, untouched by you). You manage node groups (EC2 instances running your Pods).
  - Stop here: EKS Anywhere, Fargate, control plane upgrade process.
- [x] **Node groups**: set of EC2 instances with the same instance type + AMI; multiple allowed (e.g. `t3.medium` dev, `m5.large` prod). You set min/desired/max; the cluster autoscaler does the rest.
  - Stop here: Karpenter, custom AMIs, taints/tolerations.
- [x] **IRSA**: IAM Role → trust policy lets `sts.amazonaws.com` assume it, conditioned on the service account → annotate the K8s ServiceAccount with `eks.amazonaws.com/role-arn`. Pods then call AWS APIs (S3, Secrets Manager, CloudWatch) with scoped permissions.
  - Stop here: IAM policy design in depth, pod-identity-webhook, OIDC provider setup.
- [x] **VPC basics for EKS**: private subnets for nodes, public for the ALB; security groups on nodes; Pods get VPC IPs via the VPC CNI.
  - Stop here: VPC peering, Transit Gateway, custom CNI plugins (Calico, Cilium).
- [x] **What "managed" means**: AWS patches, monitors and scales the control plane; you get a kubeconfig and use `kubectl` as normal; the control plane costs $0.10/hr per cluster on standard support (checked against the AWS pricing page; $0.60/hr once a version is in extended support; re-check before quoting).
  - Stop here: pricing models, reserved capacity, the EKS SLA.

✅ **Action item:** 3-service stack on a real EKS cluster, deployed via Helm, IRSA configured (e.g. the app reads a secret from AWS Secrets Manager). One-sentence explanation of managed vs self-managed.
- [x] Action item done (deferred: do it once AWS + GitHub are set up)

## Phase 5: Observability + troubleshooting

- [x] **`kubectl get pods`**: read STATUS (Running, CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled), one sentence each.
  - Stop here: all Pod phases and conditions in the API.
- [x] **`kubectl describe pod`**: read the Events at the bottom (FailedScheduling, Back-off restarting failed container, Failed to pull image, Unhealthy). The answer usually lives here.
  - Stop here: full PodCondition API, `pod.status.conditions`.
- [x] **`kubectl logs`**: current container; `--previous` for the crashed one; `-c <container>` for multi-container Pods (you won't have these).
  - Stop here: log aggregation setup (Fluentd, CloudWatch agent).
- [x] **`kubectl exec`**: shell into a running Pod to check files, test connectivity (curl from inside), check env vars.
  - Stop here: `kubectl debug` (ephemeral containers), `kubectl port-forward` in depth.
- [x] **Spring Boot Actuator**: `/actuator/health` (liveness/readiness), `/actuator/metrics` (CPU, memory, HTTP latency, DB pool), `/actuator/env`. Enable with `spring-boot-starter-actuator` + `management.endpoints.web.exposure.include=health,metrics,env`.
  - Stop here: custom metrics, Micrometer registry config, Prometheus scrape annotations.
- [x] **Layered debugging**: 4-layer table (Java → Spring Boot → K8s → AWS), first thing to check per layer (e.g. K8s: `describe pod` events; AWS: ALB target group health).
  - Stop here: distributed tracing (Jaeger, X-Ray), Prometheus + Grafana dashboards.
- [x] **Common failure modes**: CrashLoopBackOff → app crashing on startup (logs) · ImagePullBackOff → wrong tag or ECR auth · OOMKilled → limit too low or JVM not configured · Pending → no node has enough resources.
  - Stop here: node-level issues (disk/PID pressure), scheduler debugging.

✅ **Action item:** take a deliberately broken Pod (wrong image tag, OOMKilled, or failing readiness) and diagnose it in under 3 minutes using only `kubectl`.
- [ ] Action item done

## Phase 6: Interview rehearsal
Retrieval practice, not new learning.

- [ ] **The 10 scenario questions**: answer each in 90 seconds, unscripted, recorded. Structure: "Here's what I'd do → here's why → here's what could go wrong." (Draft questions are listed at the bottom of this file.)
  - Stop here: word-for-word scripts, memorisation.
- [ ] **Framing**: "I deploy my Spring Boot microservices on EKS using Helm with a CI/CD pipeline." If asked about something skipped: "I haven't used that in production, but I understand it solves X."
  - Stop here: over-claiming.
- [ ] **The "I don't know" protocol**: "I haven't worked with [Gateway API / Istio / Karpenter] in depth. My understanding is that it [one sentence]. In my current setup I use [Ingress / no mesh / node groups with autoscaler]."
  - Stop here: bluffing, or "I'll look into it".
- [ ] **Follow-up depth**: if probed past your depth boundary, it is likely a DevOps/Platform-role signal. Redirect politely to the application side.
  - Stop here: answering a question you explicitly skipped.

✅ **Action item:** all 10 questions answered in 90 seconds each, unscripted, on a recording. If you stumble on one, spend 30 minutes back in that phase, not a full re-learn.
- [ ] Action item done

### The 10 scenario questions (draft, edit freely)
Each is answerable within the depth boundaries above. Answer as: what I'd do → why → what could go wrong.

1. **DB outage:** the database goes down for 30 seconds. What happens to your pods, and how should liveness and readiness be configured? (Phase 2)
2. **Zero-downtime deploy:** how do you roll out a new image version without dropping requests? Cover rolling update, readiness and graceful shutdown. (Phases 1, 2)
3. **Slow-starting app:** your Spring Boot service takes 60 s to start and keeps getting restarted. Diagnose and fix. (Phase 2)
4. **Pod OOMKilled:** a pod keeps restarting with OOMKilled. Walk through how you find the cause and fix it, including JVM settings. (Phases 1, 5)
5. **Service-to-service call:** `order-service` can't reach `payment-service`. What do you check, in order? (Phases 1, 5)
6. **Scaling:** traffic triples. How does HPA respond, and what side effects should you watch for, such as the DB connection pool? (Phase 2)
7. **Secrets and AWS access:** how does your app get a DB password or call S3 on EKS without hard-coded credentials? (Phases 1, 4)
8. **CI/CD walkthrough:** describe what happens from `git push` to running pods, and how you roll back a bad release. (Phase 3)
9. **Environments:** how do you run the same app across dev, staging and prod with different settings? (Phases 1, 3)
10. **Broken pod triage:** a pod is stuck in Pending, CrashLoopBackOff or ImagePullBackOff. What is your first `kubectl` command and what do you look for? (Phase 5)

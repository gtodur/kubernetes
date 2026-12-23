# Phase 1 action item: 3-service stack on kind, hand-written YAML, via Ingress

Goal: point at ANY line of YAML below and explain the field in one sentence.

## Target architecture
```
http://localhost/shop  ->  Ingress  ->  api-gateway  ->  order-service  ->  payment-service
                                        (nginx)          (nginx)            (http-echo)
```
- Namespace: `dev` (create it from `../namespaces.yaml`). Apply everything with `-n dev`.
- Stand-in apps, because there are no Spring Boot images here. api-gateway and order-service are nginx
  reverse proxies configured from a ConfigMap; payment-service is http-echo (already written, see the reference file).
- Each service = one Deployment + one ClusterIP Service. Only api-gateway is exposed, through the Ingress.

## Files to write (payment-service.yaml is the reference)
| File | You write | Must contain |
|---|---|---|
| `payment-service.yaml` | DONE (reference) | Deployment, Service, resources |
| `order-service.yaml` | yes | ConfigMap (nginx config as a file), Deployment mounting it, Service, resources |
| `api-gateway.yaml` | yes | ConfigMap, Deployment mounting it, Service, resources |
| `ingress.yaml` | yes | Ingress: path `/shop` -> `api-gateway` Service |

## Checklist (covers every Phase 1 item)
- [ ] Pod spec: image, args/env, ports in every Deployment's template
- [ ] Deployment: replicas, selector/labels matching, RollingUpdate default
- [ ] Service: order-service calls payment-service BY NAME; api-gateway calls order-service BY NAME
- [ ] ConfigMap: nginx config mounted as a FILE; one non-secret value passed as an ENV var via `configMapKeyRef` (optional)
- [ ] Secret: (optional) a fake API key as env var in order-service
- [ ] Namespace: everything in `dev`
- [ ] Ingress: one rule, `/shop` to api-gateway
- [ ] Requests AND limits on every container
- [ ] JVM flag: add `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75` env on order-service, with a comment on where a real Spring Boot app would use it (nginx ignores it)

## nginx config to put in each ConfigMap (key `default.conf`)
Mount the ConfigMap as a volume at `/etc/nginx/conf.d` (whole directory, so no subPath needed).

order-service, forwards everything to payment-service:
```
server {
  listen 8080;
  location / {
    proxy_pass http://payment-service;
  }
}
```
api-gateway, same idea, forwarding to order-service (change the name).

Use image `nginx:1.27-alpine`, containerPort 8080.

## Gotcha to watch for
nginx resolves `proxy_pass` hostnames when it STARTS. If the target Service doesn't exist yet, nginx crashes
(`host not found in upstream`) -> CrashLoopBackOff. Apply in order: payment-service, order-service, api-gateway, ingress.
Diagnose with `kubectl logs <pod>`; it fixes itself once the Service exists and the Pod restarts.

## Verify
- `GET http://localhost/shop` returns `payment-service OK (served by payment-service-...)`; repeat to see both replicas.
- `kubectl get endpoints -n dev` shows IPs behind all three Services.

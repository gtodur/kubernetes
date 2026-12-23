# Phase 5, item 5: Spring Boot Actuator (read-only notes)

## Setup (2 lines)
build.gradle:
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
application.properties:
    management.endpoints.web.exposure.include=health,metrics,env
    management.endpoint.health.probes.enabled=true      # adds /actuator/health/liveness and /readiness

Already in this repo (metrics only): kafka/order-pipeline/{order,inventory,notification}-service.

## Endpoints
| Endpoint | Answers |
|---|---|
| /actuator/health | is the app UP (and DB, Kafka etc. if configured) |
| /actuator/health/liveness | "restart me?" -> livenessProbe (must NOT depend on the DB) |
| /actuator/health/readiness | "send me traffic?" -> readinessProbe (may depend on the DB) |
| /actuator/metrics | list of metric names; /actuator/metrics/jvm.memory.used etc. for one |
| /actuator/env | effective config properties (values are masked by default in recent Boot; check yours) |

## Probe wiring in the Deployment
    livenessProbe:  { httpGet: { path: /actuator/health/liveness,  port: 8080 } }
    readinessProbe: { httpGet: { path: /actuator/health/readiness, port: 8080 } }
    startupProbe:   { httpGet: { path: /actuator/health/liveness,  port: 8080 }, failureThreshold: 30, periodSeconds: 5 }

## Safety
- Expose only what you need; never expose /env or /heapdump to the internet.
- Consider a separate management.server.port not routed by the Ingress.

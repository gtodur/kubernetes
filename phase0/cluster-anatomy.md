# Cluster anatomy (Phase 0, item 2)

```
                        CLUSTER
 ┌───────────────────────────────────────────────────────┐
 │  CONTROL PLANE (the brain; on EKS, run by AWS)        │
 │   API Server · Scheduler · Controller Manager · etcd  │
 └───────────────▲───────────────────────────────────────┘
                 │ kubectl / kubelets talk to the API Server only
   ┌─────────────┴─────────────┬─────────────────────────┐
   │ WORKER NODE 1             │ WORKER NODE 2           │
   │ (a VM / EC2 instance)     │ (a VM / EC2 instance)   │
   │  kubelet                  │  kubelet                │
   │  [Pod] [Pod]              │  [Pod] [Pod] [Pod]      │
   └───────────────────────────┴─────────────────────────┘
```

- Control plane decides. Worker nodes run your Pods.
- Node = one machine. Your Spring Boot containers never run on the control plane.
- Stop here: etcd internals, API Server architecture, Scheduler scoring.

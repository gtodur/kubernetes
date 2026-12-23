# What happens on `kubectl apply -f web-deployment.yaml` (Phase 0, item 4)

Simplified to the level you need. Not a spec of the real internals.

```
 you ──kubectl apply──▶ API Server ──stores desired state──▶ etcd
                            │
        Controller Manager ─┤ "Deployment wants 3 Pods, 0 exist" → creates 3 Pod records
                            │
        Scheduler ──────────┤ "these 3 Pods have no node" → picks a node for each
                            │
        kubelet (on node) ──┘ "a Pod is assigned to me" → starts the container
```

| Component | One-line job |
|---|---|
| API Server | Front door. Every request (yours and the others') goes through it |
| etcd | The database holding desired state. Only the API Server talks to it |
| Scheduler | "Which node should this new Pod run on?" |
| Controller Manager | "Does reality match the YAML?" If not, create or delete things |

- The kubelet (on each node) is not part of the control plane. It is the worker-side agent.
- Stop here: HA control plane, etcd tuning, API Server rate limiting.

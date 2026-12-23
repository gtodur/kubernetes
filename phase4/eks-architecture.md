# EKS architecture (Phase 4, item 1)

```
 ┌──────────────── AWS-managed (you never see these machines) ────────────────┐
 │  CONTROL PLANE: API Server · Scheduler · Controller Manager · etcd         │
 │  runs across 3 Availability Zones, patched and scaled by AWS               │
 └───────────────────────────────▲────────────────────────────────────────────┘
                                 │  kubectl + kubelets talk to the API Server endpoint
 ┌──────────────── Your account: node group(s) of EC2 instances ──────────────┐
 │  AZ-a: [EC2 node: kubelet + your Pods]   AZ-b: [EC2 node ...]  AZ-c: ...   │
 └────────────────────────────────────────────────────────────────────────────┘
```

| | You manage | AWS manages |
|---|---|---|
| Control plane | nothing | everything |
| Worker nodes (node groups) | instance type, min/desired/max count | (with managed node groups) provisioning and updates, not capacity choices |
| Your Pods, YAML, Helm charts | yes | no |

- Same `kubectl` and same YAML as on kind. Only the cluster behind the kubeconfig changes.
- Stop here: EKS Anywhere, Fargate, control plane upgrade process.

# Phase 4, item 5: What "managed" means (read-only notes)

| | You (EKS) | AWS (EKS) |
|---|---|---|
| Control plane (API server, etcd, scheduler, controllers) | consume via kubeconfig + kubectl | runs, patches, scales, replicates across 3 AZs |
| Worker nodes | choose type/size, upgrade node AMIs (managed node groups automate much of it) | provides the node-group machinery |
| Your apps, Helm, ingress, IRSA, observability | everything | nothing |
| K8s version upgrades | you trigger and test them | makes versions available |

Self-managed (kubeadm, etc.): you run etcd, certs, API servers, backups, upgrades yourself.

## Cost (checked against AWS pricing page; re-check before quoting a client)
- Control plane: $0.10 per cluster-hour on standard support (~$73/month).
- Version past standard support (14 months) enters extended support: $0.60/hr per cluster. Extended support is on by default.
- Nodes (EC2), NAT gateway, ALB, data transfer are billed separately and usually cost more than the control plane.

## One-sentence answer
"Managed means AWS runs and patches the Kubernetes control plane for me, while I still own the nodes' sizing, my workloads, and version upgrade timing."

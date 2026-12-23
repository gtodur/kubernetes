# Phase 4, item 4: VPC basics for EKS (read-only notes, nothing to apply)

```
VPC 10.0.0.0/16  (your private network in one AWS region)
│
├── AZ a                          ├── AZ b
│   ├── public subnet  10.0.0.0/24    ├── public subnet  10.0.1.0/24
│   │     ALB (internet-facing)       │     ALB (same ALB spans AZs)
│   │     NAT gateway                 │
│   └── private subnet 10.0.10.0/24   └── private subnet 10.0.11.0/24
│         worker nodes + Pods               worker nodes + Pods
│
└── Internet Gateway (public subnets route 0.0.0.0/0 here)
    NAT gateway      (private subnets route 0.0.0.0/0 here: outbound only)
```

## Terms
- VPC: your isolated network, one CIDR range (e.g. 10.0.0.0/16), lives in one region.
- Subnet: a slice of the VPC in ONE AZ. "Public" = its route table sends 0.0.0.0/0 to an Internet Gateway.
  "Private" = no such route; outbound goes via a NAT gateway.
- Security group: stateful firewall attached to an ENI (node/ALB). Allow rules only.
- VPC CNI: gives each Pod a real VPC IP from the node's subnet, so Pods are directly routable inside the VPC.

## Traffic paths
- User -> ALB (public subnet) -> Pod IP (private subnet).
- Pod -> internet (ECR pull, Secrets Manager): private subnet -> NAT gateway -> Internet Gateway.
- ALB security group allows 443 from the internet; node security group allows traffic only from the ALB SG.

## Failure patterns
- Nodes can't pull images / join: private subnet has no NAT route (or VPC endpoints) -> ImagePullBackOff, nodes NotReady.
- Pods stuck ContainerCreating with "failed to assign an IP": subnet ran out of IPs (small CIDR, VPC CNI uses many IPs per node).
- ALB not created from Ingress: subnets missing the tags the load balancer controller looks for (kubernetes.io/role/elb, kubernetes.io/role/internal-elb).
- Health checks fail / 502s: node SG doesn't allow the ALB SG to reach the Pod port.

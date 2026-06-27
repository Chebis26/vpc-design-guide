# VPC Design Guide

[![AWS](https://img.shields.io/badge/AWS-VPC_Design-FF9900?logo=amazon-aws)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/Terraform-1.7+-623CE4?logo=terraform)](https://www.terraform.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Enterprise VPC design guide: CIDR planning, subnet strategy, multi-account networking, security zoning, scalable patterns, and a decision framework for every major VPC design choice.

---

## VPC Design Decision Framework

```
STEP 1: Define the IP address plan (non-negotiable, hard to change later)
  ├── Total RFC1918 space available: 10.0.0.0/8 (16M IPs)
  ├── VPCs needed: ~50 now, plan for 500
  ├── Assign /16 per VPC (65K IPs each)
  └── Use non-overlapping ranges across ALL sites (on-prem + cloud)

STEP 2: Choose connectivity model
  ├── < 10 VPCs: VPC Peering (no cost, no transit)
  ├── 10-50 VPCs: Transit Gateway (hub-and-spoke, segmented routing)
  └── 50+ VPCs: Transit Gateway + AWS Network Manager

STEP 3: Design subnet tiers
  ├── How many AZs? Always 3 (resilience > cost for prod)
  ├── Public subnets: Only for ALB, NAT GW, Bastion
  ├── Private subnets: App/compute layer
  └── Data subnets: RDS, ElastiCache, OpenSearch

STEP 4: Define security model
  ├── Security Groups: instance-level, stateful, allow-list
  ├── NACLs: subnet-level, stateless, explicit deny rules
  └── Network Firewall: VPC-level, L7 inspection (for prod/regulated)
```

---

## CIDR Allocation Plan

```
Enterprise IP Allocation (10.0.0.0/8 total space):

  PRODUCTION REGION (us-east-1): 10.100.0.0/14  (262K IPs for ~4 VPCs)
    ├── prod-vpc-a:        10.100.0.0/16
    ├── prod-vpc-b:        10.101.0.0/16
    ├── prod-vpc-c:        10.102.0.0/16
    └── (reserved):        10.103.0.0/16

  SHARED SERVICES:            10.200.0.0/14
    ├── shared-services:   10.200.0.0/16  (DNS, tooling, PrivateLink)
    ├── security/inspect:  10.201.0.0/16  (Network Firewall, NVA)
    ├── log-archive:       10.202.0.0/16
    └── (reserved):        10.203.0.0/16

  DEVELOPMENT:                10.150.0.0/14
    ├── dev-a:             10.150.0.0/16
    ├── dev-b:             10.151.0.0/16
    └── (per-team pools)

  DR REGION (us-west-2):      10.110.0.0/14  (mirror of prod)

  ON-PREMISES:                10.10.0.0/14   (existing, DO NOT overlap)
    ├── dc-chicago:        10.10.0.0/16
    ├── dc-detroit:        10.20.0.0/16
    └── dc-dallas:         10.30.0.0/16
```

---

## Subnet Sizing Reference

```
VPC: 10.100.0.0/16 (65,536 IPs)
│
├── PUBLIC SUBNETS (for ALB, NAT GW only)
│   ├── public-us-east-1a: 10.100.0.0/24   (256 IPs, 251 usable)
│   ├── public-us-east-1b: 10.100.1.0/24
│   └── public-us-east-1c: 10.100.2.0/24
│
├── PRIVATE SUBNETS (app/compute layer)
│   ├── private-us-east-1a: 10.100.10.0/24  (256 IPs each)
│   ├── private-us-east-1b: 10.100.11.0/24
│   └── private-us-east-1c: 10.100.12.0/24
│
├── DATA SUBNETS (RDS, ElastiCache, OpenSearch)
│   ├── data-us-east-1a: 10.100.20.0/24
│   ├── data-us-east-1b: 10.100.21.0/24
│   └── data-us-east-1c: 10.100.22.0/24
│
├── TGW SUBNETS (Transit Gateway attachments — /28 minimum)
│   ├── tgw-us-east-1a: 10.100.30.0/28    (16 IPs — TGW only needs a few)
│   ├── tgw-us-east-1b: 10.100.30.16/28
│   └── tgw-us-east-1c: 10.100.30.32/28
│
└── RESERVED for future use: 10.100.50.0/22 through 10.100.255.0/24
```

---

## Pattern: Shared Services VPC

```
Why a Shared Services VPC?
  ✓ Centralise DNS, NTP, AD, monitoring, image scanning
  ✓ Save money: one set of VPC endpoints instead of per-VPC
  ✓ Single place to manage access to internal tools
  ✓ PrivateLink to expose services to other VPCs without routing

Services hosted in Shared Services VPC:
  • Route 53 Resolver Inbound/Outbound endpoints (hybrid DNS)
  • AWS Directory Service (Active Directory)
  • ECR Pull-through cache (centralise image pulls)
  • VPC Interface Endpoints (shared across org via PrivateLink)
  • Internal NLB + PrivateLink endpoints (expose to spoke VPCs)
  • Monitoring tooling (Prometheus, Grafana, etc.)
```

---

## Pattern: Per-Environment Isolation

```
ISOLATION LEVEL COMPARISON:

Level 1 — Subnets (soft isolation)
  ✓ Same VPC, different subnets + Security Groups
  ✗ Shared NAT Gateway, IGW, VPC endpoints
  Use for: dev tiers within a single dev VPC

Level 2 — VPCs (medium isolation)
  ✓ Separate routing, separate flow logs
  ✓ Independent security groups
  ✗ Same AWS account
  Use for: staging vs production within one account

Level 3 — AWS Accounts (hard isolation)
  ✓ Separate IAM, separate billing, separate blast radius
  ✓ SCPs enforce guardrails independently
  ✗ More complex cross-account connectivity
  Use for: production vs non-production (MANDATORY at enterprise scale)

RECOMMENDED:
  Prod account    → Prod VPC (10.100.0.0/16)
  Staging account → Staging VPC (10.102.0.0/16)
  Dev account     → Dev VPC (10.150.0.0/16)
  (Each connected via Transit Gateway)
```

---

## Common VPC Design Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| /24 VPC CIDR | Only 256 IPs total — runs out immediately | Use /16 minimum |
| Overlapping CIDRs with on-prem | Peering/DX fails — can't route | Plan CIDR space centrally before any deployment |
| Public IPs on app servers | Direct attack surface | Put apps in private subnets, use ALB |
| One NAT GW for all AZs | Single AZ failure = all internet access lost | One NAT GW per AZ |
| Default VPC for production | No control over CIDR, shared with other defaults | Always create custom VPC |
| Largest /8 subnet possible | Wastes RFC1918 space fast | Right-size: /16 per VPC, /24 per subnet |
| No Transit Gateway subnets | Can't attach TGW later without re-IP | Always reserve /28 per AZ for TGW |

## License

MIT License

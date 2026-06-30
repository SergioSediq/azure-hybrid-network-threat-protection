# Architecture — Hybrid Network Threat Protection

## Problem

Hybrid cloud architectures expose **east-west and north-south attack paths** between on-premises datacenters and Azure workloads. Perimeter-only security is insufficient.

## Hub-and-spoke design

| Network | CIDR (default lab) | Purpose |
|---------|-------------------|---------|
| Hub VNet | 10.0.0.0/16 | Firewall, ExpressRoute Gateway |
| AzureFirewallSubnet | 10.0.1.0/24 | Azure Firewall Premium |
| GatewaySubnet | 10.0.2.0/24 | ExpressRoute Gateway |
| Spoke VNet | 10.1.0.0/16 | Application workloads |
| Workload subnet | 10.1.1.0/24 | VMs / PaaS endpoints |

## Traffic steering

- Spoke subnets use **UDRs** pointing default route to hub firewall private IP
- On-prem traffic enters via **ExpressRoute** → ER Gateway → Firewall → Spoke
- All flows logged to **Log Analytics** for SOC review

## When to use

- Regulated industries requiring **inspected hybrid connectivity**
- Centralized **egress filtering** from multiple spoke VNets
- **IDPS** on traffic crossing the hybrid boundary

## Production notes

- ExpressRoute requires a **connectivity provider** circuit (not included in Terraform alone)
- TLS inspection needs **certificate deployment** and change management
- Test failover and ER circuit redundancy in production designs

Full lab: [LAB_GUIDE.md](LAB_GUIDE.md)

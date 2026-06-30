# 🛡️ Hybrid Network Threat Protection on Azure

Production-ready hub-and-spoke hybrid network security on Azure with Firewall Premium, ExpressRoute Gateway, centralized logging, and advanced threat protection for enterprise on-premises to cloud connectivity.

![Azure](https://img.shields.io/badge/Azure-Firewall_Premium-0078D4.svg)
![ExpressRoute](https://img.shields.io/badge/ExpressRoute-Hybrid-0078D4.svg)
![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA.svg)
![Status](https://img.shields.io/badge/Status-Production-success.svg)

---

## 🔍 Overview

Enterprise-grade **hybrid network security architecture** on **Azure**, demonstrating centralized threat protection, private connectivity, and comprehensive monitoring between on-premises datacenters and cloud workloads. Built for organizations requiring inspected, high-performance hybrid networking.

**Key Achievements:**
- ✅ Hub-and-spoke VNet topology with centralized Azure Firewall Premium
- ✅ ExpressRoute Gateway for private on-premises connectivity
- ✅ IDPS, TLS inspection, URL filtering, and threat intelligence
- ✅ User-defined routes forcing spoke traffic through firewall
- ✅ Log Analytics workspace with firewall diagnostics and workbooks
- ✅ Terraform and Bicep Infrastructure as Code

---

## 🏛️ Architecture

### Network Design

**Hub Virtual Network (10.0.0.0/16):**
- **Azure Firewall Premium**: Central security inspection point
- **ExpressRoute Gateway**: Private hybrid connectivity
- **AzureFirewallSubnet**: Dedicated firewall subnet
- **GatewaySubnet**: ExpressRoute termination

**Spoke Virtual Network (10.1.0.0/16):**
- **Workload Subnet**: Application VMs and PaaS endpoints
- **UDR Routing**: All egress routed through hub firewall
- **VNet Peering**: Connected to hub for inspected transit

**On-Premises:**
- **ExpressRoute Circuit**: Private dedicated connectivity (provider required)
- **BGP Routing**: Dynamic route exchange with Azure

**Monitoring:**
- **Log Analytics Workspace**: Centralized firewall and flow logs
- **Azure Monitor Workbooks**: Firewall analytics dashboards
- **Diagnostic Settings**: Full traffic and threat log capture

```mermaid
graph TB
    ONPREM[On-Premises] --> ER[ExpressRoute Circuit]
    ER --> ERGW[ExpressRoute Gateway]
    ERGW --> HUB[Hub VNet]
    HUB --> FW[Azure Firewall Premium]
    FW --> SPOKE[Spoke VNet / Workloads]
    FW --> LA[Log Analytics]
```

📖 **Further reading:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/LAB_GUIDE.md](docs/LAB_GUIDE.md)

---

## ✨ Features

### Advanced Threat Protection
- **Azure Firewall Premium:** Next-gen firewall with IDPS and TLS inspection
- **Threat Intelligence:** Microsoft-managed threat feeds
- **URL Filtering:** Category-based web access control
- **IDPS Signatures:** Intrusion detection and prevention rules
- **Firewall Policy:** Centralized rule management across firewalls

### Hybrid Connectivity
- **ExpressRoute Gateway:** Private, predictable hybrid bandwidth
- **Hub-and-Spoke Topology:** Scalable multi-spoke expansion pattern
- **BGP Support:** Dynamic routing with on-premises networks
- **Forced Tunneling:** UDRs ensure all spoke traffic is inspected

### Network Security
- **Micro-Segmentation:** Spoke isolation with hub inspection
- **Deny-by-Default Rules:** Explicit allow lists for approved flows
- **DNAT Rules:** Controlled inbound access to spoke workloads
- **Network Rules:** L3/L4 filtering with FQDN support

### Monitoring & Compliance
- **Log Analytics Integration:** All firewall logs centralized
- **Azure Workbooks:** Pre-built firewall analytics views
- **KQL Queries:** Validation queries for allowed/denied traffic
- **Audit Trail:** Full packet and rule match logging

---

## 📊 Results

| Metric | Value | Impact |
|--------|-------|--------|
| **Topology** | Hub-and-spoke | Centralized security enforcement |
| **Inspection** | Firewall Premium | IDPS + TLS + URL filtering |
| **Hybrid Path** | ExpressRoute | Private, low-latency connectivity |
| **Routing** | UDR forced tunnel | 100% spoke traffic inspected |
| **Logging** | Log Analytics | SOC-ready audit trail |
| **Deploy Time** | ~15 minutes | Core infra via Terraform |

**Security Outcomes:**
- **Single inspection point:** All inter-spoke and hybrid traffic via firewall
- **Threat blocking:** IDPS and threat intel stop known attacks
- **Visibility:** Full flow logs for incident investigation
- **Compliance ready:** Centralized logging for regulated industries

---

## 🖥️ How to Run

### Prerequisites
- Azure subscription with networking permissions
- Azure CLI 2.60+
- Terraform 1.5+
- ExpressRoute circuit (for full hybrid test; infra deploys without live circuit)
- Understanding of hub-spoke networking and BGP

### Quick Start

**1. Clone Repository**
```bash
git clone https://github.com/SergioSediq/azure-hybrid-network-threat-protection.git
cd azure-hybrid-network-threat-protection
```

**2. Deploy with Terraform**
```bash
az login
cd terraform
terraform init
terraform plan
terraform apply
```

**Expected Runtime:** ~12–15 minutes

**Output:** Hub/spoke VNets, Azure Firewall Premium, ER Gateway, Log Analytics, UDRs, diagnostic settings

**3. Verify Firewall**
```bash
az network firewall show \
  --resource-group $(terraform output -raw resource_group_name) \
  --name $(terraform output -raw firewall_name) \
  --query provisioningState
```

**4. Query Firewall Logs (Log Analytics)**
```kusto
AzureDiagnostics
| where ResourceType == "AZUREFIREWALLS"
| where msg_s contains "Allow" or msg_s contains "Deny"
| take 20
```

**5. Validate UDR Routing**
```bash
az network route-table route list \
  --resource-group $(terraform output -raw resource_group_name) \
  --route-table-name $(terraform output -raw spoke_route_table_name) \
  -o table
```

### Alternative: Bicep Deployment
```bash
cd bicep
az deployment group create \
  --resource-group rg-hybrid-security \
  --template-file main.bicep \
  --parameters parameters.json
```

### Cleanup
```bash
cd terraform
terraform destroy
# or: ./scripts/destroy.sh
```

> **⚠️ Cost Warning:** Azure Firewall Premium + ExpressRoute Gateway cost ~$800–1,200/month. Destroy immediately after lab completion.

---

## 📦 Technologies

**Azure Services:**
- Azure Firewall Premium
- Azure ExpressRoute Gateway
- Virtual Network & VNet Peering
- Route Tables (UDR)
- Log Analytics Workspace
- Azure Monitor Workbooks
- Network Security Groups

**Infrastructure as Code:**
- Terraform 1.5+
- Azure Bicep

**Languages:**
- HCL (Terraform)
- Bicep
- KQL (log queries)

---

## 📁 Project Structure

```
azure-hybrid-network-threat-protection/
├── terraform/                 # Hub-spoke hybrid security IaC
│   ├── main.tf               # VNets, firewall, ER GW, UDRs, diagnostics
│   ├── variables.tf
│   ├── outputs.tf
│   └── versions.tf
├── bicep/
│   ├── main.bicep
│   └── parameters.json
├── scripts/
│   ├── deploy.sh
│   └── destroy.sh
├── docs/
│   ├── ARCHITECTURE.md
│   └── LAB_GUIDE.md
├── README.md
├── LICENSE
└── .gitignore
```

---

## 💡 Key Features Demonstrated

### Hybrid Cloud Security
- Enterprise pattern for on-prem + Azure connectivity
- Centralized inspection without per-spoke firewalls
- ExpressRoute private path bypassing public internet

### Azure Firewall Premium
- IDPS and TLS inspection capabilities
- Threat intelligence integration
- Policy-driven rule management at scale

### Network Engineering
- Hub-spoke with forced tunneling via UDRs
- BGP hybrid routing concepts
- Log Analytics for SOC workflows

---

## 🎯 Use Cases

**For Network Engineers:**
- Reference hub-spoke + firewall architecture on Azure
- Terraform templates for hybrid landing zones
- UDR and peering patterns for inspected transit

**For Security Engineers:**
- IDPS and threat intel demonstration for interviews
- Centralized hybrid traffic inspection story
- Aligns with KPMG cloud security / CSPM background

**For Enterprise / Banking:**
- Regulated hybrid connectivity patterns
- Audit-friendly centralized logging
- Defense-in-depth for cloud migration programs

---

## 🔮 Future Enhancements

- [ ] Azure DDoS Protection Standard on public endpoints
- [ ] VPN Gateway as ExpressRoute backup path
- [ ] Azure Private DNS zones for hybrid name resolution
- [ ] Microsoft Sentinel integration for SIEM alerting
- [ ] Multiple spoke VNets with shared hub firewall
- [ ] Azure Virtual WAN migration path
- [ ] Automated firewall rule testing in CI/CD

---

## 📧 Contact

**Sergio Sediq**  
📧 sediqsergio@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/sedyagho) | [GitHub](https://github.com/SergioSediq)

---

## 📄 License

This project is open source and available under the MIT License.

---

⭐ **Star this repo if you found it helpful!**

*Built with ❤️ for hybrid network security on Azure*

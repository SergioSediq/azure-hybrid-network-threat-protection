# Hybrid Network Threat Protection with Azure Firewall Premium

Expert Azure lab: **hub-and-spoke hybrid security** with **Azure Firewall Premium** (IDPS, TLS inspection, threat intel), **ExpressRoute Gateway**, and **Azure Monitor** for centralized hybrid threat protection.

![Azure](https://img.shields.io/badge/Azure-Firewall_Premium-0078D4.svg)
![ExpressRoute](https://img.shields.io/badge/ExpressRoute-Hybrid-0078D4.svg)
![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA.svg)
![Expert](https://img.shields.io/badge/Level-Expert-red.svg)

---

## Overview

Hybrid enterprises need **private, inspectable connectivity** between on-premises and Azure — not hairpinning over the public internet without controls. This project deploys:

- **Hub VNet** with **Azure Firewall Premium** (IDPS, URL filtering, TLS inspection)
- **ExpressRoute Gateway** for private on-prem ↔ Azure connectivity
- **Spoke VNet** for application workloads with **UDR** traffic steering through firewall
- **Log Analytics + Azure Monitor** workbooks for firewall diagnostics
- **Firewall Policy** with layered allow/deny rules and threat intelligence

Aligns with **cloud security / network engineering** roles and my KPMG multi-cloud CSPM background.

**Estimated lab time:** ~150 minutes | **Difficulty:** Expert

> **Cost warning:** Firewall Premium + ExpressRoute Gateway are **premium services (~$800–1200/month)**. Use for learning; destroy when done.

---

## Architecture

```mermaid
graph TB
    ONPREM[On-Premises] --> ER[ExpressRoute Circuit]
    ER --> ERGW[ExpressRoute Gateway]
    ERGW --> HUB[Hub VNet]
    HUB --> FW[Azure Firewall Premium]
    FW --> SPOKE[Spoke VNet / Workloads]
    FW --> LA[Log Analytics]
    LA --> WB[Firewall Workbooks]
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/LAB_GUIDE.md](docs/LAB_GUIDE.md).

---

## What's included

| Path | Description |
|------|-------------|
| `terraform/` | Hub/spoke VNets, Firewall Premium, ER Gateway, UDRs, diagnostics |
| `bicep/` | Azure-native deployment option |
| `scripts/` | Deploy / destroy scripts |
| `docs/LAB_GUIDE.md` | Full Expert lab with validation KQL queries |

---

## Quick start (Terraform)

### Prerequisites

- Azure subscription with networking permissions
- Azure CLI 2.60+
- Terraform 1.5+
- For full hybrid test: ExpressRoute circuit (lab can deploy infra without live circuit)

```bash
az login
cd terraform
terraform init
terraform plan
terraform apply
```

### Validate

```bash
# Verify firewall provisioning state
az network firewall show -g <rg> -n <firewall-name> --query provisioningState

# Query firewall logs in Log Analytics (see LAB_GUIDE.md for KQL)
```

### Cleanup

```bash
terraform destroy
```

---

## Security features

| Feature | Firewall Premium capability |
|---------|----------------------------|
| IDPS | Signature-based intrusion detection/prevention |
| TLS inspection | Decrypt and inspect HTTPS (where configured) |
| URL filtering | Category-based web filtering |
| Threat intelligence | Microsoft threat feeds |
| Centralized logging | Diagnostics to Log Analytics |
| Forced tunneling | UDRs route spoke traffic via hub firewall |

---

## Author

**Sergio Sediq**

- [GitHub](https://github.com/SergioSediq)
- [LinkedIn](https://www.linkedin.com/in/sedyagho/)
- sediqsergio@gmail.com

---

## Attribution

Infrastructure recipes and IaC adapted from [mzazon/cloud-projects](https://github.com/mzazon/cloud-projects) ([cloudprojects.dev](https://cloudprojects.dev/)).

## License

MIT

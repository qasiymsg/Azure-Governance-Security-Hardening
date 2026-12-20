# Azure Governance and Security Hardening

Hands-on Microsoft Azure lab demonstrating resource governance, policy enforcement, compliance remediation, deletion protection, and storage account hardening.

## Project overview

The objective was to implement a dedicated Azure governance boundary that restricts applicable resource deployments to East US, requires a CostCenter tag, protects a network security group against accidental deletion, and demonstrates defense in depth for cloud storage.

**Result:** Both negative deployment tests were denied, both positive deployment tests succeeded, the existing VNet was manually tagged, and the NSG deletion attempt was blocked by a resource lock. The hardened storage account was deployed successfully and its security configuration was verified. At the final captured compliance checkpoint, both lab policy assignments reported 100% compliance (2 of 2 evaluated resources). The final inventory contains three resources; the storage account had not appeared in that compliance checkpoint.

## Architecture

![Logical governance architecture](docs/architecture.svg)

The arrows represent management-plane policy evaluation and resource scope, not workload traffic. The NSG is standalone (no subnet or NIC associations); the storage account is not connected to the VNet by a private endpoint.

| Resource | Purpose |
|---|---|
| Dedicated resource group (East US) | Policy assignment boundary; governance tags |
| Virtual network | Region allow/deny testing and manual tag remediation; 10.0.0.0/16 with default subnet 10.0.0.0/24 |
| Network security group | Required-tag allow/deny testing and deletion protection |
| Storage account | Standard GPv2 LRS; identity, network, encryption and recovery settings |

## Technologies

- Azure portal and Azure Resource Manager
- Azure Policy (built-in policies, parameters, assignment scope, Deny effect)
- Azure Activity Log and JSON event analysis
- Azure resource locks (Delete / CanNotDelete)
- Azure Virtual Network and Network Security Group
- Azure Blob Storage, Microsoft Entra authorization settings, TLS, encryption and recovery controls
- VS Code, Git and GitHub

## Governance controls

| Control | Observed configuration |
|---|---|
| Approved resource location | Built-in Allowed locations; East US only for applicable resources in lab scope |
| Resource tagging | Built-in Require a tag on resources; CostCenter required, no specific value enforced |
| Enforcement | Default mode; Deny |
| Existing-resource remediation | Manual addition of CostCenter=IT-001 to VNet |
| Deletion protection | Resource-level Delete lock on the NSG |

Both policies were scoped to the dedicated resource group, not the whole subscription. The built-in regional policy has resource-type and global-location exceptions; it is not a separate resource-group location policy. The tag policy checks the tag's presence, not whether the value is a valid departmental cost code.

## Storage account hardening

| Control | Configuration |
|---|---|
| Public network access | Disabled; no private endpoint configured |
| Anonymous blob access / Shared Key | Disabled / disabled |
| Azure portal default authorization | Microsoft Entra ID |
| Secure transfer / minimum TLS | Enabled / 1.2 |
| Encryption at rest | Microsoft-managed keys |
| Infrastructure encryption | Enabled |
| Blob and container soft delete | Enabled; 7 days each |
| Classic file-share soft delete | Enabled; 7 days (creation review evidence) |
| Blob versioning | Enabled; keep all versions at capture |
| Cross-tenant object replication | Disabled |
| Copy-source restriction (preview) | Storage accounts in the same Microsoft Entra tenant |
| Governance tags | CostCenter=IT-001; Project=Azure-Lab-05; Environment=Lab; Department=Cloud-Operations |

The copy-source setting is not a general data-exfiltration control. Defender for Storage was not selected at creation; effective subscription-level coverage was not independently verified. No data was uploaded, and data-plane access, recovery, key rotation and workload connectivity were not tested.

## Validation results

| Check | Observed result | Evidence |
|---|---|---|
| Unauthorized region | West US 2 VNet denied | [08](screenshots/08-unauthorized-region-policy-denied.png), [08b](screenshots/08b-unauthorized-region-policy-denial-json.png) |
| Approved region | East US VNet deployed | [10](screenshots/10-authorized-region-deployment-success.png) |
| Required tag | Existing VNet reported non-compliant | [14](screenshots/14-required-tag-policy-noncompliance.png) |
| Missing tag | East US NSG rejected: RequestDisallowedByPolicy | [15b](screenshots/15b-missing-tag-deployment-denied.png) |
| Required tag present | Tagged NSG deployed | [16](screenshots/16-required-tag-deployment-configuration.png), [17](screenshots/17-required-tag-deployment-success.png) |
| Manual remediation | 100% compliance (2/2 evaluated) after tag added | [18](screenshots/18-existing-vnet-costcenter-tag-remediation.png), [19](screenshots/19-required-tag-policy-compliance-after-remediation.png) |
| Resource lock | Delete lock verified; deletion blocked | [21](screenshots/21-resource-lock-verification.png), [22](screenshots/22-resource-lock-deletion-denied.png) |
| Hardened storage | Successful deployment and configuration checks | [31](screenshots/31-storage-account-deployment-success.png), [32](screenshots/32-storage-account-security-verification.png), [33](screenshots/33-storage-account-network-security-verification.png), [34](screenshots/34-storage-account-data-protection-verification.png), [35](screenshots/35-storage-account-encryption-verification.png) |
| Final inventory | Three resources in East US | [36](screenshots/36-final-resource-inventory.png) |
| Actual teardown | Pending; not evidenced | [Cleanup procedure](docs/operations.md#controlled-cleanup) |

![Tag policy denial with custom non-compliance message](screenshots/15b-missing-tag-deployment-denied.png)

![Compliance checkpoint following manual remediation](screenshots/19-required-tag-policy-compliance-after-remediation.png)

## Business value

- Location restrictions reduce policy drift and support geographic deployment requirements.
- Required cost tags support allocation and ownership reporting, but tag values still need business validation.
- Deny enforcement prevents non-compliant resource requests; staged rollout reduces operational surprises.
- Activity Log evidence helps administrators explain denied requests and troubleshoot policy controls.
- Resource locks provide an additional safeguard against accidental infrastructure deletion.
- Storage security settings reduce unnecessary exposure and support recovery from unwanted data changes.

## Reproduction and scope

The JSON files in [config](config/) are sanitized configuration records reconstructed from the supplied evidence, not exported ARM templates or executable policy definitions. Resource names containing personal information are replaced with public-safe examples. The lab was performed manually in the Azure portal; no configuration scripts were executed to recreate it during packaging.

See [deployment instructions](docs/deployment.md), [design](docs/design.md), [operations and troubleshooting](docs/operations.md), [validation results](test-results/validation.md), and the [43-image screenshot index](screenshots/README.md).

## Future improvements

- Pilot Azure Policy with appropriate audit/non-enforcement settings before broader enforcement; define exemption and change-control processes.
- Enforce a validated CostCenter value or inherit approved tags using a suitable Modify policy.
- Provision a private endpoint and private DNS, verify authorized data access, and test recovery with non-sensitive sample data.
- Review version lifecycle, retention, key ownership, Defender for Storage cost and coverage, and monitoring based on workload requirements.
- Capture final compliance after storage evaluation and cleanup completion.

## Author

**Qasiym Glover** — CompTIA Security+ certified; cloud infrastructure and security portfolio. Educational lab, not a production-ready deployment.

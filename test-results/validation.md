# Governance and security validation

Date of lab evidence: December 20, 2026. Results are observations from screenshots; not independently reproduced in the packaging environment.

| ID | Test | Expected | Observed | Status | Evidence |
|---|---|---|---|---|---|
| GOV-01 | West US 2 VNet request | Deny | Deployment failed; Activity Log shows Deny and westus2 | Pass | [07](../screenshots/07-unauthorized-region-deployment-configuration.png), [08](../screenshots/08-unauthorized-region-policy-denied.png), [08b](../screenshots/08b-unauthorized-region-policy-denial-json.png) |
| GOV-02 | East US VNet | Allow | Successful deployment | Pass | [09](../screenshots/09-authorized-region-deployment-configuration.png), [10](../screenshots/10-authorized-region-deployment-success.png) |
| GOV-03 | Evaluate existing VNet without CostCenter | Non-compliant, not deleted | 0/1 compliant | Pass | [14](../screenshots/14-required-tag-policy-noncompliance.png) |
| GOV-04 | East US NSG without CostCenter | Deny | RequestDisallowedByPolicy with tag message | Pass | [15b](../screenshots/15b-missing-tag-deployment-denied.png) |
| GOV-05 | East US NSG with CostCenter=IT-001 | Allow | Validation and deployment succeeded | Pass | [16](../screenshots/16-required-tag-deployment-configuration.png), [17](../screenshots/17-required-tag-deployment-success.png) |
| GOV-06 | Manual remediation | Existing VNet becomes compliant | Tag edit evidenced; subsequent checkpoint 2/2 | Pass | [18](../screenshots/18-existing-vnet-costcenter-tag-remediation.png), [19](../screenshots/19-required-tag-policy-compliance-after-remediation.png) |
| LOCK-01 | Delete locked NSG | Reject deletion | Delete lock present; portal explicitly identifies locked scope | Pass | [21](../screenshots/21-resource-lock-verification.png), [22](../screenshots/22-resource-lock-deletion-denied.png) |
| ST-01 | Deploy hardened storage in approved region with tags | Deploy | Deployment complete | Pass | [29](../screenshots/29-storage-account-governance-tags.png), [31](../screenshots/31-storage-account-deployment-success.png) |
| ST-02 | Verify storage identity/transport configuration | Shared Key and anonymous access disabled, Entra default, TLS 1.2, secure transfer enabled | Settings match | Pass (configuration) | [32](../screenshots/32-storage-account-security-verification.png) |
| ST-03 | Verify public network access | Disabled | Disabled | Pass (configuration) | [33](../screenshots/33-storage-account-network-security-verification.png) |
| ST-04 | Verify recovery settings | Soft delete and versioning enabled | Seven-day blob/container retention; versioning enabled | Pass (configuration) | [34](../screenshots/34-storage-account-data-protection-verification.png) |
| ST-05 | Verify encryption | MMK + infrastructure encryption | Both observed | Pass (configuration) | [35](../screenshots/35-storage-account-encryption-verification.png) |
| INV-01 | List deployed resources | VNet, NSG, storage in East US | All three shown | Pass | [36](../screenshots/36-final-resource-inventory.png) |

## Outstanding and out of scope

- Policy compliance for all three resources: not evidenced; checkpoint was 2/2 evaluated.
- Actual deletion of lab resources: pending.
- Storage data-plane access, blob recovery, private connectivity and threat-detection testing: not performed.
- NSG traffic filtering and special RBAC assignments: not tested; NSG is standalone.
- Strict CostCenter value enforcement or automatic remediation: not configured.
- Formal certification of regulatory compliance: not claimed.

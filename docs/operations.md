# Operations and troubleshooting

## Regional deployment failure

The West US 2 VNet review initially showed validation passed, then deployment failed. The portal Errors panel did not supply details. The resource group's Activity Log provided a failed deployment validation and Deny policy action. Its JSON showed resourceLocation westus2, the Allowed locations definition, Deny effect, assignment display name Allow-East-US-Only, and Default enforcement mode. The exact reason the portal error pane was empty was not established.

Evidence: [failed deployment](../screenshots/08-unauthorized-region-policy-denied.png), [Activity Log](../screenshots/08a-unauthorized-region-policy-denial-activity-log.png), [JSON event](../screenshots/08b-unauthorized-region-policy-denial-json.png).

## Tag policy failure and remediation

The untagged East US NSG failed validation with RequestDisallowedByPolicy. Its configured custom message identified CostCenter as required. The successful tagged NSG confirmed a compliant request could proceed. The existing VNet was reported as non-compliant until tagged manually.

A Deny policy is not an automatic remediation mechanism. Policy compliance is evaluated asynchronously, so distinguish deployment enforcement from the later compliance report. At the recorded checkpoint, both lab assignments showed 100% (2/2); the newly created storage account was not listed in that evaluation. The subscription-wide dashboard also includes unrelated policies; use the individual assignment or scoped results.

If necessary, an authorized administrator can request a resource-group-level scan after verifying the intended subscription. See [get compliance data](https://learn.microsoft.com/azure/governance/policy/how-to/get-compliance-data).

## Lock and storage considerations

A resource-level Delete lock can block deletion of its containing resource group. Verify lock scope before performing cleanup. An actor with permission to remove the lock may remove it, so use change control and restricted permissions.

Storage configuration validation confirms settings, not functional recovery or security against every attack. No private endpoint, workload, uploaded data, Defender alert, delegated SAS, key-rotation or restore test was conducted. Monitor charges and confirm effective subscription-level security plans where applicable.

## Controlled cleanup

**Status: not performed or verified as of evidence capture.**

After recording and saving the desired evidence:

1. Verify the subscription and resource group are the intended dedicated lab. Confirm the three resources and check for unexpected dependencies.
2. Open the lab NSG's Locks page and remove only protect-nsg-delete when authorized. Do not change unrelated locks.
3. Review the two lab policy assignments and, if desired, remove only these resource-group-scoped assignments. Do not alter the subscription's ASC Default initiative or unrelated policy assignments.
4. Delete the dedicated lab resource group after confirming all contained resources are disposable. Do not delete other projects, Cloud Shell storage or subscription resources.
5. Verify the lab group and its resources are gone; review Cost Management for residual charges.

Capture and redact the following if completed:
- 37-resource-lock-removal.png
- 38-resource-group-deletion.png
- 39-resource-group-deletion-verification.png

Update README and test-results only after actual deletion is confirmed.

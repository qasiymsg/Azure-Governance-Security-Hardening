# Deployment and reproduction

This is a manual Azure portal lab. JSON records in config/ are for reference only; they are not deployment templates. Use a dedicated lab subscription/resource group with authorization. Region, policy availability and portal labels may vary.

## 1. Create the resource group

Create a dedicated resource group in East US. Use a public-safe example name such as rg-lab05-governance-demo. Add the project, environment, workload, department, manager and CostCenter tags as appropriate. Do not record personal account identifiers in public documentation.

## 2. Regional policy

Under Azure Policy > Assignments, choose the built-in Allowed locations policy. Set the assignment scope to the dedicated resource group, name it Allow-East-US-Only, select East US, and leave enforcement in Default mode (Deny). Use the regional compliance message recorded in the configuration. No exclusions, managed identity or remediation task were configured.

Test a VNet named vnet-policy-test-denied in West US 2. Use the failed deployment and Activity Log to identify the deny action. Then deploy vnet-policy-test-allowed in East US with 10.0.0.0/16, default subnet 10.0.0.0/24, private subnet enabled, and no extra paid network services.

## 3. Tag policy

Assign Require a tag on resources to the same scope. Set tagName to CostCenter, Default enforcement and the recorded compliance message. After evaluation, inspect the existing VNet's non-compliant status.

Attempt an East US NSG deployment without tags (nsg-tag-test-denied). Record the policy denial. Deploy nsg-tag-test-allowed in East US with CostCenter=IT-001. Do not associate the NSG with a subnet or NIC for this governance test.

Manually add CostCenter=IT-001 to the existing VNet and verify the saved tag. Return to the individual policy compliance page after evaluation. The captured results are 2/2, not evidence of all three resources being evaluated.

## 4. Delete lock

Open the successfully deployed NSG > Locks. Add protect-nsg-delete, type Delete. Verify the lock appears. Only in this dedicated disposable lab, test deletion of that specific NSG after verifying no dependencies. Capture the rejection. Leave the lock in place for the walkthrough.

Do not test deletion on a production resource.

## 5. Storage hardening

Create an East US Standard general-purpose v2 storage account using a globally unique lowercase name (public example stlab05govdemo, not guaranteed available). Select LRS, Blob/Data Lake primary service, Hot tier, hierarchical namespace/NFS/SFTP/cross-tenant replication disabled. Use the [storage configuration record](../config/storage-security-configuration.json) to review settings and tags. Keep optional Defender for Storage disabled at creation for the lab; check effective subscription configuration and charges separately.

Public network access is disabled; no private endpoint is provisioned. This is intentional for the isolated configuration exercise, not a usable private data path.

Review and deploy. Verify Configuration, Networking, Data protection, and Encryption after deployment. Record the final resource group inventory.

## 6. Evidence and final review

Compare expected and actual results in [validation](../test-results/validation.md). Inspect each policy assignment individually; do not alter unrelated subscription-wide compliance initiatives. Review and redact all evidence before sharing. Record the walkthrough and then follow [controlled cleanup](operations.md#controlled-cleanup).

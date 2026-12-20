# Design and security rationale

## Architecture

![Logical governance architecture](architecture.svg)

The resource group is the boundary for the two policy assignments. The diagram shows management operations, not network traffic. The VNet has a default private subnet; the NSG is standalone. The storage account has no private endpoint and is not a hosted workload.

## Control layers

| Layer | Purpose | Scope in this lab |
|---|---|---|
| Azure RBAC | Who is authorized to perform an operation | Conceptual; no new RBAC assignments or role tests performed |
| Azure Policy | Whether the requested configuration meets organizational standards | Applicable resources in the dedicated lab resource group |
| Resource lock | Extra protection for control-plane deletion | Individual NSG |
| Network access | Whether clients can reach a storage data endpoint | Public network access disabled; no private endpoint |
| Identity authorization | How clients are authorized for supported storage operations | Shared Key disabled; portal defaults to Entra authorization |
| Encryption | Confidentiality at rest and in transit | MMK, infrastructure encryption, secure transfer and TLS minimum |
| Recovery | Recover from selected data loss scenarios | Blob/container soft delete and versioning configured; recovery not tested |

## Design trade-offs

- The region assignment restricts the applicable resource location; it does not govern resource-group location itself, global resources or certain excluded types. See [built-in policy definitions](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies).
- Required tagging checks existence rather than business validity. IT-001 is a lab example, not a policy constraint. See [tag policies](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-policies).
- A Deny policy rejects matching create/update requests and reports existing violating resources. It does not automatically change or remove existing infrastructure. See [Deny effect](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-deny).
- A Delete lock protects control-plane deletion but does not replace authorization, block every data-plane action or make a privileged owner unable to remove the lock. See [resource locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources).
- LRS and seven-day retention were selected for a small lab, not as a universal production continuity plan. Versioning with indefinite retention can increase consumption.
- Public network access disabled with no private endpoint deliberately avoids exposing a data endpoint and avoids provisioning paid connectivity. Production access must be designed and tested before network restrictions are rolled out. See [storage network security](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-storage/blobs/networking/storage-network-security-faq).
- Infrastructure encryption is an additional layer at rest; it is distinct from disabling storage Shared Key authorization. Microsoft-managed keys remain selected. See [infrastructure encryption](https://learn.microsoft.com/en-us/azure/storage/common/infrastructure-encryption-enable?tabs=portal).

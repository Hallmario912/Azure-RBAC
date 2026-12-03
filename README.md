# Project 11 — Azure RBAC and Least-Privilege Access

I assigned Azure roles to an existing Microsoft Entra security group with Azure CLI and used a test group member to verify the difference between read and write access. Both assignments were scoped to individual resource groups.

## Change record

| Resource group | Region | Group | Role |
| --- | --- | --- | --- |
| `rg-p11-reader` | East US 2 | `Cloud-Operations` | Reader |
| `rg-p11-contributor` | East US 2 | `Cloud-Operations` | Contributor |

The test change was a resource group tag named `Project11` with the value `RBAC-Test`.

## Assign the roles with Azure CLI

Run these commands in PowerShell from an admin session in the lab subscription.

```powershell
az group create --name rg-p11-reader --location eastus2 -o table
az group create --name rg-p11-contributor --location eastus2 -o table

$groupId = az ad group show --group Cloud-Operations --query id -o tsv
if (-not $groupId) { throw "Could not find Cloud-Operations." }

$readerScope = az group show --name rg-p11-reader --query id -o tsv
$contributorScope = az group show --name rg-p11-contributor --query id -o tsv
if (-not $readerScope -or -not $contributorScope) {
    throw "Could not find both lab resource groups."
}

az role assignment create --assignee-object-id $groupId --assignee-principal-type Group --role Reader --scope $readerScope -o table
az role assignment create --assignee-object-id $groupId --assignee-principal-type Group --role Contributor --scope $contributorScope -o table
```

## Verify access as a group member

I signed into the Azure portal in an InPrivate window as a test member of `Cloud-Operations`. I opened **Resource groups**, went to **Overview** for each group, and tested whether I could save the same tag.

| Test | Observed result |
| --- | --- |
| View `rg-p11-reader` | Overview was accessible |
| Save tag on `rg-p11-reader` | Write blocked |
| Save tag on `rg-p11-contributor` | Write succeeded and the tag appeared on Overview |

## Troubleshoot the sign-in

The first device-code sign-in hit `AADSTS900561`, which reported a request-method error. A subsequent attempt returned `530035`. Microsoft identifies that code as a block by Entra Security Defaults. I completed the access test with an interactive Azure portal sign-in as the lab user and kept Security Defaults enabled.

[Microsoft Entra sign-in error codes](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes) · [Microsoft Entra Security Defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)

## Remove and verify

I switched back to the admin session and deleted both lab resource groups.

```powershell
az group delete --name rg-p11-reader
az group delete --name rg-p11-contributor

az group exists --name rg-p11-reader
az group exists --name rg-p11-contributor
```

Both existence checks returned `false`.

## Interview summary

I applied Azure RBAC through an Entra group and scoped the assignments at the resource group level. I tested the same change as a group member in both scopes. Reader let me view the resource group, and Contributor let me modify its tags. I also diagnosed an Entra sign-in block before verifying Azure resource permissions.


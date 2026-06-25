# AD Learning Path 12 — Explore AD Objects and Directory Partitions

> **Level:** Beginner  
> **Series:** Activity 12 of 64

## Objective
Inspect common AD objects, distinguished names, object classes, and the domain, configuration, schema, and application directory partitions.

## Prerequisites
- RSAT installed
- Read access to the directory
- Healthy `corp.lab` forest

## Procedure
1. Use `Get-ADRootDSE` to identify the naming contexts.
2. Enumerate users, groups, computers, OUs, and containers while comparing names, distinguished names, SIDs, GUIDs, and object classes.
3. Browse the Configuration and Schema partitions with ADSI Edit in read-only mode.
4. Use `ldp.exe` or PowerShell to observe LDAP paths without modifying protected objects.

## Implementation
```powershell
$RootDSE = Get-ADRootDSE
$RootDSE | Format-List defaultNamingContext,configurationNamingContext,schemaNamingContext,rootDomainNamingContext

Get-ADObject -SearchBase $RootDSE.defaultNamingContext -LDAPFilter '(objectClass=*)' |
    Group-Object ObjectClass |
    Sort-Object Count -Descending |
    Select-Object Count,Name

Get-ADUser -Filter * | Select-Object Name,SamAccountName,DistinguishedName,ObjectGUID,SID
Get-ADComputer -Filter * | Select-Object Name,DNSHostName,DistinguishedName,ObjectGUID,SID
```

## Validation
```powershell
Get-ADObject -Identity (Get-ADRootDSE).defaultNamingContext
Get-ADObject -Identity (Get-ADRootDSE).configurationNamingContext
Get-ADObject -Identity (Get-ADRootDSE).schemaNamingContext
Get-ADObject -SearchBase 'CN=Partitions,CN=Configuration,DC=corp,DC=lab' -Filter *
```

## Evidence
Save RootDSE naming contexts, object-class counts, sample user/group/computer properties, partition screenshots, a written explanation of DN/GUID/SID/object class, deviations, and final pass/fail state under `evidence/`.

## Troubleshooting
- Object not found: use the exact distinguished name and correct partition.
- Schema browsing issue: normal read access is usually sufficient; do not elevate unnecessarily.
- ADSI Edit risk: remain read-only for this activity.

## Security notes
ADSI Edit can bypass friendly validation, so do not make changes. Sanitize names, SIDs, and descriptions before publishing evidence.

## Cleanup
No cleanup; this is an observation-only activity.

## References
- Microsoft Learn: Active Directory logical structure
- Microsoft Learn: `Get-ADRootDSE` and `Get-ADObject`

## Next activity
`AD-Learning-Path-13-Design-an-OU-Structure`

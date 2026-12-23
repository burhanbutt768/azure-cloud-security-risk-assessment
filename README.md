# Project 2 — Cloud Security & Risk Assessment (Azure)

## Overview
This repository documents a hands-on Microsoft Azure / Microsoft Entra ID lab focused on departmental identity, access control, MFA, and an initial cloud risk assessment.

**Important scope statement:** The four departmental Azure Resource Groups were reported empty during asset discovery. This project therefore demonstrates identity/access-control configuration and testing plus scenario-based risk assessment. It does **not** claim to validate the security of deployed VMs, databases, storage accounts, applications, or other workloads.

## Work completed

- Created five employee test accounts in Microsoft Entra ID.
- Created four departmental security groups (IT, HR, Finance, Development).
- Created four departmental Azure Resource Groups.
- Assigned the corresponding departmental group the **Reader** role at its Resource Group scope.
- Added tags to all four Resource Groups (retain screenshots for exact tag values).
- Enabled Microsoft Entra Security Defaults.
- Registered MFA for all five employee accounts (reported).
- Tested sign-in MFA challenges for all five employees (reported).
- Tested that employees could access their assigned Resource Group and that other departments' Resource Groups were not visible in the tested portal views (reported).
- Tested resource creation and received authorization-denied results for all five employee accounts (reported).
- Recorded an asset inventory outcome, threat register, provisional risk scores, and proposed risk treatments.

## Departmental access design

| Department | Resource Group | Security group | Intended role |
|---|---|---|---|
| IT | `rg-techsecure-it` | `IT-Security-Group` | Reader |
| HR | `rg-techsecure-hr` | `HR-Group` | Reader |
| Finance | `rg-techsecure-finance` | `Finance-Group` | Reader |
| Development | `rg-techsecure-development` | `Development-Group` | Reader |

## Practical validation results

| Test | Reported outcome |
|---|---|
| Own-department Resource Group access | Passed for five employee accounts |
| Cross-department Resource Group visibility checks | Other departments' groups did not appear in tested views |
| Effective role | Reader only, as checked |
| Create resource | Authorization denied for all five accounts |
| Security Defaults | Enabled |
| MFA registration | Five accounts |
| MFA sign-in challenge | Completed for all five accounts |

These results are based on the lab operator's reported portal observations. They are not an independent external audit.

## Asset inventory result
All four departmental Resource Groups were reported empty during discovery. No VM, storage, database, or application workloads were found in those groups. The inventory is therefore limited to the identity objects, security groups, and Resource Group containers.

## Risk assessment
Risk score = Likelihood (1–5) × Impact (1–5).

| ID | Threat | L | I | Score | Level |
|---|---|---:|---:|---:|---|
| T01 | Account compromise | 3 | 5 | 15 | High |
| T02 | Data exposure | 3 | 5 | 15 | High |
| T03 | Privilege escalation | 3 | 4 | 12 | High |
| T04 | Database compromise | 2 | 5 | 10 | High |
| T05 | Ransomware / data loss | 3 | 5 | 15 | High |
| T06 | Cloud misconfiguration | 4 | 4 | 16 | High |

**Scoring note:** These are provisional qualitative scenario estimates, not measured vulnerability findings or scores derived from telemetry.

## Repository structure

```text

azure-cloud-security-risk-assessment/
│
├── README.md
│
├── Project Report.pdf
│
├── Risk_Register.csv
│
└── evidence/
    │
    ├── 01-Entra-ID/
    │   ├── 01-entra-users-redacted.png
    │   ├── 02-security-groups-redacted.png
    │   ├── 08-security-defaults-enabled.png
    │   ├── 09-mfa-registration-redacted.png
    │   └── 10-mfa-challenge-redacted.png
    │
    ├── 02-Azure-Resources/
    │   ├── 03-resource-groups-redacted.png
    │   └── 11-resource-group-tags.png
    │
    ├── 03-RBAC/
    │   ├── 04-rbac-reader-assignments.png
    │   └── 05-effective-access-reader.png
    │
    └── 04-Security-Testing/
        ├── 06a-isolation-hr-redacted.png
        ├── 06b-isolation-finance-redacted.png
        ├── 06c-isolation-dev-redacted.png
        ├── 06d-isolation-it-redacted.png
        └── 07-resource-create-denied.png

```

## Evidence to add
Place redacted screenshots in `evidence/`. Suggested filenames are listed in `EVIDENCE_CHECKLIST.md`. Do not upload screenshots containing passwords, MFA codes, QR codes, tokens, tenant/subscription identifiers, or unredacted personal information.

## Limitations
- No workload resources were present in the four Resource Groups during discovery.
- No VM, database, storage, network, or application security testing was performed.
- No backup/restore exercise was evidenced.
- Risk scores are qualitative estimates.
- Portal outcomes are recorded from user-reported testing; they have not been independently audited.
- The original project brief was not available for a fresh requirement-by-requirement comparison during preparation of this repository.

## Reproduce / review
This is a documentation and configuration lab, not an automated deployment repository. To review the work, inspect the report and CSV, then compare each claim with the redacted screenshots added to `evidence/`.

## Publication safety
Before publishing, redact personal email addresses, employee names if not authorized for public disclosure, tenant IDs, subscription IDs, object IDs, phone numbers, QR codes, recovery details, and all secrets. Never publish credentials or authentication tokens.

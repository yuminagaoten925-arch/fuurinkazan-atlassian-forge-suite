# Security & Zero-Egress Compliance Matrix

This document summarizes the security posture of all 11 Atlassian Forge apps published by **Fuurinkazan Labs** (`FURINKAZAN CO., LTD.`, Osaka, Japan) to accelerate enterprise InfoSec, SOC2, ISO27001, ISO20000, ISO31000, HIPAA, and J-SOX vendor reviews.

## Zero-Egress Verification Matrix

| App | Product | Runtime | Storage | External Fetch Domains | Confluence/Jira Write Access | Runs on Atlassian Eligible |
|---|---|---|---|---|---|---|
| ShipNote Pro | Jira Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Read-only (`read:jira-work`) | Yes |
| SLA & Escalation Radar | Jira Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Optional user-clicked escalation comments (`write:jira-work`) | Yes |
| Approval & Change Gate | Jira Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Optional user-clicked approval receipts (`write:jira-work`) | Yes |
| Sprint Capacity & Burnout Guard | Jira Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Read-only (`read:jira-work`) | Yes |
| Incident Postmortem & RCA Hub | Jira Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Optional user-clicked postmortem receipts (`write:jira-work`) | Yes |
| Risk & Dependency Register | Jira Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Optional user-clicked mitigation receipts (`write:jira-work`) | Yes |
| DocVerify | Confluence Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Read-only (`read:page:confluence`, `read:space:confluence`) | Yes |
| ReadConfirm | Confluence Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Read-only (`read:page:confluence`, `read:space:confluence`) | Yes |
| Glossary & Acronym Hub | Confluence Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Read-only (`read:page:confluence`, `read:space:confluence`) | Yes |
| Decision & ADR Log | Confluence Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | **0 (None)** | Read-only (`read:page:confluence`, `read:space:confluence`) | Yes |
| ReguRadar Compliance Intel | Jira Cloud | Forge `nodejs24.x` (`arm64`) | `@forge/kvs` | `api.fda.gov`, `clinicaltrials.gov`, `data.sec.gov` (public government APIs only) | User-triggered Jira task creation (`write:jira-work`) | N/A (Public RegTech APIs) |

## Data Residency & Sub-Processors

- **Apps #1–#7**: **Zero third-party sub-processors.** Data remains 100% within Atlassian Cloud infrastructure and inherits Atlassian Forge tenant isolation and encryption at rest/in transit.
- **Data Deletion**: Uninstalling an app from a Jira or Confluence Cloud site removes all app-scoped Forge KVS records according to Atlassian's Forge lifecycle.

## Security & Support Contact

- **Vendor**: Fuurinkazan Co., Ltd. (風林火山株式会社), 2-3-23-2F Shariji, Ikuno-ku, Osaka 544-0022, Japan
- **Email**: `yuminagaoten925@gmail.com` (1 business day SLA, EN / JA)

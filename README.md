# Fuurinkazan Labs — Enterprise Atlassian Forge App Suite (Jira & Confluence Cloud)

[![Runs on Atlassian](https://img.shields.io/badge/Runs_on_Atlassian-10%2F11_Zero_Egress-36B37E?style=flat-square)](https://yuminagaoten925-arch.github.io/jp-craft-apps/atlassian-suite.html)
[![Platform](https://img.shields.io/badge/Atlassian_Forge-Node.js_24_%7C_UI_Kit_Native-0052CC?style=flat-square)](https://yuminagaoten925-arch.github.io/jp-craft-apps/atlassian-suite.html)
[![Rovo AI](https://img.shields.io/badge/Atlassian_Rovo-Agents_%2B_MCP-6554C0?style=flat-square)](https://yuminagaoten925-arch.github.io/jp-craft-apps/atlassian-suite.html)
[![Free Tier](https://img.shields.io/badge/Pricing-Free_for_1--10_Users-00875A?style=flat-square)](https://yuminagaoten925-arch.github.io/jp-craft-apps/atlassian-suite.html)

**Official Enterprise Portal:** https://yuminagaoten925-arch.github.io/jp-craft-apps/atlassian-suite.html  
**Publisher:** Fuurinkazan Labs — FURINKAZAN CO., LTD. (風林火山株式会社, Osaka, Japan · Corporate No. `4120001262953`)  
**Support & Enterprise Procurement:** `yuminagaoten925@gmail.com` (1 business day SLA, English & Japanese)

---

## Why Zero-Egress (`Runs on Atlassian`) Matters

Most enterprise InfoSec reviews stall when a Marketplace app routes Jira issues or Confluence pages through third-party AWS/GCP servers. **10 of our 11 Forge apps omit `permissions.external` completely**—meaning **zero external domains, zero off-platform databases, and zero data leaving Atlassian Cloud**. Every calculation, compliance CSV export, snapshot, and Rovo AI action executes natively on Atlassian Forge (`nodejs24.x` / `arm64` / `@forge/kvs` / `@forge/react` UI Kit).

---

## Complete 11-App Portfolio (7 Jira Cloud + 4 Confluence Cloud)

| # | App Name | Product | Architecture | Starting Paid Tier (11–100 users) | Free Tier | Docs & Security |
|---|---|---|---|---|---|---|
| 1 | **ShipNote Pro** — Release Notes, Changelog & Audit Export | Jira Cloud | **Runs on Atlassian** (Zero Egress) | `$1.25/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/shipnote-pro.html) |
| 2 | **SLA & Escalation Radar for Jira** | Jira Cloud | **Runs on Atlassian** (Zero Egress) | `$1.50/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/sla-radar.html) |
| 3 | **Approval & Change Gate for Jira** | Jira Cloud | **Runs on Atlassian** (Zero Egress) | `$1.75/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/approval-gate.html) |
| 4 | **Sprint Capacity & Burnout Guard for Jira** | Jira Cloud | **Runs on Atlassian** (Zero Egress) | `$1.50/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/capacity-guard.html) |
| 5 | **Incident Postmortem & RCA Hub for Jira** | Jira Cloud | **Runs on Atlassian** (Zero Egress) | `$1.75/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/postmortem-hub.html) |
| 6 | **Risk & Dependency Register for Jira** | Jira Cloud | **Runs on Atlassian** (Zero Egress) | `$1.75/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/risk-register.html) |
| 7 | **DocVerify** — Stale Page & Compliance Audit | Confluence Cloud | **Runs on Atlassian** (Zero Egress) | `$1.50/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/docverify.html) |
| 8 | **ReadConfirm** — Policy & SOP Read-Receipts | Confluence Cloud | **Runs on Atlassian** (Zero Egress) | `$1.75/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/readconfirm.html) |
| 9 | **Glossary & Acronym Hub for Confluence** | Confluence Cloud | **Runs on Atlassian** (Zero Egress) | `$1.25/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/glossary-hub.html) |
| 10 | **Decision & ADR Log for Confluence** | Confluence Cloud | **Runs on Atlassian** (Zero Egress) | `$1.75/user/mo` | 1–10 users Free | [Docs & Privacy](https://yuminagaoten925-arch.github.io/jp-craft-apps/decision-adr.html) |
| 11 | **ReguRadar Compliance Intel** | Jira Cloud | Public Regulatory Feeds (openFDA / ClinicalTrials.gov v2 / SEC EDGAR) | `$1.50/user/mo` | 1–10 users Free | [Docs & Support](https://yuminagaoten925-arch.github.io/jp-craft-apps/reguradar.html) |

---

## Architecture & Security Guarantees

```mermaid
flowchart LR
  User["Jira / Confluence User"] --> UI["Atlassian Forge UI Kit (Native)"]
  Rovo["Atlassian Rovo Agent & MCP"] --> Actions["Forge Actions (nodejs24.x / arm64)"]
  UI --> Resolver["Forge Resolver (nodejs24.x / arm64)"]
  Resolver --> CloudAPI["Jira REST v3 / Confluence v2 API (asUser)"]
  Resolver --> KVS["Atlassian Forge KVS (Encrypted Tenant Storage)"]
  Actions --> CloudAPI
  Actions --> KVS
```

- **Zero External Network Calls (Apps #1–#10)**: No `permissions.external.fetch` declarations; 100% eligible for Atlassian's **Runs on Atlassian** badge.
- **Least-Privilege OAuth Scopes**: Apps request only the minimal Jira (`read:jira-work`, plus `write:jira-work` only where audit comments are explicitly triggered) or Confluence (`read:page:confluence`, `read:space:confluence`) scopes plus `storage:app`.
- **Enterprise Audit Exports**: Built-in CSV & Markdown exports engineered for **SOC2 Type II**, **ISO/IEC 27001**, **ISO 20000**, **HIPAA**, and **J-SOX** IT General Controls (ITGC).
- **Bilingual English & Japanese (EN/JA)**: Every governance report, compliance brief, and glossary view supports both global English teams and Japanese corporate subsidiaries.
- **Atlassian Rovo Ready**: Every app includes a dedicated Rovo Agent and Rovo MCP toolset for conversational compliance lookups inside Atlassian Cloud.

---

## Technical Deep Dive

Read our engineering deep dives on building zero-egress Atlassian Forge apps:
- English (Dev.to): [How We Built Zero-Egress "Runs on Atlassian" Forge Apps for Jira & Confluence](https://dev.to/yuminagaoten925arch/how-we-built-6-zero-egress-runs-on-atlassian-forge-apps-for-jira-confluence-p71)
- Japanese (Zenn): [J-SOX / 情シス審査を一発通過する完全ゼロ外部通信 Atlassian Forge 設計](https://zenn.dev/jp_craft_apps/articles/415881b24cf235)

---

## Companion Suites by FURINKAZAN CO., LTD. (`風林火山株式会社`)

- **Shopify App Store (LIVE)**: [Noshi Studio JP：のし・熨斗・水引](https://apps.shopify.com/noshi-studio-jp?locale=ja) · [JP Craft Apps 6-App Portal](https://yuminagaoten925-arch.github.io/jp-craft-apps/)
- **Apify Store (14 Live MCP Data APIs)**: [apify.com/jp-data](https://apify.com/jp-data) · [GitHub MCP Showcase](https://github.com/yuminagaoten925-arch/japan-global-mcp-data-apis)
- **Corporate B2B Implementation Services (Japan, 100% Async Chat)**: https://yuminagaoten925-arch.github.io/jp-craft-apps/services.html

---

## License

Suite documentation & architecture references in this showcase repository are licensed under the MIT License. Individual commercial Forge apps are licensed under the Atlassian Marketplace Bonterms Standard End User Agreement.

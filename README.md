# SecureOps | Event-driven, AI-assisted SOAR

**A fictional enterprise SOC and identity management training laboratory.** I built SecureOps to practice how a security event becomes a SOC case, is triaged automatically, reaches the appropriate analyst and stays accountable to a human investigator.

![SecureOps SOAR workflow demonstration](SecureOps-SOAR-Make-Demo.gif)

> All users, alerts, addresses and remediation effects in this lab are simulated. This is a defensive learning environment, not a production identity provider, offensive security system or autonomous remediation service.

## What I built

- A working SecureOps portal with synthetic identities, alerts, incidents, investigation notes, approvals, timelines and audit logs.
- Event-driven webhook ingestion into Tines; no minute-by-minute polling needed to trigger the main workflow.
- Authenticated incident retrieval, array expansion and incident-ID deduplication.
- Read-only AI-assisted incident summaries and deterministic severity-to-Slack routing.
- Private SOC L1, SOC L2 and Incident Manager channels with an authenticated link to the relevant case.
- A separate Make.com Slack-to-Gmail reporting scenario. Module-level test completed; unattended daily aggregation and engagement measurement remain follow-up work.

## Architecture

```mermaid
flowchart TD
  A[SecureOps synthetic alert] --> B[New incident saved]
  B --> C[Tines webhook]
  C --> D[Get incidents via scoped API]
  D --> E[Explode incident list]
  E --> F[Deduplicate by incident ID]
  F --> G[Read-only AI summary]
  F --> H[Severity condition / validation]
  G --> I[Slack message with deterministic channel selection]
  I --> J[Low or Medium: SOC L1]
  I --> K[High: SOC L2]
  I --> L[Critical: Incident Manager]
  J --> M[Human opens authenticated incident]
  K --> M
  L --> M
  I -.-> N[Make.com reporting scenario]
  N --> O[Gmail]
```

The Condition is a parallel severity-validation branch in the demonstrated Tines story. Slack's destination is selected from the original incident severity, not AI-generated text. The AI cannot approve, close or execute response actions.

| Severity | Analyst queue | Example destination |
|---|---|---|
| Low | SOC L1 | Private L1 |
| Medium | SOC L1 | Private L1 |
| High | SOC L2 | Private L2 |
| Critical | Incident Manager | Private incident management |
| Unknown | Manual review | No automatic message to an unrelated channel |

## Project walkthrough

**[Read the complete step-by-step implementation guide](IMPLEMENTATION-GUIDE.md)**, including installation, connectors, troubleshooting, security considerations, test cases, and reporting limitations.

| Resource | Evidence |
|---|---|
| SecureOps | [Incident portal screenshot](01-SecureOps-Incident.png) |
| Tines | [Workflow screenshot](02-Tines-Workflow.png) |
| Slack | [High-severity notification screenshot](03-Slack-SOC-L2.png) |
| Make.com | [Reporting scenario screenshot](04-Make-Reporting.png) |
| Source | [Download the portable source archive](secureops-source.zip) |

## Technology

Next.js App Router, React, TypeScript, Tailwind CSS integration, Supabase PostgreSQL/Auth, Vercel, Tines, Slack, Make.com and Gmail.

[Live SecureOps sandbox](https://secureops-organization.vercel.app/) (owner authentication required; deploy a separate instance to practice). The portable source uses a configurable Tines tenant hostname rather than the original deployment's fixed hostname. No environment values, webhook endpoints, credentials, real identities or channel IDs are included.

## Verification

- 16 model, access-control, incident-link and webhook tests passed; TypeScript validation passed.
- A successful authenticated Tines HTTP response (200), split, deduplication and Low / High routing were observed during the lab.
- Slack delivery and the authenticated incident deep link worked; a new simulated High incident triggered Tines and SOC L2 without manual Run.
- Make.com screenshot shows successful Slack and Gmail module executions, but the scenario was inactive at capture time.

## Next iteration

I want to solve the harder part: end-to-end evidence collection, investigation report generation, incident comments and case resolution under one informed human approval. The next iteration will keep evidence provenance, explicit authorization and auditable decision-making central. It is not implemented by this project.

---

Built by Pulkit Rai · Defensive security automation portfolio

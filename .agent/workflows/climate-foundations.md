---
description: Run Compliance Foundations (Package 2) for a client entity
---

# Compliance Foundations — Package 2

## Before Starting
1. Read the AASB S2 Reporting skill file: `.agent/skills/aasb-s2-reporting/SKILL.md`
2. Confirm the notebook is accessible: ID `0699e3d2-f169-409d-ad43-ecda8c591bbb`

## Step 1: Client Intake
Collect from the user (same as Package 1, plus):
- Prior financial statements (most recent annual report)
- Board/committee structure
- Major physical asset locations
- Supply chain overview (key suppliers and regions)

Create output directory: `./outputs/[client-name]/`

## Step 2: Materiality — Trigger Identification
Apply the qualitative threshold table from the knowledge file:
- Asset Concentration (>5% in high-risk zone?)
- Revenue Sensitivity (>10% carbon-intensive?)
- Operational Criticality (>20% workforce impacted >15 days/year?)
- Supply Chain (Tier-1 supplier >10% input costs in risk region?)
- Covenants (climate devaluation triggers debt breach?)

Query the notebook:
```
"What are the materiality trigger thresholds and how does the qualitative check work?"
```

## Step 3: Materiality — Skeptical CFO Test
For each triggered risk, translate to financial statement language:
- Valuation impact (DCF discount rate)
- Asset impact (useful life / depreciation)
- Liability impact (provisions under AASB 137)

Query the notebook:
```
"How does the Skeptical CFO Test translate climate hazards to accounting standards?"
```

Output: `./outputs/[client-name]/materiality-assessment.md`

## Step 4: Scenario Analysis — Parameters
Define two mandatory scenarios:
- 1.5°C (transition-heavy): carbon pricing, policy, market shifts
- >2.5°C (physical-heavy): extreme weather, productivity decline

Query the notebook:
```
"What are the required scenario parameters for 1.5°C and 3°C+ narratives?"
```

## Step 5: Scenario Analysis — Disclosure
Draft qualitative scenario narratives specific to the entity.
Map each scenario to affected financial line items.

Query the notebook:
```
"What disclosure template structure should be used for qualitative scenario results?"
```

Output: `./outputs/[client-name]/scenario-analysis.md`

## Step 6: Governance Framework
Assess current board oversight.
Generate director questionnaire.
Identify remuneration linkage opportunities.

Query the notebook:
```
"What questions should directors be asking about climate oversight?"
```

Output: `./outputs/[client-name]/governance-framework.md`

## Step 7: Draft Disclosure Sections
Structure the first three pillars of the Climate Statement:
- Governance
- Strategy
- Risk Management

Query the notebook:
```
"What does each section of the four-pillar Climate Statement look like?"
```

Output: `./outputs/[client-name]/draft-disclosure-sections.md`

## Step 8: Handoff Summary
Output: `./outputs/[client-name]/handoff-summary.md`

## Stage 2 (Cowork/Claude.ai)
- Materiality Assessment Report (Word doc)
- Scenario Analysis Narratives (disclosure-ready sections)
- Governance Framework Document
- Director's Oversight Questionnaire
- Draft Climate Statement (3 pillars)

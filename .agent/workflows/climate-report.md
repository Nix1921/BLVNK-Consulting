---
description: Run a Full AASB S2 Report Build (Package 3) for a client entity
---

# Full AASB S2 Report Build — Package 3

## Before Starting
1. Read the AASB S2 Reporting skill file: `.agent/skills/aasb-s2-reporting/SKILL.md`
2. Confirm the notebook is accessible: ID `0699e3d2-f169-409d-ad43-ecda8c591bbb`

## Step 1: Client Intake
Collect from the user (same as Package 2, plus):
- General Ledger export (or top spend categories by value)
- Physical asset register with locations
- Existing emissions data (if any)
- Transition plan status (if any)

Create output directory: `./outputs/[client-name]/`

## Steps 2-7: Run Package 2 Phases
Execute all steps from the `/climate-foundations` workflow first.
This produces materiality, scenario, governance, and draft disclosure outputs.

## Step 8: Scope 3 — Spend-Based Triage
Map GL categories to EXIOBASE emission factors.
Calculate estimated Scope 3 emissions.
Identify top 5 emission categories.

Query the notebook:
```
"What is the spend-based methodology and how are GL categories mapped to emission factors?"
```

Output: `./outputs/[client-name]/scope3-inventory.md`

## Step 9: Scope 3 — Data Gaps Disclosure
Draft mandatory data gaps statement.
Document methodology limitations.
Outline Year 2 improvement plan.

Query the notebook:
```
"What does the mandatory data gaps disclosure statement contain?"
```

## Step 10: Physical Risk Assessment
Map entity's physical locations to 5 Australian hazards:
1. Extreme Heat / Heat Stress
2. Riverine & Flash Flooding
3. Tropical Cyclones
4. Coastal Inundation / Erosion
5. Severe Drought

Translate each to financial line items and AASB standards.

Query the notebook:
```
"What are the top 5 physical risks for Australian mid-market and how do they map to financial effects?"
```

Output: `./outputs/[client-name]/physical-risk-assessment.md`

## Step 11: Adaptation (Thermodynamic Cliff)
Apply where relevant to justify adaptation CapEx.

Query the notebook:
```
"How does the Thermodynamic Cliff concept justify adaptation CapEx?"
```

## Step 12: Metrics & Targets
Compile all 7 cross-industry metrics:
1. GHG Emissions (Scope 1, 2, 3)
2. Transition Risks (% assets vulnerable)
3. Physical Risks (% assets vulnerable)
4. Climate Opportunities (% aligned)
5. Capital Deployment (CapEx towards climate)
6. Internal Carbon Prices
7. Remuneration (% linked to climate)

Query the notebook:
```
"What cross-industry metrics are required — asset vulnerability, CapEx deployed, internal carbon price?"
```

Output: `./outputs/[client-name]/metrics-and-targets.md`

## Step 13: Transition Plan
Structure transition plan or draft "no plan" disclosure.
Identify near/medium/long-term actions.

Query the notebook:
```
"What must a transition plan contain and what if the entity doesn't have one?"
```

Output: `./outputs/[client-name]/transition-plan.md`

## Step 14: Legal Framework
Draft Directors' Declaration template.
Document modified liability protections.
Identify expired protection areas (especially for Group 2).

Query the notebook:
```
"What are the director declaration requirements and limited liability provisions?"
```

Output: `./outputs/[client-name]/legal-framework.md`

## Step 15: Report Assembly
Compile all sections into single structured document.
Verify four-pillar completeness.
Ensure consistency with financial statement assumptions.

Query the notebook:
```
"What does the complete annual reporting suite look like — structure, front matter, assurance?"
```

Output: `./outputs/[client-name]/report-structure.md`

## Step 16: Handoff Summary
Output: `./outputs/[client-name]/handoff-summary.md`

## Stage 2 (Cowork/Claude.ai)
- Complete Sustainability Report (Word doc, four-pillar structure)
- Scope 3 Emissions Inventory (spreadsheet with GL mapping)
- Physical Risk Assessment Matrix (hazard → financial mappings)
- Transition Plan Document (or "no plan" disclosure)
- Director's Declaration Template
- Data Gaps Disclosure Statement
- Board Presentation Deck (PowerPoint)
- Proposal Site (interactive client-facing delivery)

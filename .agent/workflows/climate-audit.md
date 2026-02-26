---
description: Run a Climate Readiness Audit (Package 1) for a client entity
---

# Climate Readiness Audit — Package 1

## Before Starting
1. Read the AASB S2 Reporting skill file: `.agent/skills/aasb-s2-reporting/SKILL.md`
2. Confirm the notebook is accessible: ID `0699e3d2-f169-409d-ad43-ecda8c591bbb`

## Step 1: Client Intake
Collect from the user:
- Entity name
- Group classification (1/2/3) and financial year end
- Industry / sector
- Revenue (for group confirmation)
- Existing climate reporting status
- Known climate exposures (physical risk locations, carbon-intensive operations)

Create output directory: `./outputs/[client-name]/`

## Step 2: Classification Confirmation
Query the notebook:
```
"What are the reporting group thresholds and timeline for Group [X] entities?"
```
Confirm the client's group classification and map their reporting deadline.

## Step 3: Run 20-Question Readiness Checklist
Query the notebook:
```
"What diagnostic questions assess governance, strategy, and risk foundations?"
"What does the 20-question checklist cover and how should answers be prioritized?"
```

Work through each question with the user, scoring Red/Amber/Green based on their responses.

Output: `./outputs/[client-name]/readiness-assessment.md`

## Step 4: Identify Year 1 Gaps
Query the notebook:
```
"What are the Year 1 mandatory vs. delayed requirements for Group [X] entities?"
```

Cross-reference the checklist scores against Year 1 mandatory requirements.
Flag critical gaps (Red items that are Year 1 mandatory).

## Step 5: Build Compliance Roadmap
- Prioritize gaps by regulatory urgency
- Estimate effort per gap (Low/Medium/High)
- Create timeline with milestones
- Identify quick wins vs. longer-term capability building

Output: `./outputs/[client-name]/compliance-roadmap.md`

## Step 6: Handoff Summary
Create a summary listing all Stage 1 outputs ready for Stage 2 document production.

Output: `./outputs/[client-name]/handoff-summary.md`

## Stage 2 (Cowork/Claude.ai)
Hand off the following for formatted deliverables:
- Gap Analysis Report (PDF with scoring matrix)
- Compliance Roadmap (timeline document)
- Board Summary Briefing (1-2 page executive summary)

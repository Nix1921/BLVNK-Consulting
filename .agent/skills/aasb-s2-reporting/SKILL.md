---
name: aasb-s2-reporting
description: AASB S2 climate-related financial disclosure services for mid-market Australian entities. Readiness audits, compliance foundations, and full report builds.
---

# AASB S2 Climate Reporting Skill
## BLVNK Consulting

---

## Prerequisites

### Required Notebook
- **Name:** Navigating Climate Scenarios and Sustainability Data Metrics
- **ID:** `0699e3d2-f169-409d-ad43-ecda8c591bbb`
- **Sources:** 54
- **Last Audited:** 2026-02-25

### Required Knowledge File
- `.agent/knowledge/sustainability-consulting/aasb-s2-climate-disclosure.md`

### Required Research File
- `./outputs/aasb-s2-notebook-research.md`

---

## Two-Stage Workflow

### Stage 1: Intelligence Layer (This Environment — Claude Code / Antigravity)
- Query the AASB S2 notebook for frameworks, protocols, and analysis
- Run materiality filters, scenario analysis, gap assessments
- Generate structured markdown outputs into `./outputs/[client-name]/`
- Orchestrate engagement phases via slash commands

### Stage 2: Document Production (Claude in Cowork / Claude.ai)
- Takes Stage 1 markdown outputs and produces client-ready deliverables:
  - Formatted Word documents (sustainability reports, board briefings)
  - PDF gap analysis reports with scoring matrices
  - PowerPoint board presentation decks
  - Disclosure statement templates with legal language
  - Interactive proposal sites (same model as BLVNK Canvas)

**HARD RULE:** Stage 1 generates intelligence. Stage 2 produces formatted documents. Do NOT produce client deliverables in Stage 1.

---

## Slash Commands

### `/climate-audit` — Package 1: Climate Readiness Audit

**Target:** Group 2/3 entities 12-18 months from reporting deadline  
**Suggested Price:** $2,000 - $5,000

**Intake Information Required:**
1. Entity name
2. Group classification (1/2/3) and financial year end
3. Industry / sector
4. Revenue (for group classification confirmation)
5. Existing climate reporting status (voluntary disclosures, CDP, etc.)
6. Known climate exposures (physical risk locations, carbon-intensive operations)

**Execution Phases:**

#### Phase 1: Intake & Classification
- Confirm group classification using revenue/asset/employee thresholds
- Map reporting timeline
- Notebook query: `"What diagnostic questions assess governance, strategy, and risk foundations?"`

#### Phase 2: Readiness Assessment
- Run 20-question readiness checklist
- Score each answer (Red/Amber/Green)
- Identify Year 1 mandatory gaps
- Notebook query: `"What does the 20-question checklist cover and how should answers be prioritized?"`

#### Phase 3: Roadmap
- Prioritize gaps by regulatory urgency
- Estimate effort per gap
- Create compliance timeline with milestones
- Notebook query: `"What are the Year 1 mandatory vs. delayed requirements for Group 2/3 entities?"`

**Stage 1 Outputs:**
- `./outputs/[client]/readiness-assessment.md` — Scored checklist with gap analysis
- `./outputs/[client]/compliance-roadmap.md` — Prioritized action plan with timeline
- `./outputs/[client]/handoff-summary.md` — List of outputs ready for Stage 2

**Stage 2 Deliverables:**
- Gap Analysis Report (formatted PDF with scoring matrix)
- Compliance Roadmap (timeline document with milestones)
- Board Summary Briefing (1-2 page executive summary)

---

### `/climate-foundations` — Package 2: Compliance Foundations

**Target:** Group 2/3 entities ready to build their first disclosure  
**Suggested Price:** $8,000 - $15,000

**Intake:** Same as Package 1, plus:
- Prior financial statements (most recent annual report)
- Board/committee structure
- Major physical asset locations
- Supply chain overview (key suppliers and regions)

**Execution Phases:**

#### Phase 1: Materiality — Trigger Identification
- Apply qualitative thresholds from knowledge file
- Identify which risks proceed to Phase 2
- Notebook query: `"What are the materiality trigger thresholds and how does the qualitative check work?"`

#### Phase 2: Materiality — Skeptical CFO Test
- Translate triggered risks to financial statement language
- Map to specific line items (Revenue, PPE, Provisions, etc.)
- Notebook query: `"How does the Skeptical CFO Test translate climate hazards to accounting standards?"`

#### Phase 3: Scenario Analysis — Parameters
- Define 1.5°C and >2.5°C scenario narratives
- Select data sources (NGFS, IPCC, IEA)
- Identify entity-specific assumptions
- Notebook query: `"What are the required scenario parameters for 1.5°C and 3°C+ narratives?"`

#### Phase 4: Scenario Analysis — Disclosure
- Draft qualitative scenario narratives
- Apply to strategy resilience test
- Structure disclosure sections
- Notebook query: `"What disclosure template structure should be used for qualitative scenario results?"`

#### Phase 5: Governance
- Assess board oversight structures
- Generate director questionnaire
- Identify remuneration linkage opportunities
- Notebook query: `"What questions should directors be asking about climate oversight?"`

#### Phase 6: Draft Disclosure
- Structure four-pillar Climate Statement (Governance, Strategy, Risk, first 3 pillars)
- Ensure consistency with financial statement assumptions
- Notebook query: `"What does each section of the four-pillar Climate Statement look like?"`

**Stage 1 Outputs:**
- `./outputs/[client]/materiality-assessment.md`
- `./outputs/[client]/scenario-analysis.md`
- `./outputs/[client]/governance-framework.md`
- `./outputs/[client]/draft-disclosure-sections.md`
- `./outputs/[client]/handoff-summary.md`

**Stage 2 Deliverables:**
- Materiality Assessment Report (Word doc with logic tree outputs)
- Scenario Analysis Narratives (disclosure-ready sections)
- Governance Framework Document (board roles, committee structure)
- Director's Oversight Questionnaire (standalone board handout)
- Draft Climate Statement (Governance + Strategy + Risk Management)

---

### `/climate-report` — Package 3: Full AASB S2 Report Build

**Target:** Group 2 entities needing complete Year 1 sustainability report  
**Suggested Price:** $20,000 - $35,000

**Intake:** Same as Package 2, plus:
- General Ledger export (or top spend categories by value)
- Physical asset register with locations
- Existing emissions data (if any)
- Transition plan status (if any)

**Execution Phases:**

Phases 1-6: Same as Package 2, plus:

#### Phase 7: Scope 3 — Spend-Based Triage
- Map GL categories to EXIOBASE emission factors
- Calculate estimated Scope 3 emissions
- Identify top 5 emission categories
- Notebook query: `"What is the spend-based methodology and how are GL categories mapped to emission factors?"`

#### Phase 8: Scope 3 — Data Gaps Disclosure
- Draft mandatory data gaps statement
- Document methodology limitations
- Outline Year 2 improvement plan
- Notebook query: `"What does the mandatory data gaps disclosure statement contain?"`

#### Phase 9: Physical Risk Assessment
- Map entity's physical locations to 5 Australian hazards
- Translate to financial statement line items using AASB standards
- Notebook query: `"What are the top 5 physical risks for Australian mid-market and how do they map to financial effects?"`

#### Phase 10: Physical Risk — Adaptation
- Apply Thermodynamic Cliff analysis where relevant
- Justify adaptation CapEx recommendations
- Notebook query: `"How does the Thermodynamic Cliff concept justify adaptation CapEx?"`

#### Phase 11: Metrics & Targets
- Compile cross-industry metrics (7 categories)
- Define internal carbon price (if applicable)
- Map remuneration linkage
- Notebook query: `"What cross-industry metrics are required — asset vulnerability, CapEx deployed, internal carbon price?"`

#### Phase 12: Transition Plan
- Structure transition plan (or draft "no plan" disclosure)
- Identify near/medium/long-term decarbonization actions
- Notebook query: `"What must a transition plan contain and what if the entity doesn't have one?"`

#### Phase 13: Legal Protections
- Draft Directors' Declaration template
- Document modified liability protections available
- Identify exposure areas where protection has expired
- Notebook query: `"What are the director declaration requirements and limited liability provisions?"`

#### Phase 14: Report Assembly
- Compile all sections into single structured document
- Verify four-pillar completeness
- Ensure financial statement consistency
- Notebook query: `"What does the complete annual reporting suite look like — structure, front matter, assurance?"`

**Stage 1 Outputs:**
- All Package 2 outputs, plus:
- `./outputs/[client]/scope3-inventory.md`
- `./outputs/[client]/physical-risk-assessment.md`
- `./outputs/[client]/metrics-and-targets.md`
- `./outputs/[client]/transition-plan.md`
- `./outputs/[client]/legal-framework.md`
- `./outputs/[client]/report-structure.md`
- `./outputs/[client]/handoff-summary.md`

**Stage 2 Deliverables:**
- Complete Sustainability Report (Word doc, four-pillar structure)
- Scope 3 Emissions Inventory (spreadsheet with GL mapping)
- Physical Risk Assessment Matrix (hazard → financial mappings)
- Transition Plan Document (or "no plan" disclosure)
- Director's Declaration Template
- Data Gaps Disclosure Statement
- Board Presentation Deck (PowerPoint)
- Proposal Site (interactive client-facing delivery)

---

## Integration with BLVNK Canvas

**Cross-sell logic:** Any Canvas client in a carbon-intensive industry or with >$50M revenue is a potential BLVNK Consulting client.

**If client is both a Canvas marketing client AND needs AASB S2:**
- Sustainability work feeds INTO the marketing narrative (genuine ESG story, not greenwashing)
- Canvas Content & Communications can produce sustainability messaging
- Canvas Digital Marketing can build public-facing sustainability page
- Proposal site includes both marketing strategy AND sustainability report
- The Readiness Audit is the natural entry point cross-sell

---

## Validation Queries

After building deliverables, run these sanity checks against the notebook:

```
"Is [specific framework referenced] actually in your sources?"
"What does [standard] say about [specific requirement we cited]?"
"Are there any exceptions or reliefs that apply to [client's situation]?"
```

**Pass criteria:** Notebook returns specific, source-grounded answers — not generic climate advice.

---

## Scope Boundaries

### What BLVNK Consulting DOES (notebook-supported)
✅ AASB S2 gap analysis and readiness audits  
✅ Materiality assessments (Skeptical CFO Test)  
✅ Qualitative scenario analysis (both mandatory narratives)  
✅ Spend-based Scope 3 estimation using GL data  
✅ Physical risk mapping for Australian hazards  
✅ Governance framework design and director briefings  
✅ Disclosure drafting and report structure  
✅ Proportionality mechanism guidance  

### What BLVNK Consulting DOES NOT DO (refer out)
❌ Asset-level geospatial risk modeling → Jupiter Intelligence, Munich Re, XDI  
❌ Primary emissions measurement / on-site auditing  
❌ Formal assurance or audit (ASSA 5000) → Accounting firms  
❌ Bespoke quantitative financial damage functions → Actuarial firms  
❌ Carbon credit verification → Specialist agencies  
❌ Sector-specific decarbonisation pathways → SBTi, specialist firms  

**These are referral opportunities and partnership channels, not failures.**

---

## Hard Rules

1. **Query the notebook first.** Every framework must trace to source.
2. **Never write disclosure content from general knowledge.** Must be notebook-grounded.
3. **Never produce formatted client documents in Claude Code.** That's Stage 2.
4. **Never provide formal legal or assurance advice.** We prepare disclosures, not legal opinions.
5. **Always flag scope boundaries.** If the notebook can't support it, refer out.
6. **Always include data gaps disclosure.** Transparency is both legally required and professionally essential.

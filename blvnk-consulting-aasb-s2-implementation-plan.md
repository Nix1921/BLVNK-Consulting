# BLVNK Consulting — AASB S2 Sustainability Reporting
# Implementation Plan for Claude Code

---

## Context

BLVNK Consulting is the environmental consulting arm alongside BLVNK Canvas (marketing).
This skill enables delivery of AASB S2 climate-related financial disclosure services to
mid-market Australian entities (Group 2: revenue >$200M, Group 3: revenue >$50M).

**Regulatory Timeline (why this matters NOW):**
- Group 1 (revenue >$500M): Reporting from January 2025 — already live
- Group 2 (revenue >$200M): Reporting from July 2026 — months away, most aren't ready
- Group 3 (revenue >$50M): Reporting from July 2027 — need 12-18 months lead time
- Reasonable assurance (full audit) required from 2030 for all groups

**Business Model:** Same as BLVNK Canvas — AI-powered consultancy, one person + tools,
productized packages, delivered as interactive proposal sites with supporting documents.

---

## Two-Stage Delivery Workflow

This skill uses a split workflow between two environments:

### Stage 1: Intelligence Layer (Claude Code in Antigravity)
- Queries the AASB S2 notebook for frameworks, protocols, and analysis
- Runs materiality filters, scenario analysis, gap assessments
- Generates structured outputs as markdown files
- Orchestrates the engagement phases via slash commands

### Stage 2: Document Production (Claude in Cowork / Claude.ai)
- Takes Stage 1 outputs and produces client-ready deliverables
- Formatted Word documents (sustainability reports, board briefings)
- PDF gap analysis reports with tables and checklists
- PowerPoint board presentation decks
- Disclosure statement templates with proper legal language
- Proposal sites (same as BLVNK Canvas delivery model)

**Rule:** Claude Code generates the intelligence. Claude/Cowork produces the documents.
Do NOT try to produce formatted client deliverables in Claude Code.

---

## Notebook Architecture

Unlike BLVNK Canvas (7 department notebooks), BLVNK Consulting currently operates
from a single comprehensive notebook covering all five protocols.

### Primary Notebook: AASB S2 Consultant's Field Guide
- **Coverage:** Materiality, Scenario Analysis, Scope 3 Triage, Physical Risk, Gap Analysis
- **Sources:** AASB S2 standard, Corporations Act requirements, BDO guides, EY guidance,
  PwC implementation notes, WBCSD adaptation framework, NGFS scenario data,
  McKinsey adaptation research, ASIC regulatory guidance, World Bank risk frameworks
- **Strongest areas:** Materiality methodology, qualitative scenario templates, mid-market
  proportionality mechanisms, Australian physical risk mapping, disclosure structures
- **Known gaps:** Asset-level geospatial data, primary Scope 3 supplier data, bespoke
  financial damage functions, sector-specific decarbonisation pathways, carbon credit ratings

**Future expansion:** As client base grows, consider splitting into dedicated notebooks:
- Scenario Analysis & Climate Science notebook
- Emissions Measurement & Scope 3 notebook
- Australian Regulatory & Legal notebook
- Physical Risk & Adaptation notebook

Only split when the single notebook becomes unwieldy or source limits are hit.

---

## Productized Packages

### Package 1: Climate Readiness Audit — $[TBD]
**Target:** Group 3 entities 12-18 months out from reporting deadline
**What it delivers:**
- AASB S2 20-question readiness checklist (scored and prioritized)
- Group classification confirmation and timeline mapping
- Data maturity assessment across governance, strategy, risk, metrics
- Prioritized action plan with estimated effort per gap

**Notebook queries at each phase:**
- Phase 1 (Intake): "What diagnostic questions assess governance, strategy, and risk foundations?"
- Phase 2 (Assessment): "What does the 20-question checklist cover and how should answers be prioritized?"
- Phase 3 (Roadmap): "What are the Year 1 mandatory vs. delayed requirements for Group 2/3 entities?"

**Stage 2 deliverables (produced in Cowork/Claude.ai):**
- Gap Analysis Report (formatted PDF with scoring matrix)
- Compliance Roadmap (timeline document with milestones)
- Board Summary Briefing (1-2 page executive summary)

---

### Package 2: Compliance Foundations — $[TBD]
**Target:** Group 2/3 entities ready to build their first disclosure
**What it delivers:**
- Materiality assessment using the Skeptical CFO Test methodology
- Qualitative scenario analysis (1.5°C transition + 3°C+ physical narratives)
- Scope 1 & 2 emissions baseline methodology setup
- Governance structure recommendations with director questionnaire
- Draft disclosure sections for Governance, Strategy, and Risk Management pillars

**Notebook queries at each phase:**
- Phase 1 (Materiality): "What are the materiality trigger thresholds and how does the qualitative check work?"
- Phase 2 (Materiality): "How does the Skeptical CFO Test translate climate hazards to accounting standards?"
- Phase 3 (Scenarios): "What are the required scenario parameters for 1.5°C and 3°C+ narratives?"
- Phase 4 (Scenarios): "What disclosure template structure should be used for qualitative scenario results?"
- Phase 5 (Governance): "What questions should directors be asking about climate oversight?"
- Phase 6 (Disclosure): "What does each section of the four-pillar Climate Statement look like?"

**Stage 2 deliverables (produced in Cowork/Claude.ai):**
- Materiality Assessment Report (Word doc with logic tree outputs)
- Scenario Analysis Narratives (formatted disclosure-ready sections)
- Governance Framework Document (board roles, committee structure, remuneration links)
- Director's Oversight Questionnaire (standalone board handout)
- Draft Climate Statement (Governance + Strategy + Risk Management sections)

---

### Package 3: Full AASB S2 Report Build — $[TBD]
**Target:** Group 2 entities needing a complete sustainability report for Year 1
**What it delivers:**
- Everything in Package 2, PLUS:
- Scope 3 spend-based triage (GL mapping to emission factors)
- Physical risk assessment (5 Australian hazards mapped to financial effects)
- Transition plan framework
- Complete Metrics & Targets section
- Legal protection disclosure statements
- Full Climate Statement ready for limited assurance review

**Notebook queries at each phase:**
- Phases 1-6: Same as Package 2
- Phase 7 (Scope 3): "What is the spend-based methodology and how are GL categories mapped to emission factors?"
- Phase 8 (Scope 3): "What does the mandatory data gaps disclosure statement contain?"
- Phase 9 (Physical Risk): "What are the top 5 physical risks for Australian mid-market and how do they map to financial effects?"
- Phase 10 (Physical Risk): "How does the Thermodynamic Cliff concept justify adaptation CapEx?"
- Phase 11 (Metrics): "What cross-industry metrics are required — asset vulnerability, CapEx deployed, internal carbon price?"
- Phase 12 (Transition): "What must a transition plan contain and what if the entity doesn't have one?"
- Phase 13 (Legal): "What are the director declaration requirements and limited liability provisions?"
- Phase 14 (Assembly): "What does the complete annual reporting suite look like — structure, front matter, assurance?"

**Stage 2 deliverables (produced in Cowork/Claude.ai):**
- Complete Sustainability Report (Word doc, four-pillar structure)
- Scope 3 Emissions Inventory (spreadsheet with GL mapping)
- Physical Risk Assessment Matrix (formatted table with hazard-to-financial mappings)
- Transition Plan Document (or explicit "no plan" disclosure statement)
- Director's Declaration Template
- Data Gaps Disclosure Statement (legal protection language)
- Board Presentation Deck (PowerPoint summarizing findings)
- Proposal Site (interactive client-facing delivery, same as BLVNK Canvas model)

---

## Slash Commands

```
/climate-audit        → Runs Package 1 (Readiness Audit)
/climate-foundations   → Runs Package 2 (Compliance Foundations)
/climate-report        → Runs Package 3 (Full Report Build)
```

Each command should:
1. Confirm which package is being run
2. Request client intake information (entity name, group classification, industry, revenue,
   financial year end, existing reporting status, known climate exposures)
3. Execute phases sequentially, querying the notebook at each phase
4. Generate structured markdown outputs per phase into `./outputs/[client-name]/`
5. Produce a handoff summary listing all outputs ready for Stage 2 document production

---

## Skill Build Process (Following the Playbook)

### Step 1: Notebook Audit

Create: `./outputs/aasb-s2-notebook-audit.md`

Claude Code must query the AASB S2 notebook and document:
- Exact source count and key sources
- Every framework/protocol covered with depth rating
- Templates and reusable components identified
- Gaps confirmed (the 5 gaps listed above)

### Step 2: Deep Interrogation

Run these queries against the notebook (minimum — add more as needed):

**Universal queries:**
```
1. "List ALL frameworks, protocols, and methodologies in your sources with which source each comes from."
2. "What practical templates, checklists, and step-by-step processes do your sources contain?"
3. "What common mistakes and anti-patterns do your sources cover for first-time reporters?"
4. "What metrics, KPIs, and measurement frameworks do your sources recommend?"
5. "What case studies or real-world examples of mid-market AASB S2 compliance are in your sources?"
```

**Domain-specific queries:**
```
6. "Walk through the complete materiality assessment process from trigger identification to CFO sign-off."
7. "What are the exact parameters and assumptions required for the two mandatory climate scenarios?"
8. "Detail the spend-based Scope 3 calculation methodology including GL categories and emission factor sources."
9. "Map each of the 5 Australian physical risks to specific financial statement line items and accounting standards."
10. "What are the Year 1 mandatory requirements vs. available transitional reliefs for Group 2 entities?"
11. "What does the proportionality mechanism allow — when can qualitative replace quantitative disclosure?"
12. "What legal protections exist for directors in the first three years and what are the conditions?"
```

### Step 3: Document Findings

Create: `./outputs/aasb-s2-notebook-research.md`

Record every framework found, its source, depth, and gaps — per the playbook template.

### Step 4: Build Knowledge File

Create: `~/.claude/knowledge/sustainability-consulting/aasb-s2-climate-disclosure.md`

**Structure by protocol (matching notebook architecture):**
- Protocol 1: Materiality Filter (grounded in notebook — Skeptical CFO Test, trigger thresholds)
- Protocol 2: Scenario Analysis (grounded — Good Enough method, two required narratives)
- Protocol 3: Scope 3 Triage (grounded — spend-based methodology, GL mapping, legal statement)
- Protocol 4: Physical Risk Defense (grounded — 5 Australian hazards, Thermodynamic Cliff)
- Protocol 5: Gap Analysis (grounded — 20-question checklist, Year 1 requirements)
- Known Gaps: (flagged transparently — geospatial data, damage functions, etc.)

**Rules:**
- Only include what the notebook actually covers
- Reference the notebook explicitly in each section
- Flag where the notebook is shallow or where external tools are needed
- Note the known gaps as scope boundaries, not failures

### Step 5: Build Skill File

Create: `~/.claude/skills/aasb-s2-reporting/SKILL.md`

Must include:
- The notebook required and what it provides
- Workflow phases for each package with specific notebook queries
- The two-stage workflow (Claude Code → Cowork handoff)
- Integration points (e.g., if a client is also a BLVNK Canvas marketing client)
- Validation queries

### Step 6: Validation

Run test scenarios:
- "Run a climate readiness audit for a Group 2 manufacturing entity in regional QLD with $300M revenue"
- "Build a materiality assessment for a logistics company with coastal warehouses"
- "Generate a qualitative scenario analysis for an agricultural processor"

**Pass criteria:** Notebook returns specific, source-grounded frameworks — not generic climate advice.

### Step 7: Update Documentation

1. **CLAUDE.md** — Add BLVNK Consulting skill and slash commands
2. **MEMORY.md** — Add AASB S2 notebook ID, source count, last audit date
3. **Proposal template** — Create/adapt proposal site template for sustainability engagements

---

## Scope Boundaries

### What BLVNK Consulting DOES (notebook-supported):
- AASB S2 gap analysis and readiness audits
- Materiality assessments using financial materiality methodology
- Qualitative scenario analysis (both mandatory narratives)
- Spend-based Scope 3 estimation using GL data
- Physical risk mapping for Australian-specific hazards
- Governance framework design and director briefings
- Disclosure drafting and report structure
- Proportionality mechanism guidance (when qualitative is acceptable)

### What BLVNK Consulting DOES NOT DO (beyond notebook coverage):
- Asset-level geospatial risk modeling (refer to Jupiter Intelligence, Munich Re, or CAT model providers)
- Primary emissions measurement or on-site auditing
- Formal assurance or audit services (refer to accounting firms with ASSA 5000 capability)
- Bespoke quantitative financial damage functions (refer to specialist actuarial/climate economics firms)
- Carbon credit verification or offset procurement
- Sector-specific decarbonisation pathway modeling for niche industries

**These are referral opportunities, not failures.** Position them as partnership channels.

---

## Pricing Considerations

Pricing TBD, but consider:
- **Regulatory urgency:** Group 2 deadline is July 2026 — clients are time-pressured
- **Comparable market rates:** Big 4 charge $50K-$200K+ for AASB S2 engagements
- **BLVNK positioning:** AI-powered, faster, more affordable — same as Canvas positioning
- **Entry point matters:** The Readiness Audit should be priced to convert, similar to Brand Sprint logic
- **Scope 3 complexity:** The Full Report Build is significantly more work than the Readiness Audit

Suggested exploration:
- Readiness Audit: $2,000 - $5,000
- Compliance Foundations: $8,000 - $15,000
- Full Report Build: $20,000 - $35,000

These are starting points — validate against what mid-market firms are currently paying
for AASB S2 help. The value prop is speed and cost vs. Big 4, not competing on price with
sole-practitioner accountants who don't have the methodology depth.

---

## Integration with BLVNK Canvas

If a client is both a BLVNK Canvas marketing client AND needs AASB S2 compliance:
- The sustainability work feeds INTO the marketing narrative (genuine ESG story, not greenwashing)
- Canvas's Content & Communications department can produce sustainability messaging
- Canvas's Digital Marketing department can build the public-facing sustainability page
- The proposal site can include both the marketing strategy AND the sustainability report

**Cross-sell logic:** Any Canvas client in a carbon-intensive industry or with >$50M revenue
is a potential BLVNK Consulting client. The readiness audit is the natural entry point.

---

## Quality Checklist

Before this skill is considered complete:

- [x] Notebook audit completed and documented → `./outputs/aasb-s2-notebook-audit.md` (2026-02-25)
- [x] All 12+ structured queries run against the notebook (12 queries, all returned source-grounded responses)
- [x] Research file created at `./outputs/aasb-s2-notebook-research.md`
- [x] Knowledge file references notebook and only includes grounded frameworks → `.agent/knowledge/sustainability-consulting/aasb-s2-climate-disclosure.md`
- [x] Skill file specifies notebook queries for each phase of each package → `.agent/skills/aasb-s2-reporting/SKILL.md`
- [x] Two-stage workflow (Claude Code → Cowork) documented in skill file
- [x] Slash commands registered (/climate-audit, /climate-foundations, /climate-report) → `.agent/workflows/`
- [x] Validation test scenarios pass with source-grounded responses (3/3 passed)
- [x] Scope boundaries clearly defined (what we do vs. refer out)
- [x] CONTEXT.md and MEMORY.md created → `.agent/CONTEXT.md`, `.agent/MEMORY.md`
- [x] Proposal site template created → `./proposal-template/` (index.html template + example.html + proposal.css + README.md)
- [ ] Stage 2 document templates identified (Word, PDF, PPTX formats needed)

---

## Hard Rules

1. **Follow the Skill-Building Playbook.** Query the notebook first. Always.
2. **Never write disclosure content from general knowledge.** Every framework must trace to the notebook.
3. **Never produce formatted client documents in Claude Code.** That's Stage 2 work for Cowork/Claude.ai.
4. **Never provide formal legal or assurance advice.** BLVNK Consulting helps prepare disclosures — it does not replace lawyers or auditors.
5. **Always flag scope boundaries.** If the notebook can't support it, don't offer it. Refer out.
6. **Always include the data gaps disclosure.** Transparency about methodology limitations is both legally required and professionally essential.

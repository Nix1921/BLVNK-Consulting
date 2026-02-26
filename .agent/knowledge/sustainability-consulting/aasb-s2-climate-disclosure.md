# AASB S2 Climate-Related Financial Disclosures
## Knowledge File — BLVNK Consulting

**Source Notebook:** Navigating Climate Scenarios and Sustainability Data Metrics  
**Notebook ID:** `0699e3d2-f169-409d-ad43-ecda8c591bbb`  
**Last Audited:** 2026-02-25  
**Source Count:** 54  

---

## Protocol 1: Materiality Filter

> **Grounded in:** Consultant's Field Guide, AICD Director's Guide, Chartered Accountants ANZ, AASB S2 standard, ERM quantification guide

### Purpose
Determine whether climate-related information is **financially material** — i.e., could it reasonably influence the decisions of investors, lenders, or creditors? This is **financial materiality** (single materiality), not double materiality (which AASB S2 does not require, though CSRD does).

### Phase 1: Trigger Identification

Apply structured qualitative thresholds to filter the universe of climate data. If any threshold is breached, the risk proceeds to Phase 2.

| Risk Category | Trigger Threshold | Financial Logic |
|---|---|---|
| **Asset Concentration** | >5% of total asset value in high-risk physical zone (flood, bushfire, coastal) | Sudden impairment or loss of insurance eligibility |
| **Revenue Sensitivity** | >10% of revenue from carbon-intensive products facing market contraction | Revenue volatility, loss of market share to low-carbon competitors |
| **Operational Criticality** | Climate hazard impacts >20% of workforce productivity for >15 days/year | Direct margin compression via reduced labor efficiency |
| **Supply Chain** | Tier-1 supplier (>10% input costs) in high-risk vulnerability region | Inventory shortages increasing COGS |
| **Covenants** | Climate-driven asset devaluation could trigger debt-to-equity breach | Immediate threat to access to capital, going concern risk |

### Phase 2: Skeptical CFO Test

Translate each triggered risk into financial statement language:

- **Valuation:** How does a 2°C vs 4°C scenario change the DCF discount rate?
- **Assets:** Does the transition plan require shortening useful life → accelerating depreciation?
- **Liabilities:** Does the risk create a present obligation → provision required under AASB 137?

**The test passes when the CFO can see the risk on a specific financial statement line item.**

### Phase 3: Quantification

- Apply scenario analysis (1.5°C + >2.5°C) to quantify affected line items
- If quantitative data unavailable "without undue cost or effort" → qualitative allowed
- Must explain why quantitative wasn't provided and identify affected line items

### Phase 4: CFO Sign-Off

- Consistency check: sustainability report assumptions must match financial statement assumptions
- Document the materiality decision process (paper trail for audit)
- Directors' declaration: "reasonable steps" qualification available for first 3 years

### Notebook Query
```
"What are the materiality trigger thresholds and how does the qualitative check work?"
"How does the Skeptical CFO Test translate climate hazards to accounting standards?"
```

---

## Protocol 2: Scenario Analysis

> **Grounded in:** NGFS Technical Documentation (3 PDFs), AASB S2 standard, Consultant's Field Guide, RSM Episode 7, World Bank framework, IPCC/IEA sources

### Mandatory Requirements

**Two scenarios required** (Corporations Act 2001):
1. **Scenario A (1.5°C)** — Aligned with Climate Change Act 2022. High transition risk, rapid policy action.
2. **Scenario B (>2.5°C)** — ASIC clarified "well exceeds 2°C" means minimum 2.5°C. High physical risk.

### The "Good Enough" Qualitative Method (Mid-Market)

For mid-market entities lacking resources for quantitative modeling, the proportionality mechanism allows:

**Qualitative scenario narratives** describing two futures:
- **"Transition-Heavy" (1.5°C):** Aggressive carbon pricing (>$200/tonne by 2035), rapid renewables adoption, high compliance CapEx
- **"Physical-Heavy" (>2.5°C):** Current policies continued, exponential extreme weather, chronic productivity declines

### Required Disclosures Per Scenario
- Which scenarios used and their sources (NGFS, IPCC, IEA)
- Coverage scope (full operations or specific business units/locations)
- Time horizons (short, medium, long term — entity-defined)
- Key assumptions:
  - Climate-related policies (carbon taxes, emissions caps)
  - Macroeconomic trends (GDP, inflation, interest rates)
  - Energy usage and mix
  - Technology developments (CCS, electrification)

### Data Sources for Scenario Construction
- **NGFS:** Net Zero 2050 (1.5°C), Current Policies (3°C+)
- **IPCC:** Shared Socio-economic Pathways (SSPs), Representative Concentration Pathways (RCPs)
- **IEA:** NZE Scenario, STEPS (Stated Policies)
- **NGFS EnTry Tool:** Python-based report template with pre-generated plots

### Notebook Query
```
"What are the required scenario parameters for 1.5°C and 3°C+ narratives?"
"What disclosure template structure should be used for qualitative scenario results?"
```

---

## Protocol 3: Scope 3 Triage

> **Grounded in:** Climatiq EXIOBASE guide, GHG Educational Material (x2), Consultant's Field Guide, AASB S2 standard, GHG Protocol

### Year 1 Relief
Group 2 entities are **exempt from Scope 3 disclosure in Year 1**. Becomes mandatory from Year 2. Early preparation strongly recommended.

### Spend-Based Methodology

**Formula:**
```
Emissions (kg CO₂-e) = Spend ($) × Emission Factor (kg CO₂-e / $)
```

**Process:**
1. **Extract** — Pull expenditure from ERP/accounts payable
2. **Clean** — Remove non-emissive items (see exclusions below)
3. **Map** — GL category → EXIOBASE industry sector (163 product groups × 200 industries)
4. **Adjust** — Inflation, currency, purchaser-to-basic price conversion
5. **Calculate** — Adjusted spend × emission factor

### GL Categories

**Include (Scope 3):**
- Purchased goods (office supplies, IT hardware, raw materials)
- Capital goods (machinery, vehicles, furniture)
- Professional services (legal, accounting, consulting, software)
- Freight & logistics (if no activity-based data)

**Exclude (Non-Emissive / Double-Count):**
- Fuel, natural gas, electricity (Scope 1 & 2)
- Salaries, wages, payroll, superannuation
- Depreciation, amortization, interest, bad debts, fines, taxes, donations
- Inter-company transfers, financial investments

### Emission Factor Sources
- **EXIOBASE** — Primary recommendation
- **Australian National Greenhouse Accounts** — Australian-specific
- **USEEIO** — US equivalent

### Data Gaps Disclosure (Mandatory)
When using spend-based estimates, entities must disclose:
- Methodology used and inputs/assumptions
- Acknowledgment of reliance on secondary data
- Plans to improve data quality in subsequent years

### ⚠ Known Gap
The notebook covers spend-based methodology comprehensively but **lacks supplier-specific primary data tools.** For high-impact Scope 3 categories, refer to GHG Protocol Scope 3 guidance on supplier engagement.

### Notebook Query
```
"What is the spend-based methodology and how are GL categories mapped to emission factors?"
"What does the mandatory data gaps disclosure statement contain?"
```

---

## Protocol 4: Physical Risk Defense

> **Grounded in:** McKinsey adaptation mapping, Thermodynamic Cliff (MDPI), Australia's National Climate Risk Assessment, ANU financial assets paper, WBCSD adaptation guide, World Bank framework

### 5 Australian Physical Risks → Financial Impact Mapping

#### 1. Extreme Heat / Heat Stress
| Financial Impact | AASB Standard |
|---|---|
| ↑ Operating expenses (overtime, cooling, insurance) | AASB 101 (Presentation) |
| ↓ Revenue (production delays, capacity reduction) | AASB 101 |
| Provisions for onerous contracts (heat delays) | AASB 137 (Provisions) |
| Asset impairment (permanently reduced capacity) | AASB 136 (Impairment) |

#### 2. Riverine & Flash Flooding
| Financial Impact | AASB Standard |
|---|---|
| Inventory write-downs (damaged stock) | AASB 102 (Inventories) |
| PPE impairment/write-off | AASB 116 (PPE), AASB 136 |
| ↑ Clean-up, logistics, insurance costs | AASB 101 |

#### 3. Tropical Cyclones
| Financial Impact | AASB Standard |
|---|---|
| Catastrophic PPE loss, replacement CapEx | AASB 116 |
| Rehabilitation/restoration provisions | AASB 137 |
| Revenue loss from extended downtime | AASB 101 |

#### 4. Coastal Inundation / Erosion
| Financial Impact | AASB Standard |
|---|---|
| Investment property/land devaluation | AASB 13 (Fair Value) |
| Accelerated depreciation (reduced useful life) | AASB 116 |
| LTV covenant breaches (debt triggers) | AASB 9 (Financial Instruments) |

#### 5. Severe Drought
| Financial Impact | AASB Standard |
|---|---|
| ↑ COGS (water/commodity input costs) | AASB 102 |
| ↓ Revenue (reduced production yields) | AASB 141 (Agriculture) |
| Biological asset fair value decline | AASB 141 |
| Water-dependent asset impairment | AASB 136 |

### The Thermodynamic Cliff Concept
Physics-based argument for adaptation CapEx: when infrastructure reaches thermal design limits, failure is non-linear. This justifies proactive investment before the "cliff" rather than reactive repair after. Notebook source: MDPI Systems journal article on digital infrastructure.

### ⚠ Known Gap
The notebook covers sector-level physical risk mapping but **lacks asset-level geospatial data** for site-specific analysis. Refer to Jupiter Intelligence, Munich Re, XDI, or CSIRO for geocoded hazard data. Qualitative risk narratives using proportionality mechanism are acceptable for Year 1.

### Notebook Query
```
"What are the top 5 physical risks for Australian mid-market and how do they map to financial effects?"
"How does the Thermodynamic Cliff concept justify adaptation CapEx?"
```

---

## Protocol 5: Gap Analysis

> **Grounded in:** Consultant's Field Guide (20-question checklist), NettZero checklist, QAO guidance, 5 Key Steps (Sweep), AICD director oversight questions

### 20-Question Readiness Checklist

Organized by AASB S2's four pillars with Year 1 mandatory vs. delayed prioritization:

**Governance:**
- Is there a designated board-level member/committee for climate oversight?
- Does the board receive regular climate risk briefings?
- Is climate linked to executive remuneration?

**Strategy:**
- Have material climate-related risks and opportunities been formally identified?
- Has strategy resilience been tested against two scenarios (1.5°C + >2.5°C)?
- Are current and anticipated financial effects of climate risks quantified?

**Risk Management:**
- Is climate risk integrated into the overall enterprise risk management process?
- Are there processes to identify, assess, and prioritize climate risks?
- Is climate risk monitoring continuous or periodic?

**Metrics & Targets:**
- Are absolute Scope 1 and Scope 2 GHG emissions disclosed?
- Is there a Scope 3 measurement plan for Year 2 (even if exempt in Year 1)?
- Have cross-industry metrics (7 categories) been identified?
- Are internal carbon prices used in decision-making?
- Is executive remuneration linked to climate performance?

### Directors' Oversight Questions (AICD)
Consolidated across four pillars for board briefing use:
- Financial Effects: "Are disclosures consistent with the Financial Statements?"
- Scenario Analysis: "Has management documented inputs, assumptions, limitations?"
- Emissions: "What key judgements were applied calculating Scope 3?"
- Targets: "How often does management review progress against targets?"

### Year 1 Mandatory vs. Transitional Relief Matrix

| Requirement | Status for Group 2 Year 1 |
|---|---|
| Governance disclosures | ✅ Mandatory |
| Strategy disclosures | ✅ Mandatory |
| Risk Management disclosures | ✅ Mandatory |
| Scope 1 & 2 emissions | ✅ Mandatory |
| Scenario analysis (1.5°C + >2.5°C) | ✅ Mandatory (qualitative permitted) |
| Directors' declaration | ✅ Mandatory ("reasonable steps" standard) |
| Limited assurance | ✅ Mandatory (Scope 1/2, Governance, risk ID only) |
| Scope 3 emissions | ❌ Exempt Year 1 (mandatory Year 2) |
| Comparative information | ❌ Not required |
| Forward-looking statement protection | ⚠ Expired Dec 2025 (Group 2 not covered) |
| Modified liability (Scope 3, scenarios, transitions) | ✅ Available until Dec 2027 |

### Notebook Query
```
"What diagnostic questions assess governance, strategy, and risk foundations?"
"What does the 20-question checklist cover and how should answers be prioritized?"
"What are the Year 1 mandatory vs. delayed requirements for Group 2/3 entities?"
```

---

## Known Gaps (Scope Boundaries)

These represent **referral opportunities**, not capability failures. Always disclose transparently.

| Gap | Impact on Delivery | Mitigation / Referral |
|---|---|---|
| **Asset-level geospatial risk data** | Cannot do site-specific flood/fire mapping | Jupiter Intelligence, Munich Re, XDI, CSIRO. Use qualitative narratives |
| **Primary Scope 3 supplier data** | Ceiling is spend-based estimation | Acceptable Year 1 with disclosure. Supplier engagement program for Year 2 |
| **Bespoke financial damage functions** | Cannot model entity-specific actuarial impacts | NGFS damage functions as sector-level proxies. Refer to specialist actuarial firms |
| **Sector-specific decarbonisation pathways** | Cannot provide niche industry transition roadmaps | IEA/NGFS sector-average pathways. Refer to SBTi for target validation |
| **Carbon credit verification** | Cannot assess offset quality | Refer to specialist agencies. Note gross vs. net target disclosure requirements |
| **Real-world mid-market case studies** | No precedent exists (reporting starts July 2026) | AASB fictional examples (Companies B/C/D/E) + large-cap benchmarks |
| **SASB industry metrics** | Not mandatory under AASB S2 (recommended) | Flag as supplementary. Build sector guidance as client base grows |

---

## Anti-Patterns to Flag in Deliverables

Always check client deliverables against these common mistakes:

1. **Tick-box mentality** → Frame as strategic opportunity
2. **Boilerplate disclosures** → Must be entity-specific
3. **Greenwashing/Greenhushing** → Neither extreme is acceptable
4. **Inconsistency** → Sustainability assumptions must match financial statements
5. **Scope 3 procrastination** → Year 1 exempt ≠ ignore it
6. **Misusing "undue cost or effort"** → Not a free pass
7. **Scenario cherry-picking** → Must genuinely stress-test
8. **Siloed sustainability team** → Finance integration essential
9. **Over-reliance on consultants** → Directors must exercise due diligence
10. **Perfectionism** → Start imperfect, improve iteratively

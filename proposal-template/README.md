# AASB S2 Proposal Site Template

## Usage

This template is used by the `/climate-audit`, `/climate-foundations`, and `/climate-report` slash commands to generate interactive client-facing proposal sites.

### Template Variables

All client-specific content uses `{{TEMPLATE_VARS}}` format. When generating a proposal for a client, find-and-replace these variables:

#### Client Info
| Variable | Description | Example |
|---|---|---|
| `{{CLIENT_NAME}}` | Entity name | Acme Manufacturing Pty Ltd |
| `{{GROUP_NUMBER}}` | Reporting group (1/2/3) | 2 |
| `{{PACKAGE_NAME}}` | Selected package | Compliance Foundations |
| `{{PROPOSAL_DATE}}` | Date prepared | February 2026 |
| `{{REPORTING_DEADLINE}}` | Compliance start date | 1 July 2026 |
| `{{CONTACT_EMAIL}}` | BLVNK contact email | nik.smilevski@gmail.com |

#### Readiness Scores
| Variable | Description | Format |
|---|---|---|
| `{{OVERALL_SCORE}}` | Overall readiness % | 25 |
| `{{CRITICAL_GAPS}}` | Count of red items | 6 |
| `{{MODERATE_GAPS}}` | Count of amber items | 4 |
| `{{COMPLIANT_AREAS}}` | Count of green items | 2 |
| `{{GOV_SCORE}}` | Governance pillar % | 15 |
| `{{GOV_STATUS}}` | CSS class | low / medium / high |
| `{{STRAT_SCORE}}` | Strategy pillar % | 10 |
| `{{STRAT_STATUS}}` | CSS class | low / medium / high |
| `{{RISK_SCORE}}` | Risk Management % | 30 |
| `{{RISK_STATUS}}` | CSS class | low / medium / high |
| `{{METRICS_SCORE}}` | Metrics & Targets % | 20 |
| `{{METRICS_STATUS}}` | CSS class | low / medium / high |

#### Gap Analysis
| Variable | Description |
|---|---|
| `{{GAP_TITLE_N}}` | Gap finding headline |
| `{{GAP_DESCRIPTION_N}}` | Gap finding detail |

#### Scenarios
| Variable | Description |
|---|---|
| `{{TRANSITION_IMPACT_N}}` | Entity-specific 1.5°C impacts |
| `{{PHYSICAL_IMPACT_N}}` | Entity-specific >2.5°C impacts |

#### Risk Table
| Variable | Description |
|---|---|
| `{{HAZARD_N}}` | Physical hazard name |
| `{{EXPOSURE_N}}` | How the entity is exposed |
| `{{IMPACT_N}}` | Financial impact description |
| `{{STANDARD_N}}` | AASB standard reference |
| `{{SEVERITY_N}}` | CSS class (high / medium / low) |
| `{{SEVERITY_LABEL_N}}` | Display text (HIGH / MEDIUM / LOW) |

#### Roadmap
| Variable | Description |
|---|---|
| `{{ROADMAP_IMMEDIATE}}` | Month 1-2 actions |
| `{{ROADMAP_SHORT}}` | Month 3-4 actions |
| `{{ROADMAP_MEDIUM}}` | Month 5-8 actions |
| `{{ROADMAP_LONG}}` | Month 9-12 actions |

#### Deliverables
| Variable | Description |
|---|---|
| `{{DELIVERABLE_TITLE_N}}` | Deliverable name |
| `{{DELIVERABLE_DESC_N}}` | What it contains |

#### Pricing
| Variable | Description |
|---|---|
| `{{PRICE_1}}` | Package 1 price | 
| `{{PRICE_2}}` | Package 2 price |
| `{{PRICE_3}}` | Package 3 price |

### How It Works

1. The slash command runs the engagement phases and generates markdown outputs
2. Those outputs are used to populate the template variables
3. The completed HTML/CSS is deployed as a standalone proposal site
4. Client receives a URL to their personalized, interactive proposal

### Design System

- **Matches** the BLVNK Consulting brand (obsidian + teal)
- **Extends** with sustainability-specific components:
  - RAG-status gap analysis cards (red/amber/green)
  - Scenario comparison cards (transition vs. physical)
  - Physical risk matrix table
  - Four-pillar progress bars
  - Regulatory timeline
  - Accordion sections for transitional reliefs
  - Animated counters and scroll-triggered fade-ins

### Customization

- Add/remove gap cards, risk table rows, and deliverable items as needed
- Toggle the `featured` class on pricing cards to highlight the recommended package
- The template supports 1-3 pricing cards — remove any that don't apply

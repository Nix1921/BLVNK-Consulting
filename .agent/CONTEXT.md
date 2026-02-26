# BLVNK Consulting — Project Context

## Overview
BLVNK Consulting is the environmental consulting arm alongside BLVNK Canvas (marketing). It delivers AASB S2 climate-related financial disclosure services to mid-market Australian entities using an AI-powered consultancy model.

## Business Model
- Solo trader + AI tools (same as BLVNK Canvas)
- Productized packages delivered as interactive proposal sites with supporting documents
- Two-stage workflow: Claude Code (intelligence) → Cowork/Claude.ai (document production)

## Active Skills

### AASB S2 Reporting
- **Skill:** `.agent/skills/aasb-s2-reporting/SKILL.md`
- **Knowledge:** `.agent/knowledge/sustainability-consulting/aasb-s2-climate-disclosure.md`
- **Notebook ID:** `0699e3d2-f169-409d-ad43-ecda8c591bbb` (54 sources, audited 2026-02-25)

### Slash Commands
| Command | Package | Description |
|---|---|---|
| `/climate-audit` | Package 1 | Climate Readiness Audit ($2K-$5K) |
| `/climate-foundations` | Package 2 | Compliance Foundations ($8K-$15K) |
| `/climate-report` | Package 3 | Full AASB S2 Report Build ($20K-$35K) |

## Key Directories
- `./outputs/` — Client deliverable outputs (Stage 1 markdown)
- `.agent/skills/` — Skill definitions
- `.agent/knowledge/` — Knowledge files
- `.agent/workflows/` — Slash command workflows

## Hard Rules
1. Query the notebook before writing any climate content
2. Never produce formatted client documents in Claude Code (Stage 2 only)
3. Never provide formal legal or assurance advice
4. Always flag scope boundaries and refer out when appropriate
5. Always include data gaps disclosure

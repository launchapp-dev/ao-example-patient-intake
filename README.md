# patient-intake

AI-powered patient intake pipeline with triage scoring, insurance verification, and provider matching.

---

## What It Does

This example automates the full clinical intake process for a medical practice: a patient submits
a form, six specialized AI agents process it through clinical assessment, insurance checks, severity
triage, and provider matching — ultimately producing a ready-to-review appointment packet. Urgent
cases (ESI 1-2) route through a mandatory provider sign-off gate before proceeding.

This demonstrates how AO handles multi-step clinical workflows that combine AI reasoning,
structured data outputs, conditional routing, and human oversight.

---

## Workflow Diagram

```
Input: input/sample-intake-form.md
           │
           ▼
    ┌─────────────────┐
    │  intake-parse   │  intake-coordinator (haiku)
    │  Extract all    │  → workspace/patient-data.json
    │  patient data   │  → workspace/intake-summary.json
    └────────┬────────┘
             │
     ┌───────┴───────┐
     │               │
     ▼               ▼
┌──────────┐   ┌──────────────┐
│insurance │   │history-review│  (parallel-capable)
│-verify   │   │              │
│(sonnet)  │   │(sonnet)      │
│→insur.   │   │→history-     │
│  .json   │   │  review.json │
└────┬─────┘   └──────┬───────┘
     └────────┬────────┘
              │
              ▼
    ┌──────────────────┐
    │  triage-score    │  triage-nurse (opus)
    │  ESI 1-5 scoring │  sequential-thinking MCP
    │  + decision      │  → workspace/triage-assessment.json
    │  verdict         │
    └─────────┬────────┘
              │
    ┌─────────┴──────────┐
    │  verdict routing   │
    ├─────────────────────┤
    │  ESI 1-2 ──────────►│ provider-sign-off (MANUAL GATE)
    │                     │ Provider confirms or reworks
    │  ESI 3-5 ──────────►│
    └─────────┬───────────┘
              │
              ▼
    ┌──────────────────┐
    │  match-provider  │  provider-matcher (sonnet)
    │  Rank top 3      │  → workspace/provider-match.json
    │  providers       │
    └────────┬─────────┘
             │
             ▼
    ┌──────────────────┐
    │schedule-appoint  │  scheduler (haiku)
    │ment              │  → workspace/appointment.json
    └────────┬─────────┘
             │
             ▼
    ┌──────────────────┐
    │ compile-packet   │  command phase (node)
    │ Assemble final   │  → output/intake-packet.json
    │ output files     │  → output/patient-summary.md
    └──────────────────┘  → output/provider-brief.md
```

---

## Quick Start

```bash
cd examples/patient-intake
ao daemon start

# Run the full intake pipeline
ao queue enqueue \
  --title "patient-intake" \
  --description "Process sample patient intake form" \
  --workflow-ref patient-intake

# Watch progress
ao daemon stream --pretty

# Quick triage-only mode
ao workflow run quick-triage
```

---

## Agents

| Agent | Model | Role |
|---|---|---|
| **intake-coordinator** | claude-haiku-4-5 | Reads raw intake forms, extracts structured patient data, validates required fields |
| **insurance-verifier** | claude-sonnet-4-6 | Looks up plan in database, verifies eligibility, identifies coverage flags |
| **history-reviewer** | claude-sonnet-4-6 | Reviews medical records, flags drug interactions, assigns complexity score |
| **triage-nurse** | claude-opus-4-6 | Applies ESI 1-5 triage algorithm with step-by-step clinical reasoning |
| **provider-matcher** | claude-sonnet-4-6 | Matches patient to appropriate provider by specialty, network, and availability |
| **scheduler** | claude-haiku-4-5 | Generates appointment slot recommendation and patient prep instructions |

---

## ESI Triage Levels

| Level | Name | Description | Routing |
|---|---|---|---|
| ESI 1 | Resuscitation | Immediately life-threatening | → Manual provider sign-off |
| ESI 2 | Emergent | High-risk / severe pain / AMS | → Manual provider sign-off |
| ESI 3 | Urgent | Stable, needs 2+ resources | → Direct to provider matching |
| ESI 4 | Less Urgent | Stable, needs 1 resource | → Direct to provider matching |
| ESI 5 | Non-Urgent | Stable, no resources needed | → Direct to provider matching |

---

## Output Files

After a successful run, the following files are generated:

| File | Description |
|---|---|
| `output/intake-packet.json` | Complete intake record (all phases combined) |
| `output/patient-summary.md` | Patient-facing appointment confirmation with prep instructions |
| `output/provider-brief.md` | Provider-facing clinical brief with triage, history, and insurance |
| `output/manifest.json` | Run manifest with timestamps |
| `workspace/*.json` | Intermediate artifacts per phase |

---

## AO Features Demonstrated

1. **Decision contracts** — `triage-score` issues one of 5 ESI verdicts, routing the workflow
2. **Manual approval gates** — `provider-sign-off` pauses workflow for human review on urgent cases
3. **Multi-agent pipeline** — 6 agents with distinct specializations and different Claude models
4. **Output contracts** — Each phase declares required output files before the next phase runs
5. **Filesystem MCP** — Reading intake forms and writing structured JSON clinical artifacts
6. **Sequential-thinking MCP** — Structured step-by-step clinical reasoning in `triage-nurse`
7. **Command phases** — Node.js script in `compile-packet` assembles the final output packet
8. **Multi-model routing** — Haiku for fast parsing/scheduling, Sonnet for verification/matching, Opus for complex triage reasoning
9. **Conditional phase routing** — `on_verdict` sends ESI 1-2 through sign-off, ESI 3-5 direct to matching
10. **Multiple workflow definitions** — `patient-intake` (full) and `quick-triage` (triage-only)

---

## Configuration

### Insurance Plans (`config/insurance-plans.yaml`)
Contains a sample database of 8 insurance plans (BCBS PPO/HMO, Aetna, UHC, Cigna, Medicaid, Medicare, Self-Pay).
Add real plans for your organization by following the schema in the file.

### Providers (`config/providers.yaml`)
Contains 8 provider profiles across specialties (Internal Medicine, Family Medicine, Pediatrics,
Emergency Medicine, Surgery, OB/GYN, Psychiatry, NP). Customize with your actual provider directory.

### Triage Protocols (`config/triage-protocols.yaml`)
ESI algorithm decision tree, vital sign danger zones, and resource examples.
Based on the official Emergency Severity Index v4 algorithm.

---

## Sample Data

A realistic demo patient is included:
- **Patient:** Maria Elena Vasquez, 47F
- **Complaint:** 3-day progressive right-sided abdominal pain (7/10), nausea, vomiting
- **PMH:** Type 2 Diabetes, Hypertension, GERD, asymptomatic cholelithiasis
- **Insurance:** BCBS PPO Gold
- **Clinical context:** Prior RUQ gallstone finding — clinically interesting triage scenario (ESI 3)

---

## Requirements

**Tools needed:**
- Node.js (v18+) — for the compile-packet command phase
- `ao` CLI with daemon

**MCP servers (auto-installed via npx):**
- `@modelcontextprotocol/server-filesystem` — file read/write
- `@modelcontextprotocol/server-sequential-thinking` — clinical reasoning

**API keys:**
- `ANTHROPIC_API_KEY` — for all Claude agents

**No external APIs required** — all data is local (insurance plans, providers, patient forms).

---

## Project Structure

```
patient-intake/
├── .ao/workflows/
│   ├── agents.yaml          # 6 specialized clinical agents
│   ├── phases.yaml          # 9 workflow phases
│   ├── workflows.yaml       # patient-intake + quick-triage workflows
│   └── mcp-servers.yaml     # filesystem + sequential-thinking MCPs
├── config/
│   ├── insurance-plans.yaml # Sample insurance plan database (8 plans)
│   ├── providers.yaml       # Provider directory (8 providers)
│   └── triage-protocols.yaml # ESI algorithm reference data
├── input/
│   ├── sample-intake-form.md        # Realistic demo patient form
│   └── medical-history/
│       └── sample-history.md        # Prior medical records
├── templates/
│   ├── patient-summary-template.md  # Patient-facing output template
│   └── provider-brief-template.md   # Provider-facing output template
├── workspace/               # Intermediate JSON artifacts (auto-created)
├── output/                  # Final intake packet (auto-created)
├── CLAUDE.md
└── README.md
```

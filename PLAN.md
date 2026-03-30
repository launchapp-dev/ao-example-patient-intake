# Patient Intake & Triage Pipeline — Example Plan

## Overview

A healthcare patient intake automation pipeline that processes new patient forms, verifies
insurance eligibility, reviews medical history for relevant conditions, scores triage severity,
matches patients to appropriate providers, and schedules appointments. Demonstrates decision
contracts, manual approval gates, multi-agent collaboration, and structured output contracts.

## Agents

| Agent | Model | Role |
|---|---|---|
| **intake-coordinator** | claude-haiku-4-5 | Reads patient intake forms, extracts structured data (demographics, symptoms, insurance info) |
| **insurance-verifier** | claude-sonnet-4-6 | Verifies insurance eligibility, checks coverage, identifies copay/deductible, flags issues |
| **history-reviewer** | claude-sonnet-4-6 | Reviews medical history for relevant conditions, allergies, medications, contraindications |
| **triage-nurse** | claude-opus-4-6 | Scores triage severity (1-5 ESI scale), uses sequential thinking for clinical reasoning |
| **provider-matcher** | claude-sonnet-4-6 | Matches patient to appropriate provider based on specialty needs, availability, insurance network |
| **scheduler** | claude-haiku-4-5 | Generates appointment scheduling recommendation with preparation instructions |

## Phase Pipeline

```
intake-parse
    ↓
┌──────────────────────────┐
│  insurance-verify         │
│  history-review           │
└──────────────────────────┘
    ↓
triage-score → verdict (ESI 1-5)
    ↓
triage-routing
    ├── ESI 1-2 (emergent/urgent) → provider-sign-off (manual gate)
    └── ESI 3-5 (less urgent) → match-provider
    ↓
match-provider
    ↓
schedule-appointment
    ↓
compile-packet (command phase)
```

## Phases Detail

### 1. `intake-parse` (agent: intake-coordinator)
- Read patient intake form from `input/` directory via filesystem MCP
- Extract: demographics, chief complaint, symptom description, insurance card info, emergency contacts
- Validate required fields are present
- Output `workspace/patient-data.json` (structured patient record)
- Output `workspace/intake-summary.json` (quick reference for downstream agents)

### 2. `insurance-verify` (agent: insurance-verifier)
- Read patient data + insurance plan database from `config/insurance-plans.yaml`
- Verify plan is active and patient is eligible
- Determine: in-network status, copay amount, deductible status, prior auth requirements
- Flag issues: expired coverage, out-of-network, missing info
- Output `workspace/insurance-verification.json`

### 3. `history-review` (agent: history-reviewer)
- Read patient data + any prior records from `input/medical-history/` (if present)
- Identify: chronic conditions, allergies, current medications, past procedures
- Flag: drug interactions, contraindications, relevant family history
- Score complexity: simple, moderate, complex
- Output `workspace/history-review.json`

### 4. `triage-score` (agent: triage-nurse)
- Read patient data, insurance verification, and history review
- Use sequential thinking MCP for structured clinical reasoning
- Apply Emergency Severity Index (ESI) 1-5 scale:
  - ESI 1: Resuscitation (immediate life-threatening)
  - ESI 2: Emergent (high risk, confused, severe pain)
  - ESI 3: Urgent (stable but needs multiple resources)
  - ESI 4: Less Urgent (needs one resource)
  - ESI 5: Non-Urgent (needs no resources)
- **Decision contract**: must issue verdict: `esi-1`, `esi-2`, `esi-3`, `esi-4`, `esi-5`
- Output `workspace/triage-assessment.json`

### 5. `triage-routing` (routing phase)
- Based on triage verdict:
  - `esi-1` or `esi-2` → route to `provider-sign-off` (manual gate — urgent cases need human confirmation)
  - `esi-3`, `esi-4`, `esi-5` → route to `match-provider`

### 6. `provider-sign-off` (manual gate)
- Pauses workflow for provider review on ESI 1-2 cases
- Presents triage assessment and patient summary
- Provider decides: confirm and continue to matching, rework triage, or redirect to ER

### 7. `match-provider` (agent: provider-matcher)
- Read triage assessment, history review, insurance verification
- Read provider directory from `config/providers.yaml`
- Match based on: specialty needed, insurance network, availability, patient preferences
- Rank top 3 provider matches with reasoning
- Output `workspace/provider-match.json`

### 8. `schedule-appointment` (agent: scheduler)
- Read provider match and patient data
- Generate appointment recommendation: date/time slot, duration, location
- Generate patient prep instructions (fasting, documents to bring, etc.)
- Output `workspace/appointment.json`

### 9. `compile-packet` (command phase)
- Assemble all outputs into `output/` directory
- Generate patient intake packet: `output/intake-packet.json`
- Generate patient-facing summary: `output/patient-summary.md`
- Generate provider-facing brief: `output/provider-brief.md`
- Generate manifest

## Workflow Definitions

### Primary: `patient-intake` (full pipeline)
```yaml
phases:
  - intake-parse
  - insurance-verify
  - history-review
  - triage-score:
      on_verdict:
        esi-1:
          target: provider-sign-off
        esi-2:
          target: provider-sign-off
        esi-3:
          target: match-provider
        esi-4:
          target: match-provider
        esi-5:
          target: match-provider
  - provider-sign-off
  - match-provider
  - schedule-appointment
  - compile-packet
```

### Secondary: `quick-triage` (triage-only)
```yaml
phases:
  - intake-parse
  - triage-score
```

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| filesystem | @modelcontextprotocol/server-filesystem | Read intake forms, write workspace and output files |
| sequential-thinking | @modelcontextprotocol/server-sequential-thinking | Structured clinical reasoning for triage scoring |

## Supporting Files

### Config
- `config/insurance-plans.yaml` — Sample insurance plan database (plan names, network tiers, coverage rules)
- `config/providers.yaml` — Provider directory (specialties, availability, insurance networks accepted)
- `config/triage-protocols.yaml` — ESI triage decision support rules

### Sample Data
- `input/sample-intake-form.md` — A realistic patient intake form for demo purposes
- `input/medical-history/sample-history.md` — Sample prior medical history

### Templates
- `templates/patient-summary-template.md` — Template for patient-facing appointment summary
- `templates/provider-brief-template.md` — Template for provider-facing clinical brief

### Output
- `output/` — Final deliverables (intake packet, summaries, briefs)
- `workspace/` — Intermediate artifacts (parsed data, verification results, assessments)

## AO Features Demonstrated

1. **Decision contracts** — ESI triage severity verdict routing (5 levels)
2. **Manual approval gates** — Provider sign-off required for urgent cases (ESI 1-2)
3. **Multi-agent pipeline** — 6 specialized agents with different models
4. **Output contracts** — Structured JSON outputs between every phase
5. **Filesystem MCP** — Read forms, write structured clinical outputs
6. **Sequential-thinking MCP** — Structured clinical reasoning for triage
7. **Command phases** — Shell command for output packet assembly
8. **Multi-model routing** — Haiku for parsing/scheduling, Sonnet for verification/matching, Opus for triage
9. **Phase routing** — Severity-based workflow branching (urgent vs. routine)
10. **Multiple workflows** — Full intake + quick triage-only

## README Outline

1. One-liner: "AI-powered patient intake pipeline with triage scoring and provider matching"
2. What it does (paragraph)
3. Workflow diagram (ASCII)
4. Quick start: `cd examples/patient-intake && ao daemon start`
5. Agents table
6. How it works (phase-by-phase walkthrough)
7. Understanding ESI Triage Levels (table)
8. Configuration (insurance plans, providers, triage protocols)
9. AO features demonstrated
10. Requirements

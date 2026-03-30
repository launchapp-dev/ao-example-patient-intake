# Patient Intake & Triage Pipeline — Project Context

## What This Project Does

This is a healthcare patient intake automation pipeline. It processes patient intake forms through
a sequence of clinical steps: data extraction, insurance verification, medical history review,
triage scoring, provider matching, and appointment scheduling.

The pipeline produces three deliverables:
1. `output/intake-packet.json` — complete structured intake record
2. `output/patient-summary.md` — patient-facing appointment summary
3. `output/provider-brief.md` — provider-facing clinical brief

## Agent Roles

- **intake-coordinator** — Parses the raw intake form into structured JSON
- **insurance-verifier** — Verifies plan eligibility from config/insurance-plans.yaml
- **history-reviewer** — Reviews prior records, flags drug interactions and complexity
- **triage-nurse** — ESI 1-5 scoring with clinical reasoning (uses sequential-thinking MCP)
- **provider-matcher** — Selects best provider from config/providers.yaml
- **scheduler** — Generates appointment timing and patient prep instructions

## File Conventions

### Workspace artifacts (intermediate)
All intermediate outputs are written to `workspace/`:
- `workspace/patient-data.json` — full structured patient record
- `workspace/intake-summary.json` — abbreviated quick reference
- `workspace/insurance-verification.json` — eligibility and coverage details
- `workspace/history-review.json` — conditions, medications, allergies, complexity
- `workspace/triage-assessment.json` — ESI level, reasoning, resource predictions
- `workspace/provider-match.json` — ranked provider matches
- `workspace/appointment.json` — scheduling recommendation

### Input files
- `input/sample-intake-form.md` — the patient's submitted form
- `input/medical-history/*.md` — any prior medical records

### Config (read-only for agents)
- `config/insurance-plans.yaml` — insurance plan database
- `config/providers.yaml` — provider directory with availability and networks
- `config/triage-protocols.yaml` — ESI algorithm reference

## ESI Triage Routing

The `triage-score` phase issues one of five verdicts: esi-1, esi-2, esi-3, esi-4, esi-5.

Routing logic (defined in workflows.yaml):
- ESI 1 or ESI 2 → `provider-sign-off` (manual gate, then to `match-provider`)
- ESI 3, 4, or 5 → `match-provider` directly

The manual gate (`provider-sign-off`) represents a real clinical safety requirement:
urgent cases should not proceed to scheduling without a provider confirming the triage assessment.

## Writing JSON Outputs

When writing workspace JSON files, always include all fields defined in the output contract.
Downstream agents depend on specific fields:
- `triage-assessment.json` must include `esi_level` (integer) and `clinical_reasoning` (text)
- `insurance-verification.json` must include `plan_status`, `in_network`, `copay_amount`, `flags`
- `provider-match.json` must include `recommended_provider` (object with at minimum `id` and `name`)
- `appointment.json` must include `appointment_type`, `duration_minutes`, `urgency_window`,
  `prep_instructions` (object with `documents`, `dietary`, `medications`, `arrival` arrays)

## Clinical Accuracy Notes

This is a demo system. Clinical decisions must be validated by licensed practitioners.
The ESI triage algorithm, drug interactions, and treatment guidelines implemented here
are for demonstration purposes only and should not be used for actual patient care
without clinical review and validation.

## Running the Pipeline

```bash
# Start the AO daemon
ao daemon start

# Enqueue a run using the default sample intake form
ao queue enqueue \
  --title "patient-intake" \
  --description "Process sample patient intake form" \
  --workflow-ref patient-intake

# Monitor
ao daemon stream --pretty

# Quick triage only (no insurance/provider/scheduling)
ao workflow run quick-triage
```

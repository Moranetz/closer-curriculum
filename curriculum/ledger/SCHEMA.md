# Outcome Ledger — Schema v0.1

> Per-deal logging template that generalizes the `sales-instrument` architecture to any curriculum-grade student in Stages 6–9. Pre-registered hypothesis, deployed-technique tags, outcome at named horizons, named-failure-mode attribution on loss.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Phase B v0.1. Locked at Gate B.

---

## 0 · Why the ledger exists

A curriculum that produces operators who don't keep their own outcome data has no way to update its own quality. The ledger is what makes the operator their own `sales-instrument` post-Stage 6 — and what makes the curriculum falsifiable past Stage 9.

Three reasons the ledger is non-optional:

1. **The student needs it to retain L6 calibration.** Tetlock-grade calibration requires outcome-tracked predictions. The ledger is the substrate.
2. **The curriculum needs it for Phase-D outcome auditing.** Without it, we have no way to know whether students reach top-decile.
3. **The student's market-value benefits from it.** Per Marion's positioning thesis: an operator who can show 18 months of pre-registered predictions vs. observed outcomes has a credential other operators don't.

---

## 1 · Per-deal record schema

Every deal in the ledger is one record. File: `~/Developer/closer-curriculum/curriculum/ledger/deals/{deal_id}.yaml` for student-local; can also live in CRM-integrated form.

```yaml
deal_id: kebab-case (e.g., acme-corp-2026-q2)
opened_date: ISO date
substrate_choice: stage-6-product-choice (1-4 per stage-6 README)
buyer_persona_id: closest match from PERSONAS.md (or "novel" + brief tag)

# PRE-REGISTERED at open
pre_registered:
  forecast_close_probability: 0.05-granularity (e.g., 0.35)
  forecast_close_date: ISO date estimate
  forecast_deal_value: dollar amount
  forecast_cycle_days: integer
  expected_techniques_deployed: [taxonomy_ids from Atlas]
  expected_decision_criterion_primary: one short phrase
  expected_stakeholder_count: integer
  expected_objections: [list of canonical objections]
  hypothesis_under_test: one sentence (what's this deal informing — pattern from curriculum that we're testing)
  pre_registration_timestamp: ISO datetime

# PER-CALL LOG (append-only)
calls:
  - call_id: kebab
    date: ISO date
    duration_min: integer
    attendees: [names + roles]
    techniques_deployed: [taxonomy_ids]
    techniques_intentional: [subset of above — what the student MEANT to deploy]
    forecast_close_probability_updated: 0.05-granularity
    stage_transition: "discovery -> qualification" | etc
    notes: free-text ≤ 300 chars
    next_step_named: yes | no
    next_step_date: ISO date if yes

# OUTCOME (set at close-won / close-lost / disqualified)
outcome:
  status: won | lost | disqualified | open
  closed_date: ISO date
  closed_value: dollar amount
  observed_cycle_days: integer
  observed_techniques_that_worked: [taxonomy_ids]
  observed_techniques_that_backfired: [taxonomy_ids]
  observed_decision_criterion: one short phrase (compare to pre-registered)

# POSTMORTEM (required on close-lost and close-disqualified)
postmortem:
  named_failure_modes: [list from L1-L7 failure-modes files, e.g., "L3 F4 champion-without-power"]
  counterfactual: "what would have changed the outcome" (≤ 100 words)
  pattern_observed: "does this deal confirm, contradict, or refine a curriculum pattern" (one of three + name the pattern)
  lessons: 1-3 specific behavior changes for next deal

# CALIBRATION DATA (computed at outcome)
calibration:
  brier_score_close_probability: 0.0-1.0
  forecast_vs_outcome_value: % off
  forecast_vs_outcome_cycle: days off
```

## 2 · Append-only discipline

Critical methodology rule: **`pre_registered` block is locked at deal open and never edited**. Outcomes are logged separately. The temptation to "update the prediction now that we know more" is the single-largest threat to calibration data.

The `calls` block is append-only — each call gets its own entry; previous entries are not edited.

Edits to a deal's record are limited to:
- Adding new call entries (append).
- Setting `outcome` when status changes.
- Adding `postmortem` after close.
- Setting `calibration` block (auto-computed; not student-edited).

## 3 · Aggregation views

Three views the student runs against the ledger:

### View 3.1 — Calibration curve

For each 0.05-granularity probability bucket: predicted-vs-observed-close-rate. Plotted.

Per `tetlock-2015-superforecasting`: ideal is y=x line. Distance from y=x is calibration error.

```
Bucket | Count | Predicted | Observed | Error
0.10   |   12  |   0.10    |  0.083   | -0.017
0.20   |    8  |   0.20    |  0.250   | +0.050
0.30   |   15  |   0.30    |  0.267   | -0.033
…
```

### View 3.2 — Technique-outcome correlation

For each Atlas taxonomy_id deployed (across all deals): close-rate when deployed vs. when not.

CAUTION: this is observational data with strong selection effects. The student notes the effect, doesn't treat it as causal. Useful for surfacing patterns to test in Stage 6 pre-registrations, not for "X works" claims.

### View 3.3 — Failure-mode frequency

Across closed-lost deals: which L1–L7 failure modes appear most. The student's personal failure-mode profile.

Per Stage 8: this becomes input to the selection memo.

## 4 · Privacy

The ledger contains buyer names + commercial details. Default: local-only on student's machine. Phase D public-release does NOT include ledger contents from any student.

Optional aggregated form (for curriculum's own audit): the student can submit anonymized + aggregated calibration metrics (Brier scores, mode frequencies) without disclosing buyer identities. Pre-registered consent shape.

## 5 · `sales-instrument` parity

Marion's `sales-instrument` repo is the reference architecture. The schema here generalizes it:

| `sales-instrument` field | This ledger field | Notes |
|---|---|---|
| `log_outreach.py` row | `deal_id` + first `calls` entry | per-outreach |
| treatment arm | `pre_registered.expected_techniques_deployed` | A/B-style |
| pre-registered prediction | `pre_registered.forecast_close_probability` | locked at log time |
| observed outcome | `outcome.status` + `outcome.observed_*` | at close |

A student running both can keep one of them as primary (typically the ledger here) and let `sales-instrument` ingest the same data if pre-registering at outreach level.

## 6 · Failure paths

| Symptom | Likely cause | Remedy |
|---|---|---|
| `pre_registered` block edited post-open | discipline failure | hash-check at log time |
| `forecast_close_probability` always in 0.5±0.1 | hedging — F-mode in L6 | force ≥5 buckets used across recent 20 deals |
| `postmortem` missing | bypassed required field | tool enforcement; coordinator audit |
| `named_failure_modes` always external | L3 F11 (absence-of-counterfactual updating) | require L1-L7-named modes; reviewer audit |
| `lessons` generic ("close harder") | learning-loop broken | reviewer-driven specificity |

## 7 · Cross-references

- `~/Developer/sales-instrument/` — Marion's reference architecture.
- `~/Developer/closer-curriculum/curriculum/stage-6-live-exposure/README.md` — first stage that requires the ledger.
- `~/Developer/closer-curriculum/curriculum/stage-9-compounding/README.md` — ongoing ledger discipline as the post-curriculum compounding mechanism.
- `~/Developer/closer-curriculum/extracts/tetlock-2015-superforecasting.md` — calibration substrate.

---

## 8 · ledger-template.yaml

A clean template is at `ledger-template.yaml` (sibling file). Copy + edit per deal.

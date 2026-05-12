# Stage 7 — System

> **Weeks 29–36.** Pipeline mathematics, forecast discipline, CRM hygiene, deal disqualification velocity, weekly self-review. Where one-quarter-wonders are separated from sustained top-decile performers.

**Trains:** L6 (system) primitives.
**Prerequisites:** Stage 6 pass.
**Gate test:** §4.
**Gate retention test:** §5, 90 days post-pass.

---

## 1 · Stage outcome

By gate-pass, the student maintains:

- A 5-stage pipeline with weekly forecast accuracy ≥75% over 8 consecutive weeks.
- Demonstrated correct disqualification of ≥2 deals against revenue pressure.
- A weekly self-review cadence matching Roberge-template coaching-1:1 quality, even if no manager exists.
- Calibrated commit / upside / best-case forecast distinctions with documented evidence per deal.
- Activity-yield ratio (deals closed per first-conversation) tracked alongside volume.

## 2 · Mechanism trained

Per `~/Developer/closer-curriculum/research/layers/L6-system/mechanism.md`:

- **PIPELINE-COVERAGE-RATIO** — actual ratio at the student's deal size + cycle, not folk 3x.
- **FORECAST-CALIBRATION** — Brier-grade discipline, weekly.
- **DISQUALIFICATION-VELOCITY** — deals removed / deals added per week.
- **ACTIVITY-YIELD-RATIO** — outcome metric not activity metric.
- **COMMIT/UPSIDE/BEST-CASE-RIGOR** — each forecast bucket has named evidence criteria.
- **TERRITORY-MATH** — explicit modeling of territory or named-account quality.

## 3 · Drills

### Drill 7.1 — Velocity decomposition

**Week 29.**

- Take own pipeline from Stage 6. Decompose into Roberge velocity formula: (opps × deal size × win rate) / cycle.
- Identify the dominant bottleneck (volume / size / rate / cycle).
- Coordinator-review identifies whether the diagnosis matches the data.

### Drill 7.2 — Forecast-calibration weekly

**Weeks 29–36.**

- Every Friday: predict at 5% granularity for each commit / upside deal.
- Compare to outcome at end of subsequent week / month / quarter.
- 8-week calibration curve: predicted-vs-observed plot.

**Pass condition for gate:** mean abs calibration error ≤0.10 across 8 weeks of forecasts.

### Drill 7.3 — Disqualification-velocity tracking

**Weeks 29–36.**

- Each week: log deals added and deals removed (disqualified or lost).
- DV = removed / added.
- Target: 0.3 ≤ DV ≤ 0.7 (healthy turnover). Below = no disqualification. Above = no pipeline build.

### Drill 7.4 — Coaching-1:1 simulation

**Weeks 30–34, 4 sessions.**

- Student plays manager-self in 1:1 with their own previous-week pipeline.
- Output: written diagnosis of one struggling deal + named intervention.
- Quality-reviewed: was the diagnosis specific (vs. generic)? was the intervention fit?

**Pass:** ≥3/4 sessions with specific diagnosis + fit intervention.

### Drill 7.5 — Comp-plan literacy

**Week 35.**

- Given student's current comp plan (real or simulated), model expected value across realistic attainment distributions.
- Sensitivity test: which inputs (deal count / deal size / cycle / attainment band) move output most.
- Per L7 F10: this is the upstream Layer-6 skill backstopping Layer-7 selection.

**Pass:** modeled EV within 10% of historical actual; correct sensitivity ordering.

### Drill 7.6 — Pre-mortem on next quarter

**Week 36.**

- Before next quarter: write a pre-mortem assuming Q-end attainment is 50% of plan. What killed it?
- Names: substrate / self-model / other-model / technique / sequence / system / selection. Multiple modes allowed.
- Coordinator review for honesty + L1–L7 distribution.

## 4 · Gate test

**Conducted end of Week 36.**

**Component A — 8-week forecast calibration.** Mean abs error ≤0.10. Pass-only-with-data; coordinator audits the weekly forecast log.

**Component B — Disqualification under pressure.** ≥2 deals correctly disqualified during Stage 7 despite revenue pressure. Pass = audit of disqualified-deal rationale shows they were bad-fit, not "I gave up."

**Component C — Velocity decomposition.** Correctly diagnoses the dominant bottleneck in own pipeline; intervention test (4 weeks attempted) shows movement in the named variable.

**Component D — Coaching-1:1 simulation.** ≥3/4 sessions with specific diagnosis + fit intervention.

**Component E — Pre-mortem.** Names ≥3 of 7 layers in plausible failure scenarios. Coordinator audits for the "blame-everything-external" failure-mode (L3 F11).

## 5 · Retention test (90 days post-pass)

A 4-week calibration check. Drift in mean abs error >0.05 → return to Drill 7.2 with stricter granularity.

## 6 · Failure paths

| Symptom | Likely cause | Remedy |
|---|---|---|
| Calibration error ≥0.20 | hopium forecasting | force 5% granularity, ban verbal probability |
| DV <0.3 | no disqualification | review-pressure on each held deal |
| DV >0.7 | over-disqualification or pipeline collapse | check ICP fit; reset territory mental model |
| Diagnosis generic ("not enough activity") | L6 F-mode — sales-velocity-without-quality | rerun Drill 7.1 with specifics |
| Comp-plan model >15% off historical | L7 F10 incoming; warning | full comp-plan re-modeling |
| Pre-mortem blames only externals | L3 F11 fully fired | extend Drill 7.6 with required internal-cause names |

## 7 · Cross-references

- `~/Developer/closer-curriculum/research/layers/L6-system/`.
- `~/Developer/closer-curriculum/extracts/roberge-2015.md` (velocity formula).
- `~/Developer/closer-curriculum/extracts/tetlock-2015-superforecasting.md` (calibration).
- `~/Developer/closer-curriculum/extracts/mcmahon-meddicc-2020.md` (qualification → forecast bridge).
- `~/Developer/closer-curriculum/curriculum/ledger/SCHEMA.md`.
- `~/Developer/closer-curriculum/curriculum/rubrics/stage-7-system-rubric.md`.

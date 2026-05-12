# Stage 6 — Live exposure, low-stakes

> **Weeks 21–28.** Real outbound on a low-stakes product. Minimum 200 first-conversations, logged in a `sales-instrument`-style pipeline with pre-registered hypotheses. The simulator is over; real money, real rejection, real forecast.

**Trains:** L5 + L6 primitives, integration of Stages 0–5.
**Prerequisites:** Stage 5 pass.
**Gate test:** §4.
**Gate retention test:** §5, 60 days post-pass (longer for live data).

---

## 1 · Stage outcome

By gate-pass, the student has:

- ≥1 closed deal (real revenue or charity-fundraising equivalent).
- ≥15% first-conversation → second-conversation conversion across ≥200 first-conversations.
- ≥70% forecast accuracy on 5 named opportunities at the 30-day mark.
- A pre-registered hypothesis log (per `sales-instrument`) with claimed-vs-observed outcomes.
- Honest loss-postmortems on every closed-lost deal with named L1–L5 attribution.

## 2 · Mechanism trained

Per `~/Developer/closer-curriculum/research/layers/L5-sequence/mechanism.md` and `~/Developer/closer-curriculum/research/layers/L6-system/mechanism.md`:

- **CADENCE under live conditions** — the simulator's clean turn-taking is over.
- **PIPELINE-COVERAGE-RATIO** — first-time real measurement; folk 3x rule explicitly tested.
- **FORECAST-CALIBRATION** — per `tetlock-2015-superforecasting`: pre-registered probability per deal at 5% granularity.
- **DISQUALIFICATION-VELOCITY** — real-money pressure to push bad deals tested directly.

## 3 · Product selection options

The curriculum supports four substrate options; student picks based on Stage 8 selection-memo pre-work:

1. **Own product.** If the student is building an indie product. Highest learning curve; highest stakes.
2. **Partner indie product.** Acting as fractional AE for another indie founder. Real revenue, real comp-share.
3. **Contract SDR / inside-sales work.** Existing company; structured comp; less identity pressure.
4. **Charity fundraising.** No revenue stake; lower ethical friction; still real-rejection.

Selection is logged; the choice shapes which patterns hold in deployment.

## 4 · Activities

### Activity 6.1 — Pre-registration

**Week 21.**

- Student writes pre-registered hypotheses against the chosen substrate: expected reply rate per channel, expected first-conv-to-second rate, expected close rate, expected cycle time.
- Predictions are in `sales-instrument`-format YAML.
- Locked at end of Week 21. Deviations logged.

### Activity 6.2 — Outbound execution

**Weeks 22–27, ~25–30 first-conversations per week.**

- Real outbound (cold email, cold call, LinkedIn DM, in-person, channel-appropriate to substrate).
- Per first-conversation: forecast at 5% granularity, deployed-technique tags, outcome at 7d / 30d.
- Daily HRV + sleep tracking continues (substrate-carry from Stage 0).

### Activity 6.3 — Weekly review

**Every Friday, Weeks 22–28.**

- Pipeline math: opp count × deal size × win rate / cycle.
- Forecast accuracy this week vs. last week (calibration curve).
- 1 deal disqualified per week if pipeline coverage demands.
- 1 honest loss-postmortem per closed-lost.

### Activity 6.4 — Monthly coordinator check-in

**End of Weeks 24, 28.**

- Pre-registered hypotheses vs. observed.
- Forecast-calibration curve.
- Substrate state (HRV trend, voice trend, rejection-recovery).
- Failure-mode inventory: which L1–L5 modes are firing in live data.

## 5 · Gate test

**Conducted end of Week 28.**

**Component A — Volume.** ≥200 first-conversations logged with full metadata.

**Component B — Conversion.** ≥15% first-conv → second-conv across the cohort.

**Component C — Close.** ≥1 closed deal in the period.

**Component D — Forecast accuracy.** On 5 named opportunities at the 30-day mark, predicted-vs-observed Brier score ≤0.20.

**Component E — Honest loss-postmortems.** Every closed-lost deal in the period has a written postmortem with named L1–L5 attribution AND a counterfactual ("what would have changed the outcome").

**Component F — Pre-registration honesty.** Pre-registered hypotheses from Activity 6.1 are compared to outcomes WITHOUT post-hoc revision. Big gaps are studied, not hidden.

## 6 · Retention test (60 days post-pass)

A continued 8-week pipeline at maintained or improved metrics. Drift → return to Activity 6.3 cadence.

## 7 · Failure paths

| Symptom | Likely cause | Remedy |
|---|---|---|
| Volume met, conversion <10% | L3 / L5 substrate weakness in elicitation | return to Stage 2/5 drills with live data as drill substrate |
| Volume met, conversion strong, zero closed | L5 sequence / L4 stack contamination | post-mortem 5 lost deals; identify common failure mode |
| Forecast accuracy <50% (worse than random on binary) | L6 calibration absent; F11 (over-confidence) | force 5% granularity; review each prediction |
| Postmortems blame buyer / product / market | F11 in L3 (absence-of-counterfactual updating) | require named L1–L5 attribution + counterfactual |
| Substrate degrades (HRV drops, voice fatigues) | L1 carry broken under live conditions | return to Stage 0 drills; extend Stage 6 by 4 weeks |
| Pre-registration "fits" exactly | post-hoc revision contamination | reset; coordinator-led re-registration with timestamps |

## 8 · Cross-references

- `~/Developer/closer-curriculum/research/layers/L5-sequence/` + `L6-system/`.
- `~/Developer/sales-instrument/` — outcome-ledger reference architecture.
- `~/Developer/closer-curriculum/curriculum/ledger/SCHEMA.md` — generalized schema.
- `~/Developer/closer-curriculum/extracts/tetlock-2015-superforecasting.md` — calibration discipline.
- `~/Developer/closer-curriculum/curriculum/rubrics/stage-6-live-exposure-rubric.md`.

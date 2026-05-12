# L6 — System: Mechanism Decomposition

> What Layer 6 actually is, in named primitives. The Layer-6 question is: *given that the rep can execute moves (L4) and sequence them across a deal (L5), what determines whether they sustain top-decile output across many deals and many quarters?* The answer is a small set of operational disciplines that have almost nothing to do with technique and almost everything to do with mathematics, honesty, and time-allocation.

**Owner:** Marion Moranetz · **Layer:** L6-System · **Drafted:** 2026-05-12 · **Status:** v0.1 — pre-extraction.

---

## 0 · Hard premise

Most public sales coaching is L4-only. Books on closing techniques, podcasts on objection handling, courses on "the 5 questions every rep must ask" — all L4. L4 is necessary and insufficient.

The structural reason hero quarters exist and structural reason they collapse: a rep can ride an L4-strong / L6-weak profile for one quarter (the deals already in pipeline close), or even two (the deals luckily seeded in earlier quarters close), before the pipeline-math arrears come due. The collapse is mechanically inevitable when L6 is absent. The collapse is mechanically preventable when L6 is present.

The L6 / L4 ratio is approximately the difference between a $X year and a $2X year for an operator already past the L4 competence threshold. This is the layer that most experienced reps know is real and most curricula systematically under-teach because it does not sell as well as technique.

---

## 1 · The named primitives

L6 decomposes into six primitives. Each has a definition, a measurement, a competence threshold, and a literature anchor. The primitives interact; weakness in any one bottlenecks the others.

### 1.1 PIPELINE-COVERAGE-RATIO

**Definition.** The ratio of dollar-weighted pipeline at stage *N* to remaining quota for the relevant forecast period. Standard practitioner targets: 3x for mature SaaS AEs, 4–5x for early-stage / post-2023-macro, segment-dependent. The ratio is computed per stage, not aggregate, because conversion rates differ sharply by stage.

**Measurement.** Weekly snapshot: pipeline-dollars / remaining-quota, by stage, by close-quarter. Compare to rep's own trailing-4-quarter close rate per stage, not the team default.

**Competence threshold.** Rep can state, without checking CRM, their pipeline coverage ratio for the current quarter and the next quarter, by stage, within ±15% of system-of-record value. Top performers update this mental model weekly; median performers update it when the manager asks.

**Literature anchors.** `saastr-lemkin-pipeline` (coverage-ratio rules of thumb); `pavilion-2024-state-of-sales` (segment-dependent coverage benchmarks); `roberge-2015` Ch. 9 on lead-yield arithmetic.

**Failure mode if weak.** The rep can produce a coverage number on demand but the number is uncalibrated against their own historical close rate. They believe 3x coverage means safe; their personal conversion is 22%, not 33%, and 3x is half a quota short.

---

### 1.2 FORECAST-CALIBRATION

**Definition.** The agreement between the rep's stated probability that a deal will close in a given period and the empirical close rate of deals to which the rep has assigned that probability. A 70%-confident deal should close 70% of the time. Forecast accuracy is the aggregate; calibration is the per-bucket honesty that produces accuracy.

**Measurement.** Brier score across the rep's pipeline over a rolling 8-week window. Standard sales-ops decomposition into commit / upside / best-case maps to discrete probability bands (commit ≈90%, upside ≈70%, best-case ≈40–50%); the rep's actual close rate in each bucket is the calibration check.

**Competence threshold.** ≥75% forecast accuracy over an 8-week window — per `MASTERY_CURRICULUM_PLAN.md` §4 Stage-7 gate. Equivalent to a Brier score below ~0.18 on the three-bucket discrete forecast. Top-decile sales-ops literature (forrester-2022-forecast-accuracy) reports median rep forecast accuracy at 45–55%; the 75% threshold is intentionally ambitious.

**Literature anchors.** This primitive is the **direct transfer** from the Good Judgment Project. Specifically:
- `tetlock-gardner-2015` — the ten superforecaster commandments (granularity, frequent updating, balance under/over-confidence, distinguish degrees of doubt).
- `mellers-2014-gjp` — the Brier-score decomposition methodology and the trainable-skill finding.
- `mellers-2015-identifying` — the ~10pt Brier improvement after one hour of calibration training.

The mapping is literal. Sales forecasting is a probabilistic forecasting problem against a binary outcome (closes / doesn't) at a fixed time horizon. The probabilistic-forecasting literature applies without modification; the field's failure to import it is a Layer-6 gap, not a transfer-validity problem.

**Failure mode if weak.** "Hopium forecasting" — every commit deal is at 90% in the rep's head, but the closure rate is 60%. The rep is structurally underestimating loss probability, the manager builds the forecast on the rep's numbers, and the quarter-end miss is mechanically baked in by week 6.

---

### 1.3 DISQUALIFICATION-VELOCITY

**Definition.** The speed and consistency with which a rep moves a deal out of the active pipeline when the deal fails qualification criteria. The negative-space discipline. The competence is not in adding deals; it is in subtracting deals that will not close.

**Measurement.** Time from qualification-fail signal (no economic buyer identified, no compelling event, no decision criteria, no paper process) to CRM stage demotion or close-lost. Operationalized as days from signal to action.

**Competence threshold.** Median signal-to-disqualification latency under 7 days; the rep can name two deals disqualified against revenue pressure in the current quarter (per `MASTERY_CURRICULUM_PLAN.md` Stage 7 gate). The disqualification must be against revenue pressure — disqualifying a free-lead is not the test; disqualifying a $200K deal that is genuinely a no-decision deal is.

**Literature anchors.** `keenan-2018-gap-selling` (no-decision-as-real-competitor framing); MEDDPICC canon (`meddpicc-canon`); `weinberg-2015-new-sales` (the territory-plan removal discipline).

**Failure mode if weak.** "No-disqualification" — the pipeline is fat with deals that will not close. Time spent on those deals is time not spent on deals that will. The activity number looks right, the yield does not.

---

### 1.4 ACTIVITY-YIELD-RATIO

**Definition.** The ratio of revenue produced to activity expended, decomposed by activity type. The honest measure of whether the rep is converting motion into money. Distinct from activity volume — high volume with low yield is a Layer-6 collapse signature.

**Measurement.** Revenue per outbound touch; revenue per discovery call; revenue per demo; revenue per hour worked. Tracked over a rolling 13-week window to absorb deal-cycle noise.

**Competence threshold.** Rep's ratio improves quarter-over-quarter, OR is in the top quartile of their team's distribution. Improvement matters more than absolute level because the absolute level is heavily comp-plan- and product-confounded.

**Literature anchors.** `bridge-group-sdr-2024` and `bridge-group-ae-2023` (industry yield benchmarks); `roberge-2015` Ch. 7 on activity-to-pipeline measurement architecture; `salesloft-state-of-revenue-2023` (cadence-to-conversion telemetry).

**Failure mode if weak.** "Activity-as-progress" — the rep grinds hours, hits the dialer numbers, fills the calendar. The yield does not move because the activities are not selected against deal-stage need. This is the most common L6 weakness in early-career reps who came from L4-only training.

---

### 1.5 COMMIT-UPSIDE-BEST-CASE-RIGOR

**Definition.** The discipline of categorizing every forecastable deal into commit (will close, name your job on it), upside (likely close, ~70% confidence), or best-case (real but not yet probable, ~40%) — and defending each placement against named MEDDPICC-style evidence. The bucket assignment is the forecast; the evidence behind the assignment is the rigor.

**Measurement.** For every forecast bucket, ratio of (deals with all required evidence fields populated) to (total deals in bucket). Plus the calibration check from §1.2 above.

**Competence threshold.** 100% of commit deals carry named economic buyer, named decision criteria, identified paper process, and a written next step within 7 days. Upside deals carry ≥3 of the 4. Best-case deals carry ≥2 of the 4. Below these thresholds, the bucket placement is unbacked.

**Literature anchors.** `meddpicc-canon` (the qualification fields themselves); `tetlock-2005-egf` (hedgehog-vs-fox: experts who hold probabilistic views over precise categorical views outperform). The MEDDPICC framework is essentially a structured-judgment protocol of the kind GJP found improves calibration.

**Failure mode if weak.** "Sandbagging" or its mirror "hopium." Sandbagging: the rep parks closeable deals in best-case to game the comp plan or manage manager expectations. Hopium: the rep promotes deals to commit on the basis of one good conversation. Both are calibration failures; both surface as Brier-score blowups in §1.2.

---

### 1.6 TERRITORY-MATH

**Definition.** The arithmetic of whether the assigned book of business can mathematically produce quota. Number of accounts × probability of any one converting × ACV ≥ quota target ÷ rep's projected close rate. Sounds trivial; routinely ignored.

**Measurement.** Annual: account-count × penetration × ACV vs. quota. Quarterly: account-prioritization tier (A / B / C / D) × time-allocation hours × historical conversion rate per tier.

**Competence threshold.** Rep can answer, in under 30 seconds: "If you closed every A-tier account at the historical A-tier rate, would you hit quota?" Answer should be yes by ≥1.5x, or the territory math fails before any execution.

**Literature anchors.** `roberge-2015` Ch. 10 (territory math at HubSpot); `weinberg-2015-new-sales` (the strategic-account-plan template); `gartner-2023-b2b-buying` (6.8-stakeholder finding reshapes per-account effort estimates).

**Failure mode if weak.** Rep grinds a territory that mathematically cannot make quota. No technique compensates. The L7 selection critique (wrong territory) is upstream of this primitive; territory-math is the rep-side recognition that the upstream selection has failed.

---

## 2 · How the primitives interact

L6 is not six independent primitives. They are coupled:

- **PIPELINE-COVERAGE-RATIO × ACTIVITY-YIELD-RATIO** — coverage targets are only meaningful relative to the rep's own historical yield. A rep with low yield needs higher coverage; a rep with high yield can run leaner. The published 3x / 4x rules are field averages and miscalibrated for individual reps.
- **FORECAST-CALIBRATION × COMMIT-UPSIDE-BEST-CASE-RIGOR** — the calibration check (§1.2) audits the rigor (§1.5). Without §1.5, the rep has no defensible bucket placement to calibrate against; without §1.2, the rep has rigor without feedback.
- **DISQUALIFICATION-VELOCITY × ACTIVITY-YIELD-RATIO** — disqualifying dead deals raises yield mechanically because the denominator drops faster than the numerator. The yield improvement from clean disqualification is typically larger than the yield improvement from adding activity.
- **TERRITORY-MATH × everything else** — if territory math fails, the other five primitives are mitigation, not solution. The rep is grinding a structural loss. Layer 7 (selection) is the only real fix; L6 contains the recognition.

---

## 3 · Competence threshold at the layer level

A rep is L6-competent when all six of the following hold simultaneously for two consecutive quarters:

1. PIPELINE-COVERAGE-RATIO — known to ±15% without CRM check, by stage, for current + next quarter.
2. FORECAST-CALIBRATION — ≥75% forecast accuracy over an 8-week window; Brier score ≤0.18 on the three-bucket forecast.
3. DISQUALIFICATION-VELOCITY — median signal-to-action <7 days; ≥2 against-pressure disqualifications named in the quarter.
4. ACTIVITY-YIELD-RATIO — improving QoQ OR in top quartile of team distribution.
5. COMMIT-UPSIDE-BEST-CASE-RIGOR — 100% / ≥75% / ≥50% MEDDPICC field completion across the three buckets.
6. TERRITORY-MATH — can answer the quota-math question in 30 seconds with named numbers.

The "two consecutive quarters" requirement is the structural defense against the hero-quarter failure mode. Any one quarter can be lucky; two cannot.

---

## 4 · Why the forecasting-science transfer is the highest-leverage finding in L6

The sales-pedagogy literature treats forecast accuracy as a behavioral problem to be solved with discipline ("don't sandbag"). The forecasting science treats it as a measurable cognitive skill that improves ~10pt in Brier-score terms after one hour of structured calibration training (`mellers-2015-identifying`). The transfer is the most direct cross-domain mechanism import in the entire curriculum.

The curriculum implication is concrete: Stage 7 should include a calibration-training module modeled on the GJP training protocol — probability practice on non-sales binary forecasts (sports, weather, geopolitical events), Brier-score self-tracking, exposure to the ten commandments — *before* the rep's own pipeline forecast becomes the training substrate. The sequence matters; calibrating on the rep's own pipeline first conflates the calibration skill with the rep's emotional stake in the outcome.

---

## 5 · What the literature is missing

Open questions that no source in the bibliography fully addresses, parked here for `gaps.md`:

1. **What is the half-life of L6 competence?** Does a rep who was calibrated in 2022 stay calibrated in 2026 if the market shifts? The forecasting-science literature suggests calibration training is durable; the sales-ops literature implicitly assumes it has to be re-built each year.
2. **Does L6 competence transfer across products / segments?** A rep with a Brier score of 0.15 selling SaaS to mid-market — what is their Brier score selling SaaS to enterprise? The answer matters for Layer 7 selection.
3. **What is the comp-plan distortion on calibration?** Comp plans that pay accelerators above quota incentivize sandbagging (under-forecast to over-deliver). Calibration is therefore partly a comp-plan-design problem, not a rep-skill problem. The curriculum has to teach the rep to spot this and price it in.

---

## 6 · Cross-reference

- `bibliography.md` — sources cited above.
- `failure-modes.md` — the named failure modes when each primitive is weak.
- `MASTERY_CURRICULUM_PLAN.md` §4 Stage 7 — gate criteria operationalized.
- `closing-evidence-atlas/taxonomy/techniques.md` — L4 techniques that this layer governs the deployment of, not the execution of.

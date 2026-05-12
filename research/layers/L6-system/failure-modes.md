# L6 — System: Failure Modes

> The named ways Layer 6 fails. Each mode includes: behavioral signature, structural cause, downstream effect, diagnostic test, primary literature anchor. Failure modes are tagged with the primitives from `mechanism.md` they index against.

**Owner:** Marion Moranetz · **Layer:** L6-System · **Drafted:** 2026-05-12 · **Status:** v0.1 — pre-extraction.

---

## Why this catalog exists

A rep with no L6 failures is operating cleanly. Almost no rep has zero L6 failures. The catalog below is the diagnostic instrument — the rep, the manager, or the curriculum's calibration harness reads down the list and names which modes are firing. The naming is the first intervention.

The thirteen modes are ordered roughly by frequency in field observation (Pavilion / Bridge Group reports + practitioner literature), not by severity. The high-severity modes (#1, #2, #5, #11) can sink a quarter even when the others are clean.

---

## 1. Hopium forecasting

**Indexes:** FORECAST-CALIBRATION × COMMIT-UPSIDE-BEST-CASE-RIGOR.

**Signature.** Every commit deal is at 90% in the rep's head; every upside is "going to commit next week." The forecast is the rep's wish, not their probability. Brier score blows up at quarter end.

**Structural cause.** Reps without explicit probabilistic-judgment training conflate *I want this to close* with *this is likely to close*. The forecasting-science literature (`mellers-2014-gjp`, `tetlock-gardner-2015`) identifies this as the most common failure of untrained forecasters across all domains, not a sales-specific defect.

**Downstream effect.** Manager's forecast inherits the rep's optimism, the team's forecast inherits the managers', the company misses the quarter, the rep is "surprised."

**Diagnostic test.** Run the rep's last 8 weeks of commit deals against actual close rate. If commit-bucket close rate is below 80%, hopium is present. If below 65%, hopium is dominant.

**Anchor.** `mellers-2014-gjp`; `tetlock-gardner-2015` Ch. 6.

---

## 2. Sandbagging

**Indexes:** FORECAST-CALIBRATION × COMMIT-UPSIDE-BEST-CASE-RIGOR.

**Signature.** The mirror of hopium. Deals that should be commit are parked in upside; deals that should be upside are parked in best-case. Quarter-end always "surprises to the upside."

**Structural cause.** Comp plan with accelerators above quota and/or manager culture that punishes commit misses harder than commit-overdelivery. The rep is rationally optimizing the asymmetric reward. The behavior is a comp-plan artifact, not a calibration failure per se.

**Downstream effect.** Forecasting becomes structurally noisy in the other direction; the rep loses the manager's trust on commit calls when the pattern is identified; the team can't plan capacity.

**Diagnostic test.** Look at the upside-to-commit migration rate in the last two weeks of quarter. If a high share of upside deals close in the final fortnight, sandbagging is the dominant mode. Tag: `confounded-by-comp-plan`.

**Anchor.** `tetlock-gardner-2015` Ch. 2 (incentive distortion in forecasting). Sales-literature treatment in `roberge-2015` Ch. 8.

---

## 3. No disqualification

**Indexes:** DISQUALIFICATION-VELOCITY.

**Signature.** Pipeline grows monotonically; close-lost is rare; "still working it" deals from two quarters ago still sit at stage 3.

**Structural cause.** Rep equates pipeline volume with progress; manager-1:1 rewards pipeline volume; CRM hygiene rules don't force stage demotion on time-in-stage. Reinforced by L4-only training that teaches how to open deals but not how to close them out as losses.

**Downstream effect.** Forecast becomes uncalibratable because the denominator (open pipeline) is full of zombies. Time-allocation goes to nominal motion on dead deals. Activity-yield collapses without an obvious cause.

**Diagnostic test.** Time-in-stage histogram. If >25% of pipeline is past 1.5x median cycle time without stage movement, no-disqualification is firing.

**Anchor.** `keenan-2018-gap-selling`; MEDDPICC's "no-decision is the real competitor" framing.

---

## 4. Activity-as-progress

**Indexes:** ACTIVITY-YIELD-RATIO.

**Signature.** Dialer numbers are hit, email volume is hit, calendar is full. Pipeline doesn't move. Revenue doesn't move. Rep is exhausted.

**Structural cause.** Hire / train pipeline that selected the rep on grit and rewarded activity over yield in onboarding; reinforced by team leaderboards that rank activity volume rather than yield. The behavior is rational for the rep; the metric is the cause.

**Downstream effect.** Burnout at month 9–14 (the standard L1 substrate-failure window). Rep concludes "sales is just hard" rather than "the activity mix is wrong."

**Diagnostic test.** Revenue-per-discovery-call ratio, rolling 13 weeks. Compare to team median. Bottom-quartile yield with top-quartile activity is the diagnostic signature.

**Anchor.** `bridge-group-sdr-2024`; `roberge-2015` Ch. 7.

---

## 5. Single-source pipeline coverage

**Indexes:** PIPELINE-COVERAGE-RATIO × TERRITORY-MATH.

**Signature.** Coverage ratio looks healthy at 4x; 70% of the dollars come from one account or one source (one inbound channel, one partner, one event).

**Structural cause.** Hero quarter created an over-indexed deal; rep is selling-after-the-fact by routing all follow-on motion through the same source; coverage-ratio metric is concentration-blind.

**Downstream effect.** When the source dries up — and it always does — pipeline collapses with no replacement. This is the canonical hero-quarter-then-collapse pattern. Mechanically inevitable.

**Diagnostic test.** Compute pipeline concentration (HHI or top-account % of total dollars). If top account >40% of pipeline or top channel >60%, single-source is firing regardless of headline coverage.

**Anchor.** `roberge-2015` Ch. 9 (lead-source diversification); `saastr-lemkin-pipeline` (channel concentration risk).

---

## 6. Forecast as report, not artifact

**Indexes:** FORECAST-CALIBRATION × COMMIT-UPSIDE-BEST-CASE-RIGOR.

**Signature.** The rep updates the forecast once per week in a CRM field; doesn't refer to it between updates; doesn't re-update when new information arrives mid-week.

**Structural cause.** Forecasting is treated as compliance, not cognition. The rep doesn't experience the forecast as a live probability that should move with each conversation; they experience it as a Monday-morning reporting task.

**Downstream effect.** Forecast quality is structurally capped — even an honest rep cannot calibrate well on a once-weekly artifact. The forecasting-science literature's "frequent updating" commandment (`tetlock-gardner-2015` Ch. 7) is the direct fix.

**Diagnostic test.** Audit forecast-update frequency in CRM logs. <2 updates per opportunity per week is diagnostic.

**Anchor.** `tetlock-gardner-2015` Ch. 7 (the updating commandment); `mellers-2014-gjp`.

---

## 7. Overweighting first information

**Indexes:** FORECAST-CALIBRATION.

**Signature.** Rep formed an early read on the deal ("they're hot") and discounts subsequent disconfirming evidence. Deal stays high-confidence past the point the evidence warrants.

**Structural cause.** Classic anchoring + confirmation-bias combination; well-documented in forecasting science. Sales literature names it as "happy ears" without offering the cognitive-bias literature behind it.

**Downstream effect.** Sister failure to hopium (#1), but with a different causal pathway: the rep isn't being optimistic, they're being insufficiently updated. Same Brier-score blowup, harder for the manager to diagnose without auditing the per-update history.

**Diagnostic test.** Compare initial-stage probability to final-stage probability on closed-lost deals. If the probability barely moved, anchoring is the mode.

**Anchor.** `tetlock-2005-egf`; `mellers-2014-gjp`.

---

## 8. Territory acceptance

**Indexes:** TERRITORY-MATH.

**Signature.** Rep does the assigned work on the assigned territory without ever computing whether the territory can mathematically produce quota.

**Structural cause.** Rep treats territory as a given (handed by RevOps) rather than as a hypothesis to be tested. Often paired with L7 weakness — the rep doesn't have the negotiating posture or the data to push back on territory assignment.

**Downstream effect.** Year of grinding a territory that closes 60% of quota at best. Outcome misread as L4 weakness; rep buys more technique training; the math doesn't change.

**Diagnostic test.** Run the territory-math computation in §1.6 of `mechanism.md`. If the answer is no, the failure mode is firing regardless of the rep's effort level.

**Anchor.** `roberge-2015` Ch. 10; `weinberg-2015-new-sales`.

---

## 9. CRM rot

**Indexes:** PIPELINE-COVERAGE-RATIO × COMMIT-UPSIDE-BEST-CASE-RIGOR.

**Signature.** CRM data is incomplete, stale, or wrong. The forecast, the coverage ratio, and the activity reports all derive from data the rep no longer trusts. Rep runs the deals in their head and treats CRM as a tax.

**Structural cause.** CRM was set up for management reporting, not rep workflow; data-entry overhead exceeds perceived rep benefit; rep retaliates by deferring updates. RevOps and rep are not in coalition.

**Downstream effect.** Every other L6 primitive degrades because the data substrate is unreliable. Calibration on rotten data is calibration on noise. The first L6 intervention often has to be CRM-hygiene before any of the cognitive interventions land.

**Diagnostic test.** Sample 10 opportunities. Compare CRM record to what the rep says about each deal in conversation. Disagreement rate >30% is rot.

**Anchor.** `roberge-2015` Ch. 8 (CRM as the management substrate); practitioner-canonical across `blount-2015-fanatical`, `weinberg-2015-new-sales`.

---

## 10. Confusing forecast accuracy with forecast precision

**Indexes:** FORECAST-CALIBRATION × COMMIT-UPSIDE-BEST-CASE-RIGOR.

**Signature.** Rep reports forecasts to two decimal places ("73%"); the precision is theatre. Brier scores are mediocre.

**Structural cause.** False-precision artifact; the rep mistakes the rigor of the bucketing for the calibration of the probability. The forecasting-science literature is explicit that *granularity* is a real skill but *false precision* is the failure mode at the other end.

**Downstream effect.** Manager learns to discount the rep's forecasts as theatre; the rep's commit-call carries less weight than it should because the manager can't distinguish the rep's real 90% from their performative 73%.

**Diagnostic test.** Compare distribution of rep's stated probabilities to a uniform 0–100 distribution. Excessive concentration on non-round numbers (73%, 67%) without corresponding Brier-score improvement is false precision.

**Anchor.** `tetlock-gardner-2015` Ch. 6 (granularity vs. false precision).

---

## 11. Hero-quarter dependency

**Indexes:** PIPELINE-COVERAGE-RATIO × ACTIVITY-YIELD-RATIO × DISQUALIFICATION-VELOCITY.

**Signature.** Rep's annual attainment is bimodal — Q1 was 170%, Q2 was 45%. The team narrative is "they're a closer, just inconsistent."

**Structural cause.** The composite of #5 (single-source) + #3 (no disqualification) + activity-as-progress (#4). The rep stocked the pipeline once (hero quarter), didn't replenish (no L6 hygiene), and the next quarter is the math arrears coming due.

**Downstream effect.** The career-level failure pattern. The rep gets promoted on the hero quarter, then is fired or quietly managed out 18 months later. The Bridge Group / RepVue attainment distributions are dominated by this pattern — the median is depressed by hero-then-collapse profiles, not by uniformly weak reps.

**Diagnostic test.** Standard deviation of quarterly attainment over 6+ quarters. If σ > 30% of mean, hero-quarter dependency is the pattern, regardless of the headline mean.

**Anchor.** `repvue-2024-attainment`; `bridge-group-ae-2023`; `roberge-2015` Ch. 11.

---

## 12. Comp-plan blindness

**Indexes:** COMMIT-UPSIDE-BEST-CASE-RIGOR × TERRITORY-MATH.

**Signature.** Rep behaves identically across comp plans that should produce different behaviors. Doesn't price in accelerators, kickers, cliff thresholds, gate provisions. Sells "the deal" rather than "the deal at this comp event."

**Structural cause.** Rep was trained on L4 / L5 mechanics with no L7 / comp-plan literacy; treats compensation as something HR runs rather than as a strategic variable.

**Downstream effect.** Leaves money on the table even when deals close. Misses the threshold deals that would have unlocked accelerators. Career-income lower than skill-level would predict.

**Diagnostic test.** Ask the rep: what's the marginal dollar of quota-1% worth in commission this period? If they can't answer in 30 seconds, the mode is firing.

**Anchor.** `repvue-2024-attainment`; L7 (selection) cross-reference.

---

## 13. Forecast theater

**Indexes:** FORECAST-CALIBRATION × COMMIT-UPSIDE-BEST-CASE-RIGOR.

**Signature.** Rep delivers a polished forecast in the weekly meeting that the rep does not, in private, believe. The forecast is what the rep thinks the manager wants to hear.

**Structural cause.** Manager-culture failure (manager punishes pessimism) compounding rep self-protection. The rep's actual probabilistic belief and their reported forecast diverge. Forecast accuracy is then capped at the rep's private calibration, regardless of how clean their public process looks.

**Downstream effect.** The team's aggregate forecast is fiction; nobody surfaces it until quarter end; the manager is structurally surprised by misses they could have priced in if the reps had been telling the truth.

**Diagnostic test.** Compare rep's stated forecast in a manager 1:1 to their stated forecast in a peer conversation (1:1-rep-to-rep, or anonymous internal poll). Divergence > 15% is theater.

**Anchor.** Inherited from organizational-behavior literature on candor / psychological safety. Sales-literature treatment thin; gap noted in `gaps.md`.

---

## Severity ranking (forced choice)

If the rep can fix exactly one of the thirteen modes in a quarter, the highest-leverage fix is **#1 (hopium forecasting)** or **#11 (hero-quarter dependency)**, depending on the rep's trajectory:

- If attainment is high but σ is high → fix #11 first.
- If attainment is consistently below quota → fix #1 first (the forecast is the artifact, the calibration is the underlying skill).
- If attainment data is too thin to read → fix #9 (CRM rot) first, because every other diagnostic requires data integrity.

The other ten modes are real but second-order to these three.

---

## What this catalog is not

- **Not a Layer-7 catalog.** Selection-effect failures (wrong product, wrong market, wrong manager) live in L7. L6 contains the recognition of L7 failure; the fix is L7.
- **Not a Layer-4 catalog.** Technique failures (can't close on a yes, can't handle the price objection) live in L4. L6 deals with the *deployment math* over technique, not technique execution.
- **Not a manager-coaching catalog.** The modes named here are rep-level. Manager-side failures (forecasting theater incentivized from above; coaching that rewards sandbagging) appear as structural causes but the management-layer catalog is its own document.

---

## Cross-reference

- `mechanism.md` — primitives each mode indexes against.
- `bibliography.md` — source IDs cited above.
- `gaps.md` — known unknowns left open.
- `MASTERY_CURRICULUM_PLAN.md` §4 Stage 7 — curriculum gates each mode is tested against.

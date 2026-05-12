---
source_id: tetlock-2015-superforecasting
type: practitioner-book
title: "Superforecasting: The Art and Science of Prediction"
author: "Philip E. Tetlock; Dan Gardner"
year: 2015
venue: "Crown / Random House"
epistemic_weight: 2
layers_addressed: [L2, L6, L7]
tracks_relevant: [T1, T2, T4, T5]
atlas_referenced_techniques: []
extracted_by: coordinator
extraction_date: 2026-05-12
inter_rater: pending
selection_effect_tags:
  - author-also-practitioner
  - survivorship-of-bestseller
  - single-domain-extrapolation (IARPA forecasting tournament → sales pipeline)
status: draft
---

> Page numbers intentionally omitted. The 2015 Crown hardback and 2016 Broadway paperback differ in pagination. Chapter-level references; verification deferred.
>
> Epistemic-weight 2 (high) because Tetlock's claims derive from the IARPA Good Judgment Project — a pre-registered, longitudinal forecasting tournament with N>20,000 forecasters, transparent methodology, and reproducible scoring (Brier scores). Among the strongest empirical bases for any L2 / L6 claim in the curriculum's source base.

## 1. Claims index

- **Claim 1.** Forecasting accuracy is a *trainable* skill. Calibration training (probabilistic reasoning + feedback loops) produces measurable Brier-score improvement. (Ch. *Keeping Score* / Ch. *Superquants*.)
  - *Practitioner mechanism*: probability-thinking habituation + immediate score feedback.
  - *Literal mechanism*: calibration-error reduction via outcome-tracked prediction practice.
  - *Atlas verdict*: n/a (cross-domain skill claim, not a sales technique).
  - *Direction*: positive on probabilistic-judgment accuracy.
  - *Cross-confirmed by*: mellers-tetlock GJP papers; brier-1950 scoring.
  - *Selection effects*: Good Judgment Project participants self-selected for interest in forecasting. Transfer of forecasting-skill to sales-pipeline-forecasting is plausible but tested only by analogy in this book.

- **Claim 2.** Top forecasters ("superforecasters" — top 2% by Brier score) display identifiable cognitive habits: granular probability assignment (e.g., 73% not "likely"), Bayesian updating, fox-vs-hedgehog thinking, considering many references, comfortable with disconfirming evidence. (Ch. *Superquants* / Ch. *Perpetual Beta*.)
  - *Practitioner mechanism*: cognitive style + deliberate practice.
  - *Literal mechanism*: open-mindedness trait + procedural Bayesian discipline + comfort with cognitive dissonance.
  - *Direction*: positive on forecasting accuracy.
  - *Cross-confirmed by*: numerous GJP papers; converges with `dunning-kruger` calibration literature.

- **Claim 3.** "Fox-vs-hedgehog" cognitive style — foxes (many models, eclectic) outperform hedgehogs (one big model, ideological) on out-of-sample prediction. (Ch. *Illusions of Knowledge* / origin: Tetlock 2005 *Expert Political Judgment*.)
  - *Practitioner mechanism*: cognitive flexibility outperforms ideological commitment in real prediction.
  - *Direction*: positive on Brier score.
  - *Selection effects*: original Tetlock 2005 sample was political-expert forecasters; commercial-sales transfer is a claim.

- **Claim 4.** Granularity beats verbal probability terms. "75%" carries information; "likely" doesn't. Operational use of probability vocabulary produces calibration gains. (Ch. *Tip of the Iceberg* / Ch. *Keeping Score*.)
  - *Practitioner mechanism*: replace verbal probability with numeric.
  - *Direction*: positive on calibration error and inter-rater agreement.

- **Claim 5.** Team forecasting outperforms individual forecasting when teams are structured for collaborative correction (not consensus-driven groupthink). (Ch. *Superteams*.)
  - *Practitioner mechanism*: structured disagreement + Bayesian aggregation > average.
  - *Direction*: positive on Brier score.
  - *Cross-confirmed by*: aggregation-of-expert-judgment literature (Galton 1907; Surowiecki 2004).
  - *Selection effects*: optimal structure (teams of ~12, with explicit disagreement protocols) is itself a finding; doesn't transfer to ad-hoc forecasting meetings.

- **Claim 6.** Practice + feedback + scoring is the substrate of all calibration gain. Without outcome-tracking, forecasters do not improve. (Ch. *Perpetual Beta*.)
  - *Practitioner mechanism*: deliberate-practice variant; Ericsson-consistent.
  - *Direction*: positive when implemented; flat when forecast feedback is missing.
  - *Cross-confirmed by*: `macnamara-hambrick-oswald-2014` general deliberate-practice findings; with the same caveats on profession-context transfer.

- **Claim 7.** Forecasting failures are diagnosable: over-confidence (calibration error), under-granularity (verbal vocabulary), late-update (anchoring to prior forecast), and missing reference-class. The taxonomy of error is the entry to improvement. (Ch. *Keeping Score* / Ch. *Bias and the Counterfactual*.)
  - *Direction*: improves diagnostic specificity of forecasting-quality reviews.

## 2. Mechanism vocabulary

- *Brier score* — quadratic scoring rule for probability forecasts: lower = better-calibrated. Maps to curriculum L6 FORECAST-CALIBRATION primitive as the canonical metric.
- *Calibration* — agreement between stated probability and observed frequency over a forecast set. Bridges L2 (self-model: predicting own performance) and L6 (system: predicting pipeline outcomes).
- *Granularity* — number of distinct probability levels used. Curriculum bridges to FORECAST-CALIBRATION via the "commit / upside / best-case" pipeline taxonomy.
- *Fox vs hedgehog* — cognitive style descriptor. Maps to L2 self-model primitive on epistemic-style awareness.
- *Bayesian updating* — explicit prior-and-evidence adjustment. Maps to L3 OTHER-MODEL updating discipline AND L6 forecast revision.
- *Perpetual beta* — Tetlock's term for habit-of-iterative-improvement. Maps to curriculum Stage 9 (compounding).

## 3. Drill candidates

- **Drill T1 — Pre-call probability assignment.** Stage 6+: before every discovery call, write a 5%-granularity probability that the deal will close in commit-stage in the current quarter. Track at quarter-close. Brier-score across 30+ deals.
- **Drill T2 — Calibration curve.** Stage 7: across rolling 90 days, plot stated-probability vs. observed-close-rate by probability bucket. Calibration error is the gap from y=x line.
- **Drill T3 — Forecast disagreement protocol.** Stage 7: in weekly pipeline review, require the highest- and lowest-confidence opinions on each deal to be voiced first, with rationale. Score whether the team's aggregated forecast moves toward outcome over time.
- **Drill T4 — Reference-class identification.** Stage 6+: for each forecast, name the explicit reference class ("similar deals at similar stage last quarter") used to anchor the probability. Failing to name a reference class is a calibration-failure signal.
- **Drill T5 — Forecast post-mortem.** Stage 7: at quarter-close, decompose each forecast error into the four taxonomy categories (over-confidence / under-granularity / late-update / missing-reference-class).

## 4. Failure modes named (in source)

- Forecasting without scoring: no learning loop, no improvement.
- Hedgehog cognitive style + over-confidence: confident wrong forecasts that don't update on disconfirming evidence.
- Verbal-probability laziness ("likely") masks calibration error.
- Team-forecasting collapsing to groupthink instead of structured disagreement.
- "Black swan" appeal as alibi for forecast failure — Tetlock argues most claimed black-swans are tail-events whose probability was simply mis-calibrated.

## 5. Anti-patterns surfaced (vs. Closer Curriculum doctrine)

- **Single-domain origin.** GJP forecast topics were geopolitical / macroeconomic; commercial sales pipeline is a different domain with different feedback latency and tail-shape. Transfer is a claim, not a finding. The curriculum's Stage-6 onward uses the methodology with explicit `single-domain-extrapolation` flag.
- **Survivorship: superforecasters are the top 2%.** The book is structured around what these top-2% do; the other 98% are visible only as comparison group. A curriculum that teaches superforecaster habits to median operators may produce median calibration even with the habits — the curriculum should not over-promise.
- **Tetlock writes from outside sales.** The book is not a sales book. The curriculum is the layer that operationalizes the findings into a sales-pipeline context. Tetlock's framework arrives without sales-specific failure modes (e.g., F2 sandbagging, F3 hopium forecasting). The curriculum adds them.

## 6. Open questions raised

- Does calibration-training transfer cleanly to commercial pipeline forecasting, or does feedback-latency (1–18 months for B2B deals) break the learning loop?
- Are there sales-domain-specific superforecaster traits beyond the GJP-identified ones?
- Can `sales-instrument`-style pre-registered A/B testing serve as the calibration-training substrate for individual operators?

## 7. Quotes

Quotes deferred. The "fox vs. hedgehog" framing, the "perpetual beta" naming, and several specific superforecaster anecdotes are canonical to this work; sentence-level wording verified at inter-rater pass.

# L6 — System · Gaps

> Sources wanted but not yet extracted; questions Phase A did not resolve. Append-only.

**Status:** v0.1 — drafted 2026-05-12 by coordinator after L6 agent stalled while writing extractions.

---

## Gaps in the source base

- **G1 · `tetlock-2015-superforecasting` extracted by coordinator.** In `extracts/tetlock-2015-superforecasting.md`. Calibration-training substrate landed. Shared with L2.
- **G2 · `roberge-2015` extracted.** In `extracts/roberge-2015.md`. Shared with L5.
- **G3 · David Skok "For Entrepreneurs" blog posts extraction.** Bibliography references the canonical SaaS-metrics writings (magic number, CAC payback, LTV/CAC); not extracted to schema.
- **G4 · Pavilion / Topline.fm benchmarking content extraction.** Bibliography references; benchmarking-by-cohort data needs structured extraction per report.
- **G5 · Tetlock & Mellers Good Judgment Project primary papers.** The academic underpinning of the Tetlock-2015 popular book. Bibliography references; extraction is high-value because the calibration findings are the strongest weight-1 source the layer has.
- **G6 · Bridge Group SDR/AE annual benchmark reports.** Bibliography references multiple years; not extracted.
- **G7 · Sales Hacker / Outreach / Salesloft cadence research reports.** Industry research; partial bibliography presence; not extracted.

## Gaps in mechanism coverage

- **G8 · PIPELINE-COVERAGE-RATIO threshold.** The "3x coverage" folk rule is widespread; actual cohort data on coverage-vs-attainment is thin. Phase B candidate.
- **G9 · DISQUALIFICATION-VELOCITY metric.** Named as primitive; not yet operationalized. Needs definition (deals removed / deals added / week).
- **G10 · Forecast-aggregation across roles.** Manager forecast = aggregation of rep forecasts. The math of which aggregation methods preserve calibration (Bayesian model averaging vs. weighted mean vs. just-trust-best-rep) is academic; sales-application is folklore.

## Gaps in failure-mode coverage

- **G11 · Comp-plan-distortion is named in L7 F2 but should also live here.** Cross-layer duplication may be appropriate — the failure mechanism is L7 (selection) but the operational signature lives in L6 (system).
- **G12 · CRM-as-source-of-truth-failure.** F-modes name pipeline-theater; specific CRM-data-quality failures (stale next-step-dates, missing decision-criteria fields, stage-incongruent age) are not separately named.

## Process gaps

- **G13 · No `sales-instrument` cross-reference.** Marion's own `sales-instrument` repo is the L6 calibration data source she's building; current L6 doesn't yet name it as Phase-C dependency.
- **G14 · No inter-rater pass on L6 yet.**
- **G15 · Bibliography under-weights manager-level system literature.** Sales-rep system literature is well-represented; manager-system (territory design, quota-setting, comp-design) is thinner.

## Cross-references

- `mechanism.md` and `failure-modes.md` (this path).
- L1 F10 (self-report predicts nothing) is the substrate-side parallel of L6 calibration failure.
- L7 F2 (comp-plan distortion) and L7 F10 (comp-plan-literacy gap) are the selection-side bookends of L6 system work.

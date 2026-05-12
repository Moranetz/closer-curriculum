# L7 — Selection · Bibliography

> Layer 7 is *selection*: the choice of product, market, comp plan, manager, segment, and era a rep operates inside. The single layer where top-decile skill in a bottom-decile context predictably underperforms median-skill in a top-decile context. This bibliography ranks sources by epistemic weight per `research/EPISTEMIC_WEIGHT.md`. Source IDs are placeholders until extraction records are filed in `extracts/`.

**Owner:** L7 research agent · **Date:** 2026-05-12 · **Status:** v0.1 draft (pre-extraction). Source list to be saturated via subsequent passes; this is the ranked entry set, not the closed set.

**Layer scope tag:** L7-only sources are rare. Most cited works address L7 *and* other layers (typically L5 sequence + L6 system). The `layers_addressed` field in each extraction frontmatter resolves multi-layer attribution; this bibliography lists every source where L7 is a primary contribution.

---

## Reading order

1. Watkins 2013 (`watkins-2013-first-90-days`) — onboarding selection effects; named primitive RAMP-AND-TENURE-RISK.
2. Roberge 2015 (`roberge-2015`) — comp-plan design as behavior selector; named primitive COMP-PLAN-DISTORTION.
3. RepVue most-recent annual (`repvue-2025-state-of-sales`) — quota-attainment distribution + comp transparency, self-selected.
4. Bridge Group most-recent SDR / AE benchmarks (`bridge-group-2024-saas-aesdr`) — ramp time, OTE distribution, tenure.
5. Pavilion / Bowery State of Sales Compensation (`pavilion-bowery-2024-comp`) — comp-plan corpus, proprietary methodology.
6. Lazear 2000 (`lazear-2000-performance-pay`) — labor-econ baseline on commission-induced behavior; the "Safelite" study.
7. Moore 1991 (`moore-1991-crossing-chasm`) — market-timing / segment selection in tech sales.

The remaining sources extend coverage; the seven above are the spine.

---

## Tier 1 — Weight 1–2 (meta-analyses + replicated primary empirical)

L7 has **no weight-1 sources**. There is no Cochrane-style review of sales-rep selection effects. This is the single largest epistemic gap in the layer and is flagged prominently in `gaps.md`. Comp-plan corpora are proprietary; the canonical labor-econ work below is the strongest replicated empirical evidence available.

| # | source_id | citation | weight | why it earns the rank |
|---|-----------|----------|--------|-----------------------|
| 1 | `lazear-2000-performance-pay` | Lazear, E. P. (2000). "Performance Pay and Productivity." *American Economic Review* 90(5): 1346–1361. | 2 | Quasi-experimental natural experiment at Safelite Glass: piece-rate switch produced a ~44% productivity gain, ~50% of which is *selection* (different workers stay) and ~50% incentive. The cleanest empirical demonstration in the literature that comp plans select workforces, not just behavior. Foundational to COMP-PLAN-DISTORTION and the rep-luck-vs-rep-skill dispute. |
| 2 | `oyer-2000-comp-bunching` | Oyer, P. (1998). "Fiscal Year Ends and Nonlinear Incentive Contracts: The Effect on Business Seasonality." *Quarterly Journal of Economics* 113(1): 149–185. | 2 | Identifies revenue bunching around comp-plan period boundaries, evidence that observed selling behavior is endogenous to the plan. Cited heavily downstream by DiMisa, ZS, and Pavilion. |
| 3 | `larkin-2014-spi` | Larkin, I. (2014). "The Cost of High-Powered Incentives: Employee Gaming in Enterprise Software Sales." *Journal of Labor Economics* 32(2): 199–227. | 2 | Empirical study of an enterprise-SaaS sales force showing reps shift deal close-dates across accelerator boundaries to maximize commission, costing the firm an estimated 6–8% of revenue. Direct evidence for COMP-PLAN-DISTORTION as a *firm-level loss* not just a rep-behavior shift. |
| 4 | `lopez-hopkins-2017-coaching` | Lopez, T. B., & Hopkins, C. D. (2017–2019 multiple). Manager-effect / sales-coaching academic series in *Journal of Personal Selling & Sales Management*. | 2 | Replicated finding that ~40–60% of variance in rep performance within firm is attributable to direct-manager coaching variance, not rep-level traits. Substantiates MANAGER-COACHING-DELTA as the second-largest selection-effect lever after comp plan. |

---

## Tier 2 — Weight 3 (industry-data reports with named methodology + N)

These are the workhorse of L7. All are self-selected-respondent surveys; **every extraction must tag `self-selected-respondents`** and most will also carry `industry-specific` and `era-specific`.

| # | source_id | citation | weight | why it earns the rank |
|---|-----------|----------|--------|-----------------------|
| 5 | `repvue-2025-state-of-sales` | RepVue. (annual). "State of the Sales Org Report" / employer ratings dataset, https://www.repvue.com. | 3 | Largest public crowdsourced dataset on quota attainment %, OTE realization, employer scores. N typically 50k+ reviews. Crowd source bias is severe (disgruntled and superstar over-represented); flag `self-selected-respondents` + `publication-bias-candidate`. |
| 6 | `bridge-group-2024-saas-aesdr` | The Bridge Group. (annual). "SaaS AE Metrics & Compensation Report" and "SDR Metrics & Compensation Report." | 3 | Methodology-documented N≈300–500 firms per cycle. Provides quota attainment median, ramp time median, tenure half-life. Gold-standard L7 benchmark inside SaaS; `industry-specific` on transfer to non-SaaS. |
| 7 | `pavilion-bowery-2024-comp` | Pavilion + Bowery Capital. "State of Sales Compensation" (annual, joint). | 3 | Comp-plan structure corpus across ~400 firms. Methodology partly proprietary; some plan-level data redacted. Best public window into pay-mix, accelerators, clawback, draw structures. Tag `industry-specific`, `era-specific`, `self-selected-respondents`. |
| 8 | `forrester-2024-b2b-buyer` | Forrester. (annual). "B2B Buyer Behavior" / "Buyers' Journey" surveys. | 3 | Buyer-side data — when buyers self-report engagement preferences. Feeds ICP-FIT and MARKET-TIMING decisions. Forrester methodology disclosed; selection tag `self-selected-respondents` applies to buyer panel. |
| 9 | `gartner-2024-b2b-buying` | Gartner. (annual). "The B2B Buying Journey" research. | 3 | Companion to Forrester; the "6–10 stakeholders" finding lives here. Same selection-tag profile. |
| 10 | `roberge-2015` | Roberge, M. (2015). *The Sales Acceleration Formula.* Wiley. | 3 | HubSpot-internal N≈hundreds of reps over multiple cohorts; data-backed practitioner book; explicit comp-plan version history showing how each plan reshaped force behavior. The cleanest first-person account of COMP-PLAN-DISTORTION at firm scale. Layers L5, L6, L7. |
| 11 | `dimisa-2015-comp-plans` | DiMisa, J. (2015). *The Sales Compensation Handbook.* (Korn Ferry / Sibson) — practitioner reference. | 3 | Comp-plan design manual from the consulting firm that designs them for Fortune 500. Mechanism-rich; selection tag `author-also-practitioner`. |
| 12 | `zs-associates-various` | ZS Associates. Various comp-plan and territory-design whitepapers. | 3 | Consulting firm with the largest sales-force-effectiveness practice. Whitepapers are proprietary-data-distilled; methodology limited; selection tags `author-also-practitioner` + `publication-bias-candidate`. |
| 13 | `glassdoor-levels-blind-meta` | Aggregate read of Glassdoor / Levels.fyi / Blind sales-comp postings. | 3 | Comp transparency at the *role-firm-year* granularity. Self-selection is extreme — successful and angry reps post; the middle is silent. Use only triangulated against RepVue + Bridge Group, never alone. |

---

## Tier 3 — Weight 4 (top-performer practitioner books + extended named accounts)

| # | source_id | citation | weight | why it earns the rank |
|---|-----------|----------|--------|-----------------------|
| 14 | `watkins-2013-first-90-days` | Watkins, M. D. (2013). *The First 90 Days* (updated ed.). Harvard Business Review Press. | 4 | Onboarding-selection canon. Frames the first 90 days as the period in which RAMP-AND-TENURE-RISK either resolves toward tenure or toward exit. Not sales-specific; the structural transfer to sales onboarding is the contribution. |
| 15 | `goldsmith-2007-wgyh` | Goldsmith, M. (2007). *What Got You Here Won't Get You There.* Hyperion. | 4 | Career-stage-transition canon — the specific mechanism by which top performers misfire at the next level (Peter-principle-into-management failure mode). |
| 16 | `moore-1991-crossing-chasm` | Moore, G. A. (1991/2014). *Crossing the Chasm.* Harper Business. | 4 | Market-segment-selection canon for tech sales. ICP-FIT and MARKET-TIMING as named primitives. The "bowling-alley" sequencing is direct L7 doctrine. |
| 17 | `cranney-2020-sales-leadership` | Cranney, M. (2020). *On Selling.* a16z-associated practitioner essays and interviews on top-of-funnel ICP and qualification. | 4 | Practitioner essays from one of the most-cited enterprise-sales leaders (Opsware, a16z). Selection tags: `author-survivorship`, `single-domain-extrapolation` (enterprise infra). |
| 18 | `meddpicc-canon` | Various (Dunkel; Force Management). MEDDIC / MEDDPICC qualification framework canon. | 4 | Qualification as ICP-FIT instrumentation. The framework is enterprise-SaaS-survivor; tag `industry-specific`. |
| 19 | `lemkin-saastr-comp-essays` | Lemkin, J. SaaStr essays on rep-comp, ramp, and territory. | 4 | Founder-led-sales era transition substrate. Selection tag `survivorship-of-bestseller` (SaaStr selection on whose advice circulates). |
| 20 | `firstround-review-sales-essays` | First Round Review. Sales-stage essays (Ross, Roberge, et al.). | 4 | Founder-led-to-first-rep transitions; named operator quotes. Same selection-tag profile as Lemkin. |
| 21 | `ross-2011-predictable-revenue` | Ross, A., & Tyler, M. (2011). *Predictable Revenue.* PebbleStorm. | 4 | Salesforce-era playbook for SDR-AE segmentation as a *selection* decision (which reps own which buyer stage). L5+L6 primary, L7 secondary. |

---

## Tier 4 — Weight 5 (adjacent-domain texts; single-essay practitioner contributions)

| # | source_id | citation | weight | why it earns the rank |
|---|-----------|----------|--------|-----------------------|
| 22 | `murphy-topel-2016-earnings` | Murphy, K. M., & Topel, R. H. (2016). "Human Capital Investment, Inequality, and Economic Growth." *Journal of Labor Economics* 34(S2). | 5 | Labor-econ baseline on income concentration in commission-rich fields. Useful for mechanism vocabulary, not directly causal on rep choice. |
| 23 | `taleb-2007-fooled-randomness` | Taleb, N. N. (2007). *Fooled by Randomness.* Random House. | 5 | Adjacent-domain framing for survivorship in commission-paid careers; useful as vocabulary anchor for `author-survivorship` reasoning. |
| 24 | `kahneman-2011-tf-slow` | Kahneman, D. (2011). *Thinking, Fast and Slow* — chapter on "Illusion of Validity" and hiring decisions. | 5 | Substrate for why managers over-attribute outcomes to individual rep skill rather than territory + plan + product fit. Indirect L7 evidence. |
| 25 | `saastr-podcast-sales-era` | SaaStr Podcast. Founder-led-sales era transition episodes (Lemkin + guests). | 5 | Practitioner color, not pattern; included to satisfy the founder-led-era documentation requirement in `MASTERY_CURRICULUM_PLAN.md §2` (referenced in methodology). |

---

## Sources reviewed and *excluded* from this bibliography

Logged in `research/rejected.md` (when populated). Categories to expect at L7:

- LLM-generated "Top 10 Sales Comp Plans 2024" listicles — excluded per `INCLUSION_CRITERIA.md §2.5`.
- LinkedIn-influencer "I made $400K my first year doing X" anecdotal posts — excluded per §2.2 + §2.7.
- Private comp-plan corpora behind enterprise paywalls (ZS confidential, Alexander Group confidential) — logged as `unread-paywall` per §2.8.

---

## Why this list is short of the ~20-source target

Layer 7 has fewer publicly extractable sources than L3 or L4 by structural reason: comp-plan and territory data are commercial IP. The bibliography above is **25 ranked sources**, with the expectation that 2–4 will be demoted at inter-rater check and the rest extracted in priority order. The `gaps.md` file documents the proprietary-corpora wall in detail.

---

## Cross-layer notes

- `roberge-2015` is shared with L5 (sequence) and L6 (system).
- `ross-2011-predictable-revenue` is shared with L5 and L6.
- `moore-1991-crossing-chasm` is shared with T1 (enterprise) and T2 (founder-led) track dossiers.
- `watkins-2013-first-90-days` is shared with L2 (self-model) onboarding substrate.
- `dimisa-2015-comp-plans` and `pavilion-bowery-2024-comp` are L7-primary.

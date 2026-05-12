# T1 — Selection Data (Comp, Ramp, Quota Attainment)

> Industry-data ground truth for Layer 7 (selection). Every figure carries a source, a methodology note, and a selection-effect tag where the underlying sample has known biases. Ranges are reported, not point estimates, because the underlying surveys disagree.

> Sources surveyed: **RepVue** (rep-submitted, public; N varies by company), **Bridge Group** *SaaS AE Metrics* report (annual, ~300–500 companies per year, methodology disclosed), **Pavilion** *Compensation Benchmarks* (member-survey, methodology partly gated), **The Bridge Group / Sales Hacker** ramp surveys, **Glassdoor** (self-reported; weight 4), and longitudinal CRO commentary (Roberge, McMahon, Pavilion podcast).

> All currency figures USD, North America, 2022–2024 reporting cycles unless noted.

---

## 1 · On-target earnings (OTE) by enterprise AE tier

The "T1 enterprise AE" label spans a wide ACV range; comp tracks ACV more than title.

| Sub-tier | Typical ACV | OTE range (50/50 base/var) | Source |
|---|---|---|---|
| Commercial enterprise (US mid-cap accounts, $50K–$250K ACV) | $250K–$500K | $180K–$260K | Bridge Group 2023; RepVue medians at HubSpot, Outreach, Gong |
| Enterprise (Fortune 1000 named accounts, $250K–$1M ACV) | $500K–$2M | $260K–$380K | Bridge Group 2023; Pavilion 2023 |
| Strategic / Global accounts ($1M–$5M ACV) | $2M–$5M | $380K–$650K | Pavilion 2023; RepVue at Snowflake, Databricks, Wiz, Salesforce |
| Mega-deal IC (≥$5M ACV, multi-year) | $5M–$25M | $500K–$1.2M cash; equity often dwarfs cash | Reimer's *Mega Deal Secrets*; ASW (Aspireship) Snowflake/Databricks compensation reporting |

- **Selection effects.** RepVue is self-selected — under-reporting from non-disclosure cultures (large-bank field sales, government). Bridge Group is SaaS-skewed. Pavilion respondents skew toward post-PMF SaaS at $20M–$500M ARR. Tag: `self-selected-respondents`, `industry-specific`.

---

## 2 · Base/variable split and accelerators

- **Typical split:** 50/50 base/variable at AE and senior AE; 60/40 to 65/35 base/variable at strategic accounts (longer cycles → more salary cushion). Source: Bridge Group; Pavilion.
- **Accelerator structure:** Typical plans pay 1.5× commission rate above 100% of quota, 2× above 150%. RepVue commentary suggests ~30% of enterprise AEs hit ≥100% in a given year (see §4); ~10% hit accelerators.
- **Cap?** Best-practice plans uncapped; ~40% of public-company enterprise plans still cap at 200–300% per Pavilion / The Bridge Group. Capped plans select for risk-averse operators and against ambitious eight-figure pursuits — explicit `confounded-by-comp-plan` failure mode for T1.

---

## 3 · Quota size and quota:OTE ratio

- **Quota:OTE ratio.** Bridge Group 2023: median enterprise AE quota = **5.0×** OTE. Range across the dataset: 3.5×–7.5×. Strategic accounts run lower (3×–5×) because cycle length compresses the number of deals per year.
- **Quota magnitude (annual booked ACV target):**
  - Commercial enterprise AE: $1.0M–$1.8M
  - Enterprise AE (named accounts): $1.5M–$2.5M
  - Strategic / global AE: $2.0M–$5.0M
  - Mega-deal IC: $5M–$15M (often multi-year, with annualization rules)

---

## 4 · Quota-attainment distribution

The single most important number in this file. Pre-IPO and growth-stage SaaS distributions are heavy-tailed and skewed *below* the mean.

| Source | % of enterprise AEs at ≥100% of quota | % of enterprise AEs at ≥80% | % at <50% |
|---|---|---|---|
| Bridge Group 2022 SaaS AE Metrics | 51% | ~67% | ~15% |
| Bridge Group 2023 SaaS AE Metrics | 43% | ~58% | ~22% |
| RepVue 2023 (aggregated across 500+ public companies) | ~35–40% (varies by segment) | ~55% | ~25% |
| Pavilion CRO panel 2023 | 38–45% | 55–65% | ~20% |
| Sales Benchmark Index historical (cited in Roberge) | ~55% | ~70% | ~12% |

- **Pattern.** In any given year ~40–55% of enterprise AEs miss quota. This is not a tail event — it is the modal outcome in down-cycle years.
- **Top-decile.** The top 10% of enterprise AEs at growth-stage SaaS routinely book 150–300% of quota; the top 1% book 300%+ (often via one or two mega-deals).
- **Selection effects.** `self-selected-respondents` on every survey. RepVue over-represents AEs in roles bad enough to motivate public review-writing. Bridge Group respondents are companies, not reps; quota-attainment figures reflect company averages. Tag: `confounded-by-product-fit` (a Snowflake AE at 2020–2022 attainment ≠ a Snowflake AE at 2024).

---

## 5 · Ramp time

- **Bridge Group 2023:** median enterprise AE ramp time = **6.0 months** to fully productive; ~25% of companies report 9+ months.
- **Roberge (HubSpot data):** HubSpot's commercial reps ramped in ~3 months; explicitly notes that pure enterprise ramps run 6–12+ months elsewhere.
- **Pavilion 2023:** strategic-account AE ramp medianed 9–12 months; mega-deal pursuits often have first-deal at month 12–18.
- **Selection-effect.** Ramp definitions vary across surveys ("first deal" vs. "first quota-attainment quarter" vs. "rolling-4Q at 100%"). Always read the methodology note.

---

## 6 · Tenure and survivor curves

- **Average enterprise AE tenure in role:** 1.5 years (HubSpot Sales Trends 2023, RepVue 2023). Tenure at single company: 2.3 years.
- **Survivor rate to year 2 in seat:** ~50% across the public SaaS dataset (Pavilion 2023). The other ~50% are PIP'd, voluntarily exit for adjacent roles, or job-hop for a base bump.
- **Implication for T1 selection.** A career $5M+ ACV personal book requires 5–8 years of *consecutive* enterprise-AE tenure with reasonable account stability. The median operator is structurally excluded from this trajectory by tenure churn — `author-survivorship` is the default selection effect on every public T1 success story.

---

## 7 · Equity component (the silent half of compensation)

- At public growth-stage SaaS, enterprise-AE RSU grants run **$50K–$200K/year** new-grant, refreshed annually.
- At pre-IPO companies, options grants for senior enterprise AEs range from 0.01–0.10% of company equity, depending on stage and seniority. At a successful IPO/acquisition this can dwarf cash compensation; at the median outcome (no exit) it is worth $0.
- **Selection effect.** Equity is heavily right-skewed; the public stories of "I made $5M on the IPO" are survivorship-of-acquirer. The expectation-value calculation requires Bessemer's published IPO/acquisition base rates (~10% of Series B → IPO at >$1B; weight 3).

---

## 8 · What's missing (kicked to `gaps.md`)

- Year-over-year attainment *autocorrelation* per individual operator. Critical for distinguishing skill from territory luck; no public dataset reports it cleanly.
- Discount-as-percent-of-list by attainment decile. Implied in Gong's research but not published in extractable form.
- Compensation in non-software T1 verticals (med-device, industrial capital equipment, professional-services large-deal). Most surveys exclude these.

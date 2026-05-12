# T2 — Founder-led sales operator · Selection data

> Quantitative reference points for the founder-led-sales window: equity vs cash norms, ramp expectations for the first AE hire, and signals that the founder should stop being primary AE. Every figure carries a confidence band and a selection-effect tag; treat ranges as priors for further investigation, not as standards.

**Owner:** agent-T2 · **Date:** 2026-05-12 · **Status:** v0.1 draft

---

## 1. Founder cash + equity during founder-led-sales period

**Cash compensation.** Public-disclosure data (Pitchbook commentary, AngelList salary surveys, Kruze Consulting "What founders pay themselves" reports, *First Round Review State of Startups*):

- **Pre-seed / seed (≤$3M raised):** founder cash $0–$60K/yr; modal value ~$0 (no salary) for first 6–12 months, then $40–$60K once seed closes.
- **Series A ($5–15M raised):** founder cash $100–$160K/yr; modal ~$130K (SF-anchored).
- **Series B ($20M+ raised):** founder cash $180–$250K/yr; modal ~$200K.

**Equity.** Founder begins with co-founder split (typically 40/40/20 or 50/50 for two-founder; 30/30/30/10 for four-founder; high-variance). Dilution path during founder-led window:

- After seed: ~15–25% diluted from initial.
- After Series A: ~30–40% diluted.
- After Series B: ~45–55% diluted.

Median solo CEO equity at $10M ARR is in the 15–30% band (Carta data, *Equity Survey 2023*).

**Selection effects:**
- `self-selected-respondents` — Carta / AngelList only see startups that opted into the platform; under-represents bootstrap founders.
- `survivorship-of-bestseller` — Companies that died at $1–3M ARR are not in the dataset at the same fidelity.
- `era-specific` — Comp norms doubled 2018→2022 and have since softened.

---

## 2. First AE hire — comp norms

When the founder transitions from sole-AE to founder-plus-AE (typically at $1–2M ARR, per `top-performers.md` §4 Kazanjy and §6 Lemkin):

**Compensation structure (US SaaS, 2022–2024 normative range).** RepVue, Bridge Group SaaS AE Compensation Report, *Pavilion State of the AE*:

- **OTE (On-Target Earnings):** $140K–$220K. Modal $160–$180K for a "first AE who has done this before."
- **Base / variable split:** 50/50 is standard; some startups go 60/40 base-heavy for the first hire to absorb playbook-discovery risk.
- **Quota:** $600K–$1.2M annual ACV quota for the first AE. Modal ~$800K.
- **Quota:OTE ratio:** 4×–6× (lower than the 5×–7× standard for mature orgs; first-AE quotas are deliberately discounted to acknowledge playbook risk).
- **Equity:** 0.25%–1.0% common-stock grant, 4-year vest, 1-year cliff. Modal ~0.5% for the first AE at Series A; ~0.25% at Series B.

**Ramp.** Industry norm (Bridge Group, RepVue): full productivity at month 6–9 in a mature org. First-AE ramp is *materially longer*: 9–14 months realistic, because the playbook is being co-discovered.

- Month 1–3: shadowing founder; no quota.
- Month 4–6: ramped quota at 25–50% of full.
- Month 7–9: ramped quota at 50–80%.
- Month 10+: full quota.

**Selection effects:**
- `self-selected-respondents` for every comp survey.
- `survivorship-of-bestseller` for ramp expectations — failed first-AE hires have shorter "ramps" because they were fired; their data shapes the lower end of the distribution silently.
- `confounded-by-comp-plan` — surveys are run by orgs (Pavilion, RepVue) who sell to comp planners.

---

## 3. Signals the founder should stop being primary AE

The decision is calendar-bound and pipeline-bound, not vibes-bound. Treat as a checklist. Any 3 of 5 triggers warrants hiring; any 4 of 5 makes continued founder-AE the failure mode.

1. **Calendar saturation.** Founder is in customer-facing calls >25 hours/week for 4 consecutive weeks. Above this band, every other founder responsibility (product, hiring, financing) starves.

2. **Pipeline-build cadence is broken.** Founder has not added net-new top-of-funnel for ≥3 weeks while continuing to close mid-stage deals. The pipeline is being drained, not filled.

3. **Playbook exists and is legible.** Founder can produce, on demand: ICP one-pager, top 5 objections + responses, demo flow, qualification checklist, pricing logic. (See `failure-modes.md` §6 — absence of this document is the contraindication to hiring.)

4. **Founder's win rate has plateaued for two consecutive quarters.** Marginal founder hours no longer move the conversion curve; the binding constraint has shifted from skill to capacity.

5. **Two recent deals were lost to slip-not-loss.** Documented loss reason = "founder couldn't get to it in time," not "competitor / pricing / fit." This is the failure mode `failure-modes.md` §2 in early form.

**Counter-signal — DO NOT hire yet if:**

- Win rate is still climbing month over month.
- Founder cannot articulate ICP without hedging.
- ACV is still shifting >20% quarter over quarter (the product is still being repriced via deal-by-deal negotiation; an AE cannot operate in this regime).
- Net dollar retention on the first 10 customers is below 90% at month 12 (the product itself is still leaking; sales hires accelerate the leak).

**Selection effects.** All five triggers are derived from founder retrospectives (Lemkin, Kazanjy, Efti); founders whose companies died from hiring-too-late are absent from the source set. The checklist is a `survivorship-of-bestseller` artifact; treat as a prior, not a rule.

---

## 4. Exit-norm reference points

Where founders in `top-performers.md` exited the founder-led-sales period:

| Founder | Approx ARR at handoff | Approx years from founding |
|---|---|---|
| Levie (Box) | low-single-digit-$M | 3–4 |
| Kazanjy (TalentBin) | ~$1M | 3 |
| Lemkin (EchoSign) | ~$1M (first hire); ~$2M (second hire that worked) | 4 |
| Efti (Close) | $3–5M | 4 |
| Traynor (Intercom) | ~$3M | 3–4 |
| Butterfield (Slack) | ~$10M (enterprise AE specifically) | 1–2 from Slack pivot |
| Benioff (Salesforce) | "founder-led ended in form, not spirit" through ~2005 | 6+ |
| Houston (Dropbox) | N/A — PLG | N/A |
| Lütke (Shopify) | N/A — PLG | N/A |

**Modal handoff band: $1M–$3M ARR, 3–4 years from founding.**

The PLG-skew outliers (Houston, Lütke, Butterfield, Traynor) handed off later in ARR terms but earlier in time-since-founding terms — they spent the same calendar period building the product loop instead of building the AE motion.

**Selection caveat for the entire table.** Every row is a successful exit. The founders who handed off too early and died are not in the table. The numerical band is therefore biased toward later handoffs than would maximise the failure-prevention question; weight accordingly.

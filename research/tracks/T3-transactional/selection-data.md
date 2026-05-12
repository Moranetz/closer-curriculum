# T3 — Transactional-Volume Closer · Selection Data

> Honest compensation structures, attrition rates, and income distributions for the four T3 sub-domains. Every number is tagged with verification status (`verified-public-record`, `verified-secondhand`, `self-reported-traceable`, `self-reported-untraceable`, `outcome-not-measured`) per `top-performers.md` conventions. The point of this file is to make the **selection regime** behind the "top 1% closer" claim explicit: most career claims in T3 marketing material are conditioned on having already survived a brutal entry filter the curriculum should name out loud.

**Status:** v0.1 — draft · **Compiled:** 2026-05-12 · **Compiler:** agent-T3-gapfill

---

## 1 · Compensation structures (what the operator is actually signing up for)

T3 compensation falls into four archetypes. The structure is rarely the "X% commission" headline; it is the *integrated* plan over a tenure.

### 1.1 100% commission, no draw

- **Typical domains:** independent real estate agents (most U.S. residential brokerages under independent-contractor 1099 status); independent life-insurance producers post-vesting; many used-car floors after a 30–90 day ramp.
- **Mechanics:** rep is paid only on closed (and in some structures, only on funded / non-cancelled) deals. No floor, no advance, no recoverable balance.
- **Implication:** rep's first 30–120 days are zero-income; living costs come from savings or a second income. The structure selects for either (a) operators with capital reserves or (b) operators willing to take the personal-balance-sheet risk.
- **Verification:** structural; the comp plans are public via state regulator filings (insurance) or brokerage offer letters (real estate).

### 1.2 Recoverable draw against commission

- **Typical domains:** most life-insurance carriers' captive-agent programs in their first 12–36 months; many auto-finance / F&I positions; some D2C inside-sales floors.
- **Mechanics:** rep is paid a fixed "salary" (the draw, typically $2,000–$5,000/month in 2020s dollars) that is treated as an **advance against future commissions**. The rep's commission account is debited the draw each month; commissions earned are credited; the rep's take-home is commission minus accumulated draw balance.
- **Implication:** the rep is in negative balance for the first 3–9 months by design. If commissions never catch up, the rep terminates owing the balance (in some structures, forgivable; in others, recoverable as debt). This is the failure-mode #9 entry trap.
- **Verification:** structural; state insurance commissions and trade publications (*LifeHealthPro*, *InsuranceNewsNet*) document the prevalence; the specific terms vary by carrier.

### 1.3 Salary + commission + bonus

- **Typical domains:** most franchise-dealership car-floor positions (a small salary, ~$2,500–$3,500/month, plus per-unit commission); D2C in-house D2C teams at funded companies (e.g., Hormozi's Gym Launch operated this way); some MDRT-track agency positions.
- **Mechanics:** salary covers minimum living costs; commission is the volume-incentive; bonus is the over-quota incentive. Commission rates are lower than pure-commission (typically 5–15% of margin or per-unit, not 20–40%).
- **Implication:** lower variance, lower ceiling. The structure selects against the operator who would optimize for the top-end income tail; it selects for steady-state operators.
- **Verification:** trade press, Glassdoor / RepVue data — `self-selected-respondents` selection-effect tag on the survey data.

### 1.4 Tournament / leaderboard-tier comp

- **Typical domains:** D2C inside-sales floors with bracketed commission rates (e.g., 10% up to quota, 15% over quota, 25% over 1.5×, presidents' club at top 10%); some real-estate teams with "rainmaker"-tier splits.
- **Mechanics:** the top rep on the floor is paid a disproportionate share of the comp pool. The 75th-percentile rep makes ~2× the median; the 95th-percentile rep makes ~4–8× the median.
- **Implication:** the structure manufactures the "top closer" income lottery the trainer-bios cite. It also produces the highest churn because reps below the median are losing income to their team-leader's bonus pool.
- **Verification:** structural in funded D2C; less documented; firm-internal data not typically published.

---

## 2 · Attrition and 90-day / 4-year survival rates

These are the numbers the trainer corpora do not lead with. They condition every "top 1%" claim.

### 2.1 Life insurance (LIMRA + industry trade data)

- **4-year retention for new life-insurance agents (career system carriers):** historically cited as **~15–20%** — that is, **80–85% are gone within four years**. This figure recurs across LIMRA white papers (2010s era) and trade-press retrospectives.
- **Verification:** `verified-secondhand` on the headline; specific year-over-year retention curves are LIMRA-member-only and not republished freely.
- **Selection-effect tag:** `industry-specific` (career-system carriers, captive structure; independent brokerage retention is reportedly somewhat higher but data is sparser).
- **Implication.** The Feldman comparison is not "Feldman vs an average life-insurance agent"; it is "Feldman vs the 15% who survived. Median career-agent income, conditional on still being in the field at year 5, is roughly $50,000–$80,000 in 2020s dollars — far below the public Feldman / MDRT figure."

### 2.2 Residential real estate (NAR + state license-renewal data)

- **First-year U.S. residential agents who close zero transactions:** commonly cited at **~50%**, though source-of-figure varies (NAR member surveys; state-level license-data analyses).
- **5-year licensee retention:** **~20–30%** retain active license; many license-holders are inactive. `verified-secondhand`.
- **Median agent income (NAR Member Profile, recent years):** in the range of **$40,000–$55,000 gross commission income (GCI)** for the median agent, before brokerage split and self-employment costs. After split and costs, the median agent's net is materially lower than the gross.
- **Selection-effect tag:** `self-selected-respondents` (NAR survey respondents skew toward active, engaged members), `confounded-by-product-fit` (market-cycle dependent — figures shift sharply between boom and post-rate-shock periods).
- **Implication.** The Serhant / Joshua Smith comparison is not "Serhant vs average agent"; it is "Serhant vs the 20–30% who survived past year 5, in a high-inventory luxury market, with brokerage support." The median surviving agent earns a fraction of a U.S. white-collar professional salary.

### 2.3 Automotive retail (NADA + bureau-of-labor data)

- **Automotive salesperson annual turnover:** commonly cited at **~70%** in trade-press dealership-operations articles; significantly worse than the U.S. retail average. `verified-secondhand`.
- **Median car-salesperson annual income (BLS, recent years):** in the **mid-$40,000s**; the distribution is right-skewed, with the top decile earning $100,000+ and the bottom quartile earning closer to minimum-wage-plus-small-commission.
- **Selection-effect tag:** `industry-specific`, `era-specific` (post-internet-pricing-transparency has compressed per-unit gross; income figures are lower in real terms than 1990s).
- **Implication.** Joe Verde's "earn over $100,000 selling cars" is achievable, but it sits at the top decile; the median car-salesperson is well below.

### 2.4 D2C inside-sales (RepVue + Bridge Group survey data)

- **SDR average tenure:** historically cited at **~14–16 months**; AE average tenure at **~24–30 months** (Bridge Group surveys). `self-selected-respondents`.
- **D2C and inside-sales-floor positions:** SDR-to-AE promotion rates are commonly cited around the 10–25% range, with substantial variance across firms.
- **Median SDR + AE OTE (on-target earnings):** SDRs typically at **$60,000–$80,000** OTE; AEs at **$120,000–$180,000** OTE, with **realization rates** (what the rep actually earns vs OTE) running well below 100% in many firms. RepVue's main public service is publishing the **realization-rate gap** — many firms list a high OTE that the median rep does not hit.
- **Selection-effect tag:** `self-selected-respondents`, `industry-specific`.

---

## 3 · Honest income distributions — median vs P99

The single most distorting move in T3 trainer corpora is **citing the P99 income** ("the top closer at our firm made $850K") **without naming the median or the failure rate**. Honest curriculum copy reports both.

### 3.1 The shape of T3 income distributions

T3 incomes are **heavy-tailed**. Median is well below mean; P99 is many multiples of median. Specific multiples vary by domain but the qualitative shape is consistent:

- **Real estate (NAR data):** median GCI in the $40K–$55K range; P99 in the $500K–$5M+ range (varies dramatically by market). The P99 / median ratio is on the order of 10×–100×.
- **Life insurance (LIMRA / MDRT data):** median surviving-agent gross commission in the $50K–$80K range; MDRT Top-of-the-Table threshold (in 2020s dollars) is a much-higher production threshold; Feldman-tier production is again multiples of that. The ratio is 10×–50×.
- **Automotive (BLS data):** median in the mid-$40Ks; top decile $100K+; the absolute top is on the order of $250K+ at high-volume luxury dealerships. Ratio is 3×–6× — narrower than real estate or life because per-unit margin is capped.
- **D2C inside-sales (RepVue / Bridge Group):** median AE total comp in the $130K–$160K range at funded firms; P95+ at $300K–$600K; P99 at $1M+ at top enterprise firms but not at most D2C floors. Ratio is 3×–8×.

### 3.2 Why the trainers cite the P99

The P99 is what the marketing material says is *available*. It is true that it is available. It is also true that the median operator does not reach it, and the modal operator is not in the field long enough to find out.

### 3.3 What the curriculum should report

- Median income at year 1, year 3, year 5 conditional on still being in the field.
- Year-by-year attrition rate.
- The income required to **cover living costs** in the relevant geography — this is the relevant break-even, not the income at the top of the firm's bracket.
- The P99 only as context for the *ceiling*, not as an aspirational expected value.

---

## 4 · The Top-1%-claim audit

Every named operator in `top-performers.md` who is called "top 1%" carries a tag. The pattern across the dossier:

- **Serhant:** "Top 1% NYC broker" — `verified-secondhand` via REAL Trends; the comparator is "all NYC brokers" which is the 20–30% survivor pool.
- **Joshua Smith:** "Top 1% Realtor in the U.S." — `verified-secondhand` via WSJ / REAL Trends "America's Best"; methodology is volume-based and skews toward team-aggregated production.
- **Joe Verde, David Lewis, Tom Hegna, Russell Brunson:** "top producer" or "top closer" claims of the form X-million-in-sales — almost all `self-reported-untraceable`; comparator population unnamed.
- **Belfort:** firm-level production `verified-public-record`; personal close-rate claim `self-reported-untraceable` and contaminated by the fraud finding.
- **Feldman:** "more life insurance than any individual agent in history" `verified-secondhand` via LIMRA / industry retrospectives; the comparator population (all life-insurance agents in his era) is well-defined.
- **MDRT Top of the Table:** the only renewable, gate-kept top-tier in the dossier — `verified-public-record`.

**General rule for curriculum copy:** the phrase "top 1%" appears with its comparator population, or it does not appear. *"Top 1% of NYC residential brokers"* is admissible; *"top 1% closer"* (no comparator) is not.

---

## 5 · Implications for curriculum design

1. **Selection precedes skill.** A T3 curriculum that doesn't teach the operator to evaluate the comp plan, the firm, and the cohort attrition rate before signing has misallocated the operator's effort. Layer-7 (selection) is **first**, not last.
2. **The "top performer" pattern set is conditioned on survival.** The patterns in `patterns.md` describe what the survivors do; the failures in `failure-modes.md` describe how they got to be survivors. Both files are required reading; either one alone is misleading.
3. **Income reporting in curriculum copy is bimodal — median and P99 — never just P99.** Trainer-bio copy is the wrong template.

---

## Cross-reference

- For the operators whose claims these data audit: `top-performers.md`.
- For the failure modes the comp structures generate (#2 burnout, #3 compliance, #9 comp-plan misread): `failure-modes.md`.
- For the data gaps that block better numbers: `gaps.md`.

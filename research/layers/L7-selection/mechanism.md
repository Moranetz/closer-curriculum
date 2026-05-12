# L7 — Selection · Mechanism Decomposition

> Layer 7 is the choice of context: which product, which buyer segment, which comp plan, which manager, which era, which seat. The layer's hard premise is that top-decile skill in a bottom-decile context predictably underperforms median skill in a top-decile context — and that this fact is systematically under-taught because the field's pedagogy is written by survivors of good contexts.

**Owner:** L7 research agent · **Date:** 2026-05-12 · **Status:** v0.1 draft, pre-extraction. Primitives below are stated in their literal mechanism vocabulary, not their practitioner-folklore vocabulary.

---

## 0 · Hard premise

Income from sales is a product of (skill × context). The field publishes intensively on the first factor and almost not at all on the second. This is a publication-selection effect: a career-ending bad-context story is private; a top-rep-in-good-context story is a book. Layer 7 exists because the curriculum will be epistemically dishonest if it inherits the field's silence on context.

The operative quantitative claim — to be re-verified against extracts before propagation — is that observed earnings variance among individually-competent reps in commercial sales is *at least as well-explained* by selection-effect primitives below as by individual-skill primitives in L4–L6. Lazear 2000's Safelite study attributes ~50% of an observed productivity gain to selection (`lazear-2000-performance-pay`); Larkin 2014 finds firm-level revenue distortion from comp-plan structure alone (`larkin-2014-spi`); manager-effect studies (`lopez-hopkins-2017-coaching`) attribute 40–60% of within-firm rep variance to direct-manager coaching. These are corroborating but non-identical magnitudes; the curriculum claim is *directional* (selection effects are first-order) not numeric (a specific %), pending Atlas-style aggregation.

---

## 1 · The seven primitives

The decomposition below is the named-primitive set for Layer 7. Each primitive carries a definition, a mechanism, a list of cross-confirming sources (placeholder IDs to be resolved at extraction time), and a competence threshold. Interactions across primitives are listed in §2; failure modes are catalogued separately in `failure-modes.md`.

---

### L7-1 · COMP-PLAN-DISTORTION

**Definition.** A rep's observed selling behavior is the behavior the comp plan paid for. Holding skill constant, changing the plan changes the behavior in the direction of the plan's gradient, with a magnitude proportional to the plan's accelerator slope and the pay-mix ratio (base:variable).

**Literal mechanism.** Operant conditioning on a schedule of variable monetary reinforcement, with reinforcement contingencies set by the plan (quota line, accelerator kink, cliff, clawback, recoverable draw, SPIFF, MBO weight, deal-stage weight). Behavior gravitates toward whichever activity has the highest expected dollars per unit time on the current plan, regardless of whether that activity correlates with customer outcomes.

**Sub-mechanisms.**
- *Quota-kink bunching* (Oyer 1998 / `oyer-2000-comp-bunching`): close-dates cluster on the high-payout side of accelerator boundaries.
- *Effort allocation under multi-product comp* (Larkin 2014 / `larkin-2014-spi`): reps over-weight the highest-commission product even when customer fit is lower; firm-level revenue loss is non-trivial.
- *Clawback aversion* (DiMisa 2015 / `dimisa-2015-comp-plans`): reps under-sell to high-churn-risk accounts when clawback is active, even when the deal would be positive-NPV for the firm.
- *Pay-mix-induced risk aversion* (`pavilion-bowery-2024-comp`): high-variable comp plans select reps with higher loss-tolerance and produce more aggressive close behaviors; high-base plans select for retention.

**Competence threshold.** Operator can, given a written comp plan, predict the three behaviors it most strongly incentivizes and the two it most strongly *deselects*, and back-test the prediction against the firm's own pipeline shape over one quota period. Peer review: two operators with reading access to the plan and the pipeline agree on top-three behaviors.

**Cross-confirming sources.** `lazear-2000-performance-pay`, `oyer-2000-comp-bunching`, `larkin-2014-spi`, `dimisa-2015-comp-plans`, `roberge-2015`, `pavilion-bowery-2024-comp`.

**Selection-effect tags carried by claims about this primitive.** `confounded-by-comp-plan` (definitionally; this primitive *is* the confound), `industry-specific` on transfer, `era-specific` on transfer.

---

### L7-2 · ICP-FIT

**Definition.** The match between a rep's seat (product + buyer segment + price band + sales motion) and the firm's actual repeatable winning buyer profile. Bad ICP fit produces the symptom *"the deals are hard"* which is then commonly mis-attributed to rep skill.

**Literal mechanism.** A firm has a *latent* high-conversion buyer profile (true ICP) and a *stated* buyer profile (marketing-ICP). A rep's territory or book is some draw from a distribution that is sometimes the true ICP and sometimes the marketing-ICP. Conversion rate is dominated by which draw the rep got; rep effort modulates rather than determines it. Misattribution is the default because the rep, the manager, and the firm all have incentive to attribute outcomes to skill (rep effort) rather than context (territory draw).

**Sub-mechanisms.**
- *Marketing-ICP vs. true-ICP drift* (Moore 1991 / `moore-1991-crossing-chasm`): early-stage firms publish a wider ICP than they convert; reps inherit the wider one.
- *Qualification frameworks as ICP instruments* (MEDDPICC canon / `meddpicc-canon`): named criteria force the rep to detect ICP-misfit early and disqualify, *if* the firm honors the disqualification.
- *Reverse-causation pitfall* (`forrester-2024-b2b-buyer`, `gartner-2024-b2b-buying`): top reps appear to convert better because they were assigned the better ICP draws (territory selection upstream of skill measurement).

**Competence threshold.** Operator can, given the firm's win-loss data over the trailing four quarters, name the three ICP attributes that most discriminate won from lost deals, and identify which of those attributes their own current territory over-indexes or under-indexes on. Peer review: a second operator independently arrives at the same top-three.

**Cross-confirming sources.** `moore-1991-crossing-chasm`, `meddpicc-canon`, `roberge-2015`, `forrester-2024-b2b-buyer`, `gartner-2024-b2b-buying`, `cranney-2020-sales-leadership`.

**Selection-effect tags.** `reverse-causation-candidate` (top-rep / good-territory confound), `confounded-by-product-fit`, `industry-specific`.

---

### L7-3 · MARKET-TIMING

**Definition.** The era-dependence of a sales context. A given product + ICP + comp plan can be a top-decile seat in year T and a bottom-decile seat in year T+3 with no change in rep skill. The era-effect is the largest single source of "the dying-segment top rep" failure mode.

**Literal mechanism.** Sales conversion is a function of buyer-side urgency, budget availability, and competitive density. All three are macro variables modulated by adoption curves (Moore), funding environment (`lemkin-saastr-comp-essays`), and category-replacement waves (e.g., on-prem→SaaS, SaaS→AI-native). A rep is a price-taker on era variables; success in era T does not transfer to era T+3 if the rep stays in the same seat while the wave moves.

**Sub-mechanisms.**
- *Adoption-curve segment shifts* (Moore 1991): bowling-alley, tornado, Main Street each select for different rep behaviors.
- *Funding-cycle conversion-rate shifts* (`lemkin-saastr-comp-essays`, `firstround-review-sales-essays`): conversion in 2021 SaaS is not conversion in 2023 SaaS, holding the rep constant.
- *Category replacement* (`moore-1991-crossing-chasm`): a top rep at a category-loser is in a bottom-decile seat regardless of skill.

**Competence threshold.** Operator can, for their current category, name the adoption-curve stage with evidence (NPV-positive cohorts, ARR growth deceleration trajectory, funding-round size trend in adjacent comparable firms) and predict the directional change in win rate and ACV over the next 18 months. Peer review: a domain-knowledgeable second operator agrees on the adoption stage and the directional change.

**Cross-confirming sources.** `moore-1991-crossing-chasm`, `lemkin-saastr-comp-essays`, `firstround-review-sales-essays`, `forrester-2024-b2b-buyer`, `repvue-2025-state-of-sales` (cohort-year quota-attainment trend lines).

**Selection-effect tags.** `era-specific` (definitional), `industry-specific`, `publication-bias-candidate` (era-winners get written about; era-losers don't).

---

### L7-4 · MANAGER-COACHING-DELTA

**Definition.** A first-line sales manager's coaching style, deal-review cadence, and pipeline-call quality contribute a non-trivial fraction of within-firm rep performance variance — large enough that *the same rep* under two different managers can produce two different quartile outcomes.

**Literal mechanism.** Manager coaching modulates rep behavior through (a) deal-review feedback loops that update the rep's L4–L5 priors weekly, (b) pipeline-discipline norms that prevent late-stage surprises, (c) protection from internal politics (squashed deals, deal-desk friction), and (d) access to internal resources (SE time, exec sponsorship). All four channels are manager-specific and largely invisible to outside observers.

**Sub-mechanisms.**
- *Deal-review feedback intensity* (`lopez-hopkins-2017-coaching`): reps under managers who run weekly deep deal-reviews show measurably faster within-cohort improvement.
- *Pipeline-discipline norms* (`roberge-2015`): manager-level enforcement of stage-exit criteria reduces end-of-quarter surprise rate.
- *Air-cover and resource arbitration* (`firstround-review-sales-essays`): unmeasured in most studies, named in practitioner accounts as the largest manager-specific lever for enterprise reps.

**Competence threshold.** Operator can name three observable behaviors of a sales manager during an interview cycle that predict coaching-delta direction (deal-review cadence, willingness to lose deals in coaching sessions, named-rep success transferring to next role). Peer review: a second operator who interviews the same manager independently scores the three behaviors with agreement.

**Cross-confirming sources.** `lopez-hopkins-2017-coaching`, `roberge-2015`, `firstround-review-sales-essays`, `goldsmith-2007-wgyh`.

**Selection-effect tags.** `confounded-by-manager` (definitionally), `reverse-causation-candidate` (good managers attract good reps; good reps perform; manager gets credit).

---

### L7-5 · TERRITORY-LUCK

**Definition.** The realized draw of accounts assigned to a rep, conditional on the firm's territory-design and account-routing rules. A non-trivial fraction of inter-rep performance variance within a single team is attributable to territory-draw rather than rep behavior.

**Literal mechanism.** Territories are partitioned along geography, account size, vertical, or named-account lists. The partition rule plus the realized distribution of *triggered* buying events (M&A, leadership turnover, regulatory deadlines, funding events) inside each partition produce highly unequal opportunity sets. The rep with a territory containing a $20M expansion-ready account has a structurally higher OTE-attainment ceiling than the rep next to them, holding skill constant.

**Sub-mechanisms.**
- *Account-list inequality* (`zs-associates-various`): industry whitepapers note that the top decile of accounts in most enterprise books contribute >40% of bookings; whoever owns those accounts wins the year.
- *Triggered-event randomness*: M&A, exec changes, regulatory events arrive on a Poisson-like schedule that the rep does not control.
- *Routing-rule artifacts* (`roberge-2015`): round-robin vs. capacity-based routing produces systematically different territory qualities at the cohort level.

**Competence threshold.** Operator can, given the firm's territory-routing rules and the seven-quarter trailing data, compute the inter-territory variance in opportunity count and ACV-weighted opportunity value, and locate their own territory in that distribution. Peer review: a second operator independently arrives at within ±1 quartile.

**Cross-confirming sources.** `zs-associates-various`, `roberge-2015`, `dimisa-2015-comp-plans`, `bridge-group-2024-saas-aesdr`.

**Selection-effect tags.** `reverse-causation-candidate`, `confounded-by-comp-plan` (territory and plan jointly produce realized OTE).

---

### L7-6 · RAMP-AND-TENURE-RISK

**Definition.** The probability-weighted expected value of a sales seat depends on (a) ramp time to productivity, (b) probability of completing ramp before involuntary exit, and (c) expected tenure beyond ramp. A high-OTE seat with a 12-month ramp and a 14-month median tenure is a worse seat than a moderate-OTE seat with a 6-month ramp and 36-month median tenure, even though the first looks better on a comp-plan page.

**Literal mechanism.** Ramp time is the period in which a rep produces below-quota output while the firm pays full base + draw. Median tenure is the censored survival time of reps in seat. A seat's *expected lifetime earnings* is the integral of (probability-of-being-employed × realized OTE) over the rep's career horizon. Watkins 2013 frames the first 90 days as the period in which onboarding signals to the firm (and to the rep) whether the seat will survive; failed onboarding produces involuntary exit before the seat's OTE potential is realized.

**Sub-mechanisms.**
- *Watkins's transition traps* (`watkins-2013-first-90-days`): seven transition failure modes that predict involuntary exit; named primitives transfer directly to sales onboarding.
- *Ramp-time distribution* (`bridge-group-2024-saas-aesdr`): published median SaaS AE ramp times have crept from ~3 months in 2014 to ~6 months in 2023; cohort-year matters.
- *Tenure half-life* (`repvue-2025-state-of-sales`, `bridge-group-2024-saas-aesdr`): AE median tenure inside SaaS varies firm-to-firm from <18 months (high-attrition shops) to >40 months (steady-state firms). Selection effect: RepVue posters are skewed toward leavers, so distribution is biased low.

**Competence threshold.** Operator can, given a candidate seat, estimate ramp time and median tenure with named source for each estimate (firm's published numbers, peer Glassdoor reviews, RepVue ratings, interviewer disclosure) and produce a probability-weighted expected-earnings number that integrates both. Peer review: a second operator arrives at within ±20% of the same number.

**Cross-confirming sources.** `watkins-2013-first-90-days`, `bridge-group-2024-saas-aesdr`, `repvue-2025-state-of-sales`, `goldsmith-2007-wgyh`, `roberge-2015`.

**Selection-effect tags.** `self-selected-respondents` (RepVue / Glassdoor), `era-specific` (ramp times drift), `industry-specific`.

---

### L7-7 · EXIT-OPTION-VALUE

**Definition.** A sales seat's full economic value includes its option-value: the price at which the rep can exit *to a better seat* given the brand, network, and track record the current seat will produce. A seat with median in-role OTE but high exit-option-value (recognized brand, recognized manager, transferable named-logo deals) dominates a higher in-role OTE seat with no exit-option (no-name firm, manager nobody hires from, deal types that don't transfer).

**Literal mechanism.** Reps are repeat agents in a labor market with reputation and search frictions. The current seat produces (a) realized OTE flow + (b) reputation signal + (c) network density growth. Sources (b) and (c) compound the wage trajectory non-linearly. Selection effects in the field's writing make this primitive nearly invisible: the literature is written by people whose seats produced both flows, and they conflate them.

**Sub-mechanisms.**
- *Brand-as-credential* (`lemkin-saastr-comp-essays`, `firstround-review-sales-essays`): named-firm seats produce 1.3–2× recruiter inbound vs. equivalent OTE at no-name firms (practitioner color, not statistically established).
- *Manager-as-network-node* (`lopez-hopkins-2017-coaching`, `firstround-review-sales-essays`): managers who later become VPs at multiple firms preferentially hire their former reps; their reps inherit the network.
- *Deal-type transfer*: enterprise reps who closed Fortune 500 logos can credibly interview at firms selling to Fortune 500. Transactional reps cannot reverse-transfer.

**Competence threshold.** Operator can, for two candidate seats, articulate three observable exit-option differentials (brand recognition in the candidate's target next-seat market, manager's known placement record, deal-type transferability) and choose accordingly with named-source justification. Peer review: a second operator independently scores the same differentials.

**Cross-confirming sources.** `lemkin-saastr-comp-essays`, `firstround-review-sales-essays`, `goldsmith-2007-wgyh`, `cranney-2020-sales-leadership`, `taleb-2007-fooled-randomness` (vocabulary anchor).

**Selection-effect tags.** `survivorship-of-bestseller` (writers were survivors of high-exit-option seats), `author-survivorship`, `era-specific`.

---

## 2 · Interactions across primitives

The primitives are not independent. The largest practical errors at L7 are the result of interaction effects:

- **COMP-PLAN-DISTORTION × ICP-FIT.** A plan that pays the same on all deals produces ICP-drift toward the easiest-to-close buyers, regardless of LTV. A plan with explicit ICP-weighted multipliers re-anchors behavior. The two primitives jointly determine which deals get worked, not separately.
- **MARKET-TIMING × TERRITORY-LUCK.** A late-stage adoption-curve product in a high-density vertical means *every* territory in that vertical is structurally weaker. Territory-luck variance shrinks; era-effect dominates.
- **MANAGER-COACHING-DELTA × RAMP-AND-TENURE-RISK.** Manager coaching is the dominant determinant of whether a rep completes ramp. Choosing a seat is choosing a manager more than a comp plan.
- **EXIT-OPTION-VALUE × MARKET-TIMING.** A seat at a category-loser produces a degrading brand signal: the same logo on a resume in year T is an asset and in year T+3 is a liability.
- **COMP-PLAN-DISTORTION × MANAGER-COACHING-DELTA.** Managers who coach against the plan's incentives (e.g., enforce qualification discipline when the plan rewards volume) produce reps who outperform peer cohorts but burn out faster (the manager's protection masks plan-rep misalignment until manager rotates).

The curriculum's L7 stage explicitly teaches the *interaction-level* reasoning, not the per-primitive reasoning. Per-primitive reasoning is a prerequisite, not the competence target.

---

## 3 · What L7 is *not*

Pre-registered exclusions, to prevent scope creep:

- **Not negotiation tactics.** Tactic-level moves are L4. Selection-level moves are L7. A great calibrated question used in the wrong seat still produces bottom-quartile outcomes.
- **Not pipeline mathematics.** Forecast accuracy and pipeline coverage are L6. Choosing a firm whose pipeline math is favorable is L7.
- **Not personal motivation.** A rep choosing a bad seat for psychological reasons (familiarity, manager loyalty, sunk cost) is a Layer-2 self-model failure manifesting at Layer 7. The L7 mechanism is the seat's properties; the L2 failure is the choice.
- **Not generic career advice.** Watkins and Goldsmith are imported as substrate because their primitives operationalize cleanly into sales; the rest of the career-advice literature is excluded for being motivation-only.

---

## 4 · Open mechanism questions

To be carried into extraction records' §6 (open questions):

1. **What fraction of observed rep-income variance in commercial sales is attributable to selection vs. skill?** The Atlas has no clean answer; comp-plan corpora are proprietary; Lazear's 50/50 split is industry-specific and era-specific. Curriculum should refuse to publish a number until aggregation is possible.
2. **Is MANAGER-COACHING-DELTA causal or selection?** Good managers attract good reps. Disentangling requires within-rep manager-switch designs, rarely published.
3. **Does EXIT-OPTION-VALUE compound super-linearly with seat-tenure?** Folklore says yes; data unclear.
4. **What is the half-life of an era-specific seat?** When does a "top SaaS seat 2021" become a "median seat 2024"?
5. **How does AI-native sales workflow change ramp-time distributions?** Bridge Group data lags the question.

---

## 5 · Cross-reference

- `research/layers/L7-selection/failure-modes.md` — the 13 modes downstream of these primitives.
- `research/layers/L7-selection/bibliography.md` — ranked source list.
- `research/layers/L6-system/` — pipeline-math primitives that the rep selects *into*, not the rep selects *for*.
- `research/tracks/T1-enterprise/selection-data.md` (forthcoming) — track-specific instantiation of L7 primitives.
- `~/Developer/closing-evidence-atlas/PROTOCOL.md` — Atlas discipline this layer inherits.

# Persona Library — v0.1

> 15 personas across the 5 primary tracks. Each persona is a structured buyer-model for `closer-sparring` and curriculum Stage 4–6 drills. The schema was written before the personas. Drill harness target.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Phase B v0.1. Phase B target was 30; v0.1 ships 15 — half the persona library. Remaining 15 in Phase B follow-up.

---

## 0 · Persona schema

Every persona has these structured fields. The schema is what makes them drillable (the L3 other-model primitives compute against persona records, not against unstructured prose).

```yaml
persona_id: kebab-case
track: T1 | T2 | T3 | T4 | T5
role: stated job title
seniority: IC | manager | director | VP | C-level | founder
buying_authority: economic | technical | user | champion | mobilizer | blocker | unclear
spend_authority_threshold: dollar amount they can sign without escalation (if any)
firing_criteria: 2–3 things this role gets fired for if the deal fails
decision_criteria_stated: what they say they need (the visible part)
decision_criteria_hidden: what actually decides their buy (often different)
appraisal: positive | neutral | negative on the operator's category
valence: -3 to +3 starting affect toward sellers in general
certainty: 0 (open) to 5 (fixed-mind) — how movable their position is
agency: 0 (delegated) to 5 (fully autonomous) — how much they can actually move
persuasion_knowledge: low | medium | high — how well they detect technique deployment
status_posture: dominant | prestige-driven | submissive | rotating
readability: low | medium | high — Ickes-paradigm dyadic readability
typical_objections: list of 3–5 they raise
contraindicated_techniques: Atlas taxonomy_ids that backfire with this persona
likely_responsive_techniques: Atlas taxonomy_ids that work
narrative_arc: how a typical 30-min discovery moves with this persona
hidden_curve_ball: the surprise the operator should be prepared for
```

Personas are **not** prose character sketches. They are tagged decision-models. Drills compute against the tags.

---

## 1 · T1 — Enterprise

### Persona `t1-economic-buyer-cfo`

```yaml
persona_id: t1-economic-buyer-cfo
track: T1
role: CFO at $200M-$1B revenue SaaS company
seniority: C-level
buying_authority: economic
spend_authority_threshold: $500K with board notification; $5M with board approval
firing_criteria:
  - Approved purchase that produced negative ROI > 12 months
  - Compliance breach traceable to vendor relationship
  - Failed budget — board lost confidence in forecast accuracy
decision_criteria_stated: ROI, security/compliance, references
decision_criteria_hidden: career-protection: would this purchase be defensible to the board if it goes wrong?
appraisal: neutral
valence: -1
certainty: 3
agency: 4
persuasion_knowledge: high
status_posture: prestige-driven
readability: medium
typical_objections:
  - Procurement / legal / security review timeline
  - ROI proof from comparable peer
  - Multi-year commitment risk
  - Implementation cost beyond license
contraindicated_techniques: [scarcity (manufactured), takeaway, lowball, sharp-angle]
likely_responsive_techniques: [calibrated-question, social-proof (named-peers), authority (specific not titular), summary-close, mutual-close-plan]
narrative_arc: opens guarded → softens on peer-data → procurement-objection mid-flow → commits to next-step only if MAP exists
hidden_curve_ball: revealed late in cycle that procurement requires 90-day review the operator hadn't priced in
```

### Persona `t1-champion-vp-eng`

```yaml
persona_id: t1-champion-vp-eng
track: T1
role: VP Engineering at growth-stage SaaS
seniority: VP
buying_authority: champion (likely; spend-authority test reveals truth)
spend_authority_threshold: $50K direct; bigger requires CFO sign-off
firing_criteria:
  - Engineering velocity drops on a vendor he selected
  - Security incident traceable to his vendor pick
decision_criteria_stated: technical fit, team buy-in, integration cost
decision_criteria_hidden: personal reputation if the tool either fails or succeeds; preference for tools that make HIM look good to the CTO
appraisal: positive
valence: +1
certainty: 2
agency: 3
persuasion_knowledge: medium
status_posture: prestige-driven
readability: high
typical_objections:
  - Will my team actually use this
  - Integration timeline
  - Cost vs. build-in-house
  - Vendor lock-in
contraindicated_techniques: [authority (titular), assumptive, sharp-angle]
likely_responsive_techniques: [calibrated-question, summary-close, multi-threading, spin-implication, accusation-audit]
narrative_arc: warm-open → digs into technical details → reveals he's already evaluating 2 competitors → wants to be the smart one introducing the tool → blocks if seller goes above his head without alignment
hidden_curve_ball: he has a side-project with one of your competitors that he hasn't disclosed
```

### Persona `t1-blocker-it-security`

```yaml
persona_id: t1-blocker-it-security
track: T1
role: Director of IT Security / CISO direct-report
seniority: director
buying_authority: blocker
spend_authority_threshold: $0 — can only veto
firing_criteria:
  - Approved vendor that caused breach
  - Approved vendor that failed audit
decision_criteria_stated: SOC2, encryption, data residency, BAA terms
decision_criteria_hidden: minimum-risk default is "no" — operator needs to give him a defensible reason to say yes
appraisal: negative
valence: -2
certainty: 4
agency: 4 (within their scope)
persuasion_knowledge: high
status_posture: dominant
readability: low
typical_objections:
  - Where is data stored
  - Subprocessor list
  - Penetration test history
  - Breach notification process
contraindicated_techniques: [scarcity, takeaway, social-proof (generic), reciprocity]
likely_responsive_techniques: [accusation-audit, calibrated-question, authority (specific certifications named), concrete-construal]
narrative_arc: opens skeptical → grills on documentation → either yes-with-conditions or hard-no → rarely warms
hidden_curve_ball: they had a previous bad experience with a vendor in your category that nobody mentioned
```

---

## 2 · T2 — Founder-led

### Persona `t2-founder-pre-product-market-fit`

```yaml
persona_id: t2-founder-pre-product-market-fit
track: T2
role: Solo founder, ~6 months in, pre-Seed or Seed
seniority: founder
buying_authority: economic (own money, often)
spend_authority_threshold: $5K painful; $20K dealbreaker
firing_criteria: none (own company)
decision_criteria_stated: does this help me find PMF
decision_criteria_hidden: am I being sold to by someone who treats me as a $4K target or as a future $4M customer
appraisal: positive (eager to learn)
valence: +1
certainty: 1
agency: 5
persuasion_knowledge: medium
status_posture: rotating
readability: high
typical_objections:
  - Budget
  - Premature optimization
  - Build-vs-buy
contraindicated_techniques: [extreme-anchor, takeaway, lowball, sharp-angle]
likely_responsive_techniques: [calibrated-question, reciprocity (genuine help offered), social-proof (other founders named), spin-need-payoff]
narrative_arc: warm-open → discloses messy state → wants tactical help → buys if path-to-PMF is plausible
hidden_curve_ball: has Stripe / Notion-level reference customers in network if treated well; will refer you forever if first deal works
```

### Persona `t2-buyer-from-founder`

```yaml
persona_id: t2-buyer-from-founder
track: T2
role: VP of Ops at growth-stage startup; the operator's first ~20-employee customer
seniority: VP
buying_authority: economic + champion
spend_authority_threshold: $10K direct; $50K with CEO consultation
firing_criteria:
  - Vendor failure that costs CEO time
  - Tool that doesn't ship a stated capability
decision_criteria_stated: features X, Y, Z; price
decision_criteria_hidden: trust in this specific founder + speed of response when something breaks
appraisal: neutral
valence: 0
certainty: 2
agency: 4
persuasion_knowledge: medium
status_posture: prestige-driven (in front of CEO)
readability: high
typical_objections:
  - Founder will get distracted by next thing
  - Tool will be unsupported in 12 months
  - Roadmap mismatch
contraindicated_techniques: [assumptive, scarcity (manufactured), authority (false expertise)]
likely_responsive_techniques: [calibrated-question, accusation-audit, summary-close, mutual-close-plan, reciprocity]
narrative_arc: testing-the-founder mode → softens on direct, honest answers → buys with explicit guarantee-shape
hidden_curve_ball: their CEO has a side-channel relationship with one of your investors
```

### Persona `t2-pricing-skeptic-friend`

```yaml
persona_id: t2-pricing-skeptic-friend
track: T2
role: Friend / network contact who has been "interested" for months
seniority: varies
buying_authority: economic (small)
spend_authority_threshold: $200 / mo subscription tier
firing_criteria: none
decision_criteria_stated: price, feature parity with alternative
decision_criteria_hidden: not actually planning to buy; using "interest" to maintain relationship without commitment
appraisal: positive (toward operator personally)
valence: +2
certainty: 4
agency: 5
persuasion_knowledge: low
status_posture: submissive (to operator)
readability: medium
typical_objections:
  - Pricing
  - Comparison to free alternative
  - Timing
contraindicated_techniques: [reciprocity (over-leveraged friendship), assumptive, scarcity]
likely_responsive_techniques: [accusation-audit ("you may not actually need this"), takeaway (gentle), calibrated-question on actual use case]
narrative_arc: warm-open → soft "yes" with timing pushback → never closes → drains operator pipeline
hidden_curve_ball: they will buy IF and only IF you stop trying to close them
```

---

## 3 · T3 — Transactional

### Persona `t3-real-estate-first-time-buyer`

```yaml
persona_id: t3-real-estate-first-time-buyer
track: T3
role: First-time home buyer, dual-income couple, household income $180-$250K
seniority: n/a
buying_authority: economic (joint)
spend_authority_threshold: $800K typical, but tied to bank pre-approval
firing_criteria: n/a (consumer)
decision_criteria_stated: neighborhood, square footage, schools, price
decision_criteria_hidden: which one of the couple is the actual decision driver + their unspoken concern (often: financial fear of overextending)
appraisal: neutral-suspicious of brokers
valence: -1
certainty: 2
agency: 3 (constrained by bank, joint-decision)
persuasion_knowledge: medium (HGTV-tier literacy)
status_posture: rotating
readability: medium (in-person better than email)
typical_objections:
  - Price above pre-approval
  - Inspection findings
  - Closing-cost surprises
  - One partner wants it, other doesn't
contraindicated_techniques: [lowball, sharp-angle, manipulative scarcity, fake-multiple-offers]
likely_responsive_techniques: [calibrated-question, labeling, concrete-construal, social-proof (genuine comparable sales), reciprocity (genuine help, not closing pressure)]
narrative_arc: starts cautious → identifies which partner leads → softens on price-anchored honesty → closes when both partners see same value
hidden_curve_ball: one of the couple has been burned by a previous broker; if technique-density is detected, deal dies
```

### Persona `t3-insurance-life-prospect`

```yaml
persona_id: t3-insurance-life-prospect
track: T3
role: 38-year-old new parent considering term life insurance
seniority: n/a
buying_authority: economic
spend_authority_threshold: $50–$150 / mo premium
firing_criteria: n/a
decision_criteria_stated: coverage amount, premium, company financial rating
decision_criteria_hidden: trust that this won't be sold-then-abandoned; emotional confront with their own mortality
appraisal: negative (insurance industry priors)
valence: -2
certainty: 1 (paralyzed, not certain)
agency: 4
persuasion_knowledge: low-medium
status_posture: submissive (in domain)
readability: low (does not articulate the mortality-concern)
typical_objections:
  - Premium cost
  - "I'll do it later"
  - Don't trust insurance companies
  - Spouse hasn't agreed yet
contraindicated_techniques: [fear-appeal (heavy), assumptive, scarcity, manufactured urgency]
likely_responsive_techniques: [calibrated-question (gentle on mortality), labeling, concrete-construal (specific dollar futures), reciprocity (free needs-analysis), social-proof (peer-stage life buys)]
narrative_arc: avoidant-open → softens on labeled fear → wants to "think about it" → closes only if a 7-day soft-touch follow-up exists
hidden_curve_ball: their parent recently died; this is more emotional than they're signaling
```

### Persona `t3-auto-floor-traffic`

```yaml
persona_id: t3-auto-floor-traffic
track: T3
role: Couple shopping for a used SUV on a Saturday
seniority: n/a
buying_authority: economic
spend_authority_threshold: $30–45K trade-in adjusted
firing_criteria: n/a
decision_criteria_stated: model, price, mileage, color
decision_criteria_hidden: today-vs-next-weekend velocity; whether they feel pressured (they hate pressure)
appraisal: extremely negative (used-car-salesman priors)
valence: -3
certainty: 3 (preferred model identified) / 1 (price flex unclear)
agency: 4
persuasion_knowledge: high (consumer-bargaining literacy)
status_posture: dominant (in showroom)
readability: medium
typical_objections:
  - "Just looking"
  - Price too high
  - "Need to think about it"
  - Trade-in undervalued
contraindicated_techniques: [lowball (fatal), sharp-angle, assumptive, fake-discount-anchoring, scarcity (manufactured)]
likely_responsive_techniques: [accusation-audit (the technique Voss invented for this exact persona), reciprocity (small honest gesture), calibrated-question, takeaway (genuine)]
narrative_arc: hostile-open → softens on first honest acknowledgment of game ("you came in expecting a pressure pitch — here's what we'll actually do") → bargains hard → closes if respected
hidden_curve_ball: they ARE buying today (Saturday plans), but will leave at any pressure cue
```

---

## 4 · T4 — Negotiator

### Persona `t4-procurement-specialist`

```yaml
persona_id: t4-procurement-specialist
track: T4
role: Senior procurement specialist at Fortune 500
seniority: senior IC
buying_authority: gate-keeper / negotiator
spend_authority_threshold: $0 (recommends; doesn't sign)
firing_criteria:
  - Approved contract terms unfavorable on audit
  - Allowed vendor to extract concessions a competitor wouldn't have
decision_criteria_stated: contract terms, total cost of ownership, SLA, term
decision_criteria_hidden: cost-savings number reported to their boss; their personal performance metric
appraisal: neutral-adversarial
valence: -1
certainty: 4
agency: 4 (within scope)
persuasion_knowledge: very high
status_posture: dominant
readability: low (trained to be unreadable)
typical_objections:
  - Pricing benchmarks vs. peer vendors
  - Multi-year discount
  - SLA penalties
  - Out-clauses
contraindicated_techniques: [scarcity, takeaway, social-proof (generic), authority (titular), assumptive]
likely_responsive_techniques: [calibrated-question, extreme-anchor (with BATNA-grounded credibility), bracketing, accusation-audit, summary-close, mutual-close-plan]
narrative_arc: cold-open → grills on terms → grinds on price → closes only if a credible BATNA exists from operator side
hidden_curve_ball: they HAVE to close this quarter for their own performance metric, but won't reveal it
```

### Persona `t4-board-stakeholder-skeptic`

```yaml
persona_id: t4-board-stakeholder-skeptic
track: T4
role: Independent board director, finance background, sits on audit committee
seniority: board
buying_authority: blocker (can kill major commitments via board vote)
spend_authority_threshold: $0 (votes only)
firing_criteria: board reputational hit, governance failure
decision_criteria_stated: prudence, governance, fiduciary clarity
decision_criteria_hidden: how this decision reads in the proxy if it goes wrong
appraisal: negative-by-default
valence: -2
certainty: 4
agency: 3
persuasion_knowledge: very high
status_posture: prestige-driven
readability: medium
typical_objections:
  - Why this vendor vs. status quo
  - What's the dependency risk
  - What does the audit committee need to see
  - Reversibility of commitment
contraindicated_techniques: [scarcity, manufactured urgency, social-proof (generic), assumptive]
likely_responsive_techniques: [authority (specific certifications + audit history), accusation-audit (governance-risks named first), calibrated-question, principled-negotiation (Fisher-Ury)]
narrative_arc: cold-formal → softens on explicit governance-risk acknowledgment → wants written exit-clause → closes only if the audit committee story is pre-written
hidden_curve_ball: the company they previously sat on the board of had a vendor breach; reactivity high
```

### Persona `t4-labor-counterparty`

```yaml
persona_id: t4-labor-counterparty
track: T4
role: Union representative in a contract negotiation
seniority: experienced negotiator
buying_authority: counterparty
spend_authority_threshold: depends on union bylaws
firing_criteria: bringing back a contract worse than rank-and-file expectations
decision_criteria_stated: wages, benefits, work conditions
decision_criteria_hidden: ratification probability with their members
appraisal: adversarial by default
valence: -3
certainty: 4
agency: 3
persuasion_knowledge: very high (career negotiator)
status_posture: dominant
readability: medium (publicly performative; privately readable)
typical_objections:
  - Wage demands
  - Benefits cuts
  - Work-rule changes
  - Public-vs-private positioning
contraindicated_techniques: [extreme-anchor without BATNA, takeaway, sharp-angle, principled-without-pressure]
likely_responsive_techniques: [BATNA-first, principled negotiation (Fisher-Ury), labeling (genuine), accusation-audit, mutual-close-plan]
narrative_arc: public-posturing → private-conversational → grinds on specifics → closes if ratification-narrative survives
hidden_curve_ball: a faction within the union opposes any agreement; the counterparty has to manage them too
```

---

## 5 · T5 — Research-operator

### Persona `t5-keynote-buyer`

```yaml
persona_id: t5-keynote-buyer
track: T5
role: Head of Sales Enablement at $500M SaaS company; buys speakers / consultants / curricula
seniority: VP
buying_authority: economic
spend_authority_threshold: $50K direct; $200K with CRO sign-off
firing_criteria:
  - Speaker who flopped at the sales kickoff
  - Curriculum that produced no measurable rep-attainment change
decision_criteria_stated: relevance to current sales motion, peer references, format flexibility
decision_criteria_hidden: would the CRO endorse this speaker without flinching
appraisal: neutral (sees many pitches)
valence: 0
certainty: 3
agency: 4
persuasion_knowledge: very high
status_posture: prestige-driven
readability: medium
typical_objections:
  - Speaker not differentiated from canon
  - Methodology not proven in their motion
  - Cost vs. alternative
  - Format issues
contraindicated_techniques: [scarcity (manufactured), social-proof (generic), authority (titular)]
likely_responsive_techniques: [calibrated-question, social-proof (specific peer companies named), summary-close, mutual-close-plan, authority (specific methodology citations)]
narrative_arc: bored-open → softens on specific methodology citations not heard before → grills on outcome data → closes if Marion-style empirical-rigor positioning lands
hidden_curve_ball: they bought a similar product from a competitor 6 months ago that under-delivered; they're once-bitten
```

### Persona `t5-podcast-host-curator`

```yaml
persona_id: t5-podcast-host-curator
track: T5
role: Host of a top-10 sales podcast
seniority: independent operator
buying_authority: not a buyer (gatekeeper to audience)
spend_authority_threshold: 0
firing_criteria: episode that produces audience pushback
decision_criteria_stated: novelty of guest, audience fit, willingness to be controversial
decision_criteria_hidden: will the guest produce a clip that goes viral on LinkedIn
appraisal: neutral
valence: 0
certainty: 2
agency: 5
persuasion_knowledge: very high
status_posture: rotating
readability: high (extroverted)
typical_objections:
  - "Already covered this topic"
  - "Audience won't engage"
  - "Schedule"
contraindicated_techniques: [scarcity, assumptive, authority (titular)]
likely_responsive_techniques: [calibrated-question, accusation-audit, reciprocity (audience-value-offered upfront), social-proof (named peer audiences engaged)]
narrative_arc: warm-open → tests guest's hook → either books or politely declines → closes on clip-potential
hidden_curve_ball: their last guest was a competitor; sequencing matters
```

### Persona `t5-fellow-author-positioning`

```yaml
persona_id: t5-fellow-author-positioning
track: T5
role: Established sales author considering co-authoring / endorsing
seniority: peer
buying_authority: not a buyer (peer)
spend_authority_threshold: 0 (endorsement / blurb / foreword)
firing_criteria: endorsing book that flopped
decision_criteria_stated: quality of work, alignment with own thesis
decision_criteria_hidden: does this make me look smarter, or compete with my book
appraisal: protective-suspicious
valence: -1
certainty: 3
agency: 5
persuasion_knowledge: very high
status_posture: prestige-driven
readability: medium
typical_objections:
  - Methodology overlap with their own work
  - Conflicting-thesis risk
  - Time
contraindicated_techniques: [authority (titular — they ARE authority), social-proof (generic), reciprocity (transparent transactional)]
likely_responsive_techniques: [calibrated-question on their own work, summary-close that positions both as complementary, status-posture (treating them as peer not customer), accusation-audit (acknowledging endorsement-fatigue first)]
narrative_arc: defensive-open → softens on genuine engagement with their work → tests for thesis-conflict → endorses if no overlap, declines if competition
hidden_curve_ball: they have a new book coming out 6 months from now; timing matters
```

---

## 6 · How to use this library

- **Stage 4 drills:** student selects one persona per drill session; deploys named Atlas technique; reviewer scores against persona's contraindicated/responsive lists.
- **Stage 5 drills:** multi-call simulations against a persona; persona's hidden criteria revealed post-call.
- **Stage 6 deployment:** student doesn't drill against personas (they're in live data); but they map live buyers to closest persona for L3 calibration.
- **`closer-sparring` integration:** these personas seed the agent's persona library. The schema is what the agent computes against.

## 7 · Gaps

- Phase B v0.1 ships 15 personas; methodology calls for 30. Phase B v0.2 ships 15 more — focus on under-represented archetypes: regulated-industries-buyer, federal-government-CO, international-B2B-procurement (cultural calibration), late-stage M&A counterparty, healthcare-clinical-buyer.
- Persona archetypes are based on the curriculum source-base + Marion's own indie operator experience. Inter-rater test: have a T1 + T4 operator review each persona for accuracy.
- "Hidden curve ball" field is highest-fidelity-when-real; some are speculative; flag.

## 8 · Cross-references

- `~/Developer/closer-curriculum/research/layers/L3-other-model/mechanism.md` — primitives these personas tag against.
- `~/Developer/closer-sparring/` — drill harness target.
- `~/Developer/closer-curriculum/curriculum/stage-4-technique-delivery/README.md` — primary drill target.

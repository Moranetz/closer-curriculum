# L3 — Other-Model · Mechanism

> What Layer 3 actually is, decomposed into named primitives. The seven layers' hard premise is that "reading the buyer" is not a vibe — it is a set of discrete inferences over a finite set of variables, each of which is independently trainable, independently testable, and independently measurable for accuracy.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Phase-A A2 deliverable. Cross-compatible with Persuasion-Max appraisal grammar.

---

## 0 · Hard premise

The buyer is not a target to be moved. The buyer is a system with internal state. Layer 3 is the seller's running model of that system. The model has variables. The variables have values. The values change in response to specific seller behaviors. *Selling competence at this layer = inferential accuracy on the variables, not warmth, not rapport, not relationship.*

The anti-folklore commitment of this layer is encoded in one finding: **perspective-taking instructions do not reliably improve inferential accuracy.** (Eyal, Steffel, & Epley 2018; 25 experiments; ~2,200 participants.) Telling a seller to "put yourself in the buyer's shoes" does not measurably improve their accuracy at predicting the buyer's state. What does improve accuracy: asking the buyer (*perspective-getting*) and matching the buyer's construal level (Eyal & Epley 2010). The L3 curriculum trains the verb, not the visualization.

This also handles the most common L3 anti-pattern in sales pedagogy: empathy-as-rapport. Galinsky et al. 2008 separated perspective-taking and empathy in negotiation. Perspective-taking improved value-claiming. Empathy did not. The two are not the same skill. The L3 curriculum trains the cognitive operation, not the warm feeling.

---

## 1 · The seven primitives

Each primitive is (a) a variable in the seller's buyer-model, (b) a measurable inferential dimension, (c) something the buyer's behavior gives evidence on, and (d) something the seller can be wrong about in a named way.

### 1.1 APPRAISAL-VECTOR

**Definition.** The buyer's running cognitive evaluation of the seller's offer, conversation, and persuasion attempt, decomposed into the appraisal dimensions inherited from Scherer 2009, Roseman 1996, Smith & Ellsworth 1985, and the Persuasion-Max compiler.

**Sub-variables** (cross-compatible with Persuasion-Max `appraisal_extractor.py`):

- **`valence`** — Is the offer / message hedonically positive or negative for the buyer right now? Range: -1 to +1.
- **`certainty`** — How confident is the buyer about what the offer is, what it does, what it costs, and whether it works? Range: low → high.
- **`agency`** — Does the buyer perceive themselves as the actor in the decision, or someone being acted on? (Self-agency vs. other-agency vs. situational.)
- **`coping potential`** — Does the buyer feel they have the resources, authority, and bandwidth to act on the offer? (Scherer's coping dimension; Roseman's control potential.)
- **`relevance`** — Does the offer connect to a goal the buyer is currently pursuing? (Pre-condition for any appraisal at all.)
- **`norm congruence`** — Does the offer fit how the buyer's role / org / industry says "this kind of decision" gets made?

**Why these six.** The appraisal-theory literature (Scherer; Roseman; Smith & Ellsworth) converges on a 4–7-dimensional structure. The Persuasion-Max engine picks four (valence / certainty / agency / coping). L3 adds two more (relevance, norm-congruence) because in commercial sales the *fit-to-current-goal* and *fit-to-role-norms* questions are load-bearing in ways pure-emotion appraisal theory under-weights.

**How the seller reads it.** Calibrated questions (Voss); SPIN's *Implication* and *Need-payoff* questions (Rackham); Gap Selling's literal/business/personal gap audit (Keenan); active-empathic listening's sensing → processing → responding loop (Bodie 2011). *Never* by projection (see §1.2 failure-mode pairing).

**Competence threshold.** ≥0.7 token-level agreement with an expert-tagged discovery transcript on the appraisal vector at each ~60-second window, and ≥0.6 binary agreement on directionality (improving vs. degrading) across a held-out call set.

---

### 1.2 PERSPECTIVE-GETTING vs. PERSPECTIVE-TAKING (the verb distinction)

**Definition.** Two different cognitive operations the seller can run to populate the appraisal vector.

- **Perspective-taking** — Internal simulation. "If I were the buyer, what would I think?" Eyal-Steffel-Epley 2018 finding: *does not reliably improve accuracy.* In ~2,200 participants across 25 studies, perspective-taking instructions produced inconsistent gains in inferential accuracy, often with effect sizes indistinguishable from zero and in some studies producing *worse* accuracy than control.

- **Perspective-getting** — External elicitation. Asking the buyer directly, listening, calibrating the question, watching for the next state-change. Same paper, opposite finding: *reliably improves accuracy.*

**Why this primitive exists at the layer level, not as a technique.** Perspective-getting is not a technique inside L3; it is the operating system L3 runs on. Every L4 technique that depends on L3 inputs (gap selling, MEDDPICC discovery, Voss calibrated questions, SPIN Implication) is a perspective-getting move with different surface vocabulary. A seller who runs L3 on perspective-taking has chosen the version of the layer that doesn't work.

**Competence threshold.** In a recorded discovery call, ≥70% of buyer-state inferences traceable to a question the seller asked (perspective-getting evidence) and ≤30% traceable to seller-internal simulation. Marked from the transcript.

---

### 1.3 STAKEHOLDER-GRAPH

**Definition.** The graph of named people in the buyer org who will touch this decision, with edges weighted by influence and labeled by role. Nodes are people; edges are influence; labels capture decision-role (economic buyer, technical buyer, user-buyer, mobilizer, blocker, coach).

**Hard premise (Gartner 2018; Adamson et al. 2015).** The enterprise buying group averages 6.8 people. A single-stakeholder model of the buyer is structurally insufficient *by construction* for any deal where the buying group exceeds one. Treating the deal as one person's appraisal vector is a category error.

**Sub-variables.**

- Node count (how many people we know about).
- Node *role-typing* (economic buyer / technical / user / mobilizer / blocker — MEDDPICC plus Challenger Customer's seven archetypes).
- Edge weights (who actually influences whom; usually different from the org chart).
- *Mobilizer presence* (Adamson et al.: "Mobilizers" are the only buyer-side archetype that reliably drives internal consensus; absence of an identified Mobilizer is a leading indicator of stall).
- Coverage gap (named nodes vs. estimated total — if the buying group is 6.8 and we've named 2, we have a 4-stakeholder blind spot).

**Competence threshold.** For any deal >2 weeks in cycle, ≥4 named nodes with role labels; ≥1 identified Mobilizer or an explicit "no-Mobilizer" flag; ≥1 named Blocker or an explicit absence-of-Blocker confidence statement.

---

### 1.4 FIRING-CRITERIA

**Definition.** For each named stakeholder in the STAKEHOLDER-GRAPH, what gets that person fired, demoted, sidelined, or career-blocked. Both formal (KPIs, OKRs, comp plans) and informal (political, reputational, identity).

**Why a separate primitive.** APPRAISAL-VECTOR captures the buyer's evaluation of *the offer.* FIRING-CRITERIA captures the buyer's evaluation of *themselves as the actor recommending this offer.* These are different variables. A buyer can think the offer is great (positive valence) and still kill it because the *recommendation* threatens their position. Fisher & Ury 1981's "interests not positions" lives here; Stone-Patton-Heen 1999's "identity conversation" lives here; Schwartz 1973's market-awareness state interacts with it.

**Sub-variables.**

- Formal accountability (the metrics this person is reviewed on).
- Informal accountability (the politics this person is exposed to).
- Recent precedent (what happened to the last person who recommended a similar purchase / vendor switch / new line item).
- *Identity stake* — does choosing us require this person to revise a public stance? (Largest single L3 missed variable in losing deals.)

**Competence threshold.** For the economic buyer and at least one of {champion, primary user-buyer}, a written one-line answer to "what gets this person fired if they recommend us and we fail." If the seller cannot answer, the variable is unset and the L3 model is incomplete.

---

### 1.5 BUYING-COMMITTEE-ROLE-MAP

**Definition.** The decision-role typology applied to the STAKEHOLDER-GRAPH. Cross-references MEDDPICC (economic buyer / champion / coach) and Challenger Customer's seven archetypes (Go-Getter, Teacher, Skeptic, Guide, Friend, Climber, Blocker).

**Why distinct from STAKEHOLDER-GRAPH.** The graph is *who* and *who-influences-whom.* The role-map is *what role each person plays in the decision flow.* A high-influence person who is structurally a Blocker is not the same node as a low-influence person who is structurally a Champion. Edge weight and role label are separate variables.

**Sub-variables.**

- Per-node role label (one of: economic-buyer, champion, coach, user, technical-validator, legal, procurement, blocker, signer-only).
- Per-node *Challenger archetype* (one of seven; Mobilizer = {Go-Getter, Teacher, Skeptic}).
- *Power-of-champion check*: is the champion senior enough to spend political capital on this purchase? (Most-named L3 failure mode in lost enterprise deals: champion-without-power.)
- Decision-process map (does this org buy by committee, by edict, by RFP, by stealth pilot?).

**Competence threshold.** Per deal, every named node has a role label *and* a power-rating. "Champion" alone is a schema violation; "champion at director level, two layers below the economic buyer, has not won a similar fight in past 18 months" is the populated form.

---

### 1.6 PERSUASION-KNOWLEDGE-STATE

**Definition.** The buyer's running model of *the seller's persuasion attempt.* Friestad & Wright 1994 (the Persuasion Knowledge Model, PKM): buyers know they are being sold to, run inference on the seller's tactics, and adjust. The seller's L3 model must include the buyer's L3 model of the seller.

**Why this primitive is non-optional.** Every L4 technique fires through this filter. A "calibrated question" the buyer recognizes as a calibrated question is no longer a calibrated question — it is a *recognized persuasion move,* and it triggers reactance / deliberation rather than self-disclosure. Persuasion-Max's stealth-first rule sits on top of this primitive.

**Sub-variables.**

- Sophistication estimate (how persuasion-literate is this buyer? Procurement professionals: very high. First-time-buyer engineer: low. Differs by ~5x across roles within one buying group.)
- Currently-detected-techniques (which of the seller's moves has the buyer already pattern-matched as "technique"?).
- Counter-tactic repertoire (what defensive moves does this buyer have? "Send me materials" / "we're evaluating four vendors" / "what's your best price" are standard.)
- *Trust state* — Friestad & Wright 1994's two-channel model: persuasion knowledge is independent of liking. A buyer can like the seller and still flag every move.

**Competence threshold.** For any buyer with >5 years in the role or with a procurement function in the graph, the seller must explicitly tag PERSUASION-KNOWLEDGE-STATE as high and route through low-detectability moves (presupposition, third-party voice, specificity-as-authority) per Persuasion-Max's stealth-first default. Routing through detectable moves on a high-PKS buyer is a named failure (see `failure-modes.md` §7).

---

### 1.7 MARKET-AWARENESS-STATE

**Definition.** Schwartz 1973's five-stage market-awareness model adapted to enterprise: unaware → problem-aware → solution-aware → product-aware → most-aware. The buyer's stage determines which L4 moves work.

**Why a primitive.** Most "discovery failed" cases in losing deals trace to the seller running solution-aware-stage moves (feature comparison, ROI calculator) on a problem-aware-stage buyer. Same calibrated questions, different competence thresholds, different outcomes.

**Sub-variables.**

- Buyer-stage estimate (one of five).
- Cohort-stage estimate (the buyer's *peer group* — what stage are similar buyers at? Lagging or leading the buyer?).
- Gap between buyer-stage and offer-stage (the seller is usually one or two stages ahead of where the buyer can absorb).
- *Stage-shifting move repertoire* — which seller behaviors are calibrated to move a buyer from stage N to stage N+1 without skipping.

**Competence threshold.** On any discovery transcript, the seller can tag the buyer's stage within one step of an expert grader, and chosen moves match the stage (e.g., no ROI calculator on a problem-aware buyer).

---

## 2 · How the primitives interact

The seven primitives are not independent. Five interactions drive most L3 errors.

1. **APPRAISAL-VECTOR × PERSUASION-KNOWLEDGE-STATE.** A "label" (Voss) that succeeds raises trust and lowers reactance; a "label" the buyer detects raises persuasion-knowledge state and lowers trust. The technique is identical; the L3 reading determines its sign.

2. **STAKEHOLDER-GRAPH × FIRING-CRITERIA.** Adding a stakeholder to the graph without populating their firing criteria is worse than not naming them — it produces a false sense of coverage. A graph with five named nodes and one populated firing-criterion set has *one* covered stakeholder, not five.

3. **BUYING-COMMITTEE-ROLE-MAP × FIRING-CRITERIA.** A "champion" whose firing criteria favor the status quo is structurally a Blocker mislabeled. The role-map's typing is only valid after the firing-criteria pass.

4. **PERSPECTIVE-GETTING × MARKET-AWARENESS-STATE.** A perspective-getting question calibrated to the wrong stage either over-explains (loses credibility) or under-explains (gets a misleading answer that the seller treats as data). Eyal & Epley 2010's construal-matching finding sits here.

5. **APPRAISAL-VECTOR × MARKET-AWARENESS-STATE.** Certainty is stage-dependent. A "high certainty" reading on a most-aware buyer is informative; the same reading on a problem-aware buyer is fragile — the buyer hasn't done the work to be uncertain about the right things yet.

---

## 3 · Competence threshold (layer-level)

A seller passes L3 competence when, on a held-out set of recorded discovery and second-call transcripts:

1. ≥0.8 agreement with an expert grader on APPRAISAL-VECTOR direction (improving / flat / degrading) per 60-second window.
2. ≥0.7 agreement on PERSPECTIVE-GETTING tagging (was this turn a get or a take).
3. STAKEHOLDER-GRAPH coverage ≥0.6 of estimated buying-group size (named-vs-estimated ratio).
4. FIRING-CRITERIA populated for the economic buyer and ≥1 user-buyer.
5. BUYING-COMMITTEE-ROLE-MAP: every named node carries a role label *plus* a power rating.
6. PERSUASION-KNOWLEDGE-STATE flag per call (high / medium / low) and a route-choice that matches.
7. MARKET-AWARENESS-STATE tag per call, within one step of the expert grader.

A seller failing any single primitive at threshold has a localized L3 deficit; the curriculum stage for that primitive is the prescribed remediation, not "more reps."

---

## 4 · What this layer is not

- Not rapport. Rapport is a Layer-1 substrate phenomenon (voice, pacing, social warmth) and a Layer-2 self-model adjustment. Confusing rapport with L3 produces the goleman-1995 trait-typology folklore that this layer explicitly does not inherit.
- Not relationship-building. Adamson & Dixon 2011 (Challenger): "relationship-builder" rep profile is among the lowest-performing in complex sales.
- Not empathy-as-feeling. Galinsky et al. 2008: empathy and perspective-taking are separable; perspective-taking does the value-claiming work.
- Not body-language reading. Atlas-demoted; commercial-context replication for micro-expression reading is weak.
- Not personality typing. DISC / MBTI / Big-5 buyer-typing is type-1 selection effect (typology) on top of type-3 (single-instrument). Excluded.

---

## 5 · Cross-references

- Persuasion-Max `appraisal_extractor.py` and `appraisal_to_dynamics.py` — same appraisal grammar, programmatic.
- Closing-Evidence-Atlas `taxonomy/techniques.md` — L4-technique vocabulary the L3 primitives feed.
- `research/layers/L2-self-model/mechanism.md` (pending) — Layer 2 is the upstream dependency. A seller with poor self-model produces predictably wrong other-models (gerace-day-casey-mohr-2017).
- `research/layers/L4-technique/mechanism.md` (pending) — Every L4 technique fires through the seven L3 primitives and is interpretable only with them.

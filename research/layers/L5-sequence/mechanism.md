# Layer 5 — Sequence: Mechanism

> What Layer 5 *is* — decomposed into named primitives, with definitions, interactions, and a competence threshold. The premise: most sales pedagogy collapses Layer 4 (technique) into Layer 5 (sequence) and so produces operators who win turns and lose deals.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Agent:** L5-mechanism-agent
**Status:** v0.1 — first pass. Saturation requires extraction of bibliography sources.

---

## Hard premise

A sales deal is a multi-turn, multi-stakeholder, multi-week sequential decision problem. Each turn (a call, an email, a demo, a proposal review) has an action space drawn from Layer 4 (questions, framings, anchors, closes). Layer 5 is the policy that selects, orders, and conditions those actions across turns to produce a closed-won outcome that survives implementation and renewal.

Most sales pedagogy collapses Layer 5 into Layer 4. The collapse takes three shapes:

1. **Move-of-the-week training.** A new closing technique is taught, drilled, and rewarded per call. Reps get better at the move, win individual turns, and lose the deals at stages the move doesn't address (discovery, multi-threading, mutual-action-plan). Roberge (2015) names this; Bertuzzi (2016) names the SDR-side variant.

2. **Methodology-as-script.** A methodology (SPIN, MEDDIC, Challenger) is taught as a question list rather than a sequencing policy. The rep asks the question; the rep does not condition the *next* question on the answer. Rackham (1988) was explicit that SPIN was a coding scheme, not a script; practitioner drift undid that.

3. **Stage-name-as-progress.** Pipeline stages are labeled but stage-transition criteria are not enforced. Deals "progress" by calendar date rather than by completion of stage-exit evidence (champion-installation, economic-buyer-confirmation, paper-process-validation). MEDDIC was designed to fix this; most CRM implementations remove the discipline.

Layer 5 is the corrective. Its primitives are sequencing policies, not individual moves.

---

## The seven L5 primitives

The decomposition below is the v0.1 working set. Each primitive is a *policy* (a rule for choosing next action conditioned on deal state), not an *action*. Each is grounded in ≥2 bibliography sources; where only one source supports a primitive, it is flagged as a vocabulary candidate per `EPISTEMIC_WEIGHT.md`.

### 1. CADENCE

**Definition.** The schedule of outbound contacts (calls, emails, social touches, asynchronous video) across a defined window for a defined target persona, gated by named exit criteria (positive reply, qualified disqualification, exhaustion limit).

**Sources.** Ross & Tyler 2011; Roberge 2015; Bertuzzi 2016; Blount 2015.

**Mechanism.** Cadence is the upstream gate on every downstream sequence. Without cadence, the rep has zero or one live opportunities, which removes the ability to disqualify (because every opportunity is needed). The discipline is *quantity-conditioned-on-defined-time-window*, not raw volume.

**Operationalization.** Per Bertuzzi 2016: a 14-day, 11-touch sequence with named call / email / social ratios is a typical SDR cadence; an AE working a named-account list runs a 30-day, 8-touch cadence with deeper personalization per touch. Numbers are illustrative; exact ratios are bibliography-tagged in the extraction records.

**Competence threshold.** Operator runs the cadence to completion on every account, regardless of momentary reply rate. Operator can name their cadence in writing and reproduce it under audit.

**Failure mode if absent.** Pipeline gaps; deal-by-deal heroics; comp-driven panic.

---

### 2. STAGE-TRANSITION-CRITERIA

**Definition.** Per-stage exit evidence that must be present in writing before the deal advances to the next stage. The exit-criteria list is pre-registered (per methodology: MEDDIC's eight letters; Force Management's "required proof points"; Sandler's seven-step contract).

**Sources.** Napoli MEDDIC; Force Management; Sandler 1996; Bosworth 1995.

**Mechanism.** Stage progress in CRM is correlation, not evidence: a deal labeled "proposal" may have zero of the proposal-stage exit criteria met. Stage-transition-criteria force the rep to produce the evidence (a recorded answer from the economic buyer, a written paper-process from procurement) before relabeling the stage. The discipline is *evidence-before-label*, not the reverse.

**Operationalization.** Per MEDDIC: cannot advance past "qualified" without a named Metric, named Economic Buyer, written Decision Criteria, mapped Decision Process, articulated Pain, Champion-Letter-quality evidence of the champion, named Competition.

**Competence threshold.** Operator can recite the per-stage exit criteria for their methodology without notes. Pipeline review surfaces deals with mislabeled stages, and the operator demotes them voluntarily.

**Failure mode if absent.** "Phantom pipeline" — deals reported at advanced stages but missing the evidence that should have been collected upstream. Forecasted close dates collapse near quarter end.

---

### 3. NEXT-STEP-ANCHORING

**Definition.** Every interaction ends with a written, dated, two-sided next step. The next step names what each side commits to do, by when, and what triggers the next interaction.

**Sources.** Sandler 1996 ("Up-front contract"); Force Management; Vanderkooij 2018; Bertuzzi 2016 ("opportunity hand-back triggers").

**Mechanism.** A deal in motion has a next step; a stalled deal has none. The discipline is *binary state visibility*: at any moment the operator can name the current next step or admit that none exists. Without anchoring, the deal drifts into "I'll follow up" — which is the bottom-of-pipeline silent-death pattern.

**Operationalization.** End of every call: written restatement (in the meeting follow-up email) of "you will do X by Y, I will do A by B, our next conversation is C on D about E." If any element is missing the call did not end; the operator either secures it or names the gap.

**Competence threshold.** Operator never sends a follow-up email without the four-part next step. Audit of last 20 deals shows zero deals where the rep cannot name the current state of the next step.

**Failure mode if absent.** Pipeline rot. Sandler calls this "the prospect's job is to lie to you"; the more durable framing is *the absence of anchoring lets uncertain stakeholders avoid expressing the discomfort that would surface the real status*.

---

### 4. OBJECTION-PREEMPTION

**Definition.** Surfacing predictable objections *before* they crystallize in the buyer's mind, in stage(s) earlier than the stage at which they would otherwise appear. Objections raised in discovery cost the deal a fraction of what the same objections cost at proposal.

**Sources.** Blount 2018; Voss 2016 ("accusation audit"); Bosworth 1995 ("pain chain"); Sandler 1996 ("up-front contract").

**Mechanism.** Objections at late stages function as *exits without explanation* — the buyer has built a private case against the deal that the rep cannot see or counter. Preemption inverts the asymmetry: the rep names the objection first, in language the buyer would have used, and the buyer either confirms (so it can be addressed) or denies (so it is removed from the deal). Atlas-tagged as `accusation-audit` at the technique level (L4); L5 is the *sequencing* of when preemption is applied.

**Operationalization.** Discovery call: "Most heads-of-revenue at companies your size tell me at month three that the rollout was harder than expected, and they wish they had pushed back on the timeline. How are you thinking about that risk?" The objection is named before procurement raises it.

**Competence threshold.** Operator can name the top three objections per persona and the stage at which each is preempted. Audit of recordings shows ≥1 preemption per discovery call.

**Failure mode if absent.** Late-stage "ghost" — deal goes silent without an articulated objection. Forecast is missed without ever knowing why.

---

### 5. CHAMPION-INSTALLATION

**Definition.** Identifying, qualifying, and equipping an internal advocate to sell the deal on the rep's behalf to stakeholders the rep cannot reach. *Installation* is the active step beyond *identification*: providing the champion with the artifacts (ROI model, deck, written FAQ, peer-reference contact) they need to advocate.

**Sources.** Napoli MEDDIC ("Champion"); Dixon-Adamson-Toman 2015 ("Mobilizer"); Force Management; Roberge 2015.

**Mechanism.** Enterprise deals are bought by committees the rep is not in the room with. The single highest-leverage L5 primitive in enterprise (and arguably mid-market) sales is converting one stakeholder into a credentialed internal seller, then auditing whether the conversion actually happened. The audit is the part most pedagogy skips. Dixon-Adamson-Toman 2015 distinguishes seven buyer-side personas; only the "Mobilizer" produces consensus.

**Operationalization.** Per MEDDIC: a champion is verified by *acting in the rep's interest in a meeting the rep is not in*. The diagnostic is whether the champion has shared the deck without prompting, escalated to the economic buyer unprompted, or pushed back on a competing vendor without prompting.

**Competence threshold.** Operator names the champion-installation evidence for every deal at proposal stage. Audit of lost deals shows the operator can retrospectively name whether the champion was real, false, or absent.

**Failure mode if absent.** "Champion confusion": the rep treats the most-friendly stakeholder as the champion, despite that stakeholder having no organizational influence on the buy decision.

---

### 6. MUTUAL-ACTION-PLAN

**Definition.** A jointly-authored, written, dated, two-sided document listing every step (rep-side and buyer-side) from current state to signed contract, with named owners and target dates. Often abbreviated MAP, GO-LIVE plan, or close-plan.

**Sources.** Vanderkooij 2018; Roberge 2015 ("mutual close plan"); Force Management; Napoli MEDDIC ("Decision Process" + "Paper Process"). Atlas-tagged `mutual-close-plan`.

**Mechanism.** The MAP is the most aggressive single L5 instrument because it forces the buyer to acknowledge their *own* steps (legal review, security review, procurement, board approval). Most stalled enterprise deals stall on a buyer-side step the rep doesn't know exists. The MAP makes the step visible *before* it stalls the deal.

**Operationalization.** First proposal-stage call: "I'd like to map back from your target go-live date and confirm every step on both sides. I'll share a draft after this call; can we walk through it next week and you tell me what I've missed?" Critically: the MAP is co-authored, not rep-imposed. A rep-imposed plan is a deck; a co-authored plan is a commitment.

**Competence threshold.** Every proposal-stage deal has a current-dated MAP signed-off by the champion. Operator can produce it on demand for pipeline review.

**Failure mode if absent.** "Last-minute legal" — deal slips a quarter because the rep didn't know legal review took six weeks.

---

### 7. DISQUALIFICATION-VELOCITY

**Definition.** The speed and discipline with which the operator removes opportunities from the active pipeline once stage-exit criteria fail. Counter-intuitive: the highest-performing L5 primitive on a *career* timescale is the willingness to kill a deal early, which protects the time-budget for deals that can be won.

**Sources.** Bertuzzi 2016; Sandler 1996; Weinberg 2015; Roberge 2015.

**Mechanism.** Time is the binding constraint on quota attainment. A deal that should die at week 2 but dies at week 14 has consumed twelve weeks of capacity that should have been on a winnable deal. The L4-level instrument (the "takeaway" close, Atlas-tagged `takeaway`) is the symptom; the L5 policy is the rule for *when* to disqualify regardless of comp pressure.

**Operationalization.** Per Sandler: explicit "no" is preferred to "maybe." Per Bertuzzi: the SDR hand-back trigger is the structural form of velocity at the front of the funnel. Per Roberge: the comp plan must not punish disqualification or the discipline collapses.

**Competence threshold.** Operator disqualifies at least one deal per quarter for reasons named *in writing* against the methodology's exit criteria. Pipeline never includes a deal more than one stage older than its last evidence-update.

**Failure mode if absent.** "Hopeium" — a pipeline that looks healthy on the dashboard but produces poor forecast accuracy because half the deals are not real.

---

## Interactions

The seven primitives are not independent. The most consequential interactions:

- **CADENCE × DISQUALIFICATION-VELOCITY.** Without cadence producing replacement opportunities, disqualification is unaffordable. Without disqualification, cadence-fed opportunities clog. Each requires the other.
- **STAGE-TRANSITION-CRITERIA × NEXT-STEP-ANCHORING.** Stage criteria define *what evidence to produce*; next-step anchoring defines *how the next call will produce it*. The two are paired or neither works.
- **OBJECTION-PREEMPTION × CHAMPION-INSTALLATION.** A real champion surfaces objections the rep cannot see; preemption then runs against the surfaced objections. A false champion produces neither.
- **MUTUAL-ACTION-PLAN × STAGE-TRANSITION-CRITERIA.** The MAP is the artifact through which late-stage stage-transition-criteria are operationalized. A deal with a MAP but no exit-criteria discipline drifts; a deal with exit criteria but no MAP gets surprise-stalled by buyer-side steps.
- **CHAMPION-INSTALLATION × MUTUAL-ACTION-PLAN.** The champion is the co-author of the MAP. A MAP without champion co-authorship is a rep-side wish list, not a sequence.

---

## Competence threshold for Layer 5 overall

A Layer 5-competent operator can:

1. Recite the seven primitives without notes and name the action each one performs.
2. Produce, for a current live deal, evidence of each primitive being currently active (or a named reason for its absence).
3. Audit a recorded peer call and tag the primitives that were exercised vs. omitted.
4. Conduct a pipeline review that demotes deals lacking exit-criteria evidence rather than re-forecasting them.
5. Survive an Atlas-style audit of their last 20 deals showing which primitives were active at each stage and which absences predicted losses.

Below this threshold, the operator is L4-competent (good at moves) but L5-incompetent (loses deals at the seams).

---

## What this mechanism file does not yet contain

- **Quantified effect sizes per primitive.** No source in the bibliography has independent-replication-class data per primitive. The Atlas covers some L4 techniques used inside primitives, not the primitives themselves. See `gaps.md`.
- **Track-specific weighting.** Enterprise (T1) is champion-installation- and MAP-heavy; transactional (T3) is cadence- and disqualification-velocity-heavy. Per-track weighting will be derived once the track dossiers are written.
- **Coding scheme for ride-along annotation.** When ride-along corpora become available, this file's primitives become the tagging vocabulary. The coding manual is downstream.

---

## Cross-reference

- `bibliography.md` — sources sorted by epistemic weight.
- `failure-modes.md` — 12 failure modes derived from these primitives' absences.
- `../../EXTRACTION_FORM.md` — schema for the extracts that ground each primitive.
- `../../../extracts/roberge-2015.md`, `extracts/ross-tyler-2011.md`, `extracts/ross-lemkin-2016.md` — three weight-3 extractions written in this Phase A pass.

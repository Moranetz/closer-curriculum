---
source_id: burger-1999-fitd
type: meta-analysis
title: "The Foot-in-the-Door Compliance Procedure: A Multiple-Process Analysis and Review"
author: "Jerry M. Burger"
year: 1999
venue: "Personality and Social Psychology Review, 3(4), 303–325"
epistemic_weight: 1
layers_addressed: [L4]
tracks_relevant: [T1, T2, T3, T4, T5]
atlas_referenced_techniques:
  - fitd
  - commitment-consistency
  - reciprocity
  - liking
extracted_by: agent-l4-extractor
extraction_date: 2026-05-12
inter_rater: pending
selection_effect_tags:
  - publication-bias-candidate
  - single-domain-extrapolation
  - era-specific
  - outcome-not-measured
status: draft
---

## 1. Claims index

- **Claim 1.** FITD produces a reliable but small aggregate compliance increase versus a direct-request control. (pp. 303–305)
  - *Practitioner mechanism*: a small accepted request "opens the door" so a larger second request is harder to refuse.
  - *Literal mechanism*: aggregate effect across heterogeneous moderator conditions; magnitude attenuates substantially once moderators are partitioned.
  - *Atlas verdict*: survivor (this paper is the source of the Atlas's `well-studied` prior on `fitd`)
  - *Direction*: positive on compliance with the target request.
  - *Cross-confirmed by*: []
  - *Conflicts with*: []
  - *Selection effects unique to this claim*: publication-bias-candidate — FITD's positive-result reputation may inflate the visible literature; Burger himself notes the unevenness of the record.

- **Claim 2.** The original Freedman & Fraser (1966) effect size is not representative; subsequent replications are smaller and more heterogeneous. (pp. 304–306)
  - *Practitioner mechanism*: n/a (methodological).
  - *Literal mechanism*: original study's effect estimate likely inflated by sampling variance and possibly procedure-specific features; modal effect across the literature is meaningfully smaller.
  - *Atlas verdict*: survivor (informs the Atlas's caution that `well-studied` ≠ large-effect).
  - *Direction*: downgrades the prior on effect magnitude.
  - *Cross-confirmed by*: []
  - *Conflicts with*: []
  - *Selection effects unique to this claim*: publication-bias-candidate; era-specific (Freedman & Fraser ran 1960s door-to-door surveys; commercial transfer is untested).

- **Claim 3.** FITD's effect is moderated by the *similarity* between the initial small request and the target request. Greater similarity → larger effect. (pp. 308–311)
  - *Practitioner mechanism*: a related small ask "primes" the buyer for the bigger ask.
  - *Literal mechanism*: self-perception inference about being a person-who-does-this-kind-of-thing requires construal continuity between requests.
  - *Atlas verdict*: partial — moderator is well-established within the FITD lit; transfer to sales is untested-in-database.
  - *Direction*: positive on compliance when similar; null-to-negative when dissimilar.
  - *Cross-confirmed by*: []
  - *Conflicts with*: []
  - *Selection effects unique to this claim*: single-domain-extrapolation — moderator effects characterized in donation / survey / petition contexts; commercial-sales analogues unverified.

- **Claim 4.** FITD's effect is moderated by the *delay* between the two requests, but not monotonically. Very short and very long gaps both attenuate the effect. (pp. 309–312)
  - *Practitioner mechanism*: too soon = suspicion; too late = forgotten.
  - *Literal mechanism*: self-perception requires a window where the initial behavior is salient enough to inform self-concept but not so immediate that demand characteristics dominate.
  - *Atlas verdict*: partial — moderator established within lab; field calibration absent.
  - *Direction*: heterogeneous on compliance.
  - *Cross-confirmed by*: []
  - *Conflicts with*: []
  - *Selection effects unique to this claim*: era-specific — delays studied in pre-mobile, pre-asynchronous-messaging environments.

- **Claim 5.** FITD's effect is moderated by whether the initial request is *identity-relevant* (i.e., labels the complier as a certain kind of person). Identity-relevant initial requests produce larger effects. (pp. 312–315)
  - *Practitioner mechanism*: framing the small ask as a values-act makes the buyer "become" that kind of person.
  - *Literal mechanism*: self-perception theory (Bem 1972) operationalized — compliance updates self-concept, which then governs subsequent behavior consistent with the new self-label.
  - *Atlas verdict*: survivor — the self-perception pathway is the most theoretically defensible of the proposed mechanisms.
  - *Direction*: positive when identity-relevant; null otherwise.
  - *Cross-confirmed by*: []
  - *Conflicts with*: []
  - *Selection effects unique to this claim*: outcome-not-measured — most studies measure single-shot compliance, not downstream behavior persistence or revocation.

- **Claim 6.** External rewards for the initial compliance *eliminate* the FITD effect. (pp. 314–316)
  - *Practitioner mechanism*: paying someone to do the small thing kills the door-opening.
  - *Literal mechanism*: external attribution displaces internal self-perception inference — the complier attributes their behavior to the reward, not to disposition; no self-concept update occurs.
  - *Atlas verdict*: survivor — directly aligned with self-perception mechanism and well-replicated.
  - *Direction*: negative on compliance with target request when reward is present.
  - *Cross-confirmed by*: []
  - *Conflicts with*: []
  - *Selection effects unique to this claim*: single-domain-extrapolation — most directly tested in donation / volunteer contexts; commercial implications (e.g., discounting the first ask) untested.

- **Claim 7.** Burger argues FITD is best explained by a *multiple-process* model (self-perception + consistency + reciprocity + others), not a single mechanism. (pp. 317–321)
  - *Practitioner mechanism*: n/a.
  - *Literal mechanism*: different moderator profiles activate different psychological pathways; no unified single-mechanism account fits the moderator structure.
  - *Atlas verdict*: survivor — this is *the* canonical interpretive frame for FITD in subsequent literature.
  - *Direction*: theoretical.
  - *Cross-confirmed by*: []
  - *Conflicts with*: []
  - *Selection effects unique to this claim*: publication-bias-candidate at the meta-analytic level — a multiple-process model is harder to falsify than a single-mechanism account.

**Epistemic weight justification:** Weight 1 per `EPISTEMIC_WEIGHT.md` — narrative meta-analysis of the FITD compliance literature with quantitative aggregation, moderator partitioning, and competing-mechanism adjudication. The single most-cited synthesis of FITD evidence; the prior on `fitd: well-studied` in `atlas-crossref.md` is *this paper's* prior. That said, Burger's review is narrative-and-tabular rather than fully pre-registered Cochrane-style — newer meta-analytic standards would tighten it.

## 2. Mechanism vocabulary

- **"Self-perception process"** — Burger's primary candidate mechanism, inherited from Bem (1972). Maps to curriculum's `self-concept-update` primitive (L4 mechanism file, pending).
- **"Consistency need"** — invoked as secondary pathway; maps to Atlas taxonomy_id `commitment-consistency`.
- **"Reciprocity-based compliance"** — invoked as auxiliary pathway when initial request is framed as a favor; maps to `reciprocity`.
- **"Identity-relevance" of an initial request** — Burger's term for whether the small ask labels the complier as a certain kind of person. New vocabulary candidate for curriculum L4; flag for inclusion in `mechanism.md` glossary.
- **"Multiple-process model"** — Burger's framing that several distinct mechanisms operate under different moderator profiles, not one. New vocabulary; flag for inclusion in curriculum's L4 doctrine on technique-as-bundle-of-mechanisms.

## 3. Drill candidates

- **Drill: Moderator-aware FITD recognition (Stage 3).** Show students a transcript pair. Ask: did the small ask share content / framing / identity-relevance with the target ask? Score on whether they correctly identify the four moderators Burger names (similarity, delay window, identity-relevance, absence-of-external-reward).
- **Drill: Identity-labeling vs. transactional small-ask (Stage 4).** Students rewrite a transactional small-ask (e.g., "can I send you a one-pager?") into an identity-labeling variant (e.g., "are you the kind of operator who reads the unsexy primary doc?"). Score on identity-relevance, request-similarity to the target ask, and absence of implied external reward.
- **Drill: Reward-contamination audit (Stage 4).** Students inspect their own opening sequence for instances where they accidentally externally-reward the first compliance (e.g., "I'll send you a gift card if you take this call"). Score on detection rate.
- **Drill: Multiple-process attribution (Stage 5).** Given a live deal in which a FITD-like sequence worked, students attribute the win to one or more of Burger's four pathways. Score on whether their attribution is consistent with the moderator profile of the actual sequence — not on whether they "got it right" (the point is to break single-mechanism thinking).

## 4. Failure modes named

- Initial request too dissimilar from target → no self-perception transfer; effect collapses.
- Delay too short → demand characteristics dominate; complier feels manipulated.
- Delay too long → initial behavior loses salience; no self-concept update.
- External reward for initial compliance → external attribution displaces internal self-perception; effect eliminated.
- Initial request too trivial → no behavior strong enough to update self-concept.
- Initial request refused → the *refused* small ask plausibly reduces compliance with the target (Burger flags this as understudied).

## 5. Anti-patterns surfaced

- **Anti-pattern: Treating FITD as a one-size move.** Practitioner literature (e.g., generic sales-training references to "foot-in-the-door") presents FITD as a universal compliance-increaser. Burger's data show the effect is heterogeneous and conditional. The curriculum should teach FITD *as a moderator-conditional procedure*, not a default move. **Conflicts with:** generic practitioner framing across the sales-training canon.
- **Anti-pattern: Pairing FITD with a small reward.** Some sales-cadence designs offer a gift card / discount for an initial micro-commitment. Per Claim 6, this *eliminates* the FITD effect. **Conflicts with:** common SDR-cadence advice to incentivize first responses.
- **Anti-pattern: Treating "any small ask" as identity-relevant.** Burger's moderator data show identity-relevance is the strongest amplifier. A small ask that is not identity-relevant produces a weak effect at best. **Conflicts with:** the "just get them to say yes to anything small" framing of much practitioner advice.

## 6. Open questions raised

- **Effect sizes pending verification against full text.** This extraction omits specific Cohen's d / r magnitudes pending direct verification of the paper's reported aggregate and moderator-conditional effect sizes. *Why it matters:* the Atlas's `well-studied` prior on `fitd` rests on the magnitude of Burger's aggregate effect; recording numbers here without page-verified values would propagate the same folklore the curriculum is designed to escape. *Candidate research path:* obtain full-text PDF; populate §1 with verified d / r values per moderator condition.
- **Does FITD transfer from donation / survey contexts to commercial B2B sales?** Burger's corpus is dominated by prosocial-request studies. *Why it matters:* the Atlas's curriculum-relevance claim depends on transfer to revenue settings. *Candidate research path:* search for FITD studies in commercial / B2B contexts (Cialdini, Howard 1990; Goldstein et al. 2008 service-sector follow-ups); extract separately.
- **Does FITD interact with relationship-stage in repeat-game settings?** Burger's studies are predominantly single-shot. *Why it matters:* sales is a repeat game; a procedure that works once and damages trust on iteration is anti-strategic. *Candidate research path:* search subsequent organizational-behavior / channel-marketing literature for longitudinal FITD effects.
- **Does FITD interact with the asynchronous, written nature of modern outbound?** Burger's studies are largely face-to-face or phone. *Why it matters:* email / LinkedIn FITD sequences operate under very different delay and salience conditions than the lab-tested cases. *Candidate research path:* search post-2010 digital-marketing literature for cadence-based FITD operationalizations.
- **What is the effect of a *refused* initial small ask?** Burger flags this as understudied. *Why it matters:* if refusal *reduces* subsequent compliance, FITD has a real downside not visible in the published aggregate. *Candidate research path:* targeted search for asymmetric-outcome FITD studies post-1999.

## 7. Quotes

Verbatim quotes pending direct full-text access. Placeholder structure preserved so a second-pass extractor with the PDF can populate ≤5 quotes for voice-faithful curriculum copy without restructuring the file. Flagged in §6 as a verification step.


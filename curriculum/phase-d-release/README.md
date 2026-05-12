# Closer Curriculum

> A behavioral-mechanics curriculum for sales mastery. Builds from a Bayesian meta-analysis of 35 closing techniques (the **Closing Evidence Atlas**) into a ten-stage pedagogy a complete beginner can run to top-decile capability. Pre-registered methodology. Honest receipts. Atlas-governed technique inventory.

> **Status: Pre-release.** This README is the Phase-D draft. The curriculum is not yet publicly recommended; Phase C pilot has not run. Public push is hard-gated on Marion's Gate D approval per the Closer Foundation cross-session rule.

---

## What this is

A ten-stage curriculum that converts the empirical record on sales persuasion — not the practitioner folklore — into a tractable beginner-to-world-class progression.

Most sales pedagogy collapses three different things into one blur: *what closes a single deal*, *what builds a top-decile career*, and *what's empirically true about persuasion*. The collapse is the reason the field is mostly folklore. A curriculum that doesn't separate them inherits the folklore.

This one keeps them separate on purpose.

## What it contains

- **Seven mastery layers** — substrate (physiology + voice + recovery), self-model (calibration + tells + status), other-model (buyer psychology + stakeholder graph), technique (the 35 Atlas-cataloged techniques with empirical verdicts), sequence (multi-call choreography), system (pipeline math + forecast calibration), selection (comp plan + ICP + market timing). A weak layer caps the others; the curriculum tests each independently.
- **Five primary-track proxies** — high-ticket enterprise closer, founder-led operator, transactional-volume closer, high-stakes negotiator, persuasion-research operator. Each track has named exemplars, patterns supported by ≥3 unrelated top performers, and explicit failure modes.
- **Ten progressively-gated stages** from Stage 0 (substrate) to Stage 9 (compounding). Each gate is a falsifiable rubric. Self-prediction vs. observed score is itself tracked as calibration data.
- **16 schema-compliant source extractions** — Cialdini, Voss, Hormozi, Rackham, Dixon & Adamson, Watkins, Roberge, Tetlock, Fisher & Ury, Pink, Schwartz, Kazanjy, McMahon, Serhant, Johnstone, Eyal-Steffel-Epley, Burger 1999.
- **An Atlas cross-reference** — every technique mapped to its empirical verdict (well-studied / partially-studied / untested-in-database / replication-failed), folklore-risk score, and stage routing.
- **A persona library** — 15 decomposed buyer-models across the five tracks for Stage 4–5 drilling.
- **An outcome ledger schema** generalized from Marion's `sales-instrument` self-experiment. Per-deal pre-registration; per-deal calibration tracking.
- **A spaced-repetition deck** auto-generated from the Atlas taxonomy.
- **Scoring rubrics** for every gate test with anchored 0/3/5/7/10 scales and inter-rater protocol.

## What it deliberately is not

- **Not a motivation book.** Motivation-only content is explicitly excluded from the source base. No "10X mindset"; no "hungry warrior" framing. If a claim doesn't decompose into a mechanism, the curriculum doesn't carry it.
- **Not a single-author canon.** No book in the practitioner literature is treated as authority. Every claim transits the Atlas-cross-reference: practitioner-canonical AND empirically-supported AND mechanism-named, or it doesn't ship as deployable.
- **Not a certification.** There is no certificate. Top-decile sales performance does not need a certificate; the income record is the certificate.
- **Not a SaaS product.** It is a curriculum repository. Components 1–7 (per `phase-c-pilot/CALIBRATION_HARNESS_SPEC.md`) require build for pilot execution; the curriculum itself is the IP, and the IP is text.
- **Not yet validated by external pilot.** N=3 pilot runs in Phase C; outcomes ship in v0.2 of this README.

## How it differs from the practitioner canon

| Practitioner canon | This curriculum |
|---|---|
| Names a top performer; cites their book; teaches their technique | Cross-references the technique against pre-registered meta-analysis verdicts; teaches only what survives |
| "Build rapport" / "be empathetic" | Tags perspective-getting (asking) vs. perspective-taking (instructed) per Eyal-Steffel-Epley 2018 — only the first improves accuracy |
| "Top performers do X" | Pre-registers what *we'll observe* before checking, then publishes the gap honestly |
| Assumes substrate | Tests substrate (HRV + sleep + voice + working memory) as Stage 0 |
| Treats power posing as substrate work | Tags it `replication-failed` per Ranehill 2015 |
| Promises top-decile attainment | Names selection effects (territory luck, comp-plan distortion, manager regression-to-mean) that swamp skill |

## How it was built

The curriculum sits on top of the **Closer Foundation** research program — five interlocking repositories Marion Moranetz built across 2026:

- `closing-evidence-atlas` — pre-registered systematic review + Bayesian meta-analysis of named sales-closing techniques.
- `close-detector` — transformer classifier tagging closing-technique deployment in transcripts.
- `closer-sparring` — local-first practice agent with persona library and real-time scoring.
- `delta-mechanics` — Tan et al. 2016 replication on Cornell ChangeMyView corpus. Methodology credential.
- `sales-instrument` — pre-registered 4-arm A/B test on Marion's own cold outreach pipeline.

The curriculum (this repo) is the pedagogical layer that converts these instruments into a teachable progression. Cross-repo coherence is the value — each piece reads as one program, not disconnected weekend projects.

## How to read this repository

| If you are… | Start at |
|---|---|
| evaluating whether the methodology is rigorous | `RESEARCH_METHODOLOGY.md` + `research/EXTRACTION_FORM.md` + `research/INCLUSION_CRITERIA.md` |
| evaluating whether the curriculum is teachable | `curriculum/stage-0-substrate/README.md` and progress through the stages |
| evaluating the empirical base | `research/_index.md` + sample 2 random `extracts/{source}.md` files |
| evaluating the anti-folklore discipline | `research/layers/L4-technique/atlas-crossref.md` + `research/SELECTION_EFFECT_TAXONOMY.md` |
| evaluating fit to your sales context | `research/tracks/{T1..T5}/` — pick your primary track |
| ready to attempt the curriculum yourself | wait for Phase C pilot results in v0.2 |

## Honest limits

- **N=11 source extractions, methodology calls for ~195 at saturation.** The empirical base is demonstration-grade; full-coverage is Phase C+ work.
- **Inter-rater reliability is unverified.** Coordinator-led pseudo-pass clears thresholds; independent inter-rater pass is Phase C.
- **No real-deal outcome data yet.** Pilot deferred to Phase C.
- **Top-performer ride-along corpus is the single largest L5 gap.** Phase C+1 candidate.
- **Persona-library simulation has fidelity ceiling.** LLM-driven personas in `closer-sparring` approximate; real-world transfer is Stage-6 work.

## Worst use of this repository

Reading the failure-modes lists and using them as adversarial debate ammunition rather than as a diagnostic for your own practice. The L1–L7 failure modes are universal; the question is which subset is firing in your specific case.

## Cite as

Moranetz, M. (2026). *Closer Curriculum: A behavioral-mechanics curriculum for sales mastery, built on the Closing Evidence Atlas*. https://github.com/Moranetz/closer-curriculum (pending public release).

## License

To be decided at Gate D. Candidate: MIT for code components; CC-BY-SA for curriculum text.

---

*Closer Curriculum is part of the Closer Foundation research program. See `~/Developer/closer-foundation/SERIES_PLAN.md` for the umbrella context.*

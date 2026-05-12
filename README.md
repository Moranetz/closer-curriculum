# Closer Curriculum

> **STATUS: Pre-release v0.1.** Phase C pilot pending. Methodology + scaffolding shipped; outcome data does not yet exist. Read [`GATE_A_DIGEST.md`](GATE_A_DIGEST.md) for the honest receipts and [`curriculum/phase-c-pilot/PROTOCOL.md`](curriculum/phase-c-pilot/PROTOCOL.md) for what comes next.

A behavioral-mechanics curriculum for sales mastery. Built on a pre-registered Bayesian meta-analysis of 35 closing techniques (the [Closing Evidence Atlas](https://github.com/Moranetz/closing-evidence-atlas)). Seven mastery layers, five primary tracks, ten gated stages, Atlas-governed technique inventory. Pre-registered methodology. Honest receipts.

---

## What this is

A ten-stage curriculum that converts the empirical record on sales persuasion — not the practitioner folklore — into a tractable beginner-to-world-class progression.

Most sales pedagogy collapses three different things into one blur: *what closes a single deal*, *what builds a top-decile career*, and *what's empirically true about persuasion*. The collapse is the reason the field is mostly folklore. A curriculum that doesn't separate them inherits the folklore.

This one keeps them separate on purpose.

## What it contains

- **Seven mastery layers** — substrate (physiology + voice + recovery), self-model (calibration + tells + status), other-model (buyer psychology + stakeholder graph), technique (the 35 Atlas-cataloged techniques with empirical verdicts), sequence (multi-call choreography), system (pipeline math + forecast calibration), selection (comp plan + ICP + market timing). A weak layer caps the others; the curriculum tests each independently.
- **Five primary-track proxies** — high-ticket enterprise closer, founder-led operator, transactional-volume closer, high-stakes negotiator, persuasion-research operator. Each track has named exemplars, patterns supported by ≥3 unrelated top performers, and explicit failure modes.
- **Ten progressively-gated stages** from Stage 0 (substrate) to Stage 9 (compounding). Each gate is a falsifiable rubric. Self-prediction vs. observed score is itself tracked as calibration data.
- **16 schema-compliant source extractions** — Cialdini, Voss, Hormozi, Rackham, Dixon & Adamson, Watkins, Roberge, Tetlock, Fisher & Ury, Pink, Schwartz (Pink-cited), Kazanjy, McMahon, Serhant, Johnstone, Eyal-Steffel-Epley 2018, Burger 1999.
- **An Atlas cross-reference** ([`research/layers/L4-technique/atlas-crossref.md`](research/layers/L4-technique/atlas-crossref.md)) — every technique mapped to its empirical verdict (well-studied / partially-studied / untested-in-database / replication-failed), folklore-risk score, and stage routing.
- **A persona library** ([`curriculum/personas/PERSONAS.md`](curriculum/personas/PERSONAS.md)) — 15 decomposed buyer-models across the five tracks for Stage 4–5 drilling.
- **An outcome ledger schema** ([`curriculum/ledger/SCHEMA.md`](curriculum/ledger/SCHEMA.md)) generalized from the [`sales-instrument`](https://github.com/Moranetz/sales-instrument) self-experiment. Per-deal pre-registration; per-deal calibration tracking.
- **A spaced-repetition deck** ([`curriculum/decks/atlas-techniques.csv`](curriculum/decks/atlas-techniques.csv)) — FSRS-compatible, ~100 cards from the 35 Atlas techniques.
- **Scoring rubrics** ([`curriculum/rubrics/RUBRICS.md`](curriculum/rubrics/RUBRICS.md)) for every gate test, anchored 0/3/5/7/10, with inter-rater protocol.

## What it deliberately is not

- **Not a motivation book.** Motivation-only content is explicitly excluded from the source base. No "10X mindset"; no "hungry warrior" framing. If a claim doesn't decompose into a mechanism, the curriculum doesn't carry it.
- **Not a single-author canon.** No book in the practitioner literature is treated as authority. Every claim transits the Atlas cross-reference: practitioner-canonical AND empirically-supported AND mechanism-named, or it doesn't ship as deployable.
- **Not a certification.** There is no certificate. Top-decile sales performance does not need a certificate; the income record is the certificate.
- **Not a SaaS product.** It is a curriculum repository. Drill harness build is specified in [`curriculum/phase-c-pilot/CALIBRATION_HARNESS_SPEC.md`](curriculum/phase-c-pilot/CALIBRATION_HARNESS_SPEC.md); the curriculum itself is the IP, and the IP is text.
- **Not yet validated by external pilot.** N=3 pilot runs in Phase C; outcomes ship in v0.2 of this README.

## How it differs from the practitioner canon

| Practitioner canon | This curriculum |
|---|---|
| Names a top performer; cites their book; teaches their technique | Cross-references the technique against pre-registered meta-analysis verdicts; teaches only what survives |
| "Build rapport" / "be empathetic" | Tags perspective-getting (asking) vs. perspective-taking (instructed) per Eyal-Steffel-Epley 2018 — only the first improves accuracy |
| "Top performers do X" | Pre-registers what we'll observe before checking, then publishes the gap honestly |
| Assumes substrate | Tests substrate (HRV + sleep + voice + working memory) as Stage 0 |
| Treats power posing as substrate work | Tags it `replication-failed` per Ranehill 2015 |
| Promises top-decile attainment | Names selection effects (territory luck, comp-plan distortion, manager regression-to-mean) that swamp skill |

## How it was built

This curriculum sits on top of the **Closer Foundation** research program — five interlocking repositories:

- [`closing-evidence-atlas`](https://github.com/Moranetz/closing-evidence-atlas) — pre-registered systematic review + Bayesian meta-analysis of named sales-closing techniques.
- `close-detector` — transformer classifier tagging closing-technique deployment in transcripts (stub).
- `closer-sparring` — local-first practice agent with persona library and real-time scoring (in build).
- `delta-mechanics` — Tan et al. 2016 replication on Cornell ChangeMyView corpus.
- [`sales-instrument`](https://github.com/Moranetz/sales-instrument) — pre-registered 4-arm A/B test on personal cold outreach pipeline.

The curriculum (this repo) is the pedagogical layer that converts those instruments into a teachable progression. Cross-repo coherence is the value — each piece reads as one program, not disconnected weekend projects.

## How to read this repository

| If you are… | Start at |
|---|---|
| evaluating whether the methodology is rigorous | [`RESEARCH_METHODOLOGY.md`](RESEARCH_METHODOLOGY.md) + [`research/EXTRACTION_FORM.md`](research/EXTRACTION_FORM.md) + [`research/INCLUSION_CRITERIA.md`](research/INCLUSION_CRITERIA.md) |
| evaluating whether the curriculum is teachable | [`curriculum/stage-0-substrate/README.md`](curriculum/stage-0-substrate/README.md) and progress through the stages |
| evaluating the empirical base | [`research/_index.md`](research/_index.md) + sample 2 random `extracts/{source}.md` files |
| evaluating the anti-folklore discipline | [`research/layers/L4-technique/atlas-crossref.md`](research/layers/L4-technique/atlas-crossref.md) + [`research/SELECTION_EFFECT_TAXONOMY.md`](research/SELECTION_EFFECT_TAXONOMY.md) |
| evaluating fit to your sales context | [`research/tracks/`](research/tracks/) — pick your primary track |
| ready to attempt the curriculum yourself | wait for Phase C pilot results in v0.2 |

## Honest limits

- **16 of ~195 sources extracted at saturation.** The empirical base is demonstration-grade; full-coverage is Phase C+ work.
- **Inter-rater reliability is unverified.** Coordinator-led pseudo-pass ([`research/INTER_RATER_PSEUDO_PASS.md`](research/INTER_RATER_PSEUDO_PASS.md)) clears thresholds; independent inter-rater pass is Phase C.
- **No real-deal outcome data yet.** Pilot deferred to Phase C ([`curriculum/phase-c-pilot/PROTOCOL.md`](curriculum/phase-c-pilot/PROTOCOL.md)).
- **Top-performer ride-along corpus is the single largest L5 gap.** Phase C+1 candidate.
- **Persona-library simulation has fidelity ceiling.** LLM-driven personas in `closer-sparring` approximate; real-world transfer is Stage-6 work.

## Worst use of this repository

Reading the failure-modes lists and using them as adversarial debate ammunition rather than as a diagnostic for your own practice. The L1–L7 failure modes are universal; the question is which subset is firing in your specific case.

## Cite as

Moranetz, M. (2026). *Closer Curriculum: A behavioral-mechanics curriculum for sales mastery, built on the Closing Evidence Atlas*. https://github.com/Moranetz/closer-curriculum.

## License

MIT — see [`LICENSE`](LICENSE).

---

*Closer Curriculum is part of the Closer Foundation research program.*

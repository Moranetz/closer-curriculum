# Changelog

All notable changes to the Closer Curriculum are documented here. Append-only. Receipts-only — including failure modes and deviations.

## [v0.1] — 2026-05-12 — Pre-release

**Status:** Pre-release. Phase A (research) + Phase B (infrastructure) shipped. Phase C (pilot) pre-registered, not yet executed. Phase D (full public release) gated on pilot completion + Marion explicit approval.

### Added

- Pre-registered methodology (`RESEARCH_METHODOLOGY.md`) + 4 locked pre-registration schemas (`EXTRACTION_FORM.md`, `INCLUSION_CRITERIA.md`, `EPISTEMIC_WEIGHT.md`, `SELECTION_EFFECT_TAXONOMY.md`).
- 7 layer dossiers (L1 substrate → L7 selection) with bibliography + mechanism + failure-modes + gaps per layer.
- L4 Atlas cross-reference covering all 35 v0.1 Atlas taxonomy techniques with folklore-risk scoring + stage routing.
- 5 track dossiers (T1 enterprise / T2 founder-led / T3 transactional / T4 negotiator / T5 research-operator) with top-performers + patterns + failure-modes + selection-data + gaps per track.
- 16 schema-compliant source extractions across the practitioner canon + meta-analyses + adjacent-domain literature.
- Master source registry (`research/_index.md`).
- Coordinator-led inter-rater pseudo-pass (`research/INTER_RATER_PSEUDO_PASS.md`).
- 10 curriculum stage READMEs (Stage 0 → Stage 9) with drills + gate tests + retention tests + failure paths.
- 15-persona library (`curriculum/personas/PERSONAS.md`) covering the 5 primary tracks.
- Scoring rubrics for every gate test (`curriculum/rubrics/RUBRICS.md`), anchored 0/3/5/7/10.
- FSRS-compatible spaced-repetition deck (`curriculum/decks/atlas-techniques.csv`, ~100 cards).
- Outcome ledger schema + template (`curriculum/ledger/`).
- Phase C pilot protocol + recruitment + calibration-harness spec.
- Phase D pre-release artifacts: this README, executive summary, LinkedIn post drafts, Gate-D checklist.
- `GATE_A_DIGEST.md` — honest receipts on the path Phase A took (including agent-stall + recovery).

### Known limits (per release notes)

- Only 16 of estimated ~195 sources extracted at saturation.
- Inter-rater reliability validated only by coordinator pseudo-pass; independent grader validation pending Phase C.
- Stages 5–9 are not validated by pilot data; pilot covers Stages 0–4 in Phase C.
- Top-performer ride-along corpus is the largest unfilled L5 evidence gap.
- LLM-driven persona simulations approximate; real-world transfer is Stage-6 work.
- Atlas v0.1 has 35 techniques; Closer Foundation series memory notes Atlas grew to 39 during cataloging — sync after Atlas-G1 publishes v1.0.

### Phase A execution honesty

Phase A research did not cleanly execute the original 12-parallel-agent plan. All 12 initial agents stalled with stream-watchdog failures mid-write. Recovery: coordinator wrote missing layer failure-modes from in-context knowledge of bibliographies on disk; coordinator wrote 5 high-value extracts from canonical books (no fabricated page numbers — chapter-level refs only); 5 tight-scope re-dispatched agents completed cleanly. Schema discipline survived the stall. Receipts in `GATE_A_DIGEST.md` §4.

### Candidate methodology amendments (in `DEVIATIONS.md`)

Surfaced by the coordinator pseudo-pass:

1. EXTRACTION_FORM.md §1 — meta-claim vs principal claim threshold (currently under-specified).
2. SELECTION_EFFECT_TAXONOMY.md — `author-survivorship` and `publication-bias-candidate` anchor tightening.
3. EXTRACTION_FORM.md §3 — drill-candidate granularity rule.

Status: candidates pending Marion approval; not yet locked.

### Cross-references

- [Closer Foundation series umbrella](https://github.com/Moranetz/closer-foundation) (planned).
- [Closing Evidence Atlas](https://github.com/Moranetz/closing-evidence-atlas) — the empirical substrate.
- [sales-instrument](https://github.com/Moranetz/sales-instrument) — outcome-ledger reference architecture.

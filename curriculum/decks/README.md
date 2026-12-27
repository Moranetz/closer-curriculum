# Spaced-Repetition Deck — v0.1

> FSRS-compatible CSV deck for Atlas technique mastery. Covers all 39 techniques across 4 prompt types (mechanism / Atlas verdict / canonical source / failure mode / contraindication). Total: 100+ cards. Used in Stage 3 (technique inventory).

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Phase B v0.1.

---

## Format

File: `atlas-techniques.csv`
Columns: `front, back, tags`

Tags: space-separated. First tag is cluster (compliance / cialdini / framing / close / question / negotiation / objection / environment); second is technique id; third is prompt type.

## Use

Import to any FSRS-based SRS (Anki with FSRS add-on, RemNote, Mochi, Obsidian-SRS). Default scheduling, 90% retention target.

**Drill cadence per Stage 3 spec:** daily reviews per FSRS schedule across Weeks 8–10; retention target ≥95% recall at 14-day intervals on locked card set.

**Drill cadence post-Stage-3:** maintenance reviews ~3 per week to preserve recall. Retention test at 30 days post-Stage-3 pass uses 50 random cards; pass = ≥90% recall.

## What's not in v0.1

- **Stacking-pair prompts (39×39 compatibility matrix).** Phase-B G11 — not yet cataloged.
- **Per-cluster integration cards** ("which framing techniques are well-studied").
- **Era / domain transfer cards** (when a technique fails outside its origin).
- **Evidence cards**, once each technique has been checked under the names researchers use.

## Updates

The study behind the evidence cards was withdrawn in December 2026. Treat those answers as unconfirmed.

## Cross-references

- `closing-evidence-atlas/taxonomy/techniques.md` — source.
- `research/layers/L4-technique/atlas-crossref.md` — full mapping table.
- `curriculum/stage-3-technique-inventory/README.md` — drill specification.

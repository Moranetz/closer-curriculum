# Stage 3 — Technique inventory

> **Weeks 8–10.** Master the 35-technique Atlas taxonomy: mechanism, Atlas verdict, canonical example, failure mode, contraindication. The KNOWLEDGE stage — RECOGNITION primitive, not yet DELIVERY.

**Trains:** L4 RECOGNITION primitive.
**Prerequisites:** Stage 2 pass.
**Gate test:** §4.
**Gate retention test:** §5, 30 days post-pass.

---

## 1 · Stage outcome

By gate-pass, the student can:

- Map each of the 35 Atlas techniques to its mechanism (in behavioral-science vocabulary), its Atlas verdict, its canonical practitioner source, its primary failure mode, and its contraindication — at ≥95% recall.
- Tag deployed techniques in held-out call transcripts at ≥85% inter-rater agreement.
- Distinguish technique-supported claims from folklore-pending-verdict claims, with explicit Atlas-cross-reference per call.
- Identify the six folklore-risk-high techniques and articulate why the field teaches them despite no evidence.

## 2 · Mechanism trained

Per `~/Developer/closer-curriculum/research/layers/L4-technique/mechanism.md`:

- **RECOGNITION** (primary in this stage) — when to deploy each technique.
- **MECHANISM-LITERACY** — distinguishing techniques by precise mechanism, not by vibes (L4 F6).
- **CONTRAINDICATION-AWARENESS** — when NOT to deploy.

## 3 · Drills

### Drill 3.1 — Atlas taxonomy spaced-repetition

**Weeks 8–10, daily.**

- Spaced-repetition deck at `~/Developer/closer-curriculum/curriculum/decks/atlas-techniques.csv` (FSRS-compatible).
- One card per (technique × prompt-type) pair. Prompt types: mechanism, Atlas verdict, canonical source, failure mode, contraindication, stacking partner.
- Daily reviews per FSRS schedule.

**Score:** retention curve target — 95% recall at 14-day intervals on locked card set.

### Drill 3.2 — Transcript-tagging

**Week 9, 5 sessions.**

- 5 anonymized sales-call transcripts (one per Atlas cluster: compliance / Cialdini / framing / structural-close / question-form / negotiation-anchor / post-objection / closing-environment).
- Student tags every deployed technique with its taxonomy_id + Atlas verdict.
- Blind-grade against expert tags.

**Score:** Cohen's kappa ≥ 0.7. Below 0.5 → return to Drill 3.1.

### Drill 3.3 — Folklore-risk recognition

**Week 9.**

- 20 transcript segments where a folklore-risk-high technique is deployed.
- Student identifies the technique AND writes one sentence on why the field teaches it AND its Atlas-prior status.
- Per L4 F1: this is the anti-folklore literacy drill.

**Score:** ≥85% correct technique-ID + correct verdict.

### Drill 3.4 — Mechanism vocabulary discrimination

**Week 10.**

- For each pair: `calibrated-question` vs. `labeling`, `extreme-anchor` vs. `precise-anchor`, `mirroring` vs. `summary-close`, `loss-framing` vs. `scarcity`, `commitment-consistency` vs. `fitd` — student writes the precise distinguishing mechanism in behavioral-science vocabulary (≤25 words).
- Reviewer grades for precision, not for memorization.

**Score:** ≥80% pairs distinguished cleanly.

### Drill 3.5 — Stacking compatibility

**Week 10.**

- 15 pairs of techniques: student tags compose (work together) / interfere (compete for buyer attention) / mutually-exclusive (cannot co-occur).
- Reviewed against the stacking compatibility table (Phase-B G11 from `atlas-crossref.md`).

**Score:** ≥70% correct (this is the highest-difficulty drill at this stage).

## 4 · Gate test

**Conducted end of Week 10.**

**Component A — Spaced-repetition retention.** Locked-card-set quiz: 35 techniques × 6 prompt types = 210 prompts. Pass = ≥95% on held-out subset.

**Component B — Transcript-tagging on novel transcripts.** Drill 3.2 redo. Pass = κ ≥ 0.7 across 2 novel transcripts.

**Component C — Folklore-risk literacy.** Drill 3.3 redo. Pass = ≥85% on novel segments.

**Component D — Mechanism discrimination.** Drill 3.4 redo on 10 novel pairs. Pass = ≥80%.

**Component E — Atlas-verdict mapping under uncertainty.** Student is given a fresh practitioner claim (not in the cataloged corpus) and must (i) map it to an existing taxonomy_id OR (ii) explain why it's a new technique. Multiple correct answers possible; reviewer grades reasoning.

## 5 · Retention test (30 days post-pass)

Component A only — 50 random prompts from the locked card set. Pass = ≥90%. Drift > 5pp → return to Drill 3.1 for 14 days.

## 6 · Failure paths

| Symptom | Likely cause | Remedy |
|---|---|---|
| Recall ≥95% but tagging κ < 0.5 | F2 (recognition without delivery) — knowledge present, application weak | shift weight to Drill 3.2 |
| Tagging κ ≥0.7 but verdict mapping fails | F8 (memorizing canon, ignoring Atlas) | re-drill folklore-risk recognition |
| Mechanism discrimination fails on similar pairs | F6 (technique-as-vibes) | force behavioral-science vocabulary |
| Folklore-risk recognition fails | over-rote learning | shift to mechanism-not-name drilling |
| Stacking-compatibility low | normal — defer to Stage 4 | log; continue |

## 7 · Cross-references

- `~/Developer/closer-curriculum/research/layers/L4-technique/atlas-crossref.md` — THE source-of-truth.
- `~/Developer/closer-curriculum/research/layers/L4-technique/mechanism.md`.
- `~/Developer/closer-curriculum/research/layers/L4-technique/failure-modes.md`.
- `~/Developer/closer-curriculum/curriculum/decks/atlas-techniques.csv` — SRS deck.
- `~/Developer/closing-evidence-atlas/taxonomy/techniques.md` — Atlas master.
- All 11 extracts referencing Atlas techniques.

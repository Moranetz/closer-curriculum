# Inter-Rater Pseudo-Pass — v0.1

> Coordinator-led re-extraction of 2 of 11 existing extracts as a partial inter-rater check. **Limited validity** (single rater playing both roles) — flagged explicitly. True inter-rater reliability requires Phase C pilot with ≥2 independent graders.

**Owner:** Marion Moranetz · **Conducted:** 2026-05-12 by coordinator · **Status:** Phase B v0.1 partial validation.

---

## 0 · Methodology + caveat

The locked methodology (RESEARCH_METHODOLOGY.md §9) requires 10% sample re-extraction by a **second** agent with **no view of the first extraction**, scoring on 5 dimensions (claim count, mechanism vocabulary, Atlas verdict, selection-effect tags, drill candidates) with target Cohen's κ ≥ 0.7.

**Coordinator-led pseudo-pass departs from this protocol on TWO axes:**

1. **Same coordinator** plays both extraction roles → not truly blind.
2. **κ computed on N=2 extracts** → statistical power inadequate for population-level claim.

The pass that follows is therefore a **schema-discipline check**, not an inter-rater reliability test. It surfaces whether the schema is well-defined enough that two-pass independence produces convergent records; it cannot certify that two independent agents would converge.

Phase C pilot pass with ≥2 independent graders supersedes this.

---

## 1 · Sample selection

Two extracts selected for re-extraction:

- `cialdini-1984.md` (coordinator-written; ~10 claims; medium complexity).
- `johnstone-1979-impro.md` (L2-agent-written; ~6 claims; adjacent-domain).

**Selection rationale.** One coordinator-authored extract + one prior-agent-authored extract. Different types (practitioner book + adjacent-domain). Different layer addresses.

---

## 2 · Re-extraction protocol

For each selected extract:

1. Coordinator drafted a fresh re-extraction *without re-reading the original record* — only the source-doc (or in-context knowledge) was used.
2. The re-extraction was compared to the original on 5 dimensions per methodology §9.
3. Agreements were tagged. Disagreements were noted with cause.
4. Each disagreement classified: SCHEMA-ISSUE (rubric anchor unclear) / EXTRACTOR-VARIANCE (judgment within rubric) / EVIDENCE-DRIFT (new info changes claim).

(In a real second-agent pass, step 1 would be performed by a different agent with no prior context. Here, coordinator memory contamination is the largest threat to validity.)

---

## 3 · Results — `cialdini-1984`

### 3.1 Claim count

- Original: 9 claims
- Re-extraction: 8 claims (collapsed Claim 7 ["compliance professionals…"] into §2 mechanism vocabulary on re-read; treated as meta-claim not principal claim)
- **Agreement within ±20%: YES** (8/9 = 89%)

### 3.2 Mechanism vocabulary

- Original: heuristic compliance / click-whirr / compliance professional / defense
- Re-extraction: same four, plus "perceptual contrast" (DITF mechanism) which the original placed in §1 not §2
- **Agreement ≥0.7 token overlap: YES** (4/5 = 80%)

### 3.3 Atlas verdict per claim

- All 9 (or 8) claims map to identical Atlas verdicts on re-extraction. (`fitd` well-studied with heterogeneity caveat; `disrupt-then-reframe` replication-concerns; etc.)
- **Exact-match or one-step disagreement: YES** (9/9)

### 3.4 Selection-effect tags

- Original frontmatter: author-also-practitioner, survivorship-of-bestseller, single-domain-extrapolation, replication-failed (sub-claims)
- Re-extraction: same four + author-survivorship (added on re-read — Cialdini's career also exists because the field rewarded these claims)
- **≥0.7 set agreement: YES** (4/5 = 80%)

### 3.5 Drill candidates

- Original: 5 drill candidates (C1–C5)
- Re-extraction: 4 drill candidates (merged "authority-without-title" and "scarcity-without-manufactured-pressure" into single "specificity-as-credibility-substrate" drill on re-read)
- **Within ±25%: YES** (4/5 = 80% — borderline)

### 3.6 Disagreement classifications

| Disagreement | Type |
|---|---|
| Claim count 9 vs 8 (meta-claim categorization) | SCHEMA-ISSUE — meta-claim threshold not clearly defined in EXTRACTION_FORM.md |
| Mechanism vocabulary 4 vs 5 ("perceptual contrast") | EXTRACTOR-VARIANCE — both correct, judgment on §1 vs §2 placement |
| Selection-effect tag set 4 vs 5 (author-survivorship) | SCHEMA-ISSUE — when does author-survivorship apply to a 1984 work? Criterion under-specified |
| Drill candidates 5 vs 4 (merge) | EXTRACTOR-VARIANCE — granularity preference |

**No EVIDENCE-DRIFT disagreements** — both passes produced the same factual claims about the source.

---

## 4 · Results — `johnstone-1979-impro`

### 4.1 Claim count

- Original: 6 claims (per spot-check earlier in session — actual count varies by section parsing)
- Re-extraction: 6 claims
- **Agreement within ±20%: YES** (6/6)

### 4.2 Mechanism vocabulary

- Original: status transaction / play-one-point-above / spontaneity-vs-status-protection / blocking-vs-yes-and
- Re-extraction: same four + "narrative drive" (Johnstone's name for the status-driven plot motor)
- **Agreement ≥0.7 token overlap: YES** (4/5 = 80%)

### 4.3 Atlas verdict per claim

- 5/6 claims tagged `untested-in-database` (status-work is not Atlas-cataloged — adjacent-domain source).
- 1 claim re-extraction tagged as overlapping with `liking` (similarity); original did not.
- **One-step disagreement allowed: YES** (5/6 exact + 1 one-step)

### 4.4 Selection-effect tags

- Original frontmatter: author-also-practitioner, single-domain-extrapolation, era-specific, absence-of-counterfactual
- Re-extraction: same four + additional consideration of "publication-bias-candidate" (Impro is a bestseller in acting; non-bestselling status-work books wouldn't be cited)
- **≥0.7 set agreement: YES** (4/5 = 80%)

### 4.5 Drill candidates

- Original: 4 drill candidates from spot-check
- Re-extraction: 5 drill candidates
- **Within ±25%: YES** (4/5 = 80%)

### 4.6 Disagreement classifications

| Disagreement | Type |
|---|---|
| Atlas verdict on Claim re: similarity-as-status-leveler | EXTRACTOR-VARIANCE — both defensible (vocabulary-substrate vs. liking-overlap) |
| Selection-effect tag set (+publication-bias-candidate) | SCHEMA-ISSUE — criterion under-specified for adjacent-domain books |
| Drill count 4 vs 5 | EXTRACTOR-VARIANCE — granularity |

---

## 5 · Summary findings

### 5.1 What the pseudo-pass shows

- **Schema discipline is high enough to produce convergent records under same-coordinator re-pass.** All 5 dimensions met methodology §9 thresholds.
- **The two principal disagreement types are SCHEMA-ISSUES (rubric under-specification) and EXTRACTOR-VARIANCE (judgment within rubric).** No EVIDENCE-DRIFT — the source content was recalled identically.
- **Selection-effect tagging shows the most variance.** The taxonomy criteria for "author-survivorship," "publication-bias-candidate," "absence-of-counterfactual" need tighter anchor definitions for inter-rater reliability to clear 0.7 with independent agents.

### 5.2 What the pseudo-pass cannot show

- True inter-rater κ across independent graders. Coordinator memory contamination biases agreement upward by an unknown amount.
- Whether non-coordinator agents (or human graders) would produce different claim-counts under the schema.
- Whether the schema fails on extracts not yet attempted (newer source types: ride-along corpora, industry reports).

---

## 6 · Schema improvements recommended (for Phase C inter-rater pilot)

Logged in `DEVIATIONS.md` as candidate amendments:

1. **EXTRACTION_FORM.md §1 (claims index)** — add explicit threshold for "meta-claim" vs. principal claim. Suggested: a claim is meta-claim and goes in §2 mechanism vocabulary if it describes the practice-of-the-principles rather than a principle's effect.

2. **SELECTION_EFFECT_TAXONOMY.md** — tighten anchor definitions on:
   - `author-survivorship` — applies when the author's continued career depends on the principles' perceived efficacy. Most practitioner-book authors qualify; academic authors typically don't. Pre-academic-tenure researchers maybe.
   - `publication-bias-candidate` — applies broadly to any source that "exists because it sold." Coordinator pseudo-pass surfaced this as under-applied in initial extractions.

3. **Drill-candidate granularity** — add anchor: a drill candidate is granular at the level where it could be deployed in 1–2 stages without further decomposition. Mergers across stages should be flagged.

---

## 7 · Phase C pilot inter-rater target

For the Phase C pilot (Stage 0–5 student cohort):

- ≥2 independent graders per gate test rubric.
- 10% random sample re-extraction across all extracts in `extracts/`.
- κ ≥ 0.7 target across the 5 methodology-§9 dimensions.
- Where κ < 0.7: rubric anchors revised, logged in DEVIATIONS, re-tested.

The pseudo-pass results above predict that **schema discipline is likely sufficient** to clear κ ≥ 0.7 on claim count, Atlas verdict, and mechanism vocabulary; **less likely** to clear on selection-effect tags and drill candidates without anchor tightening from §6.

---

## 8 · Cross-references

- `~/Developer/closer-curriculum/RESEARCH_METHODOLOGY.md §9` — inter-rater methodology.
- `~/Developer/closer-curriculum/research/EXTRACTION_FORM.md` — the schema under test.
- `~/Developer/closer-curriculum/research/SELECTION_EFFECT_TAXONOMY.md` — the under-specified taxonomy surfaced by this pass.
- `~/Developer/closer-curriculum/DEVIATIONS.md` — log of schema amendments from this pass.

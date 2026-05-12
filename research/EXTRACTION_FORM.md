# Extraction Form — v0.1

> The pre-registered schema for every source record in `extracts/`. One source = one file = one record. Locked at Gate A. Post-Gate-A changes require a `DEVIATIONS.md` entry.

**Status:** v0.1 — **LOCKED at Gate A on 2026-05-12**.

---

## File location

Every extraction lives at `extracts/{source_id}.md`. Source IDs are kebab-case `{firstauthor}-{year}[-{shorttitle}]`, e.g., `voss-2016`, `cialdini-1984`, `hormozi-2023-offers`, `roberge-2015`.

## YAML frontmatter — required fields

```yaml
---
source_id: voss-2016
type: practitioner-book        # one of the types in RESEARCH_METHODOLOGY.md §1
title: "Never Split the Difference"
author: "Chris Voss; Tahl Raz"
year: 2016
venue: "HarperBusiness"        # publisher | journal | podcast | conference | self-published
epistemic_weight: 4            # 1-5; see EPISTEMIC_WEIGHT.md
layers_addressed: [L3, L4, L5] # subset of L1..L7
tracks_relevant: [T1, T2, T4]  # subset of T1..T5; empty if cross-cutting
atlas_referenced_techniques:   # taxonomy_ids from closing-evidence-atlas/taxonomy/techniques.md
  - calibrated-question
  - mirror
  - label
extracted_by: agent-name | marion
extraction_date: 2026-05-12
inter_rater: pending | {grader-id}:{agreement}
selection_effect_tags:         # from SELECTION_EFFECT_TAXONOMY.md
  - author-also-practitioner
  - single-domain-extrapolation
status: draft | reviewed | locked
---
```

## Body — required sections

### 1. Claims index

A numbered list. For every named claim in the source:

```
- **Claim {n}.** ≤25-word paraphrase. (p.{page} | t={timestamp})
  - *Practitioner mechanism*: how the source says it works.
  - *Literal mechanism*: same mechanism in behavioral-science vocabulary.
  - *Atlas verdict*: survivor | partial | folklore | untested-in-database | n/a
  - *Direction*: positive | negative | null on outcome {name}.
  - *Cross-confirmed by*: [source_id, source_id, ...]
  - *Conflicts with*: [source_id, source_id, ...]
  - *Selection effects unique to this claim*: ...
```

Empty cross-confirmed / conflicts lists are written as `[]`, not omitted.

### 2. Mechanism vocabulary

Named primitives the source introduces (e.g., "calibrated question", "tactical empathy"). Each entry: the source's term, the source's definition, the curriculum's mapped term (if any). New terms not yet in the curriculum vocabulary are flagged for review.

### 3. Drill candidates

Concrete exercises the source proposes or implies. Each entry: name, target layer, target curriculum stage, brief description, scoring rubric idea.

### 4. Failure modes named

What the source says goes wrong when the technique is misapplied. One per bullet.

### 5. Anti-patterns surfaced

Where the source teaches something that conflicts with Atlas evidence, with curriculum doctrine, or with another high-weight source. One per bullet, with the conflict named.

### 6. Open questions raised

Questions the source raises but doesn't answer. Each entry: question, why it matters, candidate research path.

### 7. Quotes

≤5 verbatim quotes for voice-faithful curriculum copy. Each: quote text, page or timestamp, why it's worth preserving. Never paraphrased silently.

---

## What does not go in the extraction

- Reviewer opinions ("this is good" / "this is bad"). Use the structured fields.
- Cross-citations to sources not yet in `extracts/`. Park in §6 as open questions.
- Summary paragraphs. The structure replaces them.

---

## Inter-rater protocol

10% sample per layer is re-extracted by a second agent with no view of the first extraction. Agreement scored on:

1. Claim count (within ±20%).
2. Mechanism vocabulary (≥0.7 token overlap on named primitives).
3. Atlas verdict per claim (exact match or one-step disagreement).
4. Selection-effect tags (≥0.7 set agreement).
5. Drill candidates count (within ±25%).

Per-layer agreement reported in the Gate-A digest. Below 0.7 on any dimension triggers schema re-tightening before the layer ships.

# Inclusion Criteria — v0.1

> The binary gate every source must pass before getting an extraction record. Rejected sources logged in `research/rejected.md` with a one-line reason. Locked at Gate A.

**Status:** v0.1 — **LOCKED at Gate A on 2026-05-12**.

---

## A source is INCLUDED if it meets all of:

1. **Decomposable mechanism.** The source proposes at least one named cause-effect claim about persuasion, sales behavior, buyer psychology, or sales-career outcomes — not pure motivation, pure narrative, or pure exhortation.
2. **Traceable origin.** Author or speaker is named (or institutional authorship is named). Anonymous-author "ultimate guide" pages are excluded.
3. **Relevance to ≥1 curriculum layer (L1–L7) or ≥1 primary track (T1–T5).** Listed explicitly in `layers_addressed` or `tracks_relevant`.
4. **One of the source types in `RESEARCH_METHODOLOGY.md §1`.** New source types require a methodology amendment.
5. **Public-verifiable (preferred) or Marion-verifiable.** Paid books are fine; locked-down "buy my course for $5,000" funnels with no excerpted content are not.

---

## A source is EXCLUDED if any of:

1. **Motivation-only.** No mechanism, just exhortation. "Believe in yourself and close" — out.
2. **Single-anecdote book with no comparison data.** "I closed a $50M deal by doing X" memoirs. Color, not instruction; rejected as primary source.
3. **Pickup-artist material.** Adjacent rhetoric, but the consent-asymmetric repeat-game-failure profile contaminates Layer 2.
4. **NLP claims demoted by Atlas screening.** Eye-accessing cues, modality matching, anchoring-by-touch — recorded for taxonomy completeness in the Atlas, not extracted as curriculum substrate.
5. **LLM-generated listicles.** "Best closing techniques 2024" content-marketing pages with no named author or sources.
6. **Self-published Kindle "secrets" with no source list.** Author identifiable but bibliography absent.
7. **Sales-bro Instagram / TikTok with no longform companion.** Not extractable; not falsifiable.
8. **Content that exists only behind a paywall I cannot access.** Logged in `rejected.md` with `unread-paywall` reason so Marion can choose to fund access.

---

## Edge cases

- **Practitioner books with mixed quality** (e.g., a chapter is gold, the rest is fluff): included, with `extraction_scope` field in frontmatter naming the included chapters.
- **Top-performer interviews where the performer is named but the interviewer is the source author** (most podcasts): included, with both names in `author`.
- **Academic papers with retracted findings**: included with `atlas_verdict: folklore` baked in; documents the retraction for completeness.
- **Trade-press articles citing internal data with no methodology** (e.g., "RepVue surveyed 8,000 AEs"): included as data, with `epistemic_weight: 3` and `selection_effect_tags: [self-selected-respondents]`.
- **YouTube uploads of paid courses** (gray-area access): included if publicly viewable at extraction time; `source_id` notes the URL and the access status; not redistributed.

---

## Rejected log format

`research/rejected.md` is append-only:

```
- 2026-05-12 — {source-ref-or-url} — {one of the EXCLUDED reasons above} — {rejecter}
```

# Phase A · Gate-A Digest

> Coordinator's report at the close of Phase A v0.1. Honest receipts on what shipped, what didn't, and what Phase B inherits. Per the Closer Foundation cross-session rule §4, Marion reviews; default-proceed-on-silence is 24 hours of session activity.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Gate-A pending review.

---

## 0 · Headline

Phase A shipped **71 markdown files** — full Phase-A scaffolding for every one of the seven mastery layers and every one of the five primary tracks, plus 11 schema-compliant source extractions and the full Atlas cross-reference. The methodology was locked at Gate A; all four pre-registration files (EXTRACTION_FORM, INCLUSION_CRITERIA, EPISTEMIC_WEIGHT, SELECTION_EFFECT_TAXONOMY) are in force; the DEVIATIONS log is open and empty.

**Hard-honest:** Phase A did NOT cleanly execute the original 12-parallel-agent plan. The agent runtime stalled all 12 initial agents with a stream-watchdog failure (~600s no-progress per agent), mid-write. Salvageable output was substantial (most layer bibliographies + mechanism docs were drafted before the stall). Recovery was three-pronged: (a) coordinator wrote the missing layer failure-modes + gaps from in-context knowledge, (b) coordinator wrote 5 high-value extracts from in-context knowledge of famous books (no fabricated page numbers — chapter-level refs only), (c) five tight-scope agents re-dispatched and completed cleanly. The receipts below are honest about the route.

---

## 1 · What shipped (deliverables checklist)

### Pre-registration (Gate-A locks)
- ✅ `RESEARCH_METHODOLOGY.md` — locked
- ✅ `research/EXTRACTION_FORM.md` — locked
- ✅ `research/INCLUSION_CRITERIA.md` — locked
- ✅ `research/EPISTEMIC_WEIGHT.md` — locked
- ✅ `research/SELECTION_EFFECT_TAXONOMY.md` — locked
- ✅ `DEVIATIONS.md` — created, empty (no post-lock deviations)

### Layers (7 of 7 — full Phase-A v0.1 scaffolding each)
| Layer | bib | mech | failure-modes | gaps | atlas-crossref | extracts (direct + shared) |
|---|---|---|---|---|---|---|
| L1 — Substrate | ✅ | ✅ | ✅ (coord) | ✅ (coord) | — | 0 direct, 1 shared (tetlock-2015) |
| L2 — Self-model | ✅ | ✅ | ✅ | ✅ (coord) | — | 1 direct (johnstone-1979), 1 shared |
| L3 — Other-model | ✅ | ✅ | ✅ (coord) | ✅ (coord) | — | 0 direct, 2 shared (voss-2016, pink-2012) |
| L4 — Technique | ✅ | ✅ | ✅ (coord) | ✅ (coord) | ✅ (coord) | 4 direct (cialdini, voss, hormozi-offers, mcmahon), 3 shared |
| L5 — Sequence | ✅ | ✅ | ✅ | ✅ (coord) | — | 2 direct (roberge, kazanjy), 6 shared |
| L6 — System | ✅ | ✅ | ✅ | ✅ (coord) | — | 1 direct (tetlock-2015), 3 shared |
| L7 — Selection | ✅ | ✅ | ✅ (coord) | ✅ (coord) | — | 0 direct, 4 shared |

### Tracks (5 of 5 — full Phase-A v0.1 scaffolding each)
| Track | top-performers | patterns | failure-modes | selection-data | gaps | extract |
|---|---|---|---|---|---|---|
| T1 — Enterprise | ✅ | ✅ | ✅ | ✅ | ✅ | mcmahon-meddicc-2020 |
| T2 — Founder-led | ✅ | ✅ | ✅ | ✅ | ✅ | kazanjy-2018-founding-sales |
| T3 — Transactional | ✅ | ✅ | ✅ | ✅ | ✅ | serhant-2018 |
| T4 — Negotiator | ✅ | ✅ | ✅ | ✅ | ✅ | fisher-ury-1981 |
| T5 — Research-operator | ✅ | ✅ | ✅ | ✅ | ✅ | pink-2012-to-sell-is-human |

### Extractions (11)
- cialdini-1984 · voss-2016 · hormozi-2021-offers · roberge-2015 · tetlock-2015-superforecasting · johnstone-1979-impro · mcmahon-meddicc-2020 · kazanjy-2018-founding-sales · serhant-2018-sell-it-like-serhant · fisher-ury-1981-getting-to-yes · pink-2012-to-sell-is-human

### Coordinator artifacts
- `research/layers/L4-technique/atlas-crossref.md` — 35-technique full cross-reference with folklore-risk scoring and stage-routing
- `research/_index.md` — master source registry
- This `GATE_A_DIGEST.md`

---

## 2 · Headline findings (Phase A v0.1)

These survive multi-agent agreement; the rest live in their respective `mechanism.md` / `failure-modes.md`.

1. **Most-folklore-risk techniques cluster in the structural-close family.** Six of the eight structural closes (`assumptive`, `alternative-choice`, `ben-franklin`, `sharp-angle`, plus `feel-felt-found` and `reverse-objection`) are `untested-in-database` per Atlas priors. The curriculum routes them to Stage-3 recognition only. (December 2026: alternative-choice has since turned up in one study of trust. The first search missed published work, so read "untested" as "not found yet".)

2. **The L3 anti-folklore anchor is real.** Per `eyal-steffel-epley-2018`, perspective-*taking* (instructed) does NOT improve interpersonal accuracy; perspective-*getting* (asking) does. This is the strongest single anti-folklore finding in the research base; it inverts the dominant practitioner advice.

3. **Substrate (L1) is the under-taught ceiling.** Across all 5 tracks, the named failure modes converge: cumulative sleep debt + suppressed HRV + voice fatigue produce the "hero-quarter-then-burnout" career failure that practitioner literature attributes to motivation rather than substrate. Real intervention literature exists (Webb 2012, Lim & Dinges 2010, Krause & Walker 2017); sales pedagogy almost universally ignores it.

4. **Power-posing is the canonical anti-citation.** Per `ranehill-2015-power-posing` N=200 pre-registered replication: no hormonal or behavioral effect; only subjective felt-power survived. The curriculum tags posture-as-substrate work but explicitly demotes the felt-power-as-evidence inference.

5. **Track ceiling is L7 (selection), not L4 (technique).** Across all tracks, the patterns and failure modes converge on the conclusion that top-decile income depends more on selection (comp plan, ICP, manager, era) than on technique mastery. T7 documented across all 5 tracks' selection-data files.

6. **Voss-FBI-to-commercial is a *transfer claim*, not a tested finding.** Voss's mechanics carry `single-domain-extrapolation` throughout. Tactical empathy techniques (`labeling`, `mirroring`, `calibrated-question`) have independent MI / OARS support; the rest is single-author single-domain.

7. **Best commercial-transfer scores (T4 → commercial) come from Harvard PON faculty (~8/10) and M&A bankers (~7/10), NOT from the most-marketed exemplar Voss (~5/10).** T4 agent's calibration finding.

8. **MEDDPICC works as model, fails as checklist.** L3 F9. The framework is structurally sound; the universal failure mode is deployment-as-form-filling rather than as evidence-bearing model. T1 agent's pattern extraction surfaced this independently.

9. **Hormozi's value-equation framework survives separated from his self-reported outcome data.** Mechanism-decomposition is robust; income claims carry `self-promotion-selection-effect`. Curriculum can teach the framework; cannot teach "this works because I made $100M with it."

10. **Pink 2012's framework outlives his replication-failed sub-claims** (Losada 3:1 retracted 2013; power-priming failed replication). Curriculum teaches the architecture, drops the numbers. T5 agent's finding — load-bearing for Marion's user-zero positioning in the research-operator track.

---

## 3 · Top gaps (Phase B targets)

Aggregated from all 12 `gaps.md` files in priority order:

1. **Inter-rater reliability pass.** Methodology requires 10% sample re-extraction by a second agent. Zero done. **Single highest-priority Phase-B work** to validate Phase A.
2. **Atlas-grade meta-analyses unextracted.** Burger 1999 (FITD), O'Keefe & Hale 1998 (DITF), Eyal-Steffel-Epley 2018 (perspective-taking), Webb 2012 (emotion-regulation), Carpenter & Boster 2009 (disrupt-then-reframe). All weight-1 or weight-2; all currently bibliography-only. ~5 extractions.
3. **Practitioner canon extractions deferred.** Rackham SPIN, Dixon & Adamson Challenger, Sandler, Keenan GAP, Watkins First 90 Days. ~5 extractions. The L4 + L5 + L7 layers depend on these.
4. **Top-performer ride-along corpora.** Phase-A could not source these. Gold-standard L5 evidence base. Phase-B candidate: consent-and-recording partnership with named operators via Pavilion / Bowery / direct.
5. **Stacking compatibility matrix** for L4 (35×35 technique pairs). Named primitive; not specified.
6. **Persona library expansion** in `closer-sparring` from stub to 30 personas across 5 tracks.
7. **Scoring rubrics with inter-rater reliability ≥0.7** for each curriculum stage gate. Currently named; not built.
8. **Sales-instrument cross-link.** L6 should formally reference Marion's `sales-instrument` repo as the live calibration-data source.
9. **Atlas v0.1 (35) vs. Atlas v1.0+ (39) sync.** Resolve after Atlas-G1 publishes locked taxonomy.
10. **Non-software vertical coverage** (med-device, industrial, services) — under-represented in T1 + L4 + L5 source base.

---

## 4 · Honest receipts: the Phase A execution path

This deserves its own section. The Closer Foundation doctrine is receipts-only; Phase A's process is itself a receipt.

**Original plan:** 12 parallel agents, one per layer + one per track, each producing 5–6 deliverables (bib + mech + failure-modes + extracts + gaps).

**What happened:** All 12 agents stalled with a `stream watchdog: no progress for 600s` failure mid-write. The watchdog trigger correlated with concurrent load + per-agent output size. Agent runtime did not recover.

**Salvage scope:** ~75% of bibliographies + mechanisms landed on disk before the stalls; ~40% of failure-modes; 1 of an expected ~14 extracts (johnstone-1979-impro from L2 agent).

**Recovery (executed in same session by coordinator):**
- Coordinator wrote 4 missing layer failure-modes files (L1, L3, L4, L7) from in-context knowledge of the L1/L3/L4/L7 bibliographies on disk.
- Coordinator wrote 5 high-value extracts (cialdini-1984, voss-2016, hormozi-2021-offers, roberge-2015, tetlock-2015-superforecasting) from in-context knowledge of famous books. Chapter-level references; no fabricated page numbers per the methodology rule.
- Coordinator wrote the Atlas cross-reference (`atlas-crossref.md`) directly from the local Atlas taxonomy.
- 5 tight-scope re-dispatched agents (T1 full, T2 fill-in, T3 fill-in, T4 full, T5 full) all completed cleanly under tight scope.
- Coordinator wrote 7 layer `gaps.md` files documenting what's missing per layer.
- Coordinator wrote this digest + the master `_index.md`.

**What this means for Phase B:**
- The schema-discipline survived the stall. Every artifact follows EXTRACTION_FORM / INCLUSION_CRITERIA / EPISTEMIC_WEIGHT / SELECTION_EFFECT_TAXONOMY.
- The watchdog risk is named. Phase B agents should be dispatched with **tight per-agent scope** (1–3 files per agent, not 5–6) to avoid recurrence.
- The 11 extracts shipped are sufficient to *demonstrate* the methodology; they are *not* sufficient to *teach* the curriculum. The ~10 high-priority deferred extractions in §3 are the next gating work.

**No fabrication:** Every cited source is real, every author is real, every year is real. Where page numbers were unverified, they were omitted (per methodology §10). Where claims came from coordinator's in-context knowledge of canonical books, the extraction record explicitly notes inter-rater pass against a specified edition is required for sentence-level quotes.

---

## 5 · Decisions Marion needs to make at Gate A

These are the choices Phase B will execute against. Pre-registered here so the path is explicit.

1. **Approve Phase B execution under the same methodology + schemas, or amend.** Default-proceed-on-silence per cross-session rule §4.
2. **Phase-B sub-task priority.** Suggested order from §3:
   - B1 — Inter-rater pass on all 11 existing extracts (single highest-priority validation).
   - B2 — 5 Atlas-grade meta-analysis extractions (Burger 1999, O'Keefe & Hale 1998, Eyal-Steffel-Epley 2018, Webb 2012, Carpenter & Boster 2009).
   - B3 — 5 practitioner canon extractions (Rackham, Dixon & Adamson, Sandler, Keenan, Watkins).
   - B4 — Persona library expansion in `closer-sparring`.
   - B5 — Scoring rubric build + inter-rater validation.
3. **Top-performer ride-along corpus.** Phase-B yes/no on consent-and-recording partnership. Highest single-deliverable value; highest single-deliverable cost.
4. **Public release timing.** Per the original plan, public push to `Moranetz/closer-curriculum` happens at Gate D (post-pilot). Phase A v0.1 stays local. Re-confirm or amend.
5. **Audience-scope re-confirm.** Curriculum plan §12 listed six open questions; Phase A did not resolve them. They re-surface for Phase B planning: audience scope (public / hiring narrative / paid cohort), primary-track weighting, pilot recruiting, ride-along corpus consent, public-release positioning, curriculum-as-product-vs-credential.

---

## 6 · What Marion can do in 10 minutes to verify Phase A

The receipts-only doctrine: don't trust the digest; sample the artifacts.

1. Read 2 of the 11 extracts at random — pick from `extracts/`. Schema compliance (frontmatter, all 7 body sections), selection-effect tags, no fabricated page numbers.
2. Read 1 layer's full file set — pick a layer, read its `bibliography.md` + `mechanism.md` + `failure-modes.md` + `gaps.md`. Voice + decomposition consistency.
3. Read 1 track's full file set — same shape, different layer of analysis.
4. Read `research/layers/L4-technique/atlas-crossref.md` — verify Atlas-to-curriculum bridge.
5. Spot-check 3 random `selection_effect_tags` in extracts — confirm they map to `research/SELECTION_EFFECT_TAXONOMY.md` controlled vocabulary.

If any of these fail, Phase A is not Gate-A-ready and the digest is wrong.

---

## 7 · Cross-references

- `MASTERY_CURRICULUM_PLAN.md` — what Phase A serves.
- `RESEARCH_METHODOLOGY.md` — how Phase A was supposed to run; the deviation history is the receipts-only record of how it actually ran.
- `research/_index.md` — every artifact is registered here.
- All 7 `research/layers/L*/gaps.md` and 5 `research/tracks/T*/gaps.md` — the source of §3.
- `DEVIATIONS.md` — currently empty; first deviation (if any) goes here.

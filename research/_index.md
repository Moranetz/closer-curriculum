# Master Source Registry

> Coordinator-maintained registry of every source extracted to schema, every per-layer/per-track artifact, and every cross-link. Auto-updated at the end of each Phase. Read this first when navigating the research base.

**Owner:** Marion Moranetz · **Last sync:** 2026-05-12 by coordinator (post-stall recovery). **Status:** Phase A v0.1 — Gate-A pending Marion's review.

---

## 0 · Repo snapshot

```
~/Developer/closer-curriculum/
├── MASTERY_CURRICULUM_PLAN.md
├── RESEARCH_METHODOLOGY.md
├── DEVIATIONS.md                                  # empty; Gate-A locked
├── research/
│   ├── EXTRACTION_FORM.md                         # locked at Gate A
│   ├── INCLUSION_CRITERIA.md                      # locked
│   ├── EPISTEMIC_WEIGHT.md                        # locked
│   ├── SELECTION_EFFECT_TAXONOMY.md               # locked
│   ├── _index.md                                  # this file
│   ├── layers/L1..L7/                             # 28 + 1 (L4 atlas-crossref) files
│   └── tracks/T1..T5/                             # 25 files
├── extracts/                                       # 11 source records
└── curriculum/                                     # Phase B target — empty
```

Total Phase A v0.1 file count: **71 markdown files** (excluding the 4 pre-registration schemas + 2 plan/methodology docs).

---

## 1 · Extraction records (11)

Sorted by source_id. Each record at `extracts/{source_id}.md`.

| source_id | type | title | year | weight | layers | tracks | tags (selection-effect) | status |
|---|---|---|---|---|---|---|---|---|
| **cialdini-1984** | practitioner-book | Influence: The Psychology of Persuasion | 1984/2021 | 4 | L3, L4 | T1–T5 | author-also-practitioner, survivorship-of-bestseller, single-domain-extrapolation, replication-failed (sub-claims) | draft |
| **fisher-ury-1981-getting-to-yes** | practitioner-book | Getting to Yes | 1981 | 3 | L3, L4, L5 | T4 | author-also-practitioner, single-domain-extrapolation, era-specific, survivorship-of-bestseller, absence-of-counterfactual | draft |
| **hormozi-2021-offers** | practitioner-book | $100M Offers | 2021 | 4 | L3, L4, L5 | T2, T3, T5 | author-also-practitioner, self-promotion-selection-effect, survivorship-of-bestseller, single-domain-extrapolation, author-survivorship, absence-of-counterfactual | draft |
| **johnstone-1979-impro** | adjacent-domain | Impro: Improvisation and the Theatre | 1979 | 4 | L2, L3, L5 | T1, T2, T4 | author-also-practitioner, single-domain-extrapolation, era-specific, absence-of-counterfactual | draft |
| **kazanjy-2018-founding-sales** | practitioner-book | Founding Sales | 2018/2021 | 4 | L5, L6, L7 | T2 | author-also-practitioner, single-domain-extrapolation, author-survivorship, survivorship-of-bestseller | draft |
| **mcmahon-meddicc-2020** | practitioner-book | MEDDICC (Andy Whyte) | 2020 | 4 | L3, L4, L5, L6 | T1 | author-also-practitioner, single-domain-extrapolation, industry-specific, confounded-by-product-fit, author-survivorship, era-specific | draft |
| **pink-2012-to-sell-is-human** | practitioner-book | To Sell Is Human | 2012 | 3 | L2, L3, L4 | T5 | author-also-practitioner, survivorship-of-bestseller, era-specific (with replication-failed sub-claims: Losada 3:1, power-priming) | draft |
| **roberge-2015** | practitioner-book | The Sales Acceleration Formula | 2015 | 3 | L5, L6, L7 | T1, T2 | author-also-practitioner, single-domain-extrapolation, survivorship-of-bestseller, era-specific, confounded-by-product-fit | draft |
| **serhant-2018-sell-it-like-serhant** | practitioner-book | Sell It Like Serhant | 2018 | 4 | L4, L5 | T3 | author-also-practitioner, self-promotion-selection-effect, single-domain-extrapolation, lifestyle-influencer-effect | draft |
| **tetlock-2015-superforecasting** | practitioner-book | Superforecasting | 2015 | 2 | L2, L6, L7 | T1, T2, T4, T5 | author-also-practitioner, survivorship-of-bestseller, single-domain-extrapolation | draft |
| **voss-2016** | practitioner-book | Never Split the Difference | 2016 | 4 | L3, L4, L5 | T1, T2, T4 | author-also-practitioner, single-domain-extrapolation, survivorship-of-bestseller, absence-of-counterfactual, era-specific | draft |

**Weight distribution:** weight-2: 1 · weight-3: 3 · weight-4: 7 · weight-5: 0.
**Atlas-relevant:** 9 of 11 extracts reference Atlas taxonomy_ids.
**Inter-rater status:** all 11 are `pending` — 10% re-extraction sample not yet run.

---

## 2 · Layer artifacts (29 files)

Each layer has `bibliography.md`, `mechanism.md`, `failure-modes.md`, `gaps.md`. L4 additionally has `atlas-crossref.md`.

| Layer | Bibliography sources | Mechanism primitives | Failure modes | Gaps documented | Extracts owned (incl. shared) |
|---|---|---|---|---|---|
| **L1 — Substrate** | ~20 | 6–7 (AROUSAL-FLOOR, RECOVERY-RATE, BREATH-CARRY, VOCAL-RANGE, WORKING-MEMORY-CAPACITY, AFFECT-REREGULATION-LATENCY) | 12 | 13 | (none direct; tetlock-2015 cross-relevant) |
| **L2 — Self-model** | ~20 | 4–7 (STATUS-POSTURE, CALIBRATION-ERROR, TELLS-INVENTORY, MIRROR-FIDELITY, AFFECT-LITERACY) | named in failure-modes.md (~12+ items) | 13 | johnstone-1979-impro, tetlock-2015 (shared) |
| **L3 — Other-model** | ~20 | 4–7 + appraisal/valence/certainty/agency (Persuasion-Max-compatible) + STAKEHOLDER-GRAPH, FIRING-CRITERIA | 12 | 13 | voss-2016 (shared), pink-2012 (shared) |
| **L4 — Technique** | ~25 + Atlas-crossref | RECOGNITION, DELIVERY, RECOVERY, CONTRAINDICATION, STACKING | 13 | 18 | cialdini-1984, voss-2016, hormozi-2021-offers, mcmahon-meddicc-2020, pink-2012 (shared), serhant-2018 (shared), fisher-ury-1981 (shared) |
| **L5 — Sequence** | ~20 | 4–7 (CADENCE, STAGE-TRANSITION-CRITERIA, NEXT-STEP-ANCHORING, OBJECTION-PREEMPTION, CHAMPION-INSTALLATION, MUTUAL-ACTION-PLAN, DISQUALIFICATION-VELOCITY) | named in failure-modes.md | 17 | roberge-2015, kazanjy-2018, fisher-ury-1981 (shared), mcmahon-meddicc-2020 (shared), hormozi-2021-offers (shared), voss-2016 (shared), serhant-2018 (shared), johnstone-1979 (shared) |
| **L6 — System** | ~20 | 4–7 (PIPELINE-COVERAGE-RATIO, FORECAST-CALIBRATION, DISQUALIFICATION-VELOCITY, ACTIVITY-YIELD-RATIO, COMMIT/UPSIDE/BEST-CASE-RIGOR, TERRITORY-MATH) | named in failure-modes.md | 15 | tetlock-2015, roberge-2015 (shared), kazanjy-2018 (shared), mcmahon-meddicc-2020 (shared) |
| **L7 — Selection** | ~20 | 6–7 (COMP-PLAN-DISTORTION, ICP-FIT, MARKET-TIMING, MANAGER-COACHING-DELTA, TERRITORY-LUCK, RAMP-AND-TENURE-RISK, EXIT-OPTION-VALUE) | 13 | 20 | tetlock-2015 (shared), roberge-2015 (shared), kazanjy-2018 (shared), mcmahon-meddicc-2020 (shared); plus all 5 tracks' `selection-data.md` |

---

## 3 · Track artifacts (25 files)

Each track has `top-performers.md`, `patterns.md`, `failure-modes.md`, `selection-data.md`, `gaps.md`. One extract per track.

| Track | Top performers named | Patterns (≥3 supporters) | Failure modes | Gaps | Owned extract |
|---|---|---|---|---|---|
| **T1 — Enterprise** | 8 (Roberge, McMahon, Iannarino, Orlob, Holland, Mehta, Sanders, Reimer) | 8 | 12 | 8 | mcmahon-meddicc-2020 |
| **T2 — Founder-led** | (count from T2 top-performers.md) | 5 | 12 | 10 | kazanjy-2018-founding-sales |
| **T3 — Transactional** | (multi-domain) | 5 | 10 | 15 | serhant-2018-sell-it-like-serhant |
| **T4 — Negotiator** | 8 (Voss, Ury, Buchheit, Mnookin, Diamond, Noesner, Rohatyn, Camp-lineage) | 6 | 12 | 10 | fisher-ury-1981-getting-to-yes |
| **T5 — Research-operator** | 7 (Cialdini, Voss, Hormozi, Ogilvy, Pink, Iannarino, Schwartz) | 4 | 12 | (multi-section) | pink-2012-to-sell-is-human |

---

## 4 · Atlas cross-reference state

- `~/Developer/closer-curriculum/research/layers/L4-technique/atlas-crossref.md` — full 35-technique table with per-technique L4 mapping + folklore-risk + Stage-3/4/5 routing.
- Atlas v0.1 taxonomy locked at 35 techniques. Closer Foundation memory notes Atlas grew to 39 during cataloging; sync after Atlas-G1 publishes v1.0.
- 6 folklore-risk-`high` techniques flagged (`assumptive`, `alternative-choice`, `ben-franklin`, `sharp-angle`, `feel-felt-found`, `reverse-objection`). Routed to Stage-3 recognition-only until Atlas-G3 verdict.

---

## 5 · Conflicts and known overlaps

- **`voss-2016`** appears in L3, L4, L5, and T1, T2, T4. Single extract; multiple cross-references. No duplicate extractions.
- **`roberge-2015`** appears in L5, L6, L7, and T1, T2. Single extract.
- **`tetlock-2015-superforecasting`** appears in L2, L6, L7, and T1, T2, T4, T5. Cross-layer source.
- **`fisher-ury-1981`** appears in T4 and L3/L4/L5 (shared). Single extract owned by T4 agent.
- **`pink-2012-to-sell-is-human`** appears in T5 owner; L2/L3/L4 share. T5 explicitly avoided `cialdini-1984` collision by selecting Pink.
- The L4 agent's pre-stall planned `cialdini-1984` extraction was completed by coordinator instead. No duplicate.
- Atlas taxonomy version skew: v0.1 (35) here vs. v1.0+ (39) in Atlas program memory. Pending Atlas-G1 publish.

---

## 6 · What is NOT in the registry yet (Phase B work)

Compiled across all layer/track `gaps.md` files. Priority order:

**Extractions deferred (highest-value):**
1. Burger 1999 FITD meta-analysis (Atlas weight-1, L4)
2. O'Keefe & Hale 1998 DITF meta-analysis (Atlas weight-1, L4)
3. Eyal-Steffel-Epley 2018 perspective-taking meta-analysis (anti-folklore L3 anchor)
4. Webb 2012 emotion-regulation meta-analysis (L1 weight-1)
5. Rackham 1988 *SPIN Selling* (L4/L5)
6. Dixon & Adamson 2011 *Challenger Sale* (L4/L5)
7. Watkins 2013 *First 90 Days* (L7)
8. Moore 1991/2014 *Crossing the Chasm* (L7)
9. Friestad & Wright 1994 persuasion-knowledge-model (L3)
10. RepVue / Bridge Group / Pavilion benchmarking reports (L7)

**Inter-rater pass:** 10% sample re-extraction required across all 11 extracts before Phase-B start.

**Top-performer ride-along corpora:** named gap across L5, T1, T2, T4. Cannot be filled with existing public sources; Phase-B candidate requires consent-and-recording partnership.

**Persona library expansion** in `closer-sparring`: stub-only as of Phase A end. Phase B target: 30 personas across the 5 tracks.

---

## 7 · How this index is maintained

- After every new extraction: append row to §1.
- After every layer / track update: re-sync §2 / §3 row.
- After every Atlas Phase-3 verdict batch: re-sync §4.
- After every coordinator pass: review §5 for new conflicts.
- After every Phase gate: roll forward §6.

Deviations to this maintenance protocol logged in `DEVIATIONS.md`.

---

## 8 · Cross-references

- `~/Developer/closer-curriculum/MASTERY_CURRICULUM_PLAN.md` — the curriculum the research substrate serves.
- `~/Developer/closer-curriculum/RESEARCH_METHODOLOGY.md` — the methodology.
- `~/Developer/closer-curriculum/research/EXTRACTION_FORM.md` — the schema every extract follows.
- `~/Developer/closing-evidence-atlas/taxonomy/techniques.md` — the Atlas source-of-truth.
- `~/Developer/closer-foundation/SERIES_PLAN.md` — umbrella program.

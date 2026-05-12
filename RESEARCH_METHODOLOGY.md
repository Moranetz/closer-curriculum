# Research Methodology

> How Phase A of the Mastery Curriculum is researched: method per source type, pre-registered extraction form, parallelism plan, and storage architecture. Atlas discipline applied to a wider source base.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** v0.1 — **LOCKED at Gate A on 2026-05-12**. Post-lock deviations logged in `DEVIATIONS.md`.

---

## 0 · Hard premise

A literature review that doesn't pre-register its extraction schema produces notes that drift with the reviewer's mood. The Atlas already proved this discipline pays off in a sales-research context. This document extends the same discipline to the seven mastery layers and five primary tracks, with one extraction form, one inclusion gate, and one storage convention.

The methodology is optimized for two things simultaneously:

1. **Efficiency.** Read each source once, extract everything that fits the schema in one pass, never re-read for a different question. Parallelize across independent layers and tracks.
2. **Effectiveness.** Every claim that enters the curriculum carries its provenance, its epistemic weight, its Atlas verdict (if applicable), and its selection-effect tags. No claim survives a downstream audit just because it appeared in the notes.

---

## 1 · Method per source type

Source types differ in epistemic weight, format, throughput, and what they can validly contribute. Each gets a different method.

| Source type | Tool stack | Throughput | What it can validly contribute |
|---|---|---|---|
| **Pre-registered meta-analyses + replications** | Atlas already running; structured extraction form; Bayesian aggregation | 1–2 hr / paper | Direct evidence on a specific technique (Layer 4); selection-effect-tagged effect sizes |
| **Longitudinal sales-performance studies** | WebFetch + Read + structured extraction; Sales Education Foundation, Forrester, Gartner | 2–3 hr / report | Career-level pattern claims (Layer 6 + 7); top-vs-median differentiators; honest base rates |
| **Top-performer interview corpora (audio/video)** | `yt-dlp` + Whisper + tagged transcript pipeline | 2–3 hr / episode incl. tagging | Pattern hypotheses for Layer 5 + 6; *never* causal claims; survivorship-tagged |
| **Top-performer interview corpora (text)** | Read + structured extraction template; Pavilion / Bowery / Topline.fm archives where transcribed | 1 hr / interview | Same as above, faster throughput |
| **Practitioner canon (books)** | PDF + chapter-by-chapter extraction; per-book *claims index* with Atlas cross-reference | 4–8 hr / book | Named techniques (cross-checked against Atlas); mechanism vocabulary; failure-mode catalogs |
| **Adjacent-domain literature** (trial law, debate, improv, hostage, copywriting) | Same as practitioner canon | 4–8 hr / book | Cross-domain mechanism transfer; calibrates anti-folklore by showing the same skill named differently in 3+ fields |
| **Public speaker corpora** (already in `persuasion-trainer`) | Schema normalization only — already tagged | minutes | Layer 4 drill substrate; example bank for technique recognition |
| **Marion's `sales-instrument` outreach data** | Live schema; already pre-registered | live | Stage-6 calibration baseline; reply-rate ground truth against named techniques |
| **Fresh top-performer ride-along corpus** | Recording + consent + Whisper + per-turn annotation | 8–12 hr / call incl. annotation | Highest-value, highest-cost; gold-standard Layer 5 substrate |
| **Industry data + comp-plan corpora** | RepVue / Glassdoor / public 10-K analysis | 1 hr per source | Layer 7 (selection) ground truth on where top-decile skill maps to top-decile income |

### 1.1 What does *not* count as a source

Pre-registered exclusions, mirrored from the Atlas's anti-folklore stance:

- Motivation-only content (no decomposable mechanism)
- Single-anecdote books with no comparison data
- Pickup-artist material
- NLP claims that failed Atlas screening (eye-accessing cues, modality matching, anchoring-by-touch)
- LLM-generated "best practices" listicles
- Self-published Kindle "sales secrets" with no source list

---

## 2 · One extraction form for every source

Every source — paper, book chapter, interview, transcript — produces exactly one record in `extracts/{source_id}.md` with the schema below. Pre-registered. Locked at Gate A. Deviations logged separately.

The reason it's one schema: comparability. A claim can only be cross-checked against another claim if both were extracted with the same structure.

```yaml
---
source_id: voss-2016                       # canonical short ID, kebab-case
type: practitioner-book                    # see source-type table §1
title: "Never Split the Difference"
author: "Chris Voss; Tahl Raz"
year: 2016
epistemic_weight: 4                        # 1=meta-analysis, 5=anecdotal
layers_addressed: [L3, L4, L5]
tracks_relevant: [T1, T2, T4]
atlas_referenced_techniques:               # taxonomy_ids from Atlas
  - calibrated-question
  - mirror
  - label
  - no-oriented
  - accusation-audit
extracted_by: agent-{name} | marion
extraction_date: 2026-05-12
inter_rater: pending | {grader-id}:{agreement}
selection_effect_tags:
  - author-also-practitioner
  - single-domain-extrapolation (FBI → commercial)
  - survivorship-of-bestseller
status: draft | reviewed | locked
---

## 1. Claims index
For each named claim in the source:

- **Claim 1.** Short paraphrase of the claim (≤25 words). Page / timestamp.
  - *Practitioner mechanism* (as stated in source): ...
  - *Literal mechanism* (translated into behavioral-science vocabulary): ...
  - *Atlas verdict*: survivor | partial | folklore | untested-in-database | n/a
  - *Cross-confirmed by*: list of other source_ids making the same claim
  - *Conflicts with*: list of other source_ids contradicting
  - *Selection effects unique to this claim*: ...
  - *Direction*: positive / negative / null on outcome X

## 2. Mechanism vocabulary
Named primitives the source introduces (e.g., "calibrated question", "tactical empathy", "accusation audit"). Each one mapped to the curriculum's Layer-3/Layer-4 vocabulary.

## 3. Drill candidates
Concrete exercises the source proposes or implies. Tagged with which curriculum stage they could feed.

## 4. Failure modes named
Things the source says go wrong when the technique is misapplied.

## 5. Anti-patterns surfaced
Things the source teaches that conflict with Atlas evidence or with curriculum doctrine (e.g., manipulation reflexes that fail repeat-game).

## 6. Open questions raised
Questions the source raises but doesn't answer. Feeds the curriculum's research gaps.

## 7. Quotes (≤5, with page/timestamp)
For voice-faithful curriculum copy. Never paraphrased silently.
```

### 2.1 The inclusion gate

Before a source gets an extraction record at all, it must pass the inclusion gate documented in `research/INCLUSION_CRITERIA.md` (a published file, pre-registered). The gate is binary; rejected sources are logged in `research/rejected.md` with a one-line reason.

---

## 3 · Method per layer

Each of the seven layers has a different research center-of-gravity. Same extraction form, different source mix.

| Layer | Center of gravity | Primary source types | Estimated source count to saturation |
|---|---|---|---|
| **L1 — Substrate** | Sports science + voice training + emotion-regulation literature | Longitudinal studies; voice-coach manuals; clinical affect-regulation lit | ~20 sources |
| **L2 — Self-model** | Metacognition + acting / improv + Big-5 trait calibration | Adjacent-domain (acting, improv); calibration literature (Tetlock); deliberate-practice (Ericsson) | ~25 sources |
| **L3 — Other-model** | Social cognition + buyer-psychology + Persuasion-Max primitives | Meta-analyses on perspective-taking; B2B-buyer research; Persuasion-Max corpus itself | ~30 sources |
| **L4 — Technique** | Atlas (already running) + practitioner canon | Atlas survivors; Cialdini / Voss / Hormozi / Sandler / SPIN / Challenger / Keenan | ~40 sources (heavy overlap with Atlas) |
| **L5 — Sequence** | Top-performer ride-alongs + interview corpora | Ride-alongs; Roberge; Ross & Lemkin; Pavilion / Bowery interview archives | ~35 sources |
| **L6 — System** | Pipeline mathematics + sales-ops literature | Roberge *Sales Acceleration Formula*; Ross *Predictable Revenue*; CRM-analytics research; calibrated-forecasting (Tetlock again) | ~25 sources |
| **L7 — Selection** | Labor economics + comp-plan analysis + market structure | RepVue data; public 10-K extracts; Bowery / Pavilion comp-plan surveys; industry analyst reports | ~20 sources |

**Total estimated source base:** ~195 sources after dedup. The Atlas covers ~60 of these. The new work is ~135 source records.

---

## 4 · Method per primary track

The five primary tracks (enterprise / founder-led / transactional / negotiator / research-operator) each get a track dossier in `research/tracks/T{n}-{name}/`. Same extraction form, different filter on the source base.

The dossier per track:

1. **Top performers named** — 5–10 named operators per track with public output (interviews, books, talks, deal records).
2. **Per-performer claims index** — what each says they do; what others say they do; what data exists on outcomes.
3. **Pattern extraction** — patterns that show up in ≥3 unrelated top performers in the same track. Anything with only 1–2 supporters is logged as "color, not pattern."
4. **Track-specific failure modes.**
5. **Track-specific Layer-7 selection data** — comp plans, ramp times, quota attainment distributions.

---

## 5 · Parallelism plan

Phase A is mostly independent across layers. Subagents run in parallel without blocking each other.

| Phase A sub-task | Parallelism | Coordination |
|---|---|---|
| **A1.** Source bibliography per layer | 7 agents (one per layer) | Each writes to its layer subdir; coordinator merges into master `_index.md` on completion |
| **A2.** Mechanism decomposition | 7 agents (one per layer); start after A1 | Each writes `layers/L{n}/mechanism.md` |
| **A3.** Top-performer pattern extraction | 5 agents (one per track) | Each writes `tracks/T{n}/patterns.md` |
| **A4.** Failure-mode catalog | 7 agents (one per layer) | Each writes `layers/L{n}/failure-modes.md` |
| **A5.** Atlas cross-referenced technique inventory | 1 agent + Atlas dependency | Writes `layers/L4-technique/atlas-crossref.md`; depends on Atlas Phase-2 partial output |
| **A6.** Drill set per stage | 10 agents (one per curriculum stage) | Each writes `curriculum/stage-{n}/drills.md`; happens after A1–A4 |

**Wall-clock:** if A1, A3, A4 launch concurrently and each agent has ≤10 hours of compute, the bibliography + pattern extraction + failure-mode catalog finish in one calendar day per layer / track. A2 starts on A1 completion. A5 waits on Atlas. A6 waits on everything else.

**Coordinator role.** A lightweight coordinator agent owns the master `_index.md`, runs dedup on source records, flags conflicting extractions between agents, and posts a Gate-A digest when all six A-subtasks are done.

---

## 6 · Pre-registration (Atlas pattern)

The following files are written and locked **before any extraction begins**. After Gate A, changes to these files require an explicit `DEVIATIONS.md` entry, same as the Atlas.

- `research/EXTRACTION_FORM.md` — the schema in §2 above.
- `research/INCLUSION_CRITERIA.md` — what counts as a source; what doesn't.
- `research/EPISTEMIC_WEIGHT.md` — the 1–5 ranking criteria; named so reviewers can audit.
- `research/SELECTION_EFFECT_TAXONOMY.md` — the controlled vocabulary for selection-effect tags.
- `research/DEVIATIONS.md` — empty at start; every later change is logged here.

Why pre-register: a researcher who can re-define the schema mid-stream can produce any conclusion they want. The Atlas exists because Marion does not want to be that researcher.

---

## 7 · Storage architecture

Local-only filesystem, plaintext markdown, grep-able, audit-able, push-to-public when Gate D passes. No databases, no proprietary formats, no cloud lock-in.

```
~/Developer/closer-curriculum/
├── MASTERY_CURRICULUM_PLAN.md          # the curriculum plan (already written)
├── RESEARCH_METHODOLOGY.md             # this file
├── DEVIATIONS.md                       # any post-lock deviations
├── research/
│   ├── EXTRACTION_FORM.md              # schema, pre-registered
│   ├── INCLUSION_CRITERIA.md           # gate, pre-registered
│   ├── EPISTEMIC_WEIGHT.md             # ranking criteria, pre-registered
│   ├── SELECTION_EFFECT_TAXONOMY.md    # controlled vocabulary
│   ├── _index.md                       # master source registry (auto-maintained)
│   ├── rejected.md                     # sources rejected at inclusion gate
│   ├── sources/                        # source-type tag-buckets (cross-links to extracts/)
│   │   ├── meta-analyses/
│   │   ├── longitudinal/
│   │   ├── interviews/
│   │   ├── practitioner-canon/
│   │   ├── adjacent-domains/
│   │   ├── speaker-corpora/
│   │   ├── ride-alongs/
│   │   └── industry-reports/
│   ├── layers/
│   │   ├── L1-substrate/
│   │   │   ├── bibliography.md         # ranked source list, this layer
│   │   │   ├── mechanism.md            # what this layer actually is
│   │   │   ├── top-performer-patterns.md
│   │   │   ├── failure-modes.md
│   │   │   ├── technique-inventory.md  # atlas-cross-referenced
│   │   │   └── drills.md
│   │   ├── L2-self-model/  (same shape)
│   │   ├── L3-other-model/ (same shape)
│   │   ├── L4-technique/   (same shape; heaviest)
│   │   ├── L5-sequence/    (same shape)
│   │   ├── L6-system/      (same shape)
│   │   └── L7-selection/   (same shape)
│   └── tracks/
│       ├── T1-enterprise/
│       │   ├── top-performers.md
│       │   ├── patterns.md
│       │   ├── failure-modes.md
│       │   └── selection-data.md
│       ├── T2-founder-led/ (same shape)
│       ├── T3-transactional/ (same shape)
│       ├── T4-negotiator/  (same shape)
│       └── T5-research-operator/ (same shape)
├── extracts/                           # one .md per source, frontmatter-tagged
│   ├── voss-2016.md
│   ├── cialdini-1984.md
│   ├── hormozi-2023-offers.md
│   ├── roberge-2015.md
│   └── … (~195 files at saturation)
└── curriculum/                         # Phase-A output, not populated yet
    ├── stage-0-substrate/
    ├── stage-1-self-model/
    └── … (10 stages)
```

### 7.1 Why this shape

- **`extracts/` is the source of truth.** Every source has exactly one record. Per-layer and per-track files in `research/` link to extracts; they do not re-state extract content.
- **`research/layers/` and `research/tracks/` are derived views.** A layer's `bibliography.md` is a list of source IDs from `extracts/`, sorted by epistemic weight, with one-line annotations. The same source appears in multiple layer bibliographies; it's a soft link, not a copy.
- **`research/_index.md` is the master registry.** Auto-maintained by the coordinator agent. Lists every source ID, source type, layers addressed, tracks relevant, status (draft / reviewed / locked).
- **`curriculum/` is downstream.** Phase A doesn't touch it. Once the layers and tracks are fully extracted, Phase B uses them to populate `curriculum/stage-{n}/`.

### 7.2 Why filesystem instead of a database

- **Git-versionable.** Every change is diffable. Atlas-style audit trail.
- **Grep-able.** A claim about reciprocity? `grep -r reciprocity extracts/`. Done.
- **No tool lockin.** Markdown survives every editor change.
- **Cheap parallelism.** Subagents write to different files; merges are trivial.
- **Public release ready.** When Gate D passes, the entire repo pushes to `Moranetz/closer-curriculum` with no schema migration.

### 7.3 What lives outside the repo

- **Raw PDFs and audio files** — too large for git; stored in `~/Documents/closer-curriculum-sources/` with the same filename conventions, gitignored.
- **Transcripts of recordings** — committed to repo under `research/sources/{interviews,ride-alongs}/transcripts/` because they're plaintext and small.
- **Whisper output for podcast extraction** — committed under same path; raw audio is not.
- **Marion's `sales-instrument` live data** — stays in `~/Developer/sales-instrument/`; this repo links to it, doesn't copy.

---

## 8 · Single-pass discipline

A source is read once. The extraction form forces the reader to capture everything that might matter on the first pass:

- Claims (with mechanism, verdict, conflicts, selection effects)
- Mechanism vocabulary
- Drill candidates
- Failure modes
- Anti-patterns
- Open questions
- Quotes

Re-reading a source means the extraction form was wrong, which is a Gate-A bug, not a per-source bug. If re-reading happens often, the form gets re-pre-registered with a `DEVIATIONS.md` entry.

This is the largest efficiency lever in the methodology. A 200-source program at 1–8 hours per source is 400–1600 hours of work; halving the re-read rate is hundreds of hours.

---

## 9 · Inter-rater reliability

Subagent extractions are not trusted by default. The reliability protocol:

1. **Random sample.** 10% of extractions per layer are re-extracted by a second agent (different prompt, no view of the first extraction).
2. **Agreement scored** on five dimensions: claim count, mechanism vocabulary, Atlas verdict, selection effects tagged, drill candidates named.
3. **Per-layer agreement reported** in the Gate-A digest.
4. **Below 0.7 agreement** on any dimension triggers schema re-tightening before the layer ships.
5. **Marion spot-checks** ≥3 extractions per layer at her own discretion. Disagreements are logged, not suppressed.

This is the same discipline the Atlas applies. It is the only way to know whether the extraction process is producing signal or noise.

---

## 10 · What I will not do

Named explicitly to prevent drift:

- **Will not summarize sources into the curriculum directly.** Every claim transits through an extraction record first. The curriculum can only cite extract IDs.
- **Will not paraphrase silently.** Quotes are quotes; paraphrases are tagged as such.
- **Will not invent source IDs or page numbers.** Every cite verifiable against the source file in `~/Documents/closer-curriculum-sources/`.
- **Will not let one agent's extraction overwrite another's without conflict logging.** Conflicts are surfaced, not resolved silently.
- **Will not propagate any number from a prior doc version without re-verifying.** Per Marion's standing rule (`never_propagate_unverified_numbers.md`).
- **Will not push public without Gate D approval.** Per Closer Foundation cross-session rule.

---

## 11 · What blocks the start of Phase A

1. Marion's review of `MASTERY_CURRICULUM_PLAN.md` (Gate-A on the curriculum plan itself).
2. Marion's review of this methodology document (the schema lock; once locked, deviations are explicit).
3. The four pre-registration files in §6 (one already linked — `EXTRACTION_FORM.md`; three more to draft: `INCLUSION_CRITERIA.md`, `EPISTEMIC_WEIGHT.md`, `SELECTION_EFFECT_TAXONOMY.md`). I draft these immediately so the lock can happen on Gate A approval.

After lock, Phase A begins with seven parallel layer-bibliography agents, finishing the first deliverable within ~one calendar week of session activity.

---

## 12 · Cross-reference

- `~/Developer/closer-foundation/SERIES_PLAN.md` — umbrella program.
- `~/Developer/closer-curriculum/MASTERY_CURRICULUM_PLAN.md` — the curriculum plan this methodology serves.
- `~/Developer/closing-evidence-atlas/PROTOCOL.md` — Atlas methodology (the discipline this document inherits).
- `~/Developer/closing-evidence-atlas/taxonomy/techniques.md` — 39-technique source-of-truth.
- `~/Documents/closer-curriculum-sources/` — raw PDFs and audio (gitignored, local-only).

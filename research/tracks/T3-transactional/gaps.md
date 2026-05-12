# T3 — Transactional-Volume Closer · Gaps

> What this track does **not** yet have, and what it would take to close each gap. Each gap names the missing artifact, the source class that would fill it, the curriculum stage it blocks, and a candidate research path. Append-only as gaps are surfaced or closed.

**Status:** v0.1 — draft · **Compiled:** 2026-05-12 · **Compiler:** agent-T3-gapfill

---

## Source-coverage gaps

### G1 · Quiet top-producers with no public artifact

**Gap.** The dossier is built from operators who **wrote books, hosted podcasts, or appeared on television**. The publication filter is severe. A median MDRT-Top-of-the-Table member writes nothing public; the same is true of most top floor-producers at single dealerships and most top insurance-agency producers.

**Source class needed.** Direct interviews with MDRT TOT, RIS Honor Roll, Realtor.com Top 1% list members who have **no** existing public artifact — with the operator's named permission, recorded, transcribed.

**Blocks.** Layer-5 (sequence) calibration: the public corpus over-weights the operator-trainer voice; the working operator's voice is under-sampled.

**Path.** Outreach via MDRT regional chapters; offer to publish under partial anonymity (named role, anonymized firm).

### G2 · Industry compliance + enforcement record cross-reference

**Gap.** `failure-modes.md` #3 (compliance-violations-from-pressure) is supported by named cases but not by **base-rate data** — what fraction of T3 producers in each domain have an open or historic regulatory finding? FINRA BrokerCheck and state insurance commissioner records are public, queryable, and would allow base-rate construction.

**Source class needed.** Programmatic extraction of FINRA BrokerCheck and state insurance commissioner enforcement records, aggregated by tenure and production-tier.

**Blocks.** Layer-7 (selection — operator's risk of regulatory action over career) and the honest framing of `failure-modes.md` #3.

**Path.** A 2026-Q3 research pull; FINRA API is well-documented; state insurance data is more fragmented.

### G3 · Modern D2C floor data beyond Hormozi

**Gap.** *$100M Leads* is excellent on outbound math but is one operator's data. The cohort of post-2020 D2C inside-sales floors (Bay Area + Austin SaaS; the new wave of D2C health, finance, and education startups) is under-represented. The "AE on a high-velocity SaaS floor at a Series B" archetype is structurally a T3 operator and has no representative in the dossier.

**Source class needed.** RepVue + Bridge Group survey data extraction; named-operator interviews (top AEs at velocity-comp SaaS firms); analysis of Pavilion / Sales Hacker corpus for high-density material.

**Blocks.** Layer-5 + Layer-6 calibration for the most current T3 archetype.

**Path.** Layer-3 / T3 cross-cutting research module, separate from this track's v0.1.

### G4 · Non-U.S. T3 corpora

**Gap.** Every operator in `top-performers.md` is U.S.-based. UK estate-agent sales culture, Japanese keiretsu sales practice, Indian and Brazilian D2C floors, and Continental European insurance practice are absent. The patterns may not transfer.

**Source class needed.** Region-specific practitioner books + national association data (e.g., NAEA in UK; LIA in Singapore).

**Blocks.** Generalizability of every claim in `patterns.md`. Currently the patterns are tagged with `industry-specific` and `era-specific` but not with `region-specific`; that tag should be added in v0.2.

**Path.** Defer to v0.3; not blocking for an English-language U.S.-first curriculum.

---

## Taxonomy gaps

### G5 · `lifestyle-influencer-effect` tag

**Gap.** `top-performers.md` §3.3 (Cardone) and `failure-modes.md` #8 both use the term `lifestyle-influencer-effect`. It is **not yet in** `SELECTION_EFFECT_TAXONOMY.md`. The taxonomy was locked at Gate A on 2026-05-12; adding a tag requires a `DEVIATIONS.md` entry.

**Source class needed.** Definitional work — the tag should specify the **selection mechanism** (operators who pivot from operating to teaching after attaining minimum public reputation, where the teaching is more lucrative than operating, and the resulting corpus systematically over-represents the operator's earlier success).

**Blocks.** Faithful tagging of Cardone, Brunson (partial), and the broader sales-influencer cohort.

**Path.** File a `DEVIATIONS.md` entry adding the tag with the definition above; update extracts retroactively.

### G6 · `ethics-asymmetry` tag

**Gap.** Used in `failure-modes.md` #1 and `top-performers.md` §4.2 (Belfort). Same status as G5 — not yet in the taxonomy. The intended meaning is: technique whose value-extraction to the seller and value-delivered to the buyer are systematically misaligned in the buyer's disfavor, observable at the point of contract or after.

**Blocks.** Faithful tagging on Belfort claims and on the Pattern-4 (tonal-range) warning.

**Path.** Same as G5 — `DEVIATIONS.md` entry.

### G7 · `self-promotion-selection-effect` tag

**Gap.** Used in §1 of `top-performers.md` rubric ("self-promotion-selection-effect") and in the Cardone and Belfort entries. Not in the taxonomy. The intended meaning is: claim distribution is conditioned on the operator's willingness and capacity to self-promote at scale; non-self-promoting peers with equal or higher production are systematically invisible.

**Blocks.** Honest framing of the entire `top-performers.md` corpus selection.

**Path.** Same as G5 / G6.

---

## Evidence-quality gaps

### G8 · Outcome ground truth on tonal-range training

**Gap.** Pattern 4 (tonal range trumps content) has high face-validity and four independent supporters, but there is no Atlas-graded outcome study. The claim that close rate lifts with tonal-range training is **`outcome-not-measured`** in every named source.

**Source class needed.** A controlled study — even a single firm-internal A/B — that holds script content constant and varies prosodic training, with close-rate as outcome. Voice-coaching adjacent research (Linklater; Rodenburg) is relevant but not closing-outcome-measured.

**Blocks.** Layer-1 substrate training cannot be confidently weighted against, e.g., objection-handling training without this.

**Path.** Long-horizon; flag for a Closer Detector-track validation study in 2026-Q4.

### G9 · Disqualification-discipline outcome study

**Gap.** Failure mode #4 (no-deal-disqualification) and Hormozi's "anti-lead" doctrine both predict that disqualification training improves net commission (gross commission minus clawback / refund / service cost). No published outcome study tests this.

**Source class needed.** A firm-internal natural experiment — a sales team that introduced disqualification protocols at a known date — with before/after net-commission data.

**Blocks.** Layer-7 + Layer-3 curriculum weight on disqualification as a primary skill, not a remedial one.

**Path.** Candidate sources: published case studies from sales-effectiveness consultancies (Force Management, Winning by Design) — typically `self-reported-traceable`; better case data from RepVue if a firm-cohort cut can be obtained.

### G10 · Burnout / career-length data

**Gap.** Failure mode #2 (burnout-from-volume) is supported by trade-press anecdote and industry attrition curves, but the specific link between **contacts-per-day intensity** and **career length** is not directly measured in any source. The attrition rate is known; the cause-of-exit distribution is not.

**Source class needed.** Exit-interview corpus from a captive carrier or a large dealership chain; or a longitudinal study tracking volume + tenure.

**Blocks.** Curriculum's prescription of a **sustainable** contacts-per-day ceiling is currently inferential.

**Path.** LIMRA may have internal data; trade-press 2010s articles on agent retention are the next layer down.

### G11 · Cross-domain transfer evidence

**Gap.** Failure mode #10 (single-domain transfer assumption) is asserted from cases (Cardone auto-to-real-estate; LinkedIn "top closer who failed at SaaS"). It is not measured as a base rate; the curriculum claim that "Layer-1 substrate generalizes but Layer-4 + Layer-5 don't" is intuitive but unvalidated.

**Source class needed.** Cross-domain career-tracking data (rare); or a structured analysis of named cross-domain transitions (Boston Consulting Group + LinkedIn-economic-graph type sources).

**Blocks.** Layer-4 + Layer-5 domain-portability tagging in the curriculum content itself.

**Path.** Park for L4 / L5 cross-cutting validation; not blocking for v0.1.

---

## Curriculum-design gaps

### G12 · The MDRT extraction record is not yet built

**Gap.** `top-performers.md` §2.2 names the MDRT corpus as the highest-quality T3 data set (renewing, gate-kept, named). There is currently no `extracts/mdrt-corpus.md` record. This is the dossier's most valuable un-mined source.

**Blocks.** The curriculum cannot reference MDRT-derived data through the extraction protocol until the record exists.

**Path.** Dedicated extraction pass; the source is a *corpus*, not a single book, so the extraction schema may need a `source_type: corpus` extension via `DEVIATIONS.md`.

### G13 · Feldman primary-source verification

**Gap.** The Feldman entry leans on secondhand retrospectives (Thomson + Rosler 1969, posthumous compilations). LIMRA + *Wall Street Journal* obituary citations are `verified-secondhand` but the primary-source page-references are not yet pinned. A serious extraction of the Feldman method should pin every claim to a specific edition's pagination.

**Blocks.** The Feldman extraction record (parallel deliverable to the Serhant one) cannot reach `status: locked` without page-pinning.

**Path.** Acquire 1969 first edition + 1996 compilation; do a paired-edition extraction.

### G14 · Belfort ethics-tagging audit on every claim

**Gap.** `top-performers.md` §4.2 lists mandatory tags for Belfort claims at the source level. The individual mechanism claims (the 4-second rule, the 30-tone taxonomy, the looping structure) inherit those tags but should each carry per-claim selection effects when the Belfort extraction record is built. The extraction record is not yet built.

**Blocks.** Faithful use of any Belfort-derived mechanism in curriculum copy without re-deriving the ethics audit each time.

**Path.** Build `extracts/belfort-2017-way-of-the-wolf.md` with ethics-tag-per-claim; flag for Marion + 2nd-rater review before any curriculum copy quotes it.

### G15 · The "operator's first 30 days" curriculum module

**Gap.** None of the named operators in `top-performers.md` walks the reader through the **first 30 days** of T3 operation — what does the new rep actually do on day 1? day 7? day 21? The trainer corpora skip from "decide to be a closer" to "be a closer." Most attrition happens in those 30 days.

**Source class needed.** Onboarding-program documentation from named carriers / brokerages / dealerships; first-30-day journal corpora from new agents (rare but available in some industry-association publications).

**Blocks.** Layer-7 → Layer-6 onboarding transition; the curriculum's first-30-days module would be the highest-leverage retention intervention.

**Path.** Solicit onboarding documentation under NDA; supplement with interview corpus per G1.

---

## Cross-reference

- For the dossier these gaps are gaps in: `top-performers.md`, `patterns.md`, `failure-modes.md`, `selection-data.md`.
- For the extraction protocol gaps (G12–G14) constrain: `research/EXTRACTION_FORM.md`.
- For the taxonomy edits gaps G5–G7 require: `research/SELECTION_EFFECT_TAXONOMY.md` + `DEVIATIONS.md`.

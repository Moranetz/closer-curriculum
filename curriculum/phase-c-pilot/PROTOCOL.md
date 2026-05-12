# Phase C — Pilot Protocol v0.1

> Pre-registered protocol for the N=3 pilot cohort through Stages 0–4. Atlas-style pre-registration discipline applied to curriculum validation. Outcomes published regardless of result. **Execution requires humans; coordinator cannot run.**

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Phase C v0.1 protocol. Locked at Gate C — deviations logged.

---

## 0 · Why pilot before public release

Three failure modes a public release without pilot cannot detect:

1. **Schema discipline doesn't survive contact with humans.** The methodology may be internally consistent and externally unusable.
2. **Gate-test rubrics fail inter-rater reliability at scale.** Coordinator pseudo-pass surfaced schema-issues; pilot is where they're tested.
3. **Stage-progression assumptions are wrong.** Estimated 44 weeks to Stage 9; actual may be 30 or 80 depending on substrate distributions in the pilot population.

The pilot is the curriculum's own `sales-instrument`-style A/B test. Pre-registered, transparent, outcome-published.

---

## 1 · Pre-registration

### 1.1 Hypothesis

Three pilot students, each starting Stage 0 in Phase C Week 1, will reach:

- **H1.** Stage 0 gate within 4 weeks of session activity (vs. methodology estimate of 2 weeks). N=2/3 reach gate within 4 weeks.
- **H2.** Stage 2 gate within 16 weeks. N=2/3 reach.
- **H3.** Stage 4 gate within 32 weeks. N=2/3 reach.
- **H4.** Mean calibration error on self-prediction at each gate is ≤1.5 (10-point scale).
- **H5.** Inter-rater reliability across ≥2 graders on each gate test rubric is κ ≥ 0.7.

### 1.2 Decision rules

- **Promote to Phase D public release if:** H1 + H2 + H3 met AND H5 met.
- **Iterate on curriculum + re-pilot if:** H1 or H2 fail (substrate / pedagogy issue) OR H5 fails (rubric needs anchor tightening).
- **Re-design curriculum if:** H3 fails despite H1 + H2 passing (technique-delivery doesn't transfer from Stage 3 knowledge).

### 1.3 Stopping rules

- Pilot stops at Phase C Week 32 even if H3 not reached. Data shipped as-is.
- Individual pilot students can withdraw without penalty; their data is preserved up to withdrawal point.
- If 0/3 students reach Stage 0 gate by Week 8: curriculum fail. Re-design Stages 0–1 before re-pilot.

---

## 2 · Pilot cohort

### 2.1 Recruiting

- See `PILOT_RECRUITMENT.md` (sibling file).
- Cohort size N=3 (small for first pilot). Trade-off: low statistical power vs. tractable feedback loop.

### 2.2 Eligibility

- ≥6 months of any sales or sales-adjacent experience (cold outreach, fundraising, door-to-door, BDR, AE, founder-led). Not zero-experience.
- Available ≥10 hrs/week for 32 weeks.
- Consent to (a) being graded against curriculum rubrics, (b) outcome data published in anonymized aggregate, (c) recorded drill sessions reviewed.
- One primary-track preference declared at intake (T1/T2/T3/T4/T5).

### 2.3 Demographics — pre-registered diversification target

- ≥1 student in T1 (enterprise) primary-track preference.
- ≥1 student in T2 or T3.
- ≥1 student NOT in tech (test cross-vertical transfer).
- ≥1 woman or under-represented gender (sales pedagogy has a known male-coded canon; pilot tests transfer).

This is a target, not a hard gate. If recruiting falls short of target, the gap is logged.

---

## 3 · Pilot stages (Stages 0–4 only in this pilot)

| Pilot week | Stage | Coordinator touchpoints | Student deliverables |
|---|---|---|---|
| 1 | onboarding | intro session, schema lock, drill harness install | substrate-measurement equipment online, pre-registration written |
| 2–3 | Stage 0 | weekly substrate-data review | HRV + sleep + voice + WM baseline, 20 rejection exposures |
| 4 | Stage 0 gate | gate testing (≥2 graders) | gate-test artifacts |
| 5–6 | Stage 1 | weekly self-model review | 7-trial calibration log, status-posture drills |
| 7 | Stage 1 gate | gate testing | gate-test artifacts |
| 8–10 | Stage 2 | weekly other-model review | appraisal-tagging drills, stakeholder-graph drills, Drill 2.6 simulated discovery |
| 11 | Stage 2 gate | gate testing | gate-test artifacts |
| 12–14 | Stage 3 | weekly SRS retention review | SRS deck running, transcript-tagging drills |
| 15 | Stage 3 gate | gate testing | gate-test artifacts |
| 16–22 | Stage 4 | bi-weekly delivery review | live delivery against persona library, recovery + stacking + folklore-refusal drills |
| 23 | Stage 4 gate | gate testing | gate-test artifacts |
| 24–32 | Stage 4 retention | monthly check-ins | retention data |

Stages 5–9 are out of scope for Phase C pilot; they require Phase C+1 (deployment-phase pilot) with real outbound + outcomes.

---

## 4 · Data collection

Per student, pre-registered fields:

- **Substrate logs** (HRV, sleep, voice, WM) — wearable + app-tracked.
- **Drill artifacts** — recordings + transcripts + reviewer scores.
- **Calibration logs** — self-prediction vs. observed per gate test.
- **Subjective experience** — weekly 5-minute structured journal entries (the curriculum's UX feedback).
- **Time logs** — actual hours / week spent on curriculum work.
- **Withdrawal data** — if students withdraw, when + why.

All data stored locally per student during pilot; aggregated + anonymized for public outcome publication.

---

## 5 · Outcome publication

Per Atlas + sales-instrument doctrine: outcomes ship regardless of direction.

The Phase D public README will include:

- N=3 results across H1–H5.
- Honest failure modes named.
- Curriculum v0.2 revisions made in response.
- Inter-rater κ across all gate-test dimensions.
- Estimated transfer cohort size before Phase D public scaling.

Negative findings ("technique delivery transfers worse than expected") are themselves curriculum-load-bearing per Marion's positioning thesis.

---

## 6 · Coordinator responsibilities during pilot

- Weekly written digest to each student summarizing their data.
- Bi-weekly coordinator-only audit pass on rubric application.
- Monthly cohort-level review meeting.
- Schema-deviation tracking in DEVIATIONS.md.
- Inter-rater reliability monitoring.

Coordinator cannot replace human reviewers in the gate-test loop. Reviewer recruitment is the bottleneck.

---

## 7 · What this protocol cannot do

- **Run itself.** The pilot needs N=3 humans + ≥2 reviewers + Marion as program owner.
- **Validate Stages 5–9.** Those require live deal exposure, which the pilot doesn't include.
- **Generalize to top-decile production.** N=3 pilot through Stage 4 validates pedagogy, not market outcomes.
- **Replace top-performer ride-along corpora.** Even with successful pilot, the L5 evidence-gap remains.

Pilot is necessary, not sufficient.

---

## 8 · Cross-references

- `PILOT_RECRUITMENT.md` — recruiting protocol.
- `CALIBRATION_HARNESS_SPEC.md` — the technical infrastructure required.
- All curriculum/stage-{0-4}/README.md files — what's being piloted.
- All curriculum/rubrics/RUBRICS.md — what reviewers grade against.
- `~/Developer/closer-curriculum/MASTERY_CURRICULUM_PLAN.md §10` — Phase C original spec.

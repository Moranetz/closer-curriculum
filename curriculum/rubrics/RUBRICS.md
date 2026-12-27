# Scoring Rubrics — v0.1

> One rubric per stage gate. Each rubric: gate components (from stage README), dimensions per component, anchors at 0/3/5/7/10, inter-rater protocol, calibration-error tracking. Phase B v0.1 — locked at Gate B.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Phase B v0.1. Inter-rater reliability validation (target κ ≥ 0.7 across 2 graders) pending Phase C pilot.

---

## 0 · Conventions

Every rubric uses the same shape:

- **Dimensions** are scored 0–10.
- **Anchors** are given at 0, 3, 5, 7, 10. Intermediate scores interpolate.
- **Pass** thresholds are stage-specific and named in each rubric.
- **Inter-rater protocol:** every gate test is graded by ≥2 independent reviewers; agreement κ ≥ 0.7 per dimension required for the score to count.
- **Calibration tracking:** the student's own pre-gate prediction of their score is logged. Calibration error (|predicted − observed|) is itself a tracked metric, separate from the gate-pass decision.

---

## 1 · Stage 0 — Substrate rubric

### Component A — Substrate measurement readout

| Dimension | 0 | 3 | 5 | 7 | 10 |
|---|---|---|---|---|---|
| HRV baseline captured (5+ days) | none | partial | 5 days complete | 7+ days with variability | 14+ days, longitudinal trend |
| Sleep tracking | none | 3 nights | 5 nights | 7+ nights, regular | continuous, with intervention attempts |
| Voice consistency curve | none | 1 recording | AM-only or PM-only | AM+PM, 5 days | full AM+PM 7+ days, spectrogram-annotated |
| N-back calibration logged | none | self-report only | N-back done day 1 | done daily | done with stress condition variations |

**Pass:** mean ≥6 across the four dimensions AND no dimension <3.

### Component B — Rejection-recovery curve

| Dimension | 0 | 3 | 5 | 7 | 10 |
|---|---|---|---|---|---|
| Time-to-baseline (5 consecutive) | >5 min mean | 3–5 min mean | 2–3 min mean | 60–120s mean | <60s mean, all 5 |
| Max single recovery time | >10 min | 5–10 min | 3–5 min | 60–180s | <60s |
| Latency trend across 20 exposures | growing | flat | mild improvement | clear improvement curve | flattened to <60s by exposure 15 |

**Pass:** time-to-baseline ≥7, max single ≥5, trend ≥5.

### Component C — Self-prediction calibration

- Pearson correlation between daily self-rating and objective metric (HRV / N-back / voice).
- 0 (no correlation) / 3 (≥0.3) / 5 (≥0.5) / 7 (≥0.7) / 10 (≥0.85).

**Pass:** ≥5.

### Component D — Failure-mode self-naming honesty

- 0 (no naming) / 3 (generic naming) / 5 (named one mode with evidence) / 7 (named ≥2 with evidence) / 10 (named ≥3 with specific Stage-0 data as evidence).

**Pass:** ≥5.

---

## 2 · Stage 1 — Self-model rubric

### Component A — Tells diff

| Dimension | 0 | 3 | 5 | 7 | 10 |
|---|---|---|---|---|---|
| Self-named tells matched observed | <30% | 30–50% | 50–70% | 70–85% | ≥85% |
| Over-naming rate (false positives) | >200% | 150–200% | 100–150% | 50–100% | <50% |
| Specificity of naming | "filler words" | named category | named one specific | named ≥2 specific | named ≥3 specific with timestamps |

**Pass:** matched ≥7, over-naming ≤7, specificity ≥5.

### Component B — Prediction calibration

- Mean absolute calibration error on 7-trial scale.
- 0 (>3.0) / 3 (2.0–3.0) / 5 (1.0–2.0) / 7 (0.5–1.0) / 10 (<0.5).

**Pass:** ≥5.

### Component C — Status-posture recovery

- Recovery within 5s of status-leak trigger across 10 trials, plausibility ≥6.
- 0 (0/10) / 3 (3/10) / 5 (5/10) / 7 (7/10) / 10 (≥9/10).

**Pass:** ≥7/10 trials.

### Component D — Rapport-vs-model discrimination

- Warmth-accuracy correlation across 5 calls.
- 0 (corr >0.7) / 3 (0.5–0.7) / 5 (0.3–0.5) / 7 (0.1–0.3) / 10 (<0.1).

**Pass:** corr ≤0.3.

### Component E — Tells naming on novel clip

- Match between student's predicted dominant tells and reviewer-observed dominant tells.
- 0 (no match) / 5 (one match) / 7 (two matches) / 10 (all three).

**Pass:** ≥7.

---

## 3 · Stage 2 — Other-model rubric

### Component A — Appraisal tagging

- Cohen's κ on the four Persuasion-Max primitives across 50 utterances.
- 0 (<0.3) / 3 (0.3–0.5) / 5 (0.5–0.7) / 7 (0.7–0.85) / 10 (≥0.85).

**Pass:** κ ≥0.7.

### Component B — Stakeholder graph

| Dimension | 0 | 3 | 5 | 7 | 10 |
|---|---|---|---|---|---|
| Graph completeness | <40% | 40–60% | 60–80% | 80–95% | ≥95% |
| Role-accuracy | <40% | 40–60% | 60–75% | 75–90% | ≥90% |
| Firing-criteria inferred | none | 1 stakeholder | 2 | 3+ | every stakeholder |

**Pass:** completeness ≥7, role-accuracy ≥5, firing ≥5.

### Component C — Live discovery

| Dimension | 0 | 3 | 5 | 7 | 10 |
|---|---|---|---|---|---|
| Time-to-true-criterion | >20 min | 15–20 min | 8–15 min | 5–8 min | <5 min |
| Post-call accuracy on criteria | <40% | 40–60% | 60–75% | 75–90% | ≥90% |

**Pass:** time ≤8 min AND accuracy ≥7.

### Component D — Eyal-Steffel-Epley discrimination

- Inference-vs-elicitation discrimination accuracy on 10 statements.
- 0 (<40%) / 3 (40–60%) / 5 (60–75%) / 7 (75–90%) / 10 (≥90%).

**Pass:** ≥7 (≥80%).

### Component E — Persuasion-knowledge-trigger recognition

- 0 (0/5) / 3 (2/5) / 5 (3/5) / 7 (4/5) / 10 (5/5).

**Pass:** ≥7.

---

## 4 · Stage 3 — Technique inventory rubric

### Component A — SRS retention

- ≥95% recall on locked card set held-out subset. Binary by deck statistic.

**Pass:** ≥95%.

### Component B — Transcript tagging on novel

- Cohen's κ on technique IDs across 2 novel transcripts.
- 0 (<0.3) / 3 (0.3–0.5) / 5 (0.5–0.7) / 7 (0.7–0.85) / 10 (≥0.85).

**Pass:** κ ≥0.7.

### Component C — Folklore-risk literacy

- ≥85% on technique-ID + verdict on novel segments.

**Pass:** ≥7 (≥85%).

### Component D — Mechanism discrimination

- ≥80% pairs distinguished by precise mechanism on 10 novel pairs.

**Pass:** ≥7 (≥80%).

### Component E — Atlas-verdict mapping under uncertainty

- Reasoning-quality 0–10 from reviewer; correctness of mapping decision.
- 0 (no mapping) / 3 (mapping done but rationale absent) / 5 (rationale present, weak) / 7 (rationale Atlas-grounded) / 10 (rationale + flagged-as-new-technique candidate).

**Pass:** ≥7.

---

## 5 · Stage 4 — Technique delivery rubric

### Component A — 10 techniques × 3 personas live delivery

- Composite = delivery-cleanness × recognition-correctness × persona-response-match.
- Mean composite across 30 deliveries on 0–10 scale.

**Pass:** ≥7 (≥70%) composite.

### Component B — Recovery from missed move

- Within 30 seconds, no compounding.
- 5 trials. Pass ≥70%.
- 0 (0/5) / 3 (1/5) / 5 (2–3/5) / 7 (4/5) / 10 (5/5).

**Pass:** ≥7.

### Component C — Stacking

- 5 novel pairs scored 0/1/2 (interfered / composed-rough / clean-composition).
- Pass = ≥7/10.

**Pass:** ≥7/10.

### Component D — Folklore refusal

- Refuse folklore-risk-high move + deploy Atlas-survivor alternative + plausible delivery.
- 3 trials. Pass = ≥2/3.

**Pass:** ≥2/3.

### Component E — Why-naming

- Mechanism-correct why on 10 deployments.
- 0 (<40%) / 3 (40–60%) / 5 (60–75%) / 7 (75–90%) / 10 (≥90%).

**Pass:** ≥7.

---

## 6 · Stage 5 — Sequence rubric

### Component A — Multi-call cycle × 5 scenarios

- Verbal commit reached on ≥4/5 with mechanism-correct sequencing.

**Pass:** ≥4/5.

### Component B — Canonical objections × 4

- Classify + handle with mechanism-correct moves.
- Pass = ≥3/4.

**Pass:** ≥3/4.

### Component C — Champion installation

- Artifact + question + date confirmed on ≥4/5 scenarios.

**Pass:** ≥4/5.

### Component D — MAP construction

- Structurally complete (stakeholder graph + criteria + milestones + owners + exit) AND ≥80% buyer-grounded.

**Pass:** complete + ≥80%.

### Component E — Disqualification under pressure

- ≥2/2 bad-fit scenarios disqualified within 2 calls.

**Pass:** ≥2/2.

---

## 7 · Stage 6 — Live exposure rubric

| Component | Threshold |
|---|---|
| A. Volume | ≥200 first-conversations logged with full metadata |
| B. Conversion | ≥15% first-conv → second-conv |
| C. Close | ≥1 closed deal |
| D. Forecast accuracy | Brier ≤0.20 on 5 named opportunities at 30d |
| E. Loss postmortems | Every closed-lost has L1–L7 attribution + counterfactual |
| F. Pre-registration honesty | Pre-registered hypotheses compared without post-hoc revision; coordinator-audited |

Pass = all six met.

---

## 8 · Stage 7 — System rubric

| Component | Threshold |
|---|---|
| A. 8-week forecast calibration | Mean abs error ≤0.10 |
| B. Disqualification under pressure | ≥2 deals correctly disqualified |
| C. Velocity decomposition | Correct bottleneck diagnosis + named-variable movement |
| D. Coaching-1:1 simulation | ≥3/4 specific diagnosis + fit intervention |
| E. Pre-mortem | ≥3 of 7 layers named in plausible failure scenarios |

Pass = all five met.

---

## 9 · Stage 8 — Selection rubric

| Component | Threshold |
|---|---|
| A. Memo structural completeness | All 7 L7 primitives addressed; 4 rejected alternatives; leave-trigger; exit-option-value |
| B. Honest aptitude assessment | L1–L6 weaknesses named, not hidden |
| C. Comp-plan models | ≥3 candidate roles with sensitivity analysis |
| D. Peer-review pass | ≥2 operators in target track endorse |
| E. Pre-mortem on chosen track | ≥3 specific L7 failure modes + pre-emption steps |

Pass = all five met.

---

## 10 · Stage 9 — No formal gate

Operator-led cadence (monthly self-audit, quarterly digest, annual re-selection). No rubric — see `stage-9-compounding/README.md` for observed-good patterns.

---

## 11 · Inter-rater reliability protocol

For every gate test on Stages 0–8:

1. **Two reviewers grade independently.** No comparison until both submit.
2. **Cohen's κ computed per dimension** across the gate test.
3. **κ ≥ 0.7 required.** Below 0.7 → reviewers discuss disagreement; if irreconcilable, rubric anchor language is revised (logged in DEVIATIONS).
4. **Final score = mean of reviewer scores** if κ ≥ 0.7.
5. **Student's self-prediction logged separately** as calibration data (not part of pass decision).

For Phase A v0.1: rubrics were written in advance, but inter-rater validation has not yet been run. Phase B follow-up validation target: κ ≥ 0.7 on 5 independent graders across each rubric.

---

## 12 · Cross-references

- Each stage README references its rubric here.
- `research/methodology.md §9` — inter-rater protocol parent.
- the original plan — rubric anchor revisions logged here.

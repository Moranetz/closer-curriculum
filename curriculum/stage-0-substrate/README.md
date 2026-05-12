# Stage 0 — Substrate

> **Weeks 1–2.** Build the physiological + cognitive floor before any technique work. A weak substrate caps every later layer; this stage refuses to let the student advance over that ceiling.

**Trains:** L1 (substrate) primitives.
**Prerequisites:** none.
**Gate test:** §4 below.
**Gate retention test:** §5, 30 days post-pass.

---

## 1 · Stage outcome

By gate-pass, the student can:

- Take 5 consecutive rejections in a controlled drill and return to baseline affect within 60 seconds (measured: HRV recovers to within 1 SD of personal baseline).
- Maintain diaphragmatic-default breathing under simulated cognitive load (recorded; reviewer-tagged).
- Sustain 6 hours of cognitively demanding live conversation without measurable degradation in voice or working-memory.
- Self-track substrate state honestly, calibrated against an external sensor (HRV monitor + sleep tracker).

These are not aspirational; they are measurable thresholds.

## 2 · Mechanism trained

Per `~/Developer/closer-curriculum/research/layers/L1-substrate/mechanism.md`:

- **AROUSAL-FLOOR** — resting autonomic baseline; vagally-mediated HRV.
- **RECOVERY-RATE** — time from rejection-spike back to baseline affect.
- **BREATH-CARRY** — diaphragmatic-default breath survives stress.
- **VOCAL-RANGE** — supported low-register voice production without fatigue.
- **WORKING-MEMORY-CAPACITY** — sustained under fatigue, load.
- **AFFECT-REREGULATION-LATENCY** — Gross-model reappraisal cadence.

## 3 · Drills

### Drill 0.1 — Substrate baseline measurement

**Week 1, day 1–3.**

- HRV measurement (Polar H10 chest strap recommended; Apple Watch acceptable) — 5 days morning baseline.
- Sleep tracking (7+ nights baseline).
- Voice recording: 90-second monologue at 9am and 9pm, days 1–7. Spectrogram-tag for register drift.
- Subjective self-rating: 1–10 substrate-state pre-call, predicted vs. observed performance.

**Score:** baseline data captured; calibration error of pre-call self-rating vs. drill-day outcome measured.

### Drill 0.2 — Controlled rejection exposure

**Week 1–2, 4 sessions.**

- 20 cold-rejection exposures across 2 weeks (cold calls, door-to-door for charity, social-no asks). Each is a real rejection, not simulated.
- Per rejection: timestamp, baseline HRV reading, post-rejection HRV at 30s/60s/180s, subjective tilt (1–10).
- Reappraisal scaffolding: pre-written reappraisal prompts (per `webb-2012-dealing-with-feeling`) — student reads aloud after rejection.

**Score:** time-to-baseline-affect curve; trajectory across 20 exposures should flatten.

### Drill 0.3 — Breath-carry under load

**Week 2, daily.**

- 5-minute diaphragmatic breathing rehearsal at rest.
- Then immediately: 1 set of cardio (5-min Z3) + diaphragmatic breath maintenance.
- Then: 90-second sales-script delivery while maintaining diaphragmatic breath. Recorded.

**Score:** reviewer rates breath-stability in recorded delivery, 0–10 against a published anchor.

### Drill 0.4 — Voice substrate

**Week 2, daily.**

- Voice warmup protocol (Estill-aligned: SOVT exercises, scale work, support breath).
- Recording: same 90-second monologue, daily, AM + PM.
- Spectrogram comparison: register stability across week; PM drift from AM.

**Score:** week-end voice quality vs. week-start (no degradation = pass; mild improvement = strong pass).

### Drill 0.5 — Working-memory honest self-report

**Week 1–2, daily.**

- N-back test (3-back or 4-back) at the time the student would be making their hardest calls.
- Compared to morning baseline.
- WM degradation logged against self-reported substrate state.

**Score:** correlation between self-report and N-back is the calibration metric. F10 from L1 failure-modes (self-report predicts nothing) is the trap; this drill measures whether the student is exhibiting it.

## 4 · Gate test

**Conducted at end of Week 2.**

**Component A — Substrate-measurement readout.** Student presents: HRV baseline + variability, 7-night sleep average, voice consistency curve, WM curve. Pass = data exists and is honest.

**Component B — Rejection-recovery curve.** From Drill 0.2 data. **Pass = 5 consecutive rejections with mean time-to-baseline ≤ 60s, and no rejection in the set exceeds 180s.**

**Component C — Self-prediction calibration.** Across the 14 days, student logged a daily pre-call substrate-state prediction (1–10). Compared to N-back / HRV / voice-objective outcome. **Pass = correlation ≥ 0.5** between self-report and objective metric (operator can read their own substrate).

**Component D — Substrate-state-vs-pitfall conversation.** Student names a candidate L1 failure mode (from `failure-modes.md`) they suspect applies to themselves, with evidence. Score = honest naming, not "I have no failure modes."

## 5 · Retention test (30 days post-pass)

A single 5-call cold-rejection-exposure session conducted at day 30. HRV recovery curve compared to gate-test pass curve. **Pass = curve preserved within 1 SD.** Drift indicates substrate work has lapsed; student returns to Drill 0.2/0.4.

## 6 · Failure paths

| Symptom at gate | Likely cause | Remedy |
|---|---|---|
| HRV baseline 20th-percentile | F1 (chronic arousal-floor depression) | 2-week extension, allostatic-load audit |
| Sleep <7h sustained, claims fine | F2 + F10 | wearable-validated sleep tracking, ban from advancing |
| Power-pose ritual replaces measurement | F3 + F11 | mechanism-track each intervention separately |
| Breath fails under load | F4 | Drill 0.3 doubled; check posture |
| Latency growing across 20 exposures | F5 | reappraisal scaffolding broken; switch to suppression-disable protocol |
| Caffeine >3 cups baseline | F6 | taper with substrate compensation |
| Self-rating uncorrelated with sensor | F10 | retention extended; sensor stays |

## 7 · Cross-references

- `~/Developer/closer-curriculum/research/layers/L1-substrate/mechanism.md` — primitives.
- `~/Developer/closer-curriculum/research/layers/L1-substrate/failure-modes.md` — F1–F12.
- `~/Developer/closer-curriculum/curriculum/rubrics/stage-0-substrate-rubric.md` — scoring details.
- `~/Documents/charisma-training-game/` — existing voice + presence drill harness for Drill 0.4.

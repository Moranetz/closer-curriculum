# L1 — Substrate · Failure modes

> Named ways the substrate layer fails. Each mode: mechanism (in behavioral-science vocabulary), observable signature (what a coach would see), downstream consequence (which higher layer it caps), contraindication (what NOT to do about it).

**Status:** v0.1 — drafted 2026-05-12 by coordinator after L1 agent stalled mid-write. Cites the L1 bibliography on disk.

---

## F1 · CHRONIC AROUSAL-FLOOR DEPRESSION

**Mechanism.** Sustained sympathetic-vagal imbalance — chronically elevated resting HR, suppressed RMSSD / HF-HRV (`shaffer-ginsberg-2017-hrv-overview`). Reflects allostatic load, not state anxiety. Per `thayer-hansen-2009-neurovisceral`, predicts degraded executive function in time-pressured decisions independent of self-reported stress.

**Observable signature.** Resting HR >75 bpm in an aerobically capable adult; HRV in the 25th percentile or worse for age; reports "doesn't feel tired" but performance drifts after lunch; cannot return to baseline affect between back-to-back calls.

**Downstream consequence.** Caps Layer 2 (calibration error grows under sustained low-floor); caps Layer 4 delivery (technique fires but recovery from missed move is too slow); caps Layer 6 (forecast calibration drifts because affect contaminates pipeline reads).

**Contraindication.** Do NOT add stimulants or "discipline." Reduce allostatic load (sleep, training, infectious load, alcohol) and re-measure. A motivational fix on a depressed arousal floor compounds the underlying signal.

---

## F2 · CUMULATIVE SLEEP DEBT MASQUERADING AS STAMINA

**Mechanism.** Per `krause-walker-2017-sleep-deprived-brain`, five nights of 4-hour restriction produces the same amygdala reactivity + prefrontal–amygdala uncoupling as one all-nighter — but the operator does not feel proportionally worse. Per `lim-dinges-2010-meta`, simple attention degrades first; the operator's *self-report* of cognitive state is the slowest-to-update metric.

**Observable signature.** Sleep <7 hours / night sustained (below `watson-2015-aasm-consensus` adult floor); reports "I'm fine"; tilt latency after a hard "no" grows from minutes to hours; loses words in late-day calls.

**Downstream consequence.** Caps every layer above. Layer 3 (other-model) reads degrade because mirror fidelity drops; Layer 4 delivery errors accumulate; Layer 7 selection judgment (a meta-skill) is the first thing to go.

**Contraindication.** Do NOT compensate with caffeine — it preserves arousal without restoring prefrontal–amygdala coupling. Sleep is the only intervention with the right mechanism.

---

## F3 · POSTURE-AS-FOLKLORE TRAP

**Mechanism.** Adoption of power-posing interventions (Carney/Cuddy/Yap 2010) as substrate work despite `ranehill-2015-power-posing` (N=200 pre-registered replication: no hormonal or behavioral effect; only subjective felt-power survived). The trap is treating the felt-power effect as a substrate change.

**Observable signature.** Coach prescribes "open posture" pre-call as performance intervention; rep reports feeling more confident; deal outcomes do not move; the practice becomes a ritual whose absence creates anxiety.

**Downstream consequence.** Caps Layer 2 (operator now miscalibrated on their own effect — they believe they're more persuasive than they are); contaminates Layer 4 delivery with unwarranted confidence.

**Contraindication.** Do NOT scrap posture work entirely. Vocal-anchor posture, breath-supporting alignment, and gaze stability ARE substrate work — they affect voice production and HRV directly. The difference: keep mechanism-supported posture work; drop the felt-power-as-evidence inference.

---

## F4 · BREATH-IN-CHEST UNDER LIVE PRESSURE

**Mechanism.** High-thoracic / shallow respiration shifts blood-gas balance, raises sympathetic tone, and degrades vocal resonance (mid-frequency loss, terminal-syllable cutoffs, audible inhalation between phrases). The rep's voice carries the substrate state into the call before any word lands.

**Observable signature.** Visible chest rise on inhale (vs. abdominal); voice goes thin in the upper register under stress; rep clears throat repeatedly mid-call; sentence endings drop in volume.

**Downstream consequence.** Caps Layer 4 delivery directly — `calibrated-question` and `labeling` techniques rely on resonant low-register delivery. Caps Layer 2 because the buyer hears the substrate state in the voice and updates other-model accordingly (often correctly).

**Contraindication.** Do NOT just "breathe deeply" pre-call. Train the carry-over: diaphragmatic-default breathing rehearsed under load (during cardio, during simulated rejection drills) until it survives live conditions.

---

## F5 · REJECTION-RECOVERY LATENCY DRIFT

**Mechanism.** Per `webb-2012-dealing-with-feeling` Gross-model meta-analysis, reappraisal-style emotion regulation is the highest-yield substrate strategy; suppression actively backfires. A rep who suppresses post-rejection affect ("just push through") accumulates physiological cost without behavioral recovery. Latency from rejection-event to return-to-baseline grows quarter over quarter.

**Observable signature.** First call of the day strong; quality degrades steeply after rejection 3–4; rep needs a "reset day" after a hard week; HRV measurement shows multi-day recovery curve from single hard call.

**Downstream consequence.** Caps Layer 4 (delivery quality decay across the day); caps Layer 6 (system collapses because activity declines exponentially after rejection cluster). The classic "hero-quarter-then-burnout" career failure mode is mostly this.

**Contraindication.** Do NOT prescribe "thicker skin" or rejection re-exposure without reappraisal scaffolding. Volume without strategy raises the latency, doesn't lower it.

---

## F6 · STIMULANT-DEPENDENT BASELINE

**Mechanism.** Caffeine, nicotine, or stimulant medication used to mask a depressed arousal floor (F1) or sleep debt (F2). The substrate state is invisible to the operator because the chemical removes the warning signal without removing the underlying deficit. Vagal recovery degrades; HRV stays suppressed; the operator reports feeling fine.

**Observable signature.** ≥3 cups of coffee before first call; reports cognitive collapse without it; HRV measurements taken without stimulants look much worse than self-report; sleep onset latency >30 min from stimulant clearance.

**Downstream consequence.** Identical to F1+F2 stacked, masked. Career-trajectory consequence: rep performs adequately for 12–24 months, then the substrate fails non-linearly. Common silent cause of mid-career sales burnout.

**Contraindication.** Do NOT taper without compensating substrate work (sleep, training). Acute taper with no compensation degrades performance enough to trigger a re-spiral.

---

## F7 · WORKING-MEMORY OVERFLOW IN MULTI-STAKEHOLDER CALLS

**Mechanism.** Per `lim-dinges-2010-meta`, working memory degrades earlier than complex reasoning under fatigue / sleep restriction. In a 6-person enterprise discovery call, the rep must hold per-stakeholder appraisal vectors, deal-stage state, follow-up commitments, and live read of the dominant speaker. WM capacity is the bottleneck.

**Observable signature.** Misses commitments named earlier in the same call; pitches at the wrong axis for one stakeholder while addressing another; recap email omits or misattributes positions.

**Downstream consequence.** Caps Layer 3 (other-model construction is WM-bound); caps Layer 5 (multi-thread choreography requires WM headroom).

**Contraindication.** Do NOT compensate with note-taking that consumes more attention than it frees. Train external scaffolding (CRM template open during call; co-listener; recorded + transcribed call). The substrate fix is sleep + WM training (limited transfer per `macnamara-hambrick-oswald-2014`); the practical fix is offload.

---

## F8 · CARDIO-FLOOR INSUFFICIENT FOR JOB DEMAND

**Mechanism.** Sustained T1-track / founder-led activity is endurance-shaped — 6–8 hours of cognitively demanding live conversation per day, 4–5 days per week, sustained over years. Per `marcora-2009-mental-fatigue`, the failure is perceptual (willingness-to-tolerate-effort), not metabolic — and the perceptual margin grows with aerobic capacity.

**Observable signature.** Calls past hour 4 lose energy and crispness; "two-day-after-a-conference" recovery; declining call volume late in quarters where activity should be peaking.

**Downstream consequence.** Caps Layer 6 (sustained pipeline output requires sustained substrate). Limits which Track (Layer 7) the operator can durably play in.

**Contraindication.** Do NOT prescribe high-intensity training as the *only* intervention. Aerobic base (Zone 2) is the mechanism; the sales role does not require sprint capacity.

---

## F9 · VOICE-FATIGUE-WITHOUT-TRAINING

**Mechanism.** Untrained voice users develop laryngeal hypertension, vocal-fold pathology, or chronic dysphonia in roles with sustained voice demand. The substrate fails not at low-skill but at sustained high-volume use — the operator's "voice" deteriorates over months, blamed on stress.

**Observable signature.** Voice goes hoarse by end of quota week; reaches for water mid-call; pitch range narrows over a year; reports "my voice gets tired" as if a personality fact rather than a substrate failure.

**Downstream consequence.** Caps Layer 4 delivery for any technique that relies on tonal range (`mirroring`, `labeling`, `silence`); reduces sustained career horizon in voice-intensive tracks.

**Contraindication.** Do NOT just hydrate more. Hydration is necessary, not sufficient. Voice-coach intervention (Estill, Lessac, Linklater) with mechanism — onset, vibration, support — produces measurable change in fold health and resonance.

---

## F10 · SELF-REPORT PREDICTS NOTHING

**Mechanism.** The substrate's most consistent failure across all sub-primitives is that the operator's self-report of substrate state correlates poorly with measurable substrate state. Per `lim-dinges-2010-meta`, sleep-deprived subjects report feeling fine while attention measures collapse. Per `krause-walker-2017-sleep-deprived-brain`, amygdala reactivity decoupling is invisible to introspection.

**Observable signature.** Operator reports "I'm at 8/10" while wearable shows HRV in 20th percentile and sleep last night was 5.5 hours; performance subsequently underperforms their forecast.

**Downstream consequence.** Caps Layer 2 (self-model accuracy depends on substrate self-report accuracy); cascades to every layer above. This is the meta-failure mode that makes substrate work hard to coach.

**Contraindication.** Do NOT trust self-report as substrate ground truth. Measure (HRV, sleep tracking, voice spectrograms post-call) and let the substrate report itself.

---

## F11 · POWER-POSING REPLACEMENT FANTASY

**Mechanism.** Adjacent to F3 but distinct: the operator believes a single substrate intervention (cold plunge, breathwork, specific supplement, posture, meditation app) can substitute for the AROUSAL-FLOOR + RECOVERY-RATE + WORKING-MEMORY-CAPACITY composite. Mechanism: pattern-match to whatever recent intervention produced subjective improvement, generalize unjustifiably.

**Observable signature.** Substrate stack collapses into one ritual; performance gains attributed to the ritual; loss of the ritual produces anxiety disproportionate to evidence.

**Downstream consequence.** Caps Layer 7 selection — operator becomes brittle to environment changes (travel, new product, new manager) because the ritual stack breaks.

**Contraindication.** Do NOT prescribe pluralism for its own sake — that becomes its own cargo cult. Mechanism-track each intervention separately; drop ones whose effect doesn't replicate at the individual level.

---

## F12 · MOTIVATION-LANGUAGE OVERWRITING SUBSTRATE DATA

**Mechanism.** Coaching culture rewards motivation-language ("hungry," "killer," "warrior mindset") that systematically describes around substrate failure. Per the L1 inclusion criteria, motivation-only content is excluded as substrate material because it has no decomposable mechanism. The failure mode: motivation talk is used as treatment, not diagnosis.

**Observable signature.** Manager describes substrate failure as character flaw; rep adopts the framing; substrate state continues to deteriorate; rep blames self.

**Downstream consequence.** Sustained burnout; falsely-attributed attrition (rep "wasn't built for it" when really their substrate was never properly measured or supported).

**Contraindication.** Do NOT correct motivation language to its opposite (over-medicalize). The replacement is decomposition: name the specific primitive that's failing and the intervention with a mechanism. "Your RMSSD is in the 20th percentile and your call quality drops after rejection 3 — let's work on RECOVERY-RATE" beats both "be tougher" and "you're burnt out."

---

## Cross-references

- Bibliography sources cited above live in `bibliography.md` at the same path.
- `mechanism.md` defines the seven primitives (AROUSAL-FLOOR, RECOVERY-RATE, BREATH-CARRY, VOCAL-RANGE, WORKING-MEMORY-CAPACITY, AFFECT-REREGULATION-LATENCY, plus one) that these failure modes index against.
- Layer 2 (self-model) has its own failure-modes file; F10 (self-report predicts nothing) is the bridge.

# Calibration Harness — Technical Specification v0.1

> What needs to be built for Phase C pilot to actually run. Not the curriculum content (that exists); the **infrastructure** that lets a student measure themselves through it. Honest about build-vs-buy.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Phase C v0.1 spec. Implementation: 6–8 weeks before pilot start.

---

## 0 · Scope

The harness has six discrete components. Each can be built or bought; Phase B v0.1 ships none of them. Phase C requires at minimum minimum-viable versions of all six.

| Component | Purpose | Build vs. buy |
|---|---|---|
| 1. Substrate-data ingest | HRV + sleep + voice + WM tracking | Buy (Polar + sleep app + Anki/Cronometer-like) + thin glue |
| 2. Calibration logger | Pre-prediction → observed-score logging | Build (web app or CLI) |
| 3. Drill harness | Run `closer-sparring` drills against personas | Build (extension of `closer-sparring` stub) |
| 4. Spaced-repetition deck runner | Atlas-technique recall | Buy (Anki + FSRS) |
| 5. Outcome-ledger client | Per-deal logging | Build (extension of `sales-instrument`) |
| 6. Reviewer-grading harness | Two-reviewer rubric grading + κ | Build (lightweight web form) |

Total Phase C build scope: ~4 distinct components requiring net new code.

---

## 1 · Component 1 — Substrate-data ingest

### Functional spec

- Ingest HRV daily (RMSSD + HF-HRV from Polar H10 or Apple Watch)
- Ingest sleep daily (duration, latency, efficiency from any tracker)
- Ingest voice recording (90-sec daily, AM + PM during Stage 0–1)
- Ingest WM score daily (3-back or 4-back, web N-back test)

### Implementation

- HRV + sleep: most users already have a wearable + app. No build needed; pilot students export weekly to coordinator.
- Voice: phone voice-memo + manual spectrogram review by student or reviewer. Tool: Praat (free, scientific-grade).
- WM: any open N-back tool (psytoolkit, brain.fm, or a custom 50-line web app).

### Build burden

~Zero. Tooling exists; coordinator-side aggregation is manual in Phase C.

---

## 2 · Component 2 — Calibration logger

### Functional spec

Every gate-test trial, student logs:

- Component being tested (e.g., Stage 1 Component B: prediction calibration)
- Predicted score (0–10)
- Confidence interval
- Submitted score (post-grade)
- Timestamp

Aggregates to a personal calibration curve (per `tetlock-2015-superforecasting`).

### Implementation

- Minimum viable: Google Sheet with formulas. Cost: 0 code.
- v0.2: lightweight web app at `calibration.closer-curriculum.org` (or local Streamlit/Gradio for pilot).
- v1.0: integrated with reviewer-grading harness (Component 6).

### Build burden

~10 hours for Streamlit app + persistence. Or: skip code; ship Sheets template.

---

## 3 · Component 3 — Drill harness

### Functional spec

Per Stage 4–5 drill:

- Student selects persona from PERSONAS.md
- Drill runs as text-based simulation with the persona model
- Persona responds in character (LLM-driven, persona schema as system prompt)
- Recording (text transcript + optional audio if voice drill)
- Persona's hidden-criteria revealed post-drill
- Student writes self-review; comparison feeds Component 6

### Implementation

- Extension of `~/Developer/closer-sparring/` (currently stub).
- Persona schema (PERSONAS.md) is the input; LLM (Claude API recommended per Marion's stack) is the engine.
- v0.1: CLI script that takes persona_id + atlas technique_id + scenario; runs 5–30 turn simulation; saves transcript.
- v0.2: web app at `sparring.closer-curriculum.org`.

### Build burden

~40 hours for CLI v0.1; ~80 hours additional for web app. Phase C minimum: CLI v0.1.

### Honest caveat

Persona fidelity at this scale is the pilot's largest unverified assumption. The 15 personas in PERSONAS.md are decomposable but LLM-driven simulation against them may produce buyer-affect that doesn't match real-world buyers. **Pilot students need to be told this is an approximation** — they're drilling against the schema-tagged persona, not against a person. Real-world transfer is Stage-6 work, not Stage-4.

---

## 4 · Component 4 — Spaced-repetition runner

### Functional spec

Run the `atlas-techniques.csv` deck per Stage 3 spec: daily reviews, FSRS scheduling, ≥95% retention target.

### Implementation

- Anki with FSRS add-on. Import CSV directly.
- Alternative: Mochi, RemNote, Obsidian-SRS — same import.

### Build burden

~Zero. Off-the-shelf.

---

## 5 · Component 5 — Outcome-ledger client

### Functional spec

Per Stage 6+ deal: load template from `ledger-template.yaml`, populate, lock pre-registration, append calls, set outcome, compute calibration.

### Implementation

- v0.1: bare file system. Student copies `ledger-template.yaml` to `deals/{deal_id}.yaml`, edits manually. Coordinator-side aggregation script computes Brier scores etc.
- v0.2: CLI tool extending `~/Developer/sales-instrument/log_outreach.py`.
- v1.0: web app at `ledger.closer-curriculum.org`.

### Build burden

~20 hours for v0.1 CLI extension. Phase C minimum: v0.1.

---

## 6 · Component 6 — Reviewer-grading harness

### Functional spec

Per gate test:

- Reviewer 1 and Reviewer 2 each grade independently
- No comparison until both submit
- Cohen's κ computed per rubric dimension
- Disagreements logged; if κ < 0.7, anchor discussion triggers
- Final score = mean

### Implementation

- v0.1: Google Form per gate test + Google Sheet for κ computation. Cost: 0 code.
- v0.2: lightweight web app with auth + queue + κ-on-submission.

### Build burden

~20 hours for v0.2 web app. Phase C minimum: v0.1 (Sheets-based).

---

## 7 · Coordinator-side aggregator

### Functional spec

Pulls data from Components 1–6 weekly; produces digest:

- Per student: substrate trend, calibration curve, drill scores, ledger state
- Per cohort: gate-test pass rates, κ across rubrics, hypothesis-tracking against pre-registration

### Implementation

- Phase C v0.1: weekly manual aggregation by Marion + coordinator agents. Persisted in `pilot/aggregates/`.
- Phase C v0.2: scripted aggregator.

### Build burden

~Zero in v0.1 (manual). ~30 hours for scripted v0.2.

---

## 8 · Total Phase C v0.1 build burden

| Component | v0.1 burden |
|---|---|
| 1. Substrate ingest | 0 hrs |
| 2. Calibration logger | 0 hrs (Sheets) |
| 3. Drill harness | 40 hrs (CLI + LLM glue) |
| 4. SRS deck runner | 0 hrs (Anki) |
| 5. Outcome ledger | 20 hrs (CLI ext) |
| 6. Reviewer grading | 0 hrs (Sheets) |
| 7. Aggregator | 0 hrs (manual) |
| **Total** | **~60 hrs** of code, 4–6 weeks elapsed |

Phase C pilot can run on this. v0.2 of any component is a Phase C+1 improvement.

---

## 9 · Privacy + security

- All personal data (HRV, sleep, voice) is local to the student until they consent to share.
- Deal-ledger records contain buyer information; never leave student's environment.
- LLM API calls in Component 3 should redact buyer-identifying detail when drilling against PERSONAS.md — but persona simulations don't involve real-buyer data anyway.
- Aggregated outcome publication: anonymized + aggregated only.

---

## 10 · What this harness deliberately doesn't include

- **Auto-grading by LLM.** Tempting; cannot replace human inter-rater reliability for v1.0. Phase C uses human reviewers exclusively.
- **Mobile apps.** Web + CLI only; mobile is Phase D+ if at all.
- **Public auth / multi-tenant.** Pilot is N=3; multi-tenant is Phase D scaling.
- **Real-time pipeline coaching.** Out of scope for pilot.

---

## 11 · Cross-references

- `PROTOCOL.md` — pilot mechanics that this harness serves.
- `~/Developer/closer-sparring/` — Component 3 implementation target.
- `~/Developer/sales-instrument/` — Component 5 implementation reference.
- `~/Developer/closer-curriculum/curriculum/decks/atlas-techniques.csv` — Component 4 input.
- `~/Developer/closer-curriculum/curriculum/personas/PERSONAS.md` — Component 3 input.
- `~/Developer/closer-curriculum/curriculum/ledger/ledger-template.yaml` — Component 5 schema.

# L4 ↔ Atlas Cross-Reference

> The bridge between the Closing Evidence Atlas's 35-technique taxonomy and the curriculum's Layer-4 (Technique) mastery work. One table; one verdict-tracking convention; one stage-routing rule.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Phase A coordinator output. Re-syncs each time Atlas updates its `taxonomy/techniques.md` or publishes new Phase-3 verdicts.

---

## 0 · How to read this document

Three things travel together for each technique:

1. **Atlas verdict** — what the empirical record says. Today these are *priors* (Atlas Phase 2 pilot complete, Phase 3 partial). They become *findings* once Atlas-G3 ships.
2. **L4 mechanism mapping** — where the technique sits in the curriculum's Layer-4 decomposition: *recognition* (when to deploy), *delivery* (clean execution), *stacking* (composability with other moves).
3. **Curriculum stage routing** — which curriculum stage drills this technique: Stage 3 (technique inventory / recall), Stage 4 (delivery against personas), Stage 5 (in-sequence deployment).

A technique with Atlas verdict `folklore` does not enter Stage-3 or Stage-4 drills as a *deployable move*. It enters Stage-3 only as a *recognition exercise* — students learn to identify folklore moves in transcripts and explain why the field still teaches them.

---

## 1 · Master table

| `taxonomy_id` | Canonical name | Cluster | Atlas prior | Folklore risk | L4 mapping | Stage |
|---|---|---|---|---|---|---|
| **A · Compliance-gaining** | | | | | | |
| `fitd` | Foot-in-the-door | compliance | well-studied | low | recognition: small ask precedes target; delivery: graduated commitment cadence; stacking: pairs with `commitment-consistency` | S3 + S4 + S5 |
| `ditf` | Door-in-the-face | compliance | partially-studied | medium | recognition: extreme-then-retreat; delivery: concession-as-signal; stacking: anchors `extreme-anchor` | S3 + S4 |
| `lowball` | Low-ball | compliance | partially-studied | medium-high | recognition: commit-then-raise; delivery: post-commitment price reveal; stacking: dangerous in repeat-game | S3 only (ethics-flagged) |
| `tna` | That's-not-all | compliance | partially-studied | medium | recognition: serial bonuses before counter; delivery: cadence of additions; stacking: pairs with `reciprocity` | S3 + S4 |
| `disrupt-then-reframe` | Disrupt-then-reframe | compliance | well-studied (original); replication concerns | high (Carpenter 2013 caution) | recognition: pattern-interrupt window; delivery: micro-confusion + reframe in same breath; stacking: brittle | S3 only |
| **B · Cialdini six principles** | | | | | | |
| `reciprocity` | Reciprocity | social-cue | well-studied | low | recognition: unsolicited concession opportunity; delivery: asymmetric gift; stacking: foundation under most compliance moves | S3 + S4 + S5 |
| `scarcity` | Scarcity | framing | well-studied | low-medium (overused → backfire) | recognition: real vs. manufactured scarcity; delivery: time-bound concrete constraint; stacking: with `loss-framing` | S3 + S4 + S5 |
| `authority` | Authority cues | social-cue | partially-studied (commercial thin) | medium | recognition: credential salience moment; delivery: specific-not-titular credential; stacking: under `social-proof` | S3 + S4 |
| `social-proof` | Social proof | social-cue | well-studied | low | recognition: peer-set salience; delivery: specific named peers > anonymous N; stacking: with `authority` | S3 + S4 + S5 |
| `liking` | Liking / similarity / rapport | social-cue | partially-studied | medium (over-claimed) | recognition: substrate, not move; delivery: genuine commonality > scripted; stacking: prerequisite for most | S3 + S4 (substrate-level) |
| `commitment-consistency` | Commitment & consistency | compliance | partially-studied | medium | recognition: linkage-question opportunity; delivery: public micro-commitment chain; stacking: with `fitd` | S3 + S4 + S5 |
| **C · Framing** | | | | | | |
| `loss-framing` | Loss-aversion framing | framing | well-studied (broad lit) | low | recognition: status-quo cost > switching cost moment; delivery: concrete loss enumeration; stacking: with `scarcity`, `spin-implication` | S3 + S4 + S5 |
| `gain-framing` | Gain framing | framing | partially-studied (heterogeneous) | medium | recognition: prevention-vs-promotion fit; delivery: outcome specificity; stacking: with `regulatory-fit` | S3 + S4 |
| `regulatory-fit` | Regulatory fit | framing | well-studied | low | recognition: buyer's regulatory focus tag; delivery: matched message frame; stacking: meta-frame for `gain-framing` / `loss-framing` choice | S3 + S4 + S5 |
| `concrete-construal` | Concrete-vs-abstract | framing | well-studied | low | recognition: psychological distance to decision; delivery: near-construal specifics; stacking: with `loss-framing` | S3 + S4 + S5 |
| **D · Structural close** | | | | | | |
| `assumptive` | Assumptive close | structural-close | untested-in-database | high | recognition: late-stage post-objection-resolved moment; delivery: default-option phrasing; stacking: with `alternative-choice` | S3 only (pending Atlas verdict) |
| `alternative-choice` | Alternative-choice close | structural-close | untested-in-database | high | recognition: decision-narrowing moment; delivery: 2-option phrasing both favorable; stacking: with `assumptive` | S3 only (pending verdict) |
| `summary-close` | Summary close | structural-close | partially-studied (SPIN need-payoff overlap) | low-medium | recognition: pre-close convergence point; delivery: explicit value-summary mirroring buyer language; stacking: with `spin-need-payoff` | S3 + S4 + S5 |
| `trial-close` | Trial close | structural-close | partially-studied | medium | recognition: mid-conversation commitment-check moment; delivery: low-stakes binary question; stacking: with `calibrated-question` | S3 + S4 + S5 |
| `takeaway` | Takeaway close | structural-close | untested-in-database (scarcity-overlap evidence) | medium-high | recognition: deal-quality-asymmetry moment; delivery: credible willingness-to-walk; stacking: with `scarcity` | S3 + S4 (advanced) |
| `ben-franklin` | Ben Franklin close | structural-close | untested-in-database | high (vibes-heavy) | recognition: rational-buyer signal; delivery: pre-loaded pros list; stacking: with `summary-close` | S3 only (pending verdict) |
| `puppy-dog` | Puppy-dog close | structural-close | partially-studied (endowment lit) | low-medium | recognition: free-trial-feasibility moment; delivery: low-friction onboarding; stacking: SaaS-native | S3 + S4 + S5 |
| `sharp-angle` | Sharp-angle close | structural-close | untested-in-database | high | recognition: live-objection-with-known-resolution moment; delivery: if-I-can-then-will-you conditional; stacking: dangerous | S3 only (ethics-flagged) |
| **E · Question-form** | | | | | | |
| `calibrated-question` | Calibrated question | question-form | well-studied (MI / OARS literature) | low | recognition: discovery + objection moments; delivery: open + how-or-what stem; stacking: foundation under L3 (other-model) | S3 + S4 + S5 (centerpiece) |
| `labeling` | Affect labeling | question-form | well-studied (Lieberman 2007 + replications) | low | recognition: affect-spike moment; delivery: "it seems like…" stem; stacking: with `calibrated-question` | S3 + S4 + S5 |
| `mirroring` | Mirroring | question-form | partially-studied | medium | recognition: elaboration-needed moment; delivery: last-3-words echo; stacking: with `labeling` | S3 + S4 |
| `accusation-audit` | Accusation audit | question-form | untested-in-database | medium | recognition: pre-emption opportunity; delivery: name worst-case objection first; stacking: with `labeling` | S3 + S4 (advanced) |
| `spin-implication` | SPIN implication question | question-form | partially-studied (Rackham IBM data, thin replication) | low-medium | recognition: problem-magnification moment; delivery: cost-of-problem question; stacking: with `loss-framing`, `spin-need-payoff` | S3 + S4 + S5 |
| `spin-need-payoff` | SPIN need-payoff question | question-form | partially-studied | low-medium | recognition: pre-close convergence; delivery: buyer-generated-benefit elicitation; stacking: pre-`summary-close` | S3 + S4 + S5 |
| **F · Negotiation-anchor** | | | | | | |
| `extreme-anchor` | Extreme anchor | negotiation-anchor | well-studied | low | recognition: opening-number moment; delivery: defensible extreme; stacking: with `ditf` | S3 + S4 + S5 |
| `precise-anchor` | Precise number anchor | negotiation-anchor | well-studied (Mason et al. 2013) | low | recognition: any pricing offer; delivery: 3-significant-figure precision; stacking: under `extreme-anchor` | S3 + S4 + S5 |
| `anchor-with-range` | Range anchor | negotiation-anchor | partially-studied (Ames & Mason 2015) | low-medium | recognition: collaborative-frame negotiation; delivery: backed-bottom range; stacking: with `bracketing` | S3 + S4 |
| `bracketing` | Bracketing | negotiation-anchor | untested-in-database under this label | medium | recognition: target-anchored negotiation; delivery: target-as-midpoint range; stacking: with `anchor-with-range` | S3 only (pending verdict) |
| **G · Post-objection** | | | | | | |
| `feel-felt-found` | Feel-felt-found | post-objection | untested-in-database | high (scripted-cliche risk) | recognition: emotion-spike objection; delivery: structured but unscripted; stacking: with `social-proof` | S3 only (pending verdict) |
| `isolate-and-conquer` | Isolate-the-objection | post-objection | untested-in-database | medium | recognition: surface-objection moment; delivery: "is this the only thing standing between us?" stem; stacking: with `commitment-consistency` | S3 + S4 (advanced) |
| `reverse-objection` | Boomerang | post-objection | untested-in-database | high | recognition: objection-as-actually-a-buying-signal; delivery: reframe within turn; stacking: brittle | S3 only (pending verdict) |
| **H · Closing-environment** | | | | | | |
| `silence` | Strategic silence | closing-environment | untested-in-database | medium | recognition: post-offer moment; delivery: hold 3–8 seconds; stacking: foundation under most closes | S3 + S4 + S5 |
| `mutual-close-plan` | Mutual close plan (MAP) | closing-environment | untested-in-database under label (Gong/SBI commercial data exists) | low-medium | recognition: stage-transition moment; delivery: written shared timeline + stakeholder roles; stacking: with `multi-threading` | S3 + S4 + S5 (B2B core) |
| `multi-threading` | Multi-threading | closing-environment | untested-in-database (Challenger Customer commercial data exists) | low-medium | recognition: single-stakeholder-risk moment; delivery: ≥3 parallel relationships per deal; stacking: with `mutual-close-plan` | S3 + S4 + S5 (enterprise core) |

---

## 2 · Verdict-tracking convention

The Atlas verdict column updates when Atlas Phase 3 ships per-technique findings. Until then:

- **`well-studied` (prior)** — Phase A treats as deployable-with-monitoring. Atlas Phase 3 could still demote (e.g., DTR's well-studied original effect with Carpenter-2013 replication concerns).
- **`partially-studied` (prior)** — Phase A treats as deployable with explicit selection-effect tagging.
- **`untested-in-database` (prior)** — Phase A treats as *folklore-pending-verdict*. Drilled at Stage 3 for recognition only. Does not enter Stage 4–5 drills as a deployable move until Atlas-G3 promotes.

The rationale: a curriculum that pretends untested techniques are deployable is the same folklore it set out to escape. We let students read about them and recognize them in the wild, but we do not teach delivery of techniques whose effect has not been established.

This is a stricter standard than the practitioner canon. It is the standard the program's thesis requires.

---

## 3 · Folklore-risk scoring

The folklore-risk column flags techniques where the **gap between confidence-in-the-practitioner-literature** and **evidence-in-the-empirical-literature** is largest. Five techniques sit at `high` risk:

1. `assumptive` close
2. `alternative-choice` close
3. `ben-franklin` close
4. `sharp-angle` close
5. `feel-felt-found`
6. `reverse-objection`

These six are taught everywhere and tested nowhere. Stage-3 drills include explicit recognition of them in transcripts, paired with a written explanation of why the field teaches them despite no evidence. This is the curriculum's "anti-folklore" pedagogy in operation.

---

## 4 · Cluster-level routing

Each Atlas cluster maps to a different curriculum-stage emphasis:

| Cluster | Stage center-of-gravity | Why |
|---|---|---|
| Compliance | Stage 3–5 | The most-studied family; foundation moves stack across many sequences |
| Cialdini six | Stage 3–5 | Substrate principles, not just moves; drilled as posture in S4 |
| Framing | Stage 4–5 | Selection of frame depends on Layer 3 (other-model) read |
| Structural close | Stage 3 only for the untested; S4–5 for the supported (`summary`, `trial`, `puppy-dog`) | Most untested risk; treat with extreme epistemic humility |
| Question-form | Stage 3–5 | Centerpiece of L3 + L4 integration; `calibrated-question` is the master move |
| Negotiation-anchor | Stage 3–5 | Best empirical record outside MI/OARS; drilled live in S4 |
| Post-objection | Stage 3 only until Atlas verdicts ship | All currently untested; folklore-risk-medium-to-high |
| Closing-environment | Stage 3–5 (MAP + multi-thread are enterprise core) | Commercial data exists even where academic doesn't; tagged appropriately |

---

## 5 · Conflicts and open questions

1. **The curriculum plan references "39 techniques"; the Atlas taxonomy v0.1 has 35.** Per the Closer Foundation program memory, the taxonomy grew 35 → 39 during cataloging. This cross-reference reflects v0.1 (35). **Action:** sync after Atlas-G1 lock-in publishes v1.0.
2. **`takeaway` overlaps `scarcity` evidence.** Atlas prior tags it `untested-in-database under this label; scarcity-overlap evidence exists.` Cross-reference treats it as supported-by-overlap; a Phase-3 finding could narrow this.
3. **`mutual-close-plan` and `multi-threading` have strong commercial data** (Gong, SBI, Challenger Customer) but no academic database hits. The Atlas's inclusion criteria may exclude commercial-data evidence; the curriculum should not. **Action:** tag these as evidence-supported-via-industry-not-academic.
4. **The L4 agent is drafting `mechanism.md`, `failure-modes.md`, `bibliography.md` in parallel.** This cross-reference may need a follow-up reconciliation pass once those land.

---

## 6 · Update cadence

- After every Atlas Phase-3 verdict batch: re-sync the verdict column.
- After every taxonomy version bump: re-sync the technique list.
- After every curriculum-stage rubric update: re-sync the stage column.
- Deviations: logged in `~/Developer/closer-curriculum/DEVIATIONS.md` with date and reason.

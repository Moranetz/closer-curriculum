# Gate D Checklist — Public Release

> Pre-release verification list. Every item must be PASS before `gh repo create --public Moranetz/closer-curriculum` is run. Hard-gated by Closer Foundation cross-session rule §2.

**Owner:** Marion Moranetz · **Drafted:** 2026-05-12 · **Status:** Phase D v0.1 checklist. UNCHECKED — Gate D is pending Phase C pilot completion + Marion explicit approval.

---

## 0 · Hard-gates (zero-exception)

These cannot be skipped or default-proceed. Each requires explicit Marion approval.

- [ ] **Closer Foundation cross-session rule §2 explicit approval received.** Marion-text-confirmed, not silence-default.
- [ ] **Phase C pilot completed** (N=3 students through Stages 0–4; outcome data exists).
- [ ] **Outcome publication drafted with REAL numbers** — no placeholders survive into Phase D README or LinkedIn Post 32.
- [ ] **No identifiable buyer / client / pilot-student data leaks in any public file.** Audit pass by Marion + 1 reviewer.
- [ ] **License decided + LICENSE file added.** MIT for code; CC-BY-SA for curriculum text candidates.

---

## 1 · Repository hygiene

- [ ] All extraction records have `status: locked` or `status: reviewed` — none remain `draft`.
- [ ] `DEVIATIONS.md` audited; pseudo-pass deviations addressed or explicitly accepted.
- [ ] No coordinator-internal notes or scratch files in repo.
- [ ] No `~/.claude/memory/` references in any public file.
- [ ] No personal email addresses except Marion's professional one.
- [ ] No GCP / Stripe / Firebase / API keys in any file (false positive risk from extraction copy: scan).

---

## 2 · Empirical-base integrity

- [ ] Every Atlas cross-reference (`research/layers/L4-technique/atlas-crossref.md`) matches the current Atlas taxonomy version (re-sync if Atlas-G1 has published v1.0).
- [ ] All 16+ extractions have selection-effect tags applied.
- [ ] All claims in `mechanism.md` files cite specific bibliography entries.
- [ ] All failure-modes files cite specific bibliography entries.
- [ ] Master `research/_index.md` is current.
- [ ] `EXTRACTION_FORM.md` + `INCLUSION_CRITERIA.md` + `EPISTEMIC_WEIGHT.md` + `SELECTION_EFFECT_TAXONOMY.md` are locked (status note in each file).

---

## 3 · Curriculum integrity

- [ ] All 10 stage READMEs have complete Gate test sections.
- [ ] All 10 stage rubrics have anchored 0/3/5/7/10 dimensions.
- [ ] Persona library has ≥15 personas (target 30 in v1.0 — v0.1 ships 15, gap noted).
- [ ] SRS deck CSV imports cleanly into Anki + Mochi.
- [ ] Outcome ledger schema + template validate as YAML.
- [ ] Cross-references between stages and research/ files are accurate (broken-link check).

---

## 4 · Honest receipts surface

The public release MUST include, prominently:

- [ ] README "Honest limits" section listing what the curriculum cannot do.
- [ ] README explicit note that Phase C pilot N=3 limits external inference scope.
- [ ] README link to `DEVIATIONS.md` for methodology amendments.
- [ ] Atlas-cross-reference noting which techniques are untested-in-database and routed to recognition-only.
- [ ] Selection-effect tags visible in every extraction record.
- [ ] Folklore-risk-high techniques labeled explicitly.
- [ ] Replication-failed sub-claims labeled (Carney/Cuddy power-posing, Carpenter DTR, Losada ratio, etc.).

---

## 5 · Voice consistency

Per Marion's voice doctrine (`persuasion_max_voice.md`):

- [ ] README opens with hard premise, not feature list.
- [ ] Decomposition over vibes throughout.
- [ ] Behavioral-science vocabulary over folk-psychology.
- [ ] No "unlock your potential" / "supercharge" / "seamlessly" language.
- [ ] No CTA at end of marketing copy — closes with honest framing of fit.
- [ ] Sentences short; one-clause; semicolons sparse.

---

## 6 · External-facing files

- [ ] README.md — Persuasion-Max voice, complete (already drafted).
- [ ] EXECUTIVE_SUMMARY.md — one-page version (already drafted).
- [ ] LICENSE — chosen.
- [ ] CONTRIBUTING.md — if accepting external contributions in Phase D+. Default: not yet.
- [ ] CODE_OF_CONDUCT.md — if community discussions enabled.
- [ ] Marion-profile cross-link — update `Moranetz/moranetz` profile README "what's worth your 30 seconds" block.

---

## 7 · LinkedIn coordination

- [ ] LinkedIn Post 27 drafted, Atlas-scored, Viral-checked, ready to publish on launch day.
- [ ] Posts 28–31 sequenced 7–10 days apart in calendar.
- [ ] Post 32 deferred until real pilot-outcome data exists.
- [ ] Network seeding list assembled (per `linkedin_posting_workflow.md`).

---

## 8 · Cross-repo coherence

- [ ] `closer-foundation/SERIES_PLAN.md` updated to reference closer-curriculum as the pedagogical layer.
- [ ] `closing-evidence-atlas/README.md` adds curriculum link.
- [ ] `sales-instrument/README.md` adds curriculum link.
- [ ] `closer-sparring/` link from curriculum is live (not stub-only).
- [ ] `persuasion-trainer/` cross-link if relevant.
- [ ] `Persuasion-Max/` cross-link in research/L3-other-model/mechanism.md.

Per the Closer Foundation doctrine: each repo's README opens with the "this is part of the Closer Foundation series" framing.

---

## 9 · Post-release commitments

- [ ] Plan for v0.2 update cadence (quarterly).
- [ ] Plan for accepting community PRs (Phase D+1, not v1.0).
- [ ] Plan for handling external claims that the curriculum's approach is wrong — engagement principles pre-decided.
- [ ] Plan for Atlas-update propagation (when Atlas-G3 publishes new verdicts, curriculum re-syncs within one update cycle).

---

## 10 · Final pre-flight

- [ ] Marion has personally read README + EXECUTIVE_SUMMARY + 1 random extract + 1 random stage README + the Atlas cross-reference.
- [ ] Marion has slept on it (24-hour minimum between final review and public push).
- [ ] One trusted external operator has read README + given honest fit-of-positioning feedback.
- [ ] `gh auth status` confirms Marion-account active.
- [ ] Final scan: `grep -ri "TODO\|FIXME\|PLACEHOLDER" .` returns acceptable / empty.

---

## 11 · Publish sequence

When all above ✓:

```bash
cd ~/Developer/closer-curriculum
gh repo create Moranetz/closer-curriculum \
    --public \
    --source=. \
    --description "A behavioral-mechanics curriculum for sales mastery. Built on the Closing Evidence Atlas."
gh repo edit Moranetz/closer-curriculum \
    --homepage "https://moranetz.com/closer-curriculum" \
    --add-topic "sales,sales-pedagogy,behavioral-science,persuasion,empirical-research,closer-foundation"
```

Then:

- Update `Moranetz/moranetz` profile README.
- Publish LinkedIn Post 27.
- Notify Closer Foundation series — update SERIES_PLAN.md.
- Log in `DEVIATIONS.md`: Phase D public push date + commit hash.

---

## 12 · Rollback plan

If post-release issues surface:

- [ ] First 7 days: Marion monitors LinkedIn + repo issues daily.
- [ ] If correctible issue: patch + new commit + visible CHANGELOG entry. Do not delete + re-release.
- [ ] If structural issue (methodology challenged credibly): repo stays up; addendum issued; v0.2 revision planned.
- [ ] If unrecoverable: repo archived (not deleted); honest postmortem published.

The receipts-only doctrine extends to recovery: visible history beats clean retraction.

---

## 13 · Cross-references

- `README.md` (Phase D candidate).
- `EXECUTIVE_SUMMARY.md`.
- `LINKEDIN_DRAFTS.md`.
- `PROTOCOL.md` (Phase C — must complete before Gate D).
- `Moranetz/Persuasion-Max` — voice doctrine reference.
- LinkedIn posting workflow (operator-internal).
- `~/Developer/closer-foundation/SERIES_PLAN.md` — umbrella program (Closer Foundation series).

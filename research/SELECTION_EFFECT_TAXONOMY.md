# Selection-Effect Taxonomy — v0.1

> The controlled vocabulary for `selection_effect_tags` in extraction frontmatter. Every source carries the selection effects that could produce its claims without the claims being causal. Written in advance and not registered anywhere. Locked at Gate A.

**Status:** v0.1 — **LOCKED at Gate A on 2026-05-12**.

---

## Why this exists

Almost every sales-pedagogy claim of the form *"top performers do X"* is a correlational claim with a selection effect attached. The correlation is real; the causal direction is often the opposite of what the author asserts. This taxonomy makes those selection effects nameable and auditable.

A claim with no selection-effect tags is suspicious, not innocent. The extractor is required to look.

---

## The taxonomy

### Author-level

- **`author-also-practitioner`** — Author has a financial / reputational stake in the technique they recommend. Voss sells negotiation training; Hormozi sells offer-building courses. Recommendation is real; independence is not.
- **`survivorship-of-bestseller`** — The book exists because it sold. Identical books that didn't sell don't exist to be cited. Adjusts for publication selection.
- **`author-survivorship`** — The author's career exists because their methods worked *for them*. Methods that failed killed careers we don't get to read.

### Sample-level

- **`single-domain-extrapolation`** — Claim derived in one domain (FBI hostage; high-end real estate; SaaS Series A) and asserted to apply to commercial sales generally. Transfer untested.
- **`self-selected-respondents`** — Survey or interview data where respondents opted in. Top performers and bottom performers respond at different rates; the middle disappears.
- **`era-specific`** — Claim derived in a market era (cold-call era; pre-LinkedIn; pre-AI outreach) and asserted to apply now. Buyer behavior has shifted; the claim may not have.
- **`industry-specific`** — Claim from one industry (SaaS; insurance; D2C) generalized without test. Comp plans and buyer cycles differ enough to break transfer.
- **`role-specific`** — Claim from one role (BDR; AE; CSM; founder-led) generalized without test. Top BDR moves are not top AE moves.

### Inferential

- **`reverse-causation-candidate`** — *Top performers do X* may mean *X causes top performance* or *being a top performer enables X* (e.g., top reps get the best territories, which produces both better behaviors and better outcomes). Not adjudicated; tagged.
- **`confounded-by-comp-plan`** — Observed behavior is what the comp plan paid for. Removing the plan removes the behavior. Layer 7 sub-finding.
- **`confounded-by-manager`** — Observed behavior tracks the manager's coaching, not the rep. Doesn't transfer when manager changes.
- **`confounded-by-product-fit`** — Observed close rate is product-market-fit signal, not rep skill. Common in $0–$10M ARR founder-led data.

### Measurement-level

- **`outcome-not-measured`** — Source claims X causes better deals but reports only activity metrics or self-report. No revenue ground truth.
- **`short-horizon`** — Outcome measured at deal close; downstream retention / expansion / churn not measured. Common failure mode for high-pressure closing techniques.
- **`absence-of-counterfactual`** — No control group. "I did X and won the deal" without "I did X-prime and didn't."
- **`p-hacked-or-multiple-comparisons`** — Claim from a study testing many techniques and reporting the significant one. Common in older sales-effectiveness research.

### Publication

- **`replication-failed`** — Published claim that subsequently failed independent replication. Tag preserves the original claim with explicit demotion.
- **`publication-bias-candidate`** — Effect direction is consistent with what gets published; null results in the same domain rarely reach press.

---

## Tagging rules

1. **At least one tag per extraction** on at least one major claim, or the extractor flags `selection_effect_tags: [no-effects-identified]` *and* defends the absence in the §1 body. A blank list is a schema violation.
2. **Tags apply to specific claims, not the source.** A source can have weight-3 evidence on Claim A and weight-5-with-three-tags evidence on Claim B. The frontmatter lists the union of tags across all claims; the per-claim §1 entries list per-claim tags.
3. **Adding a tag is cheap.** Extractors over-tag rather than under-tag. The downstream Gate-A reviewer can demote a tag; missing tags are harder to detect.
4. **New tag types** were meant to be logged in the original plan entry; this list is locked at Gate A.

---

## Why this is non-optional

The Atlas exists because the sales field rewards confident causal claims that aren't causal. Selection-effect tagging is the cheapest single mechanism for preventing the curriculum from inheriting the field's bad habits at scale.

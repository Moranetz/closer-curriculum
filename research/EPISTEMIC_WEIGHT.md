# Epistemic Weight Ranking — v0.1

> The 1–5 epistemic-weight scale used in every extraction's frontmatter. Written before the extractions and not registered anywhere.

**Status:** v0.1 — **LOCKED at Gate A on 2026-05-12**.

---

## The scale

| Weight | What it means | Examples |
|---|---|---|
| **1** | Pre-registered meta-analysis with multiverse robustness; or systematic review of replication-resilient primary studies. The Atlas's own pooled results don't count here: they were withdrawn in December 2026. | Burger 1999 FITD meta-analysis; Cochrane-style reviews; the Atlas itself once published. |
| **2** | High-quality primary empirical study with adequate N, transparent methodology, and at least one independent replication. | Cialdini et al. 1978 lowball; Tan et al. 2016 ChangeMyView corpus study; longitudinal sales-performance studies (Roberge HubSpot N≥hundreds). |
| **3** | Industry-data report with named methodology and N, but no independent replication. Practitioner book by a top-decile operator with case-study data. Top-performer interview corpora when multiple unrelated performers agree. | RepVue compensation surveys; Forrester B2B-buyer reports; Roberge *Sales Acceleration Formula* (data-backed); Pavilion benchmarking reports. |
| **4** | Single top-performer practitioner book or extended interview. Named operator, traceable claims, but causal claims rest on personal track record only. | Voss 2016; Hormozi 2023 *$100M Offers*; Sandler 1996; SPIN-era Rackham. |
| **5** | Adjacent-domain text useful for vocabulary or mechanism analogies. Or a practitioner article without comparison data but with a decomposable mechanism. | Spence trial-summation books; Johnstone *Impro*; Ogilvy on advertising; one-off Sales Hacker posts. |

---

## How weight enters analysis

- **Layer bibliographies** sort by epistemic weight (1 first), then by year (newest first within weight).
- **Pattern claims** require ≥2 weight-3-or-better sources OR ≥3 weight-4-or-better sources to enter the curriculum as a *pattern*.
- **Single weight-5 source** can name a mechanism but not establish it; the claim is logged as "vocabulary candidate, not evidence-backed."
- **Conflicting claims**: higher weight wins. Ties resolved by recency, then by sample size if reported.
- **Atlas verdicts** override author-level claims regardless of source weight on the technique itself. If Voss claims "labels reduce resistance" and Atlas demotes "labeling" to folklore, the extraction records both and the curriculum follows Atlas.

---

## What weight does not encode

- **Practitioner fame.** A famous closer's book is still weight 4. Fame is a selection effect, not evidence.
- **Recency.** A 2024 listicle is not higher weight than a 1984 meta-analysis.
- **Marion's enthusiasm.** Marion's read of a source informs whether to extract it, not how heavily to weight it.

---

## Audit trail

Every extraction's `epistemic_weight` field is justified in the extraction body's §1 (claims index) by reference to the criteria above. A weight assignment that doesn't track the criteria is a schema violation.

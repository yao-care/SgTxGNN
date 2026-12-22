---
layout: default
title: Alfuzosin
parent: Low Evidence (L5)
nav_order: 61
drugbank_id: DB00346
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
monitor_inn: "Alfuzosin"
predicted_indications: ["Ambras type hypertrichosis universalis congenita", "hypertrichosis (disease)", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "familial isolated trichomegaly", "allergic urticaria", "persistent fetal circulation syndrome", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia"]
description: "Alfuzosin: predicted new indication Ambras type hypertrichosis universalis congenita (evidence level L5). In Singapore: 3 HSA registrations (3 valid)"
---

# Alfuzosin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
{: .fs-6 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

<div id="pharmacist" markdown="1">

## Pharmacist Assessment Report

</div>

## Alfuzosin: Ambras type hypertrichosis universalis congenita
{: .text-alpha }

## One-Sentence Summary

Alfuzosin is an alpha-1 adrenergic blocker originally used to treat benign prostatic hyperplasia (BPH).
The TxGNN model predicts it may be effective for **Ambras type hypertrichosis universalis congenita**,
but **no clinical trials and no publications** currently support this direction. It is a model prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ambras type hypertrichosis universalis congenita |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 3 of 3) |
| Number of Registrations | 3 (valid: 3) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for alfuzosin: "Alfuzosin is a selective antagonist of post-synaptic alpha 1 -adrenoreceptors, which are located in the prostate, bladder base, bladder neck, prostatic capsule, and prostatic urethra." ([DailyMed: Uroxatral (alfuzosin hcl) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9fc7f119-f36b-44cf-945d-940160f3afe3), label version 2024-12-05; accessed 2026-11-19.) Alfuzosin is known as an alpha-1A-selective adrenergic antagonist, and its efficacy in BPH is established. This relaxes smooth muscle in the prostate and bladder neck and eases urinary symptoms.

The predicted indication is a different kind of disease. Ambras syndrome is a rare congenital hypertrichosis linked to chromosome 8q22 rearrangements that affect TRPS1 regulation. No plausible pathway connects alpha-1 blockade to this genetic hair-growth disorder. The very high score (1.0000) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The other top predictions show the same pattern. Most are rare hair disorders or congenital malformation syndromes (hypertrichosis, trichomegaly, hypotrichosis, hair shaft abnormalities, Dandy-Walker and dental/periodontal malformation syndromes). Allergic urticaria and persistent fetal circulation syndrome are also predicted. None has trial or literature support, and none has a credible mechanistic link. Persistent fetal circulation syndrome is conceptually related to vasodilation, but alfuzosin has no neonatal safety data and carries a risk of hypotension.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

<!-- review:begin sg-lic-20261106-alfuzosin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "All four registrations are valid single-ingredient oral products." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-alfuzosin-1 -->

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN11579P | XATRAL XL TABLET 10 mg | TABLET | Valid |
| SIN13984P | RANFUZOSIN MODIFIED RELEASE TABLETS 10MG | TABLET, EXTENDED RELEASE | Valid |
| SIN15512P | APO-ALFUZOSIN PROLONGED RELEASE TABLET 10mg | TABLET, EXTENDED RELEASE | Valid |

<!-- licenses:end -->

---

## Safety Considerations

- **Contraindication-related conditions (from the knowledge graph, not label text)**: multiple system atrophy, postural orthostatic tachycardia syndrome, orthostatic hypotension, hypotensive disorder, long QT syndrome (including familial), torsades de pointes, liver failure, liver disease, gallbladder disease, and intraoperative floppy iris syndrome.
- **Drug Interactions**: 100 interactions were identified. Of those reviewed, the **Major** ones are:
  - Cisapride
  - Clarithromycin
  - Dolasetron

  Most other reviewed interactions are Moderate, including famotidine, aprepitant, bupropion, levofloxacin, granisetron, several SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin, ertugliflozin) and several laxatives. Cimetidine is Minor. The QT-related and CYP3A4-related interactions need particular attention.

Please refer to the package insert for the official warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score. There are no clinical trials or publications, and no plausible mechanism links alpha-1A blockade to Ambras syndrome or to the other predicted conditions. The evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data (MOA) for alfuzosin
- Package insert warnings and contraindications from HSA, which are needed for safety screening
- Preclinical or mechanistic evidence linking alpha-1 blockade to hair-follicle biology or TRPS1-related pathways
- Evidence on whether any of the lower-ranked predictions (for example allergic urticaria) have better scientific support
- A route-of-administration and formulation compatibility assessment. Current products are oral only.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "All four registrations are valid single-ingredient oral products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Uroxatral (alfuzosin hcl) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9fc7f119-f36b-44cf-945d-940160f3afe3) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


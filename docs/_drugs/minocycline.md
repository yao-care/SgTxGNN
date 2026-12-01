---
layout: default
title: Minocycline
parent: Low Evidence (L5)
nav_order: 677
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-20
monitor_inn: "Minocycline"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "exposure keratitis"]
description: "Minocycline: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). In Singapore: 5 HSA registrations (5 valid)"
---

# Minocycline
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Minocycline: Punctate epithelial keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Minocycline is a tetracycline-class antibiotic, originally used for bacterial infections such as urinary tract infection, bronchitis, acne, periodontitis, and gonorrhea.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**,
but **no clinical trials or publications** currently support this specific prediction, so it rests on model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9963 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 5 of 5) |
| Number of Registrations | 5 (valid: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for minocycline: "The mechanism of action of ARESTIN as an adjunct to scaling and root planing procedures for reduction of pocket depth in patients with adult periodontitis is unknown." ([DailyMed: Arestin (minocycline hydrochloride) prescribing information, OraPharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8515df41-1936-4f3b-86ba-d2bb2a8441fb), label version 2024-05-31; accessed 2026-11-19.) Based on known information, minocycline is a tetracycline-class antibiotic whose efficacy in bacterial infections and acne is established. Mechanistically, it may be applicable to inflammatory conditions of the ocular surface.

A plausible link is the anti-inflammatory and matrix metalloproteinase (MMP)-inhibiting activity of tetracyclines on the ocular surface. This class is used in meibomian gland dysfunction and blepharitis. This reasoning is inferred and is not supported by any trial or publication compiled for this report.

Other predictions in the top 10 (for example exposure keratitis, neurotrophic keratopathy, chronic rhinosinusitis) follow similar speculative reasoning.

## Clinical Trial Evidence

Currently no related clinical trials registered for punctate epithelial keratoconjunctivitis.

## Literature Evidence

Currently no related literature available for punctate epithelial keratoconjunctivitis.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN10155P | AA PHARMA MINOCYCLINE CAPSULE 100 mg | CAPSULE | Valid |
| SIN10160P | AA PHARMA MINOCYCLINE CAPSULE 50 mg | CAPSULE | Valid |
| SIN10266P | BORYMYCIN CAPSULE 100 mg | CAPSULE | Valid |
| SIN15172P | PERIOCLINE PERIODONTAL OINTMENT 2% W/W | OINTMENT | Valid |
| SIN15432P | BORYMYCIN CAPSULE 50MG | CAPSULE | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient products. The Quick Overview and the table above show the current number and status of HSA registrations. Four are oral capsules, and one is a periodontal ointment. No ophthalmic formulation is registered, so a new route of administration would likely be needed for an eye indication.

<!-- review:begin sg-lic-20261201s-minocycline-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All five registrations are valid single-ingredient products." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-minocycline-1 -->

## Safety Considerations

- **Contraindication-related conditions (from the knowledge graph, not package insert text)**: kidney disease, liver disease, gallbladder disease, Clostridium difficile colitis, perinatal necrotizing enterocolitis, pseudotumor cerebri, intracranial hypertension, pyoureter, dyskinesia of esophagus.
- **Drug Interactions**: 100 interactions were identified. Main ones include:
  - **Major**: isotretinoin and acitretin (retinoids; the risk of raised intracranial pressure is a known concern with tetracyclines).
  - **Moderate**: ethinylestradiol, amoxicillin, ampicillin, aminolevulinic acid (topical), calcium phosphate, calcium acetate, sodium citrate, bismuth subcitrate potassium, balsalazide, cannabidiol, brentuximab vedotin, and asparaginase products.
  - **Minor**: acetazolamide, hydrochlorothiazide, amiloride, bumetanide.
- A 2023 in vitro study also suggests a cytotoxicity signal for tetracyclines in tympanic membrane fibroblasts, relevant to any topical otic use.

Package insert warnings and contraindications were not available for this report. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a high model score (0.9963) and a plausible but unverified anti-inflammatory mechanism. No trials or publications address punctate epithelial keratoconjunctivitis, and no ophthalmic minocycline product is registered in Singapore. The evidence level is L5, so there is not enough basis to advance.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the Health Sciences Authority (HSA), which are required for safety screening
- Detailed mechanism of action data (for example from DrugBank)
- Literature search for tetracycline or minocycline in ocular surface inflammation, and any preclinical data in keratoconjunctivitis models
- Assessment of route compatibility, since an ophthalmic or topical ocular formulation would be needed and none is currently registered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Arestin (minocycline hydrochloride) prescribing information, OraPharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=8515df41-1936-4f3b-86ba-d2bb2a8441fb) |
| 2026-12-01 | "All five registrations are valid single-ingredient products." → The products in the table are single-ingredient products. The Quick Overview and the ta… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


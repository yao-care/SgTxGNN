---
layout: default
title: Mirtazapine
parent: Low Evidence (L5)
nav_order: 680
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-20
monitor_inn: "Mirtazapine"
predicted_indications: ["Ohdo syndrome and variants", "blepharophimosis - intellectual disability syndrome, Ohdo type", "benign paroxysmal torticollis of infancy"]
description: "Mirtazapine: predicted new indication Ohdo syndrome and variants (evidence level L5). In Singapore: 5 HSA registrations (5 valid)"
---

# Mirtazapine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Mirtazapine: Ohdo syndrome and variants
{: .text-alpha }

## One-Sentence Summary

Mirtazapine is an antidepressant originally used for depression (including major depressive disorder and anxiety-related conditions).
The TxGNN model predicts it may be effective for **Ohdo syndrome and variants**, a rare genetic neurodevelopmental disorder, but there are currently **0 clinical trials** and **0 publications** supporting this prediction. It is a computational signal only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ohdo syndrome and variants |
| TxGNN Prediction Score | 0.9942 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 5 of 5) |
| Number of Registrations | 5 (valid: 5) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for mirtazapine: "The mechanism of action of mirtazapine for the treatment of major depressive disorder, is unclear. However, its efficacy could be mediated through its activity as an antagonist at central presynaptic α 2 -adrenergic inhibitory autoreceptors and heteroreceptors and enhancing central noradrenergic and serotonergic activity." ([DailyMed: Remeronsoltab (mirtazapine) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98ad1917-a094-44f5-a28f-a64a8cfcd887), label version 2025-08-06; accessed 2026-11-19.) Mirtazapine is a monoaminergic antidepressant. It is generally understood to act through alpha-2 adrenergic antagonism and 5-HT2/5-HT3/H1 receptor blockade, which enhances noradrenergic and serotonergic transmission.

Ohdo syndrome is a rare genetic neurodevelopmental disorder (KAT6B-related). Its biology has no plausible connection to this mechanism, and no mechanistic link has been established. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The prediction should be treated as a hypothesis without support.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN12526P | REMERON SOLTAB 15 mg | TABLET | Valid |
| SIN12527P | REMERON SOLTAB 30 mg | TABLET | Valid |
| SIN13643P | Mirtazapine Sandoz Orodispersible Tablets 15mg | TABLET, ORALLY DISINTEGRATING | Valid |
| SIN13644P | Mirtazapine Sandoz Orodispersible Tablets 30mg | TABLET, ORALLY DISINTEGRATING | Valid |
| SIN14012P | APO-MIRTAZAPINE TABLET 30MG | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient oral products. The Quick Overview and the table above show the current number and status of HSA registrations.

<!-- review:begin sg-lic-20261201s-mirtazapine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All five licences are valid single-ingredient oral products." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-mirtazapine-1 -->

---

## Safety Considerations

Package insert warnings and contraindications were not available in the compiled data. Please refer to the package insert for full safety information.

- **Drug Interactions**: 100 interactions are recorded. The 20 reviewed include these major-level ones:
  - Bupropion
  - Lorcaserin
  - Dolasetron
  - Palonosetron

  Many others are moderate-level (e.g., clarithromycin, cimetidine, morphine, levofloxacin).
- **Knowledge-graph contraindication associations** (not label text; they need verification against the package insert):
  - Neurological and psychiatric: epilepsy, manic bipolar disorder, serotonin syndrome, drug-induced akathisia, multiple system atrophy
  - Haematological: neutropenia, agranulocytosis, hemoglobinopathy
  - Cardiovascular and cerebrovascular: orthostatic hypotension, postural orthostatic tachycardia syndrome, hypotensive disorder, stroke and cerebrovascular disorders, myocardial infarction
  - Hepatic, renal and metabolic: liver disease, gallbladder disease, impaired renal function, hypertriglyceridemia, obesity
- The predicted use would likely involve paediatric or infant patients, which raises additional safety concerns.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score. There are no trials or publications, and no biological rationale links a monoaminergic antidepressant to a KAT6B-related genetic disorder. The same applies to the closely related entries in the model's list, such as the Ohdo-type blepharophimosis syndrome.

**To proceed, the following is needed:**
- Mechanism-of-action data and a credible biological hypothesis connecting mirtazapine to Ohdo syndrome
- Preclinical or case-level evidence of benefit
- Package insert warnings and contraindications (not yet obtained)
- A paediatric safety assessment

**Note on other candidates:** Other predictions for this drug have stronger evidence and may be better directions to pursue:
- **Dysthymic disorder**: one completed Phase 2/3 trial and class-level meta-analysis support
- **Melancholia and neurotic depression**: largely overlap with the existing depression indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Remeronsoltab (mirtazapine) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=98ad1917-a094-44f5-a28f-a64a8cfcd887) |
| 2026-12-01 | "All five licences are valid single-ingredient oral products." → The products in the table are single-ingredient oral products. The Quick Overview and t… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


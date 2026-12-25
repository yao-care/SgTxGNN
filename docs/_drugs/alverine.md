---
layout: default
title: Alverine
parent: Low Evidence (L5)
nav_order: 74
drugbank_id: DB01616
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-12
description: "Alverine: predicted new indication Dysthymic disorder (evidence level L5). Approved use: Not stated in the Singapore licence records. Reference sources descri…"
monitor_inn: "Alverine"
predicted_indications: ["dysthymic disorder", "neurotic disorder", "anxiety disorder", "migraine disorder", "neurotic depression", "melancholia", "benign paroxysmal torticollis of infancy", "agoraphobia", "congenital isolated adrenocorticotropic hormone deficiency (disease)"]
---

# Alverine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Alverine: From Smooth Muscle Spasm to Dysthymic Disorder
{: .text-alpha }

## One-Sentence Summary

Alverine is a smooth muscle relaxant used in some countries for gastrointestinal spasm and cramps. The TxGNN model predicts it may be effective for **dysthymic disorder**, but this is a model prediction only, with **0 clinical trials** and **0 publications** specific to this indication. The nearest supporting evidence is for related mood and anxiety conditions: one preclinical mouse study on anxiety and one computational repositioning study on depression.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the Singapore licence records. Reference sources describe symptomatic relief of gastrointestinal smooth muscle spasm and cramps associated with dysmenorrhoea. |
| Predicted New Indication | Dysthymic disorder |
| TxGNN Prediction Score | 0.9983 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not currently available. Based on the information compiled for this report, alverine is a synthetic smooth muscle relaxant with reported 5-HT1A receptor antagonist activity. Its pharmacology record also lists an interaction with the HNF4A transcription factor, but this has no clear link to mood disorders.

The serotonin system plays a recognised role in mood and anxiety disorders, so a link between alverine and dysthymia is plausible. However, no direct evidence supports it. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other predicted indications are mostly in the same mood and anxiety group, which gives the signal some internal consistency:

- **Anxiety disorder (rank 3):** A 2014 mouse study reported anxiolytic-like effects of alverine citrate, consistent with 5-HT1A antagonism (L4).
- **Neurotic depression and melancholia (ranks 5 and 6):** A 2018 network-based repositioning study nominated alverine as a potential antidepressant candidate (L4).
- **Other predictions:** Migraine, infantile torticollis and congenital ACTH deficiency have no supporting evidence. The ACTH deficiency score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered for dysthymic disorder, nor for any of the other top-10 predicted indications.

## Literature Evidence

Currently no related literature is available for dysthymic disorder itself. The following publications relate to neighbouring predicted indications and offer only indirect support:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [25199966](https://pubmed.ncbi.nlm.nih.gov/25199966/) | 2014 | Preclinical (animal model) | European Journal of Pharmacology | Alverine citrate showed anxiolytic-like effects in mouse anxiety models, consistent with 5-HT1A antagonism. |
| [30087074](https://pubmed.ncbi.nlm.nih.gov/30087074/) | 2018 | Computational repositioning study | European Neuropsychopharmacology | A network-based repositioning approach nominated alverine as a potential antidepressant, with possible experimental validation. |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN16773P | ALVERSIME SOFT CAPSULES | CAPSULE | Valid |
| SIN17214P | ALMET CAPSULES | CAPSULE, LIQUID FILLED | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lic-20261201s-alverine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "None are cancelled." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-alverine-1 -->

The Quick Overview and the table above show the current number and status of HSA registrations.

<!-- review:begin sg-lic-20261106-alverine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both licences are valid single-ingredient products." Removed: it described the products as single-ingredient or combination products in a way that did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). Updated 2026-12-01: fixed licence counts or status removed; the current number and status are in the Quick Overview and the table under Singapore Market Information. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-alverine-1 -->

<!-- review:begin sg-lf-20261225-alverine-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Alverine contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | CAPSULE | 1 |
| Dosage form | CAPSULE, LIQUID FILLED | 1 |
| Route of administration | ORAL | 2 |
| Forensic classification | Pharmacy Only | 2 |
| Formulation | Combination product | 2 |
| Registrant | POLYMEDIC TRADING ENTERPRISE PTE LTD | 1 |
| Registrant | GOLDPLUS UNIVERSAL PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-alverine-1 -->

## Safety Considerations

- **Drug Interactions:** The only entry compiled is a pharmacological target interaction with hepatocyte nuclear factor-4-alpha (HNF4A). It is not a drug-drug interaction and has no assigned severity level.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for dysthymic disorder is supported only by a high model score (0.9983), with no trials or literature for this indication. The related evidence is limited to one mouse study and one computational study, so the indication stays at L5. The safety package is also incomplete, because package insert warnings and contraindications are unavailable.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from HSA, which is a blocking gap for safety screening
- Detailed mechanism of action data, for example from DrugBank
- Confirmation of the approved indications for the two Singapore licences
- Human clinical or mechanistic evidence for dysthymia. A more promising near-term direction is anxiety disorder, where preclinical data exist, and this could be framed as a research question.
- Assessment of whether the doses and formulations used in gastrointestinal care are suitable for a psychiatric indication

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "single-ingredient" | Corrected (revised 2026-12-01; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-01 | "None are cancelled." → (removed) | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


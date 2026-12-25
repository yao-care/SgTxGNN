---
layout: default
title: Fimasartan
parent: Low Evidence (L5)
nav_order: 429
evidence_level: L5
indication_count: 3
monitor_inn: "Fimasartan"
predicted_indications: ["pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "malignant hypertensive renal disease"]
last_modified_at: 2026-11-12
description: "Fimasartan: predicted new indication Pulmonary hypertension owing to lung disease and/or hypoxia (evidence level L5). Approved use: Hypertension"
---

# Fimasartan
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

## Fimasartan: From Hypertension to Pulmonary Hypertension Owing to Lung Disease and/or Hypoxia
{: .text-alpha }

## One-Sentence Summary

Fimasartan is an angiotensin II receptor blocker, originally used to treat hypertension.
The TxGNN model predicts it may be effective for **pulmonary hypertension owing to lung disease and/or hypoxia**, but there are currently **0 clinical trials** and **1 publication** (a preclinical study on a different condition), so the prediction is supported by the computational model only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension (relation recorded in the knowledge graph; the Singapore licence records contain no indication text) |
| Predicted New Indication | Pulmonary hypertension owing to lung disease and/or hypoxia |
| TxGNN Prediction Score | 0.9920 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism of action data is not available in the data compiled for this report. Based on known information, fimasartan is an angiotensin II type 1 receptor (AT1R) blocker. Its use in hypertension is recorded in the knowledge graph, and mechanistically it may be applicable to pulmonary vascular disease.

The renin-angiotensin system is implicated in pulmonary vascular remodelling and hypoxic pulmonary vasoconstriction, so blocking AT1R gives a plausible but unproven rationale. The high TxGNN score (0.992) is a computational prediction only. It is likely driven by shared hypertension and vascular pathway annotations among AT1R blockers.

The only linked publication studies myocardial ischaemia/reperfusion injury in an animal model, not pulmonary hypertension, so it offers no direct support. There is also a safety concern: systemic vasodilation and low blood pressure could worsen ventilation-perfusion matching in hypoxic lung disease.

Two other predictions were generated with the same score level: pulmonary hypertension with unclear multifactorial mechanism (0.9920) and malignant hypertensive renal disease (0.9916). Neither has any trials or literature. The renal prediction is the most mechanistically coherent, since RAS inhibition is a standard part of managing hypertensive kidney disease. However, malignant hypertension is an acute emergency usually managed with IV agents, and fimasartan already overlaps with the hypertension use, so it is not a true repurposing.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

No publication directly studies the predicted disease. The one linked publication is preclinical and addresses a different condition.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23642815](https://pubmed.ncbi.nlm.nih.gov/23642815/) | 2013 | Preclinical (animal model) | International Journal of Cardiology | Investigated the cardioprotective effect of fimasartan against myocardial ischaemia/reperfusion injury and how it reduces mitochondrial damage; not about pulmonary hypertension |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN15221P | KANARB TABLET 60MG | TABLET | Valid |
| SIN15222P | KANARB TABLET 120MG | TABLET | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient products held by Boryung Corporation (oral route). The Quick Overview and the table above show the current number and status of HSA registrations.

<!-- review:begin sg-lic-20261201s-fimasartan-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both are valid single-ingredient licences held by Boryung Corporation (oral route)." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-fimasartan-1 -->

<!-- review:begin sg-lf-20261225-fimasartan-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Fimasartan contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 2 |
| Route of administration | ORAL | 2 |
| Forensic classification | Prescription Only | 2 |
| Formulation | Single-ingredient product | 2 |
| Registrant | ZUELLIG PHARMA PTE. LTD. | 2 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-fimasartan-1 -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interaction records were found in the data compiled for this report, and no contraindications are recorded from the knowledge graph.

Of note for the predicted use: lowering systemic blood pressure may worsen ventilation-perfusion matching in patients with hypoxic lung disease.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score. No clinical trial or publication studies fimasartan in pulmonary hypertension, and the single publication addresses a different condition, so the evidence level is L5. The package insert safety information has also not been obtained.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA website
- Mechanism of action data (e.g. from DrugBank)
- Preclinical or clinical studies of fimasartan in pulmonary hypertension, including its haemodynamic and oxygenation effects in hypoxic lung disease
- Review of whether the malignant hypertensive renal disease prediction adds anything beyond the existing hypertension use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Both are valid single-ingredient licences held by Boryung Corporation (oral route)." → The products in the table are single-ingredient products held by Boryung Corporation (o… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


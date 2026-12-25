---
layout: default
title: Inclisiran
parent: Low Evidence (L5)
nav_order: 527
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
description: "Inclisiran: predicted new indication Potassium deficiency disease (evidence level L5). Approved use: Not stated in the Singapore licence data (the approved indication tex…"
monitor_inn: "Inclisiran"
predicted_indications: ["potassium deficiency disease", "esophageal disease", "atypical coarctation of aorta", "migraine disorder", "non-syndromic esophageal malformation", "migraine with brainstem aura", "aortic malformation", "esophageal ulcer", "Raynaud disease"]
---

# Inclisiran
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

## Inclisiran: From Lipid Lowering to Potassium Deficiency Disease
{: .text-alpha }

## One-Sentence Summary

Inclisiran is a small interfering RNA (siRNA) drug that silences PCSK9 in the liver to lower LDL cholesterol; in the HSA register data compiled for this report it appears as LEQVIO.
The TxGNN model predicts it may be effective for **potassium deficiency disease**, but **no clinical trials and no publications** currently support this prediction.
The model score is very high, yet it appears to be a model artifact rather than a real biological signal.

<!-- review:begin sg-lic-20261201s-inclisiran-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Inclisiran is a small interfering RNA (siRNA) drug marketed in Singapore as LEQVIO, which silences PCSK9 in the liver to lower LDL cholesterol." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-inclisiran-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the Singapore licence data (the approved indication text is empty). Mechanistically, it is an LDL-C-lowering drug. |
| Predicted New Indication | Potassium deficiency disease |
| TxGNN Prediction Score | 0.9993 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for inclisiran: "Inclisiran is a double-stranded small interfering ribonucleic acid (siRNA), conjugated on the sense strand with triantennary N-Acetylgalactosamine (GalNAc) to facilitate uptake by hepatocytes. In hepatocytes, inclisiran utilizes the RNA interference mechanism and directs catalytic breakdown of mRNA for PCSK9." ([DailyMed: Leqvio (inclisiran) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fc0afca-4513-4c35-b594-6544aee29a44), label version 2026-08-19; accessed 2026-11-19.) Based on known information, inclisiran is an siRNA that targets PCSK9 mRNA in hepatocytes, which increases LDL receptor availability and lowers LDL-C.

This mechanism has no known role in potassium homeostasis. No plausible mechanistic link between the original use and potassium deficiency disease was identified. The high TxGNN score appears to be a model artifact, and there are no trials or publications to back it.

**Other predictions reviewed:** The nine other top-ranked predictions are also weak. All are scored at the same L5 level, except aortic malformation (L4, see below).

| Rank | Predicted Disease | Score | Assessment |
|------|------|------|------|
| 2 | Esophageal disease | 0.9987 | No established link; prediction only |
| 3 | Atypical coarctation of aorta | 0.9986 | Congenital structural anomaly; LDL-C lowering would not correct it |
| 4 | Migraine disorder | 0.9983 | Speculative vascular or lipid link only |
| 5 | Non-syndromic esophageal malformation | 0.9983 | Developmental malformation; no plausible link |
| 6 | Migraine with brainstem aura | 0.9978 | Neurological/channelopathy etiology; no link |
| 8 | Aortic malformation | 0.9976 | Related trials are not about this condition (see below) |
| 9 | Esophageal ulcer | 0.9973 | No plausible mechanism |
| 10 | Raynaud disease | 0.9973 | Only a speculative endothelial link |

---

## Clinical Trial Evidence

Currently no related clinical trials are registered for potassium deficiency disease.

---

## Literature Evidence

Currently no related literature available.

---

<!-- review:begin sg-lt-20261225-inclisiran-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Inclisiran as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT05030428](https://clinicaltrials.gov/study/NCT05030428) | Study of Inclisiran to Prevent Cardiovascular (CV) Events in Participants With Established Cardiovascular Disease | Phase 3 | Active Not Recruiting | 17004 | Novartis Investigative Site | 2021-11-23 – 2027-05-10 |
| [NCT05739383](https://clinicaltrials.gov/study/NCT05739383) | A Study of Inclisiran to Prevent Cardiovascular Events in High-risk Primary Prevention Patients. | Phase 3 | Active Not Recruiting | 14012 | Novartis Investigative Site | 2023-03-09 – 2029-04-16 |
| [NCT04765657](https://clinicaltrials.gov/study/NCT04765657) | Study of Efficacy and Safety of Inclisiran in Asian Participants With Atherosclerotic Cardiovascular Disease (ASCVD) or ASCVD High Risk and Elevated L… | Phase 3 | Active Not Recruiting | 345 | Novartis Investigative Site | 2021-03-01 – 2026-12-28 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 3 trials found, 3 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-inclisiran-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN16295P | LEQVIO SOLUTION FOR INJECTION IN PREFILLED SYRINGE 284 MG/1.5 ML | INJECTION, SOLUTION | Valid |

<!-- licenses:end -->

---

<!-- review:begin sg-lf-20261225-inclisiran-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Inclisiran contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION, SOLUTION | 1 |
| Route of administration | SUBCUTANEOUS | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | NOVARTIS (SINGAPORE) PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-inclisiran-1 -->

## Safety Considerations

Please refer to the package insert for safety information.

No drug interaction records were found for inclisiran in the data compiled for this report.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score. There are no trials or publications, and no plausible mechanistic link between PCSK9 silencing and potassium homeostasis. The same applies to the other nine top-ranked predictions.

For aortic malformation (rank 8), two Phase 3 pediatric inclisiran trials were matched (NCT06597019 and NCT06597006). Both study familial hypercholesterolemia in children, not aortic malformation, so they do not support that indication.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA, which are currently missing and block safety screening
- Detailed mechanism of action data from DrugBank
- The approved indication text for the Singapore licence
- Any mechanistic or clinical rationale linking PCSK9 silencing to potassium deficiency disease, before further evaluation is considered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Leqvio (inclisiran) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6fc0afca-4513-4c35-b594-6544aee29a44) |
| 2026-12-01 | "Inclisiran is a small interfering RNA (siRNA) drug marketed in Singapore as LEQVIO, whi…" → Inclisiran is a small interfering RNA (siRNA) drug that silences PCSK9 in the liver to … | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


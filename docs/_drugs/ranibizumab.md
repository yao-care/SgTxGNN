---
layout: default
title: Ranibizumab
parent: Low Evidence (L5)
nav_order: 851
evidence_level: L5
indication_count: 9
monitor_inn: "Ranibizumab"
predicted_indications: ["diabetes mellitus type 2 associated cataract", "mature cataract", "immature cataract", "craniostenosis cataract", "tetanic cataract", "cortical cataract", "nuclear senile cataract", "senile cataract", "hemorrhagic disease of newborn"]
last_modified_at: 2026-11-20
description: "Ranibizumab: predicted new indication Diabetes mellitus type 2 associated cataract (evidence level L5). Approved use: Diabetic retinopathy, diabetic macular edema…"
---

# Ranibizumab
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

## Ranibizumab: From Diabetic Macular Edema and Related Retinal Diseases to Diabetes Mellitus Type 2 Associated Cataract
{: .text-alpha }

## One-Sentence Summary

Ranibizumab is an anti-VEGF injection for the eye.
The TxGNN model predicts it may be effective for **diabetes mellitus type 2 associated cataract**, but no clinical trials directly study this disease and the available **2 publications** only address diabetic macular edema.
The prediction is therefore supported by model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Diabetic retinopathy, diabetic macular edema, macular degeneration and related retinal conditions (relations recorded in the knowledge graph; the local licence records contain no indication text) |
| Predicted New Indication | Diabetes mellitus type 2 associated cataract |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for ranibizumab: "Ranibizumab products bind to the receptor binding site of active forms of VEGF-A, including the biologically active, cleaved form of this molecule, VEGF110. VEGF-A has been shown to cause neovascularization and leakage in models of ocular angiogenesis and vascular occlusion and is thought to contribute to pathophysiology of neovascular AMD, mCNV, DR, DME and macular edema following RVO." ([DailyMed: Nufymco (ranibizumab-leyk) prescribing information, Zydus Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=05ed75bc-ae21-480b-9be4-cbc51689dd8a), label version 2026-11-05; accessed 2026-11-19.) Ranibizumab is generally known as an anti-VEGF antibody fragment given by injection into the eye. This description comes from general knowledge, not from the data compiled for this report.

The score (0.9999) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, such as diabetic eye disease and diabetic cataract, not biological evidence. The cited studies deal with ranibizumab for diabetic macular edema, with cataract appearing only as a comorbidity or surgical context. No evidence shows that ranibizumab treats or prevents cataract formation, and no mechanism is evident by which VEGF blockade would clear lens opacity.

The same score also applies to several other cataract types (mature, immature, craniostenosis, tetanic, cortical, nuclear senile and senile cataract). This pattern suggests the TxGNN model (deep learning) may be reflecting similarities it learned between related cataract diseases, not biological evidence, rather than disease-specific signals.

Because no cited study directly addresses the predicted disease, the evidence level is L5, not the L4 shown in the source scoring.

## Clinical Trial Evidence

Currently no related clinical trials registered for this predicted indication.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20427088](https://pubmed.ncbi.nlm.nih.gov/20427088/) | 2010 | RCT | Ophthalmology | Compared ranibizumab or triamcinolone combined with laser against laser alone for diabetic macular edema. It does not study cataract treatment. |
| [40385737](https://pubmed.ncbi.nlm.nih.gov/40385737/) | 2025 | Cohort | Cureus | Visual outcomes and OCT biomarker changes after ranibizumab for diabetic macular edema in a tertiary hospital. It does not study cataract treatment. |

Both publications concern diabetic macular edema, not cataract.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13411P | Lucentis 10mg/ml Solution for Injection | INJECTION, SOLUTION | Valid |
| SIN14772P | LUCENTIS SOLUTION FOR INJECTION IN PRE-FILLED SYRINGE 1.65mg/0.165ml | INJECTION, SOLUTION | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-ranibizumab-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Ranibizumab contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION, SOLUTION | 2 |
| Route of administration | INTRAOCULAR | 2 |
| Forensic classification | Prescription Only | 2 |
| Formulation | Single-ingredient product | 2 |
| Registrant | NOVARTIS (SINGAPORE) PTE LTD | 2 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-ranibizumab-1 -->

## Safety Considerations

- **Knowledge-graph contraindication relations** (not label text): eye infectious disease and conjunctivitis.
- **Related case report**: a case of capsular block syndrome after an intravitreal ranibizumab injection in a patient with age-related macular degeneration (PMID 38476863). This is a possible adverse event in the lens-capsule area and is relevant to any cataract-related use.

Please refer to the package insert for further safety information, including warnings and drug interactions.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the model score alone. No clinical trial or publication directly studies ranibizumab in diabetes-associated cataract, and no plausible VEGF-related mechanism for treating lens opacity is evident. A case report even suggests a possible lens-related adverse event.

**To proceed, the following is needed:**
- Mechanism of action data and a plausible biological rationale linking VEGF inhibition to cataract
- Package insert warnings and contraindications from the HSA, and the approved indication text for both Singapore licences
- Direct clinical or preclinical studies in cataract, as opposed to diabetic macular edema
- Expert review to decide whether other candidates on the list deserve evaluation first

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Nufymco (ranibizumab-leyk) prescribing information, Zydus Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=05ed75bc-ae21-480b-9be4-cbc51689dd8a) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


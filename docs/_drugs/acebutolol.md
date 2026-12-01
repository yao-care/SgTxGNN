---
layout: default
title: Acebutolol
parent: Low Evidence (L5)
nav_order: 27
evidence_level: L5
indication_count: 1
monitor_inn: "Acebutolol"
predicted_indications: ["malignant hypertensive renal disease"]
last_modified_at: 2026-11-20
description: "Acebutolol: predicted new indication Malignant hypertensive renal disease (evidence level L5). Approved use: Hypertension"
---

# Acebutolol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Acebutolol: From Hypertension to Malignant Hypertensive Renal Disease
{: .text-alpha }

## One-Sentence Summary

Acebutolol is a beta-blocker originally used to treat hypertension.
The TxGNN model predicts it may be effective for **malignant hypertensive renal disease**,
but currently there are **0 clinical trials** and **0 publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hypertension (recorded in the knowledge graph; the Singapore licence records contain no indication text) |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9910 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 3 of 3) |
| Number of Registrations | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for acebutolol: "Acebutolol is a cardioselective, β-adrenoreceptor blocking agent, which possesses mild intrinsic sympathomimetic activity (ISA) in its therapeutically effective dose range." ([DailyMed: acebutolol hydrochloride prescribing information, AvKARE](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fa40a564-a579-15c1-e053-6294a90ad8e9), label version 2026-01-13; accessed 2026-11-19.) Based on known information, acebutolol is a cardioselective beta-1 blocker with intrinsic sympathomimetic activity. Its blood-pressure-lowering effect in hypertension is recorded in the knowledge graph, and mechanistically it may be applicable to hypertension-related kidney disease. Beta-1 blockade reduces renin release and sympathetic activation, both of which contribute to hypertensive kidney injury.

Malignant hypertensive renal disease is a severe end-organ complication of uncontrolled hypertension. The link to the original indication is therefore close. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. In effect, this is an extension of the existing use to a complication, not a novel use.

There is also a clinical limitation. Beta-blockers are not first-line for malignant hypertension with renal involvement. Intravenous agents (such as labetalol, nicardipine, clevidipine or nitroprusside) and renin-angiotensin system blockade are generally preferred. Oral acebutolol would have a limited role in acute management.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN08620P | APO-ACEBUTOLOL TABLET 200 mg | TABLET, FILM COATED | Valid |
| SIN08621P | APO-ACEBUTOLOL TABLET 100 mg | TABLET, FILM COATED | Valid |
| SIN08636P | APO-ACEBUTOLOL TABLET 400 mg | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient products from Apotex Inc. The Quick Overview and the table above show the current number and status of HSA registrations. The number of registrations is 3 (all licences, none partial).

<!-- review:begin sg-lic-20261201s-acebutolol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All three are single-ingredient products from Apotex Inc and are currently valid." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-acebutolol-1 -->

## Safety Considerations

- **Relations recorded in the knowledge graph as contraindications** (not taken from label text): anxiety disorder, neurotic disorder, dysthymic disorder, kidney disease, liver disease, gallbladder disease, asthma (including intrinsic and allergic), psoriasis, diabetes mellitus and diabetic ketoacidosis, myasthenia gravis, pheochromocytoma and related adrenal or paraganglioma tumours, peripheral vascular disease, atrioventricular block, pulmonary emphysema, and sick sinus syndrome. Several others are listed for cancers (duodenum, small intestine, heart, adrenal gland). Note that kidney disease is on this list, which is relevant to the predicted renal indication.
- **Drug Interactions**: 100 interactions were found in total. The 20 retrieved include moderate-level ones with acetohexamide, chlorpropamide, canagliflozin and dapagliflozin (diabetes drugs), atropine, clidinium, bupropion, cimetidine, betamethasone, budesonide, and several calcium salts. Minor-level ones include aluminium hydroxide, acetylsalicylic acid and attapulgite.

Please refer to the package insert for the label warnings and contraindications, as these were not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting clinical trials or publications (L5). It is largely an extension of the existing hypertension use to a severe complication, where beta-blockers are not a preferred option. The knowledge graph also records kidney disease as a contraindication relation.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA (a blocking gap for safety screening)
- Detailed mechanism of action data
- A literature and trial search specifically on beta-blockers in malignant hypertensive nephropathy
- Clarification of the approved indications on the Singapore licences
- Review of the kidney-disease contraindication relation against the label and clinical practice

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: acebutolol hydrochloride prescribing information, AvKARE](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fa40a564-a579-15c1-e053-6294a90ad8e9) |
| 2026-12-01 | "All three are single-ingredient products from Apotex Inc and are currently valid." → The products in the table are single-ingredient products from Apotex Inc. The Quick Ove… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


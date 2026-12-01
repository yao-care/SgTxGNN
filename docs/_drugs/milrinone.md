---
layout: default
title: Milrinone
parent: Low Evidence (L5)
nav_order: 676
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
monitor_inn: "Milrinone"
predicted_indications: ["alopecia", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia", "diffuse alopecia areata", "headache disorder", "migraine disorder", "migraine with brainstem aura", "trigeminal autonomic cephalalgia", "acute pulmonary heart disease"]
description: "Milrinone: predicted new indication Alopecia (evidence level L5). In Singapore: 1 HSA registration (1 valid)"
---

# Milrinone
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

## Milrinone: Alopecia
{: .text-alpha }

## One-Sentence Summary

Milrinone is an injectable PDE3 inhibitor used for congestive heart failure. The TxGNN model predicts it may be effective for **alopecia**, but **no clinical trials and no publications** currently support this direction. The prediction rests on model output alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Alopecia |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for milrinone: "Milrinone is a positive inotrope and vasodilator, with little chronotropic activity different in structure and mode of action from either the digitalis glycosides or catecholamines." ([DailyMed: Milrinone Lactate In Dextrose (milrinone lactate) prescribing information, Gland Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=838da14b-c070-4c09-b088-99e7c64d9964), label version 2021-08-25; accessed 2026-11-19.) Pharmacology records, however, list milrinone as acting on phosphodiesterase 3A and 3B, and also on PDE2A and PDE5A. Inhibiting PDE3 raises cAMP. In the heart this increases contractility, and in vascular smooth muscle it causes vasodilation. That profile explains its use in decompensated heart failure.

The link to alopecia is speculative. One could argue that vasodilation might improve hair follicle perfusion, or that cAMP signalling might influence follicle biology. No study in the compiled data tests either idea. The very high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Milrinone is not an established treatment for any hair disorder.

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
| SIN15249P | MILRINONE-BAXTER CONCENTRATED SOLUTION FOR INJECTION 10MG/10ML | INJECTION, SOLUTION, CONCENTRATE | Valid |

<!-- licenses:end -->

The local product in the HSA data is an injectable. A systemic injection is a poor fit for a non-life-threatening condition like alopecia, so route compatibility would need to be addressed if this direction were pursued.

<!-- review:begin sg-lic-20261201s-milrinone-2 -->

> **Review correction (2026-12-01)**: Originally stated: "The only registered product is an injectable." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-milrinone-2 -->

---

## Safety Considerations

- **Knowledge-graph contraindication signals** (these come from drug-disease relationships in the knowledge graph, not from package insert text): kidney disease, pyoureter, hypotensive disorder, myocardial infarction, coronary thrombosis, hemoglobinopathy, sudden cardiac arrest, heart conduction disease, pulmonary valve stenosis, hypertrophic cardiomyopathy (including the familial form).
- **Drug Interactions**: Five moderate-level interactions were identified: amifostine, diatrizoate, anagrelide, ozanimod and procarbazine.

For label-based warnings and contraindications, please refer to the package insert.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The alopecia prediction has a very high model score but no supporting trials, literature or plausible mechanism. The safety profile of a systemic cardiac inotrope (hypotension, arrhythmia, cardiovascular contraindication signals) is hard to justify for a non-life-threatening condition.

**To proceed, the following is needed:**
- Preclinical or mechanistic evidence linking PDE3 inhibition or cAMP signalling to hair follicle biology
- Package insert warnings and contraindications from the HSA, to complete the safety screening
- Mechanism-of-action data from DrugBank
- An assessment of route compatibility, since the local product in the HSA data is an injectable form

<!-- review:begin sg-lic-20261201s-milrinone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "An assessment of route compatibility, since only an injectable form is registered in Singapore" Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-milrinone-1 -->

**Note on other predictions:** Among the other predicted indications compiled for milrinone, **congestive heart failure** and **acute pulmonary heart disease** have much stronger support (L2, Proceed with Guardrails). They are better candidates for further evaluation than alopecia. However, congestive heart failure is already milrinone's established use, so it is not a repurposing opportunity. The pulmonary heart disease support comes mainly from acute heart failure studies and one Phase 4 comparison with dobutamine.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action text is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Milrinone Lactate In Dextrose (milrinone lactate) prescribing information, Gland Pharma Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=838da14b-c070-4c09-b088-99e7c64d9964) |
| 2026-12-01 | "- An assessment of route compatibility, since only an injectable form is registered in …" → - An assessment of route compatibility, since the local product in the HSA data is an i… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-01 | "The only registered product is an injectable." → The local product in the HSA data is an injectable. | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


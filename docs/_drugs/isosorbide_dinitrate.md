---
layout: default
title: Isosorbide Dinitrate
parent: Low Evidence (L5)
nav_order: 555
evidence_level: L5
indication_count: 10
monitor_inn: "Isosorbide dinitrate"
predicted_indications: ["alopecia", "congenital hypotrichosis milia", "hypotrichosis simplex of the scalp", "pulmonary hypertension", "diffuse alopecia areata", "vascular disease", "hypertrichosis (disease)", "kyphoscoliotic heart disease", "visceral calciphylaxis", "arterial thoracic outlet syndrome"]
last_modified_at: 2026-11-20
description: "Isosorbide Dinitrate: predicted new indication Alopecia (evidence level L5). Approved use: Not stated in the Singapore licence records (indication text is blank)"
---

# Isosorbide Dinitrate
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

## Isosorbide Dinitrate: From Nitrate Vasodilator to Alopecia
{: .text-alpha }

## One-Sentence Summary

Isosorbide dinitrate is a nitric oxide (NO)-releasing vasodilator, and the licence records compiled for this report do not state an approved indication.
The TxGNN model predicts it may be useful for **alopecia**, but **0 clinical trials** and **0 publications** currently support this direction, so this is a model prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the Singapore licence records (indication text is blank) |
| Predicted New Indication | Alopecia |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for hydralazine hydrochloride and isosorbide dinitrate (a combination product containing isosorbide dinitrate): "Isosorbide dinitrate is a vasodilator affecting both arteries and veins." ([DailyMed: Bidil (hydralazine hydrochloride and isosorbide dinitrate) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e1e63cd5-d1e4-4af5-bad5-1ad41ea46b00), label version 2025-11-30; accessed 2026-11-19.) Isosorbide dinitrate is generally understood as an NO donor that relaxes blood vessels. A theoretical link to alopecia is improved blood flow to the scalp, similar in concept to minoxidil, which is a vasodilator and potassium-channel opener.

This link is speculative. No study in the compiled data tests isosorbide dinitrate in hair loss. The high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. Because the drug acts mainly on blood vessels, it is also unclear whether it would affect hair loss that is driven by other mechanisms.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN00055P | AA PHARMA ISDN TABLET 10 mg | TABLET | Valid |
| SIN01139P | APO-ISDN TABLET 5 mg | TABLET | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient oral products from Apotex Inc. The Quick Overview and the table above show the current number and status of HSA registrations.

<!-- review:begin sg-lic-20261201s-isosorbide_dinitrate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both are single-ingredient oral products from Apotex Inc and are currently valid." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-isosorbide_dinitrate-1 -->

## Safety Considerations

- **Relations recorded in the knowledge graph (not label text):** The knowledge graph records contraindication relations with the following conditions:
  - Low blood pressure (hypotensive disorder)
  - Hypertrophic cardiomyopathy
  - Coronary artery disease
  - Stroke and cerebrovascular disorders, cerebral infarction, and intracerebral hemorrhage
  - Myocardial infarction and coronary thrombosis
  - Anaemia and haemoglobinopathy
  - Hyperthyroidism, Graves disease and thyrotoxicosis
  - Raised intracranial pressure (intracranial hypertension, pseudotumor cerebri)
  - Slow acetylation
  - Rowell syndrome

  These are not confirmed label contraindications and need to be checked against the package insert.
- **Drug Interactions:** The data compiled for this report list 100 interactions in total. The listed moderate-level ones include:
  - Bupropion
  - Morphine and opium
  - Dronabinol and nabilone
  - Sapropterin
  - Rosiglitazone
  - The SGLT2 inhibitors canagliflozin, dapagliflozin, empagliflozin and ertugliflozin

  Omeprazole is listed as minor.

Please refer to the package insert for warnings and label contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on the model score. No clinical trials or publications address alopecia, and the proposed mechanism is theoretical. The two Singapore licences are for oral tablets, and no scalp-directed formulation appears in the data.

**To proceed, the following is needed:**
- Preclinical or early clinical evidence that isosorbide dinitrate affects hair growth or scalp blood flow
- Detailed mechanism of action data
- Package insert warnings and contraindications from the HSA, to complete safety screening
- Assessment of a suitable route of administration, since the registered products are oral tablets
- A safety plan for low blood pressure and nitrate tolerance

**Other predictions in the model output:** Other predicted indications are also at Hold with model prediction only, except pulmonary hypertension and vascular disease. Pulmonary hypertension has small, mostly older haemodynamic studies, and vascular disease has a Phase 3 trial of isosorbide dinitrate spray in diabetic foot ulcers (NCT02789033). Both are worth a separate evaluation.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Bidil (hydralazine hydrochloride and isosorbide dinitrate) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e1e63cd5-d1e4-4af5-bad5-1ad41ea46b00) |
| 2026-12-01 | "Both are single-ingredient oral products from Apotex Inc and are currently valid." → The products in the table are single-ingredient oral products from Apotex Inc. The Quic… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


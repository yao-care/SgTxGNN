---
layout: default
title: Flavoxate
parent: Low Evidence (L5)
nav_order: 433
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-20
description: "Flavoxate: predicted new indication Attention deficit hyperactivity disorder, inattentive type (evidence level L5). Approved use: Not stated in the Singapore licence records"
monitor_inn: "Flavoxate"
predicted_indications: ["attention deficit hyperactivity disorder, inattentive type", "irritable bowel syndrome", "specific developmental disorder", "attention deficit-hyperactivity disorder", "cauda equina syndrome", "obsolete neurogenic bladder (disease)", "gastroduodenitis", "peptic ulcer disease"]
---

# Flavoxate
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Flavoxate: From Urinary Tract Antispasmodic Use to Attention Deficit Hyperactivity Disorder, Inattentive Type
{: .text-alpha }

## One-Sentence Summary

Flavoxate is a urinary tract antispasmodic marketed in Singapore as single-ingredient oral tablets.
The TxGNN model predicts it may be effective for **attention deficit hyperactivity disorder, inattentive type**, but **no clinical trials and no publications** were found to support this prediction.
The top-ranked prediction appears to be a TxGNN model (deep learning) artifact, and the most mechanistically credible candidate in the list is **irritable bowel syndrome**.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the Singapore licence records (all four licences have an empty indication field); flavoxate is generally known as a urinary tract antispasmodic |
| Predicted New Indication | Attention deficit hyperactivity disorder, inattentive type |
| TxGNN Prediction Score | 0.9975 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 4 of 4) |
| Number of Registrations | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for flavoxate: "Flavoxate hydrochloride counteracts smooth muscle spasm of the urinary tract and exerts its effect directly on the muscle. In a single study of 11 normal male subjects, the time to onset of action was 55 minutes." ([DailyMed: flavoxate hydrochloride prescribing information, PuraCap Laboratories LLC dba Blu Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f6a06eda-2480-4c0d-8d1e-9e3e89d3ee88), label version 2025-12-11; accessed 2026-11-19.) Based on general pharmacology, flavoxate is a urinary tract antispasmodic with antimuscarinic, phosphodiesterase-inhibiting and local anaesthetic properties.

For the top-ranked prediction, **there is no clear mechanistic link**. ADHD pathophysiology centres on dopaminergic and noradrenergic dysregulation, which flavoxate does not target. Antimuscarinic effects on the central nervous system could even worsen attention. The high score is most likely an artifact of the TxGNN model (deep learning). The same applies to the related predictions "attention deficit-hyperactivity disorder" (a duplicate or parent concept) and "specific developmental disorder". Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Among the ten predictions, the more plausible ones are:

- **Irritable bowel syndrome (score 0.9974)**: Smooth muscle relaxation through antimuscarinic activity and PDE inhibition parallels other antispasmodics used in IBS, such as hyoscine and dicyclomine. This is the most mechanistically credible candidate, but it is a prediction only.
- **Neurogenic bladder (obsolete ontology term, score 0.9913)**: The bladder smooth muscle relaxant and antimuscarinic actions overlap with management of detrusor overactivity and urgency. The obsolete term needs to be mapped to a current disease concept, and better-evidenced agents such as oxybutynin exist.

The remaining predictions (cauda equina syndrome, gastroduodenitis, peptic ulcer disease, pharyngitis, chondromyxoid fibroma) have weak, indirect, or no mechanistic rationale.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN09677P | CLEANXATE TAB 200 mg | TABLET, SUGAR COATED | Valid |
| SIN12007P | URISPAS 200 TABLET 200 mg | TABLET, FILM COATED | Valid |
| SIN12299P | LAVOXEN TABLET 200 mg | TABLET, FILM COATED | Valid |
| SIN16400P | URIPAX FILM COATED TABLET 200MG | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient oral products. The Quick Overview and the table above show the current number and status of HSA registrations.

<!-- review:begin sg-lic-20261201s-flavoxate-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All four licences are valid single-ingredient oral products." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-flavoxate-1 -->

---

<!-- review:begin sg-lf-20261225-flavoxate-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Flavoxate contain 4 registrations: 4 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 3 |
| Dosage form | TABLET, SUGAR COATED | 1 |
| Route of administration | ORAL | 4 |
| Forensic classification | Prescription Only | 4 |
| Formulation | Single-ingredient product | 4 |
| Registrant | ZYFAS PHARMA PTE LTD | 1 |
| Registrant | DCH AURIGA SINGAPORE | 1 |
| Registrant | SHOEI UNIVERSAL CORPORATION PTE LTD | 1 |
| Registrant | YUNG SHIN PHARMACEUTICAL (SINGAPORE) PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 4 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-flavoxate-1 -->

## Safety Considerations

- **Disease contraindications from the knowledge graph** (not taken from label text): angle-closure glaucoma, closed-angle glaucoma, pyloric stenosis, paralytic ileus, intestinal obstruction, familial visceral myopathy, active peptic ulcer disease, urinary tract obstruction.
- **Drug Interactions**: 74 interactions were identified. Two are rated **Major**: potassium citrate and potassium chloride. Most of the others are rated Moderate and mainly involve other anticholinergic or antimuscarinic agents (e.g., hyoscyamine, atropine, glycopyrronium, dicyclomine, scopolamine, trospium, propantheline) and agents that slow gastrointestinal motility (e.g., loperamide, morphine, eluxadoline). Others include dronabinol, nabilone, metoclopramide, pramlintide and prucalopride.

Please refer to the package insert for warnings and label contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction has no supporting clinical trials or literature and no plausible mechanism. Its high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The evidence level is L5 (model prediction only). The known antimuscarinic profile could also worsen attention, and the knowledge graph lists several contraindicated conditions.

**To proceed, the following is needed:**
- Mechanism of action data for flavoxate
- Package insert warnings and contraindications from the HSA
- The approved indication text for the Singapore licences
- If pursuing a different direction, a focused literature and trial search for **irritable bowel syndrome** (the most plausible candidate) and a mapping of the obsolete neurogenic bladder term to a current disease concept
- A review of the anticholinergic burden and the Major potassium interactions before any new use is considered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: flavoxate hydrochloride prescribing information, PuraCap Laboratories LLC dba Blu Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=f6a06eda-2480-4c0d-8d1e-9e3e89d3ee88) |
| 2026-12-01 | "All four licences are valid single-ingredient oral products." → The products in the table are single-ingredient oral products. The Quick Overview and t… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 4 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


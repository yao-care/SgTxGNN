---
layout: default
title: Avibactam
parent: Low Evidence (L5)
nav_order: 125
evidence_level: L5
indication_count: 4
monitor_inn: "Avibactam"
predicted_indications: ["ureter tuberculosis", "urinary schistosomiasis", "polyclonal hyperviscosity syndrome", "hyperamylasemia"]
last_modified_at: 2026-11-12
description: "Avibactam: predicted new indication Ureter tuberculosis (evidence level L5). Approved use: Pyelonephritis"
---

# Avibactam
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **4** 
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

## Avibactam: From Pyelonephritis to Ureter Tuberculosis
{: .text-alpha }

## One-Sentence Summary

Avibactam is a beta-lactamase inhibitor, and pyelonephritis is its original indication.
The TxGNN model predicts it may be useful for **ureter tuberculosis**, but **no clinical trials and no publications** were found for this prediction, so it is a computational signal only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Pyelonephritis (a relation recorded in the knowledge graph; the Singapore licence record has no indication text) |
| Predicted New Indication | Ureter tuberculosis |
| TxGNN Prediction Score | 0.9911 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Avibactam is a non-beta-lactam beta-lactamase inhibitor (diazabicyclooctane). It restores the activity of ceftazidime against Ambler class A, class C and some class D enzymes. This description comes from general pharmacological knowledge. ChEMBL (EMBL-EBI) records the mechanism of action of avibactam as: Bacterial beta-lactamase TEM inhibitor ([ChEMBL CHEMBL2107817 (avibactam sodium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2107817), CC BY-SA 3.0; accessed 2026-12-01.)

*Mycobacterium tuberculosis* produces a chromosomally encoded class A beta-lactamase (BlaC). Preclinical work has reported that avibactam can inhibit BlaC, which gives a plausible but indirect rationale. The high score probably reflects the shared genitourinary infection context of the original pyelonephritis relation, rather than any direct evidence in tuberculosis.

Ceftazidime-avibactam is not a standard anti-tuberculosis regimen. Any use would need confirmation of activity and dosing in dedicated studies.

Other predictions for this drug were also screened and are weaker:
- **Urinary schistosomiasis** (score 0.9906): the cause is a parasite, with no plausible target for avibactam. The only link is treating a secondary bacterial urinary infection. Praziquantel remains the standard of care.
- **Polyclonal hyperviscosity syndrome** (0.9901) and **hyperamylasemia** (0.9901): no mechanistic link could be identified. The scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

<!-- review:begin sg-lic-20261106-avibactam-1 -->

> **Review correction (2026-11-24)**: Originally stated: "The number of approvals is 1 licence, which is valid and marketed." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-avibactam-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN15870P | ZAVICEFTA POWDER FOR CONCENTRATE FOR SOLUTION FOR INFUSION 2G/0.5G | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN17438P | EMBLAVEO POWDER FOR CONCENTRATE FOR SOLUTION FOR INFUSION 1.5G/0.5G | INJECTION, POWDER, FOR SOLUTION | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interactions were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a model score, with no clinical trials or publications for ureter tuberculosis. The mechanistic link through BlaC inhibition is indirect and preclinical, and ceftazidime-avibactam is not part of standard tuberculosis treatment.

**To proceed, the following is needed:**
- Download and review the HSA package insert for warnings and contraindications, which is currently a blocking gap
- Obtain detailed mechanism of action data from DrugBank
- Preclinical or clinical evidence of activity against *M. tuberculosis* in the urinary tract
- Dosing, penetration and safety data for this use, and a comparison against standard anti-tuberculosis therapy

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The number of approvals is 1 licence, which is valid and marketed" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report, so this description comes from general pharmacological knowledge" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL2107817 (avibactam sodium): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2107817) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Isoflurane
parent: Low Evidence (L5)
nav_order: 553
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-20
description: "Isoflurane: predicted new indication Prinzmetal angina (evidence level L5). Approved use: Not stated in the Singapore licence records (product names indicate i…"
monitor_inn: "Isoflurane"
predicted_indications: ["Prinzmetal angina", "Tourette syndrome", "manic bipolar affective disorder", "trichotillomania", "dysthymic disorder", "nephrogenic syndrome of inappropriate antidiuresis", "migraine disorder"]
---

# Isoflurane
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Isoflurane: From General Inhalation Anaesthesia to Prinzmetal Angina
{: .text-alpha }

## One-Sentence Summary

Isoflurane is a volatile inhalational anaesthetic, listed in the HSA register data compiled for this report as an inhalation anaesthetic solution.
The TxGNN model predicts it may be effective for **Prinzmetal angina**, but **no clinical trials and no publications** support this prediction. It rests on the model score alone.

<!-- review:begin sg-lic-20261201s-isoflurane-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Isoflurane is a volatile inhalational anaesthetic, registered in Singapore as an inhalation anaesthetic solution." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-isoflurane-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the Singapore licence records (product names indicate inhalation anaesthesia) |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of isoflurane as: Glycine receptor (alpha-1/beta) positive modulator; GABA-A receptor; anion channel positive allosteric modulator; Potassium channel subfamily K member 10 opener; Potassium channel subfamily K member 18 opener ([ChEMBL CHEMBL1256 (isoflurane): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1256), CC BY-SA 3.0; accessed 2026-11-19.) Isoflurane is a volatile anaesthetic used to induce and maintain general anaesthesia. The mechanism of action is quoted above, with its source ([ChEMBL](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1256)).

A plausible but unverified link is the vasodilation of vascular smooth muscle that volatile anaesthetics can cause (possibly through calcium channel modulation). Prinzmetal angina is driven by coronary vasospasm, so relaxation of vascular smooth muscle is conceptually related. However, isoflurane can also cause coronary steal and haemodynamic instability. The link is therefore not a supportable therapeutic rationale at this point.

Other predicted indications were also reviewed. Migraine disorder and migraine with brainstem aura have the most literature, at L4 level. These are preclinical studies, plus case reports of general anaesthesia for refractory status migrainosus. They are flagged as research questions rather than treatment recommendations.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for Prinzmetal angina.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN08670P | AERRANE INHALATION ANAESTHETIC | SOLUTION | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Disease associations from the knowledge graph (not label text)**: The TxGNN knowledge graph lists contraindication links to liver disease, gallbladder disease, hypotensive disorder, malignant hyperthermia of anaesthesia, exercise-induced malignant hyperthermia, and Duchenne, Becker and other muscular dystrophies. These should be confirmed against the package insert.
- **Drug Interactions**: 38 interactions were identified in total. The main ones are:
  - **Major**: Epinephrine
  - **Moderate**: Morphine, Opium
  - Many others have an unclassified severity level, including atropine, hydrocortisone, mannitol, pantoprazole, omeprazole, vancomycin, simvastatin, ondansetron, metoclopramide and dexamethasone.

Please also refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Prinzmetal angina prediction has no trials or publications behind it. Isoflurane can cause hypotension and coronary steal, and the knowledge graph lists hypotensive disorder as a contraindication. There is no basis to advance the prediction.

**To proceed, the following is needed:**
- Singapore package insert warnings and contraindications (HSA)
- Mechanism of action data for isoflurane
- Preclinical or clinical evidence on coronary vasospasm
- Assessment of whether a hospital-only anaesthetic could realistically serve this indication
- Separately, a focused review of the migraine and status migrainosus signal, which is the only area with indirect supporting data

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1256 (isoflurane): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1256) |
| 2026-11-20 | "Its anaesthetic use is established, but the compiled data do not describe a mechanism" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1256 (isoflurane): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1256) |
| 2026-12-01 | "Isoflurane is a volatile inhalational anaesthetic, registered in Singapore as an inhala…" → Isoflurane is a volatile inhalational anaesthetic, listed in the HSA register data comp… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


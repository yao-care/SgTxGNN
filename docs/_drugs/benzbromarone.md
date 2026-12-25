---
layout: default
title: Benzbromarone
parent: Low Evidence (L5)
nav_order: 145
evidence_level: L5
indication_count: 1
monitor_inn: "Benzbromarone"
predicted_indications: ["hypouricemia, renal"]
last_modified_at: 2026-11-20
description: "Benzbromarone: predicted new indication hypouricemia, renal (evidence level L5). In Singapore: 1 HSA registration (1 valid)"
---

# Benzbromarone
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

## Benzbromarone: URAT1 inhibitor (uricosuric) → hypouricemia, renal (hypouricemia, renal)
{: .text-alpha }

## One-Sentence Summary

Benzbromarone is a uricosuric drug that lowers serum urate by blocking the URAT1 transporter in the kidney.
The TxGNN model predicts it may be relevant to **hypouricemia, renal**, but **no clinical trials** and **19 publications** (none of which test benzbromarone as a treatment) are available.
The mechanism points in the opposite direction from a therapeutic effect, so this prediction should be treated with caution.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | hypouricemia, renal |
| TxGNN Prediction Score | 0.9907 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of benzbromarone as: Solute carrier family 22 member 12 inhibitor ([ChEMBL CHEMBL388590 (benzbromarone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL388590), CC BY-SA 3.0; accessed 2026-11-19.) From general pharmacology, benzbromarone is a URAT1 (SLC22A12) inhibitor that increases urinary urate excretion and lowers serum urate.

Renal hypouricemia is mainly caused by loss-of-function variants in URAT1 or GLUT9 (SLC2A9), which already cause excessive urinary urate loss. A drug that further inhibits URAT1 would push the phenotype in the wrong direction rather than correct it. The high score most likely reflects the drug's association with urate transport, not an expected therapeutic benefit.

The publications are descriptive: case reports, genetic studies and reports of exercise-induced acute renal failure. In many of them benzbromarone appears only as a diagnostic probe (for example, in benzbromarone/pyrazinamide suppression tests used to classify the urate transport defect), not as a treatment. Because no cited study tests benzbromarone as a therapy for this disease, the evidence level is L5.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31650389](https://pubmed.ncbi.nlm.nih.gov/31650389/) | 2020 | Review | Clinical Rheumatology | Narrative update on hypouricemia (serum urate < 2 mg/dL) for rheumatologists, covering causes and clinical approach |
| [14694169](https://pubmed.ncbi.nlm.nih.gov/14694169/) | 2004 | Cohort | J Am Soc Nephrol | Clinical and genetic analysis of 32 renal hypouricemia patients; SLC22A12 (URAT1) variants linked to urate clearance |
| [14655203](https://pubmed.ncbi.nlm.nih.gov/14655203/) | 2003 | Case report | Am J Kidney Dis | Two siblings with hereditary renal hypouricemia and exercise-induced acute renal failure |
| [10879667](https://pubmed.ncbi.nlm.nih.gov/10879667/) | 2000 | Case series | Clin Nephrol | Patient with renal hypouricemia, exercise-induced acute renal failure and chronic renal dysfunction |
| [4009341](https://pubmed.ncbi.nlm.nih.gov/4009341/) | 1985 | Case series | J Pediatr | Children with hereditary renal hypouricemia; benzbromarone and pyrazinamide did not change urate clearance ratios |
| [8863890](https://pubmed.ncbi.nlm.nih.gov/8863890/) | 1996 | Case report | Acta Paediatr | Recurrent exercise-induced acute renal failure; benzbromarone/pyrazinamide test used to localise the defect |
| [8893184](https://pubmed.ncbi.nlm.nih.gov/8893184/) | 1996 | Case report | Nephron | Uric acid transport analysed with pyrazinamide and benzbromarone in Fanconi syndrome with renal hypouricemia |
| [3380222](https://pubmed.ncbi.nlm.nih.gov/3380222/) | 1988 | Case report | Nephron | Isolated renal urate transport defect; urate clearance rose further after benzbromarone |
| [9144014](https://pubmed.ncbi.nlm.nih.gov/9144014/) | 1997 | Case report | Internal Medicine | Two cases with nephrolithiasis; benzbromarone suppression test used for classification |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN06371P | NARCARICIN MITE TABLET 50 mg | TABLET | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-benzbromarone-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Benzbromarone contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | APOTHECA MARKETING PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-benzbromarone-1 -->

## Safety Considerations

- **Specific concern for this population:** People with renal hypouricemia are already prone to exercise-induced acute kidney injury and urate nephropathy. A URAT1 inhibitor that increases urinary urate excretion could add to this risk.

Please refer to the package insert for further safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The drug's mechanism (increasing urate excretion) runs opposite to the disease biology (excess urate loss), and no study tests benzbromarone as a treatment. The high TxGNN score is not supported by clinical evidence and the safety signal is a concern.

**To proceed, the following is needed:**
- Package insert warnings and contraindications
- Detailed mechanism-of-action data
- Evidence that benzbromarone gives a therapeutic benefit (rather than harm) in renal hypouricemia, which is not currently suggested by the mechanism

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL388590 (benzbromarone): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL388590) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


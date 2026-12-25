---
layout: default
title: Lonoctocog Alfa
parent: Low Evidence (L5)
nav_order: 611
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-20
monitor_inn: "Lonoctocog alfa"
predicted_indications: ["pseudo-von Willebrand disease", "primary release disorder of platelets", "Glanzmann thrombasthenia", "Scott syndrome"]
description: "Lonoctocog Alfa: predicted new indication Pseudo-von Willebrand disease (evidence level L5). In Singapore: 5 HSA registrations (5 valid)"
---

# Lonoctocog Alfa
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

## Lonoctocog Alfa: Pseudo-von Willebrand disease
{: .text-alpha }

## One-Sentence Summary

Lonoctocog alfa is a recombinant single-chain factor VIII, originally used to treat hemophilia (factor VIII deficiency).
The TxGNN model predicts it may be effective for **pseudo-von Willebrand disease**,
but **no clinical trials and no publications** currently support this direction, so it is a model prediction only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pseudo-von Willebrand disease |
| TxGNN Prediction Score | 0.9985 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 5 of 5) |
| Number of Registrations | 5 (valid: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of lonoctocog alfa as: Coagulation factor VIII exogenous protein ([ChEMBL CHEMBL4594603 (lonoctocog alfa): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4594603), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, lonoctocog alfa is a recombinant single-chain factor VIII (rVIII-SingleChain) that replaces the missing clotting factor in hemophilia. Its efficacy there is the basis for its use, and it may mechanistically touch other bleeding disorders only indirectly.

Pseudo-von Willebrand disease (platelet-type von Willebrand disease) is caused by a gain-of-function defect in platelet GPIbα, which leads to loss of high-molecular-weight VWF multimers. Factor VIII is not the primary deficit, although secondary reductions can occur. The link is therefore weak and indirect. The very high score (0.9985) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other top-ranked predictions show the same pattern. Most are platelet function disorders (primary release disorder of platelets, Glanzmann thrombasthenia, Scott syndrome, collagen receptor defect, constitutional thrombocytopenia). In these the defect lies in the platelet, and factor VIII replacement does not address it.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

The products in the table are single-ingredient products from CSL Behring GmbH (brand AFSTYLA), supplied as lyophilised powder and solvent for injection. The Quick Overview and the table above show the current number and status of HSA registrations. No approved indication text is recorded for them in the data compiled for this report.

<!-- review:begin sg-lic-20261201s-lonoctocog_alfa-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All five licences are valid single-ingredient products from CSL Behring GmbH (brand AFSTYLA), supplied as lyophilised powder and solvent for injection." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-lonoctocog_alfa-1 -->

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN15820P | AFSTYLA POWDER AND SOLVENT FOR SOLUTION FOR INJECTION 3000IU/VIAL | INJECTION, POWDER, LYOPHILIZED, FOR SOLUTION | Valid |
| SIN15821P | AFSTYLA POWDER AND SOLVENT FOR SOLUTION FOR INJECTION 250IU/VIAL | INJECTION, POWDER, LYOPHILIZED, FOR SOLUTION | Valid |
| SIN15822P | AFSTYLA POWDER AND SOLVENT FOR SOLUTION FOR INJECTION 500IU/VIAL | INJECTION, POWDER, LYOPHILIZED, FOR SOLUTION | Valid |
| SIN15823P | AFSTYLA POWDER AND SOLVENT FOR SOLUTION FOR INJECTION 1000IU/VIAL | INJECTION, POWDER, LYOPHILIZED, FOR SOLUTION | Valid |
| SIN15824P | AFSTYLA POWDER AND SOLVENT FOR SOLUTION FOR INJECTION 2000IU/VIAL | INJECTION, POWDER, LYOPHILIZED, FOR SOLUTION | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-lonoctocog_alfa-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Lonoctocog Alfa contain 5 registrations: 5 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION, POWDER, LYOPHILIZED, FOR SOLUTION | 5 |
| Route of administration | INTRAVENOUS | 5 |
| Forensic classification | Prescription Only | 5 |
| Formulation | Single-ingredient product | 5 |
| Registrant | CSL BEHRING PTE. LTD. | 5 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 5 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-lonoctocog_alfa-1 -->

## Safety Considerations

Please refer to the package insert for safety information.

One theoretical concern comes from the mechanistic review. This is a reason for caution in those conditions, not an established finding. No drug-interaction records were found.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on model score alone. No clinical trials or publications were found, and the mechanistic review judges the link to pseudo-von Willebrand disease weak and indirect. The package insert safety data are also missing, so the safety screening stage cannot be completed.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA website
- Mechanism of action data (for example, from DrugBank)
- Any clinical or preclinical evidence of factor VIII replacement benefit in platelet-type VWD
- Review of acquired factor VIII deficiency as a possible alternative candidate, taking inhibitor status into account
- Route compatibility and similarity-to-original-indication assessments, which are still pending

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL4594603 (lonoctocog alfa): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4594603) |
| 2026-12-01 | "All five licences are valid single-ingredient products from CSL Behring GmbH (brand AFS…" → The products in the table are single-ingredient products from CSL Behring GmbH (brand A… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 5 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


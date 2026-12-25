---
layout: default
title: Moroctocog Alfa
parent: Low Evidence (L5)
nav_order: 688
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-20
description: "Moroctocog Alfa: predicted new indication Primary release disorder of platelets (evidence level L5). Approved use: Hemophilia"
monitor_inn: "Moroctocog alfa"
predicted_indications: ["primary release disorder of platelets", "pseudo-von Willebrand disease", "Glanzmann thrombasthenia", "acquired coagulation factor deficiency", "Scott syndrome", "bleeding diathesis due to a collagen receptor defect", "hemorrhagic disorder due to a constitutional thrombocytopenia", "flood factor deficiency"]
---

# Moroctocog Alfa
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

## Moroctocog alfa: From Hemophilia to Primary Release Disorder of Platelets
{: .text-alpha }

## One-Sentence Summary

Moroctocog alfa is a recombinant B-domain-deleted factor VIII, originally used to treat hemophilia (including the symptomatic form in female carriers).
The TxGNN model predicts it may be effective for **primary release disorder of platelets**, but **no clinical trials and no publications** currently support this direction.
The prediction is best read as a model score rather than a mechanistically grounded finding: the score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Hemophilia; symptomatic form of hemophilia in female carriers |
| Predicted New Indication | Primary release disorder of platelets |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 4 of 4) |
| Number of Registrations | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of moroctocog alfa as: Coagulation factor VIII exogenous protein ([ChEMBL CHEMBL2109137 (moroctocog alfa): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2109137), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, moroctocog alfa is a recombinant factor VIII (B-domain-deleted) that replaces deficient FVIII in the intrinsic coagulation pathway. Its efficacy in hemophilia comes from correcting that FVIII deficit.

For the top prediction, the mechanistic fit is weak. Primary platelet release disorders are platelet function defects (impaired granule secretion) with normal FVIII activity, so FVIII replacement does not address the underlying problem. The very high score (0.9997) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The same pattern holds for the other predicted indications:

- **Platelet-intrinsic or platelet-number disorders** (pseudo-von Willebrand disease, Glanzmann thrombasthenia, Scott syndrome, collagen receptor defects, constitutional thrombocytopenia): FVIII is normal or not the limiting factor, and standard care relies on other measures such as platelet transfusion, antifibrinolytics, recombinant FVIIa, or thrombopoietin receptor agonists.
- **Acquired coagulation factor deficiency** (rank 4, score 0.9988): the most mechanistically plausible, since FVIII replacement could in principle correct an acquired FVIII deficit. However, the category is heterogeneous (liver disease, vitamin K deficiency, DIC, acquired hemophilia A with inhibitors), and single-factor replacement would often be ineffective or insufficient. It would need to be narrowed to a specific subtype.
- **Thrombotic-tendency or unclear conditions** (hereditary thrombocytosis with transverse limb defect, familial thrombomodulin anomalies, "flood factor deficiency"): a procoagulant could raise safety concerns, or the disease concept itself needs verification.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13791P | Xyntha Powder and Solvent for Solution for Injection 250iu | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN13792P | Xyntha Powder and Solvent for Solution for Injection 500iu | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN13793P | Xyntha Powder and Solvent for Solution for Injection 2000iu | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN13794P | Xyntha Powder and Solvent for Solution for Injection 1000iu | INJECTION, POWDER, FOR SOLUTION | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-moroctocog_alfa-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Moroctocog Alfa contain 4 registrations: 4 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION, POWDER, FOR SOLUTION | 4 |
| Route of administration | INTRAVENOUS | 4 |
| Forensic classification | Prescription Only | 4 |
| Formulation | Single-ingredient product | 4 |
| Registrant | PFIZER PRIVATE LIMITED | 4 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 4 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-moroctocog_alfa-1 -->

## Safety Considerations

Please refer to the package insert for safety information. No drug interactions were found in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
All ten predicted indications rest on model prediction alone (L5), with no registered trials or publications. The top prediction, primary release disorder of platelets, involves a platelet defect with normal FVIII, so FVIII replacement has no clear mechanistic basis. The high scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**To proceed, the following is needed:**
- Package insert warnings and contraindications for the Singapore-registered products, since safety screening cannot proceed without them
- Approved indication text for the Singapore registrations
- Mechanism of action data to support mechanistic-link analysis
- For acquired coagulation factor deficiency, narrowing to a specific subtype (e.g., a documented acquired FVIII deficit without inhibitors), followed by a targeted literature and trial search
- Verification of the disease concept "flood factor deficiency"
- Route compatibility and similarity-to-original-indication assessments, which are still pending

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL2109137 (moroctocog alfa): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2109137) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 4 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


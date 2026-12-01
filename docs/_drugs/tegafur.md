---
layout: default
title: Tegafur
parent: Low Evidence (L5)
nav_order: 959
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-20
monitor_inn: "Tegafur"
predicted_indications: ["cecum villous adenoma", "cecum neuroendocrine tumor G1", "lipoma of colon", "cecal disease", "colon leiomyoma", "benign neoplasm of cecum", "colonic lymphangioma", "cavernous hemangioma of colon"]
description: "Tegafur: predicted new indication Cecum villous adenoma (evidence level L5). In Singapore: 3 HSA registrations (3 valid)"
---

# Tegafur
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

## Tegafur: Cecum villous adenoma
{: .text-alpha }

## One-Sentence Summary

Tegafur is an oral fluoropyrimidine anticancer drug that is converted in the body to 5-fluorouracil, and it is currently marketed in Singapore.
The TxGNN model predicts it may be useful for **cecum villous adenoma**, but **no clinical trials and no publications** currently support this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Cecum villous adenoma |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 3 of 3) |
| Number of Registrations | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of tegafur as: RNA inhibitor; Thymidylate synthase inhibitor; DNA inhibitor ([ChEMBL CHEMBL20883 (tegafur): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL20883), CC BY-SA 3.0; accessed 2026-11-19.) Tegafur belongs to the fluoropyrimidine class. It is a prodrug of 5-fluorouracil (5-FU), which interferes with DNA synthesis in rapidly dividing cells.

The high TxGNN score most likely reflects how closely this disease sits to cancers of the large bowel in the model's network of drug and disease relationships. It does not reflect direct evidence for tegafur. A villous adenoma is a benign precursor lesion. It is normally managed by endoscopic or surgical removal, so there is no clear role for cytotoxic chemotherapy. The mechanistic rationale is therefore weak, and the prediction should be treated as a hypothesis only.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN03692P | UFT CAPSULE | CAPSULE | Valid |
| SIN13672P | TS-ONE Capsule 20 | CAPSULE | Valid |
| SIN13673P | TS-ONE Capsule 25 | CAPSULE | Valid |

<!-- licenses:end -->

The products in the table are oral capsules. The Quick Overview and the table above show the current number and status of HSA registrations.

<!-- review:begin sg-lic-20261201s-tegafur-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All three licences are currently valid, and all are oral capsules." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-tegafur-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (fluoropyrimidine antimetabolite) |
| Myelosuppression Risk | Medium (neutropenia and thrombocytopenia are recognised with fluoropyrimidines) |
| Emetogenicity Classification | Low to medium |
| Monitoring Items | Complete blood count with differential, liver and renal function, electrolytes |
| Handling Protection | Follow local cytotoxic drug handling requirements. Please refer to the package insert warnings and precautions. |

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on the model score alone. There are no clinical trials or publications for this disease. The lesion is benign and is treated by resection, so the clinical need for chemotherapy is doubtful.

**To proceed, the following is needed:**
- Any clinical or preclinical study that directly addresses this disease
- Mechanism of action data for tegafur
- Package insert warnings and contraindications from the Singapore regulator
- A clinical justification for drug therapy over endoscopic or surgical removal of this lesion

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL20883 (tegafur): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL20883) |
| 2026-12-01 | "All three licences are currently valid, and all are oral capsules." → The products in the table are oral capsules. The Quick Overview and the table above sho… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


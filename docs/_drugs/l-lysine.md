---
layout: default
title: L-Lysine
parent: Low Evidence (L5)
nav_order: 570
drugbank_id: DB00123
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-12
monitor_inn: "L-Lysine"
predicted_indications: ["gastroparesis (disease)", "congenital prothrombin deficiency", "obsolete vitamin D deficiency"]
description: "L-Lysine: predicted new indication Gastroparesis (disease) (evidence level L5). In Singapore: 19 HSA registrations (19 valid)"
---

# L-Lysine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## L-Lysine: Gastroparesis (disease)
{: .text-alpha }

## One-Sentence Summary

L-Lysine is an essential amino acid used as a component of intravenous amino acid and parenteral nutrition products in Singapore.
The TxGNN model predicts it may be effective for **gastroparesis**, but there are **0 clinical trials** and only **1 publication** (a preclinical stem-cell delivery study that does not involve L-lysine as a treatment).
This prediction rests on the model score alone and should be treated as a hypothesis, not as supported evidence.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Gastroparesis (disease) |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 19 of 19) |
| Number of Registrations | 19 (valid: 19) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. L-lysine is an essential amino acid. It is part of parenteral nutrition and amino acid infusion products, and its role in protein supply is well established. Any mechanistic link to gastric motility is unproven.

The only retrieved paper concerns delivery of mesenchymal stem cells from gelatin-alginate hydrogels into the stomach lumen. It does not test L-lysine. The high TxGNN score is a computational prediction only, and no direct link between L-lysine and gastric emptying, interstitial cells of Cajal, or enteric neurons has been identified.

The other nine predicted indications were also reviewed. None has clinical trial support.

- They do not show that lysine treats deficiency. This is the only other candidate at evidence level L4.
- This is a safety signal, not support for repurposing.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [29414870](https://pubmed.ncbi.nlm.nih.gov/29414870/) | 2018 | Preclinical | Bioengineering (Basel) | Mesenchymal stem cells delivered from gelatin-alginate hydrogels to the stomach lumen as a potential gastroparesis treatment. L-lysine is not the therapeutic agent. |

---

## Singapore Market Information

The approved indication text is not available in the licence records for any of these products.

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN07428P | VAMINOLACT INTRAVENOUS SOLUTION | INJECTION | Valid |
| SIN07846P | TROPHAMINE INJECTION 10% | INJECTION | Valid |
| SIN08352P | AMINOPLASMAL-15% INFUSION | INJECTION | Valid |
| SIN11682P | AMINOVEN SOLUTION FOR INFUSION 5% | INJECTION | Valid |
| SIN11829P | AMINOVEN SOLUTION FOR INFUSION 10% | INJECTION | Valid |

Showing 5 of 19 HSA registrations.

<!-- licenses:end -->

Other products include OLICLINOMEL N7-1000 E and N4-550 E emulsions for infusion.

<!-- review:begin sg-lic-20261106-l-lysine-1 -->

> **Review correction (2026-11-24)**: Originally stated: "All seven registrations are valid single-ingredient licences. Two further products are OLICLINOMEL N7-1000 E and N4-550 E emulsions for infusion." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-l-lysine-1 -->

---

## Safety Considerations

- **Disease associations from the knowledge graph (not label text)**: The TxGNN knowledge graph links L-lysine to contraindication-type relationships with the following conditions:
  - Kidney: kidney disease, chronic kidney disease, chronic renal failure syndrome, end-stage renal failure, acute urate nephropathy, nephrolithiasis, nephrocalcinosis
  - Calcium and phosphorus: hypercalcemia disease, humoral hypercalcemia of malignancy, sarcoidosis, phosphorus metabolism disease
  - Cardiac: heart disease, cardiovascular disease, digitalis poisoning, ventricular fibrillation
  - Metabolic: phenylketonuria, disorder of phenylalanine metabolism
- **Renal signal in the literature**: One case report (PMID 31876733) describes a transient proximal tubulopathy after amino acid infusion.

No drug interaction records were found. Please refer to the package insert for label warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score. There are no clinical trials, and the single retrieved paper does not involve L-lysine as a treatment. The knowledge graph also flags kidney and cardiac contraindication associations, which raise caution for a new use.

**To proceed, the following is needed:**
- HSA package insert warnings and contraindications (a blocking gap for safety screening)
- Mechanism of action data for L-lysine (for example from DrugBank)
- Approved indication text for the Singapore licences
- Direct preclinical or clinical evidence that L-lysine affects gastric motility or gastroparesis
- Route compatibility assessment: current products are intravenous or parenteral, and the suitability of this route for gastroparesis has not been evaluated
- Review of the renal and cardiac contraindication associations before any further work

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "All seven registrations are valid single-ingredient licences" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


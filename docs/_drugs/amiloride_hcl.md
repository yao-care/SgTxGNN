---
layout: default
title: Amiloride Hcl
parent: Low Evidence (L5)
nav_order: 82
evidence_level: L5
indication_count: 5
drugbank_id: DB00594
monitor_inn: "Amiloride"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism", "Braddock syndrome", "chronic pulmonary heart disease"]
last_modified_at: 2026-12-22
description: "Amiloride Hcl: predicted new indication Malignant hypertensive renal disease (evidence level L5). In Singapore: 1 HSA registration (1 valid)"
---

# Amiloride Hcl
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Amiloride Hcl: Malignant hypertensive renal disease
{: .text-alpha }

## One-Sentence Summary

Amiloride HCL is a potassium-sparing diuretic agent belonging to the pyrazine class, classically used in the management of hypertension and fluid retention.
Due to critical data gaps across regulatory, mechanistic, and predictive domains, a complete repurposing evaluation cannot be performed at this time.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Malignant hypertensive renal disease |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 — Model prediction absent; no supporting studies retrievable |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | **Hold** |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for amiloride hcl: "Amiloride HCl is a potassium-conserving (antikaliuretic) drug that possesses weak (compared with thiazide diuretics) natriuretic, diuretic, and antihypertensive activity. These effects have been partially additive to the effects of thiazide diuretics in some clinical studies." ([DailyMed: amiloride hydrochloride prescribing information, Kesin Pharma Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5eedadbd-9be9-b920-e063-6394a90afa68), label version 2026-11-11; accessed 2026-12-22.) Based on publicly known pharmacology, Amiloride HCL is a potassium-sparing diuretic that blocks epithelial sodium channels (ENaC) in the distal nephron, thereby preventing sodium reabsorption while sparing potassium. It has historically been used in combination with other diuretics to manage hypertension, congestive heart failure, and liver cirrhosis with ascites.

No predicted repurposing direction has been returned by the TxGNN model in this Evidence Pack. This may be due to the absence of a DrugBank ID mapping, which is required for the TxGNN knowledge graph traversal. Without a valid DrugBank node, the model cannot generate scored candidate indications.

No further mechanistic-to-indication reasoning can be completed until the TxGNN pipeline successfully maps this drug and returns prediction results.

---

## Clinical Trial Evidence

Currently no related clinical trials registered in this Evidence Pack.

---

## Literature Evidence

Currently no related literature available in this Evidence Pack.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN06538P | AA-AMILZIDE TABLET | TABLET | Valid |

<!-- licenses:end -->

Amiloride HCL has **no current product registrations** with the Health Sciences Authority (HSA) of Singapore. No authorisation records are available for this drug.

---

## Safety Considerations

Please refer to the package insert for safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN pipeline was unable to generate repurposing predictions for Amiloride HCL, most likely because no DrugBank ID was resolved for this compound. Without predictions, mechanism data, or Singapore regulatory history, there is no viable repurposing case to evaluate at this stage.

**To proceed, the following is needed:**

- **Resolve DrugBank ID**: Query the DrugBank API using the INN "amiloride" (without the HCl salt suffix) to retrieve `DB00594` or equivalent entry; this is the prerequisite for TxGNN knowledge graph traversal
- **Retrieve MOA data**: Pull mechanism of action details from the DrugBank API to enable mechanistic plausibility assessment
- **Source package insert**: Download the SmPC or equivalent from a regulatory authority (e.g., EMA, FDA, or TFDA) to populate key warnings and contraindications
- **Check off-label research literature**: Even without TxGNN predictions, PubMed and ClinicalTrials.gov can be manually queried for known investigational uses of amiloride (e.g., cystic fibrosis, Liddle syndrome, cancer sodium channel studies)
- **Consider HSA registration pathway**: If a repurposing indication is identified, assess whether a parallel import or new registration is feasible given the current zero-registration status in Singapore

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-22 | "Currently, detailed mechanism of action data is not available in this Evidence Pack" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: amiloride hydrochloride prescribing information, Kesin Pharma Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5eedadbd-9be9-b920-e063-6394a90afa68) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


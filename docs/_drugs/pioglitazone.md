---
layout: default
title: Pioglitazone
parent: Low Evidence (L5)
nav_order: 795
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
monitor_inn: "Pioglitazone"
predicted_indications: ["opsismodysplasia", "classic stiff person syndrome", "focal stiff limb syndrome", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy", "pancreatic agenesis"]
description: "Pioglitazone: predicted new indication Opsismodysplasia (evidence level L5). In Singapore: 3 HSA registrations (3 valid)"
---

# Pioglitazone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Pioglitazone: Opsismodysplasia
{: .text-alpha }

## One-Sentence Summary

Pioglitazone is an oral insulin-sensitising drug originally used to treat type 2 diabetes mellitus.
The TxGNN model predicts it may be effective for **Opsismodysplasia**, a rare skeletal dysplasia,
but there are currently **0 clinical trials** and **0 publications** supporting this specific prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Opsismodysplasia |
| TxGNN Prediction Score | 0.9959 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 3 of 3) |
| Number of Registrations | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for pioglitazone: "ACTOS is a thiazolidinedione that depends on the presence of insulin for its mechanism of action. ACTOS decreases insulin resistance in the periphery and in the liver resulting in increased insulin-dependent glucose disposal and decreased hepatic glucose output. […] Pioglitazone is not an insulin secretagogue." ([DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c), label version 2025-03-28; accessed 2026-11-19.) Based on known information, pioglitazone is a thiazolidinedione that acts on PPAR-gamma, and its efficacy in type 2 diabetes has been established through its insulin-sensitising effects.

Opsismodysplasia is a rare skeletal dysplasia caused by mutations in INPPL1 (SHIP2), a negative regulator of PI3K/insulin signalling. This gives a theoretical link to insulin signalling and PPAR-gamma biology. However, no trials or literature support it, and the mechanism has not been verified. At this stage the prediction cannot be considered supported.

Other top-ranked predictions are also supported only by model scores. They include focal stiff limb syndrome, classic stiff person syndrome, thiamine-responsive dysfunction syndrome, several localised lipodystrophies, pancreatic agenesis and autoimmune oophoritis. The lipodystrophies have a plausible PPAR-gamma adipogenesis rationale. The seven publications linked to pancreatic agenesis all concern thiazolidinediones in type 2 diabetes. They do not provide direct evidence for that disease, which lacks the beta-cell mass that pioglitazone would act on.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN12441P | ACTOS TABLET 15 mg | TABLET | Valid |
| SIN12442P | ACTOS TABLET 30 mg | TABLET | Valid |
| SIN16882P | DECULIN TABLET 30MG | TABLET | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient oral products. The Quick Overview and the table above show the current number and status of HSA registrations.

<!-- review:begin sg-lic-20261201s-pioglitazone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All three registrations are valid single-ingredient oral products." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-pioglitazone-1 -->

## Safety Considerations

- **Disease-related cautions from the knowledge graph** (these are graph-based contraindication links, not package insert text): kidney disease, liver disease, gallbladder disease, congestive heart failure, adrenocortical insufficiency (including Addison disease), pituitary hormone deficiencies (including hypopituitarism and Sheehan syndrome), hypogonadotropic hypogonadism (including Kallmann syndrome), thymus gland disease and infectious disease.
- **Drug Interactions**: 100 interactions were identified; the 20 reviewed here are mostly Moderate, with some Minor. Moderate examples include abiraterone, acetazolamide, hydrochlorothiazide, hydrocortisone, epinephrine, salbutamol, formoterol, phenylephrine, pseudoephedrine, alpelisib and ethanol. Minor examples include nifedipine, ethinylestradiol and lipoic acid.

Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by a model score (L5). There are no clinical trials or publications for opsismodysplasia, and the mechanistic link is theoretical. The package insert safety data has not been obtained.

**To proceed, the following is needed:**
- Mechanism of action data (MOA) from DrugBank
- Package insert warnings and contraindications from the HSA website
- Preclinical or mechanistic studies linking PPAR-gamma agonism and INPPL1/SHIP2 signalling to skeletal development
- Case reports or clinical studies in opsismodysplasia, or a re-evaluation of lower-ranked predictions with more plausible mechanisms (such as the lipodystrophies)
- A safety assessment for use in children and in patients with heart failure, liver or kidney disease

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Actos (pioglitazone) prescribing information, Takeda Pharmaceuticals America, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d2ddc491-88a9-4063-9150-443b4fa4330c) |
| 2026-12-01 | "All three registrations are valid single-ingredient oral products." → The products in the table are single-ingredient oral products. The Quick Overview and t… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


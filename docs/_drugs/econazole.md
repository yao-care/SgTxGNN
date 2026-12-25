---
layout: default
title: Econazole
parent: Low Evidence (L5)
nav_order: 364
evidence_level: L5
indication_count: 2
monitor_inn: "Econazole"
predicted_indications: ["ectothrix infectious disease", "endothrix infectious disease"]
last_modified_at: 2026-11-20
description: "Econazole: predicted new indication Ectothrix infectious disease (evidence level L5). Approved use: Tinea pedis, tinea corporis, tinea infection, cutaneous candidiasis…"
---

# Econazole
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Econazole: From Superficial Fungal Skin Infections (Tinea) to Ectothrix Infectious Disease
{: .text-alpha }

## One-Sentence Summary

Econazole is a topical imidazole antifungal, recorded in the knowledge graph for tinea pedis, tinea corporis, cutaneous candidiasis and pityriasis versicolor.
The TxGNN model predicts it may be effective for **ectothrix infectious disease** (a dermatophyte infection of the hair shaft), but there are currently **0 clinical trials** and **0 publications** supporting this direction, so it is a model prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Tinea pedis, tinea corporis, tinea infection, cutaneous candidiasis, pityriasis versicolor, dermatophytosis of groin and perianal area (relations recorded in the knowledge graph; the Singapore licence records contain no approved indication text) |
| Predicted New Indication | Ectothrix infectious disease |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for econazole: "Ecoza topical foam is an azole antifungal. […] Econazole nitrate, an azole antifungal agent, inhibits fungal cytochrome P-450-mediated 14 alpha-lanosterol demethylase enzyme. This enzyme functions to convert lanosterol to ergosterol. The accumulation of 14 alpha-methyl sterols correlates with the subsequent loss of ergosterol in the fungal cell wall and may be responsible for the fungistatic activity of econazole." ([DailyMed: Ecoza (econazole nitrate) prescribing information, Resilia Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0bb5fa27-32ed-ed13-e063-6394a90a1577), label version 2023-12-04; accessed 2026-11-19.) Based on general pharmacology, econazole is an imidazole antifungal that inhibits fungal lanosterol 14-alpha-demethylase (CYP51). This depletes ergosterol and disrupts fungal membrane integrity.

Ectothrix infection is a dermatophyte infection of the hair (for example, Microsporum and Trichophyton species), where spores form on the outside of the hair shaft. The pathogens are the same broad group of fungi as in the tinea conditions recorded for econazole, so the high score (0.9997) is biologically plausible. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, so this looks more like a near-neighbour extension than a novel repurposing signal.

An important limitation is that fungi in hair shafts are poorly reached by topical creams. Hair and scalp dermatophytosis generally requires systemic antifungal therapy, which limits how useful a topical cream is for this indication. The same applies to the second-ranked prediction, endothrix infectious disease (score 0.9997), where the organisms live inside the hair shaft. Neither prediction has supporting trials or publications in the compiled data.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN06601P | ECONAZINE CREAM | CREAM | Valid |
| SIN10246P | ECOCORT CREAM | CREAM | Valid |

<!-- licenses:end -->

The products in the table are topical creams. The Quick Overview and the table above show the current number and status of HSA registrations. Only the cream form is available locally.

<!-- review:begin sg-lic-20261106-econazole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both licences are valid single-ingredient topical cream products." Removed: it described the products as single-ingredient or combination products in a way that did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). Updated 2026-12-01: fixed licence counts or status removed; the current number and status are in the Quick Overview and the table under Singapore Market Information. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-econazole-1 -->

---

<!-- review:begin sg-lf-20261225-econazole-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Econazole contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | CREAM | 2 |
| Route of administration | TOPICAL | 2 |
| Forensic classification | Prescription Only | 2 |
| Formulation | Combination product | 2 |
| Registrant | YUNG SHIN PHARMACEUTICAL (SINGAPORE) PTE LTD | 1 |
| Registrant | ZUELLIG PHARMA PTE. LTD. | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-econazole-1 -->

## Safety Considerations

- **Drug Interactions**: 41 potential interactions were identified, but none have a graded severity level in the source data. Examples include clotrimazole, fluconazole, metformin, omeprazole, rosiglitazone, glipizide, dexamethasone, clopidogrel, heparin and fluticasone.

Please refer to the package insert for warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score and general mechanistic plausibility (Evidence Level L5). No trials or publications address ectothrix infection directly. The local product is a topical cream, which is poorly suited to infections inside or around the hair shaft, where systemic therapy is the usual approach.

**To proceed, the following is needed:**
- Clinical or in vitro evidence of econazole activity against ectothrix and endothrix dermatophytes
- Assessment of whether topical delivery can reach the hair shaft, or whether a systemic route would be required
- Official mechanism of action data
- Package insert warnings and contraindications from the Singapore regulator
- Approved indication wording for the two local licences

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "single-ingredient" | Corrected (revised 2026-12-01; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ecoza (econazole nitrate) prescribing information, Resilia Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0bb5fa27-32ed-ed13-e063-6394a90a1577) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


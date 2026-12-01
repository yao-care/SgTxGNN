---
layout: default
title: Clioquinol
parent: Low Evidence (L5)
nav_order: 264
evidence_level: L5
indication_count: 2
monitor_inn: "Clioquinol"
predicted_indications: ["ectothrix infectious disease", "endothrix infectious disease"]
last_modified_at: 2026-11-20
description: "Clioquinol: predicted new indication Ectothrix infectious disease (evidence level L5). Approved use: Tinea pedis, tinea corporis, tinea infection…"
---

# Clioquinol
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

## Clioquinol: From Tinea Infections to Ectothrix Infectious Disease
{: .text-alpha }

## One-Sentence Summary

Clioquinol is a topical agent whose recorded uses in the knowledge graph are tinea pedis, tinea corporis, tinea infection and dermatophytosis of the groin and perianal area.
The TxGNN model predicts it may be effective for **ectothrix infectious disease** (a dermatophyte infection of the outside of the hair shaft).
**No clinical trials and no publications** were found for this prediction, so it rests on model output and indirect reasoning only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Tinea pedis, tinea corporis, tinea infection, dermatophytosis of the groin and perianal area (relations recorded in the knowledge graph; the Singapore licence records contain no indication text) |
| Predicted New Indication | Ectothrix infectious disease |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 4 of 4) |
| Number of Registrations | 4 (valid: 4) |
| Number of Approvals | See the Number of Registrations row (current number and status) |
| Recommended Decision | Hold |

<!-- review:begin sg-lic-20261201s-clioquinol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Number of Approvals / 4 licences (all single-ingredient, all valid)" Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-clioquinol-1 -->

A second prediction, endothrix infectious disease (score 0.9919), is covered briefly in the sections below.

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of clioquinol as: Zinc chelating agent; Copper chelating agent; Iron chelating agent ([ChEMBL CHEMBL497 (clioquinol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL497), CC BY-SA 3.0; accessed 2026-11-19.) Clioquinol is generally thought to act by chelating metals such as zinc, copper and iron, which could disrupt fungal metalloenzymes. This is not confirmed here.

Ectothrix infection is a dermatophyte infection in which spores form on the outside of the hair shaft, for example tinea capitis caused by *Microsporum* species. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It is a within-class extension, not a novel repurposing signal. Note that a model score is not the same as an approved indication, and the Singapore licences have no indication text on record.

There are practical limits. Hair-shaft infections usually need systemic therapy (such as griseofulvin or terbinafine) because topical agents penetrate hair follicles poorly. Clioquinol's history of neurotoxicity (subacute myelo-optic neuropathy, SMON, linked to oral use) argues against a systemic route. The same reasoning applies, even more strongly, to the second prediction, endothrix infection, where the fungus grows inside the hair shaft.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN08790P | HYDRODERM-C CREAM 1% | CREAM | Valid |
| SIN08793P | DERMANOL-C CREAM 0.025% | CREAM | Valid |
| SIN08795P | DERMANOL-C CREAM 0.1% | CREAM | Valid |
| SIN08796P | DERMANOL-C CREAM 0.05% | CREAM | Valid |

<!-- licenses:end -->

All four products are topical creams from ICM Pharma Pte. Ltd.

## Safety Considerations

- **Relations recorded in the knowledge graph (not label text)**: The knowledge graph links clioquinol with the following contraindication-type conditions: adrenocortical insufficiency, Addison disease, skin atrophy, telangiectasis, capillary disease, hereditary hemorrhagic telangiectasia, peripheral vascular disease, intermittent vascular claudication and peripheral arterial disease.
- **Neurotoxicity history**: Oral use has been linked to SMON, which argues against any systemic development.

No drug-interaction data were found. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a high model score and its overlap with existing skin dermatophyte relations. No trial or publication studies ectothrix disease directly, so the evidence level is L5. Topical clioquinol is also unlikely to reach organisms in the hair shaft, and a systemic route is not acceptable given the SMON history.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA, and the licensed indication wording
- Confirmed mechanism-of-action data (for example from DrugBank)
- Laboratory or clinical data showing hair-shaft or follicular penetration and activity against *Microsporum* (ectothrix) species
- A comparison with standard systemic therapy to show a role for a topical-only agent

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL497 (clioquinol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL497) |
| 2026-12-01 | "&#124; Number of Approvals &#124; 4 licences (all single-ingredient, all valid) &#124;" → &#124; Number of Approvals &#124; See the Number of Registrations row (current number and status) &#124; | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


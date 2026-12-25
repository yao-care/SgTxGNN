---
layout: default
title: Dimenhydrinate
parent: Low Evidence (L5)
nav_order: 332
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-20
description: "Dimenhydrinate: predicted new indication Allergic urticaria (evidence level L5). Approved use: Motion sickness"
monitor_inn: "Dimenhydrinate"
predicted_indications: ["allergic urticaria", "cold urticaria"]
---

# Dimenhydrinate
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

## Dimenhydrinate: From Motion Sickness and Central Vertigo to Allergic Urticaria
{: .text-alpha }

## One-Sentence Summary

Dimenhydrinate was originally used to treat motion sickness and vertigo of central nervous system origin.
The TxGNN model predicts it may be effective for **allergic urticaria**,
but currently there are **0 clinical trials** and only **1 publication** (a pharmacokinetic study in dogs) linked to this direction, so the support is mostly model prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Motion sickness; vertigo of central nervous system origin (from the knowledge graph, as no approved indication text is recorded in the Singapore licences) |
| Predicted New Indication | Allergic urticaria |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L5 (indirect, pharmacokinetic data only) |
| Singapore Market Status | Marketed (valid licences: 6 of 6) |
| Number of Registrations | 6 (valid: 6) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for dimenhydrinate: "While the precise mode of action of dimenhydrinate is not known, it has a depressant action on hyperstimulated labyrinthine function." ([DailyMed: dimenhydrinate prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bc71539e-1a33-4709-8a24-c2894e8dbc1c), label version 2025-01-15; accessed 2026-11-19.) Based on known information, dimenhydrinate is a salt of diphenhydramine and 8-chlorotheophylline. Diphenhydramine is a first-generation H1 receptor antagonist with anticholinergic and sedating properties. These properties underlie its use in motion sickness and vertigo.

Allergic urticaria is driven largely by histamine release acting on H1 receptors in the skin. Blocking H1 receptors is therefore a mechanistically plausible approach, which explains the high model score.

However, the case for repurposing is limited. The only linked publication is a pilot pharmacokinetic study in dogs, which shows drug exposure and the effect on histamine-induced wheals, but does not show clinical efficacy in people with urticaria. In addition, second-generation antihistamines are the usual first-line choice for urticaria and are less sedating, so dimenhydrinate has little room to add value.

Other predictions from the model (cold urticaria, nasal cavity disease, common cold, pharyngitis, acute laryngopharyngitis, urticaria, recalcitrant atopic dermatitis, angioedema, atopic IgE responsiveness) rest on model scores only, with no trials and no efficacy literature.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30779257](https://pubmed.ncbi.nlm.nih.gov/30779257/) | 2019 | Pharmacokinetic study (pilot, in dogs) | Veterinary Dermatology | Compared diphenhydramine blood levels after oral and intravenous diphenhydramine and oral dimenhydrinate in healthy dogs, and looked at the effect on histamine-induced wheal formation. Supports exposure data, not clinical efficacy in human urticaria. |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN02519P | APO-DIMENHYDRINATE TABLET 50 mg | TABLET | Valid |
| SIN02765P | DIMENHYDRINATE TABLETS 50 mg | TABLET | Valid |
| SIN02790P | SW DIMENHYDRINATE SYRUP 15 mg/5 ml | SYRUP | Valid |
| SIN03403P | NOVOMIN TABLET 50 mg | TABLET | Valid |
| SIN03550P | NOVOMIN SYRUP 15 mg/5 ml | SYRUP | Valid |

Showing 5 of 6 HSA registrations.

<!-- licenses:end -->

The table lists the main ones.

<!-- review:begin sg-lic-20261106-dimenhydrinate-1 -->

> **Review correction (2026-11-24)**: Originally stated: "There are 8 valid single-ingredient registrations in total (tablets, syrups and one injection, Votmine 50 mg/ml). The table lists the first 5." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-dimenhydrinate-1 -->

<!-- review:begin sg-lf-20261225-dimenhydrinate-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Dimenhydrinate contain 6 registrations: 6 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 3 |
| Dosage form | SYRUP | 2 |
| Dosage form | INJECTION | 1 |
| Route of administration | ORAL | 5 |
| Route of administration | INTRAVENOUS&&INTRAMUSCULAR | 1 |
| Forensic classification | Pharmacy Only | 5 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 6 |
| Registrant | APEX PHARMA MARKETING PTE. LTD. | 2 |
| Registrant | PHARMAFORTE SINGAPORE PTE LTD | 1 |
| Registrant | BEACONS PHARMACEUTICALS PTE. LTD. | 1 |
| Registrant | SUNWARD PHARMACEUTICAL PRIVATE LIMITED | 1 |
| Registrant | DUOPHARMA (SINGAPORE) PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 6 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-dimenhydrinate-1 -->

## Safety Considerations

- **Contraindications / cautions (from the knowledge graph, not label text)**: The model's knowledge graph links the drug with caution or contraindication in conditions including angle-closure glaucoma, benign prostatic hyperplasia and bladder neck obstruction, pyloric stenosis, peptic ulcer disease, hyperthyroidism, hypertension and coronary artery disease or myocardial infarction, diabetes and hyperglycaemia, liver disease, gallbladder disease, thrombocytopenia and blood coagulation disease, gout, substance abuse/dependence, and others. These should be checked against the official package insert.
- **Drug Interactions**: 67 interactions were identified. Two are rated Major: **potassium chloride** and **potassium citrate**. Many Moderate interactions involve anticholinergic agents (atropine, hyoscyamine, scopolamine, glycopyrronium, dicyclomine, trospium, propantheline and others), as well as opioids and related agents (morphine, loperamide, opium, eluxadoline), nabilone, metoclopramide and prucalopride.
- **Misuse potential**: One linked paper describes over-the-counter misuse of dimenhydrinate-containing products by adolescents.

Package insert warnings were not available for this report. Please refer to the package insert for full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The mechanism (H1 blockade) is plausible, but the only supporting study is a veterinary pharmacokinetic pilot with no human efficacy data and no registered trials. Well-established, less sedating second-generation antihistamines already serve as first-line therapy in urticaria. The anticholinergic and sedative profile, the many interactions, and the long list of cautioned conditions add further reasons for caution.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- Human clinical evidence (trials or comparative studies) of dimenhydrinate or diphenhydramine in urticaria, compared against second-generation antihistamines
- Assessment of whether any approved indication for urticaria would add value beyond existing options in Singapore

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "There are 8 valid single-ingredient registrations in total (tablets, syrups and one injection, Votmine 50 mg/ml)" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: dimenhydrinate prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=bc71539e-1a33-4709-8a24-c2894e8dbc1c) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 6 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


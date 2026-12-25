---
layout: default
title: Darunavir
parent: Low Evidence (L5)
nav_order: 305
evidence_level: L5
indication_count: 4
monitor_inn: "Darunavir"
predicted_indications: ["feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "obsolete familial combined hyperlipidemia"]
last_modified_at: 2026-11-20
description: "Darunavir: predicted new indication Feline acquired immunodeficiency syndrome (evidence level L5). In Singapore: 7 HSA registrations (7 valid)"
---

# Darunavir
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

## Darunavir: Feline acquired immunodeficiency syndrome
{: .text-alpha }

## One-Sentence Summary

Darunavir is an HIV protease inhibitor, and HIV infection and AIDS are its original uses.
The TxGNN model predicts it may be effective for **feline acquired immunodeficiency syndrome**, a veterinary disease.
There are **no clinical trials** and **no publications** that directly study this disease, so the support is model prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Feline acquired immunodeficiency syndrome |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 7 of 7) |
| Number of Registrations | 7 (valid: 7) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for darunavir: "Darunavir is an HIV-1 antiviral drug. […] Darunavir is an inhibitor of the HIV-1 protease. It selectively inhibits the cleavage of HIV-1 encoded Gag-Pol polyproteins in infected cells, thereby preventing the formation of mature virus particles." ([DailyMed: Prezista (darunavir) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=814301f9-c990-46a5-b481-2879a521a16f), label version 2025-08-29; accessed 2026-11-19.) Darunavir is known as an HIV-1 protease inhibitor, a class of drugs that blocks the enzyme the virus needs to mature into infectious particles.

Feline immunodeficiency virus (FIV) is a lentivirus related to HIV, so a mechanistic rationale is plausible. However, FIV protease differs structurally from HIV-1 protease, and darunavir's activity against it is not established in the data compiled for this report. The high score is a computational prediction only.

This is also a veterinary condition, so its relevance to human drug repurposing is limited. The other predicted indications are weaker still:

- **Simian immunodeficiency virus infection (score 0.9997)**: Four preclinical macaque studies were found, but they test combination antiretroviral regimens or adjunct agents and do not isolate darunavir's own effect. It is an animal research model, not a human treatment indication. These studies do not directly address feline AIDS.
- **Neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter (0.9997)**: No mechanistic link is evident, and the very high score likely reflects TxGNN model (deep learning) artifacts.
- **Obsolete familial combined hyperlipidemia (0.9919)**: HIV protease inhibitors are associated with dyslipidemia, which runs opposite to a therapeutic benefit. The disease term is also obsolete in the ontology.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for feline acquired immunodeficiency syndrome.

For the related simian immunodeficiency virus prediction, the following preclinical macaque studies were found. They are indirect evidence only.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26150024](https://pubmed.ncbi.nlm.nih.gov/26150024/) | 2016 | Preclinical NHP study | AIDS Res Hum Retroviruses | Comparison of two injectable combination ART regimens in SIV-infected rhesus macaques |
| [22737073](https://pubmed.ncbi.nlm.nih.gov/22737073/) | 2012 | Preclinical NHP study | PLoS Pathog | Highly intensified multidrug ART gave long-term viral suppression and restricted the viral reservoir in a simian AIDS model |
| [25033210](https://pubmed.ncbi.nlm.nih.gov/25033210/) | 2014 | Preclinical NHP study | PLoS One | Suppressive ART plus the HDAC inhibitor SAHA in SIV-infected Chinese rhesus macaques |
| [21505294](https://pubmed.ncbi.nlm.nih.gov/21505294/) | 2011 | Preclinical NHP study | AIDS | Auranofin plus ART restricted the viral reservoir in the monkey AIDS model |

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13853P | PREZISTA™ TABLET 75MG | TABLET, FILM COATED | Valid |
| SIN13854P | PREZISTA™ TABLET 150MG | TABLET, FILM COATED | Valid |
| SIN13855P | PREZISTA™ TABLET 400MG | TABLET, FILM COATED | Valid |
| SIN14595P | PREZISTA™ TABLET 800MG | TABLET, FILM COATED | Valid |
| SIN17329P | DARUNAVIR MEVON FILM-COATED TABLETS 800 MG | TABLET, FILM COATED | Valid |

Showing 5 of 7 HSA registrations.

<!-- licenses:end -->

---

<!-- review:begin sg-lf-20261225-darunavir-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Darunavir contain 7 registrations: 7 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 7 |
| Route of administration | ORAL | 7 |
| Forensic classification | Prescription Only | 7 |
| Formulation | Single-ingredient product | 6 |
| Formulation | Combination product | 1 |
| Registrant | JOHNSON & JOHNSON INTERNATIONAL (SINGAPORE) PTE LTD | 5 |
| Registrant | NOVEM PHARMA PRIVATE LIMITED | 2 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 7 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-darunavir-1 -->

## Safety Considerations

- **Relations recorded in the knowledge graph (not label text)**: The knowledge graph links darunavir to the following conditions as contraindication relations: liver failure, liver disease, cirrhosis of liver, gallbladder disease, hyperglycemia, diabetes mellitus, diabetic ketoacidosis, chronic hepatitis B and C virus infection, hypertriglyceridemia, and hemophilia. These should be checked against the package insert.
- **Drug Interactions**: 100 interactions were found in total. Examples include:
  - **Major**: cisapride
  - **Moderate**: corticosteroids (hydrocortisone, dexamethasone, betamethasone, budesonide, triamcinolone), antidiabetic drugs (metformin, pioglitazone, acarbose, alogliptin, saxagliptin, canagliflozin, dapagliflozin, chlorpropamide, acetohexamide, albiglutide), clarithromycin, and aprepitant

Please refer to the package insert for label warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction is a veterinary disease with no trials or publications, so the evidence level is L5. The related simian model studies do not isolate darunavir's effect and do not directly study feline AIDS. The human equivalent, HIV, is already an original use of this drug.

**To proceed, the following is needed:**
- Data on darunavir's activity against FIV protease (in vitro or in vivo)
- Confirmation that a veterinary indication falls within the scope of this human repurposing programme
- Package insert warnings and contraindications from the HSA, and mechanism of action data
- Mapping of the obsolete hyperlipidemia term to its current ontology term, if that prediction is to be pursued

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Prezista (darunavir) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=814301f9-c990-46a5-b481-2879a521a16f) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 7 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


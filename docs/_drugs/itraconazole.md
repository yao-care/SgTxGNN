---
layout: default
title: Itraconazole
parent: Low Evidence (L5)
nav_order: 559
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-20
monitor_inn: "Itraconazole"
predicted_indications: ["pneumocystosis"]
description: "Itraconazole: predicted new indication Pneumocystosis (evidence level L5). In Singapore: 4 HSA registrations (4 valid)"
---

# Itraconazole
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Itraconazole: Pneumocystosis
{: .text-alpha }

## One-Sentence Summary

Itraconazole is a triazole antifungal originally used for fungal infections such as candidiasis, histoplasmosis, aspergillosis, blastomycosis and sporotrichosis.
The TxGNN model predicts it may be effective for **pneumocystosis**, but there are **no registered clinical trials** and the **20 retrieved publications** are mostly general reviews and case reports with no direct evidence of itraconazole activity against Pneumocystis.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Pneumocystosis |
| TxGNN Prediction Score | 0.9934 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 4 of 4) |
| Number of Registrations | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for itraconazole: "In vitro studies have demonstrated that itraconazole inhibits the cytochrome P450-dependent synthesis of ergosterol, which is a vital component of fungal cell membranes." ([DailyMed: Sporanox (itraconazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4d555fa-787c-40fb-bb7d-b0d4f7318fd0), label version 2026-07-13; accessed 2026-11-19.) Itraconazole is a triazole antifungal, a class known to inhibit fungal CYP51 (lanosterol 14-alpha-demethylase), which blocks ergosterol synthesis in the fungal cell membrane. Its efficacy against many fungal infections is well established.

The high TxGNN score for pneumocystosis is probably driven by network proximity to other opportunistic fungal infections. Mechanistically, the prediction is hard to support. *Pneumocystis jirovecii* has no ergosterol in its cell membrane (it uses cholesterol), so azoles that target ergosterol synthesis are not expected to act on it. The retrieved literature covers prophylaxis in transplant, HIV and neutropenic patients and histoplasmosis case reports, and none of it shows itraconazole activity against Pneumocystis.

**Other predictions in the ranking (for context):**

| Predicted Indication | TxGNN Score | Evidence Level | Assessment |
|------|------|------|------|

---

## Clinical Trial Evidence

Currently no related clinical trials are registered for pneumocystosis.

Neither clearly tests itraconazole as the study agent:

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00012467](https://clinicaltrials.gov/study/NCT00012467) | Phase 2 | Completed | 60 | Randomized, placebo-controlled study of interferon-gamma 1b added to standard antifungal therapy in acute cryptococcal meningitis. The agent is not itraconazole. |
| [NCT00000639](https://clinicaltrials.gov/study/NCT00000639) | Not applicable | Completed | 400 | Amphotericin B with or without flucytosine in AIDS patients, followed by a comparison of fluconazole versus itraconazole. Only indirect background for itraconazole. |

---

## Literature Evidence

The most relevant items for pneumocystosis (none shows itraconazole activity against Pneumocystis):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [11737382](https://pubmed.ncbi.nlm.nih.gov/11737382/) | 2001 | Phase III RCT | HIV Medicine | Double-blind, placebo-controlled trial of itraconazole prophylaxis against deep fungal infections in HIV-infected patients. It concerns fungal infections in general, not Pneumocystis specifically. |
| [21418688](https://pubmed.ncbi.nlm.nih.gov/21418688/) | 2010 | Review | BMJ Clinical Evidence | Prophylaxis of opportunistic infections in HIV. |
| [15250025](https://pubmed.ncbi.nlm.nih.gov/15250025/) | 2004 | Review | Clinical Infectious Diseases | Antimicrobial prophylaxis in febrile neutropenia. Trimethoprim-sulfamethoxazole is the agent effective against Pneumocystis. |
| [8397916](https://pubmed.ncbi.nlm.nih.gov/8397916/) | 1993 | Review | Current Clinical Topics in Infectious Diseases | Infection prophylaxis and treatment in bone marrow transplant recipients. |
| [21973267](https://pubmed.ncbi.nlm.nih.gov/21973267/) | 2011 | Review | Clinical Pharmacokinetics | Penetration of antifungal and other anti-infective agents into pulmonary epithelial lining fluid. |
| [2233233](https://pubmed.ncbi.nlm.nih.gov/2233233/) | 1990 | Review | Medicine | Disseminated histoplasmosis in AIDS. |

---

<!-- review:begin sg-lt-20261225-itraconazole-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Itraconazole as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT05384626](https://clinicaltrials.gov/study/NCT05384626) | A Study of Neladalkib (NVL-655) in Patients With Advanced NSCLC and Other Solid Tumors Harboring ALK Rearrangement or Activating ALK Mutation (ALKOVE-… | Phase 1/2 | Recruiting | 840 | National University Hospital · National Cancer Centre Singapore | 2022-06-09 – 2028-01 |
| [NCT00769600](https://clinicaltrials.gov/study/NCT00769600) | Phase II Study of Itraconazole and Pemetrexed in Patients With Previously Treated Non-Squamous NSCLC | Phase 2 | Terminated | 23 | Singapore General Hospital | 2008-11 – 2013-02 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 2 trials found, 2 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-itraconazole-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN08206P | SPORANOX CAPSULE 100 mg | CAPSULE | Valid |
| SIN11355P | CANDITRAL CAPSULE 100 mg | CAPSULE | Valid |
| SIN12459P | UNITRAC CAPSULE 100 mg | CAPSULE | Valid |
| SIN16379P | JAMP ITRACONAZOLE ORAL SOLUTION 10MG/ML | SOLUTION | Valid |

<!-- licenses:end -->

---

<!-- review:begin sg-lf-20261225-itraconazole-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Itraconazole contain 4 registrations: 4 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | CAPSULE | 3 |
| Dosage form | SOLUTION | 1 |
| Route of administration | ORAL | 4 |
| Forensic classification | Prescription Only | 4 |
| Formulation | Single-ingredient product | 4 |
| Registrant | JOHNSON & JOHNSON INTERNATIONAL (SINGAPORE) PTE LTD | 1 |
| Registrant | UNI DRUG HOUSE | 1 |
| Registrant | ZYFAS PHARMA PTE LTD | 1 |
| Registrant | GOLDPLUS UNIVERSAL PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 4 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-itraconazole-1 -->

## Safety Considerations

- **Disease-level cautions in the knowledge graph** (not label text): long QT syndrome, torsades de pointes, congestive heart failure, cardiomyopathy and other heart disease; liver disease and drug-induced liver injury; kidney disease and impaired renal function; chronic obstructive pulmonary disease; peripheral neuropathy; hearing loss; and vision disorders.
- **Drug Interactions** (100 interactions found; examples shown):
  - **Major**: loperamide, triamcinolone, budesonide
  - **Moderate**: famotidine, ranitidine, cimetidine, omeprazole, rabeprazole, hydrocortisone, dexamethasone, betamethasone, alosetron, aprepitant
  - **Minor**: metformin, pioglitazone, chlorpropamide, amphotericin B

Please refer to the package insert for full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The pneumocystosis prediction has model-only support (L5). The mechanism does not fit, because Pneumocystis lacks ergosterol, and no retrieved study shows itraconazole activity against it. The score likely reflects network proximity to other fungal diseases.

**To proceed, the following is needed:**
- Direct in vitro or animal evidence of itraconazole activity against *Pneumocystis jirovecii*, which currently looks unlikely.
- Mechanism of action data, to be added from DrugBank.
- Package insert warnings and contraindications from the HSA, which are needed before safety screening.
- Approved indication text for the Singapore registrations, which is missing from the data.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sporanox (itraconazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4d555fa-787c-40fb-bb7d-b0d4f7318fd0) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 4 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


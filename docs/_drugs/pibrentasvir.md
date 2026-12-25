---
layout: default
title: Pibrentasvir
parent: Low Evidence (L5)
nav_order: 791
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
description: "Pibrentasvir: predicted new indication Hepatitis B virus infection (evidence level L5). Approved use: Chronic hepatitis C virus infection"
monitor_inn: "Pibrentasvir"
predicted_indications: ["hepatitis B virus infection", "HIV infectious disease", "hepatitis E virus infection", "hepatitis A virus infection", "hepatitis, viral, animal", "Omsk hemorrhagic fever", "Kyasanur forest disease", "feline acquired immunodeficiency syndrome", "simian immunodeficiency virus infection", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
---

# Pibrentasvir
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Pibrentasvir: From Chronic Hepatitis C to Hepatitis B Virus Infection
{: .text-alpha }

## One-Sentence Summary

Pibrentasvir is an HCV NS5A inhibitor, originally used to treat chronic hepatitis C virus infection.
The TxGNN model predicts it may be effective for **hepatitis B virus infection**,
but **no clinical trials** and only **20 publications** (almost all about hepatitis C) are available, and none directly supports use against hepatitis B.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Chronic hepatitis C virus infection (the Singapore licence record contains no indication text; this comes from the original indication data) |
| Predicted New Indication | Hepatitis B virus infection |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of pibrentasvir as: Nonstructural protein 5A inhibitor ([ChEMBL CHEMBL3545123 (pibrentasvir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3545123), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, pibrentasvir is an NS5A inhibitor. It is used with glecaprevir (an NS3/4A protease inhibitor) in the fixed-dose combination marketed as Maviret/Mavyret. Its efficacy in hepatitis C is well established.

The mechanistic case for hepatitis B is weak. HBV has no NS5A protein. It is a DNA virus that replicates through reverse transcription and a cccDNA intermediate, which is very different from HCV replication. The high TxGNN score (0.9984) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No direct antiviral mechanism against HBV is supported.

The other top predictions show the same pattern (hepatitis A and E, HIV, tick-borne flaviviruses, and animal viral diseases). Each is either a family-level analogy or network proximity, and none has evidence of pibrentasvir activity.

## Clinical Trial Evidence

Currently no related clinical trials are registered for hepatitis B virus infection.

## Literature Evidence

No hepatitis B-specific studies of pibrentasvir were found. The publications retrieved are mainly hepatitis C papers matched through a broad "viral hepatitis" category. The most relevant are listed below.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [31981264](https://pubmed.ncbi.nlm.nih.gov/31981264/) | 2020 | Cohort (retrospective) | Journal of Viral Hepatitis | Real-world data on glecaprevir/pibrentasvir in 108 Taiwanese HCV patients with CKD stage 4 or 5; HCV only |
| [37286314](https://pubmed.ncbi.nlm.nih.gov/37286314/) | 2023 | Cohort | BMJ Open | Real-life effectiveness and side effects of HCV treatment in prisons in Southern Taiwan |
| [30982721](https://pubmed.ncbi.nlm.nih.gov/30982721/) | 2019 | Review | Lancet Gastroenterol Hepatol | Direct-acting antivirals for HCV in children and adolescents |
| [34092970](https://pubmed.ncbi.nlm.nih.gov/34092970/) | 2021 | Review | World J Gastroenterol | Pediatric viral hepatitis; notes that HBV treatment is far from curative, with no pibrentasvir data for HBV |
| [31114957](https://pubmed.ncbi.nlm.nih.gov/31114957/) | 2019 | Review | Clin Pharmacokinet | Pharmacokinetic and pharmacodynamic considerations for HCV therapies |
| [31041789](https://pubmed.ncbi.nlm.nih.gov/31041789/) | 2019 | Review | Semin Liver Dis | Retreatment of HCV patients after direct-acting antiviral failure |
| [35579223](https://pubmed.ncbi.nlm.nih.gov/35579223/) | 2022 | Review | Eur J Gen Pract | Diagnosis and treatment of chronic hepatitis C for primary care |
| [42127258](https://pubmed.ncbi.nlm.nih.gov/42127258/) | 2026 | Conference report | Top Antivir Med | CROI 2026 overview of viral hepatitis; general, with no pibrentasvir-specific HBV data |

<!-- review:begin sg-lt-20261225-pibrentasvir-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Pibrentasvir as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT03222583](https://clinicaltrials.gov/study/NCT03222583) | A Study to Evaluate the Efficacy and Safety of Glecaprevir/Pibrentasvir (ABT-493/ABT-530) in Treatment-Naive and Treatment-Experienced, Non-Cirrhotic… | Phase 3 | Completed | 546 | National University Hospital ( /ID# 163272 · Singapore General Hospital /ID# 163271 · Changi General Hospital /ID# 163270 | 2017-10-04 – 2019-02-15 |
| [NCT02966795](https://clinicaltrials.gov/study/NCT02966795) | A Study of of Glecaprevir/Pibrentasvir in Adults With Chronic Hepatitis C Virus (HCV) Genotype 5 or 6 Infection | Phase 3 | Completed | 84 | National University Hospital /ID# 156855 · Singapore General Hospital /ID# 157037 | 2017-01-25 – 2018-08-29 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 2 trials found, 2 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-pibrentasvir-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN15603P | MAVIRET FILM-COATED TABLET 100MG/40MG | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

## Cytotoxicity

Not applicable. Pibrentasvir is an antiviral, not an antineoplastic drug.

<!-- review:begin sg-lf-20261225-pibrentasvir-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Pibrentasvir contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Combination product | 1 |
| Registrant | ABBVIE PTE. LTD. | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-pibrentasvir-1 -->

## Safety Considerations

Please refer to the package insert for safety information. No warning or contraindication text was available in the data compiled for this report, and no drug interaction records were found. The package insert from the Health Sciences Authority (HSA) still needs to be obtained and reviewed.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The high TxGNN score for hepatitis B is not backed by any clinical trial, hepatitis B-specific publication, or plausible mechanism. HBV lacks the NS5A target. Pibrentasvir's evidence is limited to its approved use in hepatitis C, so the prediction is best viewed as a TxGNN model (deep learning) artefact.

**To proceed, the following is needed:**
- In vitro antiviral activity data for pibrentasvir against HBV (replication and cccDNA assays), which is the minimum to justify any further work
- Mechanism of action data (MOA) from DrugBank
- HSA package insert warnings and contraindications for safety screening
- Review of HBV reactivation risk when direct-acting antivirals are used in HBV/HCV co-infected patients, which is a safety issue rather than a repurposing signal

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3545123 (pibrentasvir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3545123) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


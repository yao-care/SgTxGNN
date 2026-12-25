---
layout: default
title: Fosfomycin
parent: Low Evidence (L5)
nav_order: 453
evidence_level: L5
indication_count: 8
monitor_inn: "Fosfomycin"
predicted_indications: ["uterine inflammatory disease", "xanthogranulomatous pyelonephritis", "epiglottitis", "urogenital tuberculosis", "laryngitis", "polyclonal hyperviscosity syndrome", "hyperamylasemia", "pyelitis"]
last_modified_at: 2026-11-20
description: "Fosfomycin: predicted new indication Uterine inflammatory disease (evidence level L5). Approved use: Urinary tract infection"
---

# Fosfomycin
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

## Fosfomycin: From Urinary Tract Infection to Uterine Inflammatory Disease
{: .text-alpha }

## One-Sentence Summary

Fosfomycin is an antibiotic. The TxGNN model (deep learning) predicts it may help with **uterine inflammatory disease** (score 0.9998), but the support is thin. There are **2 registered clinical trials**, both general pediatric pharmacokinetic studies, and **1 publication**, which is about cystitis rather than uterine disease. This prediction rests mainly on the model score, which may reflect similarities the model learned between related diseases, not biological evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Urinary tract infection (a relation recorded in the knowledge graph; the local licence record gives no approved indication text) |
| Predicted New Indication | Uterine inflammatory disease |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for fosfomycin: "CONTEPO is an antibacterial drug. […] Fosfomycin is an epoxide antibacterial drug that disrupts bacterial cell wall synthesis by covalently binding and inhibiting phosphoenolpyruvate transferase (MurA), thereby blocking the synthesis of peptidoglycan. Fosfomycin is bactericidal against Enterobacterales." ([DailyMed: Contepo (fosfomycin disodium) prescribing information, Meitheal Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=855574f2-39f8-43bc-a3d2-79dbb578cb94), label version 2025-11-04; accessed 2026-11-19.) Fosfomycin is generally known to inhibit MurA (UDP-N-acetylglucosamine enolpyruvyl transferase). This blocks an early step of bacterial cell wall (peptidoglycan) synthesis and gives broad activity against Gram-negative and Gram-positive urinary pathogens.

Uterine inflammatory conditions such as endometritis or pelvic inflammatory disease are often bacterial. A drug with broad antibacterial activity could therefore plausibly act on them. This is a mechanistic guess only. No cited study tests fosfomycin for endometritis or pelvic inflammatory disease. The only linked paper concerns cystitis, which is a urinary condition and not uterine disease.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01431326](https://clinicaltrials.gov/study/NCT01431326) | N/A | Completed | 3,520 | Pharmacokinetics of understudied drugs given to children as standard of care. Not specific to uterine inflammatory disease, and no efficacy data. |
| [NCT04278404](https://clinicaltrials.gov/study/NCT04278404) | N/A | Recruiting | 5,000 | Multi-drug pharmacokinetic, pharmacodynamic and safety platform study in children and young adults. Not indication-specific, and no efficacy data. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [35653789](https://pubmed.ncbi.nlm.nih.gov/35653789/) | 2022 | Cohort | J Obstet Gynaecol | Compared acute cystitis symptoms and bacteriuria in women with endometriosis who took dienogest or combined oral contraceptives after laparoscopic surgery. It does not evaluate fosfomycin as a treatment for uterine inflammatory disease. |

<!-- review:begin sg-lt-20261225-fosfomycin-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Fosfomycin as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT07004049](https://clinicaltrials.gov/study/NCT07004049) | Optimising TREATment for Severe Gram-Negative Bacterial Infections | Phase 4 | Recruiting | 600 | National University Hospital | 2025-04-21 – 2028-12-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 1 trials found, 1 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-fosfomycin-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN11013P | MONUROL SACHET 3 g/sachet | GRANULE, FOR SUSPENSION | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-fosfomycin-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Fosfomycin contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | GRANULE, FOR SUSPENSION | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | UNITED ITALIAN TRADING CORPORATION (PRIVATE) LIMITED | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-fosfomycin-1 -->

## Safety Considerations

- **Contraindication relations in the knowledge graph** (not label text): kidney disease, pyoureter, *Clostridium difficile* colitis, and perinatal necrotizing enterocolitis.
- **Drug Interactions** (3 found):
  - Balsalazide: Moderate
  - Picosulfuric acid: Moderate
  - Metoclopramide: Minor

Please refer to the package insert for the full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The model score is very high, but no cited study directly examines fosfomycin in uterine inflammatory disease. The two trials are general pediatric pharmacokinetic studies, and the single paper concerns cystitis. The mechanism is plausible, but there is no clinical evidence for this indication, so the evidence level is L5.

**To proceed, the following is needed:**
- Clinical or microbiological studies of fosfomycin in endometritis or pelvic inflammatory disease, covering pathogen coverage and tissue penetration in the genital tract
- Package insert warnings and contraindications from the Singapore Health Sciences Authority (HSA) record, and the approved indication text for the local licence
- Detailed mechanism-of-action data
- A review of whether the available dosage form and route suit the target condition
- Comparison against standard regimens for uterine infections

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data is not included in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Contepo (fosfomycin disodium) prescribing information, Meitheal Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=855574f2-39f8-43bc-a3d2-79dbb578cb94) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Polymyxin B
parent: Medium Evidence (L3-L4)
nav_order: 806
evidence_level: L4
indication_count: 2
last_modified_at: 2026-11-20
monitor_inn: "Polymyxin B"
predicted_indications: ["bronchitis", "laryngotracheitis"]
description: "Polymyxin B: predicted new indication Bronchitis (evidence level L4). In Singapore: 4 HSA registrations (4 valid)"
---

# Polymyxin B
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **2** 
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

## Polymyxin B: Bronchitis
{: .text-alpha }

## One-Sentence Summary

Polymyxin B is a polypeptide antibiotic active against Gram-negative bacteria. In Singapore it is registered only in combination products for ear, eye, skin and vaginal use.
The TxGNN model predicts it may be useful for **bronchitis**, but this prediction rests on **no registered clinical trials** and a small, dated body of literature, much of it experimental or about safety concerns.
The more credible related directions are **respiratory tract infection** (5 clinical trials, one completed Phase 2) and **conjunctivitis** (several randomized comparisons of polymyxin B/trimethoprim), although conjunctivitis is already a marketed use.

<!-- review:begin sg-lic-20261124b-polymyxin_b-1 -->

> **Review correction (2026-11-24)**: Originally stated: "In Singapore it is registered only in single-ingredient licences for ear, eye, skin and vaginal products." Corrected: it described the products as single-ingredient, but all of them are combination products in the HSA register data (the HSA register of therapeutic products as of 2026-11-06). Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261124b-polymyxin_b-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Bronchitis |
| TxGNN Prediction Score | 0.9987 |
| Evidence Level | L4 (bronchitis); L2 for respiratory tract infection and conjunctivitis |
| Singapore Market Status | Marketed (valid licences: 4 of 4) |
| Number of Registrations | 4 (valid: 4) |
| Recommended Decision | Hold (bronchitis) |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for polymyxin b: "Polymyxin B sulfate has a bactericidal action against almost all gram-negative bacilli except the Proteus group. Polymyxins increase the permeability of bacterial cell membrane leading to death of the cell. All gram positive bacteria, fungi, and gram-negative cocci are resistant to polymyxin B. For specific information regarding susceptibility test criteria and associated test methods and quality control standards recognized by FDA for this drug, please see: www.fda.gov/STIC." ([DailyMed: Polymyxin B (polymyxin b sulfate) prescribing information, Xellia Pharmaceuticals USA LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b56f18c0-ef5e-4ed9-a5af-f79f3cd189b6), label version 2026-06-22; accessed 2026-11-19.) From general knowledge, polymyxin B binds lipopolysaccharide on the outer membrane of Gram-negative bacteria and disrupts it, which is bactericidal. It is often a last-line option for multidrug-resistant organisms such as *Pseudomonas aeruginosa*, *Acinetobacter baumannii* and carbapenem-resistant *Klebsiella pneumoniae*.

This makes bacterial infections of the airways a plausible target. One cohort study reported inhaled polymyxin B for salvage treatment of pneumonia and initial treatment of tracheobronchitis caused by multidrug-resistant Gram-negative bacilli, and a comparison study looked at ventilator-associated pneumonia and tracheobronchitis.

There is an important caution. Much of the bronchitis-related literature is not about treatment. It describes polymyxin B as a **bronchial provocation agent** that triggers bronchoconstriction and basophil degranulation in asthma and chronic bronchitis, and as a tool for creating eosinophilic bronchitis in animal models. One 1971 report warns about the danger of inhalation. So the high model score reflects a biological association, but the real-world evidence does not clearly support use for bronchitis in general.

---

## Clinical Trial Evidence

No clinical trials are registered for bronchitis itself.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT07086391](https://clinicaltrials.gov/study/NCT07086391) | N/A | Recruiting | 144 | Jet versus vibrating-mesh nebulization of polymyxin B in mechanically ventilated patients with carbapenem-resistant Gram-negative pneumonia; no results yet |
| [NCT06076603](https://clinicaltrials.gov/study/NCT06076603) | N/A | Unknown | 30 | Lung fluid versus blood levels of IV versus IV plus nebulized polymyxin B in ventilator-associated pneumonia |
| [NCT04839653](https://clinicaltrials.gov/study/NCT04839653) | N/A | Unknown | 60 | Selective digestive decontamination in ICU; polymyxin is part of a prevention strategy, not treatment |
| [NCT05685615](https://clinicaltrials.gov/study/NCT05685615) | Phase 2 | Completed | 39 | IV BV100 plus polymyxin B versus best available therapy in carbapenem-resistant *A. baumannii* ventilator-associated pneumonia; PK-focused |
| [NCT02134106](https://clinicaltrials.gov/study/NCT02134106) | Phase 2/3 | Withdrawn | 0 | Combination antibiotics for extensively drug-resistant Gram-negative infections; no participants enrolled, so no evidence |

---

## Literature Evidence

Publications most relevant to the top prediction (bronchitis), plus the key conjunctivitis randomized trials.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23124906](https://pubmed.ncbi.nlm.nih.gov/23124906/) | 2013 | Review | Infection | Compared polymyxin B with other antimicrobials for ventilator-associated pneumonia and tracheobronchitis caused by *P. aeruginosa* or *A. baumannii* |
| [17350201](https://pubmed.ncbi.nlm.nih.gov/17350201/) | 2007 | Cohort | Diagn Microbiol Infect Dis | 19 patients given inhaled polymyxin B for multidrug-resistant Gram-negative respiratory infections (pneumonia and tracheobronchitis) |
| [4373513](https://pubmed.ncbi.nlm.nih.gov/4373513/) | 1974 | Clinical study | J Kans Med Soc | Pseudomonas tracheobronchitis treated with systemic gentamicin and polymyxin B aerosol |
| [4322737](https://pubmed.ncbi.nlm.nih.gov/4322737/) | 1971 | Case report | Ann Intern Med | Warns of the danger of polymyxin B inhalation |
| [231152](https://pubmed.ncbi.nlm.nih.gov/231152/) | 1979 | Experimental | Lung | Inhaled polymyxin B provokes bronchial reactivity in asthma and chronic obstructive bronchitis |
| [4319158](https://pubmed.ncbi.nlm.nih.gov/4319158/) | 1970 | Experimental | Chest | Experimental endobronchial polymyxin B in chronic bronchitis |
| [11359434](https://pubmed.ncbi.nlm.nih.gov/11359434/) | 2001 | Preclinical (guinea pig) | Clin Exp Allergy | Polymyxin B-induced airway eosinophil accumulation reduced bronchial responsiveness |
| [23092529](https://pubmed.ncbi.nlm.nih.gov/23092529/) | 2013 | RCT | J Pediatr | Single-blinded trial of polymyxin B-trimethoprim versus moxifloxacin in children with acute conjunctivitis |
| [19043945](https://pubmed.ncbi.nlm.nih.gov/19043945/) | 2008 | RCT | J Pediatr Ophthalmol Strabismus | Multicentre comparison of polymyxin B/trimethoprim and moxifloxacin on speed of clinical efficacy in bacterial conjunctivitis |
| [19043943](https://pubmed.ncbi.nlm.nih.gov/19043943/) | 2008 | RCT | J Pediatr Ophthalmol Strabismus | Moxifloxacin versus polymyxin B/trimethoprim in paediatric bacterial conjunctivitis |

---

<!-- review:begin sg-lt-20261225-polymyxin_b-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Polymyxin B as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT07004049](https://clinicaltrials.gov/study/NCT07004049) | Optimising TREATment for Severe Gram-Negative Bacterial Infections | Phase 4 | Recruiting | 600 | National University Hospital | 2025-04-21 – 2028-12-31 |
| [NCT02134106](https://clinicaltrials.gov/study/NCT02134106) | Randomized-controlled Trial (RCT) on Combination Antibiotic for Infections Caused by Gram-negative Bacteria | Phase 2/3 | Withdrawn | 0 | National University Hospital · Singapore General Hospital | 2015-01 – 2015-12 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 2 trials found, 2 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-polymyxin_b-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN04358P | MAXITROL STERILE OPHTHALMIC SUSPENSION | SOLUTION | Valid |
| SIN04413P | POLYBAMYCIN OINT. | OINTMENT | Valid |
| SIN04945P | POLYDEXA EAR DROPS | SOLUTION | Valid |
| SIN07745P | POLYGYNAX VAGINAL CAPSULE | CAPSULE | Valid |

<!-- licenses:end -->

The Quick Overview and the table above show the current number and status of HSA registrations. The registered products are for ear, eye, skin and vaginal use, and none is an inhaled or injectable respiratory product.

<!-- review:begin sg-lic-20261106-polymyxin_b-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All four licences are valid, single-ingredient registrations." Removed: it described the products as single-ingredient or combination products in a way that did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). Updated 2026-12-01: fixed licence counts or status removed; the current number and status are in the Quick Overview and the table under Singapore Market Information. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-polymyxin_b-1 -->

---

<!-- review:begin sg-lf-20261225-polymyxin_b-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Polymyxin B contain 4 registrations: 4 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | SOLUTION | 2 |
| Dosage form | OINTMENT | 1 |
| Dosage form | CAPSULE | 1 |
| Route of administration | OPHTHALMIC | 1 |
| Route of administration | TOPICAL | 1 |
| Route of administration | AURICULAR (OTIC) | 1 |
| Route of administration | VAGINAL | 1 |
| Forensic classification | Prescription Only | 4 |
| Formulation | Combination product | 4 |
| Registrant | NOVARTIS (SINGAPORE) PTE LTD | 1 |
| Registrant | ZYFAS PHARMA PTE LTD | 1 |
| Registrant | PHARMACON PTE LTD | 1 |
| Registrant | INDRUGCO PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 4 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-polymyxin_b-1 -->

## Safety Considerations

- **Inhalation risk**: The literature repeatedly reports bronchoconstriction and histamine release after inhaled polymyxin B, particularly in atopic asthma and chronic obstructive bronchitis. This is directly relevant to a bronchitis indication.
- **Nephrotoxicity**: A multicentre cohort study identifies renal failure as the main adverse effect of polymyxins when given systemically.
- **Hypersensitivity**: A case of anaphylaxis to polymyxin B-trimethoprim eye drops has been reported.
- **Drug Interactions**: 73 interactions were identified. Major-level interactions include:
  - Amikacin
  - Cidofovir
  - Cisatracurium
  - Deferasirox
  - Botulinum toxin type A
  - Iodinated contrast agents (iothalamic acid, diatrizoate)
  - Intravenous immunoglobulin and related immune globulins
  - Live cholera vaccine

  Moderate-level interactions include capreomycin, estrogens (estradiol, ethinylestradiol, mestranol), mesalazine, balsalazide and ibandronate.

Please refer to the package insert for the full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold** (for bronchitis)

**Rationale:**
The bronchitis prediction has a very high model score but no registered trials. The literature is mostly dated, experimental, or about polymyxin B as an airway irritant, and it carries a real inhalation safety signal. Respiratory tract infection (aerosolized or combination therapy in resistant Gram-negative pneumonia) and conjunctivitis are better supported, rated "Research Question". The conjunctivitis use, however, is already marketed as a fixed combination with trimethoprim, so it is not true repurposing.

**To proceed, the following is needed:**
- Package insert warnings and contraindications for the registered products
- Mechanism of action data from DrugBank
- A defined target population, such as bacterial tracheobronchitis from multidrug-resistant Gram-negative organisms rather than bronchitis in general
- Phase 2/3 efficacy and safety data for aerosolized polymyxin B, including bronchospasm monitoring and a plan for patients with asthma or COPD
- An assessment of route compatibility, since no inhaled or injectable product is currently registered in Singapore

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | Removed: "single-ingredient registrations" | Corrected (revised 2026-12-01; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Polymyxin B (polymyxin b sulfate) prescribing information, Xellia Pharmaceuticals USA LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b56f18c0-ef5e-4ed9-a5af-f79f3cd189b6) |
| 2026-11-24 | Corrected: "single-ingredient licences" → combination products | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 4 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


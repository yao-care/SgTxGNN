---
layout: default
title: Maraviroc
parent: Low Evidence (L5)
nav_order: 636
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
description: "Maraviroc: predicted new indication Multiple endocrine neoplasia (evidence level L5). Approved use: Not available in the registration data"
monitor_inn: "Maraviroc"
predicted_indications: ["multiple endocrine neoplasia", "acne (disease)", "primary cutaneous T-cell lymphoma", "pediatric systemic lupus erythematosus", "primary cutaneous T-cell non-Hodgkin lymphoma", "primary cutaneous B-cell lymphoma", "candidiasis", "complement component 4a deficiency", "cytomegalovirus infection", "HER2 positive breast carcinoma"]
---

# Maraviroc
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

## Maraviroc: From an Unspecified Original Indication to Multiple Endocrine Neoplasia
{: .text-alpha }

## One-Sentence Summary

Maraviroc is a CCR5 antagonist; in the HSA register data compiled for this report it appears as an oral film-coated tablet. The approved indication text is not available in the data compiled for this report.
The TxGNN model predicts it may be effective for **multiple endocrine neoplasia** with a very high score, but **no clinical trials and no publications** currently support this prediction, so it remains a purely computational signal.

<!-- review:begin sg-lic-20261201s-maraviroc-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Maraviroc is a CCR5 antagonist marketed in Singapore as an oral film-coated tablet." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-maraviroc-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the registration data |
| Predicted New Indication | Multiple endocrine neoplasia |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for maraviroc: "Maraviroc is an HIV-1 antiviral drug. […] Maraviroc is a member of a therapeutic class called CCR5 co-receptor antagonists. Maraviroc selectively binds to the human chemokine receptor CCR5 present on the cell membrane, preventing the interaction of HIV-1 gp120 and CCR5 necessary for CCR5-tropic HIV-1 to enter cells." ([DailyMed: Selzentry (maraviroc) prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3c52dddd-0457-41cd-99e0-d30d4fd00ec5), label version 2023-11-10; accessed 2026-11-19.) What is known is that maraviroc is a CCR5 antagonist, a drug that blocks a chemokine receptor involved in immune-cell trafficking.

No CCR5-related mechanism linking maraviroc to multiple endocrine neoplasia syndromes (such as MEN1 or RET-driven endocrine tumours) is evident. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The prediction should be treated as a hypothesis only.

**Other predicted indications (for context):** All of the following are also at Hold, except the last, which is classed as a research question:
- Acne, pediatric systemic lupus erythematosus, primary cutaneous B-cell lymphoma and complement component 4a deficiency: model predictions with no trials or literature.
- Primary cutaneous T-cell lymphoma and T-cell non-Hodgkin lymphoma: a plausible but indirect chemokine-trafficking rationale. The only citation is a 2023 review of ACKR1, an atypical chemokine receptor, which does not test maraviroc.
- Candidiasis and cytomegalovirus infection: the cited papers concern HIV populations and do not show a therapeutic effect of maraviroc.
- **HER2-positive breast carcinoma (research question):** this is the most mechanistically coherent link. A 2020 preclinical study reported that autocrine CCL5 mediates trastuzumab resistance via ERK pathway activation, suggesting CCR5 blockade could potentially reverse resistance. The evidence is preclinical and indirect, with no clinical trials.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

For the top-ranked prediction (multiple endocrine neoplasia), currently no related literature is available.

For reference, the most mechanistically relevant item among the other predicted indications:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32404410](https://pubmed.ncbi.nlm.nih.gov/32404410/) | 2020 | Preclinical/Mechanistic | Molecular Cancer Therapeutics | Autocrine CCL5 drives trastuzumab resistance through ERK pathway activation in HER2-positive breast cancer (predicted indication rank 10) |

<!-- review:begin sg-lt-20261225-maraviroc-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Maraviroc as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT01140412](https://clinicaltrials.gov/study/NCT01140412) | Pharmacokinetic Interaction Between Maraviroc And Fosamprenavir/Ritonavir In Healthy Subjects | Phase 1 | Terminated | 14 | Pfizer Investigational Site | 2010-07 – 2010-10 |
| [NCT00821535](https://clinicaltrials.gov/study/NCT00821535) | Investigation Of Safety And Pharmacokinetics Following A Single Oral Dose Of 300 Mg Maraviroc In Healthy Male Japanese Volunteers | Phase 1 | Completed | 12 | Pfizer Investigational Site | 2009-02 – 2009-05 |
| [NCT01056874](https://clinicaltrials.gov/study/NCT01056874) | Effect Of Maraviroc On The Pharmacokinetics Of Digoxin | Phase 1 | Completed | 12 | Pfizer Investigational Site | 2010-03 – 2010-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 3 trials found, 3 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-maraviroc-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13640P | Celsentri Film-Coated Tablet 150mg | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

Manufacturer: Pfizer Manufacturing Deutschland GmbH. Route: oral.

<!-- review:begin sg-lf-20261225-maraviroc-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Maraviroc contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | GLAXOSMITHKLINE PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-maraviroc-1 -->

## Safety Considerations

- **Contraindication signals (knowledge graph, not label text):** The TxGNN knowledge graph links maraviroc to the following conditions, among others:
  - Liver conditions: liver disease, drug-induced liver injury, chronic hepatitis B and hepatitis C virus infection.
  - Kidney conditions: kidney disease, chronic kidney disease, end-stage renal failure.
  - Cardiovascular conditions: coronary artery disease, myocardial infarction, myocardial ischemia, coronary thrombosis.
  - Orthostatic conditions: orthostatic hypotension, postural orthostatic tachycardia syndrome, multiple system atrophy.
  - Other: gallbladder disease, hemoglobinopathy, pyoureter, infectious disease.

  These come from knowledge graph edges and need confirmation against the official label.
- **Drug Interactions:** 93 interactions were identified. Examples:
  - **Major:** clarithromycin.
  - **Moderate:** aprepitant, dexamethasone, cimetidine, cobicistat, miconazole, clotrimazole, rolapitant, eliglustat, naltrexone, deferasirox, promethazine, among others.

  Many of these likely relate to CYP3A-mediated metabolism, though the data do not state the mechanism.

Package insert warnings and contraindications were not available. Please refer to the package insert for the full safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for multiple endocrine neoplasia rests on a very high model score alone (Evidence Level L5). There are no trials or publications, and no plausible mechanistic link. Among the other predicted indications, only HER2-positive breast carcinoma has a coherent but preclinical rationale, and it is best treated as a research question rather than a clinical recommendation.

**To proceed, the following is needed:**
- The Singapore package insert (warnings, contraindications, approved indication), which is currently a blocking gap for safety screening
- Mechanism of action data, to support mechanistic-link analysis
- Any biological evidence connecting CCR5 signalling to multiple endocrine neoplasia, or a decision to move to a better-supported candidate such as HER2-positive breast cancer (with preclinical validation of CCL5-CCR5 blockade)
- Review of the major and moderate drug interactions and the knowledge-graph contraindication signals (liver, kidney, cardiovascular) before any use in a new patient population

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Selzentry (maraviroc) prescribing information, A-S Medication Solutions](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3c52dddd-0457-41cd-99e0-d30d4fd00ec5) |
| 2026-12-01 | "Maraviroc is a CCR5 antagonist marketed in Singapore as an oral film-coated tablet." → Maraviroc is a CCR5 antagonist; in the HSA register data compiled for this report it ap… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Carbetocin
parent: Low Evidence (L5)
nav_order: 206
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-20
description: "Carbetocin: predicted new indication Isotretinoin-like syndrome (evidence level L5). Approved use: Prader-Willi syndrome, Noonan syndrome"
monitor_inn: "Carbetocin"
predicted_indications: ["isotretinoin-like syndrome", "Goodman syndrome"]
---

# Carbetocin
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

## Carbetocin: From Prader-Willi Syndrome to Isotretinoin-like Syndrome
{: .text-alpha }

## One-Sentence Summary

Carbetocin is an oxytocin receptor agonist. It is registered in Singapore as an injectable and is used to prevent postpartum haemorrhage due to uterine atony.
The TxGNN model predicts it may be effective for **isotretinoin-like syndrome**, but **no clinical trials and no relevant publications** currently support this prediction.
This is a model-only prediction (Evidence Level L5).

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Prader-Willi syndrome, Noonan syndrome (knowledge-graph indications; the Singapore licence has no approved indication text recorded) |
| Predicted New Indication | Isotretinoin-like syndrome |
| TxGNN Prediction Score | 0.9915 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of carbetocin as: Oxytocin receptor agonist ([ChEMBL CHEMBL3301668 (carbetocin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3301668), CC BY-SA 3.0; accessed 2026-11-19.) Pharmacology data identifies carbetocin as a peptide agonist of the oxytocin receptor (OXTR). It is used to prevent postpartum haemorrhage due to uterine atony. An intranasal formulation (LV-101) has been in development for hyperphagia in Prader-Willi syndrome.

No plausible link between oxytocin receptor agonism and isotretinoin-like syndrome, a congenital malformation syndrome, could be verified from the available data. The high score (0.9915) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The model ranked this prediction 9,415th overall, so the score should be interpreted cautiously.

Among the other top-ranked predictions, two have a more coherent rationale and are flagged as research questions:
- **Prader-Willi syndrome due to paternal deletion of 15q11q13**: a molecular subtype of an existing indication. The oxytocin system is plausibly involved, since oxytocin-producing neurons in the hypothalamus are reduced in this condition.

The remaining top-10 predictions (Goodman syndrome, brachymorphism-onychodysplasia-dysphalangism syndrome, Mietens syndrome, hydrocephalus-costovertebral dysplasia-Sprengel anomaly syndrome, lethal faciocardiomelic dysplasia, symptomatic Coffin-Lowry syndrome in female carriers, and hypoglossia-hypodactyly syndrome) have no clinical or literature support and no verifiable mechanism.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for isotretinoin-like syndrome.

<!-- review:begin sg-lt-20261225-carbetocin-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Carbetocin as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT00499005](https://clinicaltrials.gov/study/NCT00499005) | Carbetocin Versus Syntometrine for the Third Stage of Labour | Phase 4 | Completed | 720 | National University Hospital | 2006-11 – 2009-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 1 trials found, 1 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-carbetocin-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN15173P | DURATOCIN RTS SOLUTION FOR INJECTION 100 MCG/ML | INJECTION, SOLUTION | Valid |
| SIN17464P | Obitocin Solution for Injection in Prefilled Syringe 100mcg/mL | INJECTION, SOLUTION | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-carbetocin-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Carbetocin contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION, SOLUTION | 2 |
| Route of administration | INTRAVENOUS | 1 |
| Route of administration | INTRAVENOUS&&INTRAMUSCULAR | 1 |
| Forensic classification | Prescription Only | 2 |
| Formulation | Single-ingredient product | 2 |
| Registrant | FERRING PHARMACEUTICALS PRIVATE LIMITED | 1 |
| Registrant | UNITED ITALIAN TRADING CORPORATION (PRIVATE) LIMITED | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-carbetocin-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction query found only a pharmacological target relationship (oxytocin receptor, OXTR), not a drug-drug interaction. No interacting drugs were identified.
- **Cardiac signal (from a case report on a different topic)**: One retrieved case report described chest pain and electrocardiographic signs of myocardial ischaemia right after carbetocin was given during a caesarean delivery, in a patient with an anomalous right coronary artery. It is a single case, but it suggests cardiovascular caution.

Package insert warnings and contraindications were not available. Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for isotretinoin-like syndrome rests only on a TxGNN model (deep learning) score, which may reflect similarities the model learned between related diseases, not biological evidence. There are no trials, no relevant publications, and no verifiable mechanism linking oxytocin receptor agonism to this condition. The three publications retrieved for the sixth-ranked prediction are keyword-matched noise (a bioinformatics study, an obstetric case report, a veterinary study). They do not support any new indication.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA website, which block safety screening
- Mechanism of action data for carbetocin (for example, from DrugBank)
- A literature review specific to isotretinoin-like syndrome and the oxytocin pathway
- Route compatibility assessment, since the Singapore product is injectable and any new use may need a different route
- Consideration of the Prader-Willi 15q11q13 deletion subtype and 15q deletions as research questions, using evidence from the parent Prader-Willi indication and external sources

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3301668 (carbetocin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3301668) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


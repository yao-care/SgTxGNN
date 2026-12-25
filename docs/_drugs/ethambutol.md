---
layout: default
title: Ethambutol
parent: Low Evidence (L5)
nav_order: 406
drugbank_id: DB00330
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-12
description: "Ethambutol: predicted new indication Epiglottitis (evidence level L5). Approved use: Pulmonary tuberculosis"
monitor_inn: "Ethambutol"
predicted_indications: ["epiglottitis", "laryngitis", "meningococcal infection", "peritonitis", "infectious otitis media"]
---

# Ethambutol
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Ethambutol: From Pulmonary Tuberculosis to Epiglottitis
{: .text-alpha }

## One-Sentence Summary

Ethambutol is an anti-tuberculosis drug originally used to treat pulmonary tuberculosis.
The TxGNN model predicts it may be effective for **epiglottitis**, but there are currently **0 clinical trials** and only **1 publication** (a case series on laryngeal tuberculosis), so the supporting evidence is very weak.

<!-- review:begin sg-lic-20261106-ethambutol-1 -->

> **Review correction (2026-11-24)**: Originally stated: "*Note: The registered Singapore product labels in the data compiled for this report have no approved-indication text. The original indication is therefore given as pulmonary tuberculosis.*" Removed: it conflicted with the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-ethambutol-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Pulmonary tuberculosis |
| Predicted New Indication | Epiglottitis |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| Singapore Market Status | Not in the current HSA register of therapeutic products (data.gov.sg listing) – registrations no longer listed are not included in this data |
| Number of Registrations | 0 (valid: 0) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of ethambutol as: Arabinosyltransferase A inhibitor ([ChEMBL CHEMBL3140361 (ethambutol hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3140361), CC BY-SA 3.0; accessed 2026-12-01.) Ethambutol is a well-established anti-mycobacterial agent. Its efficacy in pulmonary tuberculosis is proven, and it is generally understood to act on mycobacterial cell wall synthesis (arabinosyl transferase inhibition).

The only retrieved paper describes laryngeal tuberculosis. In that series, the epiglottis was one of the affected sites, and patients were treated with multi-drug anti-TB regimens that included ethambutol. This is the existing anti-TB indication applied to a specific anatomical site, not a genuine repurposing signal. Epiglottitis is typically bacterial (for example, *Haemophilus influenzae*), and ethambutol has no known activity against these organisms. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other top-ranked predictions show the same pattern. Laryngitis, peritonitis, endocarditis and middle ear disease are supported only by reports of tuberculous or other mycobacterial involvement. Meningococcal infection, infectious otitis media, endocardial fibroelastosis, middle ear cholesterol granuloma and otosalpingitis are prediction-only, with no literature.

## Clinical Trial Evidence

Currently no related clinical trials registered.

<!-- review:begin sg-lic-20261106-ethambutol-2 -->

> **Review correction (2026-11-24)**: Originally stated: "Both products are single-ingredient, currently valid, oral tablets made by Sunward Pharmaceutical Private Limited." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-ethambutol-2 -->

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2806495](https://pubmed.ncbi.nlm.nih.gov/2806495/) | 1989 | Case series | European Respiratory Journal | 41 cases of laryngeal tuberculosis. All had current or earlier pulmonary TB. The epiglottis was the second most frequently affected site after the true vocal cords. Patients were usually treated with isoniazid, rifampicin and ethambutol. |

<!-- review:begin sg-lt-20261225-ethambutol-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Ethambutol as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT03474198](https://clinicaltrials.gov/study/NCT03474198) | Two-month Regimens Using Novel Combinations to Augment Treatment Effectiveness for Drug-sensitive Tuberculosis | Phase 2/3 | Completed | 675 | National University Hospital | 2018-03-21 – 2022-01-20 |
| [NCT04310930](https://clinicaltrials.gov/study/NCT04310930) | Finding the Optimal Regimen for Mycobacterium Abscessus Treatment | Phase 2/3 | Recruiting | 300 | Tan Tock Seng Hospital Pte Ltd | 2020-03-02 – 2030-06-30 |
| [NCT04504851](https://clinicaltrials.gov/study/NCT04504851) | Rosuvastatin Evaluation as a Tuberculosis Treatment Adjunct | Phase 2 | Unknown | 154 | National University Hospital, Singapore | 2020-08-12 – 2021-03-31 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 3 trials found, 3 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-ethambutol-1 -->

## Singapore Market Information

<!-- licenses:begin -->

No registration was found in the HSA listing of registered therapeutic products used for this report.

<!-- licenses:end -->

## Safety Considerations

- **Disease associations from the knowledge graph** (not label text): the drug is linked to kidney disease, pyoureter, gout, diabetic retinopathy, diabetic cataract and optic neuritis. These should be checked against the package insert, since ethambutol is known to affect the optic nerve.
- **Drug Interactions**: 100 interactions were recorded. Moderate-level ones include metronidazole, picosulfuric acid, naltrexone, rosuvastatin, simvastatin, tinidazole and aluminium hydroxide. Other interactions are of unknown severity, including proton pump inhibitors (omeprazole, pantoprazole, lansoprazole), corticosteroids (prednisone, prednisolone, hydrocortisone), morphine, vancomycin, sulfasalazine, ranitidine, clotrimazole, nystatin and potassium chloride.

Please refer to the package insert for the full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Epiglottitis has no registered trials and only one case series, which concerns tuberculous laryngeal disease where ethambutol is part of standard anti-TB therapy. The mechanism does not plausibly extend to typical bacterial epiglottitis. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. This is not a repurposing opportunity.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA, which are currently missing and block safety screening
- Confirmed mechanism of action data
- Evidence that ethambutol has activity in a non-tuberculous form of epiglottitis, or a narrower focus on tuberculous laryngeal and epiglottic disease, which falls under the existing anti-TB indication
- A review of the other predicted indications for any with genuine non-TB evidence

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "*Note: The registered Singapore product labels in the data compiled for this report have no approved-indication text. The original indicatio" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-24 | Removed: "Both products are single-ingredient, currently valid, oral tablets made by Sunward Pharmaceutical Private Limited" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-01 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3140361 (ethambutol hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3140361) |
| 2026-12-25 | Registered trials in Singapore: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


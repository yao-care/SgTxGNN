---
layout: default
title: Regorafenib
parent: High Evidence (L1-L2)
nav_order: 858
evidence_level: L2
indication_count: 8
last_modified_at: 2026-11-20
monitor_inn: "Regorafenib"
predicted_indications: ["liposarcoma", "ovarian myxoid liposarcoma", "clear cell renal carcinoma", "renal cell carcinoma associated with neuroblastoma", "unclassified renal cell carcinoma", "renal cell carcinoma associated with Xp11.2 translocations/TFE3 gene fusions", "childhood kidney cell carcinoma", "vulva sarcoma"]
description: "Regorafenib: predicted new indication Liposarcoma (evidence level L2). In Singapore: 1 HSA registration (1 valid)"
---

# Regorafenib
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **8** 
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

## Regorafenib: Liposarcoma
{: .text-alpha }

## One-Sentence Summary

Regorafenib is an oral multi-kinase inhibitor originally used for metastatic colorectal cancer, hepatocellular carcinoma and gastrointestinal stromal tumour (GIST).
The TxGNN model predicts it may be effective for **liposarcoma**, but only **1 clinical trial** and several publications address this directly, and the randomised data are largely **negative for liposarcoma**.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Liposarcoma |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L2 (the data compiled for this report label it L1, but no Phase 3 RCT exists; by the strict definitions it is L2) |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Proceed with Guardrails (see the caveats in the conclusion) |

## Why is This Prediction Reasonable?

Regorafenib is a multi-kinase inhibitor that targets angiogenic kinases (VEGFR1-3, TIE2), stromal kinases (PDGFR, FGFR) and oncogenic kinases (KIT, RET, RAF). This description comes from the published literature. According to the Mechanism of Action section of the US FDA-approved prescribing information for regorafenib: "Regorafenib is a small molecule inhibitor of multiple membrane-bound and intracellular kinases involved in normal cellular functions and in pathologic processes such as oncogenesis, tumor angiogenesis, metastasis and tumor immunity. In in vitro biochemical or cellular assays, regorafenib or its major human active metabolites M-2 and M-5 inhibited the activity of RET, VEGFR1, VEGFR2, VEGFR3, KIT, PDGFR-alpha, PDGFR-beta, FGFR1, FGFR2, TIE2, DDR2, TrkA, Eph2A, RAF-1, BRAF, BRAF V600E, SAPK2, PTK5, Abl and CSF1R at concentrations of regorafenib that have been achieved clinically." ([DailyMed: Stivarga (regorafenib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=824f19c9-0546-4a8a-8d8f-c4055c04f7c7), label version 2026-02-09; accessed 2026-11-19.)

Its original indications are solid tumours that depend on angiogenesis and kinase signalling. Soft tissue sarcomas, including liposarcoma, share some of this biology, which is the basis for the model's prediction. Related multi-kinase inhibitors (sorafenib, sunitinib, pazopanib) have shown activity in some soft tissue sarcomas.

However, the efficacy signal in liposarcoma appears **weaker** than in other sarcoma subtypes. The REGOSARC trial showed benefit in non-adipocytic sarcomas but not in liposarcoma. The liposarcoma cohort of SARC024 likewise did not support routine use. The prediction is therefore mechanistically plausible but not clinically confirmed.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02048371](https://clinicaltrials.gov/study/NCT02048371) | Phase 2 | Completed | 131 | SARC024: blanket protocol of oral regorafenib in selected sarcoma subtypes, with liposarcoma as a defined cohort |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32701199](https://pubmed.ncbi.nlm.nih.gov/32701199/) | 2020 | RCT | The Oncologist | SARC024 liposarcoma cohort (randomised, placebo-controlled Phase 2): results do not support routine use of regorafenib in this population |
| [27751846](https://pubmed.ncbi.nlm.nih.gov/27751846/) | 2016 | RCT | Lancet Oncology | REGOSARC randomised placebo-controlled Phase 2 trial in anthracycline-pretreated advanced soft tissue sarcoma |
| [29902612](https://pubmed.ncbi.nlm.nih.gov/29902612/) | 2018 | RCT | European Journal of Cancer | Updated REGOSARC analysis including cross-over: efficacy in non-adipocytic sarcoma, but not in liposarcoma |
| [28295221](https://pubmed.ncbi.nlm.nih.gov/28295221/) | 2017 | Secondary analysis of RCT | Cancer | Quality-adjusted time without symptoms or toxicity analysis of REGOSARC |
| [29931504](https://pubmed.ncbi.nlm.nih.gov/29931504/) | 2018 | Review | Targeted Oncology | Growing role of regorafenib across sarcoma subtypes |
| [40975452](https://pubmed.ncbi.nlm.nih.gov/40975452/) | 2025 | Review | Critical Reviews in Oncology/Hematology | Maintenance therapy after first-line treatment for advanced soft tissue sarcoma |
| [25884155](https://pubmed.ncbi.nlm.nih.gov/25884155/) | 2015 | Study protocol | BMC Cancer | REGOSARC trial protocol |
| [33290314](https://pubmed.ncbi.nlm.nih.gov/33290314/) | 2021 | Retrospective study (different drug) | Anti-Cancer Drugs | Anlotinib in liposarcoma; indirect evidence only |

<!-- review:begin sg-lt-20261225-regorafenib-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Regorafenib as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT05425940](https://clinicaltrials.gov/study/NCT05425940) | Study of XL092 + Atezolizumab vs Regorafenib in Participants With Metastatic Colorectal Cancer | Phase 3 | Active Not Recruiting | 901 | Exelixis Clinical Site #132 · Exelixis Clinical Site #100 · Exelixis Clinical Site #39 and 2 more | 2022-09-07 – 2027-01-31 |
| [NCT05328908](https://clinicaltrials.gov/study/NCT05328908) | A Study of Nivolumab-relatlimab Fixed-dose Combination Versus Regorafenib or TAS-102 in Participants With Later-lines of Metastatic Colorectal Cancer | Phase 3 | Terminated | 769 | Local Institution - 0109 · Local Institution - 0087 | 2022-04-28 – 2025-07-14 |
| [NCT01774344](https://clinicaltrials.gov/study/NCT01774344) | Study of Regorafenib After Sorafenib in Patients With Hepatocellular Carcinoma | Phase 3 | Completed | 573 | Singapore | 2013-05-14 – 2019-07-05 |
| [NCT03465722](https://clinicaltrials.gov/study/NCT03465722) | (VOYAGER) Study of Avapritinib vs Regorafenib in Patients With Locally Advanced Unresectable or Metastatic GIST | Phase 3 | Completed | 476 | National Cancer Centre Singapore | 2018-03-26 – 2021-09-15 |
| [NCT01271712](https://clinicaltrials.gov/study/NCT01271712) | Study of Regorafenib as a 3rd-line or Beyond Treatment for Gastrointestinal Stromal Tumors (GIST) | Phase 3 | Completed | 199 | Singapore | 2011-01-04 – 2019-04-15 |
| [NCT01189903](https://clinicaltrials.gov/study/NCT01189903) | Clinical Evaluation - A Phase IIA Proof of Concept Study of Regorafenib (Bayer 73-4506) in Biopsy-amenable Asian Colorectal Cancer Patients | Phase 2/3 | Unknown | – | National University Hospital | 2011-01 |
| [NCT02365441](https://clinicaltrials.gov/study/NCT02365441) | A Randomised Trial of Imatinib Alternating With Regorafenib Compared to Imatinib Alone for the First Line Treatment of Advanced Gastrointestinal Strom… | Phase 2 | Unknown | 78 | National Cancer Centre Singapore | 2015-06-30 – 2023-12-31 |
| [NCT02736305](https://clinicaltrials.gov/study/NCT02736305) | Use of Regorafenib in Recurrent Epithelial Ovarian Cancer | Phase 2 | Completed | 21 | National Cancer Centre Singapore | 2016-02-03 – 2019-11-18 |
| [NCT01096030](https://clinicaltrials.gov/study/NCT01096030) | Phase I Study of BAY73-4506 in Chinese Patients With Advanced, Refractory Solid Tumors | Phase 1 | Completed | 33 | Singapore | 2010-07 – 2012-11 |
| [NCT03081494](https://clinicaltrials.gov/study/NCT03081494) | Phase Ib Study of PDR001 in Combination With Regorafenib in Adult Patients With Previously Treated Metastatic Colorectal Cancer | Phase 1 | Completed | 10 | Novartis Investigative Site | 2017-06-09 – 2019-05-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 10 trials found, 10 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-regorafenib-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN14360P | Stivarga Tablet 40mg | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (multi-kinase inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Literature on the drug class highlights hepatic toxicity, hand-foot skin reaction, hypertension and proteinuria; monitor liver function, blood pressure, urine protein and skin. Please also refer to the package insert. |
| Handling Protection | Please refer to the package insert warnings and precautions |

<!-- review:begin sg-lf-20261225-regorafenib-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Regorafenib contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | BAYER (SOUTH EAST ASIA) PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-regorafenib-1 -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified; the top 20 were reviewed. Major interactions include:
  - Acetylsalicylic acid
  - Deferasirox
  - Ibritumomab tiuxetan
  - Tositumomab (including I-131)
  - Abciximab
  - Alteplase
  - Antithrombin III human
  - Apixaban

  Moderate interactions include dexamethasone, clarithromycin, naltrexone, rosuvastatin, cobicistat, fenfluramine, dexfenfluramine and sibutramine. Several of the major interactions involve anticoagulants, antiplatelets or thrombolytics, so bleeding risk should be reviewed in any co-prescription.

Package insert warnings and contraindications were not available. Please refer to the package insert for the full safety information.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Regorafenib has randomised Phase 2 data in sarcoma. However, the liposarcoma-specific results (SARC024 and REGOSARC) did not show benefit and do not support routine use. The recommendation therefore applies only to a cautious, research-oriented approach. Given the negative randomised signal, a **Hold** for routine clinical use would also be defensible.

<!-- review:begin sg-lic-20261201s-regorafenib-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Regorafenib is marketed in Singapore and has randomised Phase 2 data in sarcoma." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-regorafenib-1 -->

**To proceed, the following is needed:**
- Review of the Singapore package insert, including warnings, contraindications and approved indications, since the available record has none
- Detailed mechanism-of-action data
- Subtype-specific analysis (well-differentiated, dedifferentiated, myxoid and other liposarcoma) to identify any responsive subgroup
- Evaluation of combination approaches, as the SARC024 authors suggest
- A bleeding and hepatic safety monitoring plan, with a review of the major anticoagulant and antiplatelet interactions

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism-of-action data were not available from the drug database, so this description comes from the published literature" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Stivarga (regorafenib) prescribing information, Bayer HealthCare Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=824f19c9-0546-4a8a-8d8f-c4055c04f7c7) |
| 2026-12-01 | "Regorafenib is marketed in Singapore and has randomised Phase 2 data in sarcoma." → Regorafenib has randomised Phase 2 data in sarcoma. | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


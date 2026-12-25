---
layout: default
title: Enfortumab Vedotin
parent: Low Evidence (L5)
nav_order: 376
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
description: "Enfortumab Vedotin: predicted new indication Leprosy (evidence level L5). Approved use: Not stated in the Singapore licence records (the approved indication…"
monitor_inn: "Enfortumab vedotin"
predicted_indications: ["leprosy", "multiple endocrine neoplasia", "cytomegalovirus infection", "candidiasis", "cerebral infarction", "HIV infectious disease", "homozygous familial hypercholesterolemia", "infectious bovine rhinotracheitis", "malignant catarrh"]
---

# Enfortumab Vedotin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Enfortumab vedotin: From Urothelial Cancer to Leprosy (Top TxGNN Prediction)
{: .text-alpha }

## One-Sentence Summary

Enfortumab vedotin is a Nectin-4-directed antibody-drug conjugate (ADC) carrying an MMAE cytotoxic payload, marketed in Singapore as Padcev. The TxGNN model's top-ranked prediction is **leprosy**, but **no clinical trials and no publications** support this prediction. Among the ten predictions, only **HER2-positive breast carcinoma** has any supporting evidence (1 Phase 2 trial, 5 indirect publications), and that evidence is still indirect.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the Singapore licence records (the approved indication text is blank) |
| Predicted New Indication | Leprosy (rank 1); the only prediction with a trial is HER2-positive breast carcinoma (rank 10) |
| TxGNN Prediction Score | 0.9953 (leprosy) |
| Evidence Level | L5 (leprosy); L4 (HER2-positive breast carcinoma) |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Enfortumab vedotin is an antibody-drug conjugate. The antibody binds Nectin-4, a cell-surface protein, and delivers the cytotoxic payload MMAE into the cell. The description above is based on the drug class. According to the Mechanism of Action section of the US FDA-approved prescribing information for enfortumab vedotin: "Enfortumab vedotin-ejfv is an ADC. The antibody is a human IgG1 kappa directed against Nectin-4, an adhesion protein located on the surface of cells. The small molecule, MMAE, is a microtubule-disrupting agent, attached to the antibody via a protease-cleavable linker." ([DailyMed: Padcev Ejfv (enfortumab vedotin) prescribing information, SEAGEN INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b5631d3e-4604-4363-8f20-11dfc5a4a8ed), label version 2026-08-04; accessed 2026-11-19.)

**Leprosy.** No mechanistic link has been established. The high score is a computational output only, and nothing in the data connects a Nectin-4-targeted cytotoxic ADC to a bacterial infection such as leprosy.

**Other top-ranked predictions.** The following have no plausible rationale and no supporting evidence:
- Multiple endocrine neoplasia
- Cerebral infarction
- HIV infectious disease
- Homozygous familial hypercholesterolemia
- Two veterinary diseases, infectious bovine rhinotracheitis and malignant catarrh. These share an identical score and are probably TxGNN model (deep learning) artefacts.

The two infection-related predictions that have publications, cytomegalovirus infection and candidiasis, are linked only to adverse-event reports. One is a case of severe oesophagitis after enfortumab vedotin plus pembrolizumab. The other is a pharmacovigilance (FAERS) analysis of ADC safety signals. These are safety observations, not evidence of therapeutic benefit.

**HER2-positive breast carcinoma** is the only biologically plausible prediction. Nectin-4 is expressed in a subset of breast cancers, notably triple-negative and some HER2-positive tumours. However, the available literature is mostly about bladder cancer or general ADC reviews. One paper on resistance to HER2-targeting ADCs is only indirectly relevant.

---

## Clinical Trial Evidence

Leprosy has no registered trials. The only trial linked to any prediction is listed below for HER2-positive breast carcinoma.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT04225117](https://clinicaltrials.gov/study/NCT04225117) | Phase 2 | Active, not recruiting | 329 | EV-202: open-label, multicohort study of enfortumab vedotin in locally advanced or metastatic solid tumours. The primary endpoint is objective response rate. No results were available, and breast-specific cohort data cannot be confirmed. |

---

## Literature Evidence

Leprosy has no related literature. The publications below are those linked to HER2-positive breast carcinoma, plus the two adverse-event reports linked to infection predictions.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40614854](https://pubmed.ncbi.nlm.nih.gov/40614854/) | 2025 | Preclinical study | Cancer Letters | Polyploid giant cancer cells mediate resistance to HER2-targeting ADCs (indirect relevance) |
| [32315240](https://pubmed.ncbi.nlm.nih.gov/32315240/) | 2020 | Review | ASCO Educational Book | Novel targets and payloads for ADCs in cancer therapy |
| [42480966](https://pubmed.ncbi.nlm.nih.gov/42480966/) | 2026 | Review | Cancer Letters | ADCs against multidrug-resistant cancers: patient selection, payloads, linkers |
| [41654096](https://pubmed.ncbi.nlm.nih.gov/41654096/) | 2026 | Review | Crit Rev Oncol Hematol | Real-world evidence synthesis for 10 recently approved oncology drugs |
| [41384708](https://pubmed.ncbi.nlm.nih.gov/41384708/) | 2026 | Review | Histopathology | Molecular pathology of bladder cancer |
| [42647281](https://pubmed.ncbi.nlm.nih.gov/42647281/) | 2026 | Case report | Reports (MDPI) | Severe ulcerative oesophagitis after enfortumab vedotin plus pembrolizumab (adverse event; linked to the CMV prediction) |
| [41341429](https://pubmed.ncbi.nlm.nih.gov/41341429/) | 2025 | Pharmacovigilance study | Clinical Epidemiology | FAERS risk signals of ADCs in bladder cancer (linked to the candidiasis prediction) |

---

<!-- review:begin sg-lt-20261225-enfortumab_vedotin-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Enfortumab Vedotin as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT04223856](https://clinicaltrials.gov/study/NCT04223856) | Enfortumab Vedotin and Pembrolizumab vs. Chemotherapy Alone in Untreated Locally Advanced or Metastatic Urothelial Cancer | Phase 3 | Active Not Recruiting | 886 | Site SG65001 · Site SG65002 · Site SG65003 | 2020-03-30 – 2028-03-01 |
| [NCT04700124](https://clinicaltrials.gov/study/NCT04700124) | Perioperative Enfortumab Vedotin (EV) Plus Pembrolizumab (MK-3475) Versus Neoadjuvant Chemotherapy for Cisplatin-Eligible Muscle Invasive Bladder Canc… | Phase 3 | Active Not Recruiting | 808 | Tan Tock Seng Hospital ( Site 0704) | 2021-04-21 – 2028-05-18 |
| [NCT03924895](https://clinicaltrials.gov/study/NCT03924895) | Perioperative Pembrolizumab (MK-3475) Plus Cystectomy or Perioperative Pembrolizumab Plus Enfortumab Vedotin Plus Cystectomy Versus Cystectomy Alone i… | Phase 3 | Active Not Recruiting | 595 | National University Hospital ( Site 1802) · Tan Tock Seng Hospital ( Site 1804) | 2019-07-24 – 2027-12-15 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 3 trials found, 3 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-enfortumab_vedotin-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN16502P | PADCEV® POWDER FOR CONCENTRATE FOR SOLUTION FOR INFUSION 20MG/VIAL | INJECTION, POWDER, LYOPHILIZED, FOR SOLUTION | Valid |
| SIN16503P | PADCEV® POWDER FOR CONCENTRATE FOR SOLUTION FOR INFUSION 30MG/VIAL | INJECTION, POWDER, LYOPHILIZED, FOR SOLUTION | Valid |

<!-- licenses:end -->

---

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Antibody-drug conjugate with a cytotoxic payload (MMAE, a microtubule inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert; standard monitoring would normally include CBC, liver and renal function, and blood glucose |
| Handling Protection | Must follow cytotoxic drug handling regulations |

---

<!-- review:begin sg-lf-20261225-enfortumab_vedotin-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Enfortumab Vedotin contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION, POWDER, LYOPHILIZED, FOR SOLUTION | 2 |
| Route of administration | INTRAVENOUS | 2 |
| Forensic classification | Prescription Only | 2 |
| Formulation | Single-ingredient product | 2 |
| Registrant | ASTELLAS PHARMA SINGAPORE PTE. LTD. | 2 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-enfortumab_vedotin-1 -->

## Safety Considerations

**Drug Interactions:** The interaction screen returned 100 interactions in total. The first 20 listed include one **Major** interaction, clarithromycin, and several **Moderate** ones, mainly with antidiabetic drugs. Examples are metformin, pioglitazone, glimepiride, glipizide, glyburide, and the SGLT2 inhibitors canagliflozin, dapagliflozin and empagliflozin. Also listed are the DPP-4 inhibitors and GLP-1 agonists such as saxagliptin, linagliptin, exenatide and dulaglutide, along with aprepitant. The full list should be reviewed before any use.

For key warnings and contraindications, please refer to the package insert.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction, leprosy, rests on a computational score alone. There are no trials or publications, and no mechanistic link to a Nectin-4-targeted cytotoxic ADC. Evidence for the other predictions is either absent or limited to adverse-event reports. HER2-positive breast carcinoma is the only plausible lead (L4, research question) but depends on unpublished cohort results.

**To proceed, the following is needed:**
- Breast-cancer-specific results from the EV-202 trial (NCT04225117), and Nectin-4 expression data in HER2-positive tumours
- Mechanism-of-action data and the approved indication text from the Singapore package insert
- Package insert warnings and contraindications, which are required for safety screening
- Route and formulation compatibility assessment
- Review of the full interaction list, particularly the major interaction with clarithromycin

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism-of-action data were not available in the data compiled for this report, so the description above is based on the drug class" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Padcev Ejfv (enfortumab vedotin) prescribing information, SEAGEN INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b5631d3e-4604-4363-8f20-11dfc5a4a8ed) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


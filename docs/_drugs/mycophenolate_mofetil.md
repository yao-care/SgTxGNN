---
layout: default
title: Mycophenolate Mofetil
parent: High Evidence (L1-L2)
nav_order: 692
evidence_level: L2
indication_count: 10
last_modified_at: 2026-11-20
description: "Mycophenolate Mofetil: predicted new indication HIV infectious disease (evidence level L2). Approved use: Not available"
monitor_inn: "Mycophenolate mofetil"
predicted_indications: ["HIV infectious disease", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "bone Paget disease", "simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "multiple sclerosis", "hemosiderosis", "Heiner syndrome", "African iron overload", "neonatal hemochromatosis"]
---

# Mycophenolate Mofetil
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **10** 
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

## Mycophenolate Mofetil: From Transplant Immunosuppression to HIV Infectious Disease
{: .text-alpha }

## One-Sentence Summary

Mycophenolate mofetil (MMF) is an immunosuppressant that inhibits lymphocyte proliferation, and it is marketed in Singapore under 11 licences (the approved indication text is not available in the data compiled for this report).
The TxGNN model predicts it may be effective for **HIV infectious disease**, with **4 clinical trials** (only 1 Phase 2 trial has completed, and its test agent was not MMF) and **20 publications** on this topic.
Evidence for this direction is limited and shows no clear virologic benefit.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available (the approved indication text in the Singapore licences is empty) |
| Predicted New Indication | HIV infectious disease |
| TxGNN Prediction Score | 0.9986 |
| Evidence Level | L2 (as assessed in the compiled data; see the note under Clinical Trial Evidence) |
| Singapore Market Status | Marketed (valid licences: 11 of 11) |
| Number of Registrations | 11 (valid: 11) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for mycophenolate mofetil: "Mycophenolate mofetil (MMF) is absorbed following oral administration and hydrolyzed to mycophenolic acid (MPA), the active metabolite. MPA is a selective uncompetitive inhibitor of the two isoforms (type I and type II) of inosine monophosphate dehydrogenase (IMPDH) leading to inhibition of the de novo pathway of guanosine nucleotide synthesis and blocks DNA synthesis." ([DailyMed: Myhibbin (mycophenolate mofetil) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d9af72d6-7b3e-4c08-94b9-1d8b499cb7f9), label version 2026-07-31; accessed 2026-11-19.) Based on known pharmacology, MMF inhibits inosine monophosphate dehydrogenase (IMPDH), which depletes guanosine nucleotide pools. This reduces lymphocyte proliferation, which may limit the pool of activated CD4+ target cells for HIV. Depleted guanosine pools may also potentiate nucleoside analogue reverse transcriptase inhibitors such as abacavir and didanosine. A small study of 5 patients (PMID 12352149) reported depletion of intracellular dGTP and a decrease in plasma HIV-1 RNA when MMF was added to an abacavir-containing regimen.

The rationale is mechanistically plausible, but the clinical data are small and show no clear virologic benefit. Immunosuppression in people with HIV also raises safety concerns, so the benefit-risk balance is uncertain.

Other predictions in the list are weaker. Multiple sclerosis (score 0.9954) has Phase 2 and early-phase data, but these trials are small and the Cochrane reviews do not establish clear efficacy over established therapies. Most other predictions have no supporting trials or literature.

---

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00038272](https://clinicaltrials.gov/study/NCT00038272) | Phase 2 | Completed | 56 | DAPD vs DAPD plus MMF added to anti-HIV regimens in treatment-experienced subjects. MMF was a combination arm, but the trial primarily tested DAPD |
| [NCT01288131](https://clinicaltrials.gov/study/NCT01288131) | Phase 3 | Terminated | 8 | Cyclosporine plus MMF vs cyclophosphamide plus prednisolone in anti-rHuEpo-associated pure red cell aplasia. Link to HIV is unclear and not informative |
| [NCT00112593](https://clinicaltrials.gov/study/NCT00112593) | N/A | Completed | 5 | Non-myeloablative stem cell transplant in HIV-positive patients, with MMF as part of post-transplant immunosuppression. Not evidence of antiviral efficacy |
| [NCT00021489](https://clinicaltrials.gov/study/NCT00021489) | Phase 2 | Withdrawn | 0 | Safety and antiretroviral activity of MMF added to abacavir in treatment-experienced HIV. Withdrawn before enrolment, so no data |

**Note on evidence level:** The compiled data assign L2, but none of these trials provides direct, informative efficacy data for MMF in HIV. In practice the evidence is weaker than L2 suggests.

<!-- review:begin sg-lic-20261031-mycophenolate_mofetil-1 -->

> **Review correction (2026-11-24)**: Originally stated: "**Note on evidence level:** The compiled data assign L2, but none of these trials provides direct, informative efficacy data for MMF in HIV. The only directly relevant trial was withdrawn, and the completed Phase 2 trial focused on a different agent." Removed: it said the product registrations were cancelled, discontinued, or not current, which did not match the HSA register data (the HSA register of therapeutic products as of 2026-10-31). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261031-mycophenolate_mofetil-1 -->

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [15353978](https://pubmed.ncbi.nlm.nih.gov/15353978/) | 2004 | RCT | AIDS | Effect of MMF added to HAART on HIV-1 RNA decay and latent cellular reservoir in treatment-naive patients |
| [15871638](https://pubmed.ncbi.nlm.nih.gov/15871638/) | 2005 | Cohort | Clinical Pharmacokinetics | Pharmacokinetics and pharmacodynamics of low-dose MMF with abacavir, efavirenz and nelfinavir; monitoring recommended |
| [16379601](https://pubmed.ncbi.nlm.nih.gov/16379601/) | 2005 | Cohort | AIDS Research and Human Retroviruses | No detrimental immunological effects of MMF plus HAART on T cell proliferation in treatment-naive patients |
| [12352149](https://pubmed.ncbi.nlm.nih.gov/12352149/) | 2002 | Pilot study | J Acquir Immune Defic Syndr | MMF added to abacavir-containing regimens in 5 patients failing therapy: dGTP depletion and plasma HIV-1 RNA decrease |
| [17017956](https://pubmed.ncbi.nlm.nih.gov/17017956/) | 2006 | Review | Current Topics in Medicinal Chemistry | Immunosuppressive drugs targeting immune activation in HIV disease |
| [16515490](https://pubmed.ncbi.nlm.nih.gov/16515490/) | 2006 | Review | Current Pharmaceutical Design | Virostatics as a strategy to target HIV infection |
| [20840478](https://pubmed.ncbi.nlm.nih.gov/20840478/) | 2010 | Retrospective study | American Journal of Transplantation | Kidney transplantation in 27 HIV-infected patients using MMF-based immunosuppression |
| [23622672](https://pubmed.ncbi.nlm.nih.gov/23622672/) | 2013 | Cohort and review | Transplantation Proceedings | Renal transplantation in HIV-infected patients in Spain |
| [41118390](https://pubmed.ncbi.nlm.nih.gov/41118390/) | 2025 | Preclinical | J Clin Invest | Selective targeting of HIV-infected T cell clones by antiproliferative drugs |
| [19112763](https://pubmed.ncbi.nlm.nih.gov/19112763/) | 2008 | Case report | J Drugs Dermatol | Psoriasis and psoriatic arthritis in an HIV patient treated safely and effectively with MMF |

---

<!-- review:begin sg-lt-20261225-mycophenolate_mofetil-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Mycophenolate Mofetil as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT00573157](https://clinicaltrials.gov/study/NCT00573157) | The Efficacy and Safety of Atacicept in Combination With Mycophenolate Mofetil Used to Treat Lupus Nephritis | Phase 2/3 | Terminated | 6 | Changi General Hospital · Singapore General Hospital | 2007-12 – 2009-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 1 trials found, 1 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-mycophenolate_mofetil-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN09279P | CELLCEPT CAPSULE 250 mg | CAPSULE | Valid |
| SIN10032P | CELLCEPT TABLET 500 mg | TABLET, FILM COATED | Valid |
| SIN11328P | CELLCEPT FOR I.V. INFUSION 500 mg/vial | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN13695P | REFRAT TABLET 500mg | TABLET, FILM COATED | Valid |
| SIN13986P | MYFENAX FILM-COATED TABLETS 500MG | TABLET, FILM COATED | Valid |

Showing 5 of 11 HSA registrations.

<!-- licenses:end -->

The registrations are for single-ingredient products. The Quick Overview and the table above show the current number and status of HSA registrations. Oral (capsule and tablet) and injectable forms are available.

<!-- review:begin sg-lic-20261201s-mycophenolate_mofetil-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All 11 licences are valid single-ingredient products." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-mycophenolate_mofetil-1 -->

---

<!-- review:begin sg-lf-20261225-mycophenolate_mofetil-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Mycophenolate Mofetil contain 11 registrations: 11 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 5 |
| Dosage form | CAPSULE | 4 |
| Dosage form | INJECTION, POWDER, FOR SOLUTION | 1 |
| Dosage form | CAPSULE, GELATIN COATED | 1 |
| Route of administration | ORAL | 10 |
| Route of administration | INTRAVENOUS | 1 |
| Forensic classification | Prescription Only | 11 |
| Formulation | Single-ingredient product | 11 |
| Registrant | ROCHE SINGAPORE PTE. LTD. | 3 |
| Registrant | STRIDES PHARMA GLOBAL PTE. LIMITED | 2 |
| Registrant | ACCORD HEALTHCARE PRIVATE LIMITED | 2 |
| Registrant | GOLDPLUS UNIVERSAL PTE LTD | 2 |
| Registrant | TEVA PHARMACEUTICAL INVESTMENTS SINGAPORE PTE. LTD. | 1 |
| Registrant | 1 other items | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 11 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-mycophenolate_mofetil-1 -->

## Safety Considerations

**Contraindication-related associations from the knowledge graph (not label text):** The TxGNN knowledge graph links MMF to contraindications including neutropenia, agranulocytosis, aplastic anaemia and related marrow failure syndromes, cytomegalovirus infection, herpes simplex and herpes zoster, progressive multifocal leukoencephalopathy, lymphoma, skin cancer and other cancers, active peptic ulcer disease, and liver and gallbladder disease. These associations are especially relevant in HIV, where opportunistic infections and cytopenias are already concerns.

**Drug Interactions:** 92 interactions were identified in total. Examples:
- **Major:** Activated charcoal
- **Moderate:** Proton pump inhibitors (omeprazole, esomeprazole, lansoprazole, rabeprazole, dexlansoprazole), antibiotics (amoxicillin, doxycycline, tetracycline, minocycline, clarithromycin, vancomycin, kanamycin, paromomycin), and antacids (magnesium oxide, aluminium hydroxide, calcium carbonate)
- **Minor:** Zinc sulfate, zinc acetate, iron

Antiretroviral interactions were not specifically listed in the interactions shown, and should be checked before any HIV use.

Please refer to the package insert for label warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
Immunosuppression in HIV carries safety concerns, and the Singapore licence indication text and package insert safety data are missing.

<!-- review:begin sg-lic-20261031-mycophenolate_mofetil-2 -->

> **Review correction (2026-11-24)**: Originally stated: "The mechanistic link (IMPDH inhibition and potentiation of nucleoside analogues) is plausible, but the clinical data are small, the only directly relevant trial was withdrawn, and no clear virologic benefit has been shown. Immunosuppression in HIV carries safety concerns, and the Singapore licence indication text and package insert safety data are missing." Removed: it said the product registrations were cancelled, discontinued, or not current, which did not match the HSA register data (the HSA register of therapeutic products as of 2026-10-31). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261031-mycophenolate_mofetil-2 -->

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA, and the approved indication text
- Detailed mechanism of action data
- Review of the randomized evidence (PMID 15353978) and any newer controlled data on virologic and reservoir outcomes
- Assessment of interactions with current antiretroviral regimens and infection risk in people with HIV
- Consideration of multiple sclerosis as an alternative lead, since it has Phase 2 data, while recognising that existing reviews do not show clear superiority over established therapies

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "The only directly relevant trial was withdrawn, and the completed Phase 2 trial focused on a different agent" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-24 | Removed: "The mechanistic link (IMPDH inhibition and potentiation of nucleoside analogues) is plausible, but the clinical data are small, the only dir" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Myhibbin (mycophenolate mofetil) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d9af72d6-7b3e-4c08-94b9-1d8b499cb7f9) |
| 2026-12-01 | "All 11 licences are valid single-ingredient products." → The registrations are for single-ingredient products. The Quick Overview and the table … | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 11 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


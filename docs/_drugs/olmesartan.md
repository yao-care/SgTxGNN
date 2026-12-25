---
layout: default
title: Olmesartan
parent: Low Evidence (L5)
nav_order: 736
evidence_level: L5
indication_count: 10
last_modified_at: 2026-12-01
description: "Olmesartan: predicted new indication Prinzmetal angina (evidence level L5). Approved use: Not available in the Singapore license data (the drug class is ARB…"
monitor_inn: "Olmesartan"
predicted_indications: ["Prinzmetal angina", "hypotrichosis simplex of the scalp", "migraine disorder", "alopecia", "pulmonary hypertension", "congenital hypotrichosis milia", "diffuse alopecia areata", "migraine with brainstem aura", "kyphoscoliotic heart disease", "open-angle glaucoma"]
---

# Olmesartan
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

## Olmesartan: From Hypertension to Prinzmetal Angina
{: .text-alpha }

## One-Sentence Summary

Olmesartan is an angiotensin II receptor blocker (ARB). The data compiled for this report do not list an approved indication text for it in Singapore.
The TxGNN model predicts it may be effective for **Prinzmetal angina**, but **no clinical trials and no publications** currently support this prediction. It is a model prediction only.
The most evidence-supported alternative candidate in this analysis is **migraine disorder**, with **3 publications** and no registered trials.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available in the Singapore license data (the drug class is ARB, generally used for hypertension) |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9984 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 7 of 7) |
| Number of Registrations | 7 (valid: 7) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for olmesartan: "Angiotensin II is formed from angiotensin I in a reaction catalyzed by angiotensin converting enzyme (ACE, kininase II). Angiotensin II is the principal pressor agent of the renin-angiotensin system, with effects that include vasoconstriction, stimulation of synthesis and release of aldosterone, cardiac stimulation and renal reabsorption of sodium. […] Olmesartan blocks the vasoconstrictor effects of angiotensin II by selectively blocking the binding of angiotensin II to the AT 1 receptor in vascular smooth muscle." ([DailyMed: Benicar (olmesartan medoxomil) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dc3f1fd4-5578-4c5d-be7b-12e3f8f3e7df), label version 2025-09-23; accessed 2026-12-01.) Based on known information, olmesartan is an angiotensin II type 1 (AT1) receptor antagonist. Blocking this receptor reduces vascular tone and endothelial dysfunction, which may in theory be relevant to vascular spasm.

However, Prinzmetal (vasospastic) angina is mainly managed with calcium channel blockers and nitrates. The high TxGNN score (0.9984) is not supported by any clinical data retrieved, so this prediction should be treated as a hypothesis only.

**Other candidates reviewed:**
- **Migraine disorder (score 0.9964, L3):** Modulating the renin-angiotensin system may reduce migraine frequency through effects on vascular tone, sympathetic activity and neuroinflammation. Olmesartan-specific reports from 2006 in hypertensive or prehypertensive patients suggest a possible benefit, and a 2019 systematic review covers ACE inhibitors and ARBs for prevention. The evidence is small, comes from hypertensive populations or is class-level, and study designs are inferred from titles and need verification. This is the best-supported candidate and is framed as a research question.
- **Pulmonary hypertension (score 0.9961, L4):** Angiotensin II drives pulmonary vascular remodelling. Rat models show olmesartan effects, supporting biological plausibility, but there is no human efficacy evidence.
- **Open-angle glaucoma (score 0.9940, L4):** The renin-angiotensin system exists in ocular tissue, but the only item retrieved is a general glaucoma review that is not specific to olmesartan.
- **Hair disorders (hypotrichosis simplex of the scalp, alopecia, congenital hypotrichosis milia, diffuse alopecia areata), migraine with brainstem aura, and kyphoscoliotic heart disease:** Prediction only, with no known mechanistic link or retrieved evidence. The scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered for Prinzmetal angina.

For reference, the only trial retrieved across the candidates was for pulmonary hypertension and is not directly relevant:

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT04330300](https://clinicaltrials.gov/study/NCT04330300) | Phase 4 | Suspended | 2414 | CORONACION: ACE inhibitor/ARB continuation in COVID-19. It does not study pulmonary hypertension, so the link is incidental. |

---

## Literature Evidence

Currently no related literature available for Prinzmetal angina.

For reference, the most relevant publications for the best-supported alternative (migraine disorder):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [16618270](https://pubmed.ncbi.nlm.nih.gov/16618270/) | 2006 | Clinical study (design to be verified) | Headache | Effects of olmesartan on migraine frequency and severity in patients with hypertension or prehypertension |
| [31515634](https://pubmed.ncbi.nlm.nih.gov/31515634/) | 2019 | Systematic review | Current Pain and Headache Reports | ACE inhibitors and ARBs for preventing episodic migraine in adults (class-level); aims to identify research gaps |
| [16942482](https://pubmed.ncbi.nlm.nih.gov/16942482/) | 2006 | Commentary/Letter | Headache | Commentary on olmesartan, migraine and blood pressure |

Preclinical publications for pulmonary hypertension:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18209564](https://pubmed.ncbi.nlm.nih.gov/18209564/) | 2008 | Preclinical | J Cardiovasc Pharmacol | Olmesartan medoxomil tested in the rat monocrotaline model of pulmonary hypertension |
| [16336959](https://pubmed.ncbi.nlm.nih.gov/16336959/) | 2005 | Preclinical | Eur J Pharmacol | Olmesartan medoxomil in chronic hypoxic rats, evaluating efficacy against hypoxic pulmonary hypertension |
| [17089097](https://pubmed.ncbi.nlm.nih.gov/17089097/) | 2006 | Preclinical | Naunyn-Schmiedeberg's Arch Pharmacol | Olmesartan effects on hypoxia-induced ERK1/2 activation and pro-inflammatory signals in mouse lung |

---

<!-- review:begin sg-lt-20261225-olmesartan-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Olmesartan as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT01785472](https://clinicaltrials.gov/study/NCT01785472) | Efficacy and Safety of LCZ696 in Comparison to Olmesartan in Asian Patients With Essential Hypertension | Phase 3 | Completed | 1438 | Novartis Investigative Site | 2013-04 – 2014-08 |
| [NCT00139698](https://clinicaltrials.gov/study/NCT00139698) | Olmesartan Alone or in Combination With Hydrochlorothiazide in Subjects With Mild to Moderate Essential Hypertension | Phase 3 | Completed | 410 | Pfizer Investigational Site | 2005-09 – 2006-07 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 2 trials found, 2 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-olmesartan-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13016P | Olmetec Tablet 20mg | TABLET, FILM COATED | Valid |
| SIN13018P | Olmetec Tablet 40mg | TABLET, FILM COATED | Valid |
| SIN15528P | OLMEZEN FILM-COATED TABLET 40MG | TABLET, FILM COATED | Valid |
| SIN15530P | OLMEZEN FILM-COATED TABLET 20MG | TABLET, FILM COATED | Valid |
| SIN13964P | Azoren Film-Coated Tablet 20mg/5mg | TABLET, FILM COATED | Valid |

Showing 5 of 7 HSA registrations.

<!-- licenses:end -->

The registrations are for oral film-coated tablets. The Quick Overview and the table above show the current number and status of HSA registrations. Two more Azoren strengths (SIN13966P, SIN13965P) are not shown here.

<!-- review:begin sg-lic-20261201s-olmesartan-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All 7 licenses are valid (oral film-coated tablets)." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-olmesartan-1 -->

---

<!-- review:begin sg-lf-20261225-olmesartan-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Olmesartan contain 7 registrations: 7 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 7 |
| Route of administration | ORAL | 7 |
| Forensic classification | Prescription Only | 7 |
| Formulation | Single-ingredient product | 4 |
| Formulation | Combination product | 3 |
| Registrant | PFIZER PRIVATE LIMITED | 5 |
| Registrant | PHARMAZEN MEDICALS PTE LTD | 2 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 7 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-olmesartan-1 -->

## Safety Considerations

- **Drug Interactions:** 94 interactions were identified. Major interactions include **potassium bicarbonate** and **potassium chloride**, which carry a hyperkalaemia risk. Moderate interactions include hydrocortisone, eluxadoline, exenatide, polyethylene glycol (3350 with electrolytes) and many insulin products (human, aspart, degludec, detemir, glargine, glulisine, lispro and others).

Please refer to the package insert for warnings and contraindications. A case report in the retrieved literature also notes that ARBs are contraindicated in pregnancy because of fetal renin-angiotensin system suppression.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, Prinzmetal angina, rests on a model score alone, with no trials or publications, and vasospastic angina already has established first-line therapies. Among the other candidates, migraine disorder has the most supportive literature (L3), but it is limited and mostly based on hypertensive or class-level data, so it is best handled as a separate research question.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from HSA (currently a blocking gap for safety screening)
- Detailed mechanism of action data (e.g., from DrugBank)
- Approved indication text for the Singapore licenses
- For migraine: verification of the study designs of the 2006 reports and a review of olmesartan-specific data, followed by a controlled trial design in the relevant population
- For Prinzmetal angina: any mechanistic or clinical evidence beyond the model prediction, and comparison against calcium channel blockers and nitrates

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "All 7 licenses are valid (oral film-coated tablets)." → The registrations are for oral film-coated tablets. The Quick Overview and the table ab… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-01 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Benicar (olmesartan medoxomil) prescribing information, Cosette Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=dc3f1fd4-5578-4c5d-be7b-12e3f8f3e7df) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 7 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


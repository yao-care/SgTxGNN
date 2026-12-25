---
layout: default
title: Propafenone
parent: Low Evidence (L5)
nav_order: 833
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-20
description: "Propafenone: predicted new indication Manic bipolar affective disorder (evidence level L5). Approved use: Atrial fibrillation"
monitor_inn: "Propafenone"
predicted_indications: ["manic bipolar affective disorder", "periodic paralysis with transient compartment-like syndrome", "Prinzmetal angina", "arrhythmogenic right ventricular cardiomyopathy", "nephrogenic syndrome of inappropriate antidiuresis", "trichotillomania"]
---

# Propafenone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Propafenone: From Atrial Fibrillation and Ventricular Tachycardia to Manic Bipolar Affective Disorder
{: .text-alpha }

## One-Sentence Summary

Propafenone is a class IC antiarrhythmic originally used for atrial fibrillation and ventricular tachycardia.
The TxGNN model predicts it may be effective for **manic bipolar affective disorder** (top-ranked prediction), but **no clinical trials** exist and the **3 publications** found are reviews and case reports that point to a neuropsychiatric *adverse effect* (mania, psychosis), not a benefit.
The most credible repurposing direction in this prediction set is instead **catecholaminergic polymorphic ventricular tachycardia (CPVT)**, covered below.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Atrial fibrillation; ventricular tachycardia (the Singapore licence text for the registered product is blank) |
| Predicted New Indication | Manic bipolar affective disorder |
| TxGNN Prediction Score | 0.9980 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for propafenone: "Propafenone is a Class 1C antiarrhythmic drug with local anesthetic effects, and a direct stabilizing action on myocardial membranes. The electrophysiological effect of propafenone manifests itself in a reduction of upstroke velocity (Phase 0) of the monophasic action potential." ([DailyMed: propafenone hydrochloride prescribing information, Northstar Rx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2ecd6452-ccc3-493f-9a4a-69f0fbf67a42), label version 2026-06-04; accessed 2026-11-19.) Based on known information, propafenone is a class IC sodium channel blocker. Its efficacy in atrial fibrillation and ventricular tachycardia is established.

For manic bipolar affective disorder, **no plausible therapeutic mechanism is established**. The literature describes propafenone as a *cause* of mania (a 1985 case report) and of psychosis through a venlafaxine interaction (2001). The high TxGNN score is likely a TxGNN model (deep learning) artifact and conflicts with the safety evidence. This prediction should not be pursued as a treatment.

**Other predictions in the set (for context):**

| Rank | Predicted Indication | Score | Evidence Level | Assessment |
|---|---|---|---|---|
| 6 | Arrhythmogenic right ventricular cardiomyopathy | 0.9942 | L4 | Indirect or case-level evidence with safety signals (QRS widening, drug-induced incessant VT). Structural heart disease is a caution for class IC agents. |

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

For the top-ranked prediction (manic bipolar affective disorder):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [32124390](https://pubmed.ncbi.nlm.nih.gov/32124390/) | 2020 | Review | Pharmacological Reports | Evaluates harmful interactions between antipsychotics and cardiovascular medicines in patients with bipolar disorder or schizophrenia and comorbid cardiovascular disease |
| [11949740](https://pubmed.ncbi.nlm.nih.gov/11949740/) | 2001 | Case report | Int J Psychiatry Med | Organic psychosis from a venlafaxine–propafenone interaction in a patient with bipolar disorder |
| [2579063](https://pubmed.ncbi.nlm.nih.gov/2579063/) | 1985 | Case report | J Clin Psychiatry | Mania secondary to propafenone; a possible neuropsychiatric adverse effect |

None of these supports a therapeutic benefit in mania.

**Supporting literature for the more credible CPVT direction:**

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [30820400](https://pubmed.ncbi.nlm.nih.gov/30820400/) | 2019 | Case report | HeartRhythm Case Rep | 35-year effective treatment of CPVT with propafenone |
| [21270101](https://pubmed.ncbi.nlm.nih.gov/21270101/) | 2011 | Preclinical (mechanistic) | Circ Arrhythm Electrophysiol | RyR2 channel inhibition determines the efficacy of class I antiarrhythmics in CPVT |
| [26121139](https://pubmed.ncbi.nlm.nih.gov/26121139/) | 2015 | Preclinical (mechanistic) | PLoS One | RyR2 activity determines potency of flecainide and R-propafenone against arrhythmogenic Ca²⁺ waves |
| [21798265](https://pubmed.ncbi.nlm.nih.gov/21798265/) | 2011 | Preclinical (mechanistic) | J Mol Cell Cardiol | Screening of class I antiarrhythmics for suppression of Ca²⁺ waves in CPVT-model myocytes |
| [39564160](https://pubmed.ncbi.nlm.nih.gov/39564160/) | 2024 | Cohort | Ann Pediatr Cardiol | More than 10-year follow-up of CPVT patients |
| [35892906](https://pubmed.ncbi.nlm.nih.gov/35892906/) | 2022 | Systematic review | Life (Basel) | Clinical characteristics, genetics and outcomes of CPVT patients from China |

---

<!-- review:begin sg-lt-20261225-propafenone-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Propafenone as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT06096337](https://clinicaltrials.gov/study/NCT06096337) | Pulsed Field Ablation (PFA) vs Anti-Arrhythmic Drug (AAD) Therapy as a First Line Treatment for Persistent Atrial Fibrillation | N/A | Active Not Recruiting | 484 | National Heart Centre Singapore | 2023-12-28 – 2028-02-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 1 trials found, 1 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-propafenone-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN00395P | RYTMONORM TABLET 150 mg | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

---

<!-- review:begin sg-lf-20261225-propafenone-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Propafenone contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | ABBOTT LABORATORIES (SINGAPORE ) PRIVATE LIMITED | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-propafenone-1 -->

## Safety Considerations

- **Contraindication-related conditions (from the knowledge graph, not package insert text):** long QT syndrome, torsades de pointes, myocardial infarction, coronary artery disease and atherosclerosis, hypotensive disorder, kidney disease, liver disease, gallbladder disease, potassium deficiency, myasthenia gravis, and neutropenia or agranulocytosis (including congenital forms).
- **Drug interactions (100 recorded; examples):**
  - **Major:** dolasetron, eliglustat
  - **Moderate:** cimetidine, clarithromycin, levofloxacin, ondansetron, palonosetron, bupropion, aprepitant, famotidine, loperamide, alosetron, lorcaserin
  - **Minor:** metronidazole
- **Literature safety signals:** mania and psychosis (case reports); QRS widening and incessant ventricular tachycardia in structural heart disease such as ARVC; severe adverse effects in CYP2D6 poor metabolisers; torsade de pointes in a hypothyroid patient.

Please also refer to the package insert for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top-ranked prediction (manic bipolar affective disorder) is supported only by case reports of propafenone *causing* mania and psychosis, so it should not be pursued. The high score is likely a TxGNN model (deep learning) artifact. Among the other predictions, CPVT has a coherent mechanism (RyR2 inhibition) and a long-term case report, but still has no trials or RCTs and sits behind flecainide as the established therapy.

**To proceed, the following is needed:**
- Retrieve and review the HSA package insert for warnings, contraindications and approved indications (the registered licence has no indication text)
- Obtain detailed mechanism of action data from DrugBank
- For CPVT (the most promising direction): a structured literature review and, ideally, a prospective study or registry comparing propafenone with flecainide
- For incessant infant VT and ARVC: dedicated paediatric and structural-heart-disease safety assessment given proarrhythmia signals
- Consider deprioritising the lowest-ranked predictions (L5, no supporting evidence) for further work

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: propafenone hydrochloride prescribing information, Northstar Rx LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2ecd6452-ccc3-493f-9a4a-69f0fbf67a42) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


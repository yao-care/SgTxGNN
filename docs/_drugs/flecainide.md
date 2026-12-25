---
layout: default
title: Flecainide
parent: Low Evidence (L5)
nav_order: 434
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
description: "Flecainide: predicted new indication Stroke disorder (evidence level L5). Approved use: Atrial fibrillation"
monitor_inn: "Flecainide"
predicted_indications: ["stroke disorder", "sick sinus syndrome 2, autosomal dominant", "ABri amyloidosis", "sarcoglycanopathy", "Wildervanck syndrome", "macrocephaly, dysmorphic facies, and psychomotor retardation", "duodenal obstruction", "cerebrovascular disorder", "nephrogenic syndrome of inappropriate antidiuresis"]
---

# Flecainide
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

## Flecainide: From Atrial Fibrillation to Stroke Disorder
{: .text-alpha }

## One-Sentence Summary

Flecainide is a Class 1C sodium channel blocker, originally used to maintain normal heart rhythm in atrial fibrillation.
The TxGNN model predicts it may be useful for **stroke disorder**, but the link is indirect (via rhythm control), supported by **1 Phase 3 clinical trial** (arrhythmia endpoint, not stroke) and **20 publications**, mostly on atrial fibrillation management.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Atrial fibrillation (the registration records compiled for Singapore contain no approved-indication text) |
| Predicted New Indication | Stroke disorder |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold (research question; guardrails needed if explored) |

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for flecainide: "Flecainide has local anesthetic activity and belongs to the membrane stabilizing (Class 1) group of antiarrhythmic agents; it has electrophysiologic effects characteristic of the IC class of antiarrhythmics. Electrophysiology In man, flecainide produces a dose-related decrease in intracardiac conduction in all parts of the heart with the greatest effect on the His-Purkinje system (H-V conduction)." ([DailyMed: flecainide acetate prescribing information, Amneal Pharmaceuticals of New York LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ee9595d5-08a1-4529-9215-ddc3c7f929c4), label version 2026-06-11; accessed 2026-11-19.) Based on known information, flecainide is a Class 1C sodium channel blocker. Its efficacy in maintaining rhythm control in atrial fibrillation is established, and any benefit in stroke would be indirect.

Atrial fibrillation is a major cause of cardioembolic stroke. If flecainide helps maintain sinus rhythm, it could in theory lower stroke risk in selected patients. The one Phase 3 trial (NCT05213104) tests flecainide for preventing atrial arrhythmia after patent foramen ovale (PFO) closure in patients with prior cryptogenic stroke. Its primary endpoint is arrhythmia, not recurrent stroke.

The very high TxGNN score reflects closeness to atrial fibrillation in the knowledge network. It is not clinical evidence of efficacy in stroke. Class 1C agents are also restricted in structural and ischaemic heart disease, which is common in stroke populations.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT05213104](https://clinicaltrials.gov/study/NCT05213104) | Phase 3 | Active, not recruiting | 186 | Flecainide to lower atrial arrhythmia risk after PFO closure in a cryptogenic-stroke-related population. Endpoint is arrhythmia, so evidence for stroke prevention is indirect. No results reported yet. Estimated completion: September 2026. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38702961](https://pubmed.ncbi.nlm.nih.gov/38702961/) | 2024 | Cohort | Europace | Safety and efficacy of long-term sodium channel blocker (flecainide/propafenone) early rhythm control in EAST-AFNET 4 |
| [38551548](https://pubmed.ncbi.nlm.nih.gov/38551548/) | 2024 | Cohort | JACC Clin Electrophysiol | Class 1C drugs for PVC suppression in nonischaemic cardiomyopathy with ICDs |
| [41954064](https://pubmed.ncbi.nlm.nih.gov/41954064/) | 2026 | Not classified | J Am Heart Assoc | Long-term outcomes of Class 1C antiarrhythmics in atrial fibrillation |
| [37109225](https://pubmed.ncbi.nlm.nih.gov/37109225/) | 2023 | Randomised pilot study | J Clin Med | Carvedilol vs flecainide for idiopathic outflow-tract PVCs (not stroke-related) |
| [37676022](https://pubmed.ncbi.nlm.nih.gov/37676022/) | 2024 | Review | J Cardiovasc Electrophysiol | Role of antiarrhythmic drugs in PVC-induced cardiomyopathy |
| [25430048](https://pubmed.ncbi.nlm.nih.gov/25430048/) | 2014 | Review | BMJ Clin Evid | Acute-onset atrial fibrillation; notes increased stroke and heart failure risk |
| [19678722](https://pubmed.ncbi.nlm.nih.gov/19678722/) | 2009 | Review | J Manag Care Pharm | Pharmacologic management of atrial fibrillation |
| [28496906](https://pubmed.ncbi.nlm.nih.gov/28496906/) | 2013 | Retrospective cohort | J Atr Fibrillation | Cardiovascular events and stroke with dronedarone vs amiodarone and other antiarrhythmics |
| [8199770](https://pubmed.ncbi.nlm.nih.gov/8199770/) | 1994 | Review | Heart Dis Stroke | Value and danger of flecainide; best suited to patients without structural heart disease |
| [8729366](https://pubmed.ncbi.nlm.nih.gov/8729366/) | 1995 | Clinical study | Arch Mal Coeur Vaiss | Atrial electrophysiological study with IV flecainide in 38 patients with unexplained ischaemic cerebrovascular events |

Most publications address atrial fibrillation or PVC management. None demonstrates that flecainide reduces stroke.

<!-- review:begin sg-lt-20261225-flecainide-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Flecainide as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT06096337](https://clinicaltrials.gov/study/NCT06096337) | Pulsed Field Ablation (PFA) vs Anti-Arrhythmic Drug (AAD) Therapy as a First Line Treatment for Persistent Atrial Fibrillation | N/A | Active Not Recruiting | 484 | National Heart Centre Singapore | 2023-12-28 – 2028-02-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 1 trials found, 1 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-flecainide-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN01726P | TAMBOCOR TABLET 100 mg | TABLET | Valid |
| SIN16823P | JAMP FLECAINIDE ACETATE TABLETS USP 100 MG | TABLET | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-flecainide-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Flecainide contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 2 |
| Route of administration | ORAL | 2 |
| Forensic classification | Prescription Only | 2 |
| Formulation | Single-ingredient product | 2 |
| Registrant | INOVA PHARMACEUTICALS (SINGAPORE) PTE. LIMITED | 1 |
| Registrant | GOLDPLUS UNIVERSAL PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-flecainide-1 -->

## Safety Considerations

- **Contraindication-related signals (from a knowledge graph, not label text)**: Kidney disease, liver disease, gallbladder disease, potassium deficiency, myocardial infarction and coronary thrombosis, haemoglobinopathy, atrioventricular block, and sick sinus syndrome (including the familial form).
- **Proarrhythmic risk**: A published case report describes a Brugada pattern after flecainide overdose. Class 1C agents are generally restricted to patients without structural or ischaemic heart disease.
- **Drug Interactions**: 100 interactions were identified. Major-level ones include **dolasetron** and **eliglustat**. Moderate-level ones include famotidine, cimetidine, loperamide, bupropion, clarithromycin, levofloxacin, lorcaserin, palonosetron, trospium, and several laxatives or bowel-preparation agents (bisacodyl, picosulfuric acid, lactulose, lactitol, sodium sulfate, polyethylene glycol). Minor-level ones include ascorbic acid, potassium citrate, and metronidazole.

Please refer to the package insert for full safety information. The Singapore package insert warnings and contraindications were not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only trial (Phase 3, active, not recruiting) targets arrhythmia after PFO closure, not stroke, and the literature is dominated by atrial fibrillation reviews and cohorts. The high TxGNN score reflects network proximity to atrial fibrillation, not stroke evidence. Stroke populations often have structural or ischaemic heart disease, where Class 1C agents are a safety concern. This remains a research question.

**To proceed, the following is needed:**
- Results from NCT05213104, including any stroke or thromboembolic outcomes
- Direct evidence on stroke outcomes with flecainide-based rhythm control, ideally from randomised or well-controlled cohort studies
- The Singapore package insert (warnings, contraindications, approved indications)
- Detailed mechanism of action data
- A patient-selection plan excluding structural and ischaemic heart disease, with ECG monitoring and review of interacting drugs (especially dolasetron and eliglustat)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: flecainide acetate prescribing information, Amneal Pharmaceuticals of New York LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ee9595d5-08a1-4529-9215-ddc3c7f929c4) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


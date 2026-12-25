---
layout: default
title: Dronedarone
parent: Medium Evidence (L3-L4)
nav_order: 355
evidence_level: L4
indication_count: 9
last_modified_at: 2026-11-20
monitor_inn: "Dronedarone"
predicted_indications: ["stroke disorder", "ABri amyloidosis", "cerebrovascular disorder", "brain stem infarction", "sick sinus syndrome 2, autosomal dominant", "duodenal obstruction", "cerebral artery occlusion", "sarcoglycanopathy", "Wildervanck syndrome"]
description: "Dronedarone: predicted new indication Stroke disorder (evidence level L4). In Singapore: 1 HSA registration (1 valid)"
---

# Dronedarone
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **9** 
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

## Dronedarone: Stroke disorder
{: .text-alpha }

## One-Sentence Summary

Dronedarone is an antiarrhythmic drug originally used to treat atrial fibrillation (AF).
The TxGNN model predicts it may be effective for **stroke disorder**,
but there are currently **no registered clinical trials** and only **indirect literature** (20 publications, mostly AF reviews, guidelines and comparative antiarrhythmic studies) supporting this direction. The link is most likely driven by the AF–stroke association rather than a proven independent therapeutic effect.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Stroke disorder |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L4 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Dronedarone is a multichannel-blocking antiarrhythmic (it inhibits sodium, potassium and calcium currents) and is structurally related to amiodarone, but it is non-iodinated and has a shorter half-life. This description comes from the published literature. According to the Mechanism of Action section of the US FDA-approved prescribing information for dronedarone: "The mechanism of action of dronedarone is unknown. Dronedarone has antiarrhythmic properties belonging to all four Vaughan-Williams classes, but the contribution of each of these activities to the clinical effect is unknown." ([DailyMed: Multaq (dronedarone) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3bd4006a-8bad-4909-ac6d-b6d84390155c), label version 2026-01-27; accessed 2026-11-19.)

Stroke is a major downstream complication of AF. Any link between dronedarone and stroke is therefore indirect: controlling rhythm may lower the risk of cardioembolic stroke. A post hoc analysis of the ATHENA trial suggested a lower stroke rate with dronedarone in paroxysmal or persistent AF, and a laboratory study reported anticoagulant and antiplatelet effects independent of its antiarrhythmic action. A preclinical review also describes possible protective effects on ischaemia/reperfusion injury in heart and brain.

There are important counter-signals. The PALLAS trial showed excess cardiovascular events in high-risk permanent AF, which limits any stroke-prevention rationale. The very high score (0.9997 for stroke disorder) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence, rather than an independent effect on stroke. The other predictions (for example ABri amyloidosis, duodenal obstruction) have no trial or literature evidence and are mostly TxGNN model (deep learning) artefacts; only cerebrovascular disorder (L3, indirect, AF-confounded evidence) has any supporting literature.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [22082198](https://pubmed.ncbi.nlm.nih.gov/22082198/) | 2011 | RCT (PALLAS) | N Engl J Med | Dronedarone in high-risk permanent AF; tested whether it reduces major vascular events (the trial showed excess cardiovascular events) |
| [40387892](https://pubmed.ncbi.nlm.nih.gov/40387892/) | 2025 | Secondary analysis of RCT | Clin Res Cardiol | Safety and efficacy of amiodarone and dronedarone for early rhythm control in EAST-AFNET 4 |
| [35293087](https://pubmed.ncbi.nlm.nih.gov/35293087/) | 2022 | Post hoc RCT analysis | Eur J Heart Fail | ATHENA post hoc analysis in AF with preserved or mildly reduced ejection fraction heart failure |
| [37485722](https://pubmed.ncbi.nlm.nih.gov/37485722/) | 2023 | Cohort | Circ Arrhythm Electrophysiol | Dronedarone vs sotalol in antiarrhythmic-drug-naive veterans with AF |
| [20730068](https://pubmed.ncbi.nlm.nih.gov/20730068/) | 2010 | Review | Vasc Health Risk Manag | Approval and efficacy of dronedarone; a post hoc ATHENA analysis suggested decreased stroke risk |
| [28992468](https://pubmed.ncbi.nlm.nih.gov/28992468/) | 2017 | Mechanistic study | Atherosclerosis | Dronedarone showed anticoagulant and antiplatelet effects independent of its antiarrhythmic action |
| [28496906](https://pubmed.ncbi.nlm.nih.gov/28496906/) | 2013 | Retrospective cohort | J Atr Fibrillation | Risk of CV events, stroke, heart failure, interstitial lung disease and liver injury: dronedarone vs amiodarone and other antiarrhythmics |
| [22166900](https://pubmed.ncbi.nlm.nih.gov/22166900/) | 2012 | Review | Lancet | Overview of AF management, including stroke risk stratification and anticoagulation |
| [22433576](https://pubmed.ncbi.nlm.nih.gov/22433576/) | 2012 | Guideline | Can J Cardiol | Canadian Cardiovascular Society 2012 AF guideline update on stroke prevention and rate/rhythm control |
| [37777298](https://pubmed.ncbi.nlm.nih.gov/37777298/) | 2023 | Review | Am J Cardiol | Rate versus rhythm control in AF |

Additional literature found for the related prediction "cerebrovascular disorder":

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [22149318](https://pubmed.ncbi.nlm.nih.gov/22149318/) | 2011 | Meta-analysis (post hoc ATHENA) | Am J Cardiovasc Drugs | Dronedarone and stroke incidence in paroxysmal or persistent AF; a post hoc analysis suggested reduced stroke risk |
| [22366819](https://pubmed.ncbi.nlm.nih.gov/22366819/) | 2012 | Preclinical review | Cardiovasc Drugs Ther | Pleiotropic effects of dronedarone on ischaemia/reperfusion injury in heart and brain |
| [41152878](https://pubmed.ncbi.nlm.nih.gov/41152878/) | 2025 | Cohort | BMC Med | Concomitant DOAC and interacting antiarrhythmic use and stroke/bleeding risk in non-valvular AF |

---

<!-- review:begin sg-lt-20261225-dronedarone-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Dronedarone as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT00174785](https://clinicaltrials.gov/study/NCT00174785) | A Trial With Dronedarone to Prevent Hospitalization or Death in Patients With Atrial Fibrillation | Phase 3 | Completed | 4628 | Sanofi-Aventis Administrative Office | 2005-06 – 2008-03 |
| [NCT01151137](https://clinicaltrials.gov/study/NCT01151137) | Permanent Atrial fibriLLAtion Outcome Study Using Dronedarone on Top of Standard Therapy | Phase 3 | Terminated | 3236 | Sanofi-Aventis Administrative Office | 2010-07 – 2011-09 |
| [NCT06096337](https://clinicaltrials.gov/study/NCT06096337) | Pulsed Field Ablation (PFA) vs Anti-Arrhythmic Drug (AAD) Therapy as a First Line Treatment for Persistent Atrial Fibrillation | N/A | Active Not Recruiting | 484 | National Heart Centre Singapore | 2023-12-28 – 2028-02-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 3 trials found, 3 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-dronedarone-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13849P | MULTAQ® Film-coated Tablet 400mg | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

---

<!-- review:begin sg-lf-20261225-dronedarone-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Dronedarone contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | SANOFI-AVENTIS SINGAPORE PTE. LTD. | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-dronedarone-1 -->

## Safety Considerations

- **Contraindication-related conditions (from the knowledge graph, not label text)**: long QT syndrome, familial long QT syndrome, torsades de pointes, liver failure, potassium deficiency disease, atrioventricular block, sick sinus syndrome, familial sick sinus syndrome.
- **Clinical caution**: the literature notes that dronedarone is not suitable in permanent AF or in decompensated or recent heart failure because of excess cardiovascular events (PALLAS).
- **Drug Interactions**: 100 interactions were recorded; the first 20 reviewed include these **Major** ones: hydrocortisone, amphotericin B (including lipid complex, cholesteryl sulfate and liposomal forms), loperamide, clarithromycin, picosulfuric acid, polyethylene glycol (3350 with electrolytes) and dolasetron. **Moderate** ones include famotidine, alvimopan, aprepitant, dexamethasone, bisacodyl, budesonide, cimetidine, saxagliptin and castor oil. Many of these likely relate to QT prolongation or electrolyte disturbance. Interaction with direct oral anticoagulants is also a concern for any stroke-prevention use.

Please refer to the package insert for full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The stroke prediction rests on the AF–stroke association, with no registered trials and no studies of dronedarone as a stroke therapy. Dronedarone's own safety profile (PALLAS, heart failure, QT and conduction risks) and the lack of any stroke-specific evidence argue against advancing it now.

**To proceed, the following is needed:**
- The package insert warnings and contraindications from the HSA (currently missing, a blocking gap)
- Detailed mechanism-of-action data (for example from DrugBank)
- Prospective or well-designed observational data on stroke outcomes as a primary endpoint, separating dronedarone's effect from AF rhythm control and anticoagulation
- A safety analysis for patients on DOACs and for those with heart failure or permanent AF
- Clarification of the approved indication text for the Singapore licence

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism-of-action data were not available in the data compiled for this report, so this description comes from the published literature" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Multaq (dronedarone) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=3bd4006a-8bad-4909-ac6d-b6d84390155c) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 3 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


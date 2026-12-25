---
layout: default
title: Digoxin
parent: Low Evidence (L5)
nav_order: 330
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-20
monitor_inn: "Digoxin"
predicted_indications: ["Prinzmetal angina", "duodenal obstruction", "duodenal ulcer (disease)", "duodenogastric reflux", "hypoalphalipoproteinemia"]
description: "Digoxin: predicted new indication Prinzmetal angina (evidence level L5). In Singapore: 5 HSA registrations (5 valid)"
---

# Digoxin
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

## Digoxin: Prinzmetal angina
{: .text-alpha }

## One-Sentence Summary

Digoxin is a cardiac glycoside originally used to treat atrial fibrillation and digitalis poisoning.
The TxGNN model predicts it may be effective for **Prinzmetal angina**, but this is a model prediction only, with **0 clinical trials** and **1 publication** (an unrelated review), so supporting evidence is very weak.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Prinzmetal angina |
| TxGNN Prediction Score | 0.9981 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 5 of 5) |
| Number of Registrations | 5 (valid: 5) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for digoxin: "All of digoxin’s actions are mediated through its effects on Na-K ATPase. This enzyme, the “sodium pump,” is responsible for maintaining the intracellular milieu throughout the body by moving sodium ions out of and potassium ions into cells." ([DailyMed: Lanoxin (digoxin) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9ec84cac-6ecc-43dc-8006-6ccc029e2707), label version 2025-10-17; accessed 2026-11-19.) Digoxin is generally known as a Na+/K+-ATPase inhibitor. This raises intracellular calcium and produces a vagotonic effect, which is the basis of its use for rate control in atrial fibrillation.

The link to Prinzmetal (vasospastic) angina is weak. Standard therapy for vasospastic angina relies on calcium channel blockers and nitrates. Digoxin raises intracellular calcium, which could in theory promote vasospasm rather than relieve it. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

The only retrieved publication is a 1999 review on chronopharmacology of antihypertensive treatment. It does not show that digoxin is useful in vasospastic angina.

Other top-ranked predictions are also unsupported. These include duodenal obstruction, duodenal ulcer, duodenogastric reflux, hypoalphalipoproteinemia, homozygous familial hypercholesterolemia and nephrogenic syndrome of inappropriate antidiuresis. None provides a plausible repurposing signal.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10736610](https://pubmed.ncbi.nlm.nih.gov/10736610/) | 1999 | Review | Acta Physiol Pharmacol Bulg | Chronopharmacology and its impact on antihypertensive treatment; no direct evidence for digoxin in Prinzmetal angina |

---

<!-- review:begin sg-lt-20261225-digoxin-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Digoxin as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT01056874](https://clinicaltrials.gov/study/NCT01056874) | Effect Of Maraviroc On The Pharmacokinetics Of Digoxin | Phase 1 | Completed | 12 | Pfizer Investigational Site | 2010-03 – 2010-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 1 trials found, 1 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-digoxin-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN00544P | LANOXIN PAEDIATRIC/GERIATRIC ELIXIR 0.05 mg/ml | ELIXIR | Valid |
| SIN00547P | LANOXIN INJECTION 0.5 mg/2 ml | INJECTION | Valid |
| SIN01198P | LANOXIN TABLET 0.25 mg | TABLET | Valid |
| SIN01203P | LANOXIN-PG PAEDIATRIC/GERIATRIC TABLET 0.0625 mg | TABLET | Valid |
| SIN17078P | DIGOKERN TABLETS 0.25MG | TABLET | Valid |

<!-- licenses:end -->

Available routes: oral (tablet), other (elixir), injectable.

---

<!-- review:begin sg-lf-20261225-digoxin-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Digoxin contain 5 registrations: 5 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 3 |
| Dosage form | ELIXIR | 1 |
| Dosage form | INJECTION | 1 |
| Route of administration | ORAL | 4 |
| Route of administration | INTRAVENOUS&&INTRAMUSCULAR | 1 |
| Forensic classification | Prescription Only | 5 |
| Formulation | Single-ingredient product | 5 |
| Registrant | DCH AURIGA SINGAPORE | 4 |
| Registrant | APOTHECA MARKETING PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 5 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-digoxin-1 -->

## Safety Considerations

- **Contraindications flagged in the drug-disease knowledge graph** (not label text): kidney disease, potassium deficiency, hypercalcemia, nephrocalcinosis, phosphorus metabolism disease, myocardial infarction, coronary thrombosis, hemoglobinopathy, cor pulmonale, Wolff-Parkinson-White syndrome, sick sinus syndrome, ventricular fibrillation, hypertrophic cardiomyopathy, atrioventricular block, myxedema/hypothyroidism, myocarditis, constrictive pericarditis and restrictive cardiomyopathy.
  - Several of these are cardiac conditions that overlap with the predicted new indication population, such as myocardial infarction and coronary thrombosis.
- **Drug Interactions**: 100 interactions were recorded. The main ones listed include:
  - Moderate: acarbose, rabeprazole, doxycycline, tetracycline, epinephrine, hydrocortisone, dexamethasone, betamethasone, triamcinolone, cholecalciferol, calcium phosphate, metformin, amphotericin B, bupropion, acetylsalicylic acid.
  - Minor: albiglutide, hyoscyamine, atropine, glycopyrronium.
- Digoxin has a narrow therapeutic index, and observational registry data in atrial fibrillation raise safety questions.

Please also refer to the package insert for full warnings and precautions.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Prinzmetal angina prediction rests only on a high model score (L5). There are no clinical trials, no supporting literature, and no plausible mechanism. Digoxin may even theoretically worsen vasospasm through increased intracellular calcium. The drug's narrow therapeutic index and the many knowledge-graph contraindications in cardiac disease add further concern.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA (currently missing and blocking for safety screening)
- Mechanism of action data (e.g., from DrugBank) to support a mechanistic analysis
- Preclinical or clinical data showing a benefit of digoxin in vasospastic angina
- A comparison against standard therapy (calcium channel blockers, nitrates) and a safety assessment for coronary disease populations

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Lanoxin (digoxin) prescribing information, Covis Pharma US, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9ec84cac-6ecc-43dc-8006-6ccc029e2707) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 5 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


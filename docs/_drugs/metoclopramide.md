---
layout: default
title: Metoclopramide
parent: Low Evidence (L5)
nav_order: 667
drugbank_id: DB01233
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-20
monitor_inn: "Metoclopramide"
predicted_indications: ["gastroduodenitis", "peptic ulcer perforation"]
description: "Metoclopramide: predicted new indication Gastroduodenitis (evidence level L5). In Singapore: 5 HSA registrations (5 valid)"
---

# Metoclopramide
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

## Metoclopramide: Gastroduodenitis
{: .text-alpha }

## One-Sentence Summary

Metoclopramide is a prokinetic and antiemetic drug, originally used for gastroesophageal reflux disease and reflux esophagitis.
The TxGNN model predicts it may be effective for **gastric ulcer**,
but the supporting evidence is thin: **1 clinical trial** (a procedural, endoscopy-premedication study) and **20 publications**, mostly older reviews on motility disorders.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Gastroduodenitis |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 (observational/review-level evidence only; no completed Phase 3 or Phase 2/3 RCT for ulcer treatment) |
| Singapore Market Status | Marketed (valid licences: 5 of 5) |
| Number of Registrations | 5 (valid: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for metoclopramide: "Metoclopramide stimulates motility of the upper gastrointestinal tract without stimulating gastric, biliary, or pancreatic secretions. The exact mechanism of action of metoclopramide in the treatment of gastroesophageal reflux and acute and recurrent diabetic gastroparesis has not been fully established." ([DailyMed: Reglan (metoclopramide hydrochloride) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de55c133-eb08-4a35-91a2-5dc093027397), label version 2026-02-09; accessed 2026-11-19.) Based on known pharmacology, metoclopramide is a dopamine D2 antagonist and 5-HT4 agonist that increases upper gastrointestinal motility, raises lower oesophageal sphincter tone and speeds gastric emptying. This is how it helps in reflux disease.

Gastric ulcer is a neighbouring upper-GI condition. Delayed gastric emptying and duodenogastric (bile) reflux often accompany it, so a motility-based benefit is plausible. However, metoclopramide does not suppress acid or promote mucosal healing. At best it offers symptomatic support alongside standard ulcer therapy, not direct ulcer treatment. The high TxGNN score likely reflects network proximity between reflux and ulcer diseases rather than demonstrated efficacy.

Other predictions follow the same pattern. Peptic ulcer perforation and duodenal obstruction raise safety concerns, since prokinetics are contraindicated in perforation and mechanical obstruction.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT05746377](https://clinicaltrials.gov/study/NCT05746377) | Phase 4 | Unknown | 60 | Double-blind trial of metoclopramide premedication in upper GI bleeding, testing whether it reduces repeat endoscopy, interventional radiology or surgery and improves visualisation. This is a procedural use, not ulcer healing. |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [786607](https://pubmed.ncbi.nlm.nih.gov/786607/) | 1976 | Review | Drugs | Review of metoclopramide's pharmacology and uses, including easing emergency endoscopy in upper GI haemorrhage |
| [19445547](https://pubmed.ncbi.nlm.nih.gov/19445547/) | 2009 | Systematic review | Paediatric Drugs | Evidence-based review of drug treatment for paediatric gastro-oesophageal reflux |
| [12825960](https://pubmed.ncbi.nlm.nih.gov/12825960/) | 2003 | Review | Drugs | Diabetic gastroparesis, where treatment options are limited |
| [11879596](https://pubmed.ncbi.nlm.nih.gov/11879596/) | 2002 | Review | Curr Treat Options Gastroenterol | Functional (non-ulcer) dyspepsia and delayed gastric emptying |
| [6782467](https://pubmed.ncbi.nlm.nih.gov/6782467/) | 1981 | Randomised crossover study | MMW Munch Med Wochenschr | In 12 healthy men, metoclopramide and domperidone did not significantly change serum gastrin or gastric acid secretion |
| [579607](https://pubmed.ncbi.nlm.nih.gov/579607/) | 1978 | Symposium review | Can J Surg | Medical treatment of peptic ulcer, noting metoclopramide hastens gastric emptying |
| [8095331](https://pubmed.ncbi.nlm.nih.gov/8095331/) | 1993 | Review | Postgrad Med | Strategies for refractory peptic lesions and reflux oesophagitis |
| [8686797](https://pubmed.ncbi.nlm.nih.gov/8686797/) | 1996 | Review | Am J Surg | Delayed gastric emptying after gastric surgery, often for peptic ulcer |
| [7017896](https://pubmed.ncbi.nlm.nih.gov/7017896/) | 1981 | Review | Scand J Gastroenterol Suppl | Treatment limits in duodenogastric reflux; some drugs act by speeding gastric emptying |
| [3970596](https://pubmed.ncbi.nlm.nih.gov/3970596/) | 1985 | Case series | Ann Surg | 42 patients with spontaneous enterogastric reflux gastritis and oesophagitis |

For the other predicted indications, two recent RCT-type publications (PMIDs [38059896](https://pubmed.ncbi.nlm.nih.gov/38059896/) and [42259699](https://pubmed.ncbi.nlm.nih.gov/42259699/)) evaluate metoclopramide for gastric visualisation in acute upper GI bleeding. Both concern a procedural use, not treatment of ulcer or gastroduodenitis. A rat study (PMID [2730234](https://pubmed.ncbi.nlm.nih.gov/2730234/), 1989) reported ulcer-protective and antisecretory effects of metoclopramide in aspirin-induced and pylorus-ligated models. This is preclinical only.

<!-- review:begin sg-lic-20261106-metoclopramide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "A sixth licence (SIN03350P, SW METOCLOPRAMIDE TABLET 10 mg) is also valid. All six are single-ingredient products." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-metoclopramide-1 -->

<!-- review:begin sg-lt-20261225-metoclopramide-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Metoclopramide as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT00477776](https://clinicaltrials.gov/study/NCT00477776) | Maxolon to Improve Breastmilk Supply in Diabetic Women: a Randomised Controlled Trial | Phase 3 | Completed | 160 | National University Hospital | 2006-04 – 2009-03 |
| [NCT00264719](https://clinicaltrials.gov/study/NCT00264719) | Metoclopramide to Aid Establishment of Breastfeeding:a Randomised Controlled Trial | N/A | Completed | 160 | National University Hospital | 2006-01 – 2009-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 2 trials found, 2 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-metoclopramide-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN02804P | METOCLOPRAMIDE TABLET 10 mg | TABLET | Valid |
| SIN03349P | METOCLOPRAMIDE SYRUP 5 mg/5 ml | SYRUP | Valid |
| SIN05202P | METOCLOPRAMIDE INJECTION BP 5 mg/ml | INJECTION | Valid |
| SIN06638P | PULIN INJECTION 10 mg/2 ml | INJECTION | Valid |
| SIN10581P | PULIN FILM-COATED TABLET 10 mg | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-metoclopramide-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Metoclopramide contain 5 registrations: 5 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION | 2 |
| Dosage form | TABLET | 1 |
| Dosage form | SYRUP | 1 |
| Dosage form | TABLET, FILM COATED | 1 |
| Route of administration | ORAL | 3 |
| Route of administration | INTRAVENOUS&&INTRAMUSCULAR | 2 |
| Forensic classification | Prescription Only | 5 |
| Formulation | Single-ingredient product | 5 |
| Registrant | YUNG SHIN PHARMACEUTICAL (SINGAPORE) PTE LTD | 2 |
| Registrant | TEVA PHARMACEUTICAL INVESTMENTS SINGAPORE PTE. LTD. | 1 |
| Registrant | SUNWARD PHARMACEUTICAL PRIVATE LIMITED | 1 |
| Registrant | DCH AURIGA SINGAPORE | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 5 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-metoclopramide-1 -->

## Safety Considerations

- **Contraindications flagged by the knowledge graph** (not taken from label text): hypertension, epilepsy, phaeochromocytoma and paraganglioma, porphyria, active peptic ulcer disease, Parkinson disease and parkinsonian disorders, tardive dyskinesia, torsion dystonia, neuroleptic malignant syndrome, cirrhosis of liver, impaired renal function, anxiety and related disorders, and several others. The listing of **active peptic ulcer disease** is directly relevant to this repurposing question and needs careful review.
- **Mechanical obstruction and perforation:** prokinetics should not be used in these settings, which makes the peptic ulcer perforation and duodenal obstruction predictions unsuitable to pursue.
- **Drug interactions:** 100 interactions were found. The main ones are:
  - **Major:** tramadol, amisulpride.
  - **Moderate:** opioids (fentanyl, alfentanil, codeine, dihydrocodeine), sedating antihistamines (chlorpheniramine, cetirizine), alprazolam, amitriptyline, amobarbital, amantadine, abiraterone, ethanol, and others.

Please refer to the package insert for authoritative warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high, but the only registered trial tests endoscopy premedication, not ulcer treatment, and the literature is mostly older reviews of motility disorders. Metoclopramide has no acid-suppressive or mucosal-healing action, and the knowledge graph lists active peptic ulcer disease as a contraindication. The evidence supports at most adjunctive symptom relief.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from HSA (a blocking gap for safety screening)
- Mechanism of action data (for example from DrugBank)
- Clarification of the contraindication on active peptic ulcer disease
- A clinical question restricted to a defined subpopulation (for example ulcer with delayed gastric emptying), supported by controlled trial data
- A clear plan for how metoclopramide would fit alongside standard acid-suppressive therapy

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "A sixth licence (SIN03350P, SW METOCLOPRAMIDE TABLET 10 mg) is also valid. All six are single-ingredient products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Reglan (metoclopramide hydrochloride) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de55c133-eb08-4a35-91a2-5dc093027397) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 5 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


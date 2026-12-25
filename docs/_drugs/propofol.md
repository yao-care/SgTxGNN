---
layout: default
title: Propofol
parent: High Evidence (L1-L2)
nav_order: 835
evidence_level: L2
indication_count: 5
last_modified_at: 2026-11-20
description: "Propofol: predicted new indication Migraine disorder (evidence level L2). Approved use: Not stated in the registration data compiled for this report (propofo…"
monitor_inn: "Propofol"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "Prinzmetal angina", "nephrogenic syndrome of inappropriate antidiuresis", "Tourette syndrome"]
---

# Propofol
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **5** 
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

## Propofol: From General Anaesthesia and Sedation to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Propofol is an intravenous anaesthetic and sedative that appears in the HSA register data compiled for this report.
The TxGNN model predicts it may be effective for **migraine disorder**, particularly acute and refractory migraine treated in the emergency department.
Currently **3 clinical trials** (1 completed Phase 2/3) and **20 publications**, including several randomised trials and systematic reviews, support this direction.

<!-- review:begin sg-lic-20261201s-propofol-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Propofol is an intravenous anaesthetic and sedative that is marketed in Singapore under 6 valid registrations." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-propofol-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the registration data compiled for this report (propofol is generally known as an intravenous anaesthetic and sedative) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9969 |
| Evidence Level | L2 |
| Singapore Market Status | Marketed (valid licences: 6 of 6) |
| Number of Registrations | 6 (valid: 6) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for propofol: "The mechanism of action, like all general anesthetics, is poorly understood. However, propofol is thought to produce its sedative/anesthetic effects by the positive modulation of the inhibitory function of the neurotransmitter GABA through the ligand-gated GABA A receptors." ([DailyMed: Diprivan (propofol) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e3105799-a4b6-f3f4-e6e2-b2b29bbdb538), label version 2025-09-11; accessed 2026-11-19.) Based on known pharmacology, propofol is a GABA-A receptor positive allosteric modulator. Enhanced GABAergic inhibition may dampen trigeminovascular and cortical hyperexcitability, both of which are involved in migraine.

Preclinical work (PMID 22390898) shows that propofol hemisuccinate suppresses cortical spreading depression. This is the proposed substrate of migraine aura and a possible trigger of headache pain. This supports a plausible mechanism for an abortive effect in refractory migraine.

The clinical rationale is also practical. Patients with severe migraine who fail first-line emergency treatments (NSAIDs, dopamine antagonists, triptans) have few good options, and sub-anaesthetic doses of propofol have been reported to help. Propofol is already used in hospitals under monitored conditions, which would make this use easier to introduce.

Other predicted indications were also reviewed. Migraine with brainstem aura is a possible extension, but its evidence is extrapolated from general migraine. The remaining predictions (Prinzmetal angina, Tourette syndrome, tendinitis, fibromyalgia and others) rest on incidental anaesthesia literature or on model scores alone, and are not supported as therapeutic uses.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01604785](https://clinicaltrials.gov/study/NCT01604785) | Phase 2/3 | Completed | 74 | Low-dose propofol as abortive therapy for pediatric migraine in the emergency department |
| [NCT02485418](https://clinicaltrials.gov/study/NCT02485418) | Not applicable | Completed | 40 | Low-dose propofol infusion as an abortive treatment for pediatric migraine; also assesses safe dosing limits and duration of effect |
| [NCT02492295](https://clinicaltrials.gov/study/NCT02492295) | Not applicable | Terminated | 12 | Low-dose propofol for severe refractory migraine in adults in the emergency department; stopped early with very small enrollment |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [33070469](https://pubmed.ncbi.nlm.nih.gov/33070469/) | 2021 | RCT | Emerg Med Australas | Double-blind trial of propofol vs placebo for early resolution of acute migraine in adult ED patients |
| [32705801](https://pubmed.ncbi.nlm.nih.gov/32705801/) | 2020 | Pilot RCT | Emerg Med Australas | Procedural-sedation-dose propofol vs standard therapy for initial migraine management in the ED |
| [29456086](https://pubmed.ncbi.nlm.nih.gov/29456086/) | 2018 | RCT | J Emerg Med | Prospective randomised trial of low-dose propofol for pediatric migraine |
| [35573713](https://pubmed.ncbi.nlm.nih.gov/35573713/) | 2022 | RCT | Arch Acad Emerg Med | Sumatriptan plus propofol compared with sumatriptan alone in acute migraine |
| [35402989](https://pubmed.ncbi.nlm.nih.gov/35402989/) | 2022 | RCT | Arch Acad Emerg Med | Propofol plus granisetron vs propofol plus metoclopramide for symptom management in acute migraine |
| [31621134](https://pubmed.ncbi.nlm.nih.gov/31621134/) | 2020 | Systematic review | Acad Emerg Med | Reviews the safety and efficacy of propofol for acute migraine in the ED; existing evidence is limited |
| [41321235](https://pubmed.ncbi.nlm.nih.gov/41321235/) | 2026 | Guideline | Headache | 2025 American Headache Society update on parenteral treatments for acute migraine in the ED |
| [24875925](https://pubmed.ncbi.nlm.nih.gov/24875925/) | 2015 | Systematic review/guideline | Cephalalgia | Canadian Headache Society recommendations on migraine pain treatment in emergency settings |
| [27454834](https://pubmed.ncbi.nlm.nih.gov/27454834/) | 2016 | Review | Expert Rev Neurother | Drug profile of sub-anaesthetic propofol for refractory migraine |
| [22390898](https://pubmed.ncbi.nlm.nih.gov/22390898/) | 2012 | Preclinical | Neurosci Lett | Propofol hemisuccinate suppresses cortical spreading depression |

<!-- review:begin sg-lt-20261225-propofol-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Propofol as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT00418457](https://clinicaltrials.gov/study/NCT00418457) | Regional Anesthesia and Breast Cancer Recurrence | Phase 3 | Completed | 2108 | Tan Tock Seng Hospital | 2007-01 – 2019-12 |
| [NCT03231683](https://clinicaltrials.gov/study/NCT03231683) | Use of S+Ketamine During Target-Controlled Intravenous Anaesthesia After Abdominal Hysterectomy | Phase 2 | Completed | 90 | Kk Women'S and Children'S Hospital | 2014-03 – 2016-05 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 2 trials found, 2 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-propofol-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN11577P | PROPOFOL 1% MCT/LCT FRESENIUS EMULSION FOR INJECTION OR INFUSION | INJECTION | Valid |
| SIN12266P | PROPOFOL-LIPURO INJECTION 1% w/v | EMULSION | Valid |
| SIN12472P | FRESOFOL MCT/LCT (PROPOFOL) EMULSION FOR INJECTION OR INFUSION 2% | EMULSION | Valid |
| SIN13622P | Propofol-Lipuro 2% (20mg/ml) | EMULSION | Valid |
| SIN15592P | FRESOFOL MCT/LCT EMULSION FOR INJECTION OR INFUSION IN PRE-FILLED SYRI | INJECTION, EMULSION | Valid |

Showing 5 of 6 HSA registrations.

<!-- licenses:end -->

The registrations also include SIN17047P (Baxter Propofol MCT-LCT Emulsion for Injection or Infusion 1% w/v, injection/emulsion).

<!-- review:begin sg-lic-20261201s-propofol-2 -->

> **Review correction (2026-12-01)**: Originally stated: "A sixth registration, SIN17047P (Baxter Propofol MCT-LCT Emulsion for Injection or Infusion 1% w/v, injection/emulsion), is also valid." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-propofol-2 -->

<!-- review:begin sg-lf-20261225-propofol-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Propofol contain 6 registrations: 6 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | EMULSION | 3 |
| Dosage form | INJECTION, EMULSION | 2 |
| Dosage form | INJECTION | 1 |
| Route of administration | INTRAVENOUS | 6 |
| Forensic classification | Prescription Only | 6 |
| Formulation | Single-ingredient product | 6 |
| Registrant | FRESENIUS KABI (SINGAPORE) PTE LTD | 3 |
| Registrant | B. BRAUN SINGAPORE PTE LTD | 2 |
| Registrant | BAXTER HEALTHCARE (ASIA) PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 6 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-propofol-1 -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph** (these are model-derived contraindication links, not label text): epilepsy, hypotensive disorder, respiratory failure, intracranial arteriosclerosis, inherited lipid metabolism disorder and familial hyperlipidaemia.
- **Drug Interactions**: 100 interactions were identified. The ones shown are mostly of moderate severity, and one is minor (metronidazole). Examples include:
  - Opioids: morphine (including liposomal), opium
  - Antiemetics: ondansetron, granisetron, dolasetron
  - Gastrointestinal agents: famotidine, loperamide, cisapride, and laxatives such as bisacodyl, lactulose, lactitol, magnesium citrate, magnesium hydroxide, castor oil, glycerin and mineral oil
  - Antibiotics: clarithromycin, levofloxacin

  Several of these (ondansetron, granisetron, dolasetron, cisapride, clarithromycin, levofloxacin) are agents commonly associated with QT prolongation, which is relevant in an emergency setting where antiemetics are often co-administered. Please verify this against the interaction source before relying on it.
- A case-report signal of anaesthesia-related coronary spasm was also found in the literature (Prinzmetal angina search); it is a safety signal rather than evidence of benefit.

Please refer to the package insert for warnings and contraindications, as label-based safety data was not available.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
One completed Phase 2/3 trial in paediatric migraine, several randomised trials in adults and children, and systematic reviews support the use of low-dose propofol for refractory acute migraine in the emergency department. A plausible GABAergic and cortical spreading depression mechanism adds support. However, the trials are small and the existing reviews describe the evidence as limited, so the evidence level is L2 and not enough for an unrestricted recommendation. The other predicted indications are not supported and should stay on hold.

**To proceed, the following is needed:**
- The package insert warnings, contraindications and approved indications from HSA, which are currently missing and are a blocking gap for safety screening
- Detailed mechanism of action data (for example from DrugBank)
- Confirmation of the original approved indications for the Singapore registrations
- A confirmatory, adequately powered Phase 3 trial, with dose and setting defined
- A guardrail protocol limited to monitored hospital or emergency settings, with trained staff, airway and haemodynamic monitoring, and dose limited to sub-anaesthetic levels
- A review of the disease associations from the TxGNN model (deep learning), which may reflect similarities the model learned between related diseases, not biological evidence (epilepsy, hypotension, respiratory failure and lipid disorders), and of concurrent QT-prolonging drugs before use
- Confirmation of whether the sub-anaesthetic migraine dose falls outside the approved labelling, and whether a new indication application would be required in Singapore

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data was not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Diprivan (propofol) prescribing information, Fresenius Kabi USA, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e3105799-a4b6-f3f4-e6e2-b2b29bbdb538) |
| 2026-12-01 | "Propofol is an intravenous anaesthetic and sedative that is marketed in Singapore under…" → Propofol is an intravenous anaesthetic and sedative that appears in the HSA register da… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-01 | "A sixth registration, SIN17047P (Baxter Propofol MCT-LCT Emulsion for Injection or Infu…" → The registrations also include SIN17047P (Baxter Propofol MCT-LCT Emulsion for Injectio… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 6 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Phenytoin
parent: Low Evidence (L5)
nav_order: 790
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-20
monitor_inn: "Phenytoin"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia", "beta-ketothiolase deficiency"]
description: "Phenytoin: predicted new indication Trigeminal nerve neoplasm (evidence level L5). In Singapore: 4 HSA registrations (4 valid)"
---

# Phenytoin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **3** 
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

## Phenytoin: Trigeminal nerve neoplasm
{: .text-alpha }

## One-Sentence Summary

Phenytoin is a long-established antiseizure drug, originally used for epilepsy, including generalized tonic-clonic seizures, partial seizures, status epilepticus and Lennox-Gastaut syndrome.
The TxGNN model's top-ranked prediction is **trigeminal nerve neoplasm** (score 0.9999), but there are **no registered clinical trials** and only **2 loosely related publications**, neither of which addresses a neoplasm.
The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, such as trigeminal neuralgia, not biological evidence. The evidence is essentially model prediction only.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Trigeminal nerve neoplasm |
| TxGNN Prediction Score | 0.9999 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 4 of 4) |
| Number of Registrations | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for phenytoin: "The precise mechanism by which phenytoin exerts its therapeutic effect has not been established but is thought to involve the voltage-dependent blockade of membrane sodium channels resulting in a reduction in sustained high-frequency neuronal discharges." ([DailyMed: Extended Phenytoin Sodium (phenytoin sodium) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=363cd347-d25e-42b9-9ce7-30642f3cb353), label version 2026-06-25; accessed 2026-11-19.) Phenytoin is generally known as an antiseizure drug that blocks voltage-gated sodium channels, which reduces repetitive high-frequency neuronal firing. This general pharmacology is not drawn from the compiled data, so it should be verified.

The link between epilepsy and a trigeminal nerve neoplasm is weak. The retrieved literature concerns trigeminal neuralgia (a pain syndrome) and Sturge-Weber syndrome, not tumours. Sodium channel blockade might relieve neoplasm-associated neuropathic pain or seizures, but that would be symptomatic relief, not an anti-tumour effect. The prediction is probably explained by the ontology's proximity to trigeminal neuralgia, where phenytoin has genuine, though second-line, use.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17997704](https://pubmed.ncbi.nlm.nih.gov/17997704/) | 2007 | Review | Expert Rev Neurother | Overview of medical and surgical treatments for trigeminal neuralgia; concerns a pain syndrome, not a neoplasm |
| [9157801](https://pubmed.ncbi.nlm.nih.gov/9157801/) | 1997 | Case series | An Esp Pediatr | Experience with 14 cases of Sturge-Weber syndrome (clinical features, course, treatment response); not about neoplasm |

---

<!-- review:begin sg-lt-20261225-phenytoin-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Phenytoin as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT01355068](https://clinicaltrials.gov/study/NCT01355068) | A Study to Assess if Epanutin Infatabs 50 mg From Germany Are Similar to Dilantin Infatabs 50 mg From Australia | Phase 1 | Completed | 26 | Pfizer Investigational Site | 2011-05 – 2011-06 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 1 trials found, 1 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-phenytoin-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN06056P | DILANTIN CAPSULE 30 mg | CAPSULE | Valid |
| SIN09208P | DILANTIN CAPSULE 100 mg | CAPSULE | Valid |
| SIN13114P | Dilantin 125® (Phenytoin Oral Suspension, USP) 125mg/5ml | SUSPENSION | Valid |
| SIN16560P | PHARMANIAGA PHENYTOIN SODIUM SOLUTION FOR INJECTION 250MG/5ML | INJECTION, SOLUTION | Valid |

<!-- licenses:end -->

---

<!-- review:begin sg-lf-20261225-phenytoin-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Phenytoin contain 4 registrations: 4 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | CAPSULE | 2 |
| Dosage form | SUSPENSION | 1 |
| Dosage form | INJECTION, SOLUTION | 1 |
| Route of administration | ORAL | 3 |
| Route of administration | INTRAVENOUS&&INTRAMUSCULAR | 1 |
| Forensic classification | Prescription Only | 4 |
| Formulation | Single-ingredient product | 4 |
| Registrant | VIATRIS PRIVATE LIMITED | 3 |
| Registrant | GOLDPLUS UNIVERSAL PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 4 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-phenytoin-1 -->

## Safety Considerations

**Contraindication signals from the knowledge graph** (these are graph-derived associations, not package insert text):
- Cardiac: long QT syndrome (including familial), torsades de pointes
- Liver: liver failure, liver disease, hepatic coma, hepatic encephalopathy, gallbladder disease
- Kidney: kidney disease
- Blood: thrombocytopenia, neutropenia, agranulocytosis
- Metabolic: hyperglycemia, diabetes mellitus, diabetic ketoacidosis, porphyria and other porphyrin metabolism diseases
- Autoimmune: systemic lupus erythematosus (including paediatric)
- Other: hypotensive disorder, anxiety and neurotic disorders, dysthymic disorder, substance abuse/dependence, sleep apnea syndromes, congenital central hypoventilation syndrome

<!-- review:begin sg-lic-20261106-phenytoin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "All five licences are valid single-ingredient products, covering oral and injectable routes." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-phenytoin-1 -->

**Drug Interactions:** 100 interactions were found. The 20 shown in the data are mostly Moderate, with one Minor (acetylsalicylic acid). Moderate-level examples include:
- Antidiabetic drugs: acarbose, metformin, pioglitazone, alogliptin, albiglutide
- Acid suppressants: omeprazole, famotidine, ranitidine
- Corticosteroids: dexamethasone, hydrocortisone, betamethasone, triamcinolone
- Others: doxycycline, metronidazole, bupropion, aprepitant, morphine, cholecalciferol, calcifediol

Literature reports also describe phenytoin-related thrombocytopenia, hyperglycemia/diabetic ketoacidosis, and the EMPACT syndrome (erythema multiforme with cranial radiation), which matters for patients with brain tumours.

Please refer to the package insert for label warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The score is very high, but there are no clinical trials, no neoplasm-specific literature, and no mechanistic basis for an anti-tumour effect. The prediction looks like a TxGNN model (deep learning) artifact. Evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data (MOA)
- Package insert warnings and contraindications from the HSA
- Any evidence of phenytoin anti-tumour activity in trigeminal nerve tumours (none found so far)

---

## Other Predicted Indications Worth Noting

The other predictions offer a more credible path than the top-ranked one:

| Rank | Indication | Score | Evidence Level | Assessment |
|---|---|---|---|---|
| 9 | Trigeminal neuralgia | 0.9997 | L4 | Most clinically credible. Phenytoin acts on the same sodium channel mechanism as carbamazepine (first-line). Evidence includes IV phenytoin retrospective cohorts (PMID 32981076, PMID 35469475) and a Cochrane review on neuropathic pain (PMID 22592741). Guidelines favour carbamazepine/oxcarbazepine, so it is at best second-line or rescue. Suggested as a research question. |
| 10 | Beta-ketothiolase deficiency | 0.9995 | L5 | No mechanistic rationale or literature. Hold. |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "All five licences are valid single-ingredient products, covering oral and injectable routes" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Extended Phenytoin Sodium (phenytoin sodium) prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=363cd347-d25e-42b9-9ce7-30642f3cb353) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 4 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 1 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


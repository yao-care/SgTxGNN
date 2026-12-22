---
layout: default
title: Theophylline Anhydrous
parent: Low Evidence (L5)
nav_order: 1095
evidence_level: L5
indication_count: 6
drugbank_id: DB00277
monitor_inn: "Theophylline"
predicted_indications: ["thrombotic disease", "nasal cavity disease", "laryngotracheitis", "tracheal disease", "pharyngitis", "acute laryngopharyngitis"]
last_modified_at: 2026-12-23
description: "Theophylline Anhydrous: predicted new indication Thrombotic disease (evidence level L5). In Singapore: 9 HSA registrations (9 valid)"
---

# Theophylline Anhydrous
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

## Theophylline Anhydrous: Thrombotic disease
{: .text-alpha }

## One-Sentence Summary

Theophylline anhydrous is a methylxanthine bronchodilator that inhibits phosphodiesterase enzymes and blocks adenosine receptors.
The TxGNN model predicts it may be relevant to **thrombotic disease**, but the data compiled for this report contain **no clinical trials** and **no publication that tests theophylline as an antithrombotic treatment**, so this prediction rests on the model score alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Thrombotic disease |
| TxGNN Prediction Score | 0.9962 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 9 of 9) |
| Number of Registrations | 9 (valid: 9) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for theophylline anhydrous: "Theophylline has two distinct actions in the airways of patients with reversible obstruction: smooth muscle relaxation (i.e., bronchodilation) and suppression of the response of the airways to stimuli (i.e., non-bronchodilator prophylactic effects)." ([DailyMed: Theo-24 (theophylline anhydrous) prescribing information, ENDO USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7a108fa0-c230-475f-be93-6f864b98a410), label version 2024-07-08; accessed 2026-12-22.) Theophylline is generally known as a non-selective phosphodiesterase inhibitor and adenosine receptor antagonist. Inhibiting phosphodiesterase can raise cyclic AMP in platelets, which in theory could reduce platelet aggregation. That is the only mechanistic argument for a link to thrombotic disease.

The link is weak and its direction is uncertain. Adenosine normally dampens platelet activation, so blocking adenosine receptors could work against an antiplatelet effect. The supplied literature does not resolve this question: the records concern blood-sample processing for biomarker measurement, platelet factor 4 assays, the pharmacokinetics of a different drug (ticlopidine), a theophylline detection sensor, and general reviews of platelets and atherosclerosis. None of them evaluates theophylline for preventing or treating thrombosis. The high model score should therefore be treated as a hypothesis, not as evidence of benefit.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

None of the retrieved publications studies theophylline as a treatment for thrombotic disease. The most relevant items are listed below for transparency, and each is indirect.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2780453](https://pubmed.ncbi.nlm.nih.gov/2780453/) | 1989 | Case report | Postgraduate Medical Journal | Fatal theophylline toxicity in a patient with acute pulmonary artery thrombosis; impaired drug metabolism was suspected. This is a safety observation, not evidence of efficacy. |
| [6771102](https://pubmed.ncbi.nlm.nih.gov/6771102/) | 1980 | Review | CRC Critical Reviews in Biochemistry | Prostaglandin, thromboxane and prostacyclin balance in platelets and vessels; raised platelet cAMP is antiaggregatory. Theophylline is not tested. |
| [8981060](https://pubmed.ncbi.nlm.nih.gov/8981060/) | 1996 | Laboratory study | General Pharmacology | Milrinone and adenosine inhibit human platelet response through cAMP; the study concerns milrinone, not theophylline. |
| [29254574](https://pubmed.ncbi.nlm.nih.gov/29254574/) | 2018 | Analytical study | Analytica Chimica Acta | Electrochemical sensor for measuring theophylline; notes the need for monitoring because of toxicity above certain levels. |
| [32824700](https://pubmed.ncbi.nlm.nih.gov/32824700/) | 2020 | Methodological study | Cells | Effect of anticoagulation and sample processing on blood microRNA measurements; not a treatment study. |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN02770P | NUELIN SYRUP 80 mg/15 ml | SYRUP | Valid |
| SIN03139P | THEOPHYLLINE TABLETS 100 mg | TABLET | Valid |
| SIN03147P | THEOLIN SR TABLET 250 mg | TABLET, FILM COATED | Valid |
| SIN03471P | AMINOPHYLLINE INJECTION 0.25 g/10 ml | INJECTION | Valid |
| SIN09668P | APO-THEO LA TABLET 200 mg | TABLET | Valid |

Showing 5 of 9 HSA registrations.

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

One point from the literature is worth noting: a case report (PMID 2780453) describes fatal theophylline toxicity in a patient with acute pulmonary artery thrombosis, with prolonged drug half-life attributed to impaired metabolism during acute right heart failure. Theophylline is also widely known to have a narrow therapeutic index, so any new use would require careful dose and blood-level monitoring.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a very high model score but no supporting clinical trials and no publication that directly studies theophylline in thrombotic disease. The mechanistic direction is uncertain, because adenosine antagonism may oppose any antiplatelet benefit from phosphodiesterase inhibition. The evidence level is therefore L5.

**To proceed, the following is needed:**
- Mechanism-of-action data for theophylline, including its effect on platelet function
- Laboratory or clinical studies that directly test theophylline in thrombosis or platelet aggregation
- Package insert warnings and contraindications from the Singapore regulator
- A comparison against established antithrombotic therapies and a safety plan reflecting the narrow therapeutic index

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-22 | "Detailed mechanism-of-action data are not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Theo-24 (theophylline anhydrous) prescribing information, ENDO USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7a108fa0-c230-475f-be93-6f864b98a410) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


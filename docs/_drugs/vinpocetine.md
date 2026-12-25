---
layout: default
title: Vinpocetine
parent: Low Evidence (L5)
nav_order: 1071
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-12
description: "Vinpocetine: predicted new indication Coronary artery disease (evidence level L5). Approved use: Dementia"
monitor_inn: "Vinpocetine"
predicted_indications: ["coronary artery disease", "myocardial ischemia", "anomalous left coronary artery from the pulmonary artery", "lissencephaly", "alexia", "respiratory malformation", "Rienhoff syndrome"]
---

# Vinpocetine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Vinpocetine: From Dementia to Coronary Artery Disease
{: .text-alpha }

## One-Sentence Summary

Vinpocetine is a cerebrovascular and neuroprotective agent, originally used for dementia and age-related memory impairment.
The TxGNN model predicts it may be effective for **coronary artery disease**, but there are currently **0 clinical trials** and only **2 publications** (neither directly about coronary artery disease), so the evidence rests almost entirely on a computational prediction.

Note: among the other predictions, **myocardial ischemia** has the strongest supporting evidence (animal studies only). It is discussed below as a more promising alternative.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Dementia (the Singapore licence record contains no approved indication text) |
| Predicted New Indication | Coronary artery disease |
| TxGNN Prediction Score | 0.9990 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Detailed mechanism-of-action data are not available in the data compiled for this report. Pharmacology records show that vinpocetine acts on phosphodiesterase 1A (PDE1A) and phosphodiesterase 1C (PDE1C). PDE1 inhibition raises cyclic nucleotide levels (cGMP and cAMP), which promotes vasodilation. Vinpocetine is also reported to block voltage-gated sodium channels and to have anti-inflammatory effects through IKK inhibition. It is used internationally for cerebrovascular disorders and age-related memory impairment, based on its ability to increase cerebral blood flow and its neuroprotective effect.

The link to coronary artery disease is that both conditions involve impaired blood supply to a vital organ. Vasodilatory and anti-inflammatory actions could plausibly help coronary vascular function. However, the two papers retrieved for this prediction concern cerebrovascular disease in humans and PDE inhibitors in hypoxic pulmonary vascular remodelling. Neither studies coronary artery disease directly. The very high TxGNN score is a computational result only and should not be read as clinical evidence.

**A more supported related prediction: myocardial ischemia (score 0.9990, evidence level L4).** Two animal studies report cardioprotection from vinpocetine: an isoproterenol-induced myocardial infarction model in rats (2019) and a myocardial ischemia/reperfusion injury model in mice (2026). Both point to reduced oxidative stress and inflammation, consistent with its known pharmacology. There are no human trials, so this remains a research question rather than a clinical candidate.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Publications linked to coronary artery disease:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [17631470](https://pubmed.ncbi.nlm.nih.gov/17631470/) | 2007 | Review | Orvosi Hetilap | Reviews human studies of vinpocetine in cerebrovascular disease; increasing cerebral blood flow may benefit patients with chronic hypoperfusion. No coronary data. |
| [15377497](https://pubmed.ncbi.nlm.nih.gov/15377497/) | 2005 | Preclinical | Am J Physiol Lung Cell Mol Physiol | PDE inhibitors potentiate prostacyclin analogues in hypoxic pulmonary vascular remodelling; PDE3 and PDE4 were the main cAMP-hydrolysing isoforms. Not specific to vinpocetine or coronary disease. |

Supporting publications for the related myocardial ischemia prediction:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42618639](https://pubmed.ncbi.nlm.nih.gov/42618639/) | 2026 | Preclinical (animal) | Naunyn-Schmiedeberg's Arch Pharmacol | Vinpocetine reduced myocardial ischemia/reperfusion injury in mice by suppressing oxidative stress, inflammation and apoptosis. |
| [30551388](https://pubmed.ncbi.nlm.nih.gov/30551388/) | 2019 | Preclinical (animal) | Biomed Pharmacother | Nimodipine, vinpocetine and their combination were tested in isoproterenol-induced myocardial infarction in rats; both inhibit PDE1 and increase cGMP/cAMP, causing vasodilation. |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN00396P | CAVINTON TABLET 5 mg | TABLET | Valid |

<!-- licenses:end -->

Manufacturer: Chemical Works of Gedeon Richter Plc. Route: oral.

<!-- review:begin sg-lf-20261225-vinpocetine-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Vinpocetine contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | PHARMLINE MARKETING PTE. LTD. | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-vinpocetine-1 -->

## Safety Considerations

Please refer to the package insert for safety information.

The pharmacology records show vinpocetine targeting PDE1A and PDE1C. These are target-binding records rather than drug-drug interactions with specific co-medications, so no clinically graded interactions are available.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for coronary artery disease is supported only by a model score. There are no clinical trials, and the retrieved literature is indirect (cerebrovascular and pulmonary vascular studies). Myocardial ischemia is a better-supported direction, but only by animal data.

**To proceed, the following is needed:**
- The Singapore package insert (warnings, contraindications and approved indication text), which is a blocking gap for safety screening
- Detailed mechanism-of-action data
- Direct preclinical studies in coronary artery disease models, and in myocardial ischemia as a priority
- Early human feasibility data (for example, small mechanistic or biomarker studies) if animal results are confirmed
- Assessment of whether the current oral 5 mg tablet is suitable for any cardiac use

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


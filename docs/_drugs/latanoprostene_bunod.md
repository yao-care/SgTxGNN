---
layout: default
title: Latanoprostene Bunod
parent: Low Evidence (L5)
nav_order: 582
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
monitor_inn: "Latanoprostene bunod"
predicted_indications: ["visceral calciphylaxis", "venous thoracic outlet syndrome", "arterial thoracic outlet syndrome", "neurogenic thoracic outlet syndrome", "vascular disease", "idiopathic spontaneous coronary artery dissection", "angiodysplasia of stomach", "lymphangiectasis", "hemangioendothelioma"]
description: "Latanoprostene Bunod: predicted new indication Visceral calciphylaxis (evidence level L5). In Singapore: 1 HSA registration (1 valid)"
---

# Latanoprostene Bunod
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

## Latanoprostene Bunod: Visceral calciphylaxis
{: .text-alpha }

## One-Sentence Summary

Latanoprostene bunod is an eye-drop medicine originally used to lower eye pressure in open-angle glaucoma and ocular hypertension.
The TxGNN model predicts it may be effective for **visceral calciphylaxis**, but there are currently **no clinical trials and no publications** supporting this specific prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Visceral calciphylaxis |
| TxGNN Prediction Score | 0.9976 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for latanoprostene bunod: "Latanoprostene bunod is thought to lower intraocular pressure by increasing outflow of aqueous humor through both the trabecular meshwork and uveoscleral routes. Intraocular pressure is a major modifiable risk factor for glaucoma progression." ([DailyMed: Vyzulta (latanoprostene bunod) prescribing information, Bausch & Lomb Incorporated](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=60ce7900-a677-4fc2-88d0-1603baa9dbd4), label version 2024-02-27; accessed 2026-11-19.) Based on known pharmacology, latanoprostene bunod is converted into two active parts: latanoprost acid (a prostaglandin F2-alpha analogue acting on the FP receptor) and nitric oxide (NO). Together these increase fluid drainage from the eye and lower intraocular pressure. Laboratory data also show that it increases guanylyl cyclase activity (NO-mediated cGMP formation).

The link to visceral calciphylaxis is weak. NO-mediated vasodilation could theoretically relate to calcific vasculopathy. However, calciphylaxis involves widespread vascular calcification and clotting, and an eye drop gives minimal systemic exposure. The prediction is therefore best viewed as a hypothesis from the model, not a mechanistically supported finding.

For context, the other top-ranked predictions are mostly vascular or thoracic outlet conditions with similarly weak rationale.

## Clinical Trial Evidence

Currently no related clinical trials registered for visceral calciphylaxis.

For reference, one trial was retrieved for the broader prediction "vascular disease" (rank 6):

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT03931317](https://clinicaltrials.gov/study/NCT03931317) | Not applicable | Completed | 70 | Crossover comparison of latanoprostene bunod and timolol on eye pressure and retinal blood vessel density in ocular hypertension or primary open-angle glaucoma; addresses ocular blood vessels, not systemic vascular disease |

## Literature Evidence

Currently no related literature available for visceral calciphylaxis.

For reference, publications retrieved for other predictions:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [38113361](https://pubmed.ncbi.nlm.nih.gov/38113361/) | 2023 | Case report | Ophthalmic Surg Lasers Imaging Retina | An 11-year-old with a port-wine birthmark, choroidal hemangioma and glaucoma developed serous retinal detachment on prostaglandin analogue therapy including latanoprostene bunod; it improved after stopping. This is a safety signal, not evidence of benefit (hemangioendothelioma prediction). |
| [30028313](https://pubmed.ncbi.nlm.nih.gov/30028313/) | 2018 | Review | Neural Regen Res | Overview of treatment options for glaucomatous optic neuropathy; not direct evidence for vascular disease |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN16214P | VYZULTA (LATANOPROSTENE BUNOD OPHTHALMIC SOLUTION) 0.024% | SOLUTION, STERILE | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-latanoprostene_bunod-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Latanoprostene Bunod contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | SOLUTION, STERILE | 1 |
| Route of administration | OPHTHALMIC | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | BAUSCH & LOMB (SINGAPORE) PRIVATE LIMITED | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-latanoprostene_bunod-1 -->

## Safety Considerations

- **Drug Interactions**: No drug-drug interactions were identified. The only entry is the drug's own pharmacological target, the prostanoid FP receptor.
- **Case report signal**: A paediatric patient with a port-wine birthmark and choroidal hemangioma developed serous retinal detachment on prostaglandin analogue therapy, so caution is warranted in patients with vascular malformations of the eye.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for visceral calciphylaxis is supported only by the model score (evidence level L5). There are no trials or publications, and the mechanism is implausible given minimal systemic exposure from topical eye dosing. The most credible prediction, primary hereditary glaucoma, is largely an extension of the existing label.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the Singapore regulator (HSA)
- Detailed mechanism of action data
- Evidence that clinically relevant systemic or local exposure can be reached by a suitable route and formulation
- Preclinical or mechanistic studies linking NO or FP-receptor signalling to calcific vasculopathy
- For primary hereditary glaucoma, targeted studies in paediatric or developmental glaucoma, which could be pursued as a separate research question

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Vyzulta (latanoprostene bunod) prescribing information, Bausch & Lomb Incorporated](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=60ce7900-a677-4fc2-88d0-1603baa9dbd4) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Anastrozole
parent: Low Evidence (L5)
nav_order: 100
evidence_level: L5
indication_count: 5
monitor_inn: "Anastrozole"
predicted_indications: ["neuroblastoma", "vertebral anomalies and variable endocrine and T-cell dysfunction", "ganglioneuroblastoma (disease)", "retroperitoneal neoplasm", "monocytic leukemia"]
last_modified_at: 2026-11-20
description: "Anastrozole: predicted new indication neuroblastoma (evidence level L5). In Singapore: 11 HSA registrations (11 valid)"
---

# Anastrozole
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

## Anastrozole: aromatase inhibitor → neuroblastoma
{: .text-alpha }

## One-Sentence Summary

Anastrozole is an aromatase inhibitor (a hormonal therapy that lowers oestrogen production) that is marketed in Singapore as single-ingredient tablets.
The TxGNN model predicts it may be effective for **neuroblastoma**, with a score of 0.9953.
There are currently **no clinical trials and no publications** supporting this direction, so the prediction rests on the model alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | neuroblastoma |
| TxGNN Prediction Score | 0.9953 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 11 of 11) |
| Number of Registrations | 11 (valid: 11) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for anastrozole: "The growth of many cancers of the breast is stimulated or maintained by estrogens. In postmenopausal women, estrogens are mainly derived from the action of the aromatase enzyme, which converts adrenal androgens (primarily androstenedione and testosterone) to estrone and estradiol. […] Anastrozole is a selective non-steroidal aromatase inhibitor." ([DailyMed: Arimidex (anastrozole) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=acbfaaa9-503c-4691-9828-76a7146ed6de), label version 2026-03-02; accessed 2026-11-19.) Anastrozole belongs to the aromatase inhibitor class, which blocks the enzyme that produces oestrogen. A link to oestrogen signalling in neural crest tumours has been proposed but is unverified.

Neuroblastoma is a paediatric tumour with no established dependence on oestrogen synthesis. The high model score is therefore a computational signal only. It does not show that aromatase inhibition would work against this cancer, and no study has tested it.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN09433P | ARIMIDEX TABLET 1 mg | TABLET, FILM COATED | Valid |
| SIN14001P | AREMED 1 FILM-COATED TABLET 1MG | TABLET, FILM COATED | Valid |
| SIN14627P | ANASTROZOLE SANDOZ FILM COATED TABLET 1MG | TABLET, FILM COATED | Valid |
| SIN14796P | AROMATT 1 ANASTROZOLE TABLET 1 MG | TABLET | Valid |
| SIN14864P | ANZONAT FILM-COATED TABLET 1 mg | TABLET, FILM COATED | Valid |

Showing 5 of 11 HSA registrations.

<!-- licenses:end -->

The products in the table are single-ingredient products. The Quick Overview and the table above show the current number and status of HSA registrations. The table shows the first 5.

<!-- review:begin sg-lic-20261201s-anastrozole-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All 11 licences are valid single-ingredient products." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-anastrozole-1 -->

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Hormonal therapy (aromatase inhibitor), not a conventional cytotoxic |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

- **Contraindication-related records:** The drug's database records link it to myocardial ischaemia and coronary artery disease. These come from database relations, not from label text, so they should be checked against the package insert.
- **Drug Interactions:** 100 potential interacting drugs were identified, but severity levels are not graded. Examples include bupropion, pantoprazole, glimepiride, morphine, metformin, omeprazole, rosiglitazone, simvastatin, prednisone and acetylsalicylic acid.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The neuroblastoma prediction has a high model score but no clinical trials or publications. No mechanistic rationale links aromatase inhibition to this tumour, so the evidence level is L5.

**To proceed, the following is needed:**
- Preclinical data on aromatase or oestrogen-pathway dependence in neuroblastoma
- Mechanism-of-action data for anastrozole
- Package insert warnings and contraindications from the HSA, which are currently missing
- A cardiovascular risk review, given the recorded links to myocardial ischaemia and coronary artery disease

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Arimidex (anastrozole) prescribing information, ANI Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=acbfaaa9-503c-4691-9828-76a7146ed6de) |
| 2026-12-01 | "All 11 licences are valid single-ingredient products." → The products in the table are single-ingredient products. The Quick Overview and the ta… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


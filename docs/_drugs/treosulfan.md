---
layout: default
title: Treosulfan
parent: Low Evidence (L5)
nav_order: 1018
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-20
description: "Treosulfan: predicted new indication Diabetic cataract (evidence level L5). Approved use: Not stated in the Singapore licence records (the drug is known to be…"
monitor_inn: "Treosulfan"
predicted_indications: ["diabetic cataract"]
---

# Treosulfan
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Treosulfan: From Haematopoietic Stem Cell Transplant Conditioning to Diabetic Cataract
{: .text-alpha }

## One-Sentence Summary

Treosulfan is an alkylating chemotherapy agent given by infusion, used as a conditioning treatment before haematopoietic stem cell transplantation. The TxGNN model predicts it may be effective for **diabetic cataract**, but there are **0 clinical trials** and **0 publications** supporting this prediction. The prediction rests on the model score alone and has no mechanistic support.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the Singapore licence records (the drug is known to be used for conditioning before haematopoietic stem cell transplantation) |
| Predicted New Indication | Diabetic cataract |
| TxGNN Prediction Score | 0.9901 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for treosulfan: "Treosulfan is an alkylating agent. DNA alkylation is thought to be responsible for the cytotoxic activities of treosulfan. Treosulfan showed hematopoietic stem cell depleting activity as well as immunosuppressive and antitumor activity in mouse models of leukemia." ([DailyMed: Grafapex (treosulfan) prescribing information, Medexus Pharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d06b03c-17aa-0492-e063-6294a90abd8f), label version 2025-01-31; accessed 2026-11-19.) Based on general pharmacology, treosulfan is a bifunctional alkylating agent. It is a prodrug that converts into epoxide intermediates, which crosslink DNA and kill rapidly dividing cells. This is why it is used to clear bone marrow before a stem cell transplant.

The link between this mechanism and diabetic cataract is weak. Diabetic cataract develops through polyol pathway activation, oxidative stress and glycation of lens proteins. DNA alkylation does not address any of these processes. Related alkylating agents such as busulfan are associated with an *increased* risk of cataract, so the real-world effect may be the opposite of what the model predicts.

The high score (0.9901) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN16922P | TRECONDI POWDER FOR SOLUTION FOR INFUSION 5 G PER VIAL | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN16923P | TRECONDI POWDER FOR SOLUTION FOR INFUSION 1 G PER VIAL | INJECTION, POWDER, FOR SOLUTION | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient products from Oncotec Pharma Produktion GmbH. The Quick Overview and the table above show the current number and status of HSA registrations. Only injectable forms are registered.

<!-- review:begin sg-lic-20261201s-treosulfan-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both licences are valid single-ingredient products from Oncotec Pharma Produktion GmbH." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-treosulfan-1 -->

---

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (bifunctional alkylating agent) |
| Myelosuppression Risk | High (profound myelosuppression is the intended effect in conditioning regimens) |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Complete blood count with differential, liver and renal function; further items per the package insert |
| Handling Protection | Must follow cytotoxic drug handling regulations |

---

<!-- review:begin sg-lf-20261225-treosulfan-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Treosulfan contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION, POWDER, FOR SOLUTION | 2 |
| Route of administration | INTRAVENOUS | 2 |
| Forensic classification | Prescription Only | 2 |
| Formulation | Single-ingredient product | 2 |
| Registrant | LINK HEALTHCARE SINGAPORE PTE LTD | 2 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-treosulfan-1 -->

## Safety Considerations

Please refer to the package insert for safety information.

Note that cytotoxic alkylating agents are associated with cataract risk, which is directly relevant to the proposed ocular indication.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score, with no clinical trials, no publications and no plausible mechanistic link. The drug's high systemic toxicity and the possible cataract-promoting effect of alkylating agents argue against pursuing a non-oncologic ocular indication.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA records
- Detailed mechanism of action data (MOA)
- Preclinical or mechanistic evidence showing a plausible benefit in lens or retinal disease
- A risk-benefit assessment addressing systemic toxicity and cataract risk
- Assessment of route compatibility, since only an infusion form is registered and ocular indications would likely need a different route

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Grafapex (treosulfan) prescribing information, Medexus Pharma, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2d06b03c-17aa-0492-e063-6294a90abd8f) |
| 2026-12-01 | "Both licences are valid single-ingredient products from Oncotec Pharma Produktion GmbH." → The products in the table are single-ingredient products from Oncotec Pharma Produktion… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


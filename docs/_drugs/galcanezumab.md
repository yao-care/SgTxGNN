---
layout: default
title: Galcanezumab
parent: Low Evidence (L5)
nav_order: 465
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-20
monitor_inn: "Galcanezumab"
predicted_indications: ["heparin cofactor 2 deficiency", "antithrombin deficiency type 2", "factor 5 excess with spontaneous thrombosis"]
description: "Galcanezumab: predicted new indication Heparin cofactor 2 deficiency (evidence level L5). In Singapore: 2 HSA registrations (2 valid)"
---

# Galcanezumab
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

## Galcanezumab: Heparin cofactor 2 deficiency
{: .text-alpha }

## One-Sentence Summary

Galcanezumab (Emgality) is an injectable monoclonal antibody originally used to prevent migraine.
The TxGNN model predicts it may be effective for **heparin cofactor 2 deficiency**, but there are **0 clinical trials** and **0 publications** supporting this direction.
The high prediction score is most likely a network-prediction artifact rather than a real therapeutic signal.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Heparin cofactor 2 deficiency |
| TxGNN Prediction Score | 0.9950 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for galcanezumab: "Galcanezumab-gnlm is a humanized monoclonal antibody that binds to calcitonin gene-related peptide (CGRP) ligand and blocks its binding to the receptor." ([DailyMed: Emgality (galcanezumab-gnlm) prescribing information, Eli Lilly and Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=33a147be-233a-40e8-a55e-e40936e28db0), label version 2026-06-05; accessed 2026-11-19.) Based on known information, galcanezumab is a humanized monoclonal antibody that neutralizes calcitonin gene-related peptide (CGRP), a key mediator in migraine. Its efficacy in migraine prevention is well established.

Heparin cofactor 2 deficiency is a hereditary coagulation-inhibitor disorder involving impaired regulation of thrombin. There is no plausible mechanistic link between CGRP blockade and thrombin regulation. The very high score (0.9950) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No trials or publications support the prediction.

Note that the same drug's prediction list also includes several other coagulation-related conditions (antithrombin deficiency type 2, factor V excess, thrombophilia, and others). These share the same lack of mechanistic support and look like a clustering artifact in the model.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN15919P | EMGALITY SOLUTION FOR INJECTION IN PRE-FILLED PEN 120 MG/ML | INJECTION, SOLUTION | Valid |
| SIN16063P | EMGALITY SOLUTION FOR INJECTION IN PRE-FILLED SYRINGE 100 MG/ML | INJECTION, SOLUTION | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient products from Eli Lilly and Company. The Quick Overview and the table above show the current number and status of HSA registrations. The registration data compiled for this report do not include the approved indication text.

<!-- review:begin sg-lic-20261201s-galcanezumab-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both licenses are valid single-ingredient products from Eli Lilly and Company." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-galcanezumab-1 -->

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical trials, no literature, and no plausible mechanistic link between CGRP neutralization and heparin cofactor 2 deficiency. Evidence is at L5 (model prediction only), so the drug should not be advanced for this indication.

**To proceed, the following is needed:**
- A credible mechanistic hypothesis connecting CGRP signalling to heparin cofactor 2 or thrombin regulation, supported by preclinical data
- Mechanism of action (MOA) data to be added to the drug record
- Package insert warnings and contraindications from the HSA, which are currently missing and block safety screening
- Review of other predictions for this drug. The prediction for **migraine with brainstem aura** has the strongest support, at evidence level L3. It is essentially an extension within the approved migraine indication rather than true repurposing, and it carries a glaucoma risk signal for CGRP inhibitors that warrants safety monitoring.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Emgality (galcanezumab-gnlm) prescribing information, Eli Lilly and Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=33a147be-233a-40e8-a55e-e40936e28db0) |
| 2026-12-01 | "Both licenses are valid single-ingredient products from Eli Lilly and Company." → The products in the table are single-ingredient products from Eli Lilly and Company. Th… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Cabotegravir
parent: Low Evidence (L5)
nav_order: 190
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-20
description: "Cabotegravir: predicted new indication Rheumatoid arthritis (evidence level L5). Approved use: HIV-1 infection"
monitor_inn: "Cabotegravir"
predicted_indications: ["rheumatoid arthritis", "sclerosing cholangitis", "bronchitis", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "severe nonproliferative diabetic retinopathy"]
---

# Cabotegravir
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

## Cabotegravir: From HIV-1 Infection (Antiretroviral Use) to Rheumatoid Arthritis
{: .text-alpha }

## One-Sentence Summary

Cabotegravir is an HIV-1 integrase strand transfer inhibitor, marketed in Singapore as oral tablets and long-acting injectable suspensions.
The TxGNN model predicts it may be effective for **rheumatoid arthritis**, but **no clinical trials and no publications** currently support this prediction.
The prediction rests on computational output alone, so it should be treated as a hypothesis only.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV-1 infection (antiretroviral; the approved indication text is not recorded in the Singapore licence data) |
| Predicted New Indication | Rheumatoid arthritis |
| TxGNN Prediction Score | 0.9945 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 3 of 3) |
| Number of Registrations | 3 (valid: 3) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for cabotegravir: "Cabotegravir is an HIV-1 antiretroviral drug. […] Cabotegravir inhibits HIV integrase by binding to the integrase active site and blocking the strand transfer step of retroviral deoxyribonucleic acid (DNA) integration that is essential for the HIV replication cycle. The mean 50% inhibitory concentration (IC 50 ) value of cabotegravir in a strand transfer assay using purified recombinant HIV-1 integrase was 3.0 nM." ([DailyMed: Vocabria (cabotegravir sodium) prescribing information, ViiV Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=66d450fb-cca4-476c-b0c7-c0730e3e4cf3), label version 2025-04-11; accessed 2026-11-19.) Cabotegravir is known as an HIV-1 integrase strand transfer inhibitor. It blocks viral DNA from integrating into the host genome, which is an antiviral mechanism.

Rheumatoid arthritis is driven by autoimmune inflammation involving pathways such as TNF, IL-6 and JAK-STAT signalling. No plausible link between integrase inhibition and these pathways has been established. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. No supporting trial, publication or mechanistic study was found.

Other top-ranked predictions are similarly unsupported. They include sclerosing cholangitis, bronchitis, severe nonproliferative diabetic retinopathy and colobomatous microphthalmia-rhizomelic dysplasia syndrome. All of them are L5 (model prediction only), with scores of 0.9903 to 0.9922, and all carry a Hold recommendation.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN16541P | VOCABRIA FILM-COATED TABLETS 30MG | TABLET, FILM COATED | Valid |
| SIN16542P | VOCABRIA PROLONGED-RELEASE SUSPENSION FOR INJECTION 600 MG/3 ML | INJECTION, SUSPENSION | Valid |
| SIN16543P | VOCABRIA PROLONGED-RELEASE SUSPENSION FOR INJECTION 400 MG/ 2 ML | INJECTION, SUSPENSION | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient products. The Quick Overview and the table above show the current number and status of HSA registrations. Available routes are oral and injectable.

<!-- review:begin sg-lic-20261201s-cabotegravir-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All three licences are valid single-ingredient products." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-cabotegravir-1 -->

## Safety Considerations

- **Drug Interactions**: Seven moderate-level interactions were identified, all with polyvalent-cation antacids and buffering agents:
  - Calcium carbonate
  - Aluminium hydroxide
  - Magnesium carbonate
  - Magnesium hydroxide
  - Magnesium oxide
  - Sodium bicarbonate
  - Sodium citrate

For other safety information, including warnings and contraindications, please refer to the package insert.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for rheumatoid arthritis is supported only by a computational score (L5). There are no clinical trials, no publications and no established mechanistic link to rheumatoid arthritis pathophysiology. Cabotegravir's antiviral mechanism gives no obvious reason to expect an effect on autoimmune joint inflammation.

**To proceed, the following is needed:**
- Mechanism of action data (DrugBank) and an analysis of any plausible link to rheumatoid arthritis pathways
- Package insert warnings and contraindications from the HSA website, to allow safety screening
- Preclinical or in vitro evidence (for example, effects on inflammatory signalling in relevant models)
- A literature and trial registry search specific to cabotegravir and rheumatoid arthritis
- Assessment of route compatibility. Long-acting injectable and oral forms are available, but the required route for rheumatoid arthritis has not been defined.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data for this drug is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Vocabria (cabotegravir sodium) prescribing information, ViiV Healthcare Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=66d450fb-cca4-476c-b0c7-c0730e3e4cf3) |
| 2026-12-01 | "All three licences are valid single-ingredient products." → The products in the table are single-ingredient products. The Quick Overview and the ta… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


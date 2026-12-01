---
layout: default
title: Abacavir
parent: Low Evidence (L5)
nav_order: 19
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-20
description: "Abacavir: predicted new indication Simian immunodeficiency virus infection (evidence level L5). Approved use: HIV infectious disease"
monitor_inn: "Abacavir"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
---

# Abacavir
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

## Abacavir: From HIV Infection / AIDS to Simian Immunodeficiency Virus Infection
{: .text-alpha }

## One-Sentence Summary

Abacavir is a nucleoside reverse transcriptase inhibitor (NRTI) originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **simian immunodeficiency virus (SIV) infection**, a virus that infects non-human primates.
Support is very thin: **0 clinical trials** and **1 publication**, an in vitro laboratory study.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease; AIDS |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9979 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 5 of 5) |
| Number of Registrations | 5 (valid: 5) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for abacavir and lamivudine (a combination product containing abacavir): "Abacavir and lamivudine is an antiretroviral agent with activity against HIV-1." ([DailyMed: abacavir and lamivudine prescribing information, Laurus Labs Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d12e80eb-906c-4932-bb03-b4060ba1d31c), label version 2026-09-18; accessed 2026-11-19.) Abacavir is known to be an NRTI active against HIV-1. It blocks the virus's reverse transcriptase, the enzyme the virus needs to copy its genetic material.

SIV is a close relative of HIV, a lentivirus with a similar reverse transcriptase. It is therefore biologically plausible that abacavir would also act against it, which is probably why the model gives such a high score.

SIV is a virus of non-human primates and is mainly used as an animal model for HIV research. It is not a human disease, so this prediction is better read as a research-model link than as a treatment opportunity for patients. There is no clinical development path for this indication.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [15040537](https://pubmed.ncbi.nlm.nih.gov/15040537/) | 2004 | In vitro susceptibility study | Antiviral Therapy | Tested the activity of 16 approved anti-HIV drugs and one experimental drug against HIV-2, SIV and SHIV strains in the laboratory, to inform treatment and post-exposure prophylaxis. |

This is indirect, preclinical evidence only. It does not show benefit in any living host.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN11098P | ZIAGEN TABLETS 300 mg | TABLET, FILM COATED | Valid |
| SIN16114P | ABACAR ABACAVIR TABLETS USP 300 MG | TABLET, FILM COATED | Valid |
| SIN13230P | Kivexa | TABLET | Valid |
| SIN15100P | TRIUMEQ FILM COATED TABLET 50mg/600mg/300mg | TABLET, FILM COATED | Valid |
| SIN15864P | ABALAM ABACAVIR SULFATE & LAMIVUDINE TABLETS 600/300 MG | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

The products in the table are oral tablets. The Quick Overview and the table above show the current number and status of HSA registrations.

<!-- review:begin sg-lic-20261201s-abacavir-1 -->

> **Review correction (2026-12-01)**: Originally stated: "All five registrations are currently valid, and all are oral tablets." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-abacavir-1 -->

---

## Safety Considerations

- **Disease associations flagged in the knowledge graph** (these come from a knowledge graph, not from package insert text): liver failure, liver disease, fatty liver disease, non-alcoholic steatohepatitis, kidney disease, pancreatitis, lactic acidosis, gallbladder disease, myopathy, myositis, dermatomyositis, neutropenia, agranulocytosis, anaemia, hypertriglyceridaemia, obesity and others.
- **Drug Interactions**: 93 interacting drugs were identified. Two are rated Moderate: **naltrexone** and **orlistat**. The rest, including metformin, morphine, omeprazole, pantoprazole, prednisone and vancomycin, have no severity grade in the source.

Please refer to the package insert for authoritative warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support is a 2004 laboratory study, with no clinical trials. SIV is an animal virus, so there is no realistic human development path for this indication.

**To proceed, the following is needed:**
- The package insert warnings and contraindications from the Singapore regulator, which are currently missing
- Detailed mechanism of action data
- A clear research purpose for this indication, such as use only as a preclinical model, since no clinical use is expected

**Note:** Among the other candidates compiled for abacavir, **congenital HIV** has far stronger support (a completed Phase 3 trial and several cohort studies). It is an extension of the already approved HIV use and may be a better focus for further evaluation.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: abacavir and lamivudine prescribing information, Laurus Labs Limited](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d12e80eb-906c-4932-bb03-b4060ba1d31c) |
| 2026-12-01 | "All five registrations are currently valid, and all are oral tablets." → The products in the table are oral tablets. The Quick Overview and the table above show… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


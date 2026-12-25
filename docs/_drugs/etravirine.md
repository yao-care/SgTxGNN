---
layout: default
title: Etravirine
parent: Low Evidence (L5)
nav_order: 411
evidence_level: L5
indication_count: 8
last_modified_at: 2026-11-20
description: "Etravirine: predicted new indication Simian immunodeficiency virus infection (evidence level L5). Approved use: HIV infectious disease"
monitor_inn: "Etravirine"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "fibroma of prostate", "Brenner tumor", "benign reproductive system neoplasm", "benign prostate phyllodes tumor", "obsolete familial combined hyperlipidemia"]
---

# Etravirine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **8** 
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

## Etravirine: From HIV Infection to Simian Immunodeficiency Virus Infection
{: .text-alpha }

## One-Sentence Summary

Etravirine is a non-nucleoside reverse transcriptase inhibitor (NNRTI), originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **simian immunodeficiency virus infection**, but there are **0 clinical trials** and only **1 indirect publication** (an in vitro HIV study) supporting this direction.
The prediction is best treated as a research question, not an actionable repurposing candidate.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease; AIDS (the Singapore licence text lists no approved indication) |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for etravirine: "Etravirine is an antiretroviral drug. […] Etravirine is an NNRTI of HIV-1. Etravirine binds directly to reverse transcriptase (RT) and blocks the RNA-dependent and DNA-dependent DNA polymerase activities by causing a disruption of the enzyme's catalytic site. Etravirine does not inhibit the human DNA polymerases α, β, and γ." ([DailyMed: Intelence (etravirine) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a9cbc29-9f15-4b24-8d86-206b82887f3d), label version 2023-08-15; accessed 2026-11-19.) Based on known information, etravirine is an NNRTI that inhibits HIV-1 reverse transcriptase, and its efficacy in HIV infection is established. Simian immunodeficiency virus (SIV) is a closely related lentivirus. The score for it comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

However, the mechanistic link is weak. SIV and HIV-2 are intrinsically resistant to most NNRTIs, so activity of etravirine against SIV is not expected from its class mechanism. The high TxGNN score most likely reflects network proximity to the HIV indication rather than a demonstrated pharmacological effect.

Also note that SIV infection is an animal (non-human primate) disease. Any value would be as a research model rather than a human therapeutic indication.

Other predictions in the top 10 are not better supported:
- **Feline acquired immunodeficiency syndrome** (score 0.9998): veterinary, no evidence, and NNRTI activity against FIV is generally poor.
- **AIDS related complex** and **congenital HIV**: these largely overlap with the existing HIV indication, so they are effectively on-label use rather than true repurposing. Evidence is observational or virologic only (Evidence Level L3).
- **Rare neurodevelopmental disorder, benign prostate and reproductive neoplasms, Brenner tumor, obsolete familial combined hyperlipidemia**: no plausible mechanism and no evidence. These scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26529558](https://pubmed.ncbi.nlm.nih.gov/26529558/) | 2015 | Preclinical (in vitro) | Molecular Pharmaceutics | Nanoparticle-based antiretroviral combinations for synergistic inhibition of cell-free and cell-cell HIV transmission. This concerns HIV, not SIV, so it is indirect evidence only. |

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN14535P | INTELENCE TABLET 200 MG | TABLET | Valid |

<!-- licenses:end -->

---

<!-- review:begin sg-lf-20261225-etravirine-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Etravirine contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | JOHNSON & JOHNSON INTERNATIONAL (SINGAPORE) PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-etravirine-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (not label text): chronic hepatitis C virus infection, hepatitis C virus infection, chronic hepatitis B virus infection, peripheral nervous system disease, and peripheral neuropathy.
- **Drug Interactions**: 100 interactions were identified in total. The list reviewed contains mostly Moderate-level entries and one Minor entry. Notable examples include:
  - Acid-suppressing drugs: omeprazole, rabeprazole, cimetidine, ranitidine (minor)
  - Corticosteroids: dexamethasone, betamethasone, hydrocortisone, triamcinolone
  - Antidiabetic drugs: pioglitazone, glimepiride, chlorpropamide, saxagliptin, linagliptin
  - Others: clarithromycin, metronidazole, aprepitant, eliglustat, dronabinol, naloxegol, naldemedine

Please refer to the package insert for the full warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests on network proximity to the HIV indication. There are no clinical trials and only one indirect in vitro HIV paper. SIV is intrinsically resistant to most NNRTIs, and it is a non-human disease outside the human repurposing scope.

**To proceed, the following is needed:**
- Mechanism of action data for etravirine
- Package insert warnings and contraindications from HSA (needed before any safety screening)
- Direct in vitro or animal data on etravirine activity against SIV
- A decision on whether a non-human indication is within the scope of this programme
- For HIV-related labels (AIDS related complex, congenital HIV), treat them as existing on-label use and assess them within the current HIV indication, with dedicated pregnancy safety data where relevant

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Intelence (etravirine) prescribing information, Janssen Products LP](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6a9cbc29-9f15-4b24-8d86-206b82887f3d) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


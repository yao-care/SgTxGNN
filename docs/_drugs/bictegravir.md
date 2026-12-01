---
layout: default
title: Bictegravir
parent: Low Evidence (L5)
nav_order: 158
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-20
description: "Bictegravir: predicted new indication Simian immunodeficiency virus infection (evidence level L5). Approved use: HIV infectious disease"
monitor_inn: "Bictegravir"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
---

# Bictegravir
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

## Bictegravir: From HIV Infection to Simian Immunodeficiency Virus Infection
{: .text-alpha }

## One-Sentence Summary

Bictegravir is an integrase inhibitor originally used to treat HIV infection and AIDS.
The TxGNN model predicts it may be effective for **simian immunodeficiency virus (SIV) infection**, but there are **no registered clinical trials** and only **3 publications** (in vitro, structural and animal-model work), so this is essentially a preclinical model of the already-approved HIV indication rather than a new human use.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | HIV infectious disease; AIDS (the Singapore licence record contains no indication text) |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of bictegravir as: Human immunodeficiency virus type 1 integrase inhibitor ([ChEMBL CHEMBL3989866 (bictegravir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3989866), CC BY-SA 3.0; accessed 2026-11-19.) Bictegravir is known to be an integrase strand transfer inhibitor (INSTI) used against HIV-1. SIV is a lentivirus closely related to HIV, and its integrase is structurally similar to the HIV enzyme.

Laboratory work shows that bictegravir is active against SIVmac239, including some INSTI-resistant variants. Structural studies of HIV and SIV integrase complexes support a shared inhibitor binding mode. This explains the very high prediction score.

However, SIV infection is a primate model of the approved HIV indication, not a distinct human disease. Its value lies in preclinical testing of antiviral strategies, not in expanding the human label. Other high-scoring predictions (feline AIDS and a rare neurodevelopmental disorder) lack a plausible integrase-based rationale and are likely TxGNN model (deep learning) artifacts.

## Clinical Trial Evidence

Currently no related clinical trials registered for SIV infection.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [28923862](https://pubmed.ncbi.nlm.nih.gov/28923862/) | 2017 | In vitro study | Antimicrob Agents Chemother | Antiviral activity of bictegravir and cabotegravir against INSTI-resistant SIVmac239 and HIV-1 |
| [39559349](https://pubmed.ncbi.nlm.nih.gov/39559349/) | 2024 | Preclinical animal model | Front Immunol | Dual-purpose humanized mouse model for testing antiviral strategies against both SIV and HIV |
| [32506843](https://pubmed.ncbi.nlm.nih.gov/32506843/) | 2021 | Review (structural biology) | FEBS J | HIV/SIV intasome structures clarify integrase inhibitor binding and viral escape mechanisms |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN15604P | BIKTARVY FILM-COATED TABLETS 50MG/200MG/25MG | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions**: 81 interactions were identified in total; the main ones are listed below.
  - **Major**: polyvalent cation-containing products, including aluminum hydroxide, magnesium salts (carbonate, chloride, citrate), magaldrate, calcium salts (acetate, carbonate, citrate, glubionate, gluconate, lactate, phosphate), iron, kaolin and attapulgite. These are generally expected to reduce integrase inhibitor absorption, so dose timing should be reviewed.
  - **Moderate**: aprepitant, clarithromycin, dexamethasone, eliglustat and glycerol phenylbutyrate.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
SIV infection is a veterinary/preclinical model of the approved HIV indication, so it offers little human repurposing value. Evidence is limited to in vitro, structural and animal-model work, with no clinical trials. Bictegravir's established use is HIV treatment; the Quick Overview shows its current HSA registration status.

<!-- review:begin sg-lic-20261201s-bictegravir-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Bictegravir is already marketed in Singapore for its original HIV use." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-bictegravir-1 -->

**To proceed, the following is needed:**
- Detailed mechanism-of-action data
- Package insert warnings and contraindications from the HSA record
- A defined human or translational research question; the more meaningful lead in this candidate list is perinatal HIV (pregnancy exposure cohort data, L3), which merits separate assessment

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL3989866 (bictegravir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3989866) |
| 2026-12-01 | "Bictegravir is already marketed in Singapore for its original HIV use." → Bictegravir's established use is HIV treatment; the Quick Overview shows its current HS… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


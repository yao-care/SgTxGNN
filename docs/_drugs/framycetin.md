---
layout: default
title: Framycetin
parent: Low Evidence (L5)
nav_order: 456
drugbank_id: DB00452
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-12
monitor_inn: "Framycetin"
predicted_indications: ["sclerosing cholangitis", "urinary tract infection (disease)", "congenital prothrombin deficiency", "gonococcal urethritis", "Ureaplasma urethritis", "uterine inflammatory disease", "xanthogranulomatous pyelonephritis"]
description: "Framycetin: predicted new indication Sclerosing cholangitis (evidence level L5). In Singapore: 1 HSA registration (1 valid)"
---

# Framycetin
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

## Framycetin: Sclerosing cholangitis
{: .text-alpha }

## One-Sentence Summary

Framycetin is an aminoglycoside antibiotic; in the HSA register data compiled for this report it appears in a topical ointment (PROCTOSEDYL OINTMENT), but the approved indication text is not available in those data.
The TxGNN model predicts it may be effective for **sclerosing cholangitis**, with a very high score, but **no clinical trials and no publications** currently support this direction.
This is a model prediction only (evidence level L5).

<!-- review:begin sg-lic-20261201s-framycetin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Framycetin is an aminoglycoside antibiotic marketed in Singapore as a topical ointment (PROCTOSEDYL OINTMENT), but the approved indication text is not available in the data compiled for this report." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-framycetin-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Sclerosing cholangitis |
| TxGNN Prediction Score | 0.9966 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Based on known information, framycetin is an aminoglycoside antibiotic with poor systemic absorption. Aminoglycosides generally act against Gram-negative bacteria, and mechanistically it may be applicable to conditions involving gut bacteria.

A gut-restricted antibacterial could theoretically influence the gut-liver axis. A comparable idea has been explored with oral vancomycin in primary sclerosing cholangitis. However, there is no framycetin-specific or aminoglycoside-specific data in this disease. The high TxGNN score is a computational prediction and should not be read as evidence of efficacy.

For context, the other top predictions are:

| Rank | Predicted Indication | Score | Plausibility |
|---|---|---|---|
| 2 | Urinary tract infection | 0.9942 | Plausible class activity; urinary exposure uncertain, nephrotoxicity concern |
| 3 | Congenital prothrombin deficiency | 0.9941 | No plausible mechanism; likely model artifact |
| 4 | Ureaplasma urethritis | 0.9928 | Weak; aminoglycosides have limited activity |
| 5 | Gonococcal urethritis | 0.9928 | Class-level rationale only |
| 6 | Uterine inflammatory disease | 0.9918 | Class-level plausibility only |
| 7 | Xanthogranulomatous pyelonephritis | 0.9918 | Nephrotoxicity concern; surgical management usual |

## Literature Evidence

No literature is available for the top predicted indication (sclerosing cholangitis).

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [13316238](https://pubmed.ncbi.nlm.nih.gov/13316238/) | 1956 | Other (historical clinical report, design unclear) | Bruxelles Medical | "Trial therapy with new antibiotic framycetin in pneumology"; no abstract available, so findings cannot be verified |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN01718P | PROCTOSEDYL OINTMENT | OINTMENT | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Class-related concerns (from the prediction rationales):** Systemic aminoglycoside use is limited by nephrotoxicity and ototoxicity. Oral aminoglycosides can alter gut flora and cause malabsorption.
- No drug-interaction records were found.

Please refer to the package insert for further safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction for sclerosing cholangitis rests on model output alone, with no clinical trials or literature, and the mechanistic argument is only by analogy to another gut-restricted antibiotic. The Singapore product is a topical ointment, so route compatibility with a hepatobiliary indication is unestablished.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from HSA (a blocking gap for safety screening)
- Approved indication text for the Singapore licence
- Mechanism of action data (for example, from DrugBank)
- Preclinical or clinical evidence for aminoglycosides in sclerosing cholangitis, and a route and exposure assessment (for example, oral gut-restricted versus topical)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Framycetin is an aminoglycoside antibiotic marketed in Singapore as a topical ointment …" → Framycetin is an aminoglycoside antibiotic; in the HSA register data compiled for this … | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


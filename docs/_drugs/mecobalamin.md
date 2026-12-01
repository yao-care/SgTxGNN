---
layout: default
title: Mecobalamin
parent: Low Evidence (L5)
nav_order: 639
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-12
description: "Mecobalamin: predicted new indication Sclerosing cholangitis (evidence level L5). Approved use: Not available"
monitor_inn: "Mecobalamin"
predicted_indications: ["sclerosing cholangitis", "multiple endocrine neoplasia", "bone Paget disease"]
---

# Mecobalamin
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

## Mecobalamin: From Unspecified Registered Indication to Sclerosing Cholangitis
{: .text-alpha }

## One-Sentence Summary

Mecobalamin (methylcobalamin, the coenzyme form of vitamin B12) appears in the HSA register data compiled for this report in single-ingredient products, but those data do not list an approved indication text.
The TxGNN model ranks **sclerosing cholangitis** as its top prediction, but this is a computational prediction only, with **0 clinical trials** and **0 publications** supporting it.
The only publication found for any of the top 10 predictions concerns colorectal cancer (a 1989 study of supportive care after rectal cancer surgery), and it does not address the sclerosing cholangitis prediction.

<!-- review:begin sg-lic-20261201s-mecobalamin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Mecobalamin (methylcobalamin, the coenzyme form of vitamin B12) is registered in Singapore in four single-ingredient products, but the data compiled for this report do not list an approved indication text." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-mecobalamin-1 -->

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not available (approved indication text is blank in all registrations) |
| Predicted New Indication | Sclerosing cholangitis |
| TxGNN Prediction Score | 0.9950 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 4 of 4) |
| Number of Registrations | 4 (valid: 4) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available. Based on known information, mecobalamin is the active coenzyme form of vitamin B12. It is widely used in peripheral neuropathy and B12-related conditions, but the data compiled for this report do not specify its registered indication.

No plausible mechanistic link between methylcobalamin and sclerosing cholangitis (a cholestatic, autoimmune-associated biliary disease) can be established from the available data. The high TxGNN score (0.9950) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. It should not be read as evidence of efficacy.

Other top-ranked predictions show the same pattern. Multiple endocrine neoplasia has no supporting data and no evident mechanism.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

For sclerosing cholangitis, currently no related literature is available.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2694825](https://pubmed.ncbi.nlm.nih.gov/2694825/) | 1989 | Clinical evaluation (likely uncontrolled or observational) | Hinyokika Kiyo (Acta Urologica Japonica) | In 17 patients after rectal cancer surgery, randomised to mecobalamin (500 µg i.m., 3 times weekly for 4 weeks) or no treatment (8 vs 9 patients), bladder function was assessed. This addresses postoperative micturition dysfunction (supportive care), not anti-tumour activity. |

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN06291P | METHYCOBAL TABLET 500 mcg | TABLET, SUGAR COATED | Valid |
| SIN06349P | METHYCOBAL INJECTION 500 mcg/ml | INJECTION | Valid |
| SIN10917P | NEUROMETHYN CAP. 500 mcg | CAPSULE | Valid |
| SIN16735P | MECONEURO CAPSULES 500 MCG | CAPSULE | Valid |

<!-- licenses:end -->

---

## Safety Considerations

- **Disease-level contraindication signals (from a knowledge graph, not label text)**: potassium deficiency disease, chronic atrophic gastritis, Leber hereditary optic neuropathy.
- **Drug Interactions**: 13 interactions were identified. Two are Moderate: **arsenic trioxide** and **chloramphenicol**. The other 11 are Minor, all acid-suppressing agents:
  - H2 blockers: famotidine, ranitidine, ranitidine bismuth citrate, cimetidine, nizatidine
  - Proton pump inhibitors: omeprazole, esomeprazole, lansoprazole, dexlansoprazole, pantoprazole, rabeprazole

Please refer to the package insert for warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The sclerosing cholangitis prediction rests only on a model score, with no clinical trials, no literature and no identifiable mechanistic link. Package insert safety information is also missing, which blocks progression to safety screening.

**To proceed, the following is needed:**
- HSA package insert warnings, contraindications and approved indications (download and parse the package insert PDFs)
- Mechanism of action data (for example from DrugBank)
- A systematic literature search for mecobalamin in sclerosing cholangitis and other cholestatic liver diseases
- Review of the knowledge-graph contraindication signals, especially chronic atrophic gastritis and Leber hereditary optic neuropathy
- Assessment of route compatibility (oral and injectable forms are available in Singapore) once a credible mechanistic rationale exists

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "Mecobalamin (methylcobalamin, the coenzyme form of vitamin B12) is registered in Singap…" → Mecobalamin (methylcobalamin, the coenzyme form of vitamin B12) appears in the HSA regi… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


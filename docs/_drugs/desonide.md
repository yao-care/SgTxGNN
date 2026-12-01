---
layout: default
title: Desonide
parent: Low Evidence (L5)
nav_order: 317
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
monitor_inn: "Desonide"
predicted_indications: ["polyp of vocal cord", "polyp of middle ear", "polyp of external auditory canal", "polyp of frontal sinus", "polyp of ureter", "polyp of vulva", "fibroepithelial polyp", "neoplastic polyp", "epulis", "uterine polyp"]
description: "Desonide: predicted new indication Polyp of vocal cord (evidence level L5). In Singapore: 2 HSA registrations (2 valid)"
---

# Desonide
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **10** 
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

## Desonide: Polyp of vocal cord
{: .text-alpha }

## One-Sentence Summary

Desonide is a low-potency topical corticosteroid, originally used for inflammatory and allergic conditions such as atopic and seborrheic dermatitis.
The TxGNN model predicts it may be effective for **polyp of vocal cord**, but **no clinical trials and no publications** currently support this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Polyp of vocal cord |
| TxGNN Prediction Score | 0.9991 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for desonide: "The mechanism of action of desonide is unknown." ([DailyMed: desonide prescribing information, Cintex Services, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a6192416-09b4-47fa-e053-2a95a90add96), label version 2020-07-31; accessed 2026-11-19.) Based on known information, desonide is a low-potency topical glucocorticoid with anti-inflammatory activity. Its efficacy in inflammatory skin disease is established, and mechanistically an anti-inflammatory effect could reduce swelling in inflammatory lesions.

The link to vocal cord polyps is weak, however. These lesions are mainly mechanical or related to voice trauma, and are typically managed by voice therapy or surgery. A topical dermatologic cream or lotion has no established route of delivery to the larynx. The prediction therefore rests only on the model score.

The other top predictions follow the same pattern, and all share the same limitations:

| Rank | Predicted Indication | Score | Evidence Level | Comment |
|------|------|------|------|------|
| 2 | Polyp of middle ear | 0.9991 | L5 | Corticosteroids are used in ear inflammation, but treatment is surgical or targets the underlying disease |
| 3 | Polyp of external auditory canal | 0.9991 | L5 | Skin-lined canal makes topical delivery plausible, but no evidence for effect on polyp tissue |
| 4 | Polyp of frontal sinus | 0.9991 | L5 | Class-level rationale from sinonasal polyposis, but desonide is not designed for sinus delivery |
| 5 | Polyp of ureter | 0.9990 | L5 | No plausible mechanism or delivery route |
| 6 | Polyp of vulva | 0.9990 | L5 | Topical delivery feasible, but these lesions are treated by excision |
| 7 | Fibroepithelial polyp | 0.9990 | L5 | Benign overgrowth treated by excision |
| 8 | Neoplastic polyp | 0.9990 | L5 | No known antineoplastic action; speculative |
| 9 | Epulis | 0.9990 | L5 | Product not formulated for oral mucosa |
| 10 | Uterine polyp | 0.9990 | L5 | No delivery route or known mechanism |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN08252P | DESOWEN CREAM 0.05% | CREAM | Valid |
| SIN08572P | DESOWEN LOTION 0.05% | LOTION | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient products from Laboratoires Galderma. The Quick Overview and the table above show the current number and status of HSA registrations. The available formulations are topical (cream and lotion).

<!-- review:begin sg-lic-20261201s-desonide-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Both licences are valid single-ingredient products from Laboratoires Galderma." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-desonide-1 -->

## Safety Considerations

- **Knowledge-graph contraindication signals** (from drug-disease associations, not label text): hypertension, congestive heart failure, epilepsy, liver disease, gallbladder disease, hyperglycaemia, measles, herpes simplex virus keratitis, urea cycle disorders (carbamoyl phosphate synthetase I deficiency, hyperargininemia, citrullinemia), and pituitary or growth hormone deficiency disorders (including hypopituitarism, hypogonadotropic hypogonadism and Kallmann syndrome). Many of these reflect systemic corticosteroid class effects and may be less relevant for low-potency topical use. They should be verified against the package insert.
- **Drug Interactions**: No interaction records were found.

Please refer to the package insert for further safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score, with no clinical trials or literature. There is also no plausible delivery route from a topical dermatologic product to the larynx. The same applies to the other top-ranked polyp predictions.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA, which are required before safety screening
- Detailed mechanism of action data (MOA)
- Route-of-administration compatibility assessment for the target site, and a clear rationale for why a corticosteroid would act on polyp tissue
- Any preclinical or clinical studies of desonide or related corticosteroids in polypoid lesions, to move beyond L5

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: desonide prescribing information, Cintex Services, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a6192416-09b4-47fa-e053-2a95a90add96) |
| 2026-12-01 | "Both licences are valid single-ingredient products from Laboratoires Galderma." → The products in the table are single-ingredient products from Laboratoires Galderma. Th… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Clindamycin
parent: Low Evidence (L5)
nav_order: 263
drugbank_id: DB01190
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-20
description: "Clindamycin: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). Approved use: Bacterial infections (streptococcal, staphylococcal, anaerobic), acne…"
monitor_inn: "Clindamycin"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "exposure keratitis", "non-human animal disease", "neurotrophic keratopathy", "epidemic keratoconjunctivitis", "postmenopausal atrophic vaginitis"]
---

# Clindamycin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **6** 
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

## Clindamycin: From Bacterial Infections and Acne to Punctate Epithelial Keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Clindamycin is a lincosamide antibiotic originally used for bacterial infections (streptococcal, staphylococcal, anaerobic and aspiration pneumonia), bacterial vaginosis and acne.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**,
but there are currently **no clinical trials** and **no publications** supporting this specific prediction, so it rests on model output alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Bacterial infections (streptococcal, staphylococcal, anaerobic), acne, bacterial vaginosis (the Singapore licence records contain no approved indication text) |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 17 of 17) |
| Number of Registrations | 17 (valid: 17) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

Clindamycin is an antibacterial lincosamide. It inhibits bacterial protein synthesis by binding the 50S ribosomal subunit. This description is based on general knowledge of the drug class. According to the Mechanism of Action section of the US FDA-approved prescribing information for clindamycin: "Clindamycin inhibits bacterial protein synthesis by binding to the 23S RNA of the 50S subunit of the ribosome. Clindamycin is bacteriostatic." ([DailyMed: Cleocin Hydrochloride (clindamycin hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=df9a2a41-b132-4f43-8940-b2d773b1369a), label version 2026-09-16; accessed 2026-11-19.)

Its established uses are against Gram-positive and anaerobic bacterial infections, acne and vaginal infections. Punctate epithelial keratoconjunctivitis is often viral or toxic/inflammatory in origin, so a direct antibacterial mechanism is not clearly relevant. The high score probably reflects network proximity to ocular surface infections rather than a validated mechanism.

For context, the other top-ranked predictions are mostly eye-surface conditions (exposure keratitis, neurotrophic keratopathy, epidemic keratoconjunctivitis and others). Only exposure keratitis has any related literature, and that literature concerns infectious keratitis, not clindamycin treatment of the predicted condition. The remaining predictions have no supporting evidence or a weak mechanistic rationale.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available for punctate epithelial keratoconjunctivitis.

## Singapore Market Information

The main ones are shown below. Approved indication text is not recorded for any of them.

<!-- review:begin sg-lic-20261106-clindamycin-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Seventeen valid single-ingredient licences are listed. The five main ones are shown below." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-clindamycin-1 -->

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN01502P | DALACIN C INJECTION 150 mg/ml | INJECTION | Valid |
| SIN02170P | DALACIN C CAPSULE 150 mg | CAPSULE | Valid |
| SIN07338P | DALACIN T LOTION 1% | LOTION | Valid |
| SIN07759P | TIDACT INJECTION 300mg/2ml | INJECTION | Valid |
| SIN09496P | DALACIN C CAPSULE 300 mg | CAPSULE | Valid |

Showing 5 of 17 HSA registrations.

<!-- licenses:end -->

Available forms across all licences are oral capsules, injections and solutions for injection, topical gels and lotions. No ophthalmic formulation is listed.

## Safety Considerations

**Contraindication signals from the knowledge graph (not label text):** liver failure, Crohn disease, inflammatory bowel disease, ulcerative colitis, *Clostridium difficile* colitis, diarrhoeal disease, perinatal necrotizing enterocolitis, atopic and exfoliative dermatitis, sunburn, and vulvovaginal candidiasis.

**Drug Interactions:** 100 interactions were found. Those graded Moderate include balsalazide, clarithromycin, picosulfuric acid, attapulgite and kaolin. Others are of unknown severity (for example amphotericin B, aspirin, amoxicillin, vancomycin, morphine, metformin and several proton pump inhibitors).

**Additional concern:** Clindamycin is a recognized risk factor for *C. difficile* infection, consistent with the contraindication signals above.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical trials or literature behind it (L5), and the mechanistic link is weak because the condition is usually viral or inflammatory rather than bacterial. There is also no ophthalmic clindamycin product in Singapore.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA (a blocking gap for safety screening)
- Detailed mechanism-of-action data
- Evidence that bacterial infection plays a role in punctate epithelial keratoconjunctivitis, or any clinical data on clindamycin in this condition
- An assessment of route and formulation feasibility, since only systemic and dermatological products are marketed
- A review of whether another prediction, such as exposure keratitis with secondary bacterial infection, is more tractable

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Seventeen valid single-ingredient licences are listed" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-20 | "Detailed mechanism-of-action data are not available in the data compiled for this report, so this description is based on general knowledge of the drug class" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Cleocin Hydrochloride (clindamycin hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=df9a2a41-b132-4f43-8940-b2d773b1369a) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


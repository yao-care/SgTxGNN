---
layout: default
title: Ivermectin
parent: Low Evidence (L5)
nav_order: 561
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
description: "Ivermectin: predicted new indication Vulvovaginal candidiasis (evidence level L5). Approved use: Strongyloidiasis, onchocerciasis"
monitor_inn: "Ivermectin"
predicted_indications: ["vulvovaginal candidiasis", "esophageal candidiasis", "anogenital human papillomavirus infection", "vulvovaginitis", "congenital candidiasis", "neonatal candidiasis", "candida glabrata", "postmenopausal atrophic vaginitis", "candidiasis, invasive"]
---

# Ivermectin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **9** 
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

## Ivermectin: From Strongyloidiasis and Onchocerciasis to Vulvovaginal Candidiasis
{: .text-alpha }

## One-Sentence Summary

Ivermectin is an antiparasitic drug, originally used to treat strongyloidiasis and onchocerciasis.
The TxGNN model predicts it may be effective for **vulvovaginal candidiasis**, with a very high score, but **0 clinical trials** and **0 publications** currently support this direction.
This is a model prediction only and is not backed by actual studies.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Strongyloidiasis, onchocerciasis |
| Predicted New Indication | Vulvovaginal candidiasis |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Clinical Pharmacology section of the US FDA-approved prescribing information for ivermectin: "In vitro studies using human liver microsomes and recombinant CYP450 enzymes have shown that ivermectin is primarily metabolized by CYP3A4." ([DailyMed: Stromectol (ivermectin) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=681888c9-af79-4b7d-ae80-c3f4f6f1effd), label version 2024-09-20; accessed 2026-11-19.) Based on general pharmacology, ivermectin acts on glutamate-gated chloride channels in invertebrates, which causes paralysis and death of parasites. Its efficacy in strongyloidiasis and onchocerciasis is well established.

Vulvovaginal candidiasis is a fungal infection. Fungal cells have no clear equivalent of the glutamate-gated chloride channel target, so no mechanistic link between ivermectin's known action and this condition can be confirmed. The high score (0.9995) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases (for example, other candidiasis-related diseases), not biological evidence of demonstrated antifungal activity.

The other top predictions are mostly related conditions (other forms of candidiasis, vulvovaginitis, vulvitis, anogenital HPV infection). None has clinical trials or supporting literature. Two of them have retrieved papers (esophageal candidiasis and congenital candidiasis), but these describe approved antiparasitic uses (strongyloidiasis and scabies) and are not evidence for antifungal use.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available for vulvovaginal candidiasis.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN15197P | SOOLANTRA CREAM 10MG/G | CREAM | Valid |

<!-- licenses:end -->

In the HSA register data compiled for this report, ivermectin appears as a single-ingredient topical cream. The oral formulations used for strongyloidiasis and onchocerciasis are not among the registrations in the data compiled for this report.

<!-- review:begin sg-lic-20261201s-ivermectin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Ivermectin is registered in Singapore as a single-ingredient topical cream." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-ivermectin-1 -->

---

## Safety Considerations

- **Contraindications (from knowledge graph, not label text)**: loiasis and filariasis are listed as disease contraindications for ivermectin.
- **Drug Interactions**: 100 interactions were identified. Examples of moderate-level interactions include:
  - Warfarin and dicoumarol (anticoagulants)
  - Clarithromycin and cobicistat (CYP3A4 inhibitors)
  - Aprepitant
  - Deferasirox
  - Fostamatinib
  - Ethanol
  - Radioactive iodide (I-123, I-131)
  - Abametapir (topical)

  Other interactions, such as with omeprazole, prednisone and heparin, have an unclassified severity level.
- **Special population note**: Use in neonates would need careful safety evaluation, because data in young infants are limited and blood-brain barrier function is immature.

Please refer to the package insert for warnings and other safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction rests only on a TxGNN model (deep learning) score. There are no clinical trials, no relevant publications, and no plausible mechanism, since fungal cells lack a clear target for ivermectin. The two papers that were retrieved concern antiparasitic uses and do not support the antifungal prediction.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from HSA (a blocking gap for safety screening)
- Mechanism of action data for ivermectin (for example, from DrugBank)
- In vitro antifungal activity data against *Candida* species, including *C. albicans* and *C. glabrata*
- Preclinical or early clinical studies in vulvovaginal candidiasis
- Assessment of route compatibility between the registered topical cream and the intended use
- Comparison against current antifungal standards of care (azoles and echinocandins)

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Stromectol (ivermectin) prescribing information, Merck Sharp & Dohme LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=681888c9-af79-4b7d-ae80-c3f4f6f1effd) |
| 2026-12-01 | "Ivermectin is registered in Singapore as a single-ingredient topical cream." → In the HSA register data compiled for this report, ivermectin appears as a single-ingre… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


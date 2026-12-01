---
layout: default
title: Thyrotropin Alfa
parent: Low Evidence (L5)
nav_order: 985
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
description: "Thyrotropin Alfa: predicted new indication Migraine disorder (evidence level L5). Approved use: Not stated in the Singapore licence record"
monitor_inn: "Thyrotropin alfa"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "Raynaud disease", "atrophoderma vermiculata", "ulerythema ophryogenesis", "pulmonary hypertension", "kyphoscoliotic heart disease", "postural orthostatic tachycardia syndrome", "hyperthyroidism"]
---

# Thyrotropin Alfa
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

## Thyrotropin alfa: From Thyroid Diagnostic/Adjunctive Use to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Thyrotropin alfa is a recombinant human thyroid-stimulating hormone (TSH), listed in the HSA register data compiled for this report as Thyrogen, and used in thyroid-related diagnostic and adjunctive settings.
The TxGNN model predicts it may be effective for **migraine disorder**, but there are currently **0 clinical trials** and **0 publications** supporting this direction. The prediction rests on the model score alone.

<!-- review:begin sg-lic-20261201s-thyrotropin_alfa-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Thyrotropin alfa is a recombinant human thyroid-stimulating hormone (TSH), marketed in Singapore as Thyrogen, and used in thyroid-related diagnostic and adjunctive settings." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-thyrotropin_alfa-1 -->

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the Singapore licence record |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9998 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for thyrotropin alfa: "Thyrotropin (TSH) is a pituitary hormone that stimulates the thyroid gland to produce thyroid hormone. Binding of thyrotropin alfa to TSH receptors on normal thyroid epithelial cells or on well-differentiated thyroid cancer tissue stimulates iodine uptake and organification, and synthesis and secretion of thyroglobulin (Tg), triiodothyronine (T3) and thyroxine (T4)." ([DailyMed: Thyrogen (thyrotropin alfa) prescribing information, Genzyme Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b52dfa36-f90b-4e19-9b5e-26db9d04df2b), label version 2023-02-24; accessed 2026-11-19.) Based on known pharmacology, thyrotropin alfa is a recombinant TSH that acts on the TSH receptor on thyroid follicular cells. Its established use is in thyroid cancer management, as a diagnostic and adjunctive agent, rather than in neurological disease.

No biological pathway connecting TSH receptor agonism to migraine is supported by the available data. The high score (0.9998, rank 514) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The related prediction migraine with brainstem aura (0.9998) comes from the same model and adds no independent support.

Other top-ranked predictions are similarly unsupported. Raynaud disease, pulmonary hypertension and postural orthostatic tachycardia syndrome have only indirect links through thyroid status. For hyperthyroidism, the direction is mechanistically contradictory, since stimulating the TSH receptor would increase thyroid hormone output. That prediction is better treated as a safety flag than a repurposing opportunity.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

Currently no related literature available.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13164P | Thyrogen 0.9 mg Powder for Solution for Injection | INJECTION, POWDER, FOR SOLUTION | Valid |

<!-- licenses:end -->

## Safety Considerations

**Drug Interactions**: 45 potential interactions were identified, all classified as Moderate. The main ones involve glucose-lowering agents, including:
- Sulfonylureas (glimepiride, glipizide, glyburide, chlorpropamide, acetohexamide)
- Metformin and acarbose
- DPP-4 inhibitors (alogliptin, saxagliptin)
- GLP-1 receptor agonists (albiglutide, dulaglutide, exenatide, semaglutide)
- SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin, ertugliflozin)
- Insulins (human insulin, insulin aspart)

Please refer to the package insert for further safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The migraine prediction is supported only by a TxGNN model (deep learning) score. There are no clinical trials, no publications, and no plausible mechanistic link between TSH receptor agonism and migraine pathophysiology. The evidence level is L5.

**To proceed, the following is needed:**
- Mechanism of action data (e.g. from DrugBank) and a credible biological rationale linking TSH receptor signalling to migraine
- Package insert warnings and contraindications from HSA, which are required for safety screening
- Preclinical or observational evidence supporting any neurological effect
- Confirmation of the approved indication text for SIN13164P
- A route and dosing feasibility assessment for a chronic neurological indication, since the product is an injectable used in intermittent diagnostic and adjunctive settings

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Thyrogen (thyrotropin alfa) prescribing information, Genzyme Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b52dfa36-f90b-4e19-9b5e-26db9d04df2b) |
| 2026-12-01 | "Thyrotropin alfa is a recombinant human thyroid-stimulating hormone (TSH), marketed in …" → Thyrotropin alfa is a recombinant human thyroid-stimulating hormone (TSH), listed in th… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Alfuzosin Hcl
parent: Low Evidence (L5)
nav_order: 62
evidence_level: L5
indication_count: 10
drugbank_id: DB00346
monitor_inn: "Alfuzosin"
predicted_indications: ["Ambras type hypertrichosis universalis congenita", "hypertrichosis (disease)", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "familial isolated trichomegaly", "allergic urticaria", "persistent fetal circulation syndrome", "hypotrichosis simplex of the scalp", "congenital hypotrichosis milia"]
last_modified_at: 2026-12-22
description: "Alfuzosin Hcl: predicted new indication Ambras type hypertrichosis universalis congenita (evidence level L5). In Singapore: 3 HSA registrations (3 valid)"
---

# Alfuzosin Hcl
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

## Alfuzosin Hcl: Ambras type hypertrichosis universalis congenita
{: .text-alpha }

## One-Sentence Summary

Alfuzosin HCL is a pharmaceutical compound; however, this Evidence Pack contains **no original indication data**, **no TxGNN-predicted new indications**, and **no safety information**.
Without predicted indications or mechanism data, a standard repurposing evaluation cannot be completed at this stage.
**All core inputs are missing — a Hold decision is mandatory until data collection is complete.**

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Ambras type hypertrichosis universalis congenita |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 (no studies; no model prediction output) |
| Singapore Market Status | Marketed (valid licences: 3 of 3) |
| Number of Registrations | 3 (valid: 3) |
| Recommended Decision | **Hold** |

---

## Why a Full Assessment Cannot Be Completed

This Evidence Pack is missing all three inputs required to complete a repurposing analysis:

1. **No mechanism of action (MOA) data.** The DrugBank query returned a result (`result_count: 1`), but no MOA was extracted. This blocks the mechanistic rationale section entirely.

2. **No predicted indications.** The `predicted_indications` array is empty, meaning TxGNN did not produce — or did not successfully populate — any repurposing candidates for Alfuzosin HCL in this run. Without a target indication, the clinical trial evidence, literature evidence, and prediction rationale sections cannot be written.

According to the Mechanism of Action section of the US FDA-approved prescribing information for alfuzosin hcl: "Alfuzosin is a selective antagonist of post-synaptic alpha 1 -adrenoreceptors, which are located in the prostate, bladder base, bladder neck, prostatic capsule, and prostatic urethra." ([DailyMed: Uroxatral (alfuzosin hcl) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9fc7f119-f36b-44cf-945d-940160f3afe3), label version 2024-12-05; accessed 2026-12-22.) Based on its INN suffix (`-zosin`), Alfuzosin likely belongs to the alpha-1 adrenergic receptor blocker class — but **this must be verified from DrugBank before being used in any evaluation**.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN11579P | XATRAL XL TABLET 10 mg | TABLET | Valid |
| SIN13984P | RANFUZOSIN MODIFIED RELEASE TABLETS 10MG | TABLET, EXTENDED RELEASE | Valid |
| SIN15512P | APO-ALFUZOSIN PROLONGED RELEASE TABLET 10mg | TABLET, EXTENDED RELEASE | Valid |

<!-- licenses:end -->

Alfuzosin HCL has **zero HSA registrations** in Singapore and is listed as **not marketed**. There are no authorisation records to display.

---

## Safety Considerations

Please refer to the package insert for safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The Evidence Pack is missing predicted indications, approved indications, mechanism of action, and all safety data — the minimum viable inputs for a repurposing evaluation are not present, and proceeding would produce a report with no evidential basis.

**To proceed, the following is needed:**

- **Re-run TxGNN prediction** for Alfuzosin HCL and confirm that `predicted_indications` is populated before generating the next report version
- **Retrieve DrugBank record** — the query log shows a successful hit (`result_count: 1`); extract `drugbank_id`, MOA, drug categories, and toxicity data
- **Confirm original approved indication(s)** — check TFDA, EMA, or FDA label for the registered indication (likely benign prostatic hyperplasia based on drug class, but must be verified)
- **Retrieve safety information** — download and parse the prescribing information PDF to extract warnings, contraindications, and drug-drug interactions
- **Verify Singapore HSA status** — confirm whether the drug is intentionally absent from the Singapore market or whether the query failed to match the correct entry (consider searching by brand name or partial INN)

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-22 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Uroxatral (alfuzosin hcl) prescribing information, Advanz Pharma (US) Corp.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=9fc7f119-f36b-44cf-945d-940160f3afe3) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


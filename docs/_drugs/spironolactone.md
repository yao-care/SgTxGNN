---
layout: default
title: Spironolactone
parent: Low Evidence (L5)
nav_order: 935
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-20
monitor_inn: "Spironolactone"
predicted_indications: ["hypotrichosis simplex of the scalp", "congenital hypotrichosis milia"]
description: "Spironolactone: predicted new indication Hypotrichosis simplex of the scalp (evidence level L5). In Singapore: 7 HSA registrations (7 valid)"
---

# Spironolactone
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **2** 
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

## Spironolactone: Hypotrichosis simplex of the scalp
{: .text-alpha }

## One-Sentence Summary

Spironolactone is an aldosterone-blocking diuretic, originally used for hypertension, heart failure and aldosterone-excess conditions such as primary aldosteronism.
The TxGNN model predicts it may be effective for **hypotrichosis simplex of the scalp**, a hereditary hair-loss disorder.
There are currently **0 clinical trials** and **0 publications** for this specific indication, so the prediction rests on the model score alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hypotrichosis simplex of the scalp |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 7 of 7) |
| Number of Registrations | 7 (valid: 7) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for spironolactone: "Spironolactone and its active metabolites are specific pharmacologic antagonists of aldosterone, acting primarily through competitive binding of receptors at the aldosterone-dependent sodium-potassium exchange site in the distal convoluted renal tubule. Spironolactone causes increased amounts of sodium and water to be excreted, while potassium is retained." ([DailyMed: Aldactone (spironolactone) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0fed2822-3a03-4b64-9857-c682fcd462bc), label version 2025-11-28; accessed 2026-11-19.) Spironolactone is known to block the mineralocorticoid (aldosterone) receptor, which explains its use in hypertension and heart failure. It also has anti-androgenic activity, meaning it blocks the androgen receptor and reduces androgen synthesis. This is the most plausible link to hair loss, because it is the basis for using spironolactone in androgen-driven hair loss such as female pattern hair loss.

The mechanistic fit for this particular prediction is **weak**. Hypotrichosis simplex is a hereditary disorder linked to gene variants (for example CDSN, APCDD1 and RPL21), not to androgen activity. It should be treated as a hypothesis, not a finding.

It has a completed Phase 2 trial (NCT00175617, n=40) comparing spironolactone with topical minoxidil in female pattern hair loss, although no results were provided. That is a better-grounded direction than the top-ranked prediction.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

Currently no related literature available.

---

## Singapore Market Information

The registrations are for single-ingredient oral spironolactone products; the Quick Overview and the table above show their current number and status. The licence records contain no approved indication text. The five listed below are a selection of the seven.

<!-- review:begin sg-lic-20261201s-spironolactone-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Seven oral spironolactone products hold valid single-ingredient licences in Singapore, and none are cancelled." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-spironolactone-1 -->

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN00664P | URACTONUM TABLET 25 mg | TABLET | Valid |
| SIN02153P | SPIROLON 25 TABLET 25 mg | TABLET, FILM COATED | Valid |
| SIN02168P | SPIROLON 100 TABLET 100 mg | TABLET, FILM COATED | Valid |
| SIN02222P | ALDACTONE TABLET 25 mg | TABLET | Valid |
| SIN16709P | SPIRIDON TABLETS 100MG | TABLET | Valid |

Showing 5 of 7 HSA registrations.

<!-- licenses:end -->

---

## Safety Considerations

- **Contraindications flagged in the knowledge graph** (these come from drug-disease relationship data, not from package insert text): kidney disease, anuria, potassium deficiency, diabetes mellitus, diabetic ketoacidosis, gout, hyperuricaemia, hepatic coma and hepatic encephalopathy, pancreatitis, systemic lupus erythematosus, hyperparathyroidism, hypercalcaemia, nephrocalcinosis, phosphorus metabolism disease, osteitis fibrosa, neonatal jaundice, and pyoureter.
- **Drug interactions:** 100 interactions were found; the first 20 were reviewed. The only **Major** one among them is **loperamide**. Moderate interactions include:
  - corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide)
  - metformin
  - SGLT2 inhibitors (canagliflozin, dapagliflozin, empagliflozin, ertugliflozin)
  - exenatide
  - bupropion
  - morphine

Please refer to the package insert for the official warnings and contraindications.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no supporting trials or literature, and the mechanism is a poor fit for a hereditary, non-androgen-driven hair disorder.

**To proceed, the following is needed:**
- Detailed mechanism of action data
- Package insert warnings and contraindications for Singapore-registered products
- A safety plan covering potassium and kidney function monitoring and key drug interactions, especially in women of childbearing potential given the anti-androgenic effects

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Aldactone (spironolactone) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=0fed2822-3a03-4b64-9857-c682fcd462bc) |
| 2026-12-01 | "Seven oral spironolactone products hold valid single-ingredient licences in Singapore, …" → The registrations are for single-ingredient oral spironolactone products; the Quick Ove… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


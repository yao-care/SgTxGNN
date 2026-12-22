---
layout: default
title: Alverine Citrate
parent: Low Evidence (L5)
nav_order: 74
evidence_level: L5
indication_count: 9
drugbank_id: DB01616
monitor_inn: "Alverine"
predicted_indications: ["dysthymic disorder", "neurotic disorder", "anxiety disorder", "migraine disorder", "neurotic depression", "melancholia", "benign paroxysmal torticollis of infancy", "agoraphobia", "congenital isolated adrenocorticotropic hormone deficiency (disease)"]
last_modified_at: 2026-12-22
description: "Alverine Citrate: predicted new indication Dysthymic disorder (evidence level L5). Approved use: Not recorded in the local data"
---

# Alverine Citrate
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

## Alverine Citrate: Dysthymic disorder
{: .text-alpha }

## One-Sentence Summary

Alverine Citrate is an antispasmodic smooth muscle relaxant commonly used for irritable bowel syndrome (IBS) and gastrointestinal spasms.

---

## Quick Overview

| Item | Content |
|------|---------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Dysthymic disorder |
| TxGNN Prediction Score | 0.9983 |
| Evidence Level | L5 — Model prediction not yet generated |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | **Hold** |

---

## Why is This Prediction Reasonable?

Currently, detailed mechanism of action data is not available for Alverine Citrate in this Evidence Pack. Based on known pharmacological literature, Alverine Citrate is a selective smooth muscle relaxant belonging to the antispasmodic class. Its efficacy in gastrointestinal conditions (particularly IBS and intestinal colic) has been established in clinical practice.

Without a completed TxGNN prediction run, no new indication has been identified. The DrugBank query returned one result (query log ID 2), suggesting the compound exists in the DrugBank database — however, the DrugBank ID was not captured in this Evidence Pack. Completing the DrugBank ID lookup would be the critical first step to enable TxGNN graph traversal and generate repurposing candidates.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN16773P | ALVERSIME SOFT CAPSULES | CAPSULE | Valid |
| SIN17214P | ALMET CAPSULES | CAPSULE, LIQUID FILLED | Valid |

<!-- licenses:end -->


---

## Safety Considerations

Please refer to the package insert for safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN repurposing pipeline has not been executed for Alverine Citrate, yielding zero predicted indications. Without a DrugBank ID, mechanism of action data, or safety profile, no evidence-based repurposing assessment is possible at this stage.

**To proceed, the following is needed:**

- **[Blocking]** Retrieve the DrugBank ID from the DrugBank API (query log confirms the compound exists — ID capture failed)
- **[Blocking]** Download and parse the package insert (PI) from Singapore HSA or equivalent regional authority to obtain warnings and contraindications
- **[High]** Extract mechanism of action (MOA) from DrugBank once the ID is confirmed
- **[Medium]** Verify Singapore market status — confirm whether Alverine Citrate is sold under a combination product or under a different INN that may carry its own registration
- **[Medium]** Run ClinicalTrials.gov and PubMed collectors after TxGNN candidates are generated to populate evidence tables
## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


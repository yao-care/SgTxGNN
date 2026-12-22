---
layout: default
title: Distigmine
parent: Low Evidence (L5)
nav_order: 340
drugbank_id: DB13694
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-20
monitor_inn: "Distigmine"
predicted_indications: ["autoimmune disease of peripheral nervous system", "disease of receptor activity", "hypersplenism (disease)", "atypical hemolytic-uremic syndrome with B factor anomaly", "fetal akinesia deformation sequence", "congenital myasthenic syndrome with tubular aggregates", "myasthenia, congenital, refractory to acetylcholinesterase inhibitors"]
description: "Distigmine: predicted new indication Autoimmune disease of peripheral nervous system (evidence level L5). In Singapore: 1 HSA registration (1 valid)"
---

# Distigmine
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

## Distigmine: Autoimmune disease of peripheral nervous system
{: .text-alpha }

## One-Sentence Summary

Distigmine is a long-acting cholinesterase inhibitor, originally used to treat myasthenia gravis and related neuromuscular junction disorders.
but there are currently **0 clinical trials** and **0 publications** supporting this specific prediction, so it rests on model prediction alone.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Autoimmune disease of peripheral nervous system |
| TxGNN Prediction Score | 1.0000 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of distigmine as: Acetylcholinesterase inhibitor ([ChEMBL CHEMBL1199307 (distigmine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1199307), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, distigmine is a long-acting acetylcholinesterase inhibitor. Its efficacy in myasthenia gravis is established, and mechanistically it may be applicable to this subtype. By slowing the breakdown of acetylcholine, it enhances cholinergic transmission at the neuromuscular junction.

Myasthenia gravis with thymus hyperplasia is a variant of the already approved indication. The underlying problem, reduced functional acetylcholine receptors at the neuromuscular junction, is the same, so symptomatic cholinesterase inhibition is plausible.

It is not independent clinical evidence for this subtype.

### Other Predictions Reviewed

| Rank | Predicted Indication | Score | Assessment |
|------|------|------|------|
| 4 | Autoimmune disease of peripheral nervous system | 1.0000 | Broad category; only the myasthenia-like portion has a mechanistic link |
| 5 | Disease of receptor activity | 1.0000 | Non-specific term; one preclinical paper points to detrusor underactivity (bladder) as a research question |
| 6 | Hypersplenism | 0.9996 | No clear mechanistic link; likely a TxGNN model (deep learning) artifact |
| 7 | Atypical haemolytic-uraemic syndrome with B factor anomaly | 0.9996 | Complement-mediated; no plausible link, likely spurious |
| 8 | Fetal akinesia deformation sequence | 0.9994 | Tenuous link via neuromuscular dysfunction; fetal exposure raises safety concerns |
| 9 | Congenital myasthenic syndrome with tubular aggregates | 0.9967 | Response to cholinesterase inhibitors is variable by subtype |
| 10 | Congenital myasthenia refractory to acetylcholinesterase inhibitors | 0.9967 | By definition refractory, and some subtypes may worsen; the score is not credible |

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

One paper was found for a lower-ranked prediction (rank 5, "disease of receptor activity"):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [20410601](https://pubmed.ncbi.nlm.nih.gov/20410601/) | 2010 | Preclinical (receptor binding study) | Biological & Pharmaceutical Bulletin | Distigmine binds directly to muscarinic and nicotinic receptors in radioreceptor assays. Its inhibition of blood acetylcholinesterase was weaker than neostigmine. Studied in the context of detrusor underactivity. |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN02915P | UBRETID TABLET 5 mg | TABLET | Valid |

<!-- licenses:end -->

## Safety Considerations

Please refer to the package insert for safety information.

No drug interaction records were found in the data compiled for this report. Two cautions arise from the prediction review:
- Neonatal and fetal use: pediatric, neonatal and fetal safety and dosing for distigmine are undocumented.
- Congenital myasthenic syndromes: some subtypes (e.g., slow-channel syndrome, DOK7) can be worsened by cholinesterase inhibitors.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction is a subtype of an indication distigmine already treats, so it is mechanistically plausible. Several lower-ranked predictions (hypersplenism, atypical haemolytic-uraemic syndrome) have no plausible mechanism.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from HSA (a blocking gap for safety screening)
- Mechanism of action data from DrugBank
- The approved indication text for the Singapore licence, to confirm how far the current label already covers myasthenia gravis subtypes
- A targeted literature and trial search on distigmine in thymic hyperplasia-associated myasthenia gravis
- Dosing and safety data for neonatal or paediatric use before considering those predictions
- Optional research question: distigmine in detrusor underactivity, supported by the 2010 receptor-binding study

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1199307 (distigmine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1199307) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


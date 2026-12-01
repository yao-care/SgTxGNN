---
layout: default
title: Sulpiride
parent: Low Evidence (L5)
nav_order: 943
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
description: "Sulpiride: predicted new indication Retinal dystrophy with or without extraocular anomalies (evidence level L5). Approved use: Schizophrenia"
monitor_inn: "Sulpiride"
predicted_indications: ["retinal dystrophy with or without extraocular anomalies", "hydranencephaly (disease)", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "Charcot-Marie-Tooth disease, demyelinating, type 1G", "myopia X-linked", "congenital disorder of glycosylation with defective fucosylation", "myopia 26, X-linked, female-limited", "syndromic myopia", "atypical glycine encephalopathy"]
---

# Sulpiride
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

## Sulpiride: From Schizophrenia to Retinal Dystrophy with or without Extraocular Anomalies
{: .text-alpha }

## One-Sentence Summary

Sulpiride is a selective dopamine D2/D3 receptor antagonist, originally used to treat schizophrenia.
The TxGNN model predicts it may be effective for **retinal dystrophy with or without extraocular anomalies**,
but **no clinical trials** and only **2 preclinical publications** (rat retina studies) currently support this direction, so it should be treated as a research question rather than a treatment candidate.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Schizophrenia (the Singapore licence record lists no indication text) |
| Predicted New Indication | Retinal dystrophy with or without extraocular anomalies |
| TxGNN Prediction Score | 0.9995 |
| Evidence Level | L5 (preclinical only) |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of sulpiride as: Dopamine D2 receptor antagonist ([ChEMBL CHEMBL26 (sulpiride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL26), CC BY-SA 3.0; accessed 2026-11-19.) Pharmacology data show that sulpiride is selective for the dopamine D2 and D3 receptors and has low affinity for D4. It also has recorded interactions with carbonic anhydrases (CA1, CA7, CA12).

The link to retinal disease is indirect. In animal models of retinitis pigmentosa, the retinal dopamine system appears to be dysfunctional. In the P23H rat model, D2-like antagonists, including sulpiride, appeared to improve the light responses of retinal ganglion cells. They did this by increasing light sensitivity and converting abnormal long-latency ON-center cells into OFF-center cells.

This gives mechanism-level plausibility only. These studies did not test sulpiride as a treatment for inherited retinal dystrophy. Altered dopaminergic signalling in the retina is not evidence that the disease itself is modified. The very high TxGNN score is a computational prediction and cannot replace clinical evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [27788033](https://pubmed.ncbi.nlm.nih.gov/27788033/) | 2016 | Preclinical (animal/ex vivo electrophysiology) | J Ocul Pharmacol Ther | Tested haloperidol and clozapine on retinal ganglion cell visual responses in a rat model of retinitis pigmentosa. Earlier work showed that the D2 antagonists sulpiride and eticlopride appeared to improve responses in this model. |
| [26717015](https://pubmed.ncbi.nlm.nih.gov/26717015/) | 2015 | Preclinical (animal/ex vivo electrophysiology) | PLoS One | Examined D2-like receptor antagonists on retinal ganglion cell light responses in wild-type and P23H rat retinas, a retinitis pigmentosa model with dysfunctional dopaminergic signalling. |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN09937P | DEVODIL 200 TABLET 200 mg | TABLET | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Drug Interactions / Pharmacological Targets**: The interaction query returned 5 entries. These are pharmacological target interactions rather than drug–drug interactions, with no severity level assigned: dopamine D2 receptor, dopamine D3 receptor, and carbonic anhydrases 1, 7 and 12.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only support is two preclinical rat electrophysiology studies and a high model score. There are no clinical trials, and the studies did not test sulpiride as a disease-modifying treatment for inherited retinal dystrophy. The remaining nine predicted indications (for example hydranencephaly, Charcot-Marie-Tooth type 1G and X-linked myopia) have no supporting trials or literature and no plausible mechanistic link. Several myopia predictions may even point in the unfavourable direction, since D2 antagonism is not the protective direction for eye growth.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from HSA (currently missing and blocking safety screening)
- Detailed mechanism of action data
- Preclinical studies testing sulpiride directly in inherited retinal dystrophy models, with functional and structural outcomes
- Assessment of whether systemic dosing is feasible, or whether an ocular route would be needed (route compatibility has not been assessed; the local product in the HSA data is an oral tablet)
- A safety review for long-term use in the target population, since sulpiride is an antipsychotic

<!-- review:begin sg-lic-20261201s-sulpiride-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Assessment of whether systemic dosing is feasible, or whether an ocular route would be needed (route compatibility has not been assessed; only an oral tablet is registered in Singapore)" Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-sulpiride-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL26 (sulpiride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL26) |
| 2026-12-01 | "- Assessment of whether systemic dosing is feasible, or whether an ocular route would b…" → - Assessment of whether systemic dosing is feasible, or whether an ocular route would b… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Imatinib Base
parent: Low Evidence (L5)
nav_order: 565
evidence_level: L5
indication_count: 10
drugbank_id: DB00619
monitor_inn: "Imatinib"
predicted_indications: ["heart fibrosarcoma", "fibroblastic neoplasm", "conventional fibrosarcoma", "kidney fibrosarcoma", "low grade fibromyxoid sarcoma", "liposarcoma", "liver fibrosarcoma", "autosomal recessive familial Mediterranean fever", "ovarian myxoid liposarcoma", "familial rhabdoid tumor"]
last_modified_at: 2026-12-22
description: "Imatinib Base: predicted new indication Heart fibrosarcoma (evidence level L5). In Singapore: 16 HSA registrations (16 valid)"
---

# Imatinib Base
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

## Imatinib Base: Heart fibrosarcoma
{: .text-alpha }

## One-Sentence Summary

Imatinib base is a tyrosine kinase inhibitor that is registered in Singapore in multiple generic and brand products.
The TxGNN model predicts it may be effective for **heart fibrosarcoma**.
Evidence for this specific disease is very thin: **0 clinical trials** and **1 publication** (a 2008 commentary describing the evidence for new imatinib indications as not robust) are linked to it.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Heart fibrosarcoma |
| TxGNN Prediction Score | 0.9994 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 16 of 16) |
| Number of Registrations | 16 (valid: 16) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for imatinib base: "Imatinib mesylate is a protein-tyrosine kinase inhibitor that inhibits the BCR-ABL tyrosine kinase, the constitutive abnormal tyrosine kinase created by the Philadelphia chromosome abnormality in CML. Imatinib inhibits proliferation and induces apoptosis in BCR-ABL positive cell lines as well as fresh leukemic cells from Philadelphia chromosome positive chronic myeloid leukemia." ([DailyMed: Gleevec (imatinib mesylate) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=211ef2da-2868-4a77-8055-1cb2cd78e24b), label version 2026-12-08; accessed 2026-12-22.) Imatinib is generally known to inhibit the PDGFR, KIT and ABL kinases, which gives a plausible rationale for tumours driven by PDGF signalling, such as spindle cell tumours.

However, no cardiac-specific data exist. The only linked paper is a 2008 commentary on new imatinib indications, and it explicitly describes the evidence as not robust. The very high TxGNN score (0.9994) reflects the disease's proximity to other fibrosarcoma-type entities in the model's network. It is not a sign of clinical support.

Because no study directly addresses heart fibrosarcoma, the evidence level is L5 (model prediction only).

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [18623899](https://pubmed.ncbi.nlm.nih.gov/18623899/) | 2008 | Review | Prescrire international | Commentary on imatinib's expanded indications over the years, concluding that the evidence for the new indications is not robust. It does not address heart fibrosarcoma. |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13279P | Glivec Film Coated Tablet 100mg | TABLET, FILM COATED | Valid |
| SIN13280P | Glivec Film Coated Tablet 400mg | TABLET, FILM COATED | Valid |
| SIN15107P | IMATINIB-AFT CAPSULES 100MG | CAPSULE | Valid |
| SIN15108P | IMATINIB-AFT CAPSULES 400MG | CAPSULE | Valid |
| SIN15306P | VEENAT FILM COATED TABLETS 400 mg | TABLET, FILM COATED | Valid |

Showing 5 of 16 HSA registrations.

<!-- licenses:end -->

Sixteen single-ingredient licences are currently valid; the five above are shown as examples. The approved indication text is not recorded in the local data.

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Targeted therapy (tyrosine kinase inhibitor) |
| Myelosuppression Risk | Please refer to the package insert warnings and precautions |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Please refer to the package insert warnings and precautions (typically blood counts, liver and renal function) |
| Handling Protection | Please refer to the package insert warnings and precautions |

## Safety Considerations

Please refer to the package insert for safety information. No warnings, contraindications or drug interaction records were available in the data compiled for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
No clinical trial or study directly addresses heart fibrosarcoma, and the only linked paper explicitly calls the evidence for new imatinib indications not robust. The high model score is not clinical support, so the prediction remains a hypothesis only.

**To proceed, the following is needed:**
- Case reports, case series or preclinical data specific to cardiac fibrosarcoma or cardiac sarcoma
- Molecular profiling of the tumour (for example PDGFB rearrangement or KIT/PDGFR activation) to confirm an imatinib-sensitive driver
- Detailed mechanism of action data
- Package insert warnings, contraindications and interaction data from the HSA label for safety screening

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-22 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Gleevec (imatinib mesylate) prescribing information, Novartis Pharmaceuticals Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=211ef2da-2868-4a77-8055-1cb2cd78e24b) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


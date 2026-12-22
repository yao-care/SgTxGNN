---
layout: default
title: Procaine Hcl
parent: Medium Evidence (L3-L4)
nav_order: 918
evidence_level: L4
indication_count: 10
drugbank_id: DB00721
monitor_inn: "Procaine"
predicted_indications: ["methemoglobinemia", "methemoglobinemia, alpha type", "Tourette syndrome", "anaphylaxis", "methemoglobin reductase deficiency", "hyperthyroidism", "fibromyalgia", "tendinitis", "myositis fibrosa", "idiopathic granulomatous myositis"]
last_modified_at: 2026-12-22
description: "Procaine Hcl: predicted new indication Methemoglobinemia (evidence level L4). In Singapore: 1 HSA registration (1 valid)"
---

# Procaine Hcl
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **10** 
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

## Procaine Hcl: Methemoglobinemia
{: .text-alpha }

## One-Sentence Summary

Procaine HCl is an ester-type local anesthetic, and its approved indication is not recorded in the local data. The TxGNN model gives **methemoglobinemia** a prediction score of **0.9950**. The published literature describes procaine as a *cause* of methemoglobinemia, not a treatment, and there are **no registered clinical trials** and **5 publications**, all case reports or observational reports. This prediction is best read as a safety signal, not a repurposing opportunity.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Methemoglobinemia |
| TxGNN Prediction Score | 0.9950 |
| Evidence Level | L4 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of procaine hcl as: Sodium channel alpha subunit blocker ([ChEMBL CHEMBL1200841 (procaine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200841), CC BY-SA 3.0; accessed 2026-12-22.) Procaine is a local anesthetic of the ester type, and local anesthetics act mainly by blocking sodium channels in nerves.

The studies found for methemoglobinemia point to an adverse effect. Case reports describe methemoglobinemia after intravenous procaine (1970) and after the related anesthetic lignocaine (1965). A 1987 clinical observational study examined how intravenous procaine anesthesia affects methemoglobin levels. The likely mechanism is oxidation of hemoglobin by aniline-type metabolites of these anesthetics, which is the opposite of a therapeutic effect.

The high score of 0.9950 therefore most likely reflects a strong drug-disease association in the model's training data. Here that association is a harm, not a benefit. Nothing in the evidence suggests procaine would reverse or prevent methemoglobinemia.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [5529388](https://pubmed.ncbi.nlm.nih.gov/5529388/) | 1970 | Case report | Acta Physiol Latino Am | Methemoglobinemia attributed to intravenous procaine |
| [3691245](https://pubmed.ncbi.nlm.nih.gov/3691245/) | 1987 | Clinical observational study | Zhonghua Wai Ke Za Zhi | Examined the effect of intravenous procaine anesthesia on methemoglobin levels |
| [14246695](https://pubmed.ncbi.nlm.nih.gov/14246695/) | 1965 | Case report | Lancet | Methemoglobinemia following lignocaine, a related local anesthetic |
| [6705717](https://pubmed.ncbi.nlm.nih.gov/6705717/) | 1984 | Review | Drugs | General review of rational local anesthetic use; not specific to methemoglobinemia |
| [5644303](https://pubmed.ncbi.nlm.nih.gov/5644303/) | 1968 | Pharmacokinetic study | Am J Obstet Gynecol | Placental transfer of procaine and para-aminobenzoic acid; not a treatment study |

All five reports are old, mostly case-level, and none tests procaine as a treatment.

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN09166P | PROCANOL LOTION 2% | LOTION | Valid |

<!-- licenses:end -->

Procaine HCl has one valid single-ingredient registration in Singapore, a topical lotion. The approved indication text is not recorded in the local data.

---

## Safety Considerations

- **Methemoglobin formation**: The literature linked to this prediction reports methemoglobinemia after intravenous procaine and after related local anesthetics. People with impaired methemoglobin handling, such as those with reduced methemoglobin reductase activity, may be at higher risk.
- **Drug Interactions**: No interactions were found in the data compiled for this report.

Package insert warnings and contraindications were not available. Please refer to the package insert for full safety information.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The only studies that directly address methemoglobinemia describe it as a harm caused by procaine and related anesthetics. There are no clinical trials, and the evidence is limited to old case reports and one observational study. The high TxGNN score is not backed by any therapeutic signal, so repurposing for this disease is not supported.

**To proceed, the following is needed:**
- Package insert warnings and contraindications, to complete safety screening
- Mechanism of action data
- Confirmation that the prediction reflects an adverse-effect association, with methemoglobinemia risk added to the safety review
- Any therapeutic hypothesis would need new mechanistic evidence and controlled studies before reconsideration

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-22 | "Detailed mechanism-of-action data are not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200841 (procaine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200841) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


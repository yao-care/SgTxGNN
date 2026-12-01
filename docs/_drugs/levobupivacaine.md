---
layout: default
title: Levobupivacaine
parent: Low Evidence (L5)
nav_order: 594
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-12
monitor_inn: "Levobupivacaine"
predicted_indications: ["gastroduodenitis"]
description: "Levobupivacaine: predicted new indication Gastroduodenitis (evidence level L5). In Singapore: 1 HSA registration (1 valid)"
---

# Levobupivacaine
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **1** 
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

## Levobupivacaine: Gastroduodenitis
{: .text-alpha }

## One-Sentence Summary

Levobupivacaine is a long-acting amide local anaesthetic that blocks voltage-gated sodium channels.
The TxGNN model ranks **gastroduodenitis** as its top predicted new indication, but **no clinical trials and no publications** currently support this prediction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Gastroduodenitis |
| TxGNN Prediction Score | 0.9909 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of levobupivacaine as: Sodium channel protein type IV alpha subunit blocker ([ChEMBL CHEMBL1200749 (levobupivacaine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200749), CC BY-SA 3.0; accessed 2026-12-01.) Based on known information, levobupivacaine is a long-acting amide local anaesthetic, and it is understood to act by blocking voltage-gated sodium channels in nerve fibres. Its anaesthetic and analgesic efficacy is established, but this does not extend to inflammatory gastrointestinal disease.

For gastroduodenitis, no mechanistic link could be identified.

**Other predictions with some evidence**

- The single 2026 publication is a prospective cohort on nerve blocks across headache types. It does not isolate levobupivacaine. This is indirect procedural evidence, not evidence for systemic repurposing.
- They do not show that it treats hypertension.

## Clinical Trial Evidence

Currently no related clinical trials are registered for gastroduodenitis, the top-ranked prediction.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02699827](https://clinicaltrials.gov/study/NCT02699827) | Phase 4 | Completed | 60 | Magnesium sulphate added to epidural levobupivacaine for caesarean section in preeclampsia; endpoint is anaesthesia quality and pain relief |
| [NCT02497040](https://clinicaltrials.gov/study/NCT02497040) | Phase 4 | Completed | 90 | Scalp block with bupivacaine vs levobupivacaine on the haemodynamic response to head pinning; indirect relevance |

## Literature Evidence

Currently no related literature is available for gastroduodenitis.

For reference, selected publications for lower-ranked predictions (all indirect):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [28415943](https://pubmed.ncbi.nlm.nih.gov/28415943/) | 2017 | RCT | J Int Med Res | Scalp block with bupivacaine vs levobupivacaine: haemodynamic response and postoperative analgesia (publication of NCT02497040) |
| [26894153](https://pubmed.ncbi.nlm.nih.gov/26894153/) | 2016 | RCT | J Clin Diagn Res | Epidural bupivacaine, levobupivacaine and dexmedetomidine in vascular surgery patients |
| [30417244](https://pubmed.ncbi.nlm.nih.gov/30417244/) | 2019 | Review | J Anesth | Practical guide to managing local anaesthetic systemic toxicity |
| [24258467](https://pubmed.ncbi.nlm.nih.gov/24258467/) | 2014 | Observational | J Anesth | Ultrasound vs neurostimulation technique and hypertension after interscalene block |
| [42533183](https://pubmed.ncbi.nlm.nih.gov/42533183/) | 2026 | Cohort (likely) | Pain Ther | Greater occipital nerve block across headache phenotypes (migraine) |
| [36344405](https://pubmed.ncbi.nlm.nih.gov/36344405/) | 2022 | Case report | Rev Esp Anestesiol Reanim | Costoclavicular brachial plexus block with 0.25% levobupivacaine in a child with multiple exostoses |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN16641P | L-ASCAIN SOLUTION FOR INJECTION 5MG/ML | INJECTION, SOLUTION | Valid |

<!-- licenses:end -->

## Safety Considerations

- **Disease associations flagged in the knowledge graph** (not label text): kidney disease, pyoureter, liver disease, gallbladder disease, myasthenia gravis (including adult-onset), neuromuscular junction disease, butyrylcholinesterase deficiency, cardiovascular disease, and heart disease.
- **Drug Interactions**: 62 interactions were recorded. Examples at Moderate level include aprepitant, cimetidine, clarithromycin, obeticholic acid, miconazole, clotrimazole, cobicistat, deferasirox, ticlopidine, fostamatinib, thiabendazole, primaquine, and other topical or ophthalmic local anaesthetics (lidocaine, benzocaine, cocaine). Minor interactions include dexamethasone, omeprazole, hyaluronidase, and albendazole.
- **Class note**: Systemic toxicity of local anaesthetics (central nervous system and cardiovascular) is a recognised risk, and it matters for any use beyond routine anaesthesia.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, gastroduodenitis, rests on a model score alone. There are no trials or publications, and no plausible mechanism links sodium channel blockade to gastroduodenal inflammation. Migraine (nerve-block procedures) is the only prediction with a plausible link, and that evidence is indirect and does not isolate levobupivacaine.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA record (safety screening cannot proceed without them)
- Approved indication text for the Singapore registration
- Mechanism of action data
- For migraine as a research question: studies that specifically use levobupivacaine in nerve blocks for headache
- Route compatibility assessment: the local product in the HSA data is an injectable, and the predicted indications have not been checked against it

<!-- review:begin sg-lic-20261201s-levobupivacaine-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Route compatibility assessment: the only registered form is an injectable, and the predicted indications have not been checked against it" Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-levobupivacaine-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-01 | "- Route compatibility assessment: the only registered form is an injectable, and the pr…" → - Route compatibility assessment: the local product in the HSA data is an injectable, a… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-01 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL1200749 (levobupivacaine hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1200749) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


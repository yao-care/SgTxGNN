---
layout: default
title: Loperamide
parent: Low Evidence (L5)
nav_order: 612
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
description: "Loperamide: predicted new indication Acute contagious conjunctivitis (evidence level L5). Approved use: Diarrheal disease, dysentery"
monitor_inn: "Loperamide"
predicted_indications: ["acute contagious conjunctivitis", "amebic dysentery", "conjunctivitis", "gastroduodenitis", "pseudomembranous conjunctivitis", "chronic follicular conjunctivitis", "serous conjunctivitis except viral", "parasitic conjunctivitis", "conjunctival folliculosis", "Angelucci syndrome"]
---

# Loperamide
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

## Loperamide: From Diarrheal Disease to Acute Contagious Conjunctivitis
{: .text-alpha }

## One-Sentence Summary

Loperamide is an antimotility drug originally used to treat diarrheal disease and dysentery symptoms.
The TxGNN model predicts it may be effective for **acute contagious conjunctivitis**, but there are **0 clinical trials** and **0 publications** supporting this direction.
The high score appears to be a model artifact rather than biological evidence.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Diarrheal disease, dysentery (the Singapore registrations list no approved indication text) |
| Predicted New Indication | Acute contagious conjunctivitis |
| TxGNN Prediction Score | 0.9997 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 7 of 7) |
| Number of Registrations | 7 (valid: 7) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for loperamide: "In vitro and animal studies show that loperamide hydrochloride capsules act by slowing intestinal motility and by affecting water and electrolyte movement through the bowel. Loperamide binds to the opiate receptor in the gut wall." ([DailyMed: loperamide hydrochloride prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=74b9893a-18c3-4117-85c2-edab8e7b3b3b), label version 2026-07-09; accessed 2026-11-19.) Loperamide is generally known as a peripheral mu-opioid receptor agonist that acts on gut myenteric neurons to reduce motility.

This mechanism does not plausibly extend to acute infectious conjunctivitis. That condition is driven by bacterial or viral pathogens, and an antimotility agent has no known antimicrobial or anti-inflammatory action on the ocular surface. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases (such as diarrhea and infection), not biological evidence.

The same pattern applies to the other top-ranked predictions. Six of the ten are conjunctivitis variants (conjunctivitis, pseudomembranous, chronic follicular, folliculosis, serous, and parasitic), plus Angelucci syndrome, an old term for allergic conjunctivitis with autonomic features. Several share identical scores, which is consistent with an ontology-driven artifact rather than independent evidence.

Two other top-ranked predictions point toward harm rather than benefit:
- **Amebic dysentery (score 0.9995)**: Loperamide does not treat the *Entamoeba histolytica* infection. A 2007 case report describes fulminant amoebic colitis following heavy loperamide use, and antimotility agents have been linked to toxic megacolon in infectious gastroenteritis.
- **Gastroduodenitis (score 0.9977)**: A 2026 case report describes loperamide-induced respiratory depression in severe gastrointestinal inflammation, likely due to increased systemic absorption through a compromised mucosa.

## Clinical Trial Evidence

Currently no related clinical trials registered for acute contagious conjunctivitis, or for any of the other top ten predicted indications.

## Literature Evidence

Currently no related literature available for acute contagious conjunctivitis.

For other predicted indications, the following publications were found. They bear mainly on safety:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [3893119](https://pubmed.ncbi.nlm.nih.gov/3893119/) | 1985 | Review | Am J Med | Nonfluid therapy of acute diarrhea; nonspecific agents can reduce diarrhea and other symptoms of enteric infection (amebic dysentery prediction) |
| [17241255](https://pubmed.ncbi.nlm.nih.gov/17241255/) | 2007 | Case report | J Travel Med | Fulminant amoebic colitis and toxic megacolon, possibly influenced by heavy loperamide use (amebic dysentery prediction) |
| [41924411](https://pubmed.ncbi.nlm.nih.gov/41924411/) | 2026 | Case report | Cureus | Loperamide-induced respiratory depression in severe chemotherapy-related GI inflammation (gastroduodenitis prediction) |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN05587P | VACONTIL CAPSULE 2 mg | CAPSULE | Valid |
| SIN06212P | IMODIUM CAPSULE 2 mg | CAPSULE | Valid |
| SIN06525P | LORPA SYRUP 1mg/5ml | SYRUP | Valid |
| SIN08031P | COLODIUM CAPSULE 2 mg | CAPSULE | Valid |
| SIN09217P | LORAMIDE CAPSULE 2 mg | CAPSULE | Valid |

Showing 5 of 7 HSA registrations.

<!-- licenses:end -->

All are oral forms; no ophthalmic formulation is registered.

<!-- review:begin sg-lic-20261106-loperamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "There are 10 valid single-ingredient registrations in total (9 capsule and syrup products beyond those above include ABYDIUM, COLODIUM, LORAMIDE, ELDOPER, and DIATROL SYRUP). All are oral forms; no ophthalmic formulation is registered." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-loperamide-1 -->

<!-- review:begin sg-lf-20261225-loperamide-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Loperamide contain 7 registrations: 7 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | CAPSULE | 6 |
| Dosage form | SYRUP | 1 |
| Route of administration | ORAL | 7 |
| Forensic classification | Pharmacy Only | 7 |
| Formulation | Single-ingredient product | 7 |
| Registrant | GOLDPLUS UNIVERSAL PTE LTD | 2 |
| Registrant | MEDOCHEMIE SINGAPORE PTE. LTD. | 1 |
| Registrant | JOHNSON & JOHNSON PTE. LTD. | 1 |
| Registrant | BEACONS PHARMACEUTICALS PTE. LTD. | 1 |
| Registrant | YUNG SHIN PHARMACEUTICAL (SINGAPORE) PTE LTD | 1 |
| Registrant | 1 other items | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 7 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-loperamide-1 -->

## Safety Considerations

- **Contraindication-type signals (knowledge graph, not label text)**: liver disease, gallbladder disease, paralytic ileus, intestinal obstruction, familial visceral myopathy, dysentery, diarrheal disease, infectious diarrheal disease, intestinal infectious disease.
- **Drug Interactions**: 100 interactions were identified. Examples rated Major include abiraterone, ranitidine, fosamprenavir, and gemfibrozil. Examples rated Moderate include codeine, dihydrocodeine, tramadol, chlorpheniramine, cetirizine, salbutamol, and ethanol (additive CNS or opioid effects are a likely concern for several of these).
- **Case-report safety signals**: Toxic megacolon risk in invasive amebic colitis, and respiratory depression with increased systemic absorption in severe GI inflammation.

Please refer to the package insert for full warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has no clinical, literature, or plausible mechanistic support. The score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The available evidence for related predictions (amebic dysentery, gastroduodenitis) indicates safety risks rather than therapeutic opportunity.

**To proceed, the following is needed:**
- Mechanism of action data to assess any biological link
- Package insert warnings and contraindications from the HSA
- Any preclinical or clinical evidence in ocular conditions (none currently exists)
- Evaluation of whether an ophthalmic route would even be feasible, as only oral forms are registered

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "There are 10 valid single-ingredient registrations in total (9 capsule and syrup products beyond those above include ABYDIUM, COLODIUM, LORA" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Currently, detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: loperamide hydrochloride prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=74b9893a-18c3-4117-85c2-edab8e7b3b3b) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 7 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


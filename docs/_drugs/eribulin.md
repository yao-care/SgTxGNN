---
layout: default
title: Eribulin
parent: Low Evidence (L5)
nav_order: 395
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-20
description: "Eribulin: predicted new indication Autosomal recessive familial Mediterranean fever (evidence level L5). Approved use: Liposarcoma"
monitor_inn: "Eribulin"
predicted_indications: ["autosomal recessive familial Mediterranean fever", "dermatofibrosarcoma protuberans", "pleural mesothelioma", "malignant peritoneal mesothelioma", "pleural adenomatoid tumor", "pleural biphasic mesothelioma", "fibroblastic neoplasm", "pleural epithelioid mesothelioma", "heart fibrosarcoma"]
---

# Eribulin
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

## Eribulin: From Liposarcoma to Autosomal Recessive Familial Mediterranean Fever
{: .text-alpha }

## One-Sentence Summary

Eribulin is a cytotoxic chemotherapy originally used to treat liposarcoma.
The TxGNN model predicts it may be effective for **autosomal recessive familial Mediterranean fever (FMF)**, with a very high score.
However, **no clinical trials and no publications** currently support this prediction, so it rests on the model output alone.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Liposarcoma |
| Predicted New Indication | Autosomal recessive familial Mediterranean fever |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

Eribulin inhibits microtubule dynamics, which blocks cell division. This makes it useful against rapidly proliferating tumours such as soft tissue sarcoma. This description is based on the drug's known pharmacology. According to the Mechanism of Action section of the US FDA-approved prescribing information for eribulin: "Eribulin inhibits the growth phase of microtubules without affecting the shortening phase and sequesters tubulin into nonproductive aggregates. Eribulin exerts its effects via a tubulin-based antimitotic mechanism leading to G 2 /M cell-cycle block, disruption of mitotic spindles, and, ultimately, apoptotic cell death after prolonged mitotic blockage." ([DailyMed: Halaven (eribulin mesylate) prescribing information, Eisai Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=31ce4750-ded5-4a0b-95e9-f229fa6bc822), label version 2025-11-07; accessed 2026-11-19.)

FMF is a hereditary autoinflammatory disease. It is driven by dysregulation of the MEFV/pyrin inflammasome, not by uncontrolled cell growth. The only loose conceptual link is that colchicine, the standard FMF therapy, also acts on microtubules. That is a weak parallel. A cytotoxic chemotherapy is not a plausible treatment for a chronic, non-malignant inflammatory condition. The high TxGNN score (0.9982) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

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
| SIN13917P | Halaven Solution for Injection 0.5mg/mL | INJECTION, SOLUTION | Valid |
| SIN17432P | Ebunat Solution for Injection 0.5mg/ml | INJECTION, SOLUTION | Valid |

<!-- licenses:end -->

The products in the table are single-ingredient products. The Quick Overview and the table above show the current number and status of HSA registrations.

<!-- review:begin sg-lic-20261201s-eribulin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "The product is a valid single-ingredient registration." Removed fixed licence counts or status (review 2026-12-01): they change with the weekly HSA register data. The Quick Overview and the table under Singapore Market Information show the current number and status of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261201s-eribulin-1 -->

---

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (microtubule dynamics inhibitor) |
| Myelosuppression Risk | High (neutropenia and thrombocytopenia are listed among the drug's contraindicated conditions in the knowledge graph) |
| Emetogenicity Classification | Low to moderate |
| Monitoring Items | CBC with differential, liver and renal function, electrolytes (potassium, magnesium), ECG for QT interval, neurological assessment for peripheral neuropathy |
| Handling Protection | Must follow cytotoxic drug handling regulations |

Please also refer to the package insert warnings and precautions.

---

<!-- review:begin sg-lf-20261225-eribulin-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Eribulin contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION, SOLUTION | 2 |
| Route of administration | INTRAVENOUS BOLUS | 1 |
| Route of administration | INTRAVENOUS | 1 |
| Forensic classification | Prescription Only | 2 |
| Formulation | Single-ingredient product | 2 |
| Registrant | EISAI (SINGAPORE) PTE. LTD. | 1 |
| Registrant | NATCO PHARMA ASIA PTE. LTD. | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-eribulin-1 -->

## Safety Considerations

- **Disease-level contraindication signals (from the knowledge graph, not label text)**: long QT syndrome (including familial), thrombocytopenia, neutropenia, agranulocytosis, potassium deficiency, peripheral nervous system disease and peripheral neuropathy, and constipation disorder.
- **Drug Interactions**: 100 interactions were identified in total. The two rated **Major** are:
  - Dolasetron
  - Cisapride

  Both are likely related to QT prolongation. Many **Moderate** interactions were also found, including:
  - Antiemetics: ondansetron, palonosetron
  - Antibiotics: clarithromycin, levofloxacin, metronidazole, tinidazole
  - Statins: simvastatin, rosuvastatin
  - Laxatives and bowel-preparation agents: bisacodyl, lactulose, polyethylene glycol
  - Others: famotidine, loperamide

For full warnings and contraindications, please refer to the package insert.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction is supported only by the model score. There are no trials or publications, and the biological rationale is weak. FMF is a non-malignant inflammatory disease, and eribulin is a toxic cytotoxic drug with significant myelosuppression, neuropathy and QT risks. The risk-benefit balance is unfavourable, and well-established, safer FMF therapies exist.

**To proceed, the following is needed:**
- Detailed mechanism of action data and a credible mechanistic link to pyrin/inflammasome biology
- Preclinical evidence in an FMF-relevant model
- Package insert warnings and contraindications from the Singapore regulator
- Approved indication text for the Singapore registration

**Note on other candidates:** Among the other predicted indications, **fibroblastic neoplasm** (rank 8) has the strongest support. It has a completed Phase 2 trial in advanced solitary fibrous tumour ([NCT03840772](https://clinicaltrials.gov/study/NCT03840772), n=16, no results in the data compiled), plus supporting preclinical literature. This direction is a more sensible research question than FMF and may deserve priority review.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-20 | "Detailed mechanism-of-action data were not available in the data compiled for this report, so this description is based on the drug's known pharmacology" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt (revised 2026-11-20; earlier version kept in the record) | [DailyMed: Halaven (eribulin mesylate) prescribing information, Eisai Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=31ce4750-ded5-4a0b-95e9-f229fa6bc822) |
| 2026-12-01 | "The product is a valid single-ingredient registration." → The products in the table are single-ingredient products. The Quick Overview and the ta… | Corrected | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Palonosetron
parent: Medium Evidence (L3-L4)
nav_order: 758
evidence_level: L4
indication_count: 4
last_modified_at: 2026-11-20
description: "Palonosetron: predicted new indication Migraine disorder (evidence level L4). Approved use: Not stated in the registration records compiled for this report (the…"
monitor_inn: "Palonosetron"
predicted_indications: ["migraine disorder", "migraine with brainstem aura", "atrophoderma vermiculata", "ulerythema ophryogenesis"]
---

# Palonosetron
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **4** 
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

## Palonosetron: From Chemotherapy-Induced Nausea and Vomiting to Migraine Disorder
{: .text-alpha }

## One-Sentence Summary

Palonosetron is a 5-HT3 receptor antagonist marketed in Singapore as an antiemetic, used for the prevention of chemotherapy-induced nausea and vomiting (CINV).
The TxGNN model predicts it may be effective for **migraine disorder**, but **no clinical trials** and only **1 publication** (a case report describing palonosetron *causing* migraine-type headache) exist for this indication.
The prediction is therefore not supported by clinical evidence at present.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not stated in the registration records compiled for this report (the registered products are antiemetics; CINV prevention is the known approved use) |
| Predicted New Indication | Migraine disorder |
| TxGNN Prediction Score | 0.9974 |
| Evidence Level | L4 |
| Singapore Market Status | Marketed (valid licences: 4 of 4) |
| Number of Registrations | 4 (valid: 4) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for palonosetron: "Palonosetron is a 5-HT 3 receptor antagonist with a strong binding affinity for this receptor and little or no affinity for other receptors. Cancer chemotherapy may be associated with a high incidence of nausea and vomiting, particularly when certain agents, such as cisplatin, are used." ([DailyMed: Posfrea (palonosetron) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=13a201ba-c86d-48c5-a0e1-a3e0b4e6a2a7), label version 2025-04-29; accessed 2026-11-19.) Based on known pharmacology, palonosetron is a 5-HT3 receptor antagonist. Its efficacy in preventing nausea and vomiting from chemotherapy is established, and mechanistically it may be relevant to migraine, because serotonin signalling is implicated in migraine pathophysiology and 5-HT3 antagonists have been explored in this area.

However, the evidence points the other way. The only retrieved publication for this indication (PMID 21132477) is a case report of palonosetron-**induced** migraine-type headache, which is an adverse-event signal rather than a therapeutic one. The high score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence; it is not backed by clinical data.

The other top prediction (migraine with brainstem aura) appears to be an extension of the same pattern learned by the TxGNN model (deep learning) between related diseases. Predictions such as atrophoderma vermiculata and ulerythema ophryogenesis have no identifiable mechanistic link, and their scores may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21132477](https://pubmed.ncbi.nlm.nih.gov/21132477/) | 2011 | Case report | Can J Anaesth | Palonosetron-induced migraine-type headache; an adverse-event report, not evidence of benefit |

Related literature found for broader headache and migraine-susceptibility predictions concerns the approved antiemetic use or safety, not efficacy in migraine. Examples are CINV trials comparing palonosetron with ondansetron or oral with IV dosing (PMIDs 23354552, 26795844, 28941006), where headache appears only as a side effect. Another is a 2026 review of antiemetic-associated QT prolongation (PMID 42748473).

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN14038P | ALOXI® Solution for Injection 50mcg/ml | INJECTION, SOLUTION | Valid |
| SIN16959P | PALONOSETRON-AFT SOLUTION FOR INJECTION 0.25MG/5ML | INJECTION, SOLUTION | Valid |
| SIN15031P | AKYNZEO CAPSULES 300MG/0.5MG | CAPSULE, GELATIN COATED | Valid |
| SIN16899P | Akynzeo® IV Concentrate for Solution for Infusion 235 mg/0.25 mg/vial | INFUSION, SOLUTION CONCENTRATE | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-palonosetron-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Palonosetron contain 4 registrations: 4 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | INJECTION, SOLUTION | 2 |
| Dosage form | CAPSULE, GELATIN COATED | 1 |
| Dosage form | INFUSION, SOLUTION CONCENTRATE | 1 |
| Route of administration | INTRAVENOUS | 3 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 4 |
| Formulation | Single-ingredient product | 2 |
| Formulation | Combination product | 2 |
| Registrant | JUNIPER HEALTHCARE PTE LTD | 2 |
| Registrant | APEX PHARMA MARKETING PTE. LTD. | 1 |
| Registrant | JUNIPER BIOLOGICS PTE LTD | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 4 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-palonosetron-1 -->

## Safety Considerations

- **Drug Interactions**: 100 interactions were identified. Examples of Major-level interactions include fentanyl, dextromethorphan, tramadol, alfentanil, almotriptan, sumatriptan, amiodarone, amisulpride, amitriptyline and anagrelide. Moderate-level examples include abiraterone, codeine, dihydrocodeine, famotidine, formoterol, adenosine, salbutamol, propofol and loperamide.
- **QT consideration**: A 2026 review identifies antiemetics as a class with QT-prolongation liability. This is relevant to any repurposing effort, especially alongside QT-prolonging co-medications such as amiodarone and amisulpride.
- **Headache**: Headache is reported as an adverse effect of palonosetron, which is directly relevant to a migraine indication.

Please refer to the package insert for warnings and contraindications.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is high, but no clinical trials exist, and the only direct literature reports palonosetron causing migraine-type headache. The evidence does not support moving forward, and the other predicted indications have even less support (L5, with no mechanistic rationale).

**To proceed, the following is needed:**
- Mechanism of action data (DrugBank) to assess the 5-HT3 link to migraine properly
- Package insert warnings and contraindications from HSA, which is a blocking gap for safety screening
- Approved indication text for the Singapore registrations
- A systematic review of 5-HT3 antagonists in migraine, plus any preclinical or early clinical data, including an assessment of headache as an adverse-event signal
- QT risk assessment and a DDI management plan

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Posfrea (palonosetron) prescribing information, Avyxa Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=13a201ba-c86d-48c5-a0e1-a3e0b4e6a2a7) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 4 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


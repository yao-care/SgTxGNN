---
layout: default
title: Ceftriaxone Sodium
parent: Low Evidence (L5)
nav_order: 240
evidence_level: L5
indication_count: 5
drugbank_id: DB01212
monitor_inn: "Ceftriaxone"
predicted_indications: ["hyperamylasemia", "polyclonal hyperviscosity syndrome", "congenital analbuminemia", "blood group incompatibility", "chronic otitis media"]
last_modified_at: 2026-12-23
description: "Ceftriaxone Sodium: predicted new indication Hyperamylasemia (evidence level L5). In Singapore: 16 HSA registrations (16 valid)"
---

# Ceftriaxone Sodium
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **5** 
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

## Ceftriaxone Sodium: Hyperamylasemia
{: .text-alpha }

## One-Sentence Summary

Ceftriaxone sodium is a third-generation cephalosporin antibiotic that is marketed in Singapore as injectable products. The TxGNN model predicts it may be relevant to **hyperamylasemia** (raised blood amylase). The data compiled for this report contain **no registered clinical trials** and **3 publications**, and none of the publications tests ceftriaxone as a treatment for this condition, so the evidence is very limited.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hyperamylasemia |
| TxGNN Prediction Score | 0.9939 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 16 of 16) |
| Number of Registrations | 16 (valid: 16) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for ceftriaxone sodium: "Ceftriaxone is an antibacterial drug. […] Ceftriaxone is a bactericidal agent that acts by inhibition of bacterial cell wall synthesis. Ceftriaxone has activity in the presence of some beta-lactamases, both penicillinases and cephalosporinases, of Gram-negative and Gram-positive bacteria." ([DailyMed: Ceftriaxone And Dextrose (ceftriaxone) prescribing information, B. Braun Medical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=67153914-16bc-490d-82d7-638061618467), label version 2022-01-13; accessed 2026-12-22.) Ceftriaxone belongs to the cephalosporin class of beta-lactam antibiotics, which act by blocking bacterial cell wall synthesis. Nothing in the data compiled for this report links this mechanism directly to hyperamylasemia.

Hyperamylasemia is a laboratory finding, not an infection. It can occur with pancreatic or biliary disease, after procedures on the bile duct, and in some non-pancreatic conditions such as intracranial bleeding. One possible link is that ceftriaxone is used for infections or infection prevention in biliary and pancreatic settings. In that case, enzyme changes might be affected indirectly, through the underlying condition. This is a hypothesis only. The model score reflects a computational association and does not show that the drug lowers amylase or treats the condition.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10458061](https://pubmed.ncbi.nlm.nih.gov/10458061/) | 1999 | Comparative clinical study | Bratisl Lek Listy | 30 patients received ceftriaxone 1 g as prophylaxis after endoscopic papillosphincterotomy and were compared with 30 patients who received none. Bile cultures grew mainly *Pseudomonas aeruginosa* and *E. coli*, all sensitive to ceftriaxone. The excerpt does not report amylase outcomes. |
| [7522351](https://pubmed.ncbi.nlm.nih.gov/7522351/) | 1994 | Observational study | South Med J | In 38 patients with intracranial bleeding, 25 had elevated lipase and 17 also had elevated amylase without pancreatitis. This describes the condition itself and does not involve ceftriaxone. |
| [36263834](https://pubmed.ncbi.nlm.nih.gov/36263834/) | 2023 | Case report | Rev Esp Enferm Dig | A patient with Weil syndrome and upper gastrointestinal bleeding. The available excerpt does not show a link between ceftriaxone and hyperamylasemia. |

None of these publications evaluates ceftriaxone as a treatment for hyperamylasemia.

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN10888P | CEFAXONE FOR INJECTION 500 mg/vial | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN11104P | CEFAXONE FOR INJECTION 1 g/vial | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN12133P | TRIAXONE INJECTION 1 g/vial | INJECTION | Valid |
| SIN12134P | TRIAXONE INJECTION 2 g/vial | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN12498P | CEFTRIPHINE POWDER FOR INJECTION 1 g/vial | INJECTION, POWDER, FOR SOLUTION | Valid |

Showing 5 of 16 HSA registrations.

<!-- licenses:end -->

Ceftriaxone sodium products are currently marketed in Singapore. All are injectable (powder for solution for injection, or injection). Individual licence details are shown in the Singapore licence listing on this page.

## Safety Considerations

Please refer to the package insert for safety information.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction has a high model score (0.9939). However, no clinical trial and no publication in the compiled data shows ceftriaxone benefiting hyperamylasemia, and the mechanism of action data are missing. At this stage the prediction is a computational signal only (evidence level L5).

**To proceed, the following is needed:**
- Mechanism of action data (for example from DrugBank) to assess a plausible link to amylase elevation
- Package insert warnings and contraindications, which are required for safety screening
- A targeted literature search for studies in which ceftriaxone is evaluated for, or affects, serum amylase
- Clarification of whether the intended use is treating hyperamylasemia itself or an underlying biliary or pancreatic condition

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-22 | "Currently, detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Ceftriaxone And Dextrose (ceftriaxone) prescribing information, B. Braun Medical Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=67153914-16bc-490d-82d7-638061618467) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


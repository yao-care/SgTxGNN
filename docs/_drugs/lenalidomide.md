---
layout: default
title: Lenalidomide
parent: High Evidence (L1-L2)
nav_order: 586
evidence_level: L2
indication_count: 4
last_modified_at: 2026-11-20
monitor_inn: "Lenalidomide"
predicted_indications: ["myeloid leukemia", "refractory cytopenia of childhood", "aregenerative anemia", "severe congenital hypochromic anemia with ringed sideroblasts"]
description: "Lenalidomide: predicted new indication Myeloid leukemia (evidence level L2). In Singapore: 29 HSA registrations (29 valid)"
---

# Lenalidomide
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **4** 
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

## Lenalidomide: Myeloid leukemia
{: .text-alpha }

## One-Sentence Summary

Lenalidomide is an oral immunomodulatory drug originally used for plasma cell myeloma, mantle cell lymphoma and myelodysplastic syndrome (MDS).
The TxGNN model predicts it may be effective for **myeloid leukemia**,
with **44 clinical trials** and **19 publications** currently linked to this direction. Most trials are small, early-phase, or single-arm studies.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Myeloid leukemia |
| TxGNN Prediction Score | 0.9949 |
| Evidence Level | L2 |
| Singapore Market Status | Marketed (valid licences: 29 of 29) |
| Number of Registrations | 29 (valid: 29) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for lenalidomide: "Lenalidomide is an analogue of thalidomide with immunomodulatory, antiangiogenic, and antineoplastic properties. Cellular activities of lenalidomide are mediated through its target cereblon, a component of a cullin ring E3 ubiquitin ligase enzyme complex." ([DailyMed: Revlimid (lenalidomide) prescribing information, Celgene Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5fa97bf5-28a2-48f1-8955-f56012d296be), label version 2023-03-24; accessed 2026-11-19.) Based on the mechanistic analysis compiled for this prediction, lenalidomide binds cereblon (CRBN) and redirects the CRL4-CRBN E3 ubiquitin ligase to degrade IKZF1, IKZF3 and CK1alpha. The CK1alpha degradation drives the response in del(5q) MDS. Lenalidomide also activates NK and T cells.

Myeloid leukemia is closely related to MDS, which is already an established use. MDS often progresses to acute myeloid leukemia (AML), and the two share biology such as del(5q) and immune dysregulation. Preclinical work also shows that CRBN levels influence how AML cells respond to lenalidomide (PMID 39881283).

This rationale is plausible, but the evidence in AML is weaker than in MDS. It is limited to small single-arm studies of combinations and maintenance therapy.

## Clinical Trial Evidence

Forty-four trials were linked to this prediction. The 10 most relevant are listed below. Trials graded most relevant by the data review and with larger enrollment were prioritised.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00831766](https://clinicaltrials.gov/study/NCT00831766) | Phase 1/2 | Completed | 51 | Idarubicin + cytarabine followed by lenalidomide in MDS (RAEB-2) or untreated AML; the largest directly relevant myeloid study, supporting feasibility |
| [NCT00352001](https://clinicaltrials.gov/study/NCT00352001) | Phase 1/2 | Completed | 37 | Lenalidomide + azacitidine in advanced MDS |
| [NCT02126553](https://clinicaltrials.gov/study/NCT02126553) | Phase 2 | Completed | 29 | Lenalidomide maintenance in high-risk AML in remission; single-arm and small |
| [NCT00360672](https://clinicaltrials.gov/study/NCT00360672) | Phase 2 | Completed | 27 | Single-agent lenalidomide in relapsed/refractory AML or high-risk MDS with chromosome 5 abnormalities |
| [NCT01358734](https://clinicaltrials.gov/study/NCT01358734) | Phase 2 | Completed | 88 | Randomised comparison of lenalidomide, sequential azacitidine + lenalidomide, and azacitidine alone in older patients with newly diagnosed AML |
| [NCT01301820](https://clinicaltrials.gov/study/NCT01301820) | Phase 2 | Completed | 120 | Alternating lenalidomide and azacitidine maintenance after LIA induction in elderly AML |
| [NCT01038635](https://clinicaltrials.gov/study/NCT01038635) | Phase 1/2 | Completed | 94 | Azacitidine + lenalidomide in high-risk MDS and AML |
| [NCT01522976](https://clinicaltrials.gov/study/NCT01522976) | Phase 2 | Active, not recruiting | 282 | Randomised phase II/III of azacitidine ± lenalidomide or vorinostat in higher-risk MDS/CMML |
| [NCT01681537](https://clinicaltrials.gov/study/NCT01681537) | Phase 1 | Completed | 36 | Lenalidomide + MEC chemotherapy for AML reinduction; safety and dose-finding |
| [NCT00843882](https://clinicaltrials.gov/study/NCT00843882) | Phase 3 | Active, not recruiting | 247 | Lenalidomide with or without epoetin alfa in low/intermediate-1 risk MDS with anemia (MDS, not AML) |

Other registered trials include post-transplant maintenance studies, a paediatric relapsed/refractory AML study (NCT02538965, n=17) and several terminated studies with very small enrollment.

## Literature Evidence

No randomised trials in myeloid leukemia were retrieved for this prediction. The literature is mainly reviews, with one preclinical study.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [23316859](https://pubmed.ncbi.nlm.nih.gov/23316859/) | 2013 | Review | Expert Opin Investig Drugs | Lenalidomide as a novel AML treatment; approved for del(5q) low-risk MDS and for myeloma, with trials in higher-risk MDS and AML |
| [39881283](https://pubmed.ncbi.nlm.nih.gov/39881283/) | 2025 | Preclinical | Cell Mol Biol Lett | KDM5C stabilises CRBN and increases AML cell sensitivity to lenalidomide |
| [23153925](https://pubmed.ncbi.nlm.nih.gov/23153925/) | 2013 | Review | Clin Lymphoma Myeloma Leuk | Immunomodulatory drugs as new options for MDS |
| [37288607](https://pubmed.ncbi.nlm.nih.gov/37288607/) | 2023 | Review | Am J Hematol | MDS update on diagnosis, risk stratification and management |
| [37874917](https://pubmed.ncbi.nlm.nih.gov/37874917/) | 2023 | Review | Blood | Clinical decision-making and treatment of MDS |
| [24656536](https://pubmed.ncbi.nlm.nih.gov/24656536/) | 2014 | Review | Lancet | Overview of myelodysplastic syndromes |
| [29795386](https://pubmed.ncbi.nlm.nih.gov/29795386/) | 2018 | Review | Blood Cancer J | Current MDS treatment algorithm |
| [17488990](https://pubmed.ncbi.nlm.nih.gov/17488990/) | 2007 | Review | J Clin Oncol | AML and MDS in older patients |
| [22483153](https://pubmed.ncbi.nlm.nih.gov/22483153/) | 2012 | Review | Curr Cancer Drug Targets | Novel and emerging drugs for AML |
| [41348013](https://pubmed.ncbi.nlm.nih.gov/41348013/) | 2025 | Review | Hematology ASH Educ Program | Updates in low/intermediate-risk MDS |

<!-- review:begin sg-lt-20261225-lenalidomide-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Lenalidomide as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT05827016](https://clinicaltrials.gov/study/NCT05827016) | A Study to Compare Iberdomide Maintenance Versus Lenalidomide Maintenance Therapy Following Autologous Stem Cell Transplant in Participants With Newly… | Phase 3 | Active Not Recruiting | 1230 | Local Institution - 0138 · Local Institution - 0187 | 2023-06-22 – 2036-01-01 |
| [NCT07735637](https://clinicaltrials.gov/study/NCT07735637) | A Phase III, Multicentre Study to Evaluate Consolidation Treatment With AZD0120 Compared With ASCT, in Participants With Newly Diagnosed Multiple Myel… | Phase 3 | Recruiting | 750 | Research Site | 2026-09-24 – 2039-11-17 |
| [NCT04224493](https://clinicaltrials.gov/study/NCT04224493) | A Study to Assess the Efficacy, Safety, Pharmacodynamics, and Pharmacokinetics of Tazemetostat in Combination With Lenalidomide Plus Rituximab Versus… | Phase 3 | Active Not Recruiting | 599 | National Cancer Center Singapore · Tan Tock Seng Hospital | 2020-06-11 – 2029-03-01 |
| [NCT06508658](https://clinicaltrials.gov/study/NCT06508658) | A Study of Subcutaneously Injected Epcoritamab Plus Oral Lenalidomide Tablets Compared to Intravenously (IV) Infused Rituximab Plus IV Infused Gemcita… | Phase 3 | Active Not Recruiting | 379 | National Cancer Centre Singapore /ID# 267015 · Tan Tock Seng Hospital /ID# 266061 · National University Hospital /ID# 264016 | 2024-08-13 – 2028-03 |
| [NCT05888493](https://clinicaltrials.gov/study/NCT05888493) | A Phase III Trial Comparing Tisagenlecleucel to Standard of Care (SoC) in Adult Participants With r/r Follicular Lymphoma | Phase 3 | Active Not Recruiting | 109 | Novartis Investigative Site | 2023-10-02 – 2031-02-20 |
| [NCT03759093](https://clinicaltrials.gov/study/NCT03759093) | CURATE.AI Optimized Modulation for Multiple Myeloma | Phase 2/3 | Unknown | 20 | National University Hospital | 2023-09-10 – 2025-09-10 |
| [NCT00737529](https://clinicaltrials.gov/study/NCT00737529) | A Study to Determine the Efficacy and Safety of Lenalidomide in Patients With Mantle Cell NHL Who Have Relapsed or Progressed After Treatment With Bor… | Phase 2 | Completed | 134 | Singapore General Hospital | 2008-12-22 – 2017-11-08 |
| [NCT03212807](https://clinicaltrials.gov/study/NCT03212807) | Study Of Durvalumab and Lenalidomide In R/R EBV Associated DLBCL Subtypes, Primary CNS And Testicular DLBCL | Phase 2 | Withdrawn | 0 | National Cancer Center · National University Hospital · Raffles Hospital and 1 more | 2017-08 – 2023-08 |
| [NCT01645930](https://clinicaltrials.gov/study/NCT01645930) | Phase 1 Pharmacokinetic Study of Oral Ixazomib Plus Lenalidomide and Dexamethasone in Adult Asian Participants With Relapsed and/or Refractory Multipl… | Phase 1 | Completed | 43 | Singapore | 2012-12-17 – 2017-04-11 |
| [NCT04903197](https://clinicaltrials.gov/study/NCT04903197) | Study of VAY736 as Single Agent and in Combination With Select Antineoplastic Agents in Patients With Non-Hodgkin Lymphoma | Phase 1 | Terminated | 18 | Novartis Investigative Site | 2022-01-24 – 2025-02-24 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 10 trials found, 10 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-lenalidomide-1 -->

## Singapore Market Information

All are single-ingredient oral capsules. No approved-indication text was available in the registration records. The five main registrations are listed below.

<!-- review:begin sg-lic-20261106-lenalidomide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Twenty registrations are valid. All are single-ingredient oral capsules." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-lenalidomide-1 -->

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13662P | Revlimid Capsules 5mg | CAPSULE | Valid |
| SIN13663P | Revlimid Capsules 10mg | CAPSULE | Valid |
| SIN13664P | Revlimid Capsules 15 mg | CAPSULE | Valid |
| SIN13665P | Revlimid Capsules 25 mg | CAPSULE | Valid |
| SIN16187P | LENLI CAPSULES 5MG | CAPSULE | Valid |

Showing 5 of 29 HSA registrations.

<!-- licenses:end -->

Generic products are also registered, including Linadex (Hetero), Myolid (Biocon), Lenalidomide Grindeks and Lenalidomide-Teva.

## Cytotoxicity

Lenalidomide is an antineoplastic drug, but it is an immunomodulatory agent rather than a conventional cytotoxic chemotherapy.

| Item | Content |
|------|------|
| Cytotoxicity Classification | Immunomodulatory / targeted protein-degradation agent (thalidomide analogue), not a conventional cytotoxic |
| Myelosuppression Risk | High. Neutropenia and thrombocytopenia are listed as contraindicated conditions in the knowledge graph, and haematological toxicity is a well-known dose-limiting effect |
| Emetogenicity Classification | Please refer to the package insert warnings and precautions |
| Monitoring Items | Complete blood count with differential, renal function (impaired renal function is flagged), thromboembolism signs |
| Handling Protection | Please refer to the package insert warnings and precautions. As a thalidomide analogue with embryo-related concerns, strict pregnancy-prevention precautions are expected |

<!-- review:begin sg-lf-20261225-lenalidomide-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Lenalidomide contain 29 registrations: 29 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | CAPSULE | 29 |
| Route of administration | ORAL | 29 |
| Forensic classification | Prescription Only | 29 |
| Formulation | Single-ingredient product | 29 |
| Registrant | BRISTOL-MYERS SQUIBB (SINGAPORE) PTE. LTD. | 4 |
| Registrant | LOTUS INTERNATIONAL PTE. LTD. | 4 |
| Registrant | TEVA PHARMACEUTICAL INVESTMENTS SINGAPORE PTE. LTD. | 4 |
| Registrant | HETERO SINGAPORE PTE. LTD. | 4 |
| Registrant | DKSH SINGAPORE PTE. LTD. | 4 |
| Registrant | 3 other items | 9 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 29 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-lenalidomide-1 -->

## Safety Considerations

- **Conditions flagged in the knowledge graph** (not taken from label text): thrombocytopenia, neutropenia, agranulocytosis, pulmonary embolism, impaired renal function, cancer, embryoma.
- **Drug Interactions**: 100 interactions were found. The two flagged as Major are **rosuvastatin** and **simvastatin**. Eliglustat and naltrexone are Moderate. The rest, including prednisone, metformin and omeprazole, are of unknown severity.
- **Safety signal in the literature**: several case reports and series describe secondary B-cell acute lymphoblastic leukemia after prolonged lenalidomide maintenance in myeloma patients. This is a long-term safety concern.

The package insert warnings and contraindications could not be retrieved for this report. Please refer to the package insert for the authoritative safety information.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Many phase 1 and 2 studies, including the larger randomised azacitidine ± lenalidomide trials, and the approved use in del(5q) MDS support biological plausibility in myeloid malignancies. However, AML-specific evidence comes from small, mostly single-arm studies, and no completed phase 3 trial in myeloid leukemia was found. Haematological toxicity and secondary-malignancy signals call for careful patient selection.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA (currently missing and blocking safety screening)
- Mechanism-of-action data from the drug database
- Published results and outcomes from the randomised trials (e.g. NCT01358734, NCT01522976) to confirm the benefit in AML
- A haematological monitoring and risk-management plan, including pregnancy-prevention measures
- Review of the Major statin interactions and long-term secondary-malignancy surveillance

### Other Predicted Indications (Brief)

| Predicted Indication | Evidence Level | Recommendation |
|------|------|------|
| Unclassified myelodysplastic syndrome | L3 | Research Question (evidence mostly in the del(5q) subset) |
| Lymph node cancer | L3 | Research Question (the linked trial is in prostate cancer and is not relevant) |
| Acute lymphoblastic leukemia | L3 | Hold (small early studies; secondary B-ALL safety signal) |
| Refractory cytopenia of childhood | L5 | Hold |
| Aregenerative anemia | L5 | Hold |
| Blast phase CML, BCR-ABL1 positive | L4 | Hold |
| Severe congenital hypochromic anemia with ringed sideroblasts | L5 | Hold |
| Partial deletion of the long arm of chromosome 5 | L5 | Hold (largely covered by the approved del(5q) MDS use) |
| Ganglioneuroblastoma | L5 | Hold |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Twenty registrations are valid" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism-of-action data was not available from the drug database for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Revlimid (lenalidomide) prescribing information, Celgene Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5fa97bf5-28a2-48f1-8955-f56012d296be) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 29 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


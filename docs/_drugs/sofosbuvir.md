---
layout: default
title: Sofosbuvir
parent: High Evidence (L1-L2)
nav_order: 925
evidence_level: L2
indication_count: 8
last_modified_at: 2026-11-20
monitor_inn: "Sofosbuvir"
predicted_indications: ["hepatitis B virus infection", "hepatitis E virus infection", "hepatitis, viral, animal", "hepatitis A virus infection", "Omsk hemorrhagic fever", "chronic hepatitis B virus infection", "Kyasanur forest disease", "HIV infectious disease"]
description: "Sofosbuvir: predicted new indication Hepatitis B virus infection (evidence level L2). In Singapore: 2 HSA registrations (2 valid)"
---

# Sofosbuvir
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **8** 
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

## Sofosbuvir: Hepatitis B virus infection
{: .text-alpha }

## One-Sentence Summary

Sofosbuvir is an oral nucleotide polymerase inhibitor, originally used to treat chronic hepatitis C virus infection.
The TxGNN model predicts it may be effective for **hepatitis B virus infection**, but the **11 clinical trials** and **20 publications** retrieved for this prediction are mostly about hepatitis C, and the evidence for hepatitis B efficacy is indirect and weak.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Hepatitis B virus infection |
| TxGNN Prediction Score | 0.9977 |
| Evidence Level | L2 (as assigned in the compiled data; see the caveat below) |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for sofosbuvir: "Sofosbuvir is a direct-acting antiviral agent against the hepatitis C virus. […] Sofosbuvir is an inhibitor of the HCV NS5B RNA-dependent RNA polymerase, which is essential for viral replication. Sofosbuvir is a nucleotide prodrug that undergoes intracellular metabolism to form the pharmacologically active uridine analog triphosphate (GS-461203), which can be incorporated into HCV RNA by the NS5B polymerase and acts as a chain terminator." ([DailyMed: Sovaldi (sofosbuvir) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80beab2c-396e-4a37-a4dc-40fdb62859cf), label version 2024-12-26; accessed 2026-11-19.) From known information, sofosbuvir is a nucleotide analogue that inhibits the HCV NS5B RNA-dependent RNA polymerase. Its efficacy in hepatitis C is well established, and it is marketed in Singapore alone and in fixed-dose combinations (with velpatasvir, ledipasvir, or velpatasvir plus voxilaprevir).

The mechanistic link to hepatitis B is weak. HBV replicates through a reverse-transcriptase (DNA polymerase) mechanism, so direct anti-HBV activity is mechanistically unclear. The high TxGNN score most likely reflects the shared class of hepatotropic viruses and the drug's HCV indication, rather than a true antiviral rationale.

Most clinical data come from patients co-infected with HCV and HBV. In these patients, HBV-DNA and HBsAg levels change during therapy as a secondary effect of clearing HCV. HBV reactivation during direct-acting antiviral treatment is also a recognised safety concern. One small phase 2 study of ledipasvir/sofosbuvir in HBV-infected patients (PMID 36045503) reported on HBsAg and HBV DNA changes. However, it was single-arm and small, and it used a combination product.

**Caveat on the evidence level:** The L2 label is based on the presence of a phase 2/3 study. That study (NCT02555943) is a small co-infection study of reactivation monitoring, not a trial of anti-HBV efficacy. In practice, the evidence for this specific indication is weaker than L2 suggests.

---

## Clinical Trial Evidence

The table lists the 10 trials judged most relevant to hepatitis B.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT03312023](https://clinicaltrials.gov/study/NCT03312023) | Phase 2 | Completed | 21 | Ledipasvir/sofosbuvir for 12 weeks in HBV infection. Closest to direct HBV evidence, but single-arm and small. |
| [NCT02555943](https://clinicaltrials.gov/study/NCT02555943) | Phase 2/3 | Completed | 23 | Direct-acting antivirals in HCV/HBV co-infection. Studies HBV reactivation during anti-HCV treatment, not HBV efficacy. |
| [NCT04997564](https://clinicaltrials.gov/study/NCT04997564) | Phase 4 | Unknown | 120 | Sofosbuvir/velpatasvir with prophylactic tenofovir alafenamide (TAF) in HCV/HBV co-infection. Any anti-HBV effect is attributable to TAF. |
| [NCT02483156](https://clinicaltrials.gov/study/NCT02483156) | Phase 2/3 | Completed | 80 | Sofosbuvir plus ribavirin in genotype 4 HCV. HBV relevance only through co-infection. |
| [NCT03186313](https://clinicaltrials.gov/study/NCT03186313) | Phase 3 | Completed | 72 | Single-dose sofosbuvir/daclatasvir combination in genotype 4 HCV. HCV is the primary target. |
| [NCT03261349](https://clinicaltrials.gov/study/NCT03261349) | Phase 2 | Unknown | 21 | Ledipasvir/sofosbuvir in HCV-associated B-cell lymphoma. HCV-focused. |
| [NCT03549312](https://clinicaltrials.gov/study/NCT03549312) | Phase 4 | Unknown | 25 | HIV-HCV co-infection switch study. Indirect relevance. |
| [NCT02768961](https://clinicaltrials.gov/study/NCT02768961) | Phase 4 | Completed | 64 | HCV screening and treatment in prisons. Not relevant to HBV efficacy. |
| [NCT02363517](https://clinicaltrials.gov/study/NCT02363517) | Phase 3 | Unknown | 420 | HCV treatment in people who inject drugs. Not relevant to HBV efficacy. |
| [NCT03579576](https://clinicaltrials.gov/study/NCT03579576) | N/A | Completed | 803 | Simplified HCV treatment model in Myanmar. HCV programme only. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [36045503](https://pubmed.ncbi.nlm.nih.gov/36045503/) | 2023 | Phase 2 open-label trial | J Med Virol | Ledipasvir/sofosbuvir for 12 weeks in HBV infection. Primary endpoint was HBsAg decline, secondary endpoint was HBV DNA decline. |
| [35268497](https://pubmed.ncbi.nlm.nih.gov/35268497/) | 2022 | Cohort | J Clin Med | Different kinetics of HBV-DNA and HBsAg in HCV co-infected patients during direct-acting antiviral therapy. |
| [42558970](https://pubmed.ncbi.nlm.nih.gov/42558970/) | 2026 | Multicentre study | J Clin Transl Hepatol | Safety and efficacy of sofosbuvir/velpatasvir with TAF pre-treatment on HBV reactivation in HBV/HCV co-infection. |
| [42145438](https://pubmed.ncbi.nlm.nih.gov/42145438/) | 2026 | Comparative effectiveness study | Bioinformation | Compares tenofovir or entecavir for HBV with sofosbuvir-based or glecaprevir/pibrentasvir regimens for HCV. |
| [33523503](https://pubmed.ncbi.nlm.nih.gov/33523503/) | 2021 | Prospective observational study | J Viral Hepat | HBV reactivation in cancer patients receiving direct-acting antivirals for HCV. |
| [26967675](https://pubmed.ncbi.nlm.nih.gov/26967675/) | 2016 | Review | J Clin Virol | HBV reactivation as a challenge during direct-acting antiviral treatment of HCV. |
| [31542053](https://pubmed.ncbi.nlm.nih.gov/31542053/) | 2019 | Case report | J Med Case Rep | HBV reactivation with an immune-escape mutant during sofosbuvir/velpatasvir treatment. |
| [27621502](https://pubmed.ncbi.nlm.nih.gov/27621502/) | 2015 | Case report | Hosp Pharm | HBV reactivation during simeprevir plus sofosbuvir treatment. |
| [25027705](https://pubmed.ncbi.nlm.nih.gov/25027705/) | 2014 | Review | Minerva Gastroenterol Dietol | Antiviral medications for hepatitis B and C and their effects on kidney function. |
| [34092970](https://pubmed.ncbi.nlm.nih.gov/34092970/) | 2021 | Review | World J Gastroenterol | Management of paediatric viral hepatitis. Notes HBV treatment is far from curative. |

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN15351P | EPCLUSA TABLET 400MG/100MG | TABLET, FILM COATED | Valid |
| SIN15705P | VOSEVI FILM-COATED TABLETS 400MG/100MG/100MG | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

---

<!-- review:begin sg-lf-20261225-sofosbuvir-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Sofosbuvir contain 2 registrations: 2 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 2 |
| Route of administration | ORAL | 2 |
| Forensic classification | Prescription Only | 2 |
| Formulation | Combination product | 2 |
| Registrant | GILEAD SCIENCES SINGAPORE PTE. LTD. | 2 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 2 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-sofosbuvir-1 -->

## Safety Considerations

- **Drug Interactions** (8 interactions recorded; major ones are the most important):
  - **Major:** apalutamide, enzalutamide, lorlatinib
  - **Moderate:** fostamatinib, warfarin, dicoumarol, encorafenib
  - **Minor:** cyclosporine
- **HBV reactivation:** The literature repeatedly reports HBV reactivation in HBV/HCV co-infected patients receiving sofosbuvir-based regimens. This is directly relevant to any use in HBV, and monitoring and prophylaxis need to be considered.

<!-- review:begin sg-lic-20261106-sofosbuvir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "All three licences are valid, and all are oral products." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-sofosbuvir-1 -->

For warnings and contraindications, please refer to the package insert.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The prediction score is very high, but it is not backed by a plausible direct mechanism, since HBV uses a reverse transcriptase rather than the polymerase sofosbuvir targets. The available clinical data are mostly HCV studies, or HCV/HBV co-infection studies where HBV changes are secondary and reactivation is a safety risk. The one HBV-specific study is small, single-arm, and used a combination product.

**To proceed, the following is needed:**
- Mechanistic or in vitro data on direct anti-HBV activity of sofosbuvir
- Controlled studies in HBV mono-infected patients that separate the effect of sofosbuvir from that of ledipasvir or other agents
- Mechanism of action data and package insert warnings and contraindications from the HSA
- An HBV reactivation monitoring and prophylaxis plan

**Other predicted indications (for reference):** Hepatitis E virus infection (rank 2) has the most direct evidence. A completed phase 2 pilot (NCT03282474, n=10) and in vitro work support activity, but the pilot showed only a transient viral load decline without sustained clearance. This may be a more promising research direction than hepatitis B. The remaining predictions (hepatitis A, Kyasanur forest disease, Omsk hemorrhagic fever, HIV, and animal or other retroviral conditions) have only in vitro evidence or no evidence, and the retroviral ones have no plausible mechanism.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "All three licences are valid, and all are oral products" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data is not available for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Sovaldi (sofosbuvir) prescribing information, Gilead Sciences, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=80beab2c-396e-4a37-a4dc-40fdb62859cf) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 2 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


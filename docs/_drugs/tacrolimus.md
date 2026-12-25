---
layout: default
title: Tacrolimus
parent: High Evidence (L1-L2)
nav_order: 947
evidence_level: L1
indication_count: 2
last_modified_at: 2026-11-20
description: "Tacrolimus: predicted new indication Seborrheic dermatitis (evidence level L1). Approved use: Atopic eczema / atopic dermatitis"
monitor_inn: "Tacrolimus"
predicted_indications: ["seborrheic dermatitis", "parapsoriasis"]
---

# Tacrolimus
{: .fs-9 }

Evidence Level: **L1** | Predicted Indications: **2** 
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

## Tacrolimus: From Atopic Dermatitis to Seborrheic Dermatitis
{: .text-alpha }

## One-Sentence Summary

Tacrolimus is a calcineurin inhibitor, originally used for atopic eczema (atopic dermatitis).
The TxGNN model predicts it may be effective for **seborrheic dermatitis**,
with **2 clinical trials** (one Phase 3, one Phase 4, both completed) and **20 publications** currently supporting this direction.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Atopic eczema / atopic dermatitis (the Singapore licence records contain no indication text) |
| Predicted New Indication | Seborrheic dermatitis |
| TxGNN Prediction Score | 0.9926 |
| Evidence Level | L1 (see note below) |
| Singapore Market Status | Marketed (valid licences: 26 of 26) |
| Number of Registrations | 26 (valid: 26) |
| Recommended Decision | Proceed with Guardrails |

*Note on evidence level:* By the strict rules (at least two completed Phase 3 RCTs), seborrheic dermatitis has one completed Phase 3 trial and one completed Phase 4 trial. L1 is the level assigned in the compiled data, but it is somewhat generous. A conservative reading would put it between L2 and L1.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for tacrolimus: "Tacrolimus binds to an intracellular protein, FKBP-12. A complex of tacrolimus-FKBP-12, calcium, calmodulin, and calcineurin (an ubiquitous mammalian intracellular enzyme) is then formed and the phosphatase activity of calcineurin inhibited." ([DailyMed: Envarsus Xr (tacrolimus) prescribing information, Veloxis Pharmaceuticals, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de2315b0-6344-43ac-9aea-3e3b68d828e7), label version 2025-02-26; accessed 2026-11-19.) Based on known information, tacrolimus is a calcineurin inhibitor. It blocks NFAT-dependent T-cell activation and the release of pro-inflammatory cytokines. Its efficacy in atopic dermatitis is well established, and the topical ointment is registered in Singapore.

Seborrheic dermatitis is a chronic, relapsing inflammatory skin disease of the face and scalp. Its inflammation is partly driven by immune responses to *Malassezia* yeast. Atopic and seborrheic dermatitis share this inflammatory, T-cell-related component, so topical calcineurin inhibition is a plausible treatment. Topical tacrolimus is also steroid-sparing, which matters for long-term facial use.

## Clinical Trial Evidence

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02004860](https://clinicaltrials.gov/study/NCT02004860) | Phase 3 | Completed | 120 | Tacrolimus ointment (Protopic) as maintenance treatment of severe facial seborrheic dermatitis in adults, aiming to reduce relapses and steroid use |
| [NCT01591070](https://clinicaltrials.gov/study/NCT01591070) | Phase 4 | Completed | 104 | Proactive once- or twice-weekly 0.1% tacrolimus ointment to keep adult facial seborrheic dermatitis in remission and reduce flares |

Results of these trials were not included in the compiled data.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26512166](https://pubmed.ncbi.nlm.nih.gov/26512166/) | 2015 | Clinical study | Annals of Dermatology | Maintenance therapy of facial seborrheic dermatitis with 0.1% tacrolimus ointment |
| [27804089](https://pubmed.ncbi.nlm.nih.gov/27804089/) | 2017 | Systematic review | American Journal of Clinical Dermatology | Topical treatments for facial seborrheic dermatitis (antifungals, keratolytics, corticosteroids) |
| [19222250](https://pubmed.ncbi.nlm.nih.gov/19222250/) | 2009 | Review | American Journal of Clinical Dermatology | Topical calcineurin inhibitors are a safe alternative to corticosteroids, which have limited long-term use |
| [19213227](https://pubmed.ncbi.nlm.nih.gov/19213227/) | 2009 | Review | Journal of Drugs in Dermatology | Current status and therapeutic horizons of facial seborrheic dermatitis |
| [39219446](https://pubmed.ncbi.nlm.nih.gov/39219446/) | 2024 | Systematic review / network meta-analysis | Clinical & Experimental Allergy | Topical anti-inflammatory treatments for eczema (indirect evidence) |
| [24171300](https://pubmed.ncbi.nlm.nih.gov/24171300/) | 2013 | Clinical trial | Annals of Parasitology | Sertaconazole 2% cream vs tacrolimus 0.03% cream in 60 patients with seborrheic dermatitis |
| [31476936](https://pubmed.ncbi.nlm.nih.gov/31476936/) | 2019 | Review | Journal of Cutaneous Medicine and Surgery | Off-label use of topical calcineurin inhibitors in dermatologic disorders |
| [17685874](https://pubmed.ncbi.nlm.nih.gov/17685874/) | 2007 | Review | Expert Opinion on Investigational Drugs | New roles for topical tacrolimus beyond atopic dermatitis |
| [11770914](https://pubmed.ncbi.nlm.nih.gov/11770914/) | 2001 | Review | Seminars in Cutaneous Medicine and Surgery | Topical tacrolimus and pimecrolimus for psoriasis, seborrheic dermatitis, lichen planus and other conditions |
| [15461548](https://pubmed.ncbi.nlm.nih.gov/15461548/) | 2004 | Review | Expert Opinion on Pharmacotherapy | Tacrolimus ointment for atopic dermatitis and other inflammatory skin diseases |

<!-- review:begin sg-lt-20261225-tacrolimus-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Tacrolimus as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT05252754](https://clinicaltrials.gov/study/NCT05252754) | Rectal Indomethacin and Oral Tacrolimus Versus Combination to Prevent Post-ERCP Pancreatitis | Phase 3 | Recruiting | 4874 | Singapore General Hospital | 2023-01-18 – 2028-12 |
| [NCT01187953](https://clinicaltrials.gov/study/NCT01187953) | Double-Blind,Double-Dummy,Efficacy/Safety,LCP-Tacro™ Vs Prograf®,Prevention Rejection,De Novo Adult Kidney Tx | Phase 3 | Completed | 543 | Clinical Site 65127 · Clinical Site 65126 | 2010-09 – 2014-03 |
| [NCT01888432](https://clinicaltrials.gov/study/NCT01888432) | Efficacy and Safety of Everolimus in Liver Transplant Recipients of Living Donor Liver Transplants | Phase 3 | Completed | 285 | Novartis Investigative Site | 2013-09-25 – 2018-04-21 |
| [NCT03527238](https://clinicaltrials.gov/study/NCT03527238) | Optimizing Immunosuppression Drug Dosing Via Phenotypic Precision Medicine | Phase 2 | Completed | 62 | National University of Singapore | 2018-09-21 – 2021-08-31 |
| [NCT04825262](https://clinicaltrials.gov/study/NCT04825262) | Efficacy of Achieving Early Target Trough Levels of Tacrolimus Using CYP3A5 Guided Dosing Versus Weight-based Dosing in a Multi-ethnic Population of K… | N/A | Completed | 74 | Singapore General Hospital | 2021-02-01 – 2024-04-09 |
| [NCT00860496](https://clinicaltrials.gov/study/NCT00860496) | A Phase I Open-Label Study of the Effects of Tacrolimus and Cyclosporine on CP-690,555 in Healthy Volunteers | Phase 1 | Completed | 24 | Pfizer Investigational Site | 2009-06 – 2009-08 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 6 trials found, 6 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-tacrolimus-1 -->

## Singapore Market Information

The licence records contain no approved indication text. Five main authorisations are shown below, including the topical ointments most relevant to this prediction.

<!-- review:begin sg-lic-20261106-tacrolimus-1 -->

> **Review correction (2026-11-24)**: Originally stated: "There are 20 valid single-ingredient licences. The licence records contain no approved indication text." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-tacrolimus-1 -->

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN09639P | PROGRAF CONCENTRATE FOR INFUSION 5 mg/ml | INJECTION | Valid |
| SIN09649P | PROGRAF CAPSULES 1 mg | CAPSULE | Valid |
| SIN09650P | PROGRAF CAPSULES 5 mg | CAPSULE | Valid |
| SIN11451P | PROGRAF CAPSULE 0.5 mg | CAPSULE | Valid |
| SIN12523P | PROTOPIC OINTMENT 0.03% | OINTMENT | Valid |

Showing 5 of 26 HSA registrations.

<!-- licenses:end -->

Only the two Protopic ointments are topical. The remaining licences are oral or injectable systemic products.

<!-- review:begin sg-lf-20261225-tacrolimus-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Tacrolimus contain 26 registrations: 26 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | CAPSULE | 9 |
| Dosage form | CAPSULE, EXTENDED RELEASE | 9 |
| Dosage form | CAPSULE, GELATIN COATED | 5 |
| Dosage form | OINTMENT | 2 |
| Dosage form | INJECTION | 1 |
| Route of administration | ORAL | 23 |
| Route of administration | TOPICAL | 2 |
| Route of administration | INTRAVENOUS | 1 |
| Forensic classification | Prescription Only | 26 |
| Formulation | Single-ingredient product | 26 |
| Registrant | ASTELLAS PHARMA SINGAPORE PTE. LTD. | 7 |
| Registrant | DKSH SINGAPORE PTE. LTD. | 5 |
| Registrant | SANDOZ SINGAPORE PTE. LTD. | 5 |
| Registrant | ACCORD HEALTHCARE PRIVATE LIMITED | 3 |
| Registrant | TEVA PHARMACEUTICAL INVESTMENTS SINGAPORE PTE. LTD. | 3 |
| Registrant | 1 other items | 3 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 26 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-tacrolimus-1 -->

## Safety Considerations

- **Contraindications flagged by the knowledge graph (not label text):** hypertension, long QT syndrome and torsades de pointes, liver failure, kidney disease, epilepsy, diabetes mellitus and hyperglycaemia, active infections (including herpes simplex and herpes zoster), lymphoma and other cancers, and progressive multifocal leukoencephalopathy. These relate mainly to systemic use.
- **Drug Interactions:** 100 interactions were identified. Major-level examples include amphotericin B, loperamide, mesalazine, omeprazole and balsalazide. Moderate-level examples include metformin, famotidine, corticosteroids (hydrocortisone, dexamethasone, budesonide) and aprepitant. These matter chiefly for systemic tacrolimus; topical exposure is minimal.
- **Long-term safety of topical use:** The cancer-risk question for topical calcineurin inhibitors has been examined in a systematic review and meta-analysis (PMID 36370744). It should be monitored.

Please refer to the package insert for the official warnings and contraindications.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
A completed Phase 3 trial and a completed Phase 4 trial directly address tacrolimus ointment in facial seborrheic dermatitis. They are supported by a clinical maintenance study and several reviews. The drug is already marketed in Singapore as a topical ointment, and its mechanism is shared with the approved atopic dermatitis use.

**To proceed, the following is needed:**
- Published results of NCT02004860 and NCT01591070 (efficacy and relapse rates)
- Formal mechanism of action data
- The HSA package insert warnings and contraindications
- Confirmation of the approved indication wording in Singapore
- A long-term safety plan for facial use, covering infections and the cancer-risk question
- Comparison with standard care (antifungals, topical steroids)

### Other Predicted Indications (Brief)

| Indication | Score | Evidence Level | Recommendation | Comment |
|------|------|------|------|------|
| Parapsoriasis | 0.9924 | L5 | Research Question | Case reports only |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "There are 20 valid single-ingredient licences" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the compiled data" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Envarsus Xr (tacrolimus) prescribing information, Veloxis Pharmaceuticals, Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=de2315b0-6344-43ac-9aea-3e3b68d828e7) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 26 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 6 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


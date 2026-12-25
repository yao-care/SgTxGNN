---
layout: default
title: Trimethoprim
parent: Low Evidence (L5)
nav_order: 1029
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-20
description: "Trimethoprim: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). Approved use: Urinary tract infection (other labelled uses: infectious otitis media…"
monitor_inn: "Trimethoprim"
predicted_indications: ["punctate epithelial keratoconjunctivitis"]
---

# Trimethoprim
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

## Trimethoprim: From Urinary Tract Infection to Punctate Epithelial Keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Trimethoprim is an antibacterial originally used for urinary tract infections and several other infections, including otitis media, pneumocystosis, shigellosis and conjunctivitis.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis** with a very high score, but at present **no clinical trials and no publications** support this specific prediction.
The top-ranked prediction is therefore a model signal only. Among the other predictions, "conjunctivitis" has the most literature, but it is already a labelled use of the drug.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Urinary tract infection (other labelled uses: infectious otitis media, pneumocystosis, shigellosis, conjunctivitis, blepharoconjunctivitis). The Singapore licence records list no indication text. |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9957 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 10 of 10) |
| Number of Registrations | 10 (valid: 10) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for trimethoprim: "Trimethoprim blocks the production of tetrahydrofolic acid from dihydrofolic acid by binding to and reversibly inhibiting the required enzyme, dihydrofolate reductase. This binding is very much stronger for the bacterial enzyme than for the corresponding mammalian enzyme." ([DailyMed: trimethoprim prescribing information, SQUARE PHARMACEUTICALS PLC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e53ccf1b-315f-4454-824e-f69769908597), label version 2026-11-15; accessed 2026-11-19.) Trimethoprim is generally known as an antibacterial that inhibits bacterial dihydrofolate reductase (a folate pathway enzyme). Its efficacy in bacterial eye and urinary infections is established, and mechanistically it may be applicable to infectious surface eye disease.

Trimethoprim is already used topically (combined with polymyxin B) for bacterial conjunctivitis, so a link to ocular surface disease is plausible. However, punctate epithelial keratoconjunctivitis is often viral or toxic/inflammatory in origin, and trimethoprim has no antiviral activity. The high score (0.9957) comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence; nothing in the compiled data supports it.

## Clinical Trial Evidence

Currently no related clinical trials registered for punctate epithelial keratoconjunctivitis.

For context, trials were found for other lower-ranked predictions, but all involve trimethoprim-sulfamethoxazole rather than trimethoprim alone and address infection prevention or treatment in general. They do not test the top prediction.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT02096159](https://clinicaltrials.gov/study/NCT02096159) | NA | Active, not recruiting | 93 | Double-blind, placebo-controlled test of TMP-SMX prophylaxis after hypospadias repair (predicted label: post-bacterial disorder) |
| [NCT02024867](https://clinicaltrials.gov/study/NCT02024867) | NA | Completed | 249 | 3 vs 10 days of TMP-SMX after drainage of skin abscesses (non-inferiority) |
| [NCT07619027](https://clinicaltrials.gov/study/NCT07619027) | Phase 4 | Not yet recruiting | 1084 | Low- vs standard-dose TMP-SMX to prevent Pneumocystis pneumonia after kidney transplant |
| [NCT05106803](https://clinicaltrials.gov/study/NCT05106803) | N/A | Completed | 24 | Observational antibiotic-susceptibility profile of bacteria from surgical site infections |
| [NCT01101412](https://clinicaltrials.gov/study/NCT01101412) | Phase 1/2 | Withdrawn | 0 | Antimicrobial catheter lock solution containing TMP-SMX; withdrawn with no participants |

## Literature Evidence

No literature was found for punctate epithelial keratoconjunctivitis. The most relevant publications relate to conjunctivitis, which is already a labelled indication and not a true repurposing case.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [19043945](https://pubmed.ncbi.nlm.nih.gov/19043945/) | 2008 | Multicenter comparative study | J Pediatr Ophthalmol Strabismus | Polymyxin B/trimethoprim eye drops compared with moxifloxacin for speed of clinical efficacy in bacterial conjunctivitis |
| [30007329](https://pubmed.ncbi.nlm.nih.gov/30007329/) | 2018 | Systematic review/Meta-analysis | J Pediatric Infect Dis Soc | Antibiotic treatments, including oral trimethoprim, for neonatal chlamydial conjunctivitis |
| [6204534](https://pubmed.ncbi.nlm.nih.gov/6204534/) | 1984 | Clinical evaluation | Am J Ophthalmol | Efficacy and safety of trimethoprim-containing eye drops in bacterial conjunctivitis or blepharitis |
| [2418736](https://pubmed.ncbi.nlm.nih.gov/2418736/) | 1985 | Clinical comparison | Ann Ophthalmol | Trimethoprim-polymyxin B eye drops in surface ocular bacterial infections; clinically and bacteriologically effective |
| [8595639](https://pubmed.ncbi.nlm.nih.gov/8595639/) | 1995 | Survey | Clin Ther | Children with acute bacterial conjunctivitis treated with trimethoprim-polymyxin B eye drops |
| [20084257](https://pubmed.ncbi.nlm.nih.gov/20084257/) | 2001 | Review | Paediatr Child Health | Causes, features and management of acute infectious conjunctivitis in children |
| [16491721](https://pubmed.ncbi.nlm.nih.gov/16491721/) | 2006 | Review | J Pediatr Ophthalmol Strabismus | Controlling contagious bacterial conjunctivitis and limiting transmission |

<!-- review:begin sg-lt-20261225-trimethoprim-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Trimethoprim as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT05199324](https://clinicaltrials.gov/study/NCT05199324) | Early Oral Switch for Uncomplicated Gram-negative Bacteraemia | Phase 4 | Completed | 720 | National University Hospital · Singapore General Hospital · Tan Tock Seng Hospital and 3 more | 2022-06-03 – 2026-07-23 |
| [NCT01723150](https://clinicaltrials.gov/study/NCT01723150) | Antibiotics for Klebsiella Liver Abscess Study | Phase 4 | Completed | 152 | Singapore General Hospital · National University Hospital · Tan Tock Seng Hospital | 2013-11-05 – 2018-01-16 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 2 trials found, 2 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-trimethoprim-1 -->

## Singapore Market Information

The compiled data contain no approved-indication text for them. The first five are listed below.

<!-- review:begin sg-lic-20261106-trimethoprim-1 -->

> **Review correction (2026-11-24)**: Originally stated: "All 12 licences are valid single-ingredient registrations. The compiled data contain no approved-indication text for them." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-trimethoprim-1 -->

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN00407P | TRIMAXAZOLE TABLETS | TABLET | Valid |
| SIN00435P | APO-SULFATRIM TABLET | TABLET | Valid |
| SIN00508P | APO-SULFATRIM PEDIATRIC TABLET | TABLET | Valid |
| SIN00583P | CO-TRIMEXAZOLE SUSPENSION | SUSPENSION | Valid |
| SIN00960P | B.S. TABLET | TABLET | Valid |

Showing 5 of 10 HSA registrations.

<!-- licenses:end -->

Available routes are oral (tablet), injectable and suspension. No topical ophthalmic product appears among the Singapore registrations, which matters for an eye indication.

<!-- review:begin sg-lf-20261225-trimethoprim-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Trimethoprim contain 10 registrations: 10 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 7 |
| Dosage form | SUSPENSION | 2 |
| Dosage form | INJECTION | 1 |
| Route of administration | ORAL | 9 |
| Route of administration | INTRAVENOUS | 1 |
| Forensic classification | Prescription Only | 10 |
| Formulation | Combination product | 10 |
| Registrant | BEACONS PHARMACEUTICALS PTE. LTD. | 2 |
| Registrant | PHARMAFORTE SINGAPORE PTE LTD | 2 |
| Registrant | GOLDPLUS UNIVERSAL PTE LTD | 2 |
| Registrant | NAINA MOHAMED & SONS PRIVATE LIMITED | 2 |
| Registrant | APEX PHARMA MARKETING PTE. LTD. | 1 |
| Registrant | 1 other items | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 10 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-trimethoprim-1 -->

## Safety Considerations

Package insert warnings and contraindications were not available. Please refer to the package insert for safety information.

- **Disease associations from the knowledge graph (not label text):** inherited porphyria, porphyria and porphyrin metabolism disease, kidney disease, liver disease, gallbladder disease, thrombocytopenia, neutropenia, agranulocytosis, *Clostridium difficile* colitis, perinatal necrotizing enterocolitis, G6PD deficiency, glycogen storage disease, cystinuria, galactosemia, and folic acid deficiency anemia.
- **Drug interactions:** 100 interactions were found. The **major** ones are with potassium salts (potassium citrate, potassium bicarbonate, potassium chloride, potassium gluconate), which relates to the risk of raised potassium. **Moderate** interactions include metformin, pioglitazone, rosiglitazone, repaglinide, balsalazide, picosulfuric acid and sapropterin.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The top prediction, punctate epithelial keratoconjunctivitis, rests only on a model score. It has no trials or literature. The condition is often viral or toxic, and trimethoprim has no antiviral action. The one prediction with real supporting literature, conjunctivitis (L3, Proceed with Guardrails), is already a labelled use and is not a new repurposing finding.

**To proceed, the following is needed:**
- Evidence that punctate epithelial keratoconjunctivitis cases with a bacterial component respond to trimethoprim, or a clear mechanistic rationale
- Mechanism of action data and the package insert warnings and contraindications from the HSA website
- Confirmation of whether a topical ophthalmic formulation can be supplied in Singapore, since none of the registrations is an eye product
- A review of the safety associations above (blood disorders, kidney and liver disease, G6PD deficiency) and of the potassium-related interactions

<!-- review:begin sg-lic-20261112-trimethoprim-1 -->

> **Review correction (2026-11-24)**: Originally stated: "none of the 12 registrations is an eye product" Corrected: the number of registrations stated here did not match the HSA register (the HSA register of therapeutic products as of 2026-11-06); all registrations are current and none of them is an eye product (tablets, suspensions and one injection). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261112-trimethoprim-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "All 12 licences are valid single-ingredient registrations" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-24 | Number of registrations: 12 → 10 | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: trimethoprim prescribing information, SQUARE PHARMACEUTICALS PLC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e53ccf1b-315f-4454-824e-f69769908597) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 10 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 2 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


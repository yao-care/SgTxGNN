---
layout: default
title: Pyrazinamide
parent: Low Evidence (L5)
nav_order: 842
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
monitor_inn: "Pyrazinamide"
predicted_indications: ["infectious otitis media", "middle ear disease", "otosalpingitis", "chronic otitis media", "suppurative otitis media", "non-suppurative otitis media", "middle ear cholesterol granuloma", "allergic otitis media", "Lyme disease", "infectious otitis interna"]
description: "Pyrazinamide: predicted new indication Infectious otitis media (evidence level L5). In Singapore: not in the current HSA register"
---

# Pyrazinamide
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

## Pyrazinamide: Infectious otitis media
{: .text-alpha }

## One-Sentence Summary

Pyrazinamide is an anti-tuberculosis drug, originally used for pulmonary tuberculosis and tuberculous meningitis.
The TxGNN model predicts it may be effective for **infectious otitis media** with a very high score, but **no clinical trials** and **no publications** currently support this specific prediction.
Related evidence exists only for tuberculous middle ear disease (a few case reports under the "middle ear disease" and "chronic otitis media" predictions).

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Infectious otitis media |
| TxGNN Prediction Score | 0.9996 |
| Evidence Level | L5 |
| Singapore Market Status | Not in the current HSA register of therapeutic products (data.gov.sg listing) – registrations no longer listed are not included in this data |
| Number of Registrations | 0 (valid: 0) |
| Recommended Decision | Hold |

---

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of pyrazinamide as: Fatty acid synthase inhibitor; 70S ribosome inhibitor ([ChEMBL CHEMBL614 (pyrazinamide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL614), CC BY-SA 3.0; accessed 2026-11-19.) Based on known information, pyrazinamide is a component of standard multi-drug anti-tuberculosis regimens, its efficacy in tuberculosis has been established, and it acts only against *Mycobacterium tuberculosis*.

The prediction is therefore only plausible for **tuberculous otitis media**, a rare extrapulmonary form of TB. Common bacterial otitis media is not covered by pyrazinamide. The very high TxGNN score comes from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

Other ear-related predictions fall into three groups:
- **TB-linked, supported only by case reports:** middle ear disease, chronic otitis media, suppurative otitis media. These are extensions of the existing TB indication and not true repurposing.
- **No plausible mechanism:** non-suppurative, allergic, cholesterol granuloma, otosalpingitis and infectious otitis interna. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.
- **Non-ear prediction:** Lyme disease (rank 9) has no direct clinical evidence for pyrazinamide.

---

## Clinical Trial Evidence

Currently no related clinical trials registered.

---

## Literature Evidence

No literature was retrieved for infectious otitis media itself. The closest evidence, retrieved for related ear predictions, is shown below. All items are case-level or non-clinical; none evaluates pyrazinamide efficacy in a controlled way.

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [26785789](https://pubmed.ncbi.nlm.nih.gov/26785789/) | 2013 | Case report | Int J Mycobacteriol | 55-year-old woman with nasal and middle ear TB treated with rifampicin, isoniazid and pyrazinamide for 9 months; no recurrence after one year |
| [15168420](https://pubmed.ncbi.nlm.nih.gov/15168420/) | 2004 | Case report | Am J Kidney Dis | Tuberculous otitis media in a renal transplant recipient after repeated empiric antibiotic treatment for chronic otitis media |
| [41783873](https://pubmed.ncbi.nlm.nih.gov/41783873/) | 2026 | Case report | Cureus | Otorrhea with an unexpected TB cause; TB otitis media is rare and often diagnosed late |
| [41262919](https://pubmed.ncbi.nlm.nih.gov/41262919/) | 2025 | Case report | Front Pediatr | Extensive orbitofacial TB in a child with MHC class II deficiency (only loosely related to otitis media) |
| [8011030](https://pubmed.ncbi.nlm.nih.gov/8011030/) | 1994 | Case series | Laryngo-Rhino-Otologie | 12 patients with TB first found in the head and neck area, including one with middle ear involvement |
| [1985808](https://pubmed.ncbi.nlm.nih.gov/1985808/) | 1991 | Case report | Dtsch Med Wochenschr | Multiorgan TB with sacroiliitis and severe earache (only loosely related) |
| [21439219](https://pubmed.ncbi.nlm.nih.gov/21439219/) | 2011 | Animal study | J Am Assoc Lab Anim Sci | Torticollis in mice infected with *M. tuberculosis*, including mice on pyrazinamide-containing regimens |
| [2527907](https://pubmed.ncbi.nlm.nih.gov/2527907/) | 1989 | Review | Infect Dis Clin North Am | General overview of new uses for old antibiotics, including pyrazinamide (Lyme disease prediction) |
| [38792737](https://pubmed.ncbi.nlm.nih.gov/38792737/) | 2024 | Clinical report | Microorganisms | Dapsone combination therapy for chronic Lyme disease; not about pyrazinamide |

---

<!-- review:begin sg-lt-20261225-pyrazinamide-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Pyrazinamide as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT03474198](https://clinicaltrials.gov/study/NCT03474198) | Two-month Regimens Using Novel Combinations to Augment Treatment Effectiveness for Drug-sensitive Tuberculosis | Phase 2/3 | Completed | 675 | National University Hospital | 2018-03-21 – 2022-01-20 |
| [NCT04504851](https://clinicaltrials.gov/study/NCT04504851) | Rosuvastatin Evaluation as a Tuberculosis Treatment Adjunct | Phase 2 | Unknown | 154 | National University Hospital, Singapore | 2020-08-12 – 2021-03-31 |
| [NCT02602509](https://clinicaltrials.gov/study/NCT02602509) | Evaluating Celecoxib Activity in Mycobacterium Tuberculosis: A Whole Blood Bactericidal Activity Study in Healthy Volunteers | Phase 1 | Completed | 18 | National University Hospital | 2015-11 – 2016-02 |
| [NCT02700347](https://clinicaltrials.gov/study/NCT02700347) | Whole Blood Bactericidal Activity Against Mycobacterium Tuberculosis of Pyrazinamide Plus Allopurinol in Healthy Volunteers | Phase 1 | Completed | 12 | National University Hospital, Singapore | 2016-02 – 2016-04 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 4 trials found, 4 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-pyrazinamide-1 -->

## Singapore Market Information

<!-- licenses:begin -->

No registration was found in the HSA listing of registered therapeutic products used for this report.

<!-- licenses:end -->

---

## Safety Considerations

Please refer to the package insert for safety information.

Based on the knowledge graph (not label text), the following conditions are linked to pyrazinamide as contraindications or cautions:
- **Liver:** liver disease, liver failure, acute liver failure, hepatitis
- **Metabolic:** diabetes mellitus, diabetic ketoacidosis, gout
- **Porphyria:** porphyria, inherited porphyria, porphyrin metabolism disease
- **Other:** gallbladder disease, peripheral nervous system disease, peripheral neuropathy, substance abuse/dependence, slow acetylator status

**Drug interactions:** 56 interactions were found in total. Moderate-level ones include picosulfuric acid and naltrexone. Others are of unknown severity, including pantoprazole, omeprazole, lansoprazole, prednisone, prednisolone, amphotericin B, vancomycin, metronidazole, streptomycin, glyburide and acetylsalicylic acid.

---

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The TxGNN score is very high, but there are no trials and no literature for infectious otitis media. Pyrazinamide works only against mycobacteria, so any benefit would be limited to the rare tuberculous otitis media, which is already covered by the existing TB indication through standard multi-drug therapy. This is an extension of the TB indication and not a true new use.

**To proceed, the following is needed:**
- Mechanism of action data
- Package insert warnings and contraindications from the HSA (a blocking gap for safety screening)
- Confirmation that the target is tuberculous otitis media specifically, with pathogen-specific evidence (such as culture or PCR-confirmed cases)
- Controlled or cohort data on anti-TB regimens that include pyrazinamide for tuberculous ear disease
- Hepatotoxicity monitoring plan, given the liver-related contraindications

<!-- review:begin sg-lic-20261106-pyrazinamide-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Package insert warnings and contraindications from the HSA (a blocking gap for safety screening) / Approved indication text for the Singapore licence" Removed: it conflicted with the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-pyrazinamide-1 -->

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Approved indication text for the Singapore licence" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL614 (pyrazinamide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL614) |
| 2026-12-25 | Registered trials in Singapore: 4 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


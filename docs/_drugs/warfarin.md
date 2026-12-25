---
layout: default
title: Warfarin
parent: Low Evidence (L5)
nav_order: 1079
drugbank_id: DB00682
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-20
monitor_inn: "Warfarin"
predicted_indications: ["heparin cofactor 2 deficiency", "factor 5 excess with spontaneous thrombosis", "antithrombin deficiency type 2", "thrombophilia", "rheumatoid arthritis", "breast fibrocystic disease", "benign mammary dysplasia"]
description: "Warfarin: predicted new indication Top-ranked: heparin cofactor 2 deficiency. Best-supported: thrombophilia (heparin cofactor 2 deficiency) (evidence level L5). Approved use: Not recorded in the loca…"
---

# Warfarin
{: .fs-9 }

Evidence Level: **L5** | Predicted Indications: **7** 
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

## Warfarin: Top-ranked: heparin cofactor 2 deficiency. Best-supported: thrombophilia (heparin cofactor 2 deficiency)
{: .text-alpha }

## One-Sentence Summary

Warfarin is an oral vitamin K antagonist anticoagulant, originally used to treat pulmonary embolism, thrombotic disease and intracranial embolism.
The TxGNN model's top-ranked prediction is **heparin cofactor 2 deficiency**, but that prediction rests on only three case reports. The best-supported predicted indication is **thrombophilia** (rank 4), with **1 Phase 3 clinical trial** and **18 publications**, so this report evaluates thrombophilia as the primary candidate and covers the other predictions briefly.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Top-ranked: heparin cofactor 2 deficiency. Best-supported: thrombophilia (heparin cofactor 2 deficiency) |
| TxGNN Prediction Score | 0.9987 |
| Evidence Level | L5 or L4 for most predictions; thrombophilia is rated L1 in the underlying data, but this is overstated (see below) |
| Singapore Market Status | Marketed (valid licences: 6 of 6) |
| Number of Registrations | 6 (valid: 6) |
| Recommended Decision | Proceed with Guardrails (thrombophilia only); Hold or Research Question for the others |

> **Note on the evidence level:** The only trial for thrombophilia (NCT00895505) is a Phase 3 trial of unknown status. It tests a D-dimer-guided strategy for extending anticoagulation, not warfarin against placebo in thrombophilia. A conservative reading is therefore closer to L3, since the support is mainly reviews and management articles.

---

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for warfarin: "Warfarin acts by inhibiting the synthesis of vitamin K-dependent clotting factors, which include Factors II, VII, IX, and X, and the anticoagulant proteins C and S. Vitamin K is an essential cofactor for the post ribosomal synthesis of the vitamin K-dependent clotting factors. Vitamin K promotes the biosynthesis of γ-carboxyglutamic acid residues in the proteins that are essential for biological activity." ([DailyMed: Jantoven (warfarin sodium) prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=19a69a72-ac5d-45d5-a94d-a5aaecbe4730), label version 2026-10-28; accessed 2026-11-19.) Based on known pharmacology, warfarin inhibits vitamin K epoxide reductase and so reduces synthesis of the vitamin K-dependent clotting factors II, VII, IX and X. Its efficacy in venous thromboembolism is well established.

Thrombophilia is a hypercoagulable state, either inherited (antithrombin, protein C or protein S deficiency, factor V Leiden) or acquired (such as antiphospholipid syndrome). Patients with it have recurrent thrombosis, which is the same problem warfarin already treats. The link is to the thrombotic phenotype and not to correcting the underlying defect. Reviews support its use for long-term secondary prevention, usually after initial heparin.

The same logic applies to the other thrombosis-related predictions (heparin cofactor 2 deficiency, antithrombin deficiency type 2, factor 5 excess), but the supporting evidence is thin:

- **Heparin cofactor 2 deficiency:** three small case or family reports.
- **Antithrombin deficiency type 2:** one case report.
- **Factor 5 excess with spontaneous thrombosis:** no trials or literature. The high score probably reflects network proximity to thrombosis indications and is not independent evidence.

Several other predictions look like artifacts rather than real signals:

- **Rheumatoid arthritis:** all four trials are Phase 1 drug-interaction studies in which warfarin is only a probe substrate.
- **Breast fibrocystic disease, benign mammary dysplasia, apocrine adenosis and blunt duct adenosis:** these show no plausible mechanism. The only literature is a danazol–warfarin interaction report.
- **Migraine:** several case reports describe improvement on warfarin, likely confounded by underlying conditions such as patent foramen ovale or antiphospholipid syndrome. No controlled trial exists, and bleeding risk is a major barrier. This is hypothesis-generating only.

---

## Clinical Trial Evidence

Trials for the best-supported prediction, thrombophilia:

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00895505](https://clinicaltrials.gov/study/NCT00895505) | Phase 3 | Unknown | 300 | Tests whether D-dimer testing can tailor the duration of oral anticoagulation after an unprovoked deep vein thrombosis, in a randomised controlled design. It is relevant to anticoagulation, but is not a head-to-head test of warfarin in a defined thrombophilia population. |

Trials for other predictions (none test warfarin as a treatment):

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT01311622](https://clinicaltrials.gov/study/NCT01311622) | Phase 1 | Completed | 15 | Fostamatinib–warfarin pharmacokinetic and pharmacodynamic interaction in healthy subjects (rheumatoid arthritis) |
| [NCT04246762](https://clinicaltrials.gov/study/NCT04246762) | Phase 1 | Completed | 17 | Effect of olokizumab on CYP probe substrates, including S-warfarin, in rheumatoid arthritis |
| [NCT01636557](https://clinicaltrials.gov/study/NCT01636557) | Phase 1 | Completed | 12 | Effect of sirukumab on CYP enzyme activity, with warfarin as a probe (rheumatoid arthritis) |
| [NCT05392127](https://clinicaltrials.gov/study/NCT05392127) | Phase 1 | Completed | 24 | Effect of SHR0302 on CYP substrates, including S-warfarin, in healthy volunteers (rheumatoid arthritis) |
| [NCT01431326](https://clinicaltrials.gov/study/NCT01431326) | N/A | Completed | 3,520 | Pediatric pharmacokinetics of understudied drugs given as standard of care (migraine); not designed to test warfarin for migraine |

---

## Literature Evidence

Thrombophilia (reviews and management articles):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [39233011](https://pubmed.ncbi.nlm.nih.gov/39233011/) | 2024 | Review | J Thromb Haemost | ISTH communication on DOACs for secondary VTE prevention in severe thrombophilia; evidence comes only from cohort or single-centre studies |
| [33141212](https://pubmed.ncbi.nlm.nih.gov/33141212/) | 2020 | Review | JAMA | Diagnosis and treatment of lower extremity VTE; recurrence rates of 20–36% over 10 years |
| [15706484](https://pubmed.ncbi.nlm.nih.gov/15706484/) | 2005 | Review | Semin Thromb Hemost | Management options for thrombophilias; inherited thrombophilia should not alter anticoagulant intensity |
| [12871277](https://pubmed.ncbi.nlm.nih.gov/12871277/) | 2003 | Review | J Thromb Haemost | Management of thrombophilia and uncertainty about how genetic test results should guide care |
| [12787539](https://pubmed.ncbi.nlm.nih.gov/12787539/) | 2003 | Review | Best Pract Res Clin Obstet Gynaecol | Anticoagulation in pregnancy for inherited thrombophilias; treatment-dose LMWH is favoured for high-risk women |
| [10718793](https://pubmed.ncbi.nlm.nih.gov/10718793/) | 2000 | Case report/Review (safety) | Br J Surg | Warfarin-induced skin necrosis, a rare complication (0.01–0.1%) |

Other predictions (case-level evidence only):

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [2214444](https://pubmed.ncbi.nlm.nih.gov/2214444/) | 1990 | Case report | Kyobu Geka | Right ventricular thrombosis due to familial heparin cofactor II deficiency |
| [2033902](https://pubmed.ncbi.nlm.nih.gov/2033902/) | 1991 | Case report | Nihon Kyobu Shikkan Gakkai Zasshi | Congenital antithrombin deficiency with pulmonary infarction, treated with warfarin for 7 years |
| [29582922](https://pubmed.ncbi.nlm.nih.gov/29582922/) | 2017 | Case report | Hamostaseologie | Unprovoked VTE in a young patient with antithrombin type IIB deficiency |
| [22222938](https://pubmed.ncbi.nlm.nih.gov/22222938/) | 2012 | Review/Case series | Neurol Sci | Migraine remission on warfarin; discusses anticoagulants for migraine prophylaxis |
| [28960288](https://pubmed.ncbi.nlm.nih.gov/28960288/) | 2017 | Case report | Headache | Migraine with aura resolved on warfarin but not on apixaban |
| [16716139](https://pubmed.ncbi.nlm.nih.gov/16716139/) | 2006 | Case report/Review | Pharmacotherapy | Leflunomide–warfarin interaction (a 22% warfarin dose reduction was needed) |

---

<!-- review:begin sg-lt-20261225-warfarin-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Warfarin as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT00412984](https://clinicaltrials.gov/study/NCT00412984) | Apixaban for the Prevention of Stroke in Subjects With Atrial Fibrillation | Phase 3 | Completed | 20976 | Local Institution | 2006-12-31 – 2011-05-25 |
| [NCT00262600](https://clinicaltrials.gov/study/NCT00262600) | Randomized Evaluation of Long Term Anticoagulant Therapy (RE-LY) With Dabigatran Etexilate | Phase 3 | Completed | 18113 | 1160.26.1531 Boehringer Ingelheim Investigational Site · 1160.26.1532 Boehringer Ingelheim Investigational Site | 2005-12 |
| [NCT00403767](https://clinicaltrials.gov/study/NCT00403767) | An Efficacy and Safety Study of Rivaroxaban With Warfarin for the Prevention of Stroke and Non-Central Nervous System Systemic Embolism in Patients Wi… | Phase 3 | Completed | 14269 | Singapore | 2006-12 – 2010-09 |
| [NCT00986154](https://clinicaltrials.gov/study/NCT00986154) | Comparative Investigation of Low Molecular Weight (LMW) Heparin/Edoxaban Tosylate (DU176b) Versus (LMW) Heparin/Warfarin in the Treatment of Symptomat… | Phase 3 | Completed | 8292 | Investigational Site 5900 · Investigational Site 5902 | 2009-10 – 2013-04 |
| [NCT00643201](https://clinicaltrials.gov/study/NCT00643201) | Efficacy and Safety Study of Apixaban for the Treatment of Deep Vein Thrombosis or Pulmonary Embolism | Phase 3 | Completed | 5614 | Local Institution | 2008-07 – 2013-03 |
| [NCT02164864](https://clinicaltrials.gov/study/NCT02164864) | Evaluation of Dual Therapy With Dabigatran vs. Triple Therapy With Warfarin in Patients With AF That Undergo a PCI With Stenting (REDUAL-PCI) | Phase 3 | Completed | 2725 | National University Hospital · National Heart Center | 2014-07-22 – 2017-06-05 |
| [NCT00680186](https://clinicaltrials.gov/study/NCT00680186) | Phase III Study Testing Efficacy & Safety of Oral Dabigatran Etexilate vs Warfarin for 6 m Treatment for Acute Symp Venous Thromboembolism (VTE) | Phase 3 | Completed | 2589 | 1160.46.65001 Boehringer Ingelheim Investigational Site · 1160.46.65002 Boehringer Ingelheim Investigational Site · 1160.46.65003 Boehringer Ingelheim Investigational Site | 2008-04 |
| [NCT00700895](https://clinicaltrials.gov/study/NCT00700895) | Assessing the Clinical Benefits of a Pharmacogenetics-Guided Dosing Regiment for Calculating Warfarin Maintenance Dose | Phase 3 | Unknown | 320 | National University Hospital | 2006-08 – 2017-08 |
| [NCT00448214](https://clinicaltrials.gov/study/NCT00448214) | Direct Factor Xa Inhibitor YM150 for Prevention of Stroke in Subjects With Non-Valvular Atrial Fibrillation | Phase 2 | Completed | 448 | Singapore | 2007-03 – 2008-10 |
| [NCT00806624](https://clinicaltrials.gov/study/NCT00806624) | DU-176b Phase 2 Dose Finding Study in Subjects With Non-valvular Atrial Fibrillation | Phase 2 | Completed | 234 | Singapore | 2007-10 – 2009-11 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 10 trials found, 10 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-warfarin-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN08019P | MAREVAN TABLET 3 mg (NEW ZEALAND) | TABLET | Valid |
| SIN08146P | MAREVAN TABLET 1 mg (NEW ZEALAND) | TABLET | Valid |
| SIN08147P | MAREVAN TABLET 5 mg (NEW ZEALAND) | TABLET | Valid |
| SIN13515P | Apo-Warfarin 1mg Tablet | TABLET | Valid |
| SIN13516P | Apo-Warfarin 2mg Tablet | TABLET | Valid |

Showing 5 of 6 HSA registrations.

<!-- licenses:end -->

The registrations are for single-ingredient oral tablets; the Quick Overview and the table above show their current number and status.

<!-- review:begin sg-lic-20261124b-warfarin-1 -->

> **Review correction (2026-12-01)**: Originally stated: "Six single-ingredient oral tablet licences are valid in total; the Marevan 3 mg tablet (SIN08019P) is the one not shown above." Removed: the licence(s) named here as additional to the table are already shown in the program-generated table above (HSA register of therapeutic products as of 2026-11-06), so the sentence no longer matches the table. The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Updated 2026-12-01: fixed licence counts or status removed; the current number and status are in the Quick Overview and the table under Singapore Market Information. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261124b-warfarin-1 -->

---

<!-- review:begin sg-lf-20261225-warfarin-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Warfarin contain 6 registrations: 6 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 6 |
| Route of administration | ORAL | 6 |
| Forensic classification | Prescription Only | 6 |
| Formulation | Single-ingredient product | 6 |
| Registrant | APEX PHARMA MARKETING PTE. LTD. | 3 |
| Registrant | PHARMAFORTE SINGAPORE PTE LTD | 3 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 6 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-warfarin-1 -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph** (these come from drug-disease relationships, not from label text): hypertension, liver failure and liver disease, congestive heart failure, hypothyroidism, nephrotic syndrome, impaired renal function, blood coagulation disease, psychotic and mental disorders, anaemia, cholestasis, hyperlipidaemia, chronic diarrhoeal disease, bone and connective tissue disease, and substance abuse/dependence. They should be checked against the actual package insert.
- **Drug Interactions:** 100 interactions were recorded. The most significant are the **Major** interactions with **acetylsalicylic acid (aspirin)** and **metronidazole**. Many **Moderate** interactions are also listed, including ranitidine, rabeprazole, doxycycline, amoxicillin, metformin, bupropion, aprepitant, mesalazine, chenodeoxycholic acid and several corticosteroids (hydrocortisone, dexamethasone, betamethasone, triamcinolone, budesonide).
- **Skin necrosis:** warfarin-induced skin necrosis has been reported, particularly in protein C deficiency, which is relevant in thrombophilia.
- **Pregnancy:** warfarin is generally avoided because of teratogenicity; LMWH is preferred.
- **Bleeding risk** is a major barrier to any prophylactic or off-label use.

Package insert warnings and contraindications were not available in the data compiled for this report. Please refer to the package insert for the full safety information.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails** (thrombophilia only). **Hold** for rheumatoid arthritis, factor 5 excess and the breast-related predictions. **Research Question** for heparin cofactor 2 deficiency, antithrombin deficiency type 2 and migraine.

**Rationale:**
- Thrombophilia is the only prediction where the mechanism, an established anticoagulant role in VTE secondary prevention, and a Phase 3 trial all point the same way. However, the trial is indirect and its status is unknown, so the evidence is partial.
- Rheumatoid arthritis and the breast-related predictions look like false positives driven by drug-interaction literature; their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence. The rare deficiencies rest only on case reports.

**To proceed, the following is needed:**
- The package insert warnings and contraindications from the HSA website; this is a blocking gap for safety screening.
- Detailed mechanism of action data from DrugBank.
- Direct comparative evidence for warfarin versus DOACs or LMWH in defined thrombophilia subgroups (for example antithrombin, protein C or protein S deficiency, and antiphospholipid syndrome).
- A bleeding and INR monitoring plan, with special attention to pregnancy, protein C deficiency (skin necrosis) and the major interactions with aspirin and metronidazole.
- Confirmation of the approved indication text on the Singapore licences.

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Jantoven (warfarin sodium) prescribing information, Upsher-Smith Laboratories, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=19a69a72-ac5d-45d5-a94d-a5aaecbe4730) |
| 2026-12-01 | Removed: "the Marevan 3 mg tablet (SIN08019P) is the one not shown above" | Corrected (revised 2026-12-01; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 6 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 10 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


---
layout: default
title: Ritonavir
parent: Medium Evidence (L3-L4)
nav_order: 876
evidence_level: L4
indication_count: 3
last_modified_at: 2026-11-20
monitor_inn: "Ritonavir"
predicted_indications: ["simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter"]
description: "Ritonavir: predicted new indication Simian immunodeficiency virus infection (evidence level L4). In Singapore: 5 HSA registrations (5 valid)"
---

# Ritonavir
{: .fs-9 }

Evidence Level: **L4** | Predicted Indications: **3** 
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

## Ritonavir: Simian immunodeficiency virus infection
{: .text-alpha }

## One-Sentence Summary

Ritonavir is an HIV protease inhibitor and pharmacokinetic booster, originally used to treat HIV/AIDS and chronic hepatitis C (as part of combination regimens).
The TxGNN model's top-ranked prediction is **simian immunodeficiency virus (SIV) infection**, a primate model of HIV.
There are **no clinical trials** and **11 publications** (all preclinical or laboratory-based) supporting this prediction, so it has little direct clinical repurposing value.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Simian immunodeficiency virus infection |
| TxGNN Prediction Score | 0.9992 |
| Evidence Level | L4 |
| Singapore Market Status | Marketed (valid licences: 5 of 5) |
| Number of Registrations | 5 (valid: 5) |
| Recommended Decision | Hold |

## Why is This Prediction Reasonable?

According to the Mechanism of Action and Microbiology sections of the US FDA-approved prescribing information for ritonavir: "Ritonavir is an antiretroviral drug. […] Ritonavir is a peptidomimetic inhibitor of the HIV-1 protease. Inhibition of HIV protease renders the enzyme incapable of processing the Gag-Pol polyprotein precursor which leads to production of non-infectious immature HIV particles." ([DailyMed: Norvir (ritonavir) prescribing information, AbbVie Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2849298e-de6e-47bb-8194-56e075b33fc3), label version 2026-07-23; accessed 2026-11-19.) Based on known information, ritonavir is an HIV protease inhibitor and a CYP3A4 inhibitor used to boost other protease inhibitors, and its efficacy in HIV infection is established. Mechanistically, it may be applicable to SIV.

SIV is a lentivirus closely related to HIV, and its protease is inhibited by HIV protease inhibitors, though susceptibility varies. A laboratory study found ritonavir inhibited SIVmac239 with a 50% effective concentration of about 13 nM, compared with about 25 nM for HIV-1. Macaque studies of combination antiretroviral therapy also support biological plausibility.

However, SIV infection is an animal model of the disease ritonavir already treats. This is best read as a preclinical validation of the existing HIV indication, not a new human indication. The model's other top predictions (feline AIDS, a genetic neurodevelopmental disorder) have no supporting evidence. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

## Clinical Trial Evidence

Currently no related clinical trials registered for SIV infection.

For context, the other predicted indications with clinical trial data are summarised below:

| Predicted Indication | Evidence | Interpretation |
|------|------|------|
| Congenital HIV | 1 Phase 3 randomized trial ([NCT00102960](https://clinicaltrials.gov/study/NCT00102960), n=377, completed) of antiretroviral strategies in infants | Extension of the existing HIV indication to a specific population; the trial compares strategies, not ritonavir alone |
| Hepatitis B virus infection | 10 trials, mostly small, open-label, PK or DDI studies where ritonavir acts as a booster (e.g. [NCT03638076](https://clinicaltrials.gov/study/NCT03638076), Phase 2, n=20) | No intrinsic anti-HBV activity established |
| AIDS related complex | 3 trials, including a pilot HAART study ([NCT00001075](https://clinicaltrials.gov/study/NCT00001075), n=55) | On-label HIV use, not true repurposing |
| Hepatitis A virus infection | Many HCV/HIV trials of ritonavir-boosted regimens | Not HAV studies; association likely driven by the shared "hepatitis" label |

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [12709355](https://pubmed.ncbi.nlm.nih.gov/12709355/) | 2003 | In vitro | Antimicrob Agents Chemother | SIVmac239 inhibited by ritonavir (EC50 ~13 nM), comparable to HIV-1 (~25 nM) |
| [15040537](https://pubmed.ncbi.nlm.nih.gov/15040537/) | 2004 | In vitro | Antivir Ther | Activity of approved anti-HIV drugs against HIV-2, SIV and SHIV strains |
| [16973590](https://pubmed.ncbi.nlm.nih.gov/16973590/) | 2006 | Animal study (macaque) | J Virol | Rapid viral decay in SIV-infected macaques on quadruple antiretroviral therapy |
| [22737073](https://pubmed.ncbi.nlm.nih.gov/22737073/) | 2012 | Animal study (macaque) | PLoS Pathog | Highly intensified ART gave long-term viral suppression in a simian AIDS model |
| [34903055](https://pubmed.ncbi.nlm.nih.gov/34903055/) | 2021 | Animal study | mBio | Lentiviral infection persists in brain despite effective ART |
| [25033210](https://pubmed.ncbi.nlm.nih.gov/25033210/) | 2014 | Animal study | PLoS One | cART plus the HDAC inhibitor SAHA in SIV-infected rhesus macaques |
| [12951220](https://pubmed.ncbi.nlm.nih.gov/12951220/) | 2003 | Animal study | J Virol Methods | AZT, 3TC and lopinavir/ritonavir effects on the CD8 subset in SHIV-infected monkeys |
| [17350308](https://pubmed.ncbi.nlm.nih.gov/17350308/) | 2007 | Animal model development | Microbes Infect | A novel SHIV with HIV-1 protease as a tool for testing protease inhibitors in macaques |

<!-- review:begin sg-lt-20261225-ritonavir-1 -->

## Clinical Trials Registered in Singapore

This table lists interventional clinical trials registered on ClinicalTrials.gov that name Ritonavir as a studied intervention and that have at least one trial site in Singapore. It is not the same as the “Clinical Trial Evidence” section on this page: that section covers trials of the indications predicted by the model, with no country filter, while this table answers whether this drug has registered trials in Singapore. Trial titles and site names are quoted from the registry entry and are not translated. A registered trial is not evidence that the drug works for that indication, and it does not change the evidence level or the recommendation on this page.

| Registry ID | Trial title | Phase | Status | Enrolment | Trial site in Singapore | Period |
|------|------|------|------|------|------|------|
| [NCT00931463](https://clinicaltrials.gov/study/NCT00931463) | A Trial of 2 Options for Second Line Combination Antiretroviral Therapy Following Virological Failure of a Standard Non-nucleoside Reverse Transcripta… | Phase 4 | Completed | 558 | Tan Tock Seng Hospital | 2009-09 – 2013-08 |
| [NCT01003990](https://clinicaltrials.gov/study/NCT01003990) | Roll-Over Protocol To Provide Atv And/Or Truvada For Extended Access | Phase 3 | Completed | 710 | Local Institution | 2002-10 – 2016-02 |
| [NCT00262522](https://clinicaltrials.gov/study/NCT00262522) | Study of Lopinavir/Ritonavir Tablets Versus Soft Gel Capsules and Once Daily Versus Twice Daily Administration, When Coadministered With Nucleoside Re… | Phase 3 | Completed | 664 | Site Reference ID/Investigator# 5163 | 2005-11 – 2008-07 |
| [NCT00043966](https://clinicaltrials.gov/study/NCT00043966) | Study of Lopinavir, Ritonavir, Tenofovir and Emtricitabine in HIV-Infected Antiretroviral Naïve Subjects | Phase 3 | Completed | 200 | Tan Tock Seng Hospital | 2002-07 |
| [NCT01140412](https://clinicaltrials.gov/study/NCT01140412) | Pharmacokinetic Interaction Between Maraviroc And Fosamprenavir/Ritonavir In Healthy Subjects | Phase 1 | Terminated | 14 | Pfizer Investigational Site | 2010-07 – 2010-10 |

Source: ClinicalTrials.gov (filter AREA[LocationCountry]Singapore AND AREA[StudyType]INTERVENTIONAL); 5 trials found, 5 shown, ordered by phase and enrolment. Accessed 2026-12-25.

<!-- review:end sg-lt-20261225-ritonavir-1 -->

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN14288P | Norvir Tablets 100 mg | TABLET, FILM COATED | Valid |
| SIN11492P | KALETRA ORAL SOLUTION | SYRUP | Valid |
| SIN13250P | Kaletra Tablet 200mg/50mg | TABLET, FILM COATED | Valid |
| SIN16877P | PAXLOVID FILM-COATED TABLETS | TABLET, FILM COATED | Valid |
| SIN17428P | PAXLOVID (NIRMATRELVIR AND RITONAVIR) FILM-COATED TABLETS | TABLET, FILM COATED | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-ritonavir-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Ritonavir contain 5 registrations: 5 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET, FILM COATED | 4 |
| Dosage form | SYRUP | 1 |
| Route of administration | ORAL | 5 |
| Forensic classification | Prescription Only | 5 |
| Formulation | Combination product | 4 |
| Formulation | Single-ingredient product | 1 |
| Registrant | ABBVIE PTE. LTD. | 3 |
| Registrant | PFIZER PRIVATE LIMITED | 2 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 5 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-ritonavir-1 -->

## Safety Considerations

- **Contraindications flagged in the knowledge graph (not label text):** long QT syndrome and torsades de pointes, other cardiac conduction disorders (AV block, sudden cardiac arrest), coronary artery disease and cardiomyopathy, pancreatitis, liver disease and cirrhosis, gallbladder disease, diabetes and hyperglycaemia (including diabetic ketoacidosis), hypertriglyceridaemia and familial hyperlipidaemia, hyperbilirubinaemia (including Gilbert syndrome), gout, potassium deficiency, chronic hepatitis B and haemophilia.
- **Drug interactions:** 100 interactions were identified. Major-level interactions in the data include loperamide, triamcinolone and budesonide. Moderate-level ones include metformin and other antidiabetics, other corticosteroids (hydrocortisone, dexamethasone, betamethasone), clarithromycin, metronidazole, bupropion, aprepitant, alosetron and lorcaserin. Ritonavir is a strong CYP3A4 inhibitor, so interaction screening is essential.
- **Population-specific signals from the literature:** adrenal dysfunction in infants exposed to lopinavir/ritonavir, and birth-defect surveillance in pregnancy.

Please refer to the package insert for full warnings, as label text was not available for this report.

## Conclusion and Next Steps

**Decision: Hold**

**Rationale:**
The SIV prediction rests on laboratory and macaque studies only, with no human trials. SIV is an animal model of HIV, which ritonavir already treats, so it offers no new clinical indication. The other high-scoring predictions are either on-label HIV uses, indirect evidence from ritonavir used as a booster, or unsupported. Their scores come from the TxGNN model (deep learning) and may reflect similarities the model learned between related diseases, not biological evidence.

**To proceed, the following is needed:**
- Singapore package insert warnings and contraindications (HSA)
- Mechanism of action data (DrugBank)
- For any human indication of interest (e.g. hepatitis E), controlled clinical data and a DDI plan for immunosuppressed and transplant patients

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: Norvir (ritonavir) prescribing information, AbbVie Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=2849298e-de6e-47bb-8194-56e075b33fc3) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 5 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |
| 2026-12-25 | Registered trials in Singapore: 5 (selected from ClinicalTrials.gov by the country of the trial site) | Added a sourced section | [ClinicalTrials.gov](https://clinicaltrials.gov/) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


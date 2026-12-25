---
layout: default
title: Acyclovir
parent: Low Evidence (L5)
nav_order: 37
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-20
description: "Acyclovir: predicted new indication Punctate epithelial keratoconjunctivitis (evidence level L5). Approved use: Herpes simplex infection, herpes zoster, chickenpox, herpes labialis…"
monitor_inn: "Acyclovir"
predicted_indications: ["punctate epithelial keratoconjunctivitis", "common wart", "post-infectious neuralgia", "hepatitis C induced liver cirrhosis", "eosinophilic pustular folliculitis", "sequela of COVID-19", "vulvovaginal candidiasis", "papular urticaria", "disease of orbital region", "epidemic keratoconjunctivitis"]
---

# Acyclovir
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

## Acyclovir: From Herpes Simplex Infection to Punctate Epithelial Keratoconjunctivitis
{: .text-alpha }

## One-Sentence Summary

Acyclovir is an antiviral drug originally used to treat herpes simplex infections, herpes zoster, chickenpox, herpes labialis, herpes simplex encephalitis and genital herpes.
The TxGNN model predicts it may be effective for **punctate epithelial keratoconjunctivitis**, but **no clinical trials** and only **2 publications** (case series on unrelated eye conditions) currently support this specific prediction.
Among the other predictions for this drug, **common wart** (intralesional use) has the strongest evidence, with **4 clinical trials** and **20 publications**.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Herpes simplex infection, herpes zoster, chickenpox, herpes labialis, herpes simplex encephalitis, genital herpes (the registration records compiled for this report contain no approved indication text) |
| Predicted New Indication | Punctate epithelial keratoconjunctivitis |
| TxGNN Prediction Score | 0.9967 |
| Evidence Level | L5 |
| Singapore Market Status | Marketed (valid licences: 34 of 34) |
| Number of Registrations | 34 (valid: 34) |
| Recommended Decision | Hold |

> **Note:** The top-ranked prediction has no supporting evidence. The second-ranked prediction, **common wart**, has the strongest evidence (L2) and is discussed below as the most promising repurposing direction.

## Why is This Prediction Reasonable?

According to the Mechanism of Action section of the US FDA-approved prescribing information for acyclovir: "Acyclovir is a synthetic purine nucleoside analogue with in vitro and in vivo inhibitory activity against herpes simplex virus types 1 (HSV-1), 2 (HSV-2), and varicella-zoster virus (VZV). The inhibitory activity of acyclovir is highly selective due to its affinity for the enzyme thymidine kinase (TK) encoded by HSV and VZV." ([DailyMed: acyclovir prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=499c6a98-0614-4ded-8526-909942bae8a4), label version 2026-06-26; accessed 2026-11-19.) From general pharmacology, acyclovir is a nucleoside analogue that is phosphorylated by viral thymidine kinase and then inhibits herpesvirus DNA polymerase. Its efficacy in herpes infections is well established.

**Punctate epithelial keratoconjunctivitis (top prediction):** Punctate epithelial keratitis can have a herpetic cause, so the link is plausible but indirect. The two retrieved papers concern microsporidial keratoconjunctivitis and corneal lipidosis in AIDS. Neither is an acyclovir-responsive condition, so the prediction rests on the model score alone.

**Common wart (best-supported prediction):** Warts are caused by HPV, which has no thymidine kinase of its own, so the classical acyclovir mechanism does not directly apply. Proposed explanations for intralesional acyclovir include inhibition of viral DNA synthesis in lesional cells and a local immune-modulating effect. Several comparative trials, including a Phase 2/3 randomised trial against cryotherapy, show clinical activity.

**Other predictions** are weakly supported:
- Post-infectious neuralgia, COVID-19 sequelae and epidemic keratoconjunctivitis have only indirect links.
- Hepatitis C cirrhosis, vulvovaginal candidiasis, eosinophilic pustular folliculitis and papular urticaria have no antiviral rationale and are likely model artefacts.
- Disease of the orbital region mostly captures herpetic eye disease, which is already an on-label use, so it is not a novel signal.

## Clinical Trial Evidence

No clinical trials are registered for punctate epithelial keratoconjunctivitis. The trials below relate to the best-supported prediction, **common wart**:

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT06261684](https://clinicaltrials.gov/study/NCT06261684) | Phase 2/3 | Unknown | 92 | Randomised trial of intralesional acyclovir vs cryotherapy in plantar warts; results published in 2026 (PMID 40889709) |
| [NCT05429151](https://clinicaltrials.gov/study/NCT05429151) | Phase 4 | Unknown | 40 | Intralesional acyclovir vs Candida antigen in plantar warts |
| [NCT07448844](https://clinicaltrials.gov/study/NCT07448844) | Phase 4 | Recruiting | 40 | Intralesional vitamin D3 vs acyclovir in cutaneous viral warts; results not yet available |
| [NCT05324904](https://clinicaltrials.gov/study/NCT05324904) | Not applicable | Unknown | 44 | Intralesional vitamin D3 vs acyclovir in plantar warts |

Trials for the broader "disease of the orbital region" category (herpetic eye disease) include [NCT06757907](https://clinicaltrials.gov/study/NCT06757907) (topical ganciclovir vs systemic acyclovir in herpetic keratitis, completed, n=20) and [NCT03389191](https://clinicaltrials.gov/study/NCT03389191) (oral acyclovir in viral uveitis, unknown status, n=30). These are small and mostly non-randomised, and they largely fall within acyclovir's existing indications.

## Literature Evidence

For punctate epithelial keratoconjunctivitis, only two papers were retrieved, and neither supports acyclovir efficacy:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [21934222](https://pubmed.ncbi.nlm.nih.gov/21934222/) | 2011 | Case series | Indian J Pathol Microbiol | Microsporidial keratoconjunctivitis, not an acyclovir-responsive condition |
| [7825685](https://pubmed.ncbi.nlm.nih.gov/7825685/) | 1995 | Case series | Am J Ophthalmol | Drug-induced corneal lipidosis in AIDS patients, not related to efficacy |

For the best-supported prediction, **common wart**, the main publications are:

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [40889709](https://pubmed.ncbi.nlm.nih.gov/40889709/) | 2026 | RCT | J Am Acad Dermatol | Intralesional acyclovir vs cryotherapy in plantar warts |
| [38822848](https://pubmed.ncbi.nlm.nih.gov/38822848/) | 2024 | RCT | Arch Dermatol Res | Intralesional acyclovir vs hepatitis B vaccine in resistant plantar warts (48 patients) |
| [41686619](https://pubmed.ncbi.nlm.nih.gov/41686619/) | 2026 | Systematic review / network meta-analysis | Medicine | Compares treatments for cutaneous warts, including intralesional acyclovir |
| [40488756](https://pubmed.ncbi.nlm.nih.gov/40488756/) | 2025 | Comparative study | Arch Dermatol Res | Intralesional acyclovir vs intralesional 5-fluorouracil in recalcitrant warts |
| [40056255](https://pubmed.ncbi.nlm.nih.gov/40056255/) | 2025 | Clinical trial | Arch Dermatol Res | Intralesional acyclovir vs quadrivalent HPV vaccine in recalcitrant warts (60 patients) |
| [37303436](https://pubmed.ncbi.nlm.nih.gov/37303436/) | 2023 | Comparative study | Cureus | Intralesional acyclovir vs PPD immunotherapy in viral warts |
| [34412535](https://pubmed.ncbi.nlm.nih.gov/34412535/) | 2022 | Clinical study | J Cutan Med Surg | Intralesional acyclovir as a potential option for cutaneous warts |
| [38793636](https://pubmed.ncbi.nlm.nih.gov/38793636/) | 2024 | Case reports and review | Viruses | Remission of HPV-related disease with acyclovir or valaciclovir |
| [26885794](https://pubmed.ncbi.nlm.nih.gov/26885794/) | 2016 | Case report | J Drugs Dermatol | Persistent plantar warts resolved after oral acyclovir given for herpes zoster |

## Singapore Market Information

The records compiled for this report contain no approved indication text. The main ones are listed below.

<!-- review:begin sg-lic-20261106-acyclovir-1 -->

> **Review correction (2026-11-24)**: Originally stated: "Twenty valid single-ingredient registrations are on record. The records compiled for this report contain no approved indication text." Removed: the number or status of product registrations stated here did not match the HSA register data (the HSA register of therapeutic products as of 2026-11-06). The Quick Overview and the table under Singapore Market Information show the current number of HSA registrations. Source: [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/).

<!-- review:end sg-lic-20261106-acyclovir-1 -->

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN01191P | ZOVIRAX CREAM 5% w/w | CREAM | Valid |
| SIN01192P | ZOVIRAX SUSPENSION 200 mg/5 ml | SUSPENSION | Valid |
| SIN08532P | VIRLESS TABLET 200 mg | TABLET | Valid |
| SIN08605P | VIRLESS CREAM 5 % | CREAM | Valid |
| SIN08640P | ZORAL 400 TABLET 400 mg | TABLET | Valid |

Showing 5 of 34 HSA registrations.

<!-- licenses:end -->

Available dosage forms cover oral (tablet, film-coated tablet), topical (cream), suspension and injectable (powder for infusion) routes.

<!-- review:begin sg-lf-20261225-acyclovir-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Acyclovir contain 34 registrations: 34 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 20 |
| Dosage form | CREAM | 6 |
| Dosage form | TABLET, FILM COATED | 3 |
| Dosage form | SUSPENSION | 2 |
| Dosage form | INJECTION, POWDER, FOR SOLUTION | 2 |
| Dosage form | OINTMENT | 1 |
| Route of administration | ORAL | 25 |
| Route of administration | TOPICAL | 7 |
| Route of administration | INTRAVENOUS | 2 |
| Forensic classification | Prescription Only | 34 |
| Formulation | Single-ingredient product | 34 |
| Registrant | DCH AURIGA SINGAPORE | 4 |
| Registrant | YUNG SHIN PHARMACEUTICAL (SINGAPORE) PTE LTD | 3 |
| Registrant | MEDOCHEMIE SINGAPORE PTE. LTD. | 3 |
| Registrant | APEX PHARMA MARKETING PTE. LTD. | 3 |
| Registrant | JOYSON PTE. LTD. | 3 |
| Registrant | 10 other items | 18 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 34 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-acyclovir-1 -->

## Safety Considerations

- **Disease-related cautions (from the knowledge graph, not label text):** Contraindication links include kidney disease and impaired renal function, hemolytic-uremic syndrome, thrombocytopenic purpura, hypertension, diabetes and hyperglycaemia, diabetic ketoacidosis, adrenocortical insufficiency, stroke and cerebrovascular disorders, myocardial infarction, peripheral vascular disease and skin atrophy. These come from graph relationships and should be confirmed against the package insert.
- **Drug Interactions:** The interaction check was completed, and 100 interactions were recorded. Moderate-level interactions include balsalazide, mesalazine, olsalazine, sulfasalazine and trospium. Others listed with unknown severity include amphotericin B, metformin, morphine, omeprazole and pantoprazole.

Please refer to the package insert for key warnings and formal contraindications.

## Conclusion and Next Steps

**Decision: Hold** (for the top-ranked prediction, punctate epithelial keratoconjunctivitis)

**Rationale:**
The prediction has only a model score behind it (L5). The two retrieved papers are unrelated to acyclovir efficacy, and no trials exist. The mechanistic link is plausible only where the keratitis is herpetic, which is already an existing use.

**Alternative direction:** Common wart (intralesional acyclovir) reaches evidence level L2, with a Phase 2/3 RCT and several comparative trials. It could be considered a **research question**. The trials are small, mostly from a single region, with unknown status and varied comparators.

**To proceed, the following is needed:**
- Package insert warnings and contraindications from the HSA, which are currently missing and block safety screening
- Detailed mechanism of action data
- For common wart, results of the Phase 2/3 RCT and larger multi-centre, blinded trials
- For common wart, a decision on formulation and route, since intralesional use of the injectable powder would be outside the registered labelling
- For punctate epithelial keratoconjunctivitis, evidence that the condition is herpetic, or abandon this prediction

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-24 | Removed: "Twenty valid single-ingredient registrations are on record" | Corrected (revised 2026-11-24; earlier version kept in the record) | [HSA – Listing of registered therapeutic products (data.gov.sg)](https://data.gov.sg/) |
| 2026-11-19 | "Detailed mechanism of action data is not available in the data compiled for this report" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: acyclovir prescribing information, REMEDYREPACK INC.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=499c6a98-0614-4ded-8526-909942bae8a4) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 34 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


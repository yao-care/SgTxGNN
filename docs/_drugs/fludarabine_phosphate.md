---
layout: default
title: Fludarabine Phosphate
parent: Medium Evidence (L3-L4)
nav_order: 475
evidence_level: L3
indication_count: 10
drugbank_id: DB01073
monitor_inn: "Fludarabine"
predicted_indications: ["plasma cell myeloma", "hyperthyroidism", "autosomal dominant familial hematuria-retinal arteriolar tortuosity-contractures syndrome", "indolent plasma cell myeloma", "resistance to thyroid hormone due to a mutation in thyroid hormone receptor beta", "brain small vessel disease 1 with or without ocular anomalies", "myelodysplastic syndrome", "unclassified myelodysplastic syndrome", "partial deletion of the long arm of chromosome 5", "diabetic nephropathy"]
last_modified_at: 2026-12-22
description: "Fludarabine Phosphate: predicted new indication Plasma cell myeloma (evidence level L3). In Singapore: 2 HSA registrations (2 valid)"
---

# Fludarabine Phosphate
{: .fs-9 }

Evidence Level: **L3** | Predicted Indications: **10** 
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

## Fludarabine Phosphate: Plasma cell myeloma
{: .text-alpha }

## One-Sentence Summary

Fludarabine phosphate is a purine analogue chemotherapy drug that is strongly lymphotoxic and immunosuppressive.
The TxGNN model predicts it may be relevant to **Plasma Cell Myeloma**, mainly in a supportive role, as transplant conditioning and CAR-T lymphodepletion.
The data compiled for this report include **34 registered clinical trials** and **20 publications** around this indication. Most of them test regimens that contain fludarabine, not fludarabine on its own.

---

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Not recorded in the local data |
| Predicted New Indication | Plasma cell myeloma |
| TxGNN Prediction Score | 0.9982 |
| Evidence Level | L3 |
| Singapore Market Status | Marketed (valid licences: 2 of 2) |
| Number of Registrations | 2 (valid: 2) |
| Recommended Decision | Proceed with Guardrails |

---

## Why is This Prediction Reasonable?

Fludarabine is a purine analogue. Its active triphosphate metabolite inhibits DNA polymerase, ribonucleotide reductase and DNA primase. This makes the drug strongly lymphotoxic and immunosuppressive.

In myeloma, fludarabine is not used mainly as a direct anti-myeloma cytotoxic drug. It plays two supportive roles:
- **Conditioning backbone:** it is part of reduced-intensity conditioning before allogeneic stem cell transplant. It suppresses the recipient's immune system so donor cells can engraft.
- **Lymphodepletion:** it is given before BCMA, CD19 or GPRC5D CAR-T cell infusion to prepare the patient for the CAR-T cells.

Most trials in the data fit this pattern. Fludarabine is a regimen component, not the variable being tested. Its independent efficacy in myeloma therefore cannot be separated from the rest of the regimen. The prediction is mechanistically plausible but supports a supportive, immunomodulatory role.

The mechanistic description above comes from the drug's known pharmacology. According to the Mechanism of Action section of the US FDA-approved prescribing information for fludarabine phosphate: "Fludarabine phosphate is rapidly converted to active 2-fluoro-ara-ATP, which appears to inhibit DNA synthesis through inhibition of DNA polymerase alpha, ribonucleotide reductase and DNA primase." ([DailyMed: fludarabine phosphate prescribing information, Hisun Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=291f6ee2-f5d2-ae6c-e063-6294a90a5951), label version 2026-09-20; accessed 2026-12-22.)

---

## Clinical Trial Evidence

The data compiled for this report list 34 trials linked to this indication. No registered trial tests fludarabine alone against a comparator in myeloma. The ten most relevant are shown below.

| Trial Number | Phase | Status | Enrollment | Key Findings |
|---------|------|------|------|---------|
| [NCT00134004](https://clinicaltrials.gov/study/NCT00134004) | Phase 2 | Completed | 210 | Non-myeloablative fludarabine/cyclophosphamide conditioning and HLA-mismatched marrow transplant in hematologic malignancies. The myeloma subset is not reported separately. |
| [NCT04674813](https://clinicaltrials.gov/study/NCT04674813) | Phase 1 | Completed | 130 | CC-95266 CAR-T in relapsed/refractory myeloma, with fludarabine lymphodepletion as a supportive component. |
| [NCT01163357](https://clinicaltrials.gov/study/NCT01163357) | Phase 1 | Completed | 18 | Bortezomib with or without total marrow irradiation, plus fludarabine and melphalan conditioning before allogeneic transplant in high-risk myeloma. |
| [NCT03524235](https://clinicaltrials.gov/study/NCT03524235) | Phase 1 | Completed | 20 | Bendamustine, fludarabine and rituximab conditioning for haploidentical transplant in relapsed/refractory lymphoma, myeloma and CLL. |
| [NCT03706547](https://clinicaltrials.gov/study/NCT03706547) | Phase 1 | Unknown | 20 | CD19/BCMA bispecific CAR-T in relapsed/refractory myeloma, with fludarabine-based lymphodepletion. Status is unverified. |
| [NCT03128359](https://clinicaltrials.gov/study/NCT03128359) | Phase 2 | Completed | 38 | Post-transplant cyclophosphamide for GVHD prophylaxis in fludarabine-containing transplants. Fludarabine is a backbone, not the tested variable. |
| [NCT00028600](https://clinicaltrials.gov/study/NCT00028600) | Phase 2 | Completed | 60 | Autologous transplant followed by non-myeloablative allogeneic transplant in myeloma. The role of fludarabine is not specified in the summary. |
| [NCT05998928](https://clinicaltrials.gov/study/NCT05998928) | Phase 2 | Unknown | 10 | BCMA-GPRC5D bispecific CAR-T in relapsed/refractory myeloma after three or more prior lines. Status is unverified. |
| [NCT04205240](https://clinicaltrials.gov/study/NCT04205240) | Phase 2 | Terminated | 1 | Reduced-intensity allogeneic transplant in relapsed myeloma. Too small to interpret. |
| [NCT01534143](https://clinicaltrials.gov/study/NCT01534143) | Phase 2 | Terminated | 1 | High-dose busulfan and bortezomib conditioning in high-risk myeloma. Uninformative. |

---

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [42144192](https://pubmed.ncbi.nlm.nih.gov/42144192/) | 2026 | Study type not stated | Transplant Cell Ther | Impact of renal impairment and lymphodepletion regimen on CAR-T outcomes in relapsed/refractory myeloma. Compares standard fludarabine/cyclophosphamide with bendamustine, which showed comparable efficacy and lower toxicity and may be safer in renal impairment. |
| [39365257](https://pubmed.ncbi.nlm.nih.gov/39365257/) | 2025 | Cohort | Blood | Standard-of-care ciltacabtagene autoleucel in 236 treated myeloma patients. Fludarabine is not the studied variable. |
| [40154960](https://pubmed.ncbi.nlm.nih.gov/40154960/) | 2025 | Long-term follow-up | J Immunother Cancer | Long-term outcomes of BCMA CAR-T in relapsed/refractory myeloma. |
| [41019073](https://pubmed.ncbi.nlm.nih.gov/41019073/) | 2025 | Long-term follow-up | Front Immunol | Single-center extended follow-up after BCMA CAR-T. |
| [38659046](https://pubmed.ncbi.nlm.nih.gov/38659046/) | 2024 | Cohort | J Hematol Oncol | Five-year follow-up of LEGEND-2 with LCAR-B38M CAR-T, showing deep and durable responses. |
| [35333600](https://pubmed.ncbi.nlm.nih.gov/35333600/) | 2022 | Cohort | J Clin Oncol | Long-term follow-up of combined BCMA and CD19 CAR-T in myeloma. |
| [31058154](https://pubmed.ncbi.nlm.nih.gov/31058154/) | 2019 | Review | Front Med | [18F]-Fludarabine as a PET tracer in hematological malignancies. This is an imaging use, not a treatment use. |
| [31024917](https://pubmed.ncbi.nlm.nih.gov/31024917/) | 2019 | Review | Front Med | Role of PET imaging in myeloma. Not related to fludarabine treatment. |
| [10553260](https://pubmed.ncbi.nlm.nih.gov/10553260/) | 1999 | Review | Hematol Oncol Clin North Am | Allogeneic transplant as adoptive immunotherapy, noting that myeloma may respond to graft-versus-malignancy effects. |

---

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN11143P | FLUDARA FOR INTRAVENOUS INJECTION 50 mg/vial | INJECTION, POWDER, FOR SOLUTION | Valid |
| SIN15030P | FLUDARABINE PHOSPHATE POWDER FOR SOLUTION FOR INJECTION/ INFUSION USP | INJECTION, POWDER, FOR SOLUTION | Valid |

<!-- licenses:end -->

Both authorizations are valid single-ingredient products.

---

## Cytotoxicity

| Item | Content |
|------|------|
| Cytotoxicity Classification | Conventional cytotoxic (purine analogue antimetabolite) |
| Myelosuppression Risk | High (neutropenia, thrombocytopenia and anaemia are expected, especially at transplant-conditioning doses) |
| Emetogenicity Classification | Low |
| Monitoring Items | CBC with differential, renal function (the drug is renally cleared), liver function, infection surveillance, and neurological status (dose-dependent neurotoxicity) |
| Handling Protection | Must follow cytotoxic drug handling regulations |

Please also refer to the package insert warnings and precautions.

---

## Safety Considerations

Please refer to the package insert for safety information.

---

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Fludarabine is already marketed in Singapore as an injectable. It has an established supportive role in myeloma transplant conditioning and CAR-T lymphodepletion, backed by many Phase 1–2 trials that include myeloma patients. However, no study isolates fludarabine's own contribution in myeloma. The evidence is therefore L3, and the recommendation applies only to that supportive use, not to fludarabine as a stand-alone anti-myeloma treatment.

**To proceed, the following is needed:**
- Review of the Singapore package insert for warnings, contraindications and interactions, because local safety data were not available for this report.
- Use limited to transplant-eligible or CAR-T-eligible patients under specialist oversight.
- Renal dose adjustment, with monitoring for neurotoxicity, myelosuppression and infection.
- Comparative evidence that separates fludarabine's effect from the rest of the regimen in myeloma, such as the Flu/Cy versus bendamustine lymphodepletion comparison.
- Detailed mechanism-of-action data to strengthen the mechanistic analysis.

<!-- review:begin log -->

## Review Log

Below is the review log for this page. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database; model predictions, evidence levels, and conclusions were not rewritten.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-12-22 | "Detailed original mechanism-of-action data were not available for this report. The mechanistic description above comes from the drug's known pharmacology" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [DailyMed: fludarabine phosphate prescribing information, Hisun Pharmaceuticals USA, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=291f6ee2-f5d2-ae6c-e063-6294a90a5951) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


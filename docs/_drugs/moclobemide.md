---
layout: default
title: Moclobemide
parent: High Evidence (L1-L2)
nav_order: 684
evidence_level: L2
indication_count: 2
last_modified_at: 2026-11-20
description: "Moclobemide: predicted new indication Agoraphobia (evidence level L2). Approved use: Anxiety disorder, neurotic disorder, dysthymic disorder"
monitor_inn: "Moclobemide"
predicted_indications: ["agoraphobia", "benign paroxysmal torticollis of infancy"]
---

# Moclobemide
{: .fs-9 }

Evidence Level: **L2** | Predicted Indications: **2** 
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

## Moclobemide: From Anxiety Disorder to Agoraphobia
{: .text-alpha }

## One-Sentence Summary

Moclobemide is a reversible inhibitor of monoamine oxidase A (MAO-A), originally used for anxiety disorder, neurotic disorder and dysthymic disorder.
The TxGNN model predicts it may be effective for **agoraphobia** (the top-ranked prediction), supported by **no registered clinical trials** but **10 publications**, including 2 randomised controlled trials in panic disorder with agoraphobia.
This is a near-label extension of its existing anxiety use rather than a true repurposing.

## Quick Overview

| Item | Content |
|------|------|
| Original Indication | Anxiety disorder, neurotic disorder, dysthymic disorder (the Singapore licence record contains no indication text) |
| Predicted New Indication | Agoraphobia |
| TxGNN Prediction Score | 0.9943 |
| Evidence Level | L2 |
| Singapore Market Status | Marketed (valid licences: 1 of 1) |
| Number of Registrations | 1 (valid: 1) |
| Recommended Decision | Proceed with Guardrails |

## Why is This Prediction Reasonable?

ChEMBL (EMBL-EBI) records the mechanism of action of moclobemide as: Monoamine oxidase A inhibitor ([ChEMBL CHEMBL86304 (moclobemide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL86304), CC BY-SA 3.0; accessed 2026-11-19.) Based on known pharmacology, moclobemide is a reversible inhibitor of MAO-A (the compiled data also list MAO-B as a target). This raises serotonin, norepinephrine and dopamine levels. The same monoaminergic mechanism is shared by antidepressants used in panic disorder with agoraphobia.

Agoraphobia usually occurs together with panic disorder, and anxiety disorders are already among moclobemide's original indications. Randomised trials in panic disorder (with or without agoraphobia) support the link. One placebo-controlled trial tested moclobemide, cognitive-behavioural therapy and their combination, and another compared moclobemide with clomipramine. The exact population of the first trial is not stated in its title, so its fit to agoraphobia is inferred.

## Clinical Trial Evidence

Currently no related clinical trials registered.

## Literature Evidence

| PMID | Year | Type | Journal | Key Findings |
|------|-----|------|------|---------|
| [10448444](https://pubmed.ncbi.nlm.nih.gov/10448444/) | 1999 | RCT | Br J Psychiatry | Placebo-controlled trial of moclobemide, cognitive-behavioural therapy and their combination in panic disorder with agoraphobia |
| [10361962](https://pubmed.ncbi.nlm.nih.gov/10361962/) | 1999 | RCT (active comparator) | Eur Arch Psychiatry Clin Neurosci | Moclobemide 450 mg/day vs clomipramine 150 mg/day in 135 patients with panic disorder, with or without agoraphobia |
| [28867934](https://pubmed.ncbi.nlm.nih.gov/28867934/) | 2017 | Review | Dialogues Clin Neurosci | Guideline- and meta-analysis-based treatment recommendations for anxiety disorders, including panic disorder/agoraphobia |
| [32002937](https://pubmed.ncbi.nlm.nih.gov/32002937/) | 2020 | Review | Adv Exp Med Biol | Psychopharmacological recommendations for anxiety disorders based on guidelines and systematic reviews |
| [7717094](https://pubmed.ncbi.nlm.nih.gov/7717094/) | 1995 | Review | Acta Psychiatr Scand Suppl | Reversible MAO-A inhibitors (including moclobemide) in mental disorders; unequivocal antidepressant activity |
| [8313401](https://pubmed.ncbi.nlm.nih.gov/8313401/) | 1993 | Review | Clin Neuropharmacol | Reversible MAO-A inhibitors in panic disorder; brofaromine vs clomipramine trial |
| [12006898](https://pubmed.ncbi.nlm.nih.gov/12006898/) | 2002 | Review/Model | J Clin Psychopharmacol | Interactive model of therapeutic response in panic disorder, using moclobemide data |
| [16850261](https://pubmed.ncbi.nlm.nih.gov/16850261/) | 2006 | Imaging study | Metab Brain Dis | Citalopram vs moclobemide effects on resting brain perfusion in social anxiety disorder |
| [7954487](https://pubmed.ncbi.nlm.nih.gov/7954487/) | 1994 | Open-label pilot | Clin Neuropharmacol | 35 outpatients with social phobia; improvement in fear and avoidance, good tolerability |
| [7892341](https://pubmed.ncbi.nlm.nih.gov/7892341/) | 1995 | Case report | Psychiatr Prax | Treatment-refractory panic disorder remitted with imipramine, moclobemide and behaviour therapy |

## Singapore Market Information

<!-- licenses:begin -->

| Licence | Product | Dosage form | Status |
|------|------|------|------|
| SIN13093P | MOCLOBEMIDE HEXAL TABLET 150mg | TABLET | Valid |

<!-- licenses:end -->

<!-- review:begin sg-lf-20261225-moclobemide-1 -->

## Summary of HSA Registration Facts in Singapore

This table is generated by the site programme from the HSA register of therapeutic products used for this report. The data for Moclobemide contain 1 registrations: 1 current and 0 cancelled. The counts below are for current registrations only, and the items are quoted from the HSA record without translation.

| Category | Item (as recorded by HSA) | Current registrations |
|------|------|------|
| Dosage form | TABLET | 1 |
| Route of administration | ORAL | 1 |
| Forensic classification | Prescription Only | 1 |
| Formulation | Single-ingredient product | 1 |
| Registrant | SANDOZ SINGAPORE PTE. LTD. | 1 |

Source: HSA register of therapeutic products (data.gov.sg), as held in the data used for this report; counted over the 1 current registrations. The programme recounts this table whenever the registration data change. Accessed 2026-12-25.

<!-- review:end sg-lf-20261225-moclobemide-1 -->

## Safety Considerations

- **Drug Interactions**: The interaction query returned pharmacological target records only (MAO-A and MAO-B inhibition), not specific drug-drug interaction entries. The literature indicates moclobemide may raise exposure to triptans, and the wider MAO-inhibitor class carries tyramine and serotonergic interaction concerns.

Please refer to the package insert for other safety information, including warnings and contraindications.

## Conclusion and Next Steps

**Decision: Proceed with Guardrails**

**Rationale:**
Two randomised trials in panic disorder with or without agoraphobia, together with several reviews, support moclobemide in this area. However, there are no registered trials specific to agoraphobia, and moclobemide is already marketed for anxiety disorders, so this is a near-label extension.

**To proceed, the following is needed:**
- The Singapore package insert warnings and contraindications (currently unavailable, and a blocking gap for safety screening)
- Detailed mechanism of action data
- Confirmation of the agoraphobia-specific population and outcomes in the key RCT (PMID 10448444)
- A guardrail plan for serotonergic drug and tyramine interactions

---

### Other Predicted Indications (Brief Notes)

| Rank | Predicted Indication | Evidence Level | Assessment |
|------|------|------|------|
| 3 | Neurotic depression | L1 | Placebo-controlled trials and a meta-analysis support efficacy. Effectively on-label (dysthymic/neurotic disorder), so Proceed with Guardrails: monitor tyramine and serotonergic interactions and sexual dysfunction |
| 4 | Melancholia | L2 | Evidence addresses depression in general, not the melancholic subtype. RIMAs are often considered less effective than tricyclics in severe depression. Proceed with Guardrails |
| 7 | Migraine disorder | L4 | Only small, unclear-design prophylaxis reports; most papers concern triptan interaction hazards. Research Question |
| 9 | Obsessive-compulsive disorder | L3 | Only small clinical data; guidelines favour SSRIs and clomipramine. Research Question |
| 2, 5, 6, 8, 10 | Benign paroxysmal torticollis of infancy, Keppen-Lubinsky syndrome, vitamin B12-responsive methylmalonic acidemia, migraine with brainstem aura, autosomal dominant slowed nerve conduction velocity | L5 | High model scores only, with no trials, no literature and no plausible mechanism. Hold |

<!-- review:begin log -->

## Review Log

Below is the review log for this page: statements checked against official Health Sciences Authority data (the register of therapeutic products). Corrections are limited to basic factual statements; model predictions, evidence levels, and conclusions were not rewritten. A statement that mechanism-of-action data were not available was replaced with an excerpt from the cited official prescribing information or database.

| Review date | Item | Action | Source |
|------|------|------|------|
| 2026-11-19 | "Detailed mechanism of action data is not available in the compiled record" replaced with a sourced mechanism-of-action statement | Statement that mechanism-of-action data were not available replaced with a sourced excerpt | [ChEMBL CHEMBL86304 (moclobemide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL86304) |
| 2026-12-25 | Summary of HSA registration facts in Singapore (counted over 1 current registrations) | Added a sourced section | [HSA register of therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view) |

<!-- review:end log -->

## Disclaimer

This content is for research purposes only and does not constitute medical advice.
Clinical validation is required before any clinical application.

---


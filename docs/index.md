---
layout: default
title: Drug Repurposing Reports
nav_order: 1
description: "AI-powered drug repurposing predictions for Singapore HSA-approved medications. 1,119 drugs with clinical trial and literature evidence validation. L1-L5 evidence classification."
permalink: /
image: /assets/images/og-default.png
---

# Drug Repurposing: From Data to Evidence

<p class="key-answer" data-question="What is SgTxGNN Drug Repurposing Reports?">
<strong>SgTxGNN</strong> is a drug repurposing prediction platform based on Harvard's TxGNN model. We use AI to predict <strong>{{ site.data.site_stats.indications }}</strong> drug repurposing candidates and provide evidence-based validation reports for <strong>{{ site.data.drug_stats.total_drugs }}</strong> Singapore HSA-approved medications.
</p>

<div class="key-takeaway">
Not just "possibly effective" — we show you where the evidence is. L1-L5 evidence classification helps researchers quickly assess prediction credibility.
</div>

<p style="margin-top: 1.5rem;">
  <a href="{{ '/evidence-high' | relative_url }}" style="display: inline-block; padding: 0.75rem 1.5rem; background: #2E7D32; color: white; text-decoration: none; border-radius: 4px; font-weight: 600; margin-right: 0.5rem;">Browse High Evidence Drugs</a>
  <a href="{{ '/methodology' | relative_url }}" style="display: inline-block; padding: 0.75rem 1.5rem; background: #f5f5f5; color: #333; text-decoration: none; border-radius: 4px; font-weight: 500;">Learn Methodology</a>
</p>

---

<!-- local-home:start（母目錄 .claude/gen_local_home_20261029.py 產生，勿手改）-->
## Singapore: what this site covers

This site publishes reports for **{{ site.data.drug_stats.total_drugs }}** medicines listed in the registration data of [HSA](https://www.hsa.gov.sg/) (Singapore).

Dataset: [HSA registered therapeutic products (data.gov.sg)](https://data.gov.sg/datasets/d_767279312753558cbf19d48344577084/view), downloaded and compared automatically every week (Mondays). Details: [Data Sources Reference]({{ '/sources/' | relative_url }}).

Reports by evidence level:

| Evidence level | Reports | Share |
|---|---|---|
| L1 | {{ site.data.drug_stats.level_counts.L1 }} | {{ site.data.drug_stats.level_counts.L1 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L2 | {{ site.data.drug_stats.level_counts.L2 }} | {{ site.data.drug_stats.level_counts.L2 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L3 | {{ site.data.drug_stats.level_counts.L3 }} | {{ site.data.drug_stats.level_counts.L3 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L4 | {{ site.data.drug_stats.level_counts.L4 }} | {{ site.data.drug_stats.level_counts.L4 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
| L5 | {{ site.data.drug_stats.level_counts.L5 }} | {{ site.data.drug_stats.level_counts.L5 | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |
{% assign na = site.data.drug_stats.total_drugs | minus: site.data.drug_stats.level_counts.L1 | minus: site.data.drug_stats.level_counts.L2 | minus: site.data.drug_stats.level_counts.L3 | minus: site.data.drug_stats.level_counts.L4 | minus: site.data.drug_stats.level_counts.L5 %}{% if na > 0 %}| N/A | {{ na }} | {{ na | times: 100.0 | divided_by: site.data.drug_stats.total_drugs | round: 1 }}% |{% endif %}

8 predicted drug–disease pairs on this site appear on no other of the 30 TxGNN sites.

### Highest evidence levels on this site

| Medicine | Evidence level |
|---|---|
| [Bendamustine](/drugs/bendamustine/) | L1 |
| [Busulfan](/drugs/busulfan/) | L1 |
| [Nepafenac](/drugs/nepafenac/) | L1 |
| [Polidocanol](/drugs/polidocanol/) | L1 |
| [Peginterferon Alfa-2A](/drugs/peginterferon-alfa-2a/) | L1 |
| [Clofarabine](/drugs/clofarabine/) | L1 |
| [Clomipramine](/drugs/clomipramine/) | L1 |
| [Doxorubicin](/drugs/doxorubicin/) | L1 |
| [Ofatumumab](/drugs/ofatumumab/) | L1 |
| [Tacrolimus](/drugs/tacrolimus/) | L1 |

### Medicines covered only by this site among the 30 TxGNN sites

| Medicine | Evidence level |
|---|---|
| [Tedizolid Phosphate](/drugs/tedizolid-phosphate/) | L5 |
| [Aminolevulinic Acid](/drugs/aminolevulinic-acid/) | N/A |
| [Atracurium](/drugs/atracurium/) | N/A |
| [Azelaic Acid](/drugs/azelaic-acid/) | N/A |
| [Bemiparin](/drugs/bemiparin/) | N/A |
| [Benzyl Benzoate](/drugs/benzyl-benzoate/) | N/A |
| [Bezafibrate](/drugs/bezafibrate/) | N/A |
| [Bifonazole](/drugs/bifonazole/) | N/A |
| [Bilastine](/drugs/bilastine/) | N/A |
| [Bromhexine](/drugs/bromhexine/) | N/A |
| [Buclizine](/drugs/buclizine/) | N/A |
| [Butylscopolamine](/drugs/butylscopolamine/) | N/A |
| [Calcium Gluconate](/drugs/calcium-gluconate/) | N/A |
| [Calfactant](/drugs/calfactant/) | N/A |
| [Cefotaxime](/drugs/cefotaxime/) | N/A |

<!-- local-home:end -->

## Drug Search

<p class="key-answer" data-question="How do I search for drug repurposing possibilities?">
Enter a <strong>drug name</strong> or <strong>disease name</strong> to search for repurposing possibilities and clinical evidence. Supports generic names, brand names, and disease keywords.
</p>

<div class="drug-lookup-container">
  <div class="lookup-search-box">
    <div class="lookup-input-wrapper">
      <input type="text" id="lookup-input" placeholder="Enter drug name or disease name..." autocomplete="off">
      <button id="lookup-clear" class="lookup-clear-btn" style="display: none;">✕</button>
    </div>
    <button id="lookup-search" class="lookup-search-btn">Search</button>
  </div>
  <div class="lookup-filters">
    <span class="filter-label">Evidence Level:</span>
    <label><input type="checkbox" class="level-filter" value="L1" checked> L1</label>
    <label><input type="checkbox" class="level-filter" value="L2" checked> L2</label>
    <label><input type="checkbox" class="level-filter" value="L3" checked> L3</label>
    <label><input type="checkbox" class="level-filter" value="L4"> L4</label>
    <label><input type="checkbox" class="level-filter" value="L5"> L5</label>
  </div>
  <div id="lookup-results" class="lookup-results"></div>
</div>

<script src="https://cdn.jsdelivr.net/npm/fuse.js@7.0.0/dist/fuse.min.js" integrity="sha384-PCSoOZTpbkikBEtd/+uV3WNdc676i9KUf01KOA8CnJotvlx8rRrETbDuwdjqTYvt" crossorigin="anonymous"></script>
<script>
  window.SGTXGNN_CONFIG = {
    searchIndexUrl: '{{ "/data/search-index.json" | relative_url }}',
    drugsBaseUrl: '{{ "/drugs/" | relative_url }}'
  };
</script>
<script src="{{ '/assets/js/drug-lookup.js' | relative_url }}"></script>

<!-- home-lists:start（母目錄 .claude/gen_home_lists_20261214.py 產生，勿手改；清單內容由 docs/_data/local_facts.json 經 Liquid 帶入，資料檔重算後自動更新）-->
### Medicines with the most HSA registrations in these data

| Medicine | Valid HSA registrations | Evidence level |
|---|---|---|
{% for d in site.data.local_facts.top_licensed %}| [{{ d.t }}]({{ d.u | relative_url }}) | {{ d.lv }} of {{ d.lt }} | {{ d.l }} |
{% endfor %}
{% if site.data.local_facts.no_current.size > 0 %}
### Medicines with no valid HSA registration

These medicines appear in these data, but none of their HSA registrations is valid.

| Medicine | Registrations in these data | Evidence level |
|---|---|---|
{% for d in site.data.local_facts.no_current %}| [{{ d.t }}]({{ d.u | relative_url }}) | {{ d.lt }} | {{ d.l }} |
{% endfor %}{% if site.data.local_facts.no_current_more > 0 %}
…and {{ site.data.local_facts.no_current_more }} more.
{% endif %}{% endif %}
{% if site.data.local_facts.recent_licence_reviews.size > 0 %}
### Latest corrections in the review logs

Facts on a report page that were checked against the HSA register of therapeutic products and corrected; each page lists its corrections in its Review Log.

| Medicine | Corrected on |
|---|---|
{% for d in site.data.local_facts.recent_licence_reviews limit: 8 %}| [{{ d.t }}]({{ d.u | relative_url }}) | {{ d.d }} |
{% endfor %}{% endif %}
<!-- home-lists:end -->

## More about this site

How the predictions are made is on [Methodology]({{ '/methodology/' | relative_url }}); the data behind them on [Data Sources]({{ '/sources/' | relative_url }}); the FHIR R4 API and open data files on [Downloads]({{ '/downloads/' | relative_url }}); the SMART on FHIR app on [SMART on FHIR]({{ '/smart/' | relative_url }}); the developer and contact details on [About]({{ '/about/' | relative_url }}).

<div class="disclaimer">
<strong>Disclaimer</strong><br>
This report is for academic research purposes only and <strong>does not constitute medical advice</strong>. Please follow physician instructions for medication use. Any drug repurposing decisions require complete clinical validation and regulatory approval.
<br><br>
<small>Last Review: 2026-03-03 | Reviewer: 藥提醒科技有限公司 (yao.care)</small>
</div>

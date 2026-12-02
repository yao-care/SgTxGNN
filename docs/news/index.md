---
layout: default
title: Health News
nav_order: 3
has_children: false
description: "Health news about drugs with repurposing reports on SgTxGNN"
permalink: /news/
---

# Health News
{: .fs-9 }

News pages for drugs and diseases with repurposing reports on SgTxGNN. Each page links back to the drug report and shows why each article was linked.
{: .fs-6 .fw-300 }

{% assign items = site.news | where_exp: "n", "n.layout != 'id_redirect'" | sort: 'title' %}
<ul>
{% for n in items %}<li><a href="{{ n.url | relative_url }}">{{ n.title }}</a></li>
{% endfor %}</ul>

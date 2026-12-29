---
layout: academic
title: AI and credit
permalink: /publications/ai-and-credit/
---

I speak only for myself here. I believe AI has already surpassed human scientists and that I risk falling far behind if I conduct research without it.

Some of the results obtained since 2026 have yet to be fully understood by humans. By listing this work here, I make no claim to credit for solving the underlying problems. I share these papers solely to give readers a starting point for understanding the results.

This personal statement applies only to papers marked with a star (★) on my Publications page.

{% assign starred_papers = site.data.publications.papers | where: "ai_credit_note", true %}
{% for paper in starred_papers %}
★ [{{ paper.title }}]({{ paper.arxiv | default: paper.pdf | relative_url }})

{% endfor %}

[← Back to Publications]({{ '/publications/' | relative_url }})

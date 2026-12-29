---
layout: academic
title: Publications
permalink: /publications/
heading_link:
  url: /publications/ai-and-credit/
  description: Read my personal views on AI and research credit
redirect_from:
  - /papers/
---

{% if site.author.googlescholar %}
[Google Scholar]({{ site.author.googlescholar }})
{% endif %}

{% include publication-list.html %}

<script src="{{ '/assets/js/publications.js' | relative_url }}" defer></script>

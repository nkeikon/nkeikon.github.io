---
title: LinkedIn Posts
description: "Archive of Keiko Nomura's LinkedIn posts on Earth science, satellite data and AI."
---

# LinkedIn posts

Archive of things I've posted on LinkedIn, mirrored here for durability and discoverability.

{% assign writing = site.pages | where_exp: "p", "p.path contains 'post/'" | where_exp: "p", "p.date" | sort: "date" | reverse %}
{% for p in writing %}
- [{{ p.title }}]({{ p.url | relative_url }}) ({{ p.date | date: "%B %Y" }})
{%- endfor %}

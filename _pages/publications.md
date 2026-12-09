---
layout: single
title: "Publications"
permalink: /publications/
---

{% assign pubs = site.data.publications | sort: "year" | reverse %}
{% assign years = pubs | map: "year" | uniq %}

<nav aria-label="Publication years">
  Jump to year
  {% for y in years %}
  <a href="#year-{{ y }}">{{ y }}</a>{% unless forloop.last %} · {% endunless %}
  {% endfor %}
</nav>

{% for y in years %}
<h2 id="year-{{ y }}">{{ y }}</h2>
<ul class="bibliography">
  {% assign group = pubs | where: "year", y %}
  {% for p in group %}
  <li>
    {% if p.authors %}{{ p.authors | join: ", " }}. {% endif %}
    <strong>{{ p.title }}</strong>.
    {% if p.journal %}<em>{{ p.journal }}</em>{% endif %}{% if p.volume %} {{ p.volume }}{% endif %}{% if p.issue %}({{ p.issue }}){% endif %}{% if p.pages %}:{{ p.pages }}{% endif %}{% if p.year %} ({{ p.year }}){% endif %}.
    {% if p.doi and p.doi != empty %} <a href="https://doi.org/{{ p.doi }}">doi:{{ p.doi }}</a>.{% elsif p.url and p.url != empty %} <a href="{{ p.url }}">Article</a>.{% endif %}
  </li>
  {% endfor %}
</ul>
{% endfor %}

---
title: "Publications - Atomic Photonic Integrated Circuits Laboratory"
heading: "Publications"
kicker: "Research"
layout: gridlay
excerpt: "Publications of the Atomic Photonic Integrated Circuits Laboratory at IISc."
sitemap: false
years: [2026]
permalink: /publications/
wide: true
---

{% assign has_highlights = false %}
{% for publi in site.data.publist %}{% if publi.highlight == 1 %}{% assign has_highlights = true %}{% endif %}{% endfor %}

{% if has_highlights %}
## Group highlights

{% for publi in site.data.publist %}
{% if publi.highlight == 1 %}
<div class="pub-feature" markdown="0">
{% if publi.image %}<img src="{{ site.baseurl }}/images/pubpic/{{ publi.image }}" alt="" loading="lazy">{% endif %}
<div>
<h4>{{ publi.title }}</h4>
<p>{{ publi.description }}</p>
<p><em>{{ publi.authors }}</em></p>
{% if publi.link.url %}<p><a href="{{ publi.link.url }}">{{ publi.link.display }}</a></p>{% endif %}
{% if publi.news1 %}<p><strong>{{ publi.news1 }}</strong></p>{% endif %}
{% if publi.news2 %}<p>{{ publi.news2 }}</p>{% endif %}
</div>
</div>
{% endif %}
{% endfor %}
{% endif %}

## List of publications

### Under review

<div class="publications" data-empty="Nothing listed yet." markdown="0">

{% bibliography -f apic_publications -q @*[published={{0}}]* %}

</div>

### Published

<div class="publications" data-empty="Nothing listed yet." markdown="0">

{%- for y in page.years %}
<h3 class="year">{{y}}</h3>
{% bibliography -f apic_publications -q @*[year={{y}}]* %}
{% endfor %}

</div>

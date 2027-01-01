---
title: "Research - Atomic Photonic Integrated Circuits Laboratory"
heading: "Our research"
kicker: "Research"
layout: gridlay2
excerpt: "Research of the Atomic Photonic Integrated Circuits Laboratory at IISc."
sitemap: false
tags: [10001, 10002, 10003, 10004, 10005, 10006]
permalink: /research/
wide: true
---

<div class="intro-grid" markdown="1">
<div markdown="1">

Our vision is to develop technologies that enable the miniaturization of atom-based systems into platforms that are scalable, compact, energy-efficient, and robust to unavoidable external perturbations. By engineering reliable, high-performance quantum systems, we aim to access previously unexplored regimes and address pressing challenges in the field, enabling both fundamental scientific discovery and technological advances in quantum computing and precision metrology.

Our work is interdisciplinary, drawing on the fundamental physics of atom–light interactions while leveraging integrated photonics and microelectromechanical systems (MEMS). In our research, we use micro- and nanofabrication techniques for device fabrication and metrology, state-of-the-art laser and electronic control systems, ultra-high-vacuum and cryogenic technologies, packaging methods for integrated microsystems, and numerical as well as theoretical approaches.

The technologies we develop have applications that extend beyond quantum systems to, e.g. visible and ultra-violet integrated photonics, co-packaged optics, integrated optical sources and amplifiers.

</div>
<div class="intro-figs" markdown="0">
<img src="{{ site.baseurl }}/images/logopic/Innovation_at_nexus.png" alt="Innovation at the nexus of trapped ions, MOEMS and integrated photonics">
<img src="{{ site.baseurl }}/images/logopic/physics_to_engineering.png" alt="From fundamental physics to engineering">
</div>
</div>

## Trapped-ion quantum hardware overview

Have a look at a video from one of the leading start-ups in trapped-ion quantum hardware, [Quantinuum](https://www.quantinuum.com/), to gain an overview of current research efforts and the state-of-the-art platform in the field.

{% include youtubePlayer.html id="6ZIdE9VnvfM" title="Trapped-ion quantum hardware overview" %}

## Research themes

{% for theme-item in site.data.research_themes %}
{% if theme-item.highlight == 1 %}
<section class="theme" id="{{ theme-item.key }}" markdown="0">
{% if theme-item.hasimage == 1 %}
<div class="theme-img"><img src="{{ site.baseurl }}/images/themepic/{{ theme-item.image }}" alt="{{ theme-item.title | escape }}" loading="lazy"></div>
{% endif %}
<div>
<h3>{{ theme-item.title }}</h3>
<p>{{ theme-item.description }}</p>
{% if theme-item.authors %}<p>Team members: <em>{{ theme-item.authors }}</em></p>{% endif %}
<details class="fold">
<summary>Selected papers</summary>
<div class="fold-body publications" data-empty="Papers will be listed here once available.">
{%- for y in page.tags %}
{%- if y == theme-item.tag -%}
{% bibliography -f apic_publications -q @*[tag={{y}}]* %}
{% endif %}
{% endfor %}
</div>
</details>
</div>
</section>
{% endif %}
{% endfor %}

And more to come.

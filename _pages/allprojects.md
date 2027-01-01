---
title: "All projects - Atomic Photonic Integrated Circuits Laboratory"
heading: "All projects"
kicker: "Research"
layout: textlay
excerpt: "All projects of the Atomic Photonic Integrated Circuits Laboratory at IISc."
sitemap: false
permalink: /allprojects.html
---

## Ongoing projects

{% for project in site.data.project %}
{% if project.ongoing == 1 and project.title != 'TBA' %}
<div class="project" markdown="1">

#### {{ project.title }} ({{ project.period }})

**Call:** {{ project.category }}, *funded by the* {{ project.agency }}

**Awarded to:** {{ project.lead }}

**APIC members:** {{ project.member }}

<details class="fold" markdown="0">
<summary>Popular abstract</summary>
<div class="fold-body">{{ project.summary }}</div>
</details>

<details class="fold" markdown="0">
<summary>Selected papers</summary>
<div class="fold-body publications" data-empty="Papers will be listed here once available.">
{% bibliography -f apic_publications -q @*[grant={{project.key}} || granta={{project.key}} || grantb={{project.key}} || grantc={{project.key}}]* %}
</div>
</details>

</div>
{% endif %}
{% endfor %}

## Past projects

{% for project in site.data.project %}
{% if project.ongoing == 0 and project.title != 'TBA' %}
<div class="project" markdown="1">

#### {{ project.title }} ({{ project.period }})

**Call:** {{ project.category }}, *funded by the* {{ project.agency }}

**Awarded to:** {{ project.lead }}

<details class="fold" markdown="0">
<summary>Popular abstract</summary>
<div class="fold-body">{{ project.summary }}</div>
</details>

<details class="fold" markdown="0">
<summary>Selected papers</summary>
<div class="fold-body publications" data-empty="Papers will be listed here once available.">
{% bibliography -f apic_publications -q @*[grant={{project.key}} || granta={{project.key}} || grantb={{project.key}} || grantc={{project.key}}]* %}
</div>
</details>

</div>
{% endif %}
{% endfor %}

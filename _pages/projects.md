---
title: "Projects - Atomic Photonic Integrated Circuits Laboratory"
heading: "Projects and funding"
kicker: "Research"
layout: textlay
excerpt: "Projects of the Atomic Photonic Integrated Circuits Laboratory."
sitemap: false
permalink: /projects/
---

We are grateful to the following organizations that generously fund our activities:

- [Indian Institute of Science](https://www.iisc.ac.in/)

Their funding supports our work in research, education, and outreach.

## Selected ongoing projects

{% for project in site.data.project %}
{% if project.ongoing == 1 and project.selected == 1 and project.title != 'TBA' %}
<div class="project" markdown="1">

#### {{ project.title }} ({{ project.period }})

**Call:** {{ project.category }}, *funded by the* {{ project.agency }}

**Collaborators:** {{ project.collaborator }}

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

## Selected past projects

{% for project in site.data.project %}
{% if project.ongoing == 0 and project.selected == 1 and project.title != 'TBA' %}
<div class="project" markdown="1">

#### {{ project.title }} ({{ project.period }})

**Call:** {{ project.category }}, *funded by the* {{ project.agency }}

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

All projects, including those not listed here, are on the [full project list]({{ site.baseurl }}/allprojects.html).

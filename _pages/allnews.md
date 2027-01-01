---
title: "News - Atomic Photonic Integrated Circuits Laboratory"
heading: "News"
kicker: "News"
layout: textlay
excerpt: "News from the Atomic Photonic Integrated Circuits Laboratory at IISc."
sitemap: false
permalink: /allnews.html
---

<ul class="news-list" markdown="0">
{% for article in site.data.news %}
<li>
<span class="news-date">{{ article.date }}</span>
{{ article.headline | markdownify }}
</li>
{% endfor %}
</ul>

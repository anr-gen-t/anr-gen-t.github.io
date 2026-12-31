---
layout: page
title: Publications
permalink: /publications/
description: Publications in reverse chronological order.
nav: true
nav_order: 2
---

{% capture publications %}{% bibliography %}{% endcapture %}
{% if publications contains '<li' %}

{% include bib_search.liquid %}

<div class="publications">
{{ publications }}
</div>

{% else %}

The project's publications will be listed here as they appear.

{% endif %}

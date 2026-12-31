---
layout: page
title: Consortium
permalink: /consortium/
description: Partners, members, and organization of the project.
nav: true
nav_order: 3
---

{% include partner_styles.liquid %}

GeN-T brings together three academic partners and two industrial partners, with expertise spanning generative AI, network measurement, and the operation of mobile networks.

{% for partner in site.data.partners %}

<section class="partner">
  <div>{% include partner_logo.liquid partner=partner %}</div>
  <div>
    <h2>{{ partner.name }}</h2>
    <p>{{ partner.role }}</p>
    <ul>
      {% for member in partner.members %}
        <li>
          {% if member.url %}<a href="{{ member.url }}">{{ member.name }}</a>{% else %}<strong>{{ member.name }}</strong>{% endif %},
          {{ member.position }}. {{ member.role }}.
        </li>
      {% endfor %}
    </ul>
  </div>
</section>
{% endfor %}

## Work packages

| | Work package | Lead |
| :-- | :-- | :-- |
| WP1 | Project management and dissemination | Francesco Bronzino (ENS de Lyon) |
| WP2 | Trace generation foundations | Giulio Franzese (EURECOM) |
| WP3 | Generation quality analysis | Kevin Vermeulen (École Polytechnique) |
| WP4 | Integration with network digital twins | Jérémie Leguay (Nokia Bell Labs France) |
| WP5 | Use cases | Guillaume Fraysse (Orange) |

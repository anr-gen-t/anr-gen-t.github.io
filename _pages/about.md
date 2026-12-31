---
layout: about
title: About
permalink: /
headline: "GeN-T: Generative AI for Network Digital Twins"
description: GeN-T is an ANR-funded research project that lays the foundations for systematic synthetic data generation in network digital twins.

selected_papers: false # set to true to list the papers marked with selected={true} in papers.bib
social: true # shows the contact note defined in _config.yml

announcements:
  enabled: true
  scrollable: true
  limit: 5
---

{% include partner_styles.liquid %}

Network Digital Twins (NDTs) rely on two types of data: live measurements from the physical network to stay synchronized with real conditions, and synthetic data to explore potential evolutions, test configurations, and evaluate behavior in scenarios that have not yet been observed. This second type, the generative side of the NDT, is what gives the twin its predictive power, yet it remains the weakest link. The dominant approach, simulation, falls short in three ways: simulators struggle to capture the full complexity of real network environments, require large amounts of calibration data, and are largely proprietary, limiting their accessibility to the broader research community. More fundamentally, even when synthetic data is available, the field lacks systematic tools to determine which scenarios are missing from a dataset and whether the available data is actually representative of the target conditions.

The **GeN-T** project leverages recent advances in generative AI to lay the foundations for systematic synthetic data generation in NDTs, enabling operators to experiment with and reason about network behavior in scenarios that have never been directly observed. To this end, the project pursues four interconnected goals:

1. **Generate.** Develop generative capabilities tailored to network traces, able to produce representative synthetic data even for rare or unseen scenarios by capturing the statistical complexity and context dependencies that characterize real network measurements.
2. **Evaluate.** Establish systematic techniques to assess whether generated data truly covers the spectrum of target scenarios, and to determine when and what new real data needs to be collected to fill remaining gaps.
3. **Integrate.** Bring these generation and evaluation capabilities into modern NDT pipelines through a shared open-source platform.
4. **Validate.** Demonstrate the full approach on three realistic use cases: energy optimization in radio access networks, network autoscaling in the cellular core, and network anomaly detection.

## <a href="{{ '/consortium/' | relative_url }}" style="color: inherit">Consortium</a>

<div class="partner-logos">
  {% for partner in site.data.partners %}
    {% include partner_logo.liquid partner=partner %}
  {% endfor %}
</div>

## Funded by

<div class="partner-logos">
  <a class="partner-logo" href="https://anr.fr/en/" title="Agence nationale de la recherche">
    <img src="{{ '/assets/img/logos/anr.png' | relative_url }}" alt="Project funded by the ANR">
  </a>
</div>

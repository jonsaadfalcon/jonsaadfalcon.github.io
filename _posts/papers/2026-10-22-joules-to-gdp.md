---
layout: paper
categories: papers
permalink: papers/joules-to-gdp
id: joules-to-gdp
title: "Joules-to-GDP: How Much Economic Value Do AI Systems Produce per Unit of Energy?"
authors:
  - Amirreza Zeinali
  - Jon Saad-Falcon
  - Avanika Narayan
  - Mersad Abbasi
  - Jonathan S. Hartley
  - John Hennessy
  - Christopher Ré
  - Azalia Mirhoseini
venue: Preprint
year: 2026
url: /papers/joules-to-gdp
pdf: https://arxiv.org/abs/2610.30858
code: https://github.com/HazyResearch/joules_to_gdp
data: https://huggingface.co/datasets/ScalingIntelligence/joules-to-gdp
type: preprint
featured: true
feature-order: 0
feature-title: "Joules-to-GDP"
feature-description: "Measuring the Economic Value of AI per Unit of Energy"
selected: true
---
Joules-to-GDP (J2G) is a framework for measuring how efficiently AI systems convert energy into economic value. The paper introduces two metrics — Net Value per Joule (NVJ), the output dollar value minus AI execution cost per unit of energy, and Time Saving per Joule (TSJ), the expert time saved per unit of energy — and applies them to 220 GDPval tasks across 44 occupations. Findings include that the most valuable work is not always the most efficient, defaulting to the most capable model can yield less value from the same energy budget, and NVJ/TSJ vary widely across accelerators.

<h2 class="section-title" style="margin-top: 36px;">Coverage &amp; Adoption</h2>

<p style="font-size: 0.92rem; color: #555; line-height: 1.7;">Selected industry and community references to <em>Joules-to-GDP</em>.</p>

<h3 style="font-family: Georgia, serif; font-size: 1rem; font-weight: 700; color: #2E7D6F; margin-top: 24px; margin-bottom: 8px;">Industry &amp; Analyst</h3>
<ul class="pub-list">
{% for item in site.data.joules-to-gdp-coverage %}
  {% if item.category == "industry" %}
  <li class="pub-item">
    <div class="pub-title">{{ item.title }}</div>
    <div class="pub-venue" style="font-style: normal;">{{ item.publisher }} &middot; {{ item.date }}</div>
    <div class="pub-links"><a class="pub-link" href="{{ item.url }}" target="_blank">read</a></div>
  </li>
  {% endif %}
{% endfor %}
</ul>

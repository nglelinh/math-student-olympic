---
layout: page
title: "William Lowell Putnam Mathematical Competition"
lang: en
permalink: /en/de-thi/putnam/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <strong>Putnam</strong>
</nav>

The **William Lowell Putnam Mathematical Competition** is the premier annual undergraduate mathematics competition in North America, administered by the Mathematical Association of America (MAA). This section presents bilingual statements with concise original solutions/sketches, crediting the MAA for problem statements and linking to [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/) for unofficial reference solutions.

## Digitized exams

<div class="thtt-issue-grid">
{% for a in site.data.putnam.exams %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge_en }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en }}</h3>
      <p class="thtt-issue-card-meta">{{ a.problems }} problems · with solutions</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en }}</p>
    </div>
  </a>
{% endfor %}
</div>

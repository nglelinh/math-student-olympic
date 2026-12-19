---
layout: page
title: "Moscow Institute of Physics and Technology (MIPT) Student Mathematics Olympiad"
lang: en
permalink: /en/de-thi/mipt/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <strong>MIPT</strong>
</nav>

The Moscow Institute of Physics and Technology (MIPT / МФТИ) holds traditional student mathematics olympiads twice a year (May and December) in Dolgoprudny, featuring deep problems in real and complex analysis, linear algebra, convex geometry, combinatorics, and topology. This section presents bilingual Vietnamese and English editions of the official problem sets and solutions from the MIPT organisers' archive (`rkarasev.ru`).

## Digitized exams

<div class="thtt-issue-grid">
{% for a in site.data.mipt.exams %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge_en }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{{ a.problems }} problems, with solutions</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en }}</p>
    </div>
  </a>
{% endfor %}
</div>

Each exam page requires signing in. This section now covers all 26 official editions from 2012 to 2026.

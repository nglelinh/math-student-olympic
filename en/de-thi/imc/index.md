---
layout: page
title: "International Mathematics Competition for University Students (IMC)"
lang: en
permalink: /en/de-thi/imc/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <strong>IMC</strong>
</nav>

The International Mathematics Competition for University Students (IMC) is a competition for university students, held every year since 1994. Each competition has two competition days with 5 problems each, covering algebra, analysis, combinatorics and geometry. The organisers publish the problems and official solutions in English in the IMC archive (imc-math.org.uk). This section gives a Vietnamese translation and the English text of those papers.

## Digitized exams

<div class="thtt-issue-grid">
{% for a in site.data.imc.exams %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge_en }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en }}</h3>
      <p class="thtt-issue-card-meta">{{ a.problems }} problems{% if a.solutions == false %}, problems only{% else %}, with solutions{% endif %}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en }}</p>
    </div>
  </a>
{% endfor %}
</div>

Each exam page requires signing in. This archive now covers **100% of all 33 IMC editions from 1994 through 2026** (66 papers, 354 problems with official solutions).

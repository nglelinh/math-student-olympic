---
layout: page
title: "Faculty of Mechanics and Mathematics, Moscow State University (Mechmat MGU)"
lang: en
permalink: /en/de-thi/mechmat-mgu/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <strong>Mechmat MGU</strong>
</nav>

The Faculty of Mechanics and Mathematics of Moscow State University holds an all-faculty student mathematics olympiad and olympiads organised by its departments, among them the Geometry and Topology Olympiad of the Department of Differential Geometry and Applications (for first- and second-year students) and the Student Algebra Olympiad of the Department of Higher Algebra. Some all-faculty olympiad papers from 2001 and 2006–2011 were published in the journal *Математическое просвещение* and are available in the [journal section]({{ '/en/tap-chi/matpros/' | relative_url }}). This section is for the exams taken from the pages of the faculty and its departments.

## Digitized exams

### Geometry and Topology Olympiad (Department of Differential Geometry and Applications)

<div class="thtt-issue-grid">
{% for a in site.data.mechmat_mgu.exams %}{% if a.series == 'dfgm' %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge_en }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{{ a.problems }} problems{% if a.solutions == false %}, problems only{% else %}, with solutions{% endif %}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en }}</p>
    </div>
  </a>
{% endif %}{% endfor %}
</div>

The Geometry and Topology Olympiad of 13 April 2006 (file olimpiada-v2006.pdf on the department page) is the same paper as the one of 13 April 2006 already included in the article [Student olympiads in geometry and topology]({{ '/en/tap-chi/matpros/mp11-geometry-topology/' | relative_url }}) in the journal section *Математическое просвещение*, issue 11, so it is not repeated here.

### Student Algebra Olympiad (Department of Higher Algebra)

<div class="thtt-issue-grid">
{% for a in site.data.mechmat_mgu.exams %}{% if a.series == 'algebra' %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge_en }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{{ a.problems }} problems{% if a.solutions == false %}, problems only{% else %}, with solutions{% endif %}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en }}</p>
    </div>
  </a>
{% endif %}{% endfor %}
</div>

Each exam page requires signing in. Other department olympiads will be added in later batches.

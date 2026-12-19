---
layout: page
title: "Saint Petersburg State University (SPbSU) Student Mathematics Contests"
lang: en
permalink: /en/de-thi/spbsu/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <strong>SPbSU</strong>
</nav>

The Student Mathematics Contests at the Faculty of Mathematics and Mechanics, Saint Petersburg State University (SPbSU / СПбГУ), are held under the auspices of the St. Petersburg Mathematical Society (`mathsoc.spb.ru/konkurs/`). Unlike timed in-person olympiads, these are take-home research-style competitions whose problems—proposed by leading mathematicians such as A. M. Vershik, F. V. Petrov, K. P. Kokhas, A. A. Lodkin, and A. I. Khrabrov—do not come with an official solutions booklet. This section digitizes the complete archive of **9 official contests (1987–2015)** (160 problems in bilingual Vietnamese and English).

## Digitized contests

<div class="thtt-issue-grid">
{% for a in site.data.spbsu.exams %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge_en }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{{ a.problems }} research problems (problems only)</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en }}</p>
    </div>
  </a>
{% endfor %}
</div>

Each contest page requires signing in.

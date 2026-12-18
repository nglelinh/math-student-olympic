---
layout: page
title: "Математическое просвещение (Mathematical Enlightenment)"
lang: en
permalink: /en/tap-chi/matpros/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/tap-chi/' | relative_url }}">Journals</a> / <strong>Математическое просвещение</strong>
</nav>

*Математическое просвещение* (Mathematical Enlightenment) is a periodical collection published by the Moscow Center for Continuous Mathematical Education (MCCME). The third series has appeared since 1997 and has a section "Конкурсы и олимпиады" (Contests and olympiads), which includes articles with the problems and solutions of student mathematics olympiads of the Faculty of Mechanics and Mathematics of MGU, of MIPT and of other student competitions. The articles below are translated into English; the problems, formulas and solutions are retyped.

## Digitized articles on student mathematics olympiads (9 articles)

<div class="thtt-issue-grid">
{% for a in site.data.matpros.articles %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">Issue {{ a.issue }} ({{ a.year }})</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en | default: a.title }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{% assign au = a.authors_en | default: a.authors %}{{ au }}{% if au != "" %} &middot; {% endif %}Pages {{ a.pages }}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en | default: a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

The articles are ordered by journal issue. Each article page requires signing in.

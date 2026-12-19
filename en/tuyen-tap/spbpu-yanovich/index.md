---
layout: page
title: "Student Mathematics Olympiad Problems (SPbPU, E. A. Yanovich)"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <strong>SPbPU (Yanovich, 2009)</strong>
</nav>

*Задачи студенческих математических олимпиад* by E. A. Yanovich (Saint Petersburg State Polytechnical University — SPbPU, 2009, 96 pages) collects the problems and detailed solutions from the SPbPU student mathematics olympiads of 2004–2008 (Part 1), the Saint Petersburg inter-university technical student olympiads of 2004–2008 (Part 2), selected special formulas and theorems (Part 3), and self-study problems (Part 4). This section provides Vietnamese and English editions typeset in LaTeX.

## Digitized chapters

<div class="thtt-issue-grid">
{% for a in site.data.spbpu_yanovich.chapters %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge_en }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en }}</h3>
      <p class="thtt-issue-card-meta">{% if a.slug == 'spbpu-self-study' %}{{ a.problems }} self-study problems{% elsif a.problems > 0 %}{{ a.problems }} problems, with solutions{% else %}Reference handbook{% endif %}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en }}</p>
    </div>
  </a>
{% endfor %}
</div>

Each chapter page requires signing in. All 10 exams of Parts 1 and 2 (103 problems with solutions, 2 SVG figures) are now digitized: SPbPU 2004–2008 (43 problems) and Saint Petersburg technical universities 2004–2008 (60 problems). **100% of Yanovich (2009) is now digitized:** Parts 1–2 (10 exams, 103 solved problems, 2 SVG figures), Part 3 (37 formulas & theorems), and Part 4 (22 self-study + 40 problems from the 2009 All-Russian Internet Olympiad).

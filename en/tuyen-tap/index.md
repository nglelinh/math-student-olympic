---
layout: page
title: "Problem Collections and Books"
lang: en
permalink: /en/tuyen-tap/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <strong>Collections</strong>
</nav>

<p>Problem books and collections for university student mathematics olympiads and higher mathematics.</p>

This section is being digitized in batches. Batches 1–7 complete **100% of E. A. Yanovich's collection** (SPbPU, 2009): 10 solved exams (103 problems, 2 SVG figures), Part 3 (37 formulas & theorems), and Part 4 (62 self-study & 2009 Internet Olympiad problems). Also **100% complete: the KFU Kazan collection** (I. S. Grigoryeva, 2011 — 11 exams from 1999 & 2001–2010, 89 solved problems). *Задачи студенческих математических олимпиад* (SPbPU, 2009); the remaining chapters and the KFU collection are planned for subsequent batches.

<div class="thtt-issue-grid">
{% assign sec = site.data.smo_sections.sections | where: "slug", "tuyen-tap" | first %}
{% for it in sec.items %}
  {% if it.url %}<a class="thtt-issue-card" href="{{ it.url | prepend: '/en' | relative_url }}">{% else %}<div class="thtt-issue-card">{% endif %}
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ it.status_en | default: it.status }}</span>
      <h3 class="thtt-issue-card-title">{{ it.title_en | default: it.title }}</h3>
      <p class="thtt-issue-card-meta">Source: {{ it.source_en | default: it.source }}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ it.note_en | default: it.note }}</p>
    </div>
  {% if it.url %}</a>{% else %}</div>{% endif %}
{% endfor %}
</div>

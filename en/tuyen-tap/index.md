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

This section is being digitized in batches. Batches 1–5 complete all of Parts 1 and 2 with 10 exams (103 problems with solutions): SPbPU 2004–2008 (43 problems) and Saint Petersburg technical universities 2004–2008 (60 problems) from E. A. Yanovich's collection *Задачи студенческих математических олимпиад* (SPbPU, 2009); the remaining chapters and the KFU collection are planned for subsequent batches.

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

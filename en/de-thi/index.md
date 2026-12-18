---
layout: page
title: "Archive of Student Mathematics Olympiad Exams"
lang: en
permalink: /en/de-thi/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <strong>Exams</strong>
</nav>

<p>Exams of Russian universities, the International Mathematics Competition for University Students (IMC) and the Vietnam Student Mathematics Olympiad.</p>
  

This section is being digitized. The first batch of the archive of the Faculty of Mechanics and Mathematics of Moscow State University (Mechmat MGU) is available; the other sources are being prepared.

<div class="thtt-issue-grid">
{% assign sec = site.data.smo_sections.sections | where: "slug", "de-thi" | first %}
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
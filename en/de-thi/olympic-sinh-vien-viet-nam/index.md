---
layout: page
title: "Vietnam National Student Mathematics Olympiad"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <strong>Vietnam Student Mathematics Olympiad</strong>
</nav>

The Vietnam Student Mathematics Olympiad was initiated by the Vietnam Mathematical Society and is open to students of universities, colleges and academies across the country. At university level, each contestant sits one subject, Algebra or Analysis, and is placed in Division A or Division B according to the group of institutions. Each year the organisers publish proceedings containing the official exams, solutions and problems proposed by the participating institutions. This section gives the Vietnamese text and an English translation of the official university exams and their solutions.

## Digitized exams

<div class="thtt-issue-grid">
{% for a in site.data.osv_vn.exams %}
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

Each exam page requires signing in. Other subjects, divisions and years will be added in later batches.

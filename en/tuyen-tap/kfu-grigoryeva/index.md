---
layout: page
title: "Kazan Student Mathematics Olympiads (KFU, I. S. Grigoryeva)"
lang: en
permalink: /en/tuyen-tap/kfu-grigoryeva/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <strong>KFU Kazan (Grigoryeva, 2011)</strong>
</nav>

*Казанские студенческие олимпиады по математике* by I. S. Grigoryeva (Kazan Federal University — KFU, 2011, 48 pages) collects 11 years of the Lobachevsky Student Mathematics Olympiads (1999 and 2001–2010, 89 problems total) with answers, hints, and full solutions. This section is 100% complete in Vietnamese and English, typeset in LaTeX.

## Digitized years

<div class="thtt-issue-grid">
{% for a in site.data.kfu_grigoryeva.chapters %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge_en }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en }}</h3>
      <p class="thtt-issue-card-meta">{{ a.problems }} problems, with solutions</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en }}</p>
    </div>
  </a>
{% endfor %}
</div>

Each exam page requires signing in. All 11 years (89 problems) have been mathematically verified with source typos documented and corrected.

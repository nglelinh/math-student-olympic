---
layout: page
title: "Student Mathematics Olympiad Problems (V. A. Sadovnichiy, A. S. Podkolzin, 1978)"
lang: en
permalink: /en/tuyen-tap/sadovnichiy/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <strong>Sadovnichiy &amp; Podkolzin (1978)</strong>
</nav>

*Задачи студенческих олимпиад по математике* by **V. A. Sadovnichiy** and **A. S. Podkolzin** (Moscow, Nauka, 1978, 208 pages, 560 problems) is a classic compendium of Soviet university student mathematics olympiads.

- **Chapter I** (problems 1–450): University-level student olympiads (Round I) — *not yet digitized*.
- **Chapter II** (problems 451–514): All-Union Student Mathematics Olympiads (Round II, 1975–1977) — **100% complete (64 problems, all with full solutions)**.
- **Chapter III** (problems 515–560): Student contest problems and miscellaneous problems — **100% complete (46 problems, 23 odd-numbered solutions from the book)**.

## Digitized sections

<div class="thtt-issue-grid">
{% for a in site.data.sadovnichiy.chapters %}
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

Each exam page requires signing in. All 64 Chapter II problems are presented bilingually in Vietnamese and English with LaTeX typesetting. Where the original book provides only a hint or final answer (problems 493, 507, 513), full step-by-step derivations are added.

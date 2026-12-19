---
layout: page
title: "IMC Preparation Material — A Brief IMC Training (Michael A. Daas, Leiden, 2024)"
lang: en
permalink: /en/tuyen-tap/imc-training/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <strong>IMC Training</strong>
</nav>

*A Brief IMC Training* by **Michael A. Daas** (Mathematical Institute Leiden, December 11, 2024, 99 pages) is a structured preparation textbook for the **International Mathematics Competition for University Students (IMC)**, adapted from the Dutch university training syllabi in Amsterdam, Utrecht, and Leiden. All **12 chapters**—covering concise theory notes, **27 worked examples**, **362 exercises**, and **247 curated IMC problems** (**609 problems** in total)—are 100% digitized in Vietnamese and English with verified LaTeX.

## All 12 chapters

<div class="thtt-issue-grid">
{% for a in site.data.imc_training.chapters %}
  <a class="thtt-issue-card" href="{{ a.url | prepend: '/en' | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge_en }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title_en }}</h3>
      <p class="thtt-issue-card-meta">pp. {{ a.pages }} &middot; {{ a.examples }} examples &middot; {{ a.problems }} problems ({{ a.exercises }} exercises + {{ a.imc_problems }} IMC)</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary_en }}</p>
    </div>
  </a>
{% endfor %}
</div>

More challenging problems are marked with an asterisk (∗). Pair these notes with the complete [IMC 1994–2026 archive]({{ '/en/de-thi/imc/' | relative_url }}).

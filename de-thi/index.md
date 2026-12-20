---
layout: page
title: "Kho đề thi Olympic Toán sinh viên"
lang: vi
permalink: /de-thi/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <strong>Đề thi</strong>
</nav>

<p>Đề thi của các đại học Nga, Olympic Toán Sinh viên Quốc tế (IMC) và Olympic Toán Sinh viên toàn quốc Việt Nam.</p>
  

Mục này đang được bổ sung. Kho đề của Khoa Toán – Cơ, Đại học Quốc gia Moskva (Mechmat MGU) đã có đợt đầu; các nguồn khác đang được chuẩn bị.

<div class="thtt-issue-grid">
{% assign sec = site.data.smo_sections.sections | where: "slug", "de-thi" | first %}
{% for it in sec.items %}
  {% if it.url %}<a class="thtt-issue-card" href="{{ it.url | relative_url }}">{% else %}<div class="thtt-issue-card">{% endif %}
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ it.status | default: it.status }}</span>
      <h3 class="thtt-issue-card-title">{{ it.title | default: it.title }}</h3>
      <p class="thtt-issue-card-meta">Nguồn: {{ it.source | default: it.source }}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ it.note | default: it.note }}</p>
    </div>
  {% if it.url %}</a>{% else %}</div>{% endif %}
{% endfor %}
</div>
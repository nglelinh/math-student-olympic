---
layout: page
title: "Olympic Toán Sinh viên Quốc tế (IMC)"
lang: vi
permalink: /de-thi/imc/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <strong>IMC</strong>
</nav>

Olympic Toán Sinh viên Quốc tế (International Mathematics Competition for University Students, IMC) là kỳ thi dành cho sinh viên đại học, tổ chức hằng năm từ năm 1994. Mỗi kỳ thi gồm hai ngày thi, mỗi ngày có 5 bài, với các chủ đề đại số, giải tích, tổ hợp và hình học. Ban tổ chức công bố đề thi và lời giải chính thức bằng tiếng Anh trên trang lưu trữ của IMC (imc-math.org.uk). Mục này đăng bản dịch tiếng Việt và bản tiếng Anh của các đề đó.

## Đề đã số hóa

<div class="thtt-issue-grid">
{% for a in site.data.imc.exams %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta">{{ a.problems }} bài{% if a.solutions == false %}, chỉ có đề{% else %}, kèm lời giải{% endif %}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

Mỗi trang đề cần đăng nhập. Kho hiện đã hoàn tất **100% toàn bộ 33 kỳ thi IMC từ năm 1994 đến năm 2026** (66 đề thi, 354 bài toán kèm lời giải chính thức).

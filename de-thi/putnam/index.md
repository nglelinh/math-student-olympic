---
layout: page
title: "Kỳ thi Toán Sinh viên William Lowell Putnam"
lang: vi
permalink: /de-thi/putnam/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <strong>Putnam</strong>
</nav>

**William Lowell Putnam Mathematical Competition** (gọi tắt là **Putnam**) là kỳ thi Toán sinh viên danh giá bậc nhất Bắc Mỹ do Hiệp hội Toán học Hoa Kỳ (MAA) tổ chức hằng năm. Mục này giới thiệu đề bài chính thức song ngữ Việt – Anh cùng lời giải/phác thảo chứng minh biên soạn riêng và dẫn nguồn tới [Putnam Archive của Kiran Kedlaya](https://kskedlaya.org/putnam-archive/) cho phần lời giải tham khảo đầy đủ.

## Đề đã số hóa

<div class="thtt-issue-grid">
{% for a in site.data.putnam.exams %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta">{{ a.problems }} bài · kèm lời giải</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

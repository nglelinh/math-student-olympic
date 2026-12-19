---
layout: page
title: "Olympic Toán Sinh viên Viện Vật lý và Công nghệ Moskva (MIPT)"
lang: vi
permalink: /de-thi/mipt/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <strong>MIPT</strong>
</nav>

Viện Vật lý và Công nghệ Moskva (МФТИ — MIPT) tổ chức Olympic Toán sinh viên truyền thống hai đợt mỗi năm (tháng 5 và tháng 12) tại Dolgoprudny, với các bài toán giàu chiều sâu về giải tích thực và phức, đại số tuyến tính, hình học lồi, tổ hợp và tôpô. Mục này số hóa song ngữ Việt – Anh các đề thi và lời giải chính thức từ kho lưu trữ của ban tổ chức MIPT (`rkarasev.ru`).

## Đề đã số hóa

<div class="thtt-issue-grid">
{% for a in site.data.mipt.exams %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{{ a.problems }} bài, kèm lời giải</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

Mỗi trang đề cần đăng nhập. Chuyên mục đã hoàn tất toàn bộ 26 kỳ thi chính thức giai đoạn 2012–2026.

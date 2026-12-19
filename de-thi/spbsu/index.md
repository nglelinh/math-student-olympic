---
layout: page
title: "Cuộc thi Toán học Sinh viên Đại học Tổng hợp Saint Petersburg (SPbSU)"
lang: vi
permalink: /de-thi/spbsu/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <strong>SPbSU</strong>
</nav>

Các cuộc thi Toán học Sinh viên tại Khoa Toán – Cơ, Đại học Tổng hợp Saint Petersburg (СПбГУ — SPbSU) được tổ chức dưới sự bảo trợ của Hội Toán học Saint Petersburg (`mathsoc.spb.ru/konkurs/`). Khác với kỳ thi tại phòng kéo dài vài giờ, đây là cuộc thi giải toán tại nhà mang tính nghiên cứu sâu — nhiều bài toán do các nhà toán học hàng đầu như A. M. Vershik, F. V. Petrov, K. P. Kokhas, A. A. Lodkin, A. I. Khrabrov đề xuất, nên không có tập lời giải chính thức. Mục này số hóa trọn bộ **9 kỳ thi chính thức giai đoạn 1987–2015** (160 bài toán song ngữ Việt – Anh).

## Các kỳ thi đã số hóa

<div class="thtt-issue-grid">
{% for a in site.data.spbsu.exams %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{{ a.problems }} bài nghiên cứu (chỉ có đề)</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

Mỗi trang đề cần đăng nhập.

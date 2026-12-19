---
layout: page
title: "Tài liệu ôn luyện IMC — A Brief IMC Training (Michael A. Daas, Leiden, 2024)"
lang: vi
permalink: /tuyen-tap/imc-training/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <strong>Tài liệu ôn luyện IMC</strong>
</nav>

Giáo trình *A Brief IMC Training* của **Michael A. Daas** (Viện Toán học Leiden, ngày 11/12/2024, 99 trang) là tài liệu ôn luyện chuyên sâu chuẩn bị cho kỳ thi **Olympic Toán Sinh viên Quốc tế (IMC)**, tổng hợp từ giáo trình huấn luyện đội tuyển Hà Lan (Amsterdam, Utrecht, Leiden). Toàn bộ **12 chương** gồm phần tóm tắt lý thuyết, **27 ví dụ giải mẫu**, **362 bài tập tự luyện** và **247 bài toán tuyển chọn từ IMC** (tổng cộng **609 bài toán**) đã được số hóa hoàn chỉnh song ngữ Việt–Anh với công thức chuẩn LaTeX.

## Danh sách 12 chương

<div class="thtt-issue-grid">
{% for a in site.data.imc_training.chapters %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta">Trang {{ a.pages }} &middot; {{ a.examples }} ví dụ &middot; {{ a.problems }} bài ({{ a.exercises }} bài tập + {{ a.imc_problems }} IMC)</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

Các bài toán khó hơn được tác giả đánh dấu hoa thị (∗). Bạn có thể kết hợp mục này với toàn bộ kho đề và lời giải [IMC 1994–2026]({{ '/de-thi/imc/' | relative_url }}).

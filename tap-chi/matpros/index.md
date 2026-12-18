---
layout: page
title: "Математическое просвещение (Khai sáng Toán học)"
lang: vi
permalink: /tap-chi/matpros/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tap-chi/' | relative_url }}">Tạp chí</a> / <strong>Математическое просвещение</strong>
</nav>

*Математическое просвещение* (Khai sáng Toán học) là tuyển tập định kỳ do Trung tâm Giáo dục Toán học Liên tục Moscow (MCCME) phát hành. Loạt thứ ba ra từ năm 1997 và có chuyên mục "Конкурсы и олимпиады" (Các cuộc thi và Olympic), trong đó có các bài đăng đề và lời giải Olympic Toán sinh viên của Khoa Toán – Cơ MGU, của MIPT và của các kỳ thi sinh viên khác. Các bài dưới đây được dịch sang tiếng Việt, gõ lại đề, công thức và lời giải.

## Đợt 1: các bài về Olympic Toán sinh viên

<div class="thtt-issue-grid">
{% for a in site.data.matpros.articles %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">Số {{ a.issue }} ({{ a.year }})</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{{ a.authors }} &middot; Trang {{ a.pages }}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

Các bài khác về Olympic Toán sinh viên trong loạt này (số 7, 10, 11, 12 và 14) sẽ được số hóa ở các đợt sau.

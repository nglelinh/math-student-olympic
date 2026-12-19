---
layout: page
title: "Задачи студенческих математических олимпиад (SPbPU, E. A. Yanovich)"
lang: vi
permalink: /tuyen-tap/spbpu-yanovich/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <strong>SPbPU (Yanovich, 2009)</strong>
</nav>

Cuốn *Задачи студенческих математических олимпиад* của E. A. Yanovich (Đại học Bách khoa Saint Petersburg — SPbPU, 2009, 96 trang) tổng hợp các đề thi và lời giải chi tiết của Olympic Toán sinh viên SPbPU giai đoạn 2004–2008 (Phần 1), Olympic Toán sinh viên các trường đại học kỹ thuật Saint Petersburg giai đoạn 2004–2008 (Phần 2), các công thức và định lý chọn lọc (Phần 3) cùng hệ thống bài tập tự luyện (Phần 4). Mục này đăng bản dịch tiếng Việt và bản tiếng Anh kèm công thức chuẩn LaTeX.

## Các phần đã số hóa

<div class="thtt-issue-grid">
{% for a in site.data.spbpu_yanovich.chapters %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta">{% if a.slug == 'spbpu-self-study' %}{{ a.problems }} bài tự luyện{% elsif a.problems > 0 %}{{ a.problems }} bài, kèm lời giải{% else %}Cẩm nang công thức &amp; định lý{% endif %}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

Mỗi trang đề cần đăng nhập. Đã hoàn tất 100% Phần 1 và Phần 2 gồm 10 đề (103 bài kèm lời giải, 2 hình SVG): SPbPU 2004–2008 (43 bài) và liên trường kỹ thuật Saint Petersburg 2004–2008 (60 bài). **Đã hoàn tất 100% cuốn sách Yanovich (2009):** Phần 1–2 (10 đề, 103 bài kèm lời giải, 2 hình SVG), Phần 3 (37 công thức & định lý) và Phần 4 (22 bài tự luyện + 40 bài Olympic Internet toàn Nga 2009).

---
layout: page
title: "Задачи студенческих олимпиад по математике (V. A. Sadovnichiy, A. S. Podkolzin, 1978)"
lang: vi
permalink: /tuyen-tap/sadovnichiy/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <strong>Sadovnichiy &amp; Podkolzin (1978)</strong>
</nav>

Cuốn *Задачи студенческих олимпиад по математике* của **V. A. Sadovnichiy** và **A. S. Podkolzin** (Москва, «Наука», 1978, 208 trang, 560 bài toán) là một trong những tuyển tập kinh điển về đề thi Olympic Toán sinh viên Liên Xô.

- **Chương I** (bài 1–450): Đề thi Olympic sinh viên tại các trường đại học (vòng I) — **đã hoàn tất 100% (450 bài, 14 chủ đề)**.
- **Chương II** (bài 451–514): Đề thi Olympic Toán sinh viên Toàn Liên Xô (vòng II, 1975–1977) — **đã hoàn tất 100% (64 bài, toàn bộ có lời giải đầy đủ)**.
- **Chương III** (bài 515–560): Bài toán các cuộc thi sinh viên và các bài toán khác — **đã hoàn tất 100% (46 bài, 23 lời giải bài lẻ theo sách gốc)**.

## Toàn bộ 560 bài đã số hóa

<div class="thtt-issue-grid">
{% for a in site.data.sadovnichiy.chapters %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta">{{ a.problems }} bài</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

Mỗi trang đề cần đăng nhập. Toàn bộ **560 bài toán** (Chương I–III) đã được số hóa song ngữ Việt–Anh và trình bày bằng công thức LaTeX chuẩn. Đối với Chương II, toàn bộ 64 bài đều kèm lời giải chi tiết (bổ sung đầy đủ lời giải cho bài 493, 507, 513 vốn chỉ có gợi ý/đáp số trong sách gốc); Chương III kèm 23 lời giải bài lẻ theo sách gốc.

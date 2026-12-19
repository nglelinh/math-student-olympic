---
layout: page
title: "Казанские студенческие олимпиады по математике (KFU, I. S. Grigoryeva)"
lang: vi
permalink: /tuyen-tap/kfu-grigoryeva/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <strong>KFU Kazan (Grigoryeva, 2011)</strong>
</nav>

Cuốn *Казанские студенческие олимпиады по математике* của I. S. Grigoryeva (Đại học Tổng hợp Liên bang Kazan — KFU, 2011, 48 trang) tổng hợp 11 năm đề thi Olympic Toán sinh viên Lobachevsky giai đoạn 1999 và 2001–2010 (tổng cộng 89 bài toán), kèm đáp số, gợi ý và lời giải chi tiết. Mục này đã hoàn tất 100% song ngữ Việt–Anh với công thức chuẩn LaTeX.

## Các năm đã số hóa

<div class="thtt-issue-grid">
{% for a in site.data.kfu_grigoryeva.chapters %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta">{{ a.problems }} bài, kèm lời giải</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endfor %}
</div>

Mỗi trang đề cần đăng nhập. Toàn bộ 11 năm (89 bài toán) đã được đối chiếu và hiệu đính các lỗi in gốc trong sách.

---
layout: page
title: "Olympic Toán Sinh viên toàn quốc (Việt Nam)"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <strong>Olympic Toán Sinh viên Việt Nam</strong>
</nav>

Kỳ thi Olympic Toán học Sinh viên Việt Nam do Hội Toán học Việt Nam khởi xướng, dành cho sinh viên các trường đại học, cao đẳng và học viện trong cả nước. Ở bậc đại học, thí sinh thi một môn: Đại số hoặc Giải tích, và được chia thành Bảng A và Bảng B theo nhóm trường. Mỗi năm ban tổ chức phát hành một cuốn kỷ yếu gồm đề thi chính thức, hướng dẫn giải và các bài đề xuất của các trường tham dự. Mục này đăng bản tiếng Việt và bản tiếng Anh của các đề thi chính thức bậc đại học cùng hướng dẫn giải.

## Đề đã số hóa

<div class="thtt-issue-grid">
{% for a in site.data.osv_vn.exams %}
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

Mỗi trang đề cần đăng nhập. Các môn, các bảng và các năm khác sẽ được bổ sung ở các đợt sau.

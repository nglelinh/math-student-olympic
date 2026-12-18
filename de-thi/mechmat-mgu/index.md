---
layout: page
title: "Khoa Toán – Cơ, Đại học Quốc gia Moskva (Mechmat MGU)"
lang: vi
permalink: /de-thi/mechmat-mgu/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <strong>Mechmat MGU</strong>
</nav>

Khoa Toán – Cơ của Đại học Quốc gia Moskva tổ chức Olympic Toán sinh viên toàn khoa và các Olympic theo bộ môn, trong đó có Olympic Hình học và Tôpô của Bộ môn Hình học vi phân và ứng dụng (cho sinh viên năm thứ nhất và năm thứ hai) và Olympic Đại số sinh viên của Bộ môn Đại số cao cấp. Một số đề Olympic toàn khoa các năm 2001 và 2006–2011 đã được đăng trong tạp chí *Математическое просвещение* và đã có trong [mục tạp chí]({{ '/tap-chi/matpros/' | relative_url }}). Mục này dành cho các đề lấy từ trang của khoa và của các bộ môn.

## Đề đã số hóa

### Olympic Hình học và Tôpô (Bộ môn Hình học vi phân và ứng dụng)

<div class="thtt-issue-grid">
{% for a in site.data.mechmat_mgu.exams %}{% if a.series == 'dfgm' %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{{ a.problems }} bài{% if a.solutions == false %}, chỉ có đề{% else %}, kèm lời giải{% endif %}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endif %}{% endfor %}
</div>

Đề Olympic Hình học và Tôpô ngày 13/4/2006 (tệp olimpiada-v2006.pdf trên trang của bộ môn) trùng với đề ngày 13/4/2006 đã có trong bài [Olympic sinh viên về hình học và tôpô]({{ '/tap-chi/matpros/mp11-geometry-topology/' | relative_url }}) của mục tạp chí *Математическое просвещение*, số 11, nên không làm lại ở đây.

### Olympic Đại số sinh viên (Bộ môn Đại số cao cấp)

<div class="thtt-issue-grid">
{% for a in site.data.mechmat_mgu.exams %}{% if a.series == 'algebra' %}
  <a class="thtt-issue-card" href="{{ a.url | relative_url }}">
    <div class="thtt-issue-card-body">
      <span class="thtt-issue-badge">{{ a.badge }}</span>
      <h3 class="thtt-issue-card-title">{{ a.title }}</h3>
      <p class="thtt-issue-card-meta" lang="ru">{{ a.title_ru }}</p>
      <p class="thtt-issue-card-meta">{{ a.problems }} bài{% if a.solutions == false %}, chỉ có đề{% else %}, kèm lời giải{% endif %}</p>
      <p style="font-size:0.9rem;color:#555;margin-top:6px;">{{ a.summary }}</p>
    </div>
  </a>
{% endif %}{% endfor %}
</div>

Mỗi trang đề cần đăng nhập. Các kỳ thi khác của các bộ môn sẽ được bổ sung ở các đợt sau.

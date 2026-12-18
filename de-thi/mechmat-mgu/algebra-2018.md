---
layout: page
title: "Olympic Đại số sinh viên lần thứ XIII trên Mechmat MGU, 11/12/2018"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2018/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2018</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Тринадцатая студенческая олимпиада по алгебре на мехмате МГУ, 11 декабря 2018 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Bản “lời giải” do bộ môn đăng chỉ ghi người đề xuất từng bài; với phần lớn các bài, lời giải được ghi là “Sắp có”.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Có một “ma trận nút” $$5 \times 5$$. Mỗi nút sáng màu đỏ hoặc màu xanh lá. Khi nhấn một nút thì nút đó và tất cả các nút kề với nó (theo chiều dọc và theo chiều ngang) đổi màu. Có đúng là từ bất kỳ trạng thái ban đầu nào cũng có thể thu được một ma trận hoàn toàn màu xanh lá không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Trong Olympic đại số, $$n$$ người tham dự đã xếp các hạng từ hạng nhất đến hạng thứ $$n$$. Sau đó chính các sinh viên ấy tham dự Olympic lý thuyết số và cũng xếp các hạng từ hạng nhất đến hạng thứ $$n$$, và với mỗi sinh viên, tổng các hạng đã đạt được hóa ra là một số nguyên tố. Điều này có thể xảy ra với mọi $$n$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Chứng minh rằng một đa thức trăm biến với hệ số phức hoặc không có nghiệm nào mà mọi tọa độ đều có môđun bằng đơn vị, hoặc có vô hạn nghiệm như vậy. (Đa thức trăm biến là đa thức có một trăm đơn thức.)
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Với một ma trận thực vô hạn (về bên phải) cỡ $$100 \times \infty$$, số các phần phụ cấp một trăm có môđun lớn hơn $$\varepsilon$$ là hữu hạn với mọi $$\varepsilon > 0$$. Chứng minh rằng có một tổ hợp tuyến tính không tầm thường của các hàng là một dãy hội tụ. Có thể khẳng định điều tương tự không nếu biết ít hơn một chút: với mọi $$\varepsilon > 0$$ có một số $$n$$ sao cho mỗi phần phụ có môđun lớn hơn $$\varepsilon$$ đều chứa một trong $$n$$ cột đầu tiên?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Ta gọi một ma trận vuông là *suy biến đều* nếu mỗi hàng của nó được biểu diễn tuyến tính qua các hàng còn lại. Có đúng là mọi ma trận suy biến đều có thể phân tích thành tích của một ma trận khả nghịch và một ma trận suy biến đều không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Định lý Cayley nói rằng mọi nhóm hữu hạn $$G$$ đều nhúng được vào nhóm đối xứng $$S_{\lvert G\rvert}$$. Ta gọi một nhóm hữu hạn là *nhóm dang rộng* nếu nó không nhúng được vào $$S_{\lvert G\rvert-1}$$. Hãy mô tả tất cả

a) các nhóm dang rộng đơn;

b) các nhóm dang rộng giao hoán.

Tìm nhóm dang rộng không giao hoán nhỏ nhất.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Chứng minh rằng trong mọi nhóm, số phần tử cấp một trăm chia hết cho bốn mươi. Số đó có thể bằng 80 không? Còn 120?
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Chứng minh rằng một đồng cấu toàn ánh có hạt nhân hữu hạn từ một vành kết hợp có đơn vị này sang một vành khác cảm sinh một đồng cấu toàn ánh giữa các nhóm nhân các phần tử khả nghịch của các vành đó.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/mechmat-mgu/figures/alg2018-bai1-ma-tran-nut.svg' | relative_url }}" alt="Bài 1 — ma trận nút 5 × 5; nhấn một nút làm đổi màu nút đó và các nút kề theo chiều dọc, chiều ngang">
  <figcaption>Hình bổ sung: ma trận nút $5 \times 5$; nút được nhấn (viền đậm) và các nút kề với nó theo chiều dọc, chiều ngang bị đổi màu (bản gốc không có hình).</figcaption>
</figure>

## Lời giải

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Bài toán này được đăng trên Pólya–Brảndli (*sic*): https://arxiv.org/abs/1809.01012. Ở đó cũng có lời giải.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Xem bổ đề 3.6 ở đây: https://arxiv.org/abs/1510.02758.
</details>


*Ghi chú.* Trong bản lời giải chính thức, bài 1, 3, 4, 5, 6 và 7 chỉ có dòng “Решение. Скоро появится.” (“Lời giải. Sắp có.”), nên ở đây không có lời giải cho các bài đó. Ở bài 2, bản gốc viết “Pólya–Brảndli”, có lẽ là một cách gọi đùa.

<p class="mp-credit">Nguồn: «Тринадцатая студенческая олимпиада по алгебре на мехмате МГУ», 11 декабря 2018 года, đề thi và lời giải, trang của Bộ môn Đại số cao cấp: halgebra.math.msu.ru/Olympiad/. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

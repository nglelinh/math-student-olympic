---
layout: page
title: "Olympic Đại số sinh viên lần thứ X trên Mechmat MGU, 11/12/2015"
lang: vi
permalink: /de-thi/mechmat-mgu/algebra-2015/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Đại số 2015</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Bộ môn Đại số cao cấp, Khoa Toán – Cơ, Đại học Quốc gia Moskva &middot; 8 bài
      <br><span lang="ru">Десятая студенческая олимпиада по алгебре на мехмате МГУ, 11 декабря 2015 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi gồm 8 bài. Tệp lời giải chính thức của bộ môn (2 trang) ghi tên người đề xuất cho cả 8 bài, có lời giải đầy đủ cho **Bài 1** (kèm nhận xét) và **Bài 6** (kèm bài tập); các bài **2, 3, 4, 5, 7, 8** trong tệp gốc chỉ ghi «Решение скоро появится.» (*Lời giải sẽ sớm được đăng.*).

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Tìm trong $$S_{n+2}$$ với $$n \geqslant 2$$ một nhóm con đẳng cấu với $$S_n$$ và không có điểm bất động (tức là không có $$i$$ nào sao cho $$g(i) = i$$ với mọi $$g$$ thuộc nhóm con này).
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Tìm tất cả các ma trận có hạng bằng số định thức con khác không.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Chứng minh rằng nếu mọi lũy thừa tự nhiên (tức là $$A, A^2, A^3, \ldots$$) của một ma trận phức $$A$$ đều có cùng vết, thì vết đó là một số nguyên.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Có đúng không nếu một hoán vị vừa là bình phương của một hoán vị nào đó, vừa là lập phương của một hoán vị nào đó, thì nó là lũy thừa bậc sáu của một hoán vị nào đó?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Trên những trường hữu hạn nào có thể chọn trong mặt phẳng afin một tập con cắt mỗi đường thẳng đúng:

a) một điểm?

b) hai điểm?
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** Chứng minh rằng trong một vành kết hợp có đơn vị, mọi phần tử lũy đẳng (tức là phần tử bằng bình phương của chính nó) giao hoán với tất cả các phần tử khả nghịch thì giao hoán với mọi phần tử.
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Ta gọi một vành có đơn vị (không nhất thiết kết hợp và không nhất thiết giao hoán) là *trường nhỏ* (*polyushko*) nếu mọi phần tử khác không của nó đều khả nghịch. Chứng minh rằng số phần tử của một trường nhỏ hữu hạn nhất thiết là lũy thừa của một số nguyên tố, và một trường nhỏ gồm hai mươi lăm phần tử là một trường.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Ta gọi một phần tử của nhóm là *nguyên tố* nếu không thể phân tích nó thành tích của hai phần tử khác đơn vị giao hoán với nhau. Chứng minh rằng nếu trong một nhóm hữu hạn có các phần tử nguyên tố, thì:

a) cấp của nhóm đó là gấp đôi một số lẻ;

b) mọi phần tử đều phân tích được thành tích của một số phần tử nguyên tố.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

*Người đề xuất: G. A. Pogudin.*

**Lời giải.** Ta xây dựng một phép nhúng $$\varphi \colon S_n \to S_{n+2}$$ như sau:

$$
\varphi(\sigma) = \begin{cases} \sigma, & \text{nếu } \sigma \text{ là hoán vị chẵn,} \\ \sigma \circ (n+1\;\;n+2), & \text{trường hợp còn lại.} \end{cases}
$$

Từ các tính chất của dấu hoán vị suy ra rằng $$\varphi$$ là một đồng cấu. Khi đó ảnh $$\varphi(S_n)$$ là một nhóm con đẳng cấu với $$S_n$$. Trên $$n$$ phần tử đầu tiên nó tác động như $$S_n$$, nên không có điểm bất động ở đó. Ngoài ra, vì với $$n \geqslant 2$$ trong $$S_n$$ có ít nhất một hoán vị lẻ, nên nó không giữ nguyên $$n+1$$ và $$n+2$$.

**Nhận xét.** Một câu hỏi thú vị là với những $$n$$ nào thì trong $$S_{n+1}$$ có thể tìm được một nhóm con đẳng cấu với $$S_n$$ và không có điểm bất động.

Trong trường hợp $$n = 5$$ điều này làm được nhờ việc $$S_6$$ có một tự đẳng cấu ngoài (tức là tự đẳng cấu không phải là phép liên hợp). Ký hiệu nó là $$f$$, ký hiệu $$G \subset S_6$$ là nhóm con đẳng cấu với $$S_5$$ tác động trên tập con $$\{1, \ldots, 5\}$$. Nếu $$f(G)$$ có một điểm bất động $$i$$, xét $$\tau = (i\;\;6)$$. Khi đó $$6$$ là điểm bất động của nhóm $$\tau f(G) \tau^{-1}$$, tức là $$G = \tau f(G) \tau^{-1}$$. Suy ra hợp thành của tác động $$f$$ và phép liên hợp bởi $$\tau$$ là một tự đẳng cấu của $$S_5$$. Vì $$S_5$$ không có tự đẳng cấu ngoài, ta thu được rằng dưới tự đẳng cấu này các phép chuyển vị biến thành các phép chuyển vị, tức là $$f$$ cũng biến các phép chuyển vị thành các phép chuyển vị, điều này không đúng đối với tự đẳng cấu ngoài. Như vậy, nhóm $$f(G)$$ là nhóm cần tìm. Đáp số cho các $$n$$ còn lại chúng tôi chưa biết.
</details>

<details markdown="1">
<summary>Bài 2</summary>

*Người đề xuất: E. B. Vinberg.*

**Lời giải.** Lời giải sẽ sớm được đăng. *(Bản gốc: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Bài 3</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Lời giải sẽ sớm được đăng. *(Bản gốc: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Lời giải sẽ sớm được đăng. *(Bản gốc: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Bài 5</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Lời giải sẽ sớm được đăng. *(Bản gốc: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: A. S. Atkarskaya.*

**Lời giải.** Cho $$R$$ là một vành kết hợp có đơn vị, $$e = e^2$$ là phần tử lũy đẳng trong đề bài. Khi đó với mọi $$r \in R$$, phần tử $$1 + er(1-e)$$ khả nghịch. Dễ thấy rằng phần tử $$1 - er(1-e)$$ là phần tử nghịch đảo của nó. Do đó, theo giả thiết, $$e\bigl(1 + er(1-e)\bigr) = \bigl(1 + er(1-e)\bigr)e$$, suy ra $$er(1-e) = 0$$. Lập luận tương tự cho phần tử $$1 + (1-e)re$$, ta nhận được $$(1-e)re = 0$$. Với mọi $$r \in R$$ ta có các đẳng thức

$$
r = \bigl((1-e)+e\bigr)r\bigl((1-e)+e\bigr) = (1-e)re + er(1-e) + ere + (1-e)r(1-e).
$$

Nhờ những điều đã chứng minh, từ đây suy ra $$r = ere + (1-e)r(1-e)$$. Dễ thấy rằng với phần tử dạng này thì $$re = er$$. Do đó, $$e$$ nằm trong tâm của vành $$R$$.

**Bài tập.** Chứng minh rằng trong một vành kết hợp có đơn vị, một phần tử lũy đẳng giao hoán với tất cả các phần tử lũy linh thì nằm trong tâm của vành đó.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Lời giải sẽ sớm được đăng. *(Bản gốc: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: A. A. Klyachko.*

**Lời giải.** Lời giải sẽ sớm được đăng. *(Bản gốc: «Решение скоро появится.»)*
</details>

<p class="mp-credit">Nguồn: «Десятая студенческая олимпиада по алгебре на мехмате МГУ», 11 декабря 2015 года, đề thi và tệp lời giải, trang của Bộ môn Đại số cao cấp: <a href="http://halgebra.math.msu.ru/Olympiad/">http://halgebra.math.msu.ru/Olympiad/</a>. Bản dịch tiếng Việt.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

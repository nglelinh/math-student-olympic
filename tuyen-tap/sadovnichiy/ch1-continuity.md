---
layout: page
title: "Chương I — Tính liên tục (Bài 89–113)"
lang: vi
permalink: /tuyen-tap/sadovnichiy/ch1-continuity/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/sadovnichiy/' | relative_url }}">Sadovnichiy (1978)</a> / <strong>Tính liên tục</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих олимпиад по математике</em> (V. A. Sadovnichiy, A. S. Podkolzin, 1978) &middot; Chương I &middot; Tính liên tục (Непрерывность) &middot; 25 bài (89–113)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Mục **Tính liên tục** (*Непрерывность*) gồm 25 bài toán (đánh số 89–113 trong sách gốc, trang 17–19).

## Đề bài

<div class="textbook-statement" markdown="1">
**Bài 89** *(MTIPP, 1977)*. Nêu ví dụ một hàm liên tục tại mọi số thực $$x$$ trừ $$x = 0, \pm n, \pm 1/n$$ ($$n \in \mathbb{N}$$), tại đó hàm có gián đoạn vô cùng.
</div>

<div class="textbook-statement" markdown="1">
**Bài 90** *(MADI, 1976)*. Có thể khẳng định bình phương của một hàm gián đoạn là một hàm gián đoạn hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 91** *(MIEM, 1977)*. Hàm $$f$$ liên tục đều trên $$(0, +\infty)$$. Có thể khẳng định tồn tại $$\lim_{x \to 0+} f(x)$$ và $$\lim_{x \to +\infty} f(x)$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 92** *(MINKh, 1977)*. Cho $$f$$ liên tục trên $$[0, +\infty)$$ và $$\lim_{x \to +\infty} f(x) = c$$. Chứng minh $$f$$ bị chặn trên $$[0, +\infty)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 93** *(MIIT, 1976)*. Có tồn tại hàm số hữu hạn tại mọi điểm trên $$[0, 1]$$ nhưng không bị chặn trong mọi lân cận của một điểm nào đó thuộc $$[0, 1]$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 94** *(MINKh&amp;GP, 1976)*. Với $$f(x, y) = \dfrac{x^2 y^3}{x^2 y^2 + (x - y)^2}$$, chứng minh hai giới hạn lặp đều bằng $$0$$ nhưng giới hạn kép $$\lim_{(x, y) \to (0, 0)} f(x, y)$$ không tồn tại.
</div>

<div class="textbook-statement" markdown="1">
**Bài 95** *(UDN, 1976)*. Chứng minh rằng hàm $$f(x, y)$$ liên tục theo từng biến riêng lẻ và đơn điệu theo $$y$$ thì liên tục theo cặp biến $$(x, y)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 96** *(MIIT, 1975)*. Chứng minh nếu hàm liên tục trên một đoạn và có hàm ngược (đơn ánh), thì nó đơn điệu trên đoạn đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 97** *(MINKh, 1976)*. Cho hàm $$f$$ liên tục trên đường tròn. Chứng minh tồn tại hai điểm đối tâm $$a, b$$ sao cho $$f(a) = f(b)$$ *(định lý Borsuk–Ulam 1 chiều)*.
</div>

<div class="textbook-statement" markdown="1">
**Bài 98** *(MISI, 1977)*. Chứng minh $$\dfrac{\pi}{2} - \arctan x$$ và $$\dfrac{1}{x}$$ là hai vô cùng bé tương đương khi $$x \to +\infty$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 99** *(MIKhM, 1976)*. Tính $$\displaystyle\lim_{x \to 0} \bigl(1 + x^2 e^x\bigr)^{1/(1 - \cos x)}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 100** *(MINKh&amp;GP, 1976)*. Tính $$\displaystyle\lim_{x \to +\infty} \left(\tan\frac{\pi x}{2x + 1}\right)^{1/x}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 101** *(MAI, 1976)*. Tính $$\displaystyle\lim_{x \to 0+} \frac{\sqrt{1 - e^{-x}} - \sqrt{1 - \cos x}}{\sqrt{\sin x}}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 102** *(MIKhM, 1977)*. Tính $$\displaystyle\lim_{x \to 0} \bigl(1 - x + \sin x\bigr)^{1/x^3}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 103** *(MESI, 1977)*. Xác định $$\lambda, \mu$$ để $$\displaystyle\lim_{x \to \infty} \bigl(\sqrt[3]{1 - x^3} - \lambda x - \mu\bigr) = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 104** *(MAI, 1977)*. Tính $$\displaystyle\lim_{x \to 0} \frac{\sin(e^x - 1) - (e^{\sin x} - 1)}{\sin^3 3x}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 105** *(MIET, 1977)*. Tính $$\displaystyle\lim_{x \to 0} \frac{\tan(\tan x) - \sin(\sin x)}{\tan x - \sin x}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 106**. Giả sử $$f(x + x_k) \rightrightarrows g(x) + A$$ và $$f(x + y_k) \rightrightarrows g(x) + B$$ đều trên $$\mathbb{R}$$. Chứng minh nếu $$f$$ bị chặn thì $$A = B$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 107** *(MIEI, 1975)*. Hàm $$f$$ liên tục đều trên $$[0, +\infty)$$ và $$\lim_{n \to +\infty} f(x + n) = 0$$ với mọi $$x \ge 0$$. Chứng minh $$\lim_{x \to +\infty} f(x) = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 108**. Hàm $$f$$ lồi trên khoảng mở $$(a, b)$$ thì liên tục trên $$(a, b)$$. Điều đó có còn đúng trên đoạn đóng $$[a, b]$$ không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 109** *(MIEM, 1976)*. Cho $$A = C[a, b]$$ và $$I \subset A$$ là một iđêan thực sự. Chứng minh với mọi $$f_1, \ldots, f_n \in I$$, tồn tại $$x_0 \in [a, b]$$ sao cho $$f_1(x_0) = \cdots = f_n(x_0) = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 110** *(MIIT, 1976)*. Cho $$f$$ liên tục trên $$[0, 1]$$ với $$f(0) = f(1) = 0$$. Chứng minh tồn tại hàm lõm liên tục $$g$$ với $$g(0) = g(1) = 0$$ sao cho $$g(x) \ge f(x)$$ trên $$[0, 1]$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 111** *(MGPI, 1975)*. Có tồn tại hàm thực liên tục trên $$[0, 1]$$ nhận mỗi giá trị trong $$[0, 1]$$ tại một tập có lực lượng continuum các điểm không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 112** *(MGPI, 1976)*. Có tồn tại ánh xạ liên tục từ $$[0, 1]$$ lên hình vuông $$[0, 1]^2$$ sao cho nghịch ảnh của mỗi điểm đúng gồm hai điểm không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 113** *(Mechmat MGU, 1976)*. Cho $$E \subset [0, 1]$$ và $$f: E \to \mathbb{R}$$ liên tục trên $$E$$. Chứng minh có thể mở rộng $$f$$ ra toàn bộ $$[0, 1]$$ sao cho hàm mới vẫn liên tục tại mọi điểm của $$E$$.
</div>

## Đáp số nhanh (chọn lọc)

<div class="textbook-solution" markdown="1">
**90**: Không (ví dụ hàm Dirichlet có dịch $$\pm 1$$). &emsp; **91**: $$\lim_{x \to 0+} f(x)$$ luôn tồn tại; $$\lim_{x \to +\infty} f(x)$$ chưa chắc (ví dụ $$\sin x$$). &emsp; **99**: $$e^2$$. &emsp; **100**: $$1$$. &emsp; **101**: $$1$$. &emsp; **102**: $$e^{-1/6}$$. &emsp; **103**: $$\lambda = -1, \mu = 0$$. &emsp; **105**: $$2$$. &emsp; **108**: Không (có thể nhảy lên ở hai đầu mút $$a, b$$).
</div>

</article>

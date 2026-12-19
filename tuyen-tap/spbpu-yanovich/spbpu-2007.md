---
layout: page
title: "Olympic Toán sinh viên SPbPU năm 2007"
lang: vi
permalink: /tuyen-tap/spbpu-yanovich/spbpu-2007/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPbPU 2007</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Mục 1.4 &middot; 6 bài, kèm lời giải
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề Olympic Toán sinh viên SPbPU năm 2007 gồm 6 bài toán đồng điểm (5 điểm/bài) về định lý Fermat dạng yếu, cực trị đối xứng, căn bậc $$p$$ lồng nhau, định thức đa thức, tiêu chuẩn Abel–Dini (đối ngẫu $$\ell^2$$) và bất đẳng thức Hölder cho tích phân.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1** *(5 điểm)*. Chứng minh rằng nếu $$x, y, z, n$$ là các số nguyên dương thỏa mãn $$n \geqslant z$$ thì đẳng thức

$$
x^n + y^n = z^n
$$

không thể xảy ra *(định lý Fermat dạng yếu)*.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2** *(5 điểm)*. Tìm giá trị lớn nhất của biểu thức

$$
x_1 x_2 + x_1 x_3 + \cdots + x_{n-1} x_n
$$

với điều kiện $$x_1 + x_2 + \cdots + x_n = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3** *(5 điểm)*. Cho $$\{c_n\}$$ là một dãy số thực không âm và $$p > 1$$. Chứng minh rằng điều kiện cần và đủ để dãy

$$
z_n = \sqrt[p]{c_1 + \sqrt[p]{c_2 + \cdots + \sqrt[p]{c_n}}}
$$

hội tụ là dãy $$\dfrac{1}{p^n}\ln c_n$$ bị chặn trên (với quy ước khi $$c_n = 0$$ thì điều kiện tự thỏa mãn).
</div>

<div class="textbook-statement" markdown="1">
**Bài 4** *(5 điểm)*. Chứng minh rằng với mọi $$q$$ thỏa mãn $$\lvert q \rvert \leqslant 1$$ và mọi $$n \in \mathbb{N}$$, định thức cấp $$n$$ sau khác $$0$$:

$$
\begin{vmatrix}
n & q & q^2 & \cdots & q^{n-1} \\
q & n & q^2 & \cdots & q^{n-1} \\
q & q^2 & n & \cdots & q^{n-1} \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
q & q^2 & q^3 & \cdots & n
\end{vmatrix} \neq 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5** *(5 điểm)*. Cho dãy số thực $$\{a_n\}_{n=1}^{\infty}$$. Giả sử với mọi dãy số thực $$\{x_n\}_{n=1}^{\infty}$$ thỏa mãn $$\displaystyle\sum_{n=1}^{\infty} x_n^2 < +\infty$$ thì chuỗi $$\displaystyle\sum_{n=1}^{\infty} a_n x_n$$ hội tụ. Chứng minh rằng

$$
\sum_{n=1}^{\infty} a_n^2 < +\infty.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 6** *(5 điểm)*. Cho $$p > 1$$ và hàm $$f(x) \geqslant 0$$ sao cho $$f^p(x)$$ khả tích (có thể theo nghĩa suy rộng) trên mọi đoạn hữu hạn $$[0, A]$$. Đặt $$F(x) = \displaystyle\int_{0}^{x} f(t)\, dt$$. Chứng minh rằng

$$
F^p(x) = o(x^{p-1}) \qquad \text{khi } x \to 0^+.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

Dễ thấy từ $$x^n + y^n = z^n$$ ta có $$x < z$$, $$y < z$$ và nếu có nghiệm thì có thể giả sử không mất tính tổng quát $$x \leqslant y$$. Chứng minh bằng phản chứng: giả sử tồn tại các số nguyên dương $$x, y, z, n$$ với $$n \geqslant z$$ và $$x^n + y^n = z^n$$. Khi đó $$z - y \geqslant 1$$, nên

$$
z^n - y^n = (z - y)(z^{n-1} + y z^{n-2} + \cdots + y^{n-1}) > n y^{n-1} \geqslant z y^{n-1} > y^n \geqslant x^n,
$$

mâu thuẫn với $$x^n + y^n = z^n$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

Biến đổi biểu thức đã cho thành

$$
\sum_{1 \leqslant i < j \leqslant n} x_i x_j = \frac{1}{2}\left[(x_1 + \cdots + x_n)^2 - \sum_{i=1}^{n} x_i^2\right] = \frac{1}{2}\left[1 - \sum_{i=1}^{n} x_i^2\right].
$$

Do đó biểu thức đạt giá trị lớn nhất khi và chỉ khi tổng bình phương $$\sum_{i=1}^{n} x_i^2$$ nhỏ nhất.

*Cách 1 (hình học).* Ta tìm bán kính nhỏ nhất $$r_{\min}$$ của mặt cầu $$n$$ chiều $$S_r = \{x_1^2 + \cdots + x_n^2 = r^2\}$$ còn giao với siêu phẳng $$x_1 + \cdots + x_n = 1$$. Điều này xảy ra khi mặt cầu tiếp xúc siêu phẳng tại $$x_1 = x_2 = \cdots = x_n = \dfrac{1}{n}$$, cho $$r_{\min}^2 = \dfrac{1}{n}$$.

*Cách 2 (bất đẳng thức Jensen).* Với hàm lồi $$f(x) = x^2$$:

$$
\left(\frac{x_1 + \cdots + x_n}{n}\right)^2 \leqslant \frac{x_1^2 + \cdots + x_n^2}{n} \implies \sum_{i=1}^{n} x_i^2 \geqslant \frac{1}{n},
$$

dấu bằng xảy ra khi $$x_1 = \cdots = x_n = \dfrac{1}{n}$$. (Cũng có thể dùng nhân tử Lagrange.)

Vậy giá trị lớn nhất cần tìm là

$$
\max\left(\sum_{1 \leqslant i < j \leqslant n} x_i x_j\right) = \frac{1}{2}\left(1 - \frac{1}{n}\right) = \frac{n - 1}{2n}.
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

Rõ ràng dãy $$z_n$$ không giảm.

**Điều kiện cần.** Nếu $$z_n \to C < +\infty$$ thì với mọi $$n$$ ta có

$$
c_n^{1/p^n} = \underbrace{\sqrt[p]{\sqrt[p]{\cdots\sqrt[p]{c_n}}}}_{n\text{ dấu căn}} \leqslant z_n \leqslant C.
$$

Lấy logarit tự nhiên hai vế (với $$c_n > 0$$) thu được $$\dfrac{1}{p^n}\ln c_n \leqslant \ln C$$, tức là dãy $$\dfrac{1}{p^n}\ln c_n$$ bị chặn trên.

**Điều kiện đủ.** Ngược lại, nếu tồn tại hằng số $$C > 0$$ sao cho $$\dfrac{1}{p^n}\ln c_n \leqslant \ln C$$ với mọi $$n$$ thì $$c_n \leqslant C^{p^n}$$. Do đó

$$
z_n \leqslant \sqrt[p]{C^p + \sqrt[p]{C^{p^2} + \cdots + \sqrt[p]{C^{p^n}}}} = C\,\sqrt[p]{1 + \sqrt[p]{1 + \cdots + \sqrt[p]{1}}} = C y_n,
$$

trong đó $$y_n = \underbrace{\sqrt[p]{1 + \sqrt[p]{1 + \cdots + \sqrt[p]{1}}}}_{n\text{ dấu căn}}$$. Vì $$y_n$$ là dãy tăng và $$y_1 = 1$$, ta có

$$
y_n < y_{n+1} = \sqrt[p]{1 + y_n} \leqslant \sqrt[p]{2 y_n},
$$

nên $$y_n^{p-1} < 2$$, tức là $$y_n < 2^{1/(p-1)}$$ với mọi $$n$$. Suy ra $$z_n \leqslant C y_n < C \cdot 2^{1/(p-1)}$$. Là dãy không giảm và bị chặn trên, $$z_n$$ hội tụ.
</details>

<details markdown="1">
<summary>Bài 4</summary>

*Cách 1 (tính trực tiếp đa thức).* Định thức đã cho là một đa thức bậc $$n$$ theo biến $$n$$ (coi phần tử trên đường chéo là biến $$t$$) với hệ số cao nhất bằng $$1$$. Khi $$t = q^k$$ ($$k = 1, 2, \ldots, n - 1$$), hàng $$k$$ và hàng $$k + 1$$ trùng nhau nên $$q, q^2, \ldots, q^{n-1}$$ là các nghiệm. Nghiệm cuối cùng là $$t = -(q + q^2 + \cdots + q^{n-1})$$: thay vào ma trận rồi cộng tất cả các cột còn lại vào cột đầu tiên ta được một cột toàn $$0$$. Do đó

$$
D_n = (n - q)(n - q^2)\cdots(n - q^{n-1})\big(n + q + q^2 + \cdots + q^{n-1}\big).
$$

Vì $$\lvert q \rvert \leqslant 1$$, mọi thừa số ở vế phải đều khác $$0$$ (nếu $$n = 1$$ thì $$D_1 = 1 \neq 0$$; nếu $$n \geqslant 2$$ thì $$\lvert q^k \rvert \leqslant 1 < n$$ và $$\lvert q + q^2 + \cdots + q^{n-1}\rvert \leqslant n - 1 < n$$), suy ra $$D_n \neq 0$$.

*Cách 2 (tiêu chuẩn Hadamard / trội chéo chặt).* Tổng trị tuyệt đối các phần tử ngoài đường chéo trên mỗi hàng thỏa mãn

$$
\lvert q \rvert + \lvert q \rvert^2 + \cdots + \lvert q \rvert^{n-1} \leqslant n - 1 < n.
$$

Vì mọi phần tử trên đường chéo chính đều bằng $$n$$, ma trận là trội chéo chặt nên khả nghịch, tức định thức khác $$0$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

Chứng minh bằng phản chứng. Giả sử $$\displaystyle\sum_{n=1}^{\infty} a_n^2 = +\infty$$. Ta xây dựng dãy $$\{x_n\}$$ thỏa mãn $$\displaystyle\sum_{n=1}^{\infty} x_n^2 < +\infty$$ nhưng $$\displaystyle\sum_{n=1}^{\infty} a_n x_n$$ phân kỳ.

Đặt $$A_n = a_1^2 + a_2^2 + \cdots + a_n^2$$ (không mất tính tổng quát, bỏ qua các số hạng đầu bằng $$0$$ để $$A_n > 0$$) và chọn

$$
x_n = \frac{a_n}{A_n}.
$$

Theo định lý Abel–Dini (cho chuỗi phân kỳ $$\sum a_n^2$$ với tổng riêng $$A_n \to +\infty$$):

- Chuỗi $$\displaystyle\sum_{n=1}^{\infty} x_n^2 = \sum_{n=1}^{\infty} \frac{a_n^2}{A_n^2}$$ hội tụ (vì $$\frac{a_n^2}{A_n^2} \leqslant \frac{a_n^2}{A_{n-1}A_n} = \frac{1}{A_{n-1}} - \frac{1}{A_n}$$).
- Chuỗi $$\displaystyle\sum_{n=1}^{\infty} a_n x_n = \sum_{n=1}^{\infty} \frac{a_n^2}{A_n}$$ phân kỳ (vì với mọi $$m > k$$, $$\sum_{n=k+1}^{m} \frac{a_n^2}{A_n} \geqslant \frac{A_m - A_k}{A_m} = 1 - \frac{A_k}{A_m} \to 1$$ khi $$m \to \infty$$).

Mâu thuẫn thu được chứng tỏ $$\displaystyle\sum_{n=1}^{\infty} a_n^2 < +\infty$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

Từ tính khả tích của $$f^p(x)$$ (với $$f \geqslant 0$$) suy ra tính khả tích của $$f(x)$$ trên $$[0, A]$$: với tích phân riêng thì tập điểm gián đoạn của $$f$$ và $$f^p$$ trùng nhau; với tích phân suy rộng, chia $$[0, A]$$ thành $$E_1 = \{x : f(x) \leqslant 1\}$$ (tại đó $$f$$ bị chặn) và $$E_2 = \{x : f(x) > 1\}$$ (tại đó $$f(x) < f^p(x)$$).

Áp dụng bất đẳng thức Hölder cho tích phân xác định $$F(x) = \displaystyle\int_{0}^{x} f(t) \cdot 1\, dt$$:

$$
F(x) = \int_{0}^{x} f(t)\, dt \leqslant \left(\int_{0}^{x} f^p(t)\, dt\right)^{1/p}\left(\int_{0}^{x} 1\, dt\right)^{(p-1)/p}.
$$

Nâng hai vế lên lũy thừa $$p$$, ta được

$$
0 \leqslant F^p(x) \leqslant x^{p-1}\int_{0}^{x} f^p(t)\, dt.
$$

Vì $$f^p$$ khả tích trên $$[0, A]$$ nên $$\displaystyle\lim_{x \to 0^+} \int_{0}^{x} f^p(t)\, dt = 0$$. Do đó $$F^p(x) = o(x^{p-1})$$ khi $$x \to 0^+$$.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-2006/' | relative_url }}">&larr; SPbPU 2006</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-2008/' | relative_url }}">SPbPU 2008 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Nguồn: Э. А. Янович, <em>Задачи студенческих математических олимпиад</em>, СПбГПУ, 2009, Mục 1.4 (tr. 24–28). Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

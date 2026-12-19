---
layout: page
title: "Olympic Toán sinh viên SPbPU năm 2006"
lang: vi
permalink: /tuyen-tap/spbpu-yanovich/spbpu-2006/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPbPU 2006</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Mục 1.3 &middot; 10 bài, kèm lời giải
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề Olympic Toán sinh viên SPbPU năm 2006 gồm 10 bài toán (từ 4 đến 15 điểm) bao phủ bất đẳng thức giải tích, chuỗi nghiệm lượng giác, tích phân phụ thuộc tham số, phương trình vi phân cấp một, định thức hạng thấp, hằng số Euler–Mascheroni, bổ đề Cantor–Lebesgue và bất đẳng thức trung bình nhân.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1** *(4 điểm)*. Chứng minh bất đẳng thức

$$
\frac{x}{1 + \dfrac{2}{\pi}x} < \arctan x, \qquad x > 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2** *(4 điểm)*. Khảo sát sự hội tụ của chuỗi $$\displaystyle\sum_{n=1}^{\infty} \frac{1}{\lambda_n^2}$$, trong đó $$\lambda_1 < \lambda_2 < \cdots$$ là các nghiệm dương của phương trình $$\tan x = x$$ xếp theo thứ tự tăng dần.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3** *(5 điểm)*. Cho $$x_n = \underbrace{\sqrt{a + \sqrt{a + \cdots + \sqrt{a}}}}_{n\text{ dấu căn}}$$ với $$a > 0$$. Chứng minh rằng $$\displaystyle\lim_{n \to \infty} x_n$$ tồn tại và tìm giới hạn đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4** *(5 điểm)*. Tính tích phân

$$
\int_{0}^{+\infty} e^{-\gamma x^2}\cos(\delta x)\, dx \qquad (\gamma > 0,\; \delta \in \mathbb{R}).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5** *(6 điểm)*. Tìm tích phân tổng quát của phương trình vi phân

$$
y' + \tan y = \frac{x}{\cos y}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 6** *(6 điểm)*. Tính định thức cấp $$n$$ ($$x_i, y_i \in \mathbb{R}$$):

$$
I_n = \begin{vmatrix}
1 + x_1 y_1 & 1 + x_1 y_2 & \cdots & 1 + x_1 y_n \\
1 + x_2 y_1 & 1 + x_2 y_2 & \cdots & 1 + x_2 y_n \\
\vdots & \vdots & \ddots & \vdots \\
1 + x_n y_1 & 1 + x_n y_2 & \cdots & 1 + x_n y_n
\end{vmatrix}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 7** *(7 điểm)*. Chứng minh rằng tồn tại hằng số $$C$$ sao cho

$$
\sum_{k=1}^{n} \frac{1}{k} = \ln n + C + o(1), \qquad n \to \infty.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 8** *(10 điểm)*. Cho hàm số $$f(x)$$ xác định trong một lân cận của điểm $$x_0$$ và tồn tại đạo hàm cấp hai $$f''(x_0)$$. Tìm giới hạn

$$
\lim_{h \to 0} \frac{f(x_0 + h) - 2f(x_0) + f(x_0 - h)}{h^2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 9** *(15 điểm)*. Chứng minh rằng nếu $$\displaystyle\lim_{n \to \infty} (a_n \cos nx + b_n \sin nx) = 0$$ với mọi $$x \in [a, b]$$ ($$a < b$$), thì $$\displaystyle\lim_{n \to \infty} a_n = \lim_{n \to \infty} b_n = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10** *(15 điểm)*. Cho $$a_k \geqslant 0$$, $$b_k \geqslant 0$$ với $$k = 1, 2, \ldots, n$$. Chứng minh rằng

$$
\sqrt[n]{(a_1 + b_1)\cdots(a_n + b_n)} \geqslant \sqrt[n]{a_1 \cdots a_n} + \sqrt[n]{b_1 \cdots b_n}.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

Xét hàm số $$f(x) = \arctan x - \dfrac{x}{1 + \frac{2}{\pi}x}$$ trên $$[0, +\infty)$$. Ta có

$$
f'(x) = \frac{1}{1 + x^2} - \frac{1}{\left(1 + \frac{2}{\pi}x\right)^2}.
$$

Phương trình $$f'(x) = 0$$ với $$x > 0$$ có nghiệm duy nhất $$x_0 = \dfrac{4}{\pi - 4/\pi} = \dfrac{4\pi}{\pi^2 - 4} > 0$$. Dễ kiểm tra $$f'(x) > 0$$ trên $$(0, x_0)$$ và $$f'(x) < 0$$ trên $$(x_0, +\infty)$$, nên $$x_0$$ là điểm cực đại địa phương duy nhất. Mặt khác $$f(0) = 0$$ và $$\displaystyle\lim_{x \to +\infty} f(x) = \frac{\pi}{2} - \frac{\pi}{2} = 0$$, do đó $$f(x) > 0$$ với mọi $$x > 0$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

Từ đồ thị hai hàm số $$y = x$$ và $$y = \tan x$$ trên $$(0, +\infty)$$, mỗi khoảng $$\left(\pi n - \dfrac{\pi}{2},\; \pi n + \dfrac{\pi}{2}\right)$$ ($$n = 1, 2, \ldots$$) chứa đúng một nghiệm dương $$\lambda_n$$, đặc biệt

$$
\lambda_n > \pi n - \frac{\pi}{2}, \qquad n = 1, 2, \ldots
$$

Suy ra

$$
\frac{1}{\lambda_n^2} < \frac{1}{\left(\pi n - \frac{\pi}{2}\right)^2},
$$

và theo tiêu chuẩn so sánh, chuỗi $$\displaystyle\sum_{n=1}^{\infty} \frac{1}{\lambda_n^2}$$ hội tụ.
</details>

<details markdown="1">
<summary>Bài 3</summary>

Hiển nhiên dãy $$x_n$$ tăng (vì $$x_1 = \sqrt{a} < \sqrt{a + \sqrt{a}} = x_2$$ và hàm $$t \mapsto \sqrt{a + t}$$ đồng biến). Ta chứng minh bằng quy nạp rằng $$x_n < \sqrt{a} + 1$$ với mọi $$n$$: với $$n = 1$$ hiển nhiên đúng; nếu $$x_n < \sqrt{a} + 1$$ thì

$$
x_{n+1} = \sqrt{a + x_n} < \sqrt{a + \sqrt{a} + 1} < \sqrt{a + 2\sqrt{a} + 1} = \sqrt{a} + 1.
$$

Vì dãy tăng và bị chặn trên nên tồn tại giới hạn $$L = \lim_{n \to \infty} x_n > 0$$. Chuyển qua giới hạn trong hệ thức $$x_{n+1} = \sqrt{a + x_n}$$ ta được $$L^2 - L - a = 0$$, suy ra

$$
\lim_{n \to \infty} x_n = \frac{1}{2} + \sqrt{a + \frac{1}{4}}.
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

Đặt $$I(\delta) = \displaystyle\int_{0}^{+\infty} e^{-\gamma x^2}\cos(\delta x)\, dx$$. Các điều kiện để lấy đạo hàm theo tham số $$\delta$$ dưới dấu tích phân suy rộng đều thỏa mãn (vì $$\lvert x e^{-\gamma x^2}\sin(\delta x)\rvert \leqslant x e^{-\gamma x^2}$$ khả tích trên $$[0, +\infty)$$). Do đó

$$
I'(\delta) = -\int_{0}^{+\infty} e^{-\gamma x^2} x\sin(\delta x)\, dx.
$$

Tích phân từng phần (với $$u = \sin(\delta x)$$, $$dv = -x e^{-\gamma x^2}\,dx = d\!\left(\dfrac{1}{2\gamma}e^{-\gamma x^2}\right)$$), ta thu được

$$
I'(\delta) = -\frac{\delta}{2\gamma}\int_{0}^{+\infty} e^{-\gamma x^2}\cos(\delta x)\, dx = -\frac{\delta}{2\gamma} I(\delta).
$$

Giải phương trình vi phân này với điều kiện đầu $$I(0) = \displaystyle\int_{0}^{+\infty} e^{-\gamma x^2}\, dx = \frac{1}{2}\sqrt{\frac{\pi}{\gamma}}$$ (tích phân Euler–Poisson), ta nhận được

$$
I(\delta) = \frac{1}{2}\sqrt{\frac{\pi}{\gamma}}\, e^{-\delta^2/(4\gamma)}.
$$
</details>

<details markdown="1">
<summary>Bài 5</summary>

Nhân hai vế với $$\cos y$$, phương trình trở thành

$$
\cos y \cdot y' + \sin y = x.
$$

Đặt $$z(x) = \sin y$$, khi đó $$z' = \cos y \cdot y'$$ nên ta thu được phương trình vi phân tuyến tính cấp một đối với $$z$$:

$$
z' + z = x.
$$

Nghiệm tổng quát của phương trình này là $$z(x) = C e^{-x} + x - 1$$. Vậy tích phân tổng quát của phương trình ban đầu là

$$
\sin y = C e^{-x} + x - 1.
$$
</details>

<details markdown="1">
<summary>Bài 6</summary>

Áp dụng tính chất định thức khi cộng cùng một hằng số vào mọi phần tử (định lý về định thức dịch chuyển):

$$
I_n = \begin{vmatrix}
x_1 y_1 & x_1 y_2 & \cdots & x_1 y_n \\
x_2 y_1 & x_2 y_2 & \cdots & x_2 y_n \\
\vdots & \vdots & \ddots & \vdots \\
x_n y_1 & x_n y_2 & \cdots & x_n y_n
\end{vmatrix} + 1 \cdot \sum_{i,j=1}^{n} A_{ij} = K_n + \sum_{i,j=1}^{n} A_{ij},
$$

trong đó $$A_{ij}$$ là phần phụ đại số của phần tử ở hàng $$i$$, cột $$j$$ trong định thức $$K_n$$.

- Với $$n > 1$$, mọi hai hàng của $$K_n$$ đều tỉ lệ với nhau nên $$K_n = 0$$.
- Với $$n > 2$$, mỗi định thức con cấp $$n - 1$$ của $$K_n$$ cũng có ít nhất hai hàng tỉ lệ nhau, nên $$A_{ij} = 0$$ với mọi $$i, j$$, suy ra $$I_n = 0$$.
- Tính trực tiếp cho $$n = 1, 2$$: $$I_1 = 1 + x_1 y_1$$ và $$I_2 = (x_1 - x_2)(y_1 - y_2)$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

Bài toán tương đương với chứng minh dãy $$x_n = \displaystyle\sum_{k=1}^{n} \frac{1}{k} - \ln n$$ có giới hạn hữu hạn. Vì $$\ln(n + 1) - \ln n = \ln\!\left(1 + \dfrac{1}{n}\right) \to 0$$, ta có thể xét dãy

$$
y_n = \sum_{k=1}^{n} \frac{1}{k} - \ln(n + 1) = \sum_{k=1}^{n} \left(\frac{1}{k} - \ln\frac{k + 1}{k}\right).
$$

Từ bất đẳng thức cơ bản $$\dfrac{1}{k + 1} < \ln\!\left(1 + \dfrac{1}{k}\right) < \dfrac{1}{k}$$, suy ra

$$
0 < \frac{1}{k} - \ln\!\left(1 + \frac{1}{k}\right) < \frac{1}{k} - \frac{1}{k + 1} = \frac{1}{k(k + 1)} < \frac{1}{k^2}.
$$

Do đó dãy $$y_n$$ tăng và bị chặn trên bởi tổng chuỗi hội tụ $$\displaystyle\sum_{k=1}^{\infty} \frac{1}{k^2}$$, nên tồn tại giới hạn hữu hạn $$C = \lim_{n \to \infty} y_n = \lim_{n \to \infty} x_n$$ (hằng số Euler–Mascheroni).
</details>

<details markdown="1">
<summary>Bài 8</summary>

Vì tồn tại $$f''(x_0)$$ nên $$f$$ và $$f'$$ xác định trong một lân cận của $$x_0$$. Theo công thức Taylor với phần dư dạng Peano tại $$x_0$$:

$$
f(x_0 + h) = f(x_0) + f'(x_0)h + \frac{f''(x_0)}{2}h^2 + o(h^2), \qquad h \to 0,
$$

$$
f(x_0 - h) = f(x_0) - f'(x_0)h + \frac{f''(x_0)}{2}h^2 + o(h^2), \qquad h \to 0.
$$

Cộng hai khai triển trên rồi trừ $$2f(x_0)$$:

$$
f(x_0 + h) - 2f(x_0) + f(x_0 - h) = f''(x_0)h^2 + o(h^2).
$$

Chia cả hai vế cho $$h^2$$ và cho $$h \to 0$$, ta được giới hạn cần tìm bằng $$f''(x_0)$$.
</details>

<details markdown="1">
<summary>Bài 9</summary>

Đặt $$r_n = \sqrt{a_n^2 + b_n^2}$$. Với mỗi $$n$$, tồn tại góc $$\varphi_n$$ sao cho

$$
a_n \cos nx + b_n \sin nx = r_n \cos(nx + \varphi_n).
$$

Giả sử phản chứng rằng $$r_n$$ không tiến về $$0$$. Khi đó tồn tại dãy con chỉ số $$n_1 < n_2 < n_3 < \cdots$$ và $$\varepsilon > 0$$ sao cho $$r_{n_k} > \varepsilon$$ với mọi $$k$$. Theo giả thiết, $$r_n \cos(nx + \varphi_n) \to 0$$ với mọi $$x \in [a, b]$$, nên

$$
f_k(x) = \cos(n_k x + \varphi_{n_k}) \to 0 \qquad (k \to \infty),\quad \forall x \in [a, b].
$$

Dãy hàm $$\big(f_k(x)\big)^2$$ bị chặn đều trên $$[a, b]$$ (vì $$\lvert f_k(x) \rvert \leqslant 1$$) và hội tụ điểm về hàm hằng $$0$$ khả tích Riemann trên $$[a, b]$$. Theo định lý hội tụ bị chặn Arzelà, ta được phép chuyển giới hạn qua dấu tích phân:

$$
\lim_{k \to \infty} \int_{a}^{b} \cos^2(n_k x + \varphi_{n_k})\, dx = 0.
$$

Mặt khác, tính trực tiếp:

$$
\lim_{k \to \infty} \int_{a}^{b} \cos^2(n_k x + \varphi_{n_k})\, dx = \frac{1}{2}\lim_{k \to \infty}\int_{a}^{b} \big(1 + \cos(2n_k x + 2\varphi_{n_k})\big)\, dx = \frac{b - a}{2} + \frac{1}{2}\lim_{k \to \infty}\left[\frac{\sin(2n_k x + 2\varphi_{n_k})}{2n_k}\right]_{a}^{b} = \frac{b - a}{2} > 0.
$$

Mâu thuẫn thu được chứng tỏ $$r_n \to 0$$, tức là $$\lim_{n \to \infty} a_n = \lim_{n \to \infty} b_n = 0$$.
</details>

<details markdown="1">
<summary>Bài 10</summary>

Nếu tồn tại chỉ số $$i$$ sao cho $$a_i + b_i = 0$$ thì $$a_i = b_i = 0$$ và cả hai vế đều bằng $$0$$, bất đẳng thức hiển nhiên đúng. Giả sử $$a_i + b_i > 0$$ với mọi $$i = 1, \ldots, n$$. Chia hai vế cho vế trái, bất đẳng thức cần chứng minh tương đương với

$$
\sqrt[n]{\frac{a_1}{a_1 + b_1}\cdots\frac{a_n}{a_n + b_n}} + \sqrt[n]{\frac{b_1}{a_1 + b_1}\cdots\frac{b_n}{a_n + b_n}} \leqslant 1.
$$

Áp dụng bất đẳng thức AM–GM cho từng căn bậc $$n$$ ở vế trái:

$$
\sqrt[n]{\frac{a_1}{a_1 + b_1}\cdots\frac{a_n}{a_n + b_n}} + \sqrt[n]{\frac{b_1}{a_1 + b_1}\cdots\frac{b_n}{a_n + b_n}} \leqslant \frac{1}{n}\sum_{k=1}^{n} \frac{a_k}{a_k + b_k} + \frac{1}{n}\sum_{k=1}^{n} \frac{b_k}{a_k + b_k} = \frac{1}{n}\sum_{k=1}^{n} 1 = 1.
$$

Điều phải chứng minh suy ra ngay.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-2005/' | relative_url }}">&larr; SPbPU 2005</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-2007/' | relative_url }}">SPbPU 2007 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Nguồn: Э. А. Янович, <em>Задачи студенческих математических олимпиад</em>, СПбГПУ, 2009, Mục 1.3 (tr. 18–23). Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

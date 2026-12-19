---
layout: page
title: "Olympic Toán sinh viên SPbPU năm 2004"
lang: vi
permalink: /tuyen-tap/spbpu-yanovich/spbpu-2004/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPbPU 2004</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Mục 1.1 &middot; 10 bài, kèm lời giải
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề Olympic Toán sinh viên Đại học Bách khoa Saint Petersburg (SPbPU) năm 2004 gồm 10 bài toán từ 2 đến 15 điểm, bao phủ giới hạn, bất đẳng thức, tích phân xác định và suy rộng, chuỗi số, liên phân số và giải tích ma trận.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1** *(2 điểm)*. Tìm $$x$$, biết rằng

$$
\lim_{n \to \infty} \frac{n^{2004}}{n^x - (n - 1)^x} = \frac{1}{2005}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2** *(3 điểm)*. Chứng minh bất đẳng thức

$$
x^2 > (1 + x)\ln^2(1 + x), \qquad x > -1,\; x \neq 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3** *(5 điểm)*. Cho $$f \in C(-\infty, +\infty)$$ thỏa mãn $$f(f(x)) = x$$ với mọi $$x \in \mathbb{R}$$. Chứng minh rằng tồn tại điểm $$x_0$$ sao cho $$f(x_0) = x_0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4** *(5 điểm)*. Tính tích phân

$$
\int_{0}^{\pi/2} \ln(\sin x) \, dx.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 5** *(5 điểm)*. Chứng minh rằng

$$
2\arctan x + \arcsin \frac{2x}{1 + x^2} = \pi, \qquad x \geqslant 1.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 6** *(6 điểm)*. Biết rằng $$\displaystyle\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}$$. Tính tổng chuỗi

$$
\sum_{n=1}^{\infty} \frac{1}{(2n - 1)^2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 7** *(7 điểm)*. Cho dãy số thỏa mãn $$x_n > 0$$, $$x_{n+1} > x_n$$ và $$x_n < C$$ với mọi $$n \in \mathbb{N}$$ (với $$C$$ là một hằng số). Chứng minh rằng chuỗi

$$
\sum_{n=1}^{\infty} \left(1 - \frac{x_n}{x_{n+1}}\right)
$$

hội tụ.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8** *(10 điểm)*. Cho $$x_1 = 2$$, $$x_2 = 2 + \dfrac{1}{2}$$, $$x_3 = 2 + \dfrac{1}{2 + \dfrac{1}{2}}$$, $$\ldots$$ Chứng minh rằng dãy $$x_n$$ hội tụ và tìm giới hạn của nó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9** *(15 điểm)*. Cho ma trận vuông $$A(t)$$ khả vi và không suy biến tại điểm $$t$$. Đặt $$\Delta(t) = \det A(t)$$. Chứng minh rằng

$$
\frac{d(\ln \Delta(t))}{dt} = \operatorname{tr}\!\left[A^{-1}(t)\,\frac{dA(t)}{dt}\right].
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 10** *(15 điểm)*. Cho $$f \in C[0, +\infty)$$ và giả sử tồn tại giới hạn hữu hạn $$\displaystyle\lim_{x \to +\infty} f(x) = f(+\infty)$$. Chứng minh công thức Frullani:

$$
\int_{0}^{+\infty} \frac{f(ax) - f(bx)}{x}\, dx = \big(f(0) - f(+\infty)\big)\ln\frac{b}{a}, \qquad (a, b > 0).
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

Ta viết lại giới hạn đã cho:

$$
\lim_{n \to \infty} \frac{n^{2004}}{n^x - (n - 1)^x} = \lim_{n \to \infty} \frac{n^{2004}}{n^x\big(1 - (1 - 1/n)^x\big)} = \lim_{n \to \infty} n^{2005 - x} \left[\frac{1/n}{1 - (1 - 1/n)^x}\right].
$$

Biểu thức trong ngoặc vuông là một giới hạn cơ bản và tiến về $$\dfrac{1}{x}$$ khi $$n \to \infty$$. Do đó

$$
\lim_{n \to \infty} \frac{n^{2004}}{n^x - (n - 1)^x} = \frac{1}{x}\lim_{n \to \infty} n^{2005 - x}.
$$

Để giới hạn này bằng $$\dfrac{1}{2005}$$, ta suy ra ngay $$x = 2005$$.
</details>

<details markdown="1">
<summary>Bài 2</summary>

Xét hàm số

$$
y(x) = \frac{x^2}{1 + x} - \ln^2(1 + x).
$$

Bất đẳng thức cần chứng minh tương đương với $$y(x) > 0$$ với mọi $$x > -1$$, $$x \neq 0$$. Tính đạo hàm $$y'(x)$$:

$$
y'(x) = \frac{x^2 + 2x - 2(1 + x)\ln(1 + x)}{(1 + x)^2} = \frac{z(x)}{(1 + x)^2}.
$$

Ta xét dấu của $$z(x)$$. Nhận thấy $$z(0) = 0$$ và

$$
z'(x) = 2\big(x - \ln(1 + x)\big) \geqslant 0,
$$

trong đó $$z'(x) > 0$$ với mọi $$x \neq 0$$. Suy ra $$z(x) > 0$$ khi $$x > 0$$ và $$z(x) < 0$$ khi $$-1 < x < 0$$. Từ biểu thức của $$y'(x)$$ ta có $$y'(x) > 0$$ khi $$x > 0$$ và $$y'(x) < 0$$ khi $$-1 < x < 0$$. Vậy $$x = 0$$ là điểm cực tiểu chặt của $$y(x)$$. Vì $$y(0) = 0$$, ta thu được bất đẳng thức cần chứng minh.
</details>

<details markdown="1">
<summary>Bài 3</summary>

Chứng minh bằng phản chứng. Nếu $$f(x) \neq x$$ với mọi $$x \in \mathbb{R}$$ thì do tính liên tục của hàm $$g(x) = f(x) - x$$, ta có hoặc $$f(x) > x$$ với mọi $$x$$, hoặc $$f(x) < x$$ với mọi $$x$$.

- Trong trường hợp thứ nhất: $$f(f(x)) > f(x) > x$$.
- Trong trường hợp thứ hai: $$f(f(x)) < f(x) < x$$.

Cả hai trường hợp đều mâu thuẫn với đẳng thức $$f(f(x)) = x$$. Vậy tồn tại $$x_0$$ sao cho $$f(x_0) = x_0$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

Ta có

$$
\int_{0}^{\pi/2} \ln(\sin x)\, dx = \int_{0}^{\pi/2} \ln\!\big(2\sin(x/2)\cos(x/2)\big)\, dx = \frac{\pi\ln 2}{2} + \int_{0}^{\pi/2} \ln(\sin(x/2))\, dx + \int_{0}^{\pi/2} \ln(\cos(x/2))\, dx.
$$

Đổi biến $$t = x/2$$ trong hai tích phân sau, ta được

$$
\int_{0}^{\pi/2} \ln(\sin x)\, dx = \frac{\pi\ln 2}{2} + 2\int_{0}^{\pi/4} \ln(\sin t)\, dt + 2\int_{0}^{\pi/4} \ln(\cos t)\, dt.
$$

Cuối cùng, đổi biến $$x = \pi/2 - t$$ trong tích phân cuối cùng, ta thu được

$$
\int_{0}^{\pi/2} \ln(\sin x)\, dx = \frac{\pi\ln 2}{2} + 2\int_{0}^{\pi/4} \ln(\sin t)\, dt + 2\int_{\pi/4}^{\pi/2} \ln(\sin x)\, dx = \frac{\pi\ln 2}{2} + 2\int_{0}^{\pi/2} \ln(\sin x)\, dx.
$$

Từ đó suy ra

$$
\int_{0}^{\pi/2} \ln(\sin x)\, dx = -\frac{\pi\ln 2}{2}.
$$
</details>

<details markdown="1">
<summary>Bài 5</summary>

Xét hàm số

$$
y(x) = 2\arctan x + \arcsin \frac{2x}{1 + x^2}.
$$

Với $$x \neq 1$$, tính đạo hàm:

$$
y'(x) = \frac{2}{1 + x^2}\left(1 + \frac{1 - x^2}{\lvert 1 - x^2 \rvert}\right).
$$

Khi $$x > 1$$ thì $$1 - x^2 < 0$$ nên $$\dfrac{1 - x^2}{\lvert 1 - x^2 \rvert} = -1$$, do đó $$y'(x) = 0$$ với mọi $$x > 1$$. Vì $$y(x)$$ liên tục tại mọi $$x$$ (đặc biệt tại $$x = 1$$), hàm $$y(x)$$ là hằng số trên $$[1, +\infty)$$, suy ra $$y(x) = y(1) = 2\cdot\dfrac{\pi}{4} + \dfrac{\pi}{2} = \pi$$ với mọi $$x \geqslant 1$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

Tách tổng theo chỉ số lẻ và chỉ số chẵn:

$$
\sum_{n=1}^{\infty} \frac{1}{n^2} = \sum_{n=1}^{\infty} \frac{1}{(2n - 1)^2} + \sum_{n=1}^{\infty} \frac{1}{(2n)^2} = \sum_{n=1}^{\infty} \frac{1}{(2n - 1)^2} + \frac{1}{4}\sum_{n=1}^{\infty} \frac{1}{n^2}.
$$

Từ đó suy ra

$$
\sum_{n=1}^{\infty} \frac{1}{(2n - 1)^2} = \frac{\pi^2}{6}\left(1 - \frac{1}{4}\right) = \frac{\pi^2}{8}.
$$
</details>

<details markdown="1">
<summary>Bài 7</summary>

Vì dãy $$x_n$$ tăng và bị chặn trên nên nó có giới hạn hữu hạn $$a > 0$$. Do đó chuỗi số dương dạng rút gọn

$$
\sum_{n=1}^{\infty} (x_{n+1} - x_n)
$$

hội tụ (tổng riêng thứ $$N$$ bằng $$x_{N+1} - x_1 \to a - x_1$$). Hơn nữa,

$$
\lim_{n \to \infty} \frac{x_{n+1} - x_n}{1 - \dfrac{x_n}{x_{n+1}}} = \lim_{n \to \infty} x_{n+1} = a \in (0, +\infty).
$$

Theo tiêu chuẩn so sánh dạng giới hạn, chuỗi $$\displaystyle\sum_{n=1}^{\infty} \left(1 - \frac{x_n}{x_{n+1}}\right)$$ cũng hội tụ.
</details>

<details markdown="1">
<summary>Bài 8</summary>

Dãy số được xác định bởi hệ thức truy hồi $$x_{n+1} = 2 + \dfrac{1}{x_n}$$ với $$x_1 = 2$$. Nếu giới hạn $$a = \lim_{n \to \infty} x_n$$ tồn tại thì $$a = 2 + \dfrac{1}{a}$$, suy ra $$a = 1 + \sqrt{2}$$ (vì $$x_n > 0$$).

Để chứng minh sự tồn tại của giới hạn này, đặt $$x_n = 1 + \sqrt{2} + y_n$$. Khi đó

$$
y_{n+1} = \frac{y_n(1 - \sqrt{2})}{1 + \sqrt{2} + y_n}.
$$

Ta chứng minh bằng quy nạp rằng $$\lvert y_n \rvert < 1$$. Thật vậy, $$\lvert y_1 \rvert = \sqrt{2} - 1 < 1$$. Giả sử $$\lvert y_{n-1} \rvert < 1$$, khi đó $$1 + \sqrt{2} + y_{n-1} > \sqrt{2}$$ nên

$$
\lvert y_n \rvert < \lvert y_{n-1} \rvert \frac{\sqrt{2} - 1}{\sqrt{2}} = \lvert y_{n-1} \rvert \delta,
$$

với $$0 < \delta = \dfrac{\sqrt{2} - 1}{\sqrt{2}} < 1$$. Từ bất đẳng thức này không chỉ suy ra $$\lvert y_n \rvert < 1$$ mà còn có đánh giá $$\lvert y_n \rvert < \lvert y_1 \rvert \delta^{n-1}$$, dẫn tới $$y_n \to 0$$. Vậy $$\lim_{n \to \infty} x_n = 1 + \sqrt{2}$$.

*Nhận xét.* Có thể chứng minh sự hội tụ một cách hình thức hơn bằng lý thuyết liên phân số: sự hội tụ của dãy $$x_n$$ tương đương với sự hội tụ của liên phân số $$[2; 2, 2, \ldots]$$, điều này suy ra trực tiếp từ định lý Seidel.
</details>

<details markdown="1">
<summary>Bài 9</summary>

Ma trận $$A(t)$$ khả vi tại $$t$$ có nghĩa là mọi phần tử $$a_{ij}(t)$$ đều có đạo hàm tại $$t$$. Khai triển định thức theo hàng (hoặc cột):

$$
\Delta(t) = \sum_{i} A_{ij}(t)\, a_{ij}(t),
$$

trong đó $$A_{ij}(t)$$ là phần phụ đại số của phần tử $$a_{ij}(t)$$. Vì $$A_{ij}(t)$$ không phụ thuộc vào $$a_{ij}(t)$$, ta có

$$
\frac{\partial \Delta(t)}{\partial a_{ij}} = A_{ij}(t).
$$

Coi $$\Delta(t)$$ như hàm hợp của $$t$$ thông qua các $$a_{ij}(t)$$, ta thu được

$$
\Delta'(t) = \sum_{i,j} \frac{\partial \Delta(t)}{\partial a_{ij}}\, a'_{ij}(t) = \sum_{i,j} A_{ij}(t)\, a'_{ij}(t).
$$

Vì $$\Delta(t) \neq 0$$ và phần tử $$(j, i)$$ của ma trận nghịch đảo $$A^{-1}(t)$$ chính là $$\big(A^{-1}(t)\big)_{ji} = \dfrac{A_{ij}(t)}{\Delta(t)}$$, ta có

$$
\frac{d(\ln \Delta(t))}{dt} = \frac{\Delta'(t)}{\Delta(t)} = \sum_{i,j} \frac{A_{ij}(t)}{\Delta(t)}\, a'_{ij}(t) = \sum_{i,j} \big(A^{-1}(t)\big)_{ji}\, a'_{ij}(t) = \sum_{j} \left(A^{-1}(t)\,\frac{dA(t)}{dt}\right)_{jj} = \operatorname{tr}\!\left[A^{-1}(t)\,\frac{dA(t)}{dt}\right].
$$
</details>

<details markdown="1">
<summary>Bài 10</summary>

Xét tích phân xác định trên đoạn $$[\delta, \Delta]$$ với $$0 < \delta < \Delta$$:

$$
\int_{\delta}^{\Delta} \frac{f(ax) - f(bx)}{x}\, dx = \int_{\delta}^{\Delta} \frac{f(ax)}{x}\, dx - \int_{\delta}^{\Delta} \frac{f(bx)}{x}\, dx = \int_{a\delta}^{a\Delta} \frac{f(t)}{t}\, dt - \int_{b\delta}^{b\Delta} \frac{f(t)}{t}\, dt = \int_{a\delta}^{b\delta} \frac{f(t)}{t}\, dt - \int_{a\Delta}^{b\Delta} \frac{f(t)}{t}\, dt.
$$

Áp dụng định lý giá trị trung bình mở rộng cho từng tích phân ở vế phải (vì $$\dfrac{1}{t}$$ không đổi dấu), ta tìm được $$\xi$$ nằm giữa $$a\delta$$ và $$b\delta$$, và $$\eta$$ nằm giữa $$a\Delta$$ và $$b\Delta$$ sao cho

$$
\int_{a\delta}^{b\delta} \frac{f(t)}{t}\, dt = f(\xi)\int_{a\delta}^{b\delta} \frac{dt}{t} = f(\xi)\ln\frac{b}{a}, \qquad \int_{a\Delta}^{b\Delta} \frac{f(t)}{t}\, dt = f(\eta)\int_{a\Delta}^{b\Delta} \frac{dt}{t} = f(\eta)\ln\frac{b}{a}.
$$

Khi $$\delta \to 0^+$$ thì $$\xi \to 0^+$$, còn khi $$\Delta \to +\infty$$ thì $$\eta \to +\infty$$. Do đó

$$
\int_{0}^{+\infty} \frac{f(ax) - f(bx)}{x}\, dx = \lim_{\delta \to 0^+} \int_{a\delta}^{b\delta} \frac{f(t)}{t}\, dt - \lim_{\Delta \to +\infty} \int_{a\Delta}^{b\Delta} \frac{f(t)}{t}\, dt = \left(\lim_{\delta \to 0^+} f(\xi) - \lim_{\Delta \to +\infty} f(\eta)\right)\ln\frac{b}{a} = \big(f(0) - f(+\infty)\big)\ln\frac{b}{a}.
$$
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/' | relative_url }}">&larr; Mục lục SPbPU</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-2005/' | relative_url }}">SPbPU 2005 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Nguồn: Э. А. Янович, <em>Задачи студенческих математических олимпиад</em>, СПбГПУ, 2009, Mục 1.1 (tr. 6–12). Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

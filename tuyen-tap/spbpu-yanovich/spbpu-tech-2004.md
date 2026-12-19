---
layout: page
title: "Olympic Toán sinh viên các trường kỹ thuật Saint Petersburg năm 2004"
lang: vi
permalink: /tuyen-tap/spbpu-yanovich/spbpu-tech-2004/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>Liên trường KT 2004</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Mục 2.1 &middot; 12 bài, kèm lời giải
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề Olympic Toán sinh viên thành phố Saint Petersburg dành cho các trường đại học kỹ thuật năm 2004 (Phần 2, Mục 2.1) gồm 12 bài toán (từ 2 đến 10 điểm) bao phủ giới hạn L'Hôpital, bất đẳng thức phức, tiệm cận hàm ngược, tính liên tục, xác suất hình học, tích phân suy rộng, phương trình tích phân, giá trị riêng ma trận dương đối xứng, biến phân và định lý Laguerre–Rolle cho đa thức nghiệm thực.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1** *(2 điểm)*. Tìm giới hạn

$$
\lim_{x \to +\infty} \frac{\left(\displaystyle\int_{0}^{x} e^{t^2}\, dt\right)^2}{\displaystyle\int_{0}^{x} e^{2t^2}\, dt}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2** *(3 điểm)*. Biểu diễn trên mặt phẳng phức tập hợp các điểm thỏa mãn bất đẳng thức

$$
\lvert z^2 - 3z \rvert + 1 < \lvert z \rvert + \lvert z - 3 \rvert.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3** *(4 điểm)*. Tìm các đường tiệm cận của hàm ngược $$f^{-1}$$, biết rằng

$$
f(x) = 4x - \arctan x.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4** *(5 điểm)*. Cho các hàm số $$fg$$, $$gh$$, $$fh$$ khả vi vô hạn lần trên $$\mathbb{R}$$. Từ đó có suy ra rằng ít nhất một trong ba hàm $$f, g, h$$ liên tục tại ít nhất một điểm hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 5** *(6 điểm)*. Trong một đa giác lồi $$n$$ cạnh ($$n \geqslant 4$$), chọn ngẫu nhiên 2 đường chéo khác nhau. Tính xác suất để hai đường chéo đó cắt nhau *(tính cả giao điểm nằm bên trong đa giác)*.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6** *(6 điểm)*. Tính tích phân

$$
I = \int_{-1}^{1} \frac{dx}{(e^x + 1)(x^2 + 1)}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 7** *(6 điểm)*. Khảo sát sự hội tụ của tích phân suy rộng

$$
\int_{0}^{+\infty} \frac{dx}{1 + x^4 \cos^2 x}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 8** *(7 điểm)*. Cho dãy số $$\{a_n\}$$ với $$a_1 = 3$$ và

$$
a_n = a_{n-1} - \frac{1}{(n - 1)\cdot n \cdot n!}, \qquad n = 2, 3, \ldots
$$

Tìm $$\displaystyle\lim_{n \to \infty} a_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9** *(8 điểm)*. Có tồn tại hay không hàm số $$f(t)$$ liên tục trên $$(1, +\infty)$$ sao cho

$$
\int_{x}^{x^2} f(t)\, dt = 1, \qquad \forall x > 1?
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 10** *(8 điểm)*. Mọi phần tử của một ma trận đối xứng thực cấp $$n$$ đều dương. Chứng minh rằng ma trận đó có ít nhất một giá trị riêng dương.
</div>

<div class="textbook-statement" markdown="1">
**Bài 11** *(10 điểm)*. Cho $$a > 0$$ và hàm khả vi $$f(x)$$ thỏa mãn

$$
\int_{0}^{+\infty} \Big(a f^2(x) + \big(f'(x)\big)^2\Big)\, dx = 1.
$$

Tìm giá trị lớn nhất có thể có của $$f(0)$$ theo $$a$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 12** *(10 điểm)*. Cho $$f(x)$$ là một đa thức hệ số thực bậc $$n$$ và đặt

$$
\Phi(x) = f(x) + \frac{f'(x)}{2} + \frac{f''(x)}{2^2} + \cdots + \frac{f^{(n)}(x)}{2^n}.
$$

Chứng minh rằng nếu mọi nghiệm của $$\Phi(x)$$ đều là số thực thì mọi nghiệm của $$f(x)$$ cũng đều là số thực.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

Áp dụng quy tắc L'Hôpital hai lần:

$$
\lim_{x \to +\infty} \frac{\left(\displaystyle\int_{0}^{x} e^{t^2}\, dt\right)^2}{\displaystyle\int_{0}^{x} e^{2t^2}\, dt} = \lim_{x \to +\infty} \frac{2 e^{x^2} \displaystyle\int_{0}^{x} e^{t^2}\, dt}{e^{2x^2}} = \lim_{x \to +\infty} \frac{2\displaystyle\int_{0}^{x} e^{t^2}\, dt}{e^{x^2}} = \lim_{x \to +\infty} \frac{2 e^{x^2}}{2x e^{x^2}} = \lim_{x \to +\infty} \frac{1}{x} = 0.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

Nhận thấy $$\lvert z^2 - 3z \rvert = \lvert z \rvert \cdot \lvert z - 3 \rvert$$. Bất đẳng thức tương đương với

$$
\lvert z \rvert \cdot \lvert z - 3 \rvert - \lvert z \rvert - \lvert z - 3 \rvert + 1 < 0 \iff \big(\lvert z - 3 \rvert - 1\big)\big(\lvert z \rvert - 1\big) < 0.
$$

Vì hai hình tròn mở $$\lvert z \rvert < 1$$ và $$\lvert z - 3 \rvert < 1$$ rời nhau nên tập nghiệm chính là **hiệu đối xứng** — trong trường hợp này là **hợp của hai hình tròn mở** tâm $$(0, 0)$$ và $$(3, 0)$$, bán kính $$1$$ (tập hợp điểm nằm bên ngoài cả hai hình tròn hoặc bên trong cả hai đều không thỏa mãn; chính xác hơn, miền nằm bên trong đúng một trong hai hình tròn, tức hợp hai hình tròn mở rời nhau $$\{\lvert z \rvert < 1\} \cup \{\lvert z - 3 \rvert < 1\}$$).
</details>

<details markdown="1">
<summary>Bài 3</summary>

Hàm $$f(x) = 4x - \arctan x$$ có hai tiệm cận xiên:

$$
y = 4x - \frac{\pi}{2} \quad (x \to +\infty), \qquad y = 4x + \frac{\pi}{2} \quad (x \to -\infty).
$$

Vì đồ thị hàm ngược $$f^{-1}$$ đối xứng với đồ thị $$f$$ qua đường thẳng $$y = x$$, ta đổi chỗ $$x \leftrightarrow y$$ trong các phương trình tiệm cận rồi giải ra $$y$$:

$$
y = \frac{x}{4} + \frac{\pi}{8} \quad (x \to +\infty), \qquad y = \frac{x}{4} - \frac{\pi}{8} \quad (x \to -\infty).
$$
</details>

<details markdown="1">
<summary>Bài 4</summary>

**Không.** Chọn ba tập con $$A, B, C$$ đôi một rời nhau, mỗi tập đều trù mật trên $$\mathbb{R}$$ và có hợp bằng $$\mathbb{R}$$ (chẳng hạn $$A = \mathbb{Q}$$, $$B = \mathbb{Q} + \sqrt{2}$$, $$C = \mathbb{R} \setminus (A \cup B)$$). Gọi $$f, g, h$$ lần lượt là hàm đặc trưng của $$A, B, C$$. Khi đó $$fg = gh = fh \equiv 0$$ đều khả vi vô hạn lần, nhưng cả ba hàm $$f, g, h$$ đều gián đoạn tại mọi điểm của $$\mathbb{R}$$.
</details>

<details markdown="1">
<summary>Bài 5</summary>

Số đường chéo của đa giác lồi $$n$$ cạnh là $$d = \dfrac{n(n - 3)}{2}$$. Số cách chọn 2 đường chéo khác nhau là

$$
N = \binom{d}{2} = \frac{d(d - 1)}{2} = \frac{n(n - 3)\big(n(n - 3) - 2\big)}{8}.
$$

Cứ mỗi bộ 4 đỉnh phân biệt của đa giác lồi xác định duy nhất một cặp đường chéo cắt nhau bên trong đa giác, nên số cặp thuận lợi là $$M = \binom{n}{4}$$. Do đó xác suất cần tìm là

$$
P = \frac{M}{N} = \frac{8\binom{n}{4}}{n(n - 3)\big(n(n - 3) - 2\big)}.
$$
</details>

<details markdown="1">
<summary>Bài 6</summary>

Đổi biến $$t = -x$$:

$$
I = \int_{-1}^{1} \frac{dx}{(e^x + 1)(x^2 + 1)} = \int_{-1}^{1} \frac{e^t\, dt}{(e^t + 1)(t^2 + 1)} = \int_{-1}^{1} \frac{dt}{t^2 + 1} - \int_{-1}^{1} \frac{dt}{(e^t + 1)(t^2 + 1)} = \frac{\pi}{2} - I.
$$

Suy ra $$I = \dfrac{\pi}{4}$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

Vì hàm dưới dấu tích phân $$f(x) = \dfrac{1}{1 + x^4 \cos^2 x} > 0$$ nên để chứng minh tích phân hội tụ, chỉ cần chỉ ra tổng trên các đoạn $$[\pi n, \pi(n + 1)]$$ bị chặn trên.

Với $$\pi n \leqslant x \leqslant \pi(n + 1)$$, ta có $$x^4 \geqslant \pi^4 n^4$$, nên

$$
\int_{\pi n}^{\pi(n+1)} \frac{dx}{1 + x^4 \cos^2 x} \leqslant \int_{\pi n}^{\pi(n+1)} \frac{dx}{1 + \pi^4 n^4 \cos^2 x} = \int_{0}^{\pi} \frac{dx}{1 + \pi^4 n^4 \cos^2 x} = \frac{\pi}{\sqrt{1 + \pi^4 n^4}}
$$

(tích phân cuối tính bằng phép đổi biến $$t = \tan x$$ trên $$(0, \pi/2)$$ và tính đối xứng). Do đó

$$
\int_{0}^{+\infty} \frac{dx}{1 + x^4 \cos^2 x} = \sum_{n=0}^{\infty} \int_{\pi n}^{\pi(n+1)} \frac{dx}{1 + x^4 \cos^2 x} \leqslant \pi\sum_{n=0}^{\infty} \frac{1}{\sqrt{1 + \pi^4 n^4}} < +\infty
$$

(chuỗi hội tụ vì số hạng tổng quát cỡ $$\dfrac{1}{\pi^2 n^2}$$). Vậy tích phân đã cho hội tụ.
</details>

<details markdown="1">
<summary>Bài 8</summary>

Từ hệ thức truy hồi ta có

$$
a_n = 3 - \sum_{k=2}^{n} \frac{1}{(k - 1)\cdot k \cdot k!} = 3 - \sum_{k=2}^{n} \frac{k - (k - 1)}{(k - 1)\cdot k \cdot k!} = 3 - \sum_{k=2}^{n} \left(\frac{1}{(k - 1)\,k!} - \frac{1}{k\,k!}\right).
$$

Khai triển và nhóm lại các số hạng:

$$
a_n = 2 + \left(1 - \frac{1}{2!}\right) + \left(\frac{1}{2\cdot 2!} - \frac{1}{2\cdot 3!}\right) + \cdots + \left(\frac{1}{(n - 1)(n - 1)!} - \frac{1}{(n - 1)\,n!}\right) + \frac{1}{n\,n!}.
$$

Do $$\dfrac{1}{(k - 1)(k - 1)!} - \dfrac{1}{(k - 1)\,k!} = \dfrac{k - 1}{(k - 1)\,k!} = \dfrac{1}{k!}$$, ta thu gọn được

$$
a_n = 2 + \frac{1}{2!} + \frac{1}{3!} + \cdots + \frac{1}{n!} + \frac{1}{n\,n!}.
$$

Cho $$n \to \infty$$, ta nhận được $$\displaystyle\lim_{n \to \infty} a_n = e$$.
</details>

<details markdown="1">
<summary>Bài 9</summary>

**Có tồn tại.** Đạo hàm hai vế đẳng thức $$\displaystyle\int_{x}^{x^2} f(t)\, dt = 1$$ theo $$x$$, ta được

$$
2x f(x^2) - f(x) = 0 \iff 2x^2 f(x^2) = x f(x).
$$

Đặt $$F(x) = x f(x)$$, ta thu được phương trình hàm $$2 F(x^2) = F(x)$$. Nhận thấy hàm $$F(x) = \dfrac{c}{\ln x}$$ thỏa mãn (vì $$\ln(x^2) = 2\ln x$$). Suy ra

$$
f(x) = \frac{c}{x \ln x}.
$$

Thay ngược vào điều kiện tích phân:

$$
\int_{x}^{x^2} \frac{c}{t \ln t}\, dt = c\big[\ln(\ln t)\big]_{x}^{x^2} = c\big(\ln(2\ln x) - \ln(\ln x)\big) = c\ln 2 = 1 \implies c = \frac{1}{\ln 2}.
$$

Vậy hàm $$f(x) = \dfrac{1}{\ln 2 \cdot x \ln x}$$ liên tục trên $$(1, +\infty)$$ và thỏa mãn yêu cầu bài toán.
</details>

<details markdown="1">
<summary>Bài 10</summary>

Vì ma trận là đối xứng thực nên mọi giá trị riêng $$\lambda_1, \ldots, \lambda_n$$ của nó đều là số thực. Tổng của chúng bằng vết của ma trận:

$$
\lambda_1 + \lambda_2 + \cdots + \lambda_n = \operatorname{tr}(A) = \sum_{i=1}^{n} a_{ii} > 0
$$

do tất cả các phần tử trên đường chéo chính đều dương. Vì tổng các số thực dương nên phải tồn tại ít nhất một giá trị riêng dương.
</details>

<details markdown="1">
<summary>Bài 11</summary>

Vì tích phân $$\displaystyle\int_{0}^{+\infty} \big(a f^2(x) + (f'(x))^2\big)\, dx = 1$$ hội tụ nên $$f(x) \to 0$$ khi $$x \to +\infty$$. Theo bất đẳng thức AM–GM:

$$
1 = \int_{0}^{+\infty} \Big(a f^2(x) + \big(f'(x)\big)^2\Big)\, dx \geqslant \int_{0}^{+\infty} 2\sqrt{a}\,\lvert f(x) f'(x) \rvert\, dx \geqslant \left\lvert \int_{0}^{+\infty} 2\sqrt{a}\, f(x) f'(x)\, dx \right\rvert = \sqrt{a}\,\big\lvert f^2(+\infty) - f^2(0) \big\rvert = \sqrt{a}\, f^2(0).
$$

Suy ra $$\lvert f(0) \rvert \leqslant \dfrac{1}{\sqrt[4]{a}}$$. Dấu bằng xảy ra khi $$\sqrt{a}\,\lvert f(x) \rvert = \lvert f'(x) \rvert$$ và $$f(x) f'(x) \leqslant 0$$; kiểm tra trực tiếp thấy hàm

$$
f(x) = \frac{e^{-x\sqrt{a}}}{\sqrt[4]{a}}
$$

thỏa mãn mọi điều kiện. Vậy giá trị lớn nhất của $$f(0)$$ là $$\dfrac{1}{\sqrt[4]{a}}$$.
</details>

<details markdown="1">
<summary>Bài 12</summary>

Đa thức $$\Phi(x)$$ cũng có bậc $$n$$, nên theo giả thiết nó có đúng $$n$$ nghiệm thực (kể cả bội). Xét hàm số

$$
\varphi(x) = e^{-2x}\Phi(x).
$$

Ta có $$\varphi'(x) = e^{-2x}\big(\Phi'(x) - 2\Phi(x)\big)$$. Giả sử $$\Phi(x)$$ có $$k$$ nghiệm thực phân biệt $$x_1 < x_2 < \cdots < x_k$$ với bội tương ứng $$r_1, r_2, \ldots, r_k$$ ($$r_1 + \cdots + r_k = n$$). Khi đó:

- Mỗi $$x_i$$ là nghiệm của $$\varphi'(x)$$ với bội ít nhất $$r_i - 1$$ (tổng cộng $$\sum (r_i - 1) = n - k$$ nghiệm).
- Trên mỗi khoảng $$(x_i, x_{i+1})$$ ($$i = 1, \ldots, k - 1$$), theo định lý Rolle có ít nhất một nghiệm của $$\varphi'(x)$$ (thêm $$k - 1$$ nghiệm).
- Do $$\lim_{x \to +\infty} \varphi(x) = 0 = \varphi(x_k)$$, theo định lý Rolle mở rộng có ít nhất một nghiệm của $$\varphi'(x)$$ trên $$(x_k, +\infty)$$ (thêm 1 nghiệm).

Tổng cộng $$\varphi'(x)$$ có ít nhất $$(n - k) + (k - 1) + 1 = n$$ nghiệm thực (kể cả bội). Mặt khác, tính trực tiếp:

$$
\Phi'(x) - 2\Phi(x) = \left(f'(x) + \frac{f''(x)}{2} + \cdots + \frac{f^{(n)}(x)}{2^{n-1}}\right) - 2\left(f(x) + \frac{f'(x)}{2} + \cdots + \frac{f^{(n)}(x)}{2^n}\right) = -2f(x),
$$

nên $$\varphi'(x) = -2 e^{-2x} f(x)$$. Do $$e^{-2x} > 0$$, mọi nghiệm thực của $$\varphi'(x)$$ đều là nghiệm thực của $$f(x)$$. Vậy đa thức bậc $$n$$ là $$f(x)$$ có ít nhất (và do đó đúng) $$n$$ nghiệm thực.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-2008/' | relative_url }}">&larr; SPbPU 2008 (Phần 1)</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-tech-2005/' | relative_url }}">Liên trường KT 2005 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Nguồn: Э. А. Янович, <em>Задачи студенческих математических олимпиад</em>, СПбГПУ, 2009, Mục 2.1 (tr. 38–43). Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

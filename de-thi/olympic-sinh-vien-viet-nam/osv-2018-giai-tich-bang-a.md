---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2018, Giải tích Bảng A"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2018-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2018, Giải tích Bảng A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 26, Quảng Bình, năm 2018 &middot; Đề thi chính thức &middot; Giải tích, Bảng A &middot; 5 bài &middot; 180 phút
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Giải tích Bảng A gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$(x_n)_{n=1}^{\infty}$$ là dãy số được xác định bởi các điều kiện

$$
x_1 = 2019, \qquad x_{n+1} = \frac{1}{2018} x_n^2 + \frac{2017}{2018} x_n \qquad \forall n \geqslant 1.
$$

1. Chứng minh rằng $$(x_n)_{n=1}^{\infty}$$ là một dãy số tăng ngặt và không bị chặn trên.

2. Chứng minh rằng

$$
\frac{x_n}{x_{n+1} - 1} = 2018 \left( \frac{1}{x_n - 1} - \frac{1}{x_{n+1} - 1} \right) \qquad \forall n \geqslant 1.
$$

3. Tìm

$$
\lim_{n \to \infty} \left( \frac{x_1}{x_2 - 1} + \frac{x_2}{x_3 - 1} + \ldots + \frac{x_n}{x_{n+1} - 1} \right).
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Giả sử $$f : [0, 1] \to \mathbb{R}$$ là một hàm số khả vi sao cho

$$
\int_0^1 f(x)\, dx = \int_0^1 x f(x)\, dx.
$$

Chứng minh rằng tồn tại số thực $$c \in (0, 1)$$ sao cho

$$
f(c) = 2018 f'(c) \int_0^c f(x)\, dx.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho hai số thực $$a < b$$. Giả sử $$f : [a, b] \to \mathbb{R}$$ là một hàm số khả vi liên tục sao cho

$$
\int_a^b f(x)\, dx = 0.
$$

Chứng minh rằng

$$
\max_{x \in [a, b]} \int_a^x f(t)\, dt \leqslant \frac{(b - a)^2}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Một quan sát viên $$C$$ đứng cách đường đua $$Ot$$ một khoảng $$OC = 1$$ km ($$OC \perp Ot$$). Hai vận động viên điền kinh $$A$$, $$B$$ xuất phát tại $$O$$ và chạy cùng lúc (sang phải, như hình vẽ) trên đường đua. Góc $$\theta = \angle(CA, CB)$$ được gọi là góc nhìn từ $$C$$ đến hai vận động viên. Giả sử $$B$$ luôn chạy nhanh gấp bốn lần $$A$$.

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2018-gt-bai4-goc-nhin.svg' | relative_url }}" alt="Đường đua Ot với quan sát viên C cách đường đua 1 km, hai vận động viên A, B và góc nhìn θ">
  <figcaption>Bài 4: quan sát viên $C$, đường đua $Ot$ và góc nhìn $\theta$ từ $C$ đến hai vận động viên $A$, $B$.</figcaption>
</figure>

1. Tính $$\tan \theta$$ theo $$x = OA$$ (km).

2. Xác định vị trí của hai vận động viên trên đường đua để góc nhìn $$\theta$$ từ $$C$$ đến họ đạt giá trị lớn nhất.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Giả sử $$f : [0, +\infty) \to \mathbb{R}$$ là một hàm số khả vi, với $$f'$$ dương và liên tục, sao cho

$$
f(0) = 0 \quad \text{và} \quad \lim_{x \to +\infty} \frac{1}{f'(x)(1 + x^2 + f(x))} = +\infty.
$$

1. Chứng minh rằng hàm $$f$$ bị chặn trên.

2. Hãy tìm ví dụ về một hàm $$g : [0, +\infty) \to \mathbb{R}$$ khả vi và bị chặn trên, với $$g'$$ dương và liên tục, $$g(0) = 0$$, sao cho giới hạn

$$
\lim_{x \to +\infty} \frac{1}{g'(x)(1 + x^2 + g(x))}
$$

tồn tại và hữu hạn.

3. Hãy tìm ví dụ về một hàm $$f$$ thỏa mãn tất cả các điều kiện của đề bài.
</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Bài 1</summary>

**1.** Dễ thấy $$x_n > 1$$ với mọi $$n \geqslant 1$$. Hơn nữa,

$$
2018(x_{n+1} - x_n) = x_n^2 - x_n > 0
$$

(vì $$x_n > 1$$) với mọi $$n \geqslant 1$$. Từ đây suy ra $$(x_n)_{n=1}^{\infty}$$ là một dãy tăng ngặt.

Giả sử dãy $$(x_n)_{n=1}^{\infty}$$ bị chặn trên; tức là (do tính tăng của dãy), tồn tại giới hạn hữu hạn $$\lim_{n \to \infty} x_n = a > 1$$.

Chuyển $$2018 x_{n+1} = x_n^2 + 2017 x_n$$ qua giới hạn ta được $$2018 a = a^2 + 2017 a$$; suy ra $$a = 0$$ hoặc $$a = 1$$, mâu thuẫn! Vậy dãy $$(x_n)_{n=1}^{\infty}$$ không bị chặn trên.

**2.** Với mọi $$n \geqslant 1$$, ta có:

$$
\begin{aligned}
2018(x_{n+1} - 1) &= x_n^2 + 2017 x_n - 2018 = (x_n + 2018)(x_n - 1) \\
\Rightarrow \frac{1}{x_n - 1} &= \frac{x_n + 2018}{2018(x_{n+1} - 1)} = \frac{x_n}{2018(x_{n+1} - 1)} + \frac{1}{x_{n+1} - 1} \\
\Rightarrow \frac{x_n}{x_{n+1} - 1} &= 2018 \left( \frac{1}{x_n - 1} - \frac{1}{x_{n+1} - 1} \right).
\end{aligned}
$$

**3.** Suy ra:

$$
\sum_{i=1}^{n} \frac{x_i}{x_{i+1} - 1} = 2018 \left( \frac{1}{x_1 - 1} - \frac{1}{x_{n+1} - 1} \right).
$$

Vì dãy $$\{x_n\}$$ tăng và không bị chặn trên nên $$\lim_{n \to \infty} x_n = +\infty$$.

Vậy

$$
\lim_{n \to \infty} \sum_{i=1}^{n} \frac{x_i}{x_{i+1} - 1} = \frac{2018}{x_1 - 1} = 1.
$$

</details>

<details markdown="1">
<summary>Bài 2</summary>

**Cách 1.**

- Đặt $$F(x) = x \displaystyle\int_0^x f(t)\, dt - \int_0^x t f(t)\, dt$$, ta có hàm $$F$$ khả vi trên $$[0, 1]$$ với $$F(0) = F(1) = 0$$. Theo định lý Rolle, tồn tại $$x_0 \in (0, 1)$$ sao cho $$F'(x_0) = 0$$, tức là $$\displaystyle\int_0^{x_0} f(t)\, dt = 0$$.
- Đặt $$G(x) = e^{-2018 f(x)} \displaystyle\int_0^x f(t)\, dt$$, ta có hàm $$G$$ khả vi trên $$[0, 1]$$ với $$G(0) = G(x_0) = 0$$. Vẫn theo định lý Rolle, tồn tại $$c \in (0, x_0)$$ sao cho $$G'(c) = 0$$. Từ đây ta được $$f(c) = 2018 f'(c) \displaystyle\int_0^c f(t)\, dt$$.

**Cách 2.**

- Đặt $$F(x) = \displaystyle\int_0^x f(t)\, dt$$, ta có $$F'(x) = f(x)$$ và

$$
\int_0^x F(t)\, dt = x F(x) - \int_0^x t f(t)\, dt = x \int_0^x f(t)\, dt - \int_0^x t f(t)\, dt.
$$

Do đó $$\displaystyle\int_0^1 F(t)\, dt = 0$$. Theo định lý giá trị trung bình cho tích phân, tồn tại $$x_0 \in (0, 1)$$ sao cho $$F(x_0) = 0$$ hay $$\displaystyle\int_0^{x_0} f(t)\, dt = 0$$.
- Đặt $$G(x) = e^{-2018 f(x)} \displaystyle\int_0^x f(t)\, dt$$, ta có hàm $$G$$ khả vi trên $$[0, 1]$$ với $$G(0) = G(x_0) = 0$$. Theo định lý Rolle, tồn tại $$c \in (0, x_0)$$ sao cho $$G'(c) = 0$$. Từ đây ta được $$f(c) = 2018 f'(c) \displaystyle\int_0^c f(t)\, dt$$.

</details>

<details markdown="1">
<summary>Bài 3</summary>

**Cách 1.**

- Đặt $$M = \max_{x \in [a, b]} \lvert f'(x) \rvert$$ ($$0 \leqslant M < +\infty$$ do $$f'$$ liên tục) và

$$
F(x) = \int_a^x f(t)\, dt + M \frac{(x - a)(x - b)}{2} \qquad (\forall x \in [a, b]).
$$

Ta có $$F(a) = F(b) = 0$$ và $$F''(x) = f'(x) + M \geqslant 0$$ với mọi $$x \in [a, b]$$.
- Do $$F$$ là hàm lồi trên $$[a, b]$$ và $$F(a) = F(b) = 0$$ nên $$F(x) \leqslant 0$$ với mọi $$x \in [a, b]$$; vậy

$$
\int_a^x f(t)\, dt \leqslant M \frac{(x - a)(b - x)}{2} \leqslant \frac{M}{2} \left( \frac{(x - a) + (b - x)}{2} \right)^2 = \frac{(b - a)^2}{8} M
$$

với mọi $$x \in [a, b]$$.
- Đặt $$G(x) = \displaystyle\int_a^x f(t)\, dt - M \frac{(x - a)(x - b)}{2}$$ ($$\forall x \in [a, b]$$), ta có hàm $$G$$ lõm trên $$[a, b]$$ và đi đến bất đẳng thức (đổi dấu):

$$
\int_a^x f(t)\, dt \geqslant -\frac{(b - a)^2}{8} M
$$

với mọi $$x \in [a, b]$$.

**Cách 2.** Đặt $$F(x) = \displaystyle\int_a^x f(t)\, dt$$, khi đó $$F(x)$$ là hàm số khả vi cấp 2, liên tục trên đoạn $$[a, b]$$. Từ giả thiết bài toán $$\displaystyle\int_a^b f(x)\, dx = 0$$, ta có $$F(a) = F(b) = 0$$.

Lấy $$x$$ bất kỳ thuộc đoạn $$[a, b]$$, ta chỉ cần chứng minh:

$$
\lvert F(x) \rvert \leqslant \frac{(b - a)^2}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert.
$$

Bất đẳng thức hiển nhiên đúng với $$x = a$$ hoặc $$x = b$$. Xét trường hợp $$x \in (a, b)$$, áp dụng khai triển Taylor tại $$x$$, ta có, với mọi $$y \in [a, b]$$,

$$
F(y) = F(x) + F'(x)(y - x) + \frac{1}{2} F''(\theta)(y - x)^2,
$$

trong đó $$\theta$$ là số thực nằm giữa $$x$$ và $$y$$.

Sử dụng khai triển trên lần lượt với $$y = a$$ và $$y = b$$, ta có:

$$
0 = F(a) = F(x) + F'(x)(a - x) + \frac{1}{2} F''(\theta_1)(a - x)^2, \tag{4}
$$

$$
0 = F(b) = F(x) + F'(x)(b - x) + \frac{1}{2} F''(\theta_2)(b - x)^2. \tag{5}
$$

Nhân hai vế của (4) với $$b - x$$, hai vế của (5) với $$a - x$$, sau đó trừ theo vế các kết quả thu được rồi rút gọn, ta có:

$$
(b - a) F(x) = (b - x)(a - x) \frac{(b - x) F''(\theta_2) + (a - x) F''(\theta_1)}{2}. \tag{6}
$$

Lấy giá trị tuyệt đối hai vế của (6) với chú ý

$$
\begin{aligned}
\left\lvert \frac{(b - x) F''(\theta_2) + (a - x) F''(\theta_1)}{2} \right\rvert
&\leqslant \frac{(b - x) \lvert F''(\theta_2) \rvert + (x - a) \lvert F''(\theta_1) \rvert}{2} \\
&\leqslant \frac{(b - x) \max_{x \in [a, b]} \lvert F''(x) \rvert + (x - a) \max_{x \in [a, b]} \lvert F''(x) \rvert}{2} \\
&= \frac{b - a}{2} \max_{x \in [a, b]} \lvert F''(x) \rvert
\end{aligned}
$$

và

$$
\lvert (b - x)(a - x) \rvert \leqslant \frac{(b - a)^2}{4}.
$$

Ta có

$$
(b - a) \lvert F(x) \rvert \leqslant \frac{(b - a)^3}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert.
$$

Rút gọn cả 2 vế cho $$b - a$$, ta có điều phải chứng minh.

**Cách 3.** Lấy $$c \in [a, b]$$, đặt $$t = \dfrac{c - a}{b - a} x + \dfrac{ab - ac}{b - a}$$. Ta có $$dt = \dfrac{c - a}{b - a}\, dx$$ và

$$
\begin{aligned}
I = \int_a^c f(t)\, dt
&= \frac{c - a}{b - a} \int_b^a f\left( \frac{c - a}{b - a} x + \frac{ab - ac}{b - a} \right) dx \\
&= \frac{c - a}{b - a} \int_b^a \left[ f\left( \frac{c - a}{b - a} x + \frac{ab - ac}{b - a} \right) - f(x) \right] dx \\
&= \frac{c - a}{b - a} \int_b^a \left[ \frac{c - a}{b - a} x + \frac{ab - ac}{b - a} - x \right] f'(c_x)\, dx \\
&\qquad \left( c_x \text{ nằm giữa } x \text{ và } \frac{c - a}{b - a} x + \frac{ab - ac}{b - a} \right) \\
&= \frac{c - a}{b - a} \int_b^a \left[ \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \right] f'(c_x)\, dx.
\end{aligned}
$$

Do đó

$$
\begin{aligned}
\lvert I \rvert
&\leqslant \frac{c - a}{b - a} \int_b^a \left\lvert \left[ \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \right] f'(c_x) \right\rvert dx \\
&\leqslant \frac{c - a}{b - a} \cdot M \int_b^a \left\lvert \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \right\rvert dx \qquad \text{với } M = \max_{x \in [a, b]} \lvert f'(x) \rvert \\
&= -\frac{c - a}{b - a} \cdot M \int_b^a \left[ \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \right] dx \qquad \text{do } \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \leqslant 0 \\
&= -\left[ \frac{c - b}{b - a} \cdot \frac{b^2 - a^2}{2} + \frac{ab - ac}{b - a} \cdot (b - a) \right] \frac{c - a}{b - a} \cdot M \\
&= \frac{(b - c)(b - a)}{2} \cdot \frac{c - a}{b - a} \cdot M = \frac{(c - a)(b - c)}{2} \cdot M \leqslant \frac{(b - a)^2}{8} \cdot M.
\end{aligned}
$$

Do đó

$$
\left\lvert \int_a^c f(t)\, dt \right\rvert \leqslant \frac{(b - a)^2}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert \qquad \forall c \in [a, b].
$$

Vậy

$$
\max_{x \in [a, b]} \int_a^x f(t)\, dt \leqslant \frac{(b - a)^2}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert.
$$

</details>

<details markdown="1">
<summary>Bài 4</summary>

Theo giả thiết, $$OA = x$$ ($$\geqslant 0$$), $$OB = 4x$$. Ta có

$$
4x = \frac{OB}{OC} = \tan(\widehat{OCA} + \theta) = \frac{\tan \widehat{OCA} + \tan \theta}{1 - \tan \widehat{OCA} \cdot \tan \theta} = \frac{x + \tan \theta}{1 - x \tan \theta}.
$$

Vậy $$\tan \theta = \dfrac{3x}{1 + 4x^2}$$.

Góc $$\theta$$ lớn nhất khi $$\tan \theta$$ lớn nhất. Ta đi tìm $$x$$ sao cho $$\tan \theta$$ đạt giá trị lớn nhất.

Đặt $$f(x) = \dfrac{3x}{1 + 4x^2}$$, ta có $$f'(x) = \dfrac{3(1 - 4x^2)}{(1 + 4x^2)^2}$$. Do đó $$f'(x) = 0$$ khi và chỉ khi $$x = \dfrac{1}{2}$$. Ta dễ thấy $$f'(x) > 0$$ khi $$0 \leqslant x < \dfrac{1}{2}$$ và $$f'(x) < 0$$ khi $$x > \dfrac{1}{2}$$.

Vậy hàm số $$f$$ đạt giá trị lớn nhất tại $$x = \dfrac{1}{2}$$. Vị trí của hai vận động viên trên đường đua để góc nhìn $$\theta$$ lớn nhất được cho bởi $$OA = \dfrac{1}{2}$$ (km) và $$OB = 2$$ (km).

</details>

<details markdown="1">
<summary>Bài 5</summary>

**1.** Từ giả thiết, $$f'$$ dương nên $$f$$ tăng trên $$[0, +\infty)$$; do đó $$f(x) \geqslant f(0) = 0$$ với mọi $$x \geqslant 0$$.

Vì

$$
\lim_{x \to +\infty} \frac{1}{f'(x)(1 + x^2 + f(x))} = +\infty,
$$

nên tồn tại $$x_0 > 0$$ sao cho

$$
\frac{1}{f'(x)(1 + x^2 + f(x))} \geqslant 1 \quad \text{với mọi } x \geqslant x_0.
$$

Suy ra $$f'(x) \leqslant \dfrac{1}{1 + x^2 + f(x)} \leqslant \dfrac{1}{1 + x^2}$$ với mọi $$x \geqslant x_0$$.

Có $$f(x) - f(x_0) = \displaystyle\int_{x_0}^x f'(t)\, dt \leqslant \int_{x_0}^x \frac{dt}{1 + t^2} = \arctan x - \arctan x_0$$ với mọi $$x \geqslant x_0$$.

Do đó $$f(x) \leqslant \dfrac{\pi}{2} - \arctan x_0 + f(x_0)$$ với mọi $$x \geqslant x_0$$. Vậy $$f$$ bị chặn trên.

**2.** Xét hàm số $$g(x) = \arctan x$$ (bị chặn trên). Ta có $$g(0) = 0$$ và $$g'(x) = \dfrac{1}{1 + x^2} > 0$$ trên $$[0, +\infty)$$. Ngoài ra,

$$
\lim_{x \to +\infty} \frac{1}{g'(x)(1 + x^2 + g(x))} = \lim_{x \to +\infty} \frac{1 + x^2}{1 + x^2 + \arctan x} = 1.
$$

Giới hạn này hữu hạn, nên $$g(x) = \arctan x$$ là một ví dụ cho ý 2.

**3. Cách 1.** Xét hàm số $$f(x) = \arctan(x^2 + x)$$. Ta có $$f(0) = 0$$ và $$f'(x) = \dfrac{2x + 1}{1 + (x^2 + x)^2} > 0$$ trên $$[0, +\infty)$$. Ngoài ra,

$$
\lim_{x \to +\infty} \frac{1}{f'(x)(1 + x^2 + f(x))} = \lim_{x \to +\infty} \frac{1 + (x^2 + x)^2}{(2x + 1)\bigl(1 + x^2 + \arctan(x^2 + x)\bigr)} = +\infty.
$$

**3. Cách 2.** Xét hàm số $$f(x) = 1 - e^{-x}$$. Ta có $$f(0) = 0$$ và $$f'(x) = e^{-x} > 0$$ trên $$[0, +\infty)$$. Ngoài ra,

$$
\lim_{x \to +\infty} \frac{1}{f'(x)(1 + x^2 + f(x))} = \lim_{x \to +\infty} \frac{e^x}{2 + x^2 - \dfrac{1}{e^x}} = +\infty.
$$

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 26, Quảng Bình, năm 2018, phần Đề thi chính thức và Hướng dẫn giải, Giải tích Bảng A. Hình minh họa của Bài 4 được vẽ lại. Các ví dụ của Bài 5 được xếp lại theo đúng ý của đề bài.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article figure.thtt-fig img{max-width:100%;height:auto}
</style>

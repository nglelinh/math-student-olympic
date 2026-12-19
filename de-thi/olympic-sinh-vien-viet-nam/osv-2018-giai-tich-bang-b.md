---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2018, Giải tích Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2018-giai-tich-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2018, Giải tích Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 26, Quảng Bình, năm 2018 &middot; Đề thi chính thức &middot; Giải tích, Bảng B &middot; 5 bài &middot; 180 phút
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Giải tích Bảng B gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu. Các bài 1, 4 và 5 trùng với đề Giải tích Bảng A.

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
**Bài 2.** Cho hàm số

$$
f(x) =
\begin{cases}
x^2 \sin \dfrac{1}{x} & \text{nếu } x \ne 0, \\
0 & \text{nếu } x = 0.
\end{cases}
$$

1. Tính $$f'(x)$$ nếu $$x \ne 0$$.

2. Tính $$f'(0)$$.

3. Hàm $$f$$ có đạo hàm cấp hai tại điểm $$x = 0$$ hay không?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Giả sử $$f : [0, 1] \to \mathbb{R}$$ là một hàm số liên tục sao cho

$$
\int_0^1 f(x)\, dx = \int_0^1 x f(x)\, dx.
$$

Chứng minh rằng tồn tại số thực $$c \in (0, 1)$$ sao cho

$$
f(c) = 2018 \int_0^c f(x)\, dx.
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

**1.** Khi $$x \ne 0$$, ta có $$f(x) = x^2 \sin \dfrac{1}{x}$$ và

$$
f'(x) = 2x \sin \frac{1}{x} - \cos \frac{1}{x}.
$$

**2.** Xét giới hạn

$$
\lim_{x \to 0} \frac{f(x) - f(0)}{x - 0} = \lim_{x \to 0} x \sin \frac{1}{x}.
$$

Vì $$x \to 0$$ và $$\sin \dfrac{1}{x}$$ bị chặn (bởi 1) nên $$\lim_{x \to 0} x \sin \dfrac{1}{x} = 0$$. Vậy $$f'(0) = 0$$.

**3.** Xét giới hạn

$$
\lim_{x \to 0} \frac{f'(x) - f'(0)}{x - 0} = \lim_{x \to 0} g(x), \qquad \text{với } g(x) = 2 \sin \frac{1}{x} - \frac{1}{x} \cos \frac{1}{x}.
$$

Chọn dãy $$x_n = \dfrac{1}{2n\pi} \to 0$$ khi $$n \to +\infty$$. Ta có

$$
\lim_{n \to +\infty} g(x_n) = \lim_{n \to +\infty} \bigl( 2 \sin(2n\pi) - 2n\pi \cos(2n\pi) \bigr) = \lim_{n \to +\infty} (-2n\pi) = -\infty.
$$

(Cũng có thể chọn dãy $$y_n = \dfrac{1}{(2n + 1)\pi} \to 0$$ khi $$n \to +\infty$$. Ta có $$\lim_{n \to +\infty} g(y_n) = \lim_{n \to +\infty} (2n + 1)\pi = +\infty$$.)

Do đó $$g(x)$$ không có giới hạn (hữu hạn) khi $$x \to 0$$; vì thế hàm $$f$$ không có đạo hàm cấp hai tại $$x = 0$$.

</details>

<details markdown="1">
<summary>Bài 3</summary>

**Cách 1.**

- Đặt $$F(x) = x \displaystyle\int_0^x f(t)\, dt - \int_0^x t f(t)\, dt$$, ta có hàm $$F$$ khả vi trên $$[0, 1]$$ với $$F(0) = F(1) = 0$$. Theo định lý Rolle, tồn tại $$x_0 \in (0, 1)$$ sao cho $$F'(x_0) = 0$$, tức là $$\displaystyle\int_0^{x_0} f(t)\, dt = 0$$.
- Đặt $$G(x) = e^{-2018 x} \displaystyle\int_0^x f(t)\, dt$$, ta có hàm $$G$$ khả vi trên $$[0, 1]$$ với $$G(0) = G(x_0) = 0$$. Vẫn theo định lý Rolle, tồn tại $$c \in (0, x_0)$$ sao cho $$G'(c) = 0$$. Từ đây ta được $$f(c) = 2018 \displaystyle\int_0^c f(t)\, dt$$.

**Cách 2.**

- Đặt $$F(x) = \displaystyle\int_0^x f(t)\, dt$$, ta có $$F'(x) = f(x)$$ và

$$
\int_0^x F(t)\, dt = x F(x) - \int_0^x t f(t)\, dt = x \int_0^x f(t)\, dt - \int_0^x t f(t)\, dt.
$$

Do đó $$\displaystyle\int_0^1 F(t)\, dt = 0$$. Theo định lý giá trị trung bình cho tích phân, tồn tại $$x_0 \in (0, 1)$$ sao cho $$F(x_0) = 0$$ hay $$\displaystyle\int_0^{x_0} f(t)\, dt = 0$$.
- Đặt $$G(x) = e^{-2018 x} \displaystyle\int_0^x f(t)\, dt$$, ta có hàm $$G$$ khả vi trên $$[0, 1]$$ với $$G(0) = G(x_0) = 0$$. Theo định lý Rolle, tồn tại $$c \in (0, x_0)$$ sao cho $$G'(c) = 0$$. Từ đó $$f(c) = 2018 \displaystyle\int_0^c f(t)\, dt$$.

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

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 26, Quảng Bình, năm 2018, phần Đề thi chính thức và Hướng dẫn giải, Giải tích Bảng B. Hình minh họa của Bài 4 được vẽ lại. Các ví dụ của Bài 5 được xếp lại theo đúng ý của đề bài.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article figure.thtt-fig img{max-width:100%;height:auto}
</style>

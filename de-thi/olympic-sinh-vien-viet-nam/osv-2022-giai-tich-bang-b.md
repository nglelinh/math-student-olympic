---
layout: page
title: "Olympic Toán sinh viên Việt Nam 2022, Giải tích Bảng B"
lang: vi
permalink: /de-thi/olympic-sinh-vien-viet-nam/osv-2022-giai-tich-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Olympic Toán Sinh viên Việt Nam</a> / <strong>2022, Giải tích Bảng B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 28, năm 2022 &middot; Đề thi chính thức &middot; Giải tích, Bảng B &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi Giải tích Bảng B gồm 5 bài. Dưới đây là đề bài và hướng dẫn giải của cả 5 bài theo kỷ yếu.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** Cho $$(u_n)_{n=1}^{\infty}$$ là dãy số được xác định bởi

$$
u_n = \sum_{k=1}^{n} \frac{1}{k!} = \frac{1}{1!} + \cdots + \frac{1}{n!} \qquad \forall n \geqslant 1.
$$

(a) Tìm tất cả các số nguyên dương $$n$$ sao cho $$u_n > 3/2$$.

(b) Chứng minh rằng dãy số $$(u_n)_{n=1}^{\infty}$$ hội tụ.

</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là hàm số được xác định bởi công thức

$$
f(x) =
\begin{cases}
\sin^2 x & \text{nếu } x \in \mathbb{Q}, \\
-\sin^2 x & \text{nếu } x \notin \mathbb{Q}.
\end{cases}
$$

(a) Chứng minh rằng hàm $$f$$ liên tục tại $$0$$.

(b) Hàm $$f$$ có khả vi tại $$0$$ không?

(c) Tìm tất cả các điểm mà ở đó hàm $$f$$ khả vi.
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** Cho $$f : \mathbb{R} \to \mathbb{R}$$ là một hàm số thuộc lớp $$C^2(\mathbb{R})$$ và có $$\lim_{x \to +\infty} f(x) = 0$$.

(a) Chứng minh rằng tồn tại một dãy số $$(x_n)_{n=1}^{\infty}$$ dần ra $$+\infty$$ sao cho

$$
\lim_{n \to +\infty} f'(x_n) = 0.
$$

(b) Chứng minh rằng nếu $$f''$$ bị chặn trên $$\mathbb{R}$$ thì

$$
\lim_{x \to +\infty} f'(x) = 0.
$$

</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** Trong hình vẽ bên cạnh, cho bờ tường $$Cy$$ và mặt đất $$Cx$$. Một giá đỡ $$MNP$$ hình tam giác cân có đáy $$NP$$ dài $$p$$ mét và có chiều cao $$h$$ mét. Giá đỡ được đặt cách bờ tường $$q$$ mét.

Người ta thiết kế một cái thang $$AB$$ tựa lên giá đỡ sao cho đầu $$A$$ của thang tiếp xúc bờ tường còn đầu $$B$$ của thang chạm mặt đất. Coi thang $$AB$$ như một đoạn thẳng (độ dày không đáng kể) và các khoảng cách $$p, q, h$$ là dương.

Hãy xác định chiều dài ngắn nhất có thể có của thang $$AB$$ thỏa mãn tất cả các yêu cầu trên.

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2022-gt-thang.svg' | relative_url }}" alt="Bài 4: thang AB tựa lên giá đỡ tam giác MNP, đầu A chạm bờ tường Cy, đầu B chạm mặt đất Cx">
  <figcaption>Bài 4: thang $AB$ tựa lên giá đỡ $MNP$; đầu $A$ chạm bờ tường $Cy$, đầu $B$ chạm mặt đất $Cx$; $NP = p$, $PC = q$ và chiều cao của giá đỡ bằng $h$.</figcaption>
</figure>
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** Gọi $$\mathcal{F}$$ là lớp tất cả các hàm $$f : [-1, 1] \to [0, +\infty)$$ sao cho $$f(-1) = f(1) = 1$$ và

$$
\lvert f(x) - f(y) \rvert \leqslant 2022 \lvert x - y \rvert
$$

với mọi $$x, y \in [-1, 1]$$.

(a) Chứng minh rằng nếu $$f \in \mathcal{F}$$ thì $$f$$ liên tục.

(b) Chứng minh rằng nếu $$f \in \mathcal{F}$$ thì

$$
\int_{-1}^{1} f(x)\,dx \geqslant \frac{1}{2022}.
$$

</div>

## Hướng dẫn giải

<details markdown="1">
<summary>Bài 1</summary>

**(a)** Tìm tất cả các số nguyên dương $$n$$ sao cho $$u_n > 3/2$$.

1. Dãy $$(u_n)$$ đơn điệu tăng. Từ định nghĩa,

$$
u_{n+1} = \frac{1}{1!} + \cdots + \frac{1}{n!} + \frac{1}{(n+1)!} > \frac{1}{1!} + \cdots + \frac{1}{n!} = u_n
$$

với mọi $$n \geqslant 1$$. Vậy $$u_{n+1} > u_n$$ với mọi $$n \geqslant 1$$.

2. $$u_n > 3/2$$ khi và chỉ khi $$n \geqslant 3$$. Do

$$
u_2 = 1 + \frac{1}{2} = \frac{3}{2}
$$

nên từ tính đơn điệu của $$(u_n)$$ ta suy ra $$u_n > 3/2$$ khi và chỉ khi $$n \geqslant 3$$.

**(b)** Chứng minh rằng dãy số $$(u_n)_{n=1}^{\infty}$$ hội tụ.

1. Dãy $$(u_n)$$ bị chặn trên. Sử dụng đánh giá $$n! \geqslant n(n-1)$$ để thấy

$$
u_n = \frac{1}{1!} + \cdots + \frac{1}{n!} \leqslant 1 + \frac{1}{1 \times 2} + \cdots + \frac{1}{(n-1) \times n} < 2
$$

với mọi $$n \geqslant 2$$.

2. Dãy $$(u_n)$$ đơn điệu tăng và bị chặn trên nên hội tụ.

</details>

<details markdown="1">
<summary>Bài 2</summary>

**(a)** Chứng minh $$f$$ liên tục tại $$0$$.

1. Với mọi $$x$$ ta luôn có

$$
0 \leqslant \lvert f(x) \rvert = \sin^2 x \leqslant x^2.
$$

Do đó theo nguyên lý kẹp thì $$\lim_{x \to 0} f(x) = 0$$.

2. Ở bước trên ta đã có $$\lim_{x \to 0} f(x) = 0$$. Nhưng $$0 \in \mathbb{Q}$$ nên $$f(0) = \sin^2 0 = 0$$. Vậy $$f$$ liên tục tại $$0$$.

**(b)** Hàm $$f$$ có khả vi tại $$0$$ không?

1. Ta khảo sát giới hạn

$$
\lim_{x \to 0} \frac{f(0 + x) - f(0)}{x} = \lim_{x \to 0} \frac{f(x)}{x}.
$$

2. Với $$x \ne 0$$ thì $$0 \leqslant \lvert f(x)/x \rvert \leqslant \lvert x \rvert$$. Vậy

$$
\lim_{x \to 0} \frac{f(x)}{x} = 0.
$$

Từ đó hàm $$f$$ khả vi tại $$0$$ và $$f'(0) = 0$$.

**(c)** Tìm tất cả các điểm mà ở đó hàm $$f$$ khả vi.

1. Hàm $$f$$ không khả vi tại $$x \ne k\pi$$ với $$k \in \mathbb{Z}$$. Nhận xét: nếu $$x \ne k\pi$$ với $$k \in \mathbb{Z}$$ thì $$\sin x \ne 0$$. Có 2 trường hợp xảy ra.

Nếu $$x \in \mathbb{Q}$$. Trong trường hợp này $$f(x) = \sin^2 x$$. Lấy một dãy các điểm $$x_n \notin \mathbb{Q}$$ sao cho $$x_n \to x$$. Từ tính liên tục của hàm $$\sin$$ ta thấy

$$
\lim_{n \to \infty} f(x_n) = \lim_{n \to \infty} \bigl(-\sin^2 x_n\bigr) = -\sin^2 x \ne \sin^2 x = f(x).
$$

Nếu $$x \notin \mathbb{Q}$$. Trong trường hợp này $$f(x) = -\sin^2 x$$. Lấy một dãy các điểm $$x_n \in \mathbb{Q}$$ sao cho $$x_n \to x$$. Từ tính liên tục của hàm $$\sin$$ ta thấy

$$
\lim_{n \to \infty} f(x_n) = \lim_{n \to \infty} \sin^2 x_n = \sin^2 x \ne -\sin^2 x = f(x).
$$

Trong cả hai trường hợp, $$f$$ không liên tục tại $$x$$, nên $$f$$ không khả vi tại $$x$$.

2. Hàm $$f$$ khả vi tại $$k\pi$$ với $$k \in \mathbb{Z}$$. Chú ý rằng $$f(k\pi) = 0$$ với mọi $$k \in \mathbb{Z}$$. Do

$$
\frac{f(k\pi + x) - f(k\pi)}{x} = \frac{f(x)}{x},
$$

lý luận như ý (b) ta thấy tại các điểm $$k\pi$$ với $$k \in \mathbb{Z}$$ thì $$f$$ khả vi với $$f'(k\pi) = 0$$.

Vậy $$f$$ khả vi đúng tại các điểm $$k\pi$$, $$k \in \mathbb{Z}$$.

</details>

<details markdown="1">
<summary>Bài 3</summary>

**(a)** Chứng minh rằng tồn tại dãy số $$(x_n)_{n=1}^{\infty}$$ dần ra $$+\infty$$ sao cho $$f'(x_n) \to 0$$.

1. Sử dụng công thức giá trị trung bình trên các đoạn $$[n, n+1]$$ ta thu được

$$
f'(x_n) = f(n+1) - f(n)
$$

với $$x_n \in (n, n+1)$$ nào đó.

2. Dãy $$(x_n)_n$$ xác định như ở bước trên tiến ra $$+\infty$$. Hơn nữa do $$\lim_{x \to +\infty} f(x) = 0$$ nên

$$
\lim_{n \to +\infty} f'(x_n) = 0.
$$

**(b)** Chứng minh rằng nếu $$f''$$ bị chặn trên $$\mathbb{R}$$ thì $$\lim_{x \to +\infty} f'(x) = 0$$.

1. Từ công thức khai triển Taylor ta có

$$
f(x + h) = f(x) + f'(x)\, h + \frac{f''(x + \theta h)}{2}\, h^2
$$

với $$x, h > 0$$ và $$\theta \in (0, 1)$$ phụ thuộc vào $$x$$ và $$h$$. Do $$f''$$ bị chặn nên tồn tại $$M > 0$$ sao cho $$\lvert f''(x) \rvert \leqslant M$$ với mọi $$x > 0$$. Khi đó từ công thức khai triển trên

$$
\lvert f'(x) \rvert \leqslant \frac{\lvert f(x+h) - f(x) \rvert}{h} + \frac{Mh}{2}.
$$

2. Do $$\lim_{x \to +\infty} f(x) = 0$$ nên với mỗi $$\varepsilon > 0$$ tùy ý tồn tại $$x_0 > 0$$ sao cho

$$
\lvert f(x) \rvert < \frac{\varepsilon}{2} \qquad \forall x \geqslant x_0.
$$

Do đó

$$
\lvert f'(x) \rvert \leqslant \frac{\varepsilon}{h} + \frac{Mh}{2} \qquad \forall x \geqslant x_0.
$$

Đến đây ta lấy

$$
h = \sqrt{\frac{2\varepsilon}{M}}
$$

để thu được

$$
\lvert f'(x) \rvert \leqslant \sqrt{2\varepsilon M} \qquad \forall x \geqslant x_0.
$$

Do $$\varepsilon > 0$$ tùy ý nên $$\lim_{x \to +\infty} f'(x) = 0$$.

</details>

<details markdown="1">
<summary>Bài 4</summary>

Xác định chiều dài ngắn nhất có thể có của thang $$AB$$.

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2022-gt-thang-loi-giai.svg' | relative_url }}" alt="Hình trong lời giải Bài 4: điểm D là chân đường cao hạ từ M xuống NP, x là khoảng cách từ B đến D">
  <figcaption>Hình trong hướng dẫn giải: $D$ là chân đường cao hạ từ $M$ xuống $NP$, và $BD = x$.</figcaption>
</figure>

1. Đặt bài toán. Đặt $$BD = x$$ mét với $$x \geqslant p/2$$. Khi đó

$$
BM = \sqrt{x^2 + h^2}.
$$

Vì $$\triangle BDM \sim \triangle BCA$$ ta suy ra

$$
MA = \frac{DC}{DB} \times MB = \frac{p/2 + q}{x}\, \sqrt{x^2 + h^2}.
$$

Vậy

$$
AB = MA + MB = \sqrt{x^2 + h^2}\, \frac{x + p/2 + q}{x} =: f(x).
$$

2. Khảo sát hàm $$f$$ trên $$[p/2, \infty)$$. Tính toán để thu được

$$
f'(x) = \frac{2x^3 - (p + 2q)h^2}{2x^2 \sqrt{x^2 + h^2}}.
$$

Do đó $$f'(x) = 0$$ tại duy nhất

$$
x = \left( \left( \frac{p}{2} + q \right) h^2 \right)^{1/3} =: x_0.
$$

3. Kết luận độ dài ngắn nhất của thang $$AB$$. Có 2 trường hợp xảy ra.

Trường hợp $$4(p + 2q)h^2 \leqslant p^3$$: khi đó $$x_0 \leqslant p/2$$, hàm $$f$$ đồng biến trên $$[p/2, \infty)$$ và vị trí thang $$AB$$ cần tìm là khi $$B \equiv N$$, tức là khi thang tựa trên giá đỡ. Lúc này chiều dài của thang $$AB$$ là

$$
(p + q) \sqrt{1 + \left( \frac{2h}{p} \right)^2}.
$$

Trường hợp $$4(p + 2q)h^2 > p^3$$: khi đó $$x_0 > p/2$$, hàm $$f$$ nghịch biến trên $$[p/2, x_0]$$ và đồng biến trên $$[x_0, \infty)$$, và vị trí thang $$AB$$ cần tìm là khi $$BN = x_0 - p/2$$. Lúc này chiều dài của thang $$AB$$ là

$$
\left( x_0 + \frac{p}{2} + q \right) \sqrt{1 + \left( \frac{h}{x_0} \right)^2}.
$$

</details>

<details markdown="1">
<summary>Bài 5</summary>

**(a)** Chứng minh rằng nếu $$f \in \mathcal{F}$$ thì $$f$$ liên tục.

Lấy $$x \in [-1, 1]$$ và $$\varepsilon > 0$$ bất kỳ. Ta chứng minh tồn tại $$\delta > 0$$ (có thể phụ thuộc vào $$x$$ và $$\varepsilon$$) sao cho $$\lvert f(x) - f(y) \rvert < \varepsilon$$ với mọi $$y \in [-1, 1]$$ thỏa mãn $$\lvert x - y \rvert < \delta$$. Thật vậy ta lấy

$$
\delta = \frac{\varepsilon}{2022}.
$$

Khi đó với $$y \in [-1, 1]$$ bất kỳ thỏa mãn $$\lvert x - y \rvert < \delta$$ ta sẽ có

$$
\lvert f(x) - f(y) \rvert \leqslant 2022 \lvert x - y \rvert < 2022\, \delta = \varepsilon.
$$

**(b)** Chứng minh rằng nếu $$f \in \mathcal{F}$$ thì $$\displaystyle\int_{-1}^{1} f(x)\,dx \geqslant \dfrac{1}{2022}$$.

1. Chứng minh $$f(x) \geqslant \max\bigl(1 + 2022(\lvert x \rvert - 1),\, 0\bigr)$$ với mọi $$x \in [-1, 1]$$. Rõ ràng

$$
\max\bigl(1 + 2022(\lvert x \rvert - 1),\, 0\bigr) = 0 \qquad \forall x \in \left[ -\frac{2021}{2022},\, \frac{2021}{2022} \right].
$$

Với $$-1 \leqslant x < -\dfrac{2021}{2022}$$ ta có

$$
f(x) \geqslant f(-1) - \lvert f(x) - f(-1) \rvert \geqslant 1 - 2022 \lvert x + 1 \rvert = 1 + 2022(\lvert x \rvert - 1).
$$

Với $$\dfrac{2021}{2022} < x \leqslant 1$$ ta có

$$
f(x) \geqslant f(1) - \lvert f(x) - f(1) \rvert \geqslant 1 - 2022 \lvert x - 1 \rvert = 1 + 2022(\lvert x \rvert - 1).
$$

2. Tính tích phân $$\displaystyle\int_{-1}^{1} f(x)\,dx$$. Do $$f \geqslant 0$$ trên $$[-1, 1]$$ nên

$$
\begin{aligned}
\int_{-1}^{1} f(x)\,dx
&\geqslant \int_{-1}^{-\frac{2021}{2022}} \bigl( 1 - 2022(x + 1) \bigr)\, dx + \int_{\frac{2021}{2022}}^{1} \bigl( 1 + 2022(x - 1) \bigr)\, dx \\
&= \frac{1}{2022}.
\end{aligned}
$$

</details>

<p class="mp-credit">Nguồn: Kỷ yếu Kỳ thi Olympic Toán học Sinh viên - Học sinh lần thứ 28, năm 2022, phần Đề thi chính thức và Hướng dẫn giải, Giải tích Bảng B. Một số bước lập luận trong hướng dẫn giải của kỷ yếu đã được viết rõ hơn.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

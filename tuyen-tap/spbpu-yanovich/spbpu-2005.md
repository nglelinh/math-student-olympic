---
layout: page
title: "Olympic Toán sinh viên SPbPU năm 2005"
lang: vi
permalink: /tuyen-tap/spbpu-yanovich/spbpu-2005/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPbPU 2005</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Mục 1.2 &middot; 6 bài, kèm lời giải
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề Olympic Toán sinh viên SPbPU năm 2005 gồm 6 bài toán (từ 5 đến 15 điểm) về dãy truy hồi, tích phân suy rộng, giá trị riêng của tích hai ma trận, đạo hàm cấp hai của hàm bị chặn và bất đẳng thức Wirtinger.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1** *(5 điểm)*. Dãy số $$x_n$$ được xác định bởi hệ thức truy hồi

$$
x_{n+1} = \left(1 - \frac{1}{n}\right)x_n + \frac{1}{n}x_{n-1} \quad (n \in \mathbb{N}), \qquad x_0 = a,\; x_1 = b \quad (a, b \in \mathbb{R}).
$$

Chứng minh rằng $$\displaystyle\lim_{n \to \infty} x_n$$ tồn tại và tìm giới hạn đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2** *(5 điểm)*. Có tồn tại hay không một hàm số $$f(x)$$ liên tục, không âm và không bị chặn trên nửa khoảng $$[0, +\infty)$$ sao cho tích phân suy rộng

$$
\int_{0}^{+\infty} f(x)\, dx
$$

hội tụ?
</div>

<div class="textbook-statement" markdown="1">
**Bài 3** *(5 điểm)*. Cho dãy số $$x_n \to 0$$. Tìm giới hạn của dãy

$$
z_n = \frac{x_1}{(n + 1)^2} + \frac{x_2}{n^2} + \cdots + \frac{x_{n-1}}{3^2} + \frac{x_n}{2^2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4** *(10 điểm)*. Cho $$A$$ và $$B$$ là hai ma trận vuông cùng cấp bất kỳ. Chứng minh rằng các giá trị riêng của $$AB$$ và $$BA$$ trùng nhau.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5** *(10 điểm)*. Cho hàm số $$f(x)$$ khả vi hai lần và bị chặn trên toàn bộ trục thực $$\mathbb{R}$$. Chứng minh rằng tồn tại điểm $$x_0$$ sao cho $$f''(x_0) = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6** *(15 điểm)*. Cho $$f \in C^1[0, \pi]$$ thỏa mãn $$f(0) = f(\pi) = 0$$. Chứng minh bất đẳng thức

$$
\int_{0}^{\pi} f^2(x)\, dx \leqslant \int_{0}^{\pi} \big(f'(x)\big)^2\, dx.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

Từ hệ thức truy hồi ta có

$$
x_{n+1} - x_n = -\frac{1}{n}(x_n - x_{n-1}) = \frac{(-1)^n}{n!}(x_1 - x_0) = \frac{(-1)^n}{n!}(b - a).
$$

Cộng các đẳng thức theo $$k$$ từ $$0$$ đến $$n$$:

$$
x_{n+1} - x_0 = \sum_{k=0}^{n} (x_{k+1} - x_k) = (b - a)\sum_{k=0}^{n} \frac{(-1)^k}{k!}.
$$

Cho $$n \to \infty$$, ta được

$$
\lim_{n \to \infty} x_n = a + (b - a)\sum_{k=0}^{\infty} \frac{(-1)^k}{k!} = a + \frac{b - a}{e}.
$$
</details>

<details markdown="1">
<summary>Bài 2</summary>

**Có tồn tại.** Ta xây dựng hàm $$f(x)$$ như sau: đặt $$f(x) = 0$$ bên ngoài các đoạn $$\left[n - \dfrac{1}{n^3},\; n + \dfrac{1}{n^3}\right]$$ ($$n = 2, 3, \ldots$$), đặt $$f(n) = n$$ tại các điểm nguyên $$n = 2, 3, \ldots$$, và cho $$f(x)$$ biến thiên tuyến tính (giữ tính liên tục) trên mỗi đoạn $$\left[n - \dfrac{1}{n^3},\; n\right]$$ và $$\left[n,\; n + \dfrac{1}{n^3}\right]$$.

Khi đó $$f$$ liên tục, không âm, không bị chặn (vì $$f(n) = n \to +\infty$$), còn tích phân suy rộng của $$f$$ chính là tổng diện tích các tam giác:

$$
\int_{0}^{+\infty} f(x)\, dx = \sum_{n=2}^{\infty} \frac{1}{2}\cdot\frac{2}{n^3}\cdot n = \sum_{n=2}^{\infty} \frac{1}{n^2} < +\infty.
$$
</details>

<details markdown="1">
<summary>Bài 3</summary>

Với mọi $$\varepsilon > 0$$, tồn tại chỉ số $$k$$ sao cho $$\lvert x_n \rvert < \varepsilon$$ với mọi $$n > k$$. Cố định $$k$$ như vậy, ta đánh giá với $$n > k$$:

$$
\lvert z_n \rvert \leqslant \sum_{i=1}^{k} \frac{\lvert x_i \rvert}{(n - i + 2)^2} + \sum_{i=k+1}^{n} \frac{\lvert x_i \rvert}{(n - i + 2)^2} \leqslant \sum_{i=1}^{k} \frac{\lvert x_i \rvert}{(n - i + 2)^2} + \varepsilon A,
$$

trong đó $$A = \displaystyle\sum_{i=2}^{\infty} \frac{1}{i^2}$$ là tổng của một chuỗi hội tụ. Với $$k$$ cố định, chọn $$n$$ đủ lớn sao cho tổng hữu hạn đầu tiên nhỏ hơn $$\varepsilon$$. Khi đó

$$
\lvert z_n \rvert < \varepsilon(1 + A)
$$

với mọi $$n$$ đủ lớn. Vì $$\varepsilon > 0$$ tùy ý, suy ra $$\displaystyle\lim_{n \to \infty} z_n = 0$$.

*Nhận xét.* Có thể giải nhanh hơn bằng định lý Toeplitz–Schur về phép biến đổi chính quy với ma trận

$$
c_{n,k} = \begin{cases} \dfrac{1}{(n + 2 - k)^2}, & k \leqslant n, \\[4pt] 0, & k > n. \end{cases}
$$

Ta có $$\displaystyle\sum_{k=1}^{\infty} \lvert c_{n,k} \rvert \leqslant \sum_{i=2}^{\infty} \frac{1}{i^2}$$ với mọi $$n$$ và $$\displaystyle\lim_{n \to \infty} c_{n,k} = 0$$ với mọi $$k$$ cố định; do $$x_n \to 0$$ nên áp dụng định lý Toeplitz–Schur thu được ngay $$z_n \to 0$$.
</details>

<details markdown="1">
<summary>Bài 4</summary>

Trước hết xét trường hợp có ít nhất một trong hai ma trận không suy biến, giả sử là $$A$$. Khi đó $$AB$$ và $$BA$$ đồng dạng với nhau vì

$$
AB = A(BA)A^{-1},
$$

do đó đa thức đặc trưng của chúng trùng nhau: $$\det(AB - \lambda I) = \det(BA - \lambda I)$$, suy ra các giá trị riêng trùng nhau.

Bây giờ giả sử cả hai ma trận đều suy biến. Chọn dãy số thực $$s_n \to 0$$ sao cho với mọi $$n \in \mathbb{N}$$, $$s_n$$ không trùng với bất kỳ giá trị riêng nào của $$A$$. Xét dãy ma trận $$A_n = A - s_n I$$. Mỗi ma trận $$A_n$$ đều khả nghịch và $$A_n \to A$$ khi $$n \to \infty$$. Theo kết quả đã chứng minh ở trên,

$$
\det(A_n B - \lambda I) = \det(B A_n - \lambda I).
$$

Cho $$n \to \infty$$, do tính liên tục của định thức ta lại thu được $$\det(AB - \lambda I) = \det(BA - \lambda I)$$, nên các giá trị riêng của $$AB$$ và $$BA$$ trùng nhau.
</details>

<details markdown="1">
<summary>Bài 5</summary>

Từ sự tồn tại của $$f''(x)$$ trên $$(-\infty, +\infty)$$ suy ra $$f$$ và $$f'$$ liên tục trên toàn trục thực. Nếu $$f'(x) \equiv 0$$ thì kết luận hiển nhiên.

Giả sử $$f'(x)$$ không đồng nhất bằng $$0$$. Ta chứng minh $$f'(x)$$ không thể là hàm đơn điệu. Thật vậy, giả sử phản chứng rằng $$f'(x)$$ đơn điệu tăng (trường hợp đơn điệu giảm chứng minh tương tự). Khi đó tồn tại $$x'$$ và hằng số $$A$$ sao cho hoặc $$f'(x) \geqslant A > 0$$ với mọi $$x \geqslant x'$$, hoặc $$f'(x) \leqslant A < 0$$ với mọi $$x \leqslant x'$$.

- Trong trường hợp đầu, lấy tích phân ta có $$f(x) \geqslant Ax + B$$ với $$x \geqslant x'$$, dẫn đến $$\lim_{x \to +\infty} f(x) = +\infty$$.
- Trong trường hợp sau, lấy tích phân ta có $$f(x) \leqslant Ax + B$$ với $$x \leqslant x'$$ (với $$A < 0$$), nên $$\lim_{x \to -\infty} f(x) = +\infty$$.

Cả hai đều mâu thuẫn với giả thiết $$f$$ bị chặn trên $$\mathbb{R}$$. Vậy $$f'$$ không đơn điệu. Do $$f'$$ liên tục, tồn tại hai điểm $$x_1 < x_2$$ sao cho $$f'(x_1) = f'(x_2)$$. Áp dụng định lý Rolle cho $$f'$$ trên $$[x_1, x_2]$$, ta tìm được $$x_0 \in (x_1, x_2)$$ sao cho $$f''(x_0) = 0$$.
</details>

<details markdown="1">
<summary>Bài 6</summary>

Bất đẳng thức suy ra ngay từ đồng nhất thức sau:

$$
\int_{0}^{\pi} \Big(\big(f'(x)\big)^2 - f^2(x)\Big)\, dx = \int_{0}^{\pi} \big(f'(x) - f(x)\cot x\big)^2\, dx.
$$

Để chứng minh đồng nhất thức này, ta chỉ cần chỉ ra rằng

$$
2\int_{0}^{\pi} f(x)f'(x)\cot x\, dx = \int_{0}^{\pi} f^2(x)(1 + \cot^2 x)\, dx = \int_{0}^{\pi} \frac{f^2(x)}{\sin^2 x}\, dx.
$$

Hiểu các tích phân trên theo nghĩa tích phân suy rộng, chúng đều hội tụ vì theo công thức Taylor tại hai đầu mút (với $$f(0) = f(\pi) = 0$$):

$$
f(x) = f'(0)\,x + o(x) \quad (x \to 0^+), \qquad f(x) = f'(\pi)(x - \pi) + o(x - \pi) \quad (x \to \pi^-).
$$

Do đó $$\lim_{x \to 0^+} f^2(x)\cot x = 0$$ và $$\lim_{x \to \pi^-} f^2(x)\cot x = 0$$. Tích phân từng phần tích phân cuối cùng, ta thu được

$$
\int_{0}^{\pi} \frac{f^2(x)}{\sin^2 x}\, dx = -\int_{0}^{\pi} f^2(x)\, d(\cot x) = \lim_{x \to 0^+}\big(f^2(x)\cot x\big) - \lim_{x \to \pi^-}\big(f^2(x)\cot x\big) + 2\int_{0}^{\pi} f(x)f'(x)\cot x\, dx = 2\int_{0}^{\pi} f(x)f'(x)\cot x\, dx.
$$

Điều phải chứng minh suy ra trực tiếp.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-2004/' | relative_url }}">&larr; SPbPU 2004</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-2006/' | relative_url }}">SPbPU 2006 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Nguồn: Э. А. Янович, <em>Задачи студенческих математических олимпиад</em>, СПбГПУ, 2009, Mục 1.2 (tr. 13–17). Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

---
layout: page
title: "IMC 1995, ngày thi thứ nhất (Plovdiv)"
lang: vi
permalink: /de-thi/imc/imc-1995-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1995, ngày 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) lần thứ 2 &middot; Plovdiv, Bulgaria, 1995 &middot; Ngày thi thứ nhất &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ nhất (IMC lần thứ 2, Plovdiv, Bulgaria, năm 1995) gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** *(10 điểm)* Cho $$X$$ là một ma trận không suy biến với các cột $$X_1, X_2, \ldots, X_n$$. Gọi $$Y$$ là ma trận với các cột $$X_2, X_3, \ldots, X_n, 0$$. Chứng minh rằng các ma trận $$A = YX^{-1}$$ và $$B = X^{-1}Y$$ có hạng $$n - 1$$ và chỉ có các giá trị riêng bằng $$0$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** *(15 điểm)* Cho $$f$$ là một hàm liên tục trên $$[0, 1]$$ sao cho với mọi $$x \in [0, 1]$$ ta có

$$
\int_x^1 f(t)\,dt \geqslant \frac{1 - x^2}{2}.
$$

Chứng minh rằng

$$
\int_0^1 f^2(t)\,dt \geqslant \frac{1}{3}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** *(15 điểm)* Cho $$f$$ là hàm có đạo hàm cấp hai liên tục trên $$(0, +\infty)$$ sao cho $$\lim_{x \to 0^+} f'(x) = -\infty$$ và $$\lim_{x \to 0^+} f''(x) = +\infty$$. Chứng minh rằng

$$
\lim_{x \to 0^+} \frac{f(x)}{f'(x)} = 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** *(15 điểm)* Cho $$F : (1, \infty) \to \mathbb{R}$$ là hàm xác định bởi

$$
F(x) := \int_x^{x^2} \frac{dt}{\ln t}.
$$

Chứng minh rằng $$F$$ là đơn ánh và tìm miền giá trị (tức là tập các giá trị) của $$F$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** *(20 điểm)* Cho $$A$$ và $$B$$ là các ma trận thực cỡ $$n \times n$$. Giả sử tồn tại $$n + 1$$ số thực phân biệt $$t_1, t_2, \ldots, t_{n+1}$$ sao cho các ma trận

$$
C_i = A + t_i B, \qquad i = 1, 2, \ldots, n + 1,
$$

là lũy linh (tức là $$C_i^n = 0$$).

Chứng minh rằng cả $$A$$ và $$B$$ đều là ma trận lũy linh.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** *(25 điểm)* Cho $$p > 1$$. Chứng minh rằng tồn tại một hằng số $$K_p > 0$$ sao cho với mọi $$x, y \in \mathbb{R}$$ thỏa mãn $$\lvert x \rvert^p + \lvert y \rvert^p = 2$$, ta có

$$
(x - y)^2 \leqslant K_p \bigl(4 - (x + y)^2\bigr).
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

Đặt $$J = (a_{ij})$$ là ma trận cỡ $$n \times n$$ xác định bởi $$a_{ij} = 1$$ nếu $$i = j + 1$$ và $$a_{ij} = 0$$ trong các trường hợp còn lại. Hạng của $$J$$ là $$n - 1$$ và tất cả các giá trị riêng của nó đều bằng $$0$$. Hơn nữa, $$Y = XJ$$, suy ra

$$
A = YX^{-1} = XJX^{-1}, \qquad B = X^{-1}Y = J.
$$

Do đó cả $$A$$ và $$B$$ đều có hạng $$n - 1$$ và chỉ có các giá trị riêng bằng $$0$$.

</details>

<details markdown="1">
<summary>Bài 2</summary>

Từ bất đẳng thức

$$
0 \leqslant \int_0^1 (f(x) - x)^2\,dx = \int_0^1 f^2(x)\,dx - 2 \int_0^1 x f(x)\,dx + \int_0^1 x^2\,dx
$$

ta thu được

$$
\int_0^1 f^2(x)\,dx \geqslant 2 \int_0^1 x f(x)\,dx - \int_0^1 x^2\,dx = 2 \int_0^1 x f(x)\,dx - \frac{1}{3}.
$$

Từ giả thiết, lấy tích phân theo $$x$$ trên $$[0, 1]$$ và đổi thứ tự lấy tích phân, ta có

$$
\int_0^1 \int_x^1 f(t)\,dt\,dx \geqslant \int_0^1 \frac{1 - x^2}{2}\,dx,
$$

hay tương đương

$$
\int_0^1 t f(t)\,dt \geqslant \frac{1}{3}.
$$

Thay vào bất đẳng thức trên ta được $$\int_0^1 f^2(x)\,dx \geqslant \frac{2}{3} - \frac{1}{3} = \frac{1}{3}$$. Điều này hoàn tất chứng minh.

</details>

<details markdown="1">
<summary>Bài 3</summary>

Vì $$f'(x) \to -\infty$$ và $$f''(x) \to +\infty$$ khi $$x \to 0^+$$, nên tồn tại một khoảng $$(0, r)$$ sao cho $$f'(x) < 0$$ và $$f''(x) > 0$$ với mọi $$x \in (0, r)$$. Do đó $$f$$ nghịch biến và $$f'$$ đồng biến trên $$(0, r)$$. Theo định lý giá trị trung bình, với mọi $$0 < x < x_0 < r$$ tồn tại $$\xi \in (x, x_0)$$ sao cho

$$
f(x) - f(x_0) = f'(\xi)(x - x_0) > 0.
$$

Vì $$f'$$ đồng biến nên $$f'(x) < f'(\xi) < 0$$, suy ra

$$
x - x_0 < \frac{f'(\xi)}{f'(x)}(x - x_0) = \frac{f(x) - f(x_0)}{f'(x)} < 0.
$$

Lấy giới hạn khi $$x \to 0^+$$ (chú ý rằng $$\lim_{x \to 0^+} \frac{f(x_0)}{f'(x)} = 0$$), ta nhận được

$$
-x_0 \leqslant \liminf_{x \to 0^+} \frac{f(x)}{f'(x)} \leqslant \limsup_{x \to 0^+} \frac{f(x)}{f'(x)} \leqslant 0.
$$

Vì điều này đúng với mọi $$x_0 \in (0, r)$$, ta suy ra giới hạn $$\lim_{x \to 0^+} \frac{f(x)}{f'(x)}$$ tồn tại và bằng $$0$$.

</details>

<details markdown="1">
<summary>Bài 4</summary>

Từ định nghĩa, với mọi $$x > 1$$ ta có

$$
F'(x) = \frac{2x}{\ln(x^2)} - \frac{1}{\ln x} = \frac{x - 1}{\ln x} > 0.
$$

Do đó $$F$$ tăng ngặt trên $$(1, \infty)$$, suy ra $$F$$ là đơn ánh.

Hơn nữa,

$$
F(x) \geqslant (x^2 - x) \min\left\{\frac{1}{\ln t} : x \leqslant t \leqslant x^2\right\} = \frac{x^2 - x}{\ln(x^2)} \longrightarrow +\infty
$$

khi $$x \to +\infty$$. Do tính liên tục và tăng ngặt của $$F$$, miền giá trị của $$F$$ là khoảng $$(F(1^+), \infty)$$.

Để tính $$F(1^+)$$, ta đổi biến $$t = e^v$$ trong định nghĩa của $$F$$:

$$
F(x) = \int_{\ln x}^{2\ln x} \frac{e^v}{v}\,dv.
$$

Suy ra

$$
F(x) < e^{2\ln x} \int_{\ln x}^{2\ln x} \frac{1}{v}\,dv = x^2 \ln 2,
$$

và tương tự $$F(x) > x \ln 2$$. Do đó $$F(1^+) = \ln 2$$, và miền giá trị của $$F$$ là $$(\ln 2, \infty)$$.

</details>

<details markdown="1">
<summary>Bài 5</summary>

Ta khai triển

$$
(A + tB)^n = A^n + tP_1 + t^2 P_2 + \cdots + t^{n-1} P_{n-1} + t^n B^n
$$

với một số ma trận $$P_1, P_2, \ldots, P_{n-1}$$ không phụ thuộc vào $$t$$.

Gọi $$a, p_1, p_2, \ldots, p_{n-1}, b$$ lần lượt là các phần tử ở vị trí $$(i, j)$$ của các ma trận tương ứng $$A^n, P_1, P_2, \ldots, P_{n-1}, B^n$$. Khi đó đa thức

$$
bt^n + p_{n-1} t^{n-1} + \cdots + p_2 t^2 + p_1 t + a
$$

có ít nhất $$n + 1$$ nghiệm phân biệt $$t_1, t_2, \ldots, t_{n+1}$$. Vì bậc của đa thức không vượt quá $$n$$, nên tất cả các hệ số của nó phải bằng $$0$$. Điều này đúng với mọi cặp chỉ số $$(i, j)$$, do đó $$A^n = 0$$, $$B^n = 0$$ (và $$P_k = 0$$ với mọi $$k$$). Vậy cả $$A$$ và $$B$$ đều là ma trận lũy linh.

</details>

<details markdown="1">
<summary>Bài 6</summary>

Lấy $$0 < \delta < 1$$. Trước hết ta chứng minh rằng tồn tại $$K_{p,\delta} > 0$$ sao cho

$$
f(x, y) = \frac{(x - y)^2}{4 - (x + y)^2} \leqslant K_{p,\delta}
$$

với mọi $$(x, y) \in D_\delta = \{(x, y) : \lvert x - y \rvert \geqslant \delta,\ \lvert x \rvert^p + \lvert y \rvert^p = 2\}$$.

Vì $$D_\delta$$ là tập compact, nên chỉ cần chứng minh $$f$$ liên tục trên $$D_\delta$$, tức là mẫu số của $$f$$ khác $$0$$ trên $$D_\delta$$. Giả sử ngược lại rằng $$4 - (x + y)^2 = 0$$. Khi đó $$\lvert x + y \rvert = 2$$ và $$\left\lvert \frac{x + y}{2} \right\rvert^p = 1$$. Vì $$p > 1$$, hàm $$g(t) = \lvert t \rvert^p$$ là lồi ngặt, tức là

$$
\left\lvert \frac{x + y}{2} \right\rvert^p < \frac{\lvert x \rvert^p + \lvert y \rvert^p}{2}
$$

mỗi khi $$x \neq y$$. Do đó với $$(x, y) \in D_\delta$$ ta có

$$
\left\lvert \frac{x + y}{2} \right\rvert^p < \frac{\lvert x \rvert^p + \lvert y \rvert^p}{2} = 1 = \left\lvert \frac{x + y}{2} \right\rvert^p,
$$

mâu thuẫn.

Nếu $$x$$ và $$y$$ trái dấu thì $$(x, y) \in D_\delta$$ với mọi $$0 < \delta < 1$$, vì khi đó $$\lvert x - y \rvert \geqslant \max\{\lvert x \rvert, \lvert y \rvert\} \geqslant 1 > \delta$$. Do đó, không mất tính tổng quát, ta chỉ cần xét trường hợp $$x > 0$$, $$y > 0$$ và $$x^p + y^p = 2$$. Đặt $$x = 1 + t$$. Khi đó

$$
\begin{aligned}
y &= (2 - x^p)^{1/p} = \bigl(2 - (1 + t)^p\bigr)^{1/p} \\
  &= \left(2 - \left(1 + pt + \frac{p(p-1)}{2} t^2 + o(t^2)\right)\right)^{1/p} \\
  &= \left(1 - pt - \frac{p(p-1)}{2} t^2 + o(t^2)\right)^{1/p} \\
  &= 1 + \frac{1}{p}\left(-pt - \frac{p(p-1)}{2} t^2 + o(t^2)\right) + \frac{1}{2p}\left(\frac{1}{p} - 1\right)(-pt + o(t))^2 + o(t^2) \\
  &= 1 - t - \frac{p - 1}{2} t^2 + o(t^2) - \frac{p - 1}{2} t^2 + o(t^2) \\
  &= 1 - t - (p - 1)t^2 + o(t^2).
\end{aligned}
$$

Ta có

$$
(x - y)^2 = (2t + o(t))^2 = 4t^2 + o(t^2)
$$

và

$$
4 - (x + y)^2 = 4 - \bigl(2 - (p - 1)t^2 + o(t^2)\bigr)^2 = 4 - 4 + 4(p - 1)t^2 + o(t^2) = 4(p - 1)t^2 + o(t^2).
$$

Vì vậy tồn tại $$\delta_p > 0$$ sao cho nếu $$\lvert t \rvert < \delta_p$$ thì $$(x - y)^2 < 5t^2$$ và $$4 - (x + y)^2 > 3(p - 1)t^2$$. Khi đó

$$
(x - y)^2 < 5t^2 = \frac{5}{3(p - 1)} \cdot 3(p - 1)t^2 < \frac{5}{3(p - 1)}\bigl(4 - (x + y)^2\bigr) \tag{*}
$$

với $$\lvert x - 1 \rvert < \delta_p$$. Do tính đối xứng, bất đẳng thức trên cũng đúng khi $$\lvert y - 1 \rvert < \delta_p$$.

Để hoàn tất chứng minh, chỉ cần chỉ ra rằng $$\lvert x - y \rvert \geqslant 2\delta_p$$ mỗi khi $$\lvert x - 1 \rvert \geqslant \delta_p$$, $$\lvert y - 1 \rvert \geqslant \delta_p$$ và $$x^p + y^p = 2$$ (khi đó ta chọn $$K_p = \max\left\{\frac{5}{3(p - 1)}, K_{p, \min\{2\delta_p, 1/2\}}\right\}$$). Thật vậy, vì $$x^p + y^p = 2$$ nên $$\max\{x, y\} \geqslant 1$$. Không mất tính tổng quát giả sử $$x - 1 \geqslant \delta_p$$. Vì $$\left(\frac{x + y}{2}\right)^p \leqslant \frac{x^p + y^p}{2} = 1$$ nên ta có $$x + y \leqslant 2$$. Suy ra $$x - y = 2x - (x + y) \geqslant 2(x - 1) \geqslant 2\delta_p$$.

</details>
</article>

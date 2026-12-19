---
layout: page
title: "IMC 2017, ngày thi thứ hai (3/8/2017)"
lang: vi
permalink: /de-thi/imc/imc-2017-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2017, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) &middot; Ngày thi thứ hai, 3/8/2017 &middot; 5 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai gồm 5 bài, đánh số từ 6 đến 10. Dưới đây là đề bài và lời giải chính thức của cả 5 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 6.** Cho $$f : [0, +\infty) \to \mathbb{R}$$ là một hàm liên tục sao cho giới hạn $$\lim_{x \to +\infty} f(x) = L$$ tồn tại (có thể hữu hạn hoặc vô hạn). Chứng minh rằng

$$
\lim_{n \to \infty} \int_0^1 f(nx)\,dx = L.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 7.** Cho $$p(x)$$ là một đa thức khác hằng với hệ số thực. Với mỗi số nguyên dương $$n$$, đặt

$$
q_n(x) = (x + 1)^n p(x) + x^n p(x + 1).
$$

Chứng minh rằng chỉ có hữu hạn số nguyên dương $$n$$ sao cho tất cả các nghiệm của $$q_n(x)$$ đều là số thực.
</div>

<div class="textbook-statement" markdown="1">
**Bài 8.** Xác định dãy ma trận $$A_1, A_2, \ldots$$ bởi hệ thức truy hồi sau:

$$
A_1 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \qquad A_{n+1} = \begin{pmatrix} A_n & I_{2^n} \\ I_{2^n} & A_n \end{pmatrix} \quad (n = 1, 2, \ldots)
$$

trong đó $$I_m$$ là ma trận đơn vị cỡ $$m \times m$$.

Chứng minh rằng $$A_n$$ có $$n + 1$$ giá trị riêng nguyên phân biệt $$\lambda_0 < \lambda_1 < \cdots < \lambda_n$$ với bội tương ứng là $$\binom{n}{0}, \binom{n}{1}, \ldots, \binom{n}{n}$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 9.** Xác định dãy hàm khả vi liên tục $$f_1, f_2, \ldots : [0, 1) \to \mathbb{R}$$ bởi hệ thức truy hồi sau:

$$
f_1 = 1; \qquad f'_{n+1} = f_n f_{n+1} \text{ trên } (0, 1), \quad \text{và } f_{n+1}(0) = 1.
$$

Chứng minh rằng $$\lim_{n \to \infty} f_n(x)$$ tồn tại với mọi $$x \in [0, 1)$$ và xác định hàm giới hạn.
</div>

<div class="textbook-statement" markdown="1">
**Bài 10.** Cho $$K$$ là một tam giác đều trong mặt phẳng. Chứng minh rằng với mọi $$p > 0$$ tồn tại $$\varepsilon > 0$$ có tính chất sau: Nếu $$n$$ là một số nguyên dương và $$T_1, \ldots, T_n$$ là các tam giác không chồng lấn nhau nằm bên trong $$K$$, mỗi tam giác vị tự với $$K$$ theo một tỉ số âm, thỏa mãn

$$
\sum_{\ell=1}^{n} \operatorname{area}(T_\ell) > \operatorname{area}(K) - \varepsilon,
$$

thì

$$
\sum_{\ell=1}^{n} \operatorname{perimeter}(T_\ell) > p.
$$
</div>

## Lời giải

<details markdown="1">
<summary>Bài 6</summary>

*Người đề xuất: Alexandr Bolbot, Đại học Tổng hợp Novosibirsk.*

**Lời giải 1.** *Trường hợp 1:* $$L$$ hữu hạn. Lấy $$\varepsilon > 0$$ tùy ý. Ta xây dựng $$K \geqslant 0$$ sao cho $$\left\vert\int_0^1 f(nx)\,dx - L\right\vert < \varepsilon$$ với mọi $$n \geqslant K$$.

Vì $$\lim_{x \to +\infty} f(x) = L$$, tồn tại $$K_1 \geqslant 0$$ sao cho $$\vert f(x) - L\vert < \frac{\varepsilon}{2}$$ với mọi $$x \geqslant K_1$$. Do đó với $$n \geqslant K_1$$ ta có

$$
\begin{aligned}
\left\vert\int_0^1 f(nx)\,dx - L\right\vert &= \left\vert\frac{1}{n} \int_0^n f(x)\,dx - L\right\vert = \left\vert\frac{1}{n} \int_0^n (f - L)\right\vert \\
&\leqslant \frac{1}{n} \int_0^n \vert f - L\vert = \frac{1}{n} \left(\int_0^{K_1} \vert f - L\vert + \int_{K_1}^n \vert f - L\vert\right) \\
&< \frac{1}{n} \left(\int_0^{K_1} \vert f - L\vert + \int_{K_1}^n \frac{\varepsilon}{2}\right) \\
&= \frac{1}{n} \int_0^{K_1} \vert f - L\vert + \frac{n - K_1}{n} \cdot \frac{\varepsilon}{2} < \frac{1}{n} \int_0^{K_1} \vert f - L\vert + \frac{\varepsilon}{2}.
\end{aligned}
$$

Nếu $$n \geqslant K_2 = \frac{2}{\varepsilon} \int_0^{K_1} \vert f - L\vert$$ thì số hạng đầu tiên không vượt quá $$\frac{\varepsilon}{2}$$. Vậy với $$n \geqslant K := \max(K_1, K_2)$$ ta có

$$
\left\vert\int_0^1 f(nx)\,dx - L\right\vert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon.
$$

*Trường hợp 2:* $$L = +\infty$$. Lấy số thực $$M$$ tùy ý; ta cần tìm $$K \geqslant 0$$ sao cho $$\int_0^1 f(nx)\,dx > M$$ với mọi $$n \geqslant K$$.

Vì $$\lim_{x \to +\infty} f(x) = +\infty$$, tồn tại $$K_1 \geqslant 0$$ sao cho $$f(x) > M + 1$$ với mọi $$x \geqslant K_1$$. Do đó với $$n \geqslant K_1$$ ta có

$$
\begin{aligned}
\int_0^1 f(nx)\,dx &= \frac{1}{n} \int_0^n f(x)\,dx = \frac{1}{n} \left(\int_0^{K_1} f + \int_{K_1}^n f\right) \\
&> \frac{1}{n} \left(\int_0^{K_1} f + \int_{K_1}^n (M + 1)\right) = \frac{1}{n} \left(\int_0^{K_1} f - K_1(M + 1)\right) + M + 1.
\end{aligned}
$$

Nếu $$n \geqslant K_2 := \left\vert\int_0^{K_1} f - K_1(M + 1)\right\vert$$ thì số hạng đầu tiên lớn hơn hoặc bằng $$-1$$. Vậy với $$n \geqslant K := \max(K_1, K_2)$$ ta có $$\int_0^1 f(nx)\,dx > M$$.

*Trường hợp 3:* $$L = -\infty$$. Áp dụng Trường hợp 2 cho hàm $$-f$$.

**Lời giải 2.** Đặt $$F(x) = \int_0^x f$$. Với $$t > 0$$ ta có

$$
\int_0^1 f(tx)\,dx = \frac{F(t)}{t}.
$$

Vì $$\lim_{t \to \infty} t = \infty$$ ở mẫu và $$\lim_{t \to \infty} F'(t) = \lim_{t \to \infty} f(t) = L$$, quy tắc L'Hospital cho

$$
\lim_{t \to \infty} \frac{F(t)}{t} = \lim_{t \to \infty} \frac{F'(t)}{1} = \lim_{t \to \infty} \frac{f(t)}{1} = L.
$$

Suy ra $$\lim_{n \to \infty} \dfrac{F(n)}{n} = L$$.
</details>

<details markdown="1">
<summary>Bài 7</summary>

*Người đề xuất: Alexandr Bolbot, Đại học Tổng hợp Novosibirsk.*

**Lời giải.**

**Bổ đề.** Nếu $$f(x) = a_m x^m + \cdots + a_1 x + a_0$$ là đa thức với $$a_m \neq 0$$ và mọi nghiệm của $$f$$ đều thực, thì

$$
a_{m-1}^2 - 2a_m a_{m-2} \geqslant 0.
$$

*Chứng minh.* Gọi các nghiệm của $$f$$ là $$w_1, \ldots, w_m$$. Theo định lý Viète,

$$
\sum_{i=1}^{m} w_i = -\frac{a_{m-1}}{a_m}, \qquad \sum_{i < j} w_i w_j = \frac{a_{m-2}}{a_m},
$$

$$
0 \leqslant \sum_{i=1}^{m} w_i^2 = \left(\sum_{i=1}^{m} w_i\right)^2 - 2\sum_{i < j} w_i w_j = \left(\frac{a_{m-1}}{a_m}\right)^2 - 2\frac{a_{m-2}}{a_m} = \frac{a_{m-1}^2 - 2a_m a_{m-2}}{a_m^2}.
$$

Dựa vào Bổ đề, ta xét ba số hạng bậc cao nhất của $$q_n(x)$$. Đặt $$p(x) = ax^k + bx^{k-1} + cx^{k-2} + \cdots$$ (với $$a \neq 0$$) và $$q_n(x) = A_n x^{n+k} + B_n x^{n+k-1} + C_n x^{n+k-2} + \cdots$$; khi đó

$$
\begin{aligned}
q_n(x) &= (x + 1)^n p(x) + x^n p(x + 1) \\
&= \left(x^n + nx^{n-1} + \frac{n(n - 1)}{2} x^{n-2} + \cdots\right)(ax^k + bx^{k-1} + cx^{k-2} + \cdots) \\
&\quad + x^n \biggl(a\left(x^k + kx^{k-1} + \frac{k(k - 1)}{2} x^{k-2} + \cdots\right) + b\bigl(x^{k-1} + (k - 1)x^{k-2} + \cdots\bigr) + c(x^{k-2} + \cdots) + \cdots\biggr) \\
&= 2a \cdot x^{n+k} + \bigl((n + k)a + 2b\bigr)x^{n+k-1} + \left(\frac{n(n - 1) + k(k - 1)}{2} a + (n + k - 1)b + 2c\right)x^{n+k-2} + \cdots,
\end{aligned}
$$

nên

$$
A_n = 2a, \qquad B_n = (n + k)a + 2b, \qquad C_n = \frac{n(n - 1) + k(k - 1)}{2} a + (n + k - 1)b + 2c.
$$

Khi $$n \to \infty$$ ta có

$$
B_n^2 - 2A_n C_n = \bigl(na + O(1)\bigr)^2 - 2 \cdot 2a\left(\frac{n^2 a}{2} + O(n)\right) = -a^2 n^2 + O(n) \to -\infty,
$$

*(ghi chú: bản PDF gốc có lỗi đánh máy nhỏ ghi $$-an^2$$ thay vì $$-a^2 n^2$$, biểu thức này âm với mọi $$a \neq 0$$)*, nên $$B_n^2 - 2A_n C_n$$ sẽ âm khi $$n$$ đủ lớn, chứng tỏ $$q_n$$ không thể có toàn bộ nghiệm thực.
</details>

<details markdown="1">
<summary>Bài 8</summary>

*Người đề xuất: Snježana Majstorović, Đại học J. J. Strossmayer tại Osijek, Croatia.*

**Lời giải.** Với mỗi $$n \in \mathbb{N}$$, ma trận $$A_n$$ là ma trận đối xứng cỡ $$2^n \times 2^n$$ gồm các phần tử thuộc $$\{0, 1\}$$ với đường chéo chính toàn số $$0$$. Ta có thể viết

$$
A_n = I_{2^{n-1}} \otimes A_1 + A_{n-1} \otimes I_2, \tag{1}
$$

trong đó $$\otimes$$ là tích Kronecker trên không gian ma trận, được định nghĩa với $$B \in \mathbb{R}^{n \times p}$$ và $$C \in \mathbb{R}^{m \times s}$$ bất kỳ bởi

$$
B \otimes C := \begin{bmatrix}
b_{11} C & b_{12} C & \cdots & b_{1p} C \\
b_{21} C & b_{22} C & \cdots & b_{2p} C \\
\vdots & \vdots & \ddots & \vdots \\
b_{n1} C & b_{n2} C & \cdots & b_{np} C
\end{bmatrix}_{nm \times ps}.
$$

*(Ghi chú: bản PDF gốc có lỗi đánh máy nhỏ ghi $$b_{12}C$$ ở hàng cuối thay cho $$b_{n2}C$$.)*

**Bổ đề 1.** Nếu $$B \in \mathbb{R}^{n \times n}$$ có các giá trị riêng $$\lambda_i$$ ($$i = 1, \ldots, n$$) và $$C \in \mathbb{R}^{m \times m}$$ có các giá trị riêng $$\mu_j$$ ($$j = 1, \ldots, m$$), thì $$B \otimes C$$ có các giá trị riêng $$\lambda_i \mu_j$$ ($$i = 1, \ldots, n$$, $$j = 1, \ldots, m$$). Nếu $$B$$ và $$C$$ chéo hóa được thì $$B \otimes C$$ có các vectơ riêng $$y_i \otimes z_j$$, với $$(\lambda_i, y_i)$$ và $$(\mu_j, z_j)$$ là các cặp riêng của $$B$$ và $$C$$.

*Chứng minh.* Gọi $$(\lambda, y)$$ là một cặp riêng của $$B$$ và $$(\mu, z)$$ là một cặp riêng của $$C$$. Khi đó

$$
(B \otimes C)(y \otimes z) = By \otimes Cz = \lambda y \otimes \mu z = \lambda\mu(y \otimes z).
$$

Nếu lấy $$(\lambda, y)$$ là cặp riêng của $$A_1$$ và $$(\mu, z)$$ là cặp riêng của $$A_{n-1}$$, thì từ (1) và Bổ đề 1 ta được

$$
A_n(z \otimes y) = (I_{2^{n-1}} \otimes A_1 + A_{n-1} \otimes I_2)(z \otimes y) = (I_{2^{n-1}} \otimes A_1)(z \otimes y) + (A_{n-1} \otimes I_2)(z \otimes y) = (\lambda + \mu)(z \otimes y).
$$

Do đó toàn bộ phổ của $$A_n$$ thu được từ các giá trị riêng của $$A_{n-1}$$ và $$A_1$$ bằng cách cộng từng cặp giá trị riêng. Vì phổ của $$A_1$$ là $$\sigma(A_1) = \{-1, 1\}$$, ta có

$$
\begin{aligned}
\sigma(A_2) &= \{-1 + (-1), -1 + 1, 1 + (-1), 1 + 1\} = \{-2, 0^{(2)}, 2\}, \\
\sigma(A_3) &= \{-3, (-1)^{(3)}, 1^{(3)}, 3\}, \\
\sigma(A_4) &= \{-4, (-2)^{(4)}, 0^{(6)}, 2^{(4)}, 4\}.
\end{aligned}
$$

*(Ghi chú: bản PDF gốc ghi nhầm $$0^{(3)}$$ trong $$\sigma(A_4)$$ thay vì $$0^{(6)} = 0^{\binom{4}{2}}$$.)*

Theo quy nạp, $$A_n$$ có $$n + 1$$ giá trị riêng nguyên phân biệt $$-n, -n + 2, -n + 4, \ldots, n - 4, n - 2, n$$ với bội tương ứng là $$\binom{n}{0}, \binom{n}{1}, \binom{n}{2}, \ldots, \binom{n}{n}$$.
</details>

<details markdown="1">
<summary>Bài 9</summary>

*Người đề xuất: Tomáš Bárta, Đại học Charles, Praha.*

**Lời giải.** Trước hết, dãy $$f_n$$ xác định tốt và thỏa mãn

$$
f_{n+1}(x) = e^{\int_0^x f_n(t)\,dt}. \tag{2}
$$

Ánh xạ $$\Phi : C([0, 1)) \to C([0, 1))$$ cho bởi

$$
\Phi(g)(x) = e^{\int_0^x g(t)\,dt}
$$

là ánh xạ đơn điệu: nếu $$f < g$$ trên $$(0, 1)$$ thì

$$
\Phi(f)(x) = e^{\int_0^x f(t)\,dt} < e^{\int_0^x g(t)\,dt} = \Phi(g)(x)
$$

trên $$(0, 1)$$. Vì $$f_2(x) = e^{\int_0^x 1\,dt} = e^x > 1 = f_1(x)$$ trên $$(0, 1)$$, theo quy nạp ta có $$f_{n+1}(x) > f_n(x)$$ với mọi $$x \in (0, 1)$$, $$n \in \mathbb{N}$$. Hơn nữa, hàm $$f(x) = \dfrac{1}{1 - x}$$ là nghiệm duy nhất của $$f' = f^2$$, $$f(0) = 1$$, tức là điểm bất động duy nhất của $$\Phi$$ trong $$\{\phi \in C([0, 1)) : \phi(0) = 1\}$$. Vì $$f_1 < f$$ trên $$(0, 1)$$, theo quy nạp ta có $$f_{n+1} = \Phi(f_n) < \Phi(f) = f$$ với mọi $$n \in \mathbb{N}$$. Do đó với mọi $$x \in (0, 1)$$, dãy $$f_n(x)$$ tăng và bị chặn nên tồn tại giới hạn hữu hạn.

Ký hiệu giới hạn đó là $$g(x)$$. Ta chứng minh $$g(x) = f(x) = \dfrac{1}{1 - x}$$. Rõ ràng $$g(0) = \lim f_n(0) = 1$$. Từ $$f_1 \equiv 1$$ và (2), ta có $$f_n > 0$$ trên $$[0, 1)$$ với mọi $$n \in \mathbb{N}$$, nên (lại theo (2)) hàm $$f_{n+1}$$ đồng biến. Do $$f_n, f_{n+1}$$ dương và đồng biến nên $$f'_{n+1} = f_n f_{n+1}$$ cũng đồng biến, suy ra $$f_{n+1}$$ là hàm lồi. Giới hạn từng điểm của một dãy hàm lồi là hàm lồi, vì khi cho $$n \to \infty$$ trong

$$
f_n\bigl(\lambda x + (1 - \lambda)y\bigr) \leqslant \lambda f_n(x) + (1 - \lambda)f_n(y)
$$

ta được

$$
g\bigl(\lambda x + (1 - \lambda)y\bigr) \leqslant \lambda g(x) + (1 - \lambda)g(y)
$$

với mọi $$x, y \in [0, 1)$$ và $$\lambda \in (0, 1)$$. Do đó $$g$$ lồi, suy ra liên tục trên $$(0, 1)$$. Ngoài ra $$g$$ liên tục tại $$0$$ vì $$1 \equiv f_1 \leqslant g \leqslant f$$ và $$\lim_{x \to 0^+} f(x) = 1$$. Theo định lý Dini, dãy $$f_n \to g$$ hội tụ đều trên $$[0, 1 - \varepsilon]$$ với mỗi $$\varepsilon \in (0, 1)$$ (một dãy đơn điệu hội tụ tới một hàm liên tục trên đoạn compact). Ta chứng minh $$\Phi$$ liên tục và do đó $$f_n$$ phải hội tụ về một điểm bất động của $$\Phi$$.

Thật vậy, xét không gian $$C([0, 1 - \varepsilon])$$ với $$\varepsilon \in (0, 1)$$ cố định và chuẩn supremum $$\|\cdot\|$$ trên $$[0, 1 - \varepsilon]$$. Với hàm $$h$$ cố định và $$\|\phi - h\| < \delta$$ ta có

$$
\sup_{x \in [0, 1 - \varepsilon]} \vert\Phi(h)(x) - \Phi(\phi)(x)\vert = \sup_{x \in [0, 1 - \varepsilon]} e^{\int_0^x h(t)\,dt} \left\vert1 - e^{\int_0^x (\phi(t) - h(t))\,dt}\right\vert \leqslant C(e^\delta - 1) < 2C\delta
$$

khi $$\delta > 0$$ đủ nhỏ. Do đó $$\Phi$$ liên tục trên $$C([0, 1 - \varepsilon])$$. Giả sử phản chứng $$\Phi(g) \neq g$$. Khi đó tồn tại $$\eta > 0$$ và $$x_0 \in [0, 1 - \varepsilon]$$ sao cho $$\vert\Phi(g)(x_0) - g(x_0)\vert > \eta$$. Chọn $$\delta > 0$$ sao cho $$\|\Phi(\phi) - \Phi(g)\| < \frac{1}{3}\eta$$ mỗi khi $$\|\phi - g\| < \delta$$. Lấy $$n_0$$ đủ lớn để $$\|f_n - g\| < \min\{\delta, \frac{1}{3}\eta\}$$ với mọi $$n \geqslant n_0$$. Khi đó $$\|f_{n+1} - \Phi(g)\| = \|\Phi(f_n) - \Phi(g)\| < \frac{1}{3}\eta$$. Mặt khác,

$$
\vert f_{n+1}(x_0) - \Phi(g)(x_0)\vert \geqslant \vert\Phi(g)(x_0) - g(x_0)\vert - \vert g(x_0) - f_{n+1}(x_0)\vert > \eta - \frac{1}{3}\eta = \frac{2}{3}\eta,
$$

mâu thuẫn. Vậy $$\Phi(g) = g$$.

Vì $$f$$ là điểm bất động duy nhất của $$\Phi$$ trong $$\{\phi \in C([0, 1 - \varepsilon]) : \phi(0) = 1\}$$, ta có $$g = f$$ trên $$[0, 1 - \varepsilon]$$. Do $$\varepsilon \in (0, 1)$$ tùy ý, ta kết luận $$\lim_{n \to \infty} f_n(x) = \dfrac{1}{1 - x}$$ với mọi $$x \in [0, 1)$$.
</details>

<details markdown="1">
<summary>Bài 10</summary>

*Người đề xuất: Fedor Malyshev, Viện Toán Steklov, và Ilya Bogdanov, MIPT, Moskva.*

**Lời giải.** Với $$\varepsilon > 0$$ tùy ý, ta thiết lập một cận dưới cho tổng chu vi tiến tới $$+\infty$$ khi $$\varepsilon \to 0^+$$; điều này giải quyết bài toán.

Quay và co giãn hình vẽ sao cho một cạnh của $$K$$ là đoạn thẳng nối $$(0, 0)$$ và $$(0, 1)$$, rồi kéo giãn theo phương ngang sao cho hình chiếu của $$K$$ lên trục $$x$$ là $$[0, 1]$$. Rõ ràng ta có thể thay chu vi bằng tổng độ dài hình chiếu lên trục $$x$$ hoặc trục $$y$$, do đó ta được phép thực hiện mọi phép biến đổi afin.

Gọi $$f_i(a)$$ là độ dài giao của đường thẳng $$\{x = a\}$$ với $$T_i$$ và đặt $$f(a) = \sum_i f_i(a)$$. Khi đó $$f$$ tăng từng khúc với các bước nhảy giảm, $$f(a) \leqslant 1 - a$$, và

$$
\int_0^1 f(x)\,dx \geqslant \frac{1}{2} - \varepsilon.
$$

Gọi $$d_1, \ldots, d_N$$ là độ lớn các bước nhảy giảm của $$f$$. Mỗi bước nhảy bằng tổng độ dài cạnh của một số tam giác $$T_i$$ và mỗi $$T_i$$ đóng góp vào một trong các $$d_j$$; do đó ta đánh giá tổng các bước nhảy của $$f$$.

Tại các điểm khả vi của $$f$$, ta có $$f'(a) \geqslant f(a)/a$$; điều này suy ra từ $$f'_i(a) \geqslant f_i(a)/a$$ sau khi lấy tổng. Thật vậy, nếu $$f_i = 0$$ thì bất đẳng thức hiển nhiên; nếu $$f_i \neq 0$$ thì $$f'_i = 1$$ và bất đẳng thức trở thành $$f_i(a) \leqslant a$$, rõ ràng đúng theo định nghĩa.

Chọn số nguyên $$m = \lfloor 1/(8\varepsilon) \rfloor$$ (với $$\varepsilon$$ đủ nhỏ). Khi đó với mọi $$k = 0, 1, \ldots, \lfloor(m - 1)/2\rfloor$$, trong phần của $$K$$ bị cắt bởi dải $$k/m \leqslant x \leqslant (k + 1)/m$$, diện tích bị phủ bởi các tam giác nhỏ $$T_i$$ không nhỏ hơn $$1/(2m) - \varepsilon \geqslant 1/(4m)$$. Do đó

$$
\int_{k/m}^{(k+1)/m} f'(x)\,dx \geqslant \int_{k/m}^{(k+1)/m} \frac{f(x)\,dx}{x} \geqslant \frac{m}{k + 1} \int_{k/m}^{(k+1)/m} f(x)\,dx \geqslant \frac{m}{k + 1} \cdot \frac{1}{4m} = \frac{1}{4(k + 1)}.
$$

Suy ra

$$
\int_0^{1/2} f'(x)\,dx \geqslant \frac{1}{4}\left(\frac{1}{1} + \frac{1}{2} + \cdots + \frac{1}{\lfloor(m - 1)/2\rfloor}\right).
$$

Vế phải tiến tới vô cùng khi $$\varepsilon \to 0^+$$. Mặt khác, vế trái bằng

$$
f(1/2) + \sum_{x_i < 1/2} d_i;
$$

do đó $$\sum_i d_i$$ cũng tiến tới vô cùng.
</details>

<p class="mp-credit">Nguồn: IMC 2017, Blagoevgrad, Bulgaria, Day 2, August 3, 2017, Questions và Solutions, trang lưu trữ của IMC: imc-math.org.uk. Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

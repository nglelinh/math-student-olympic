---
layout: page
title: "IMC 1995, ngày thi thứ hai (Plovdiv)"
lang: vi
permalink: /de-thi/imc/imc-1995-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/de-thi/' | relative_url }}">Đề thi</a> / <a href="{{ '/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1995, ngày 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Olympic Toán Sinh viên Quốc tế (IMC) lần thứ 2 &middot; Plovdiv, Bulgaria, 1995 &middot; Ngày thi thứ hai &middot; 6 bài
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Đề thi ngày thứ hai (IMC lần thứ 2, Plovdiv, Bulgaria, năm 1995) gồm 6 bài, đánh số từ 1 đến 6. Dưới đây là đề bài và lời giải chính thức của cả 6 bài.

## Đề thi

<div class="textbook-statement" markdown="1">
**Bài 1.** *(10 điểm)* Cho $$A$$ là ma trận thực cỡ $$3 \times 3$$ sao cho các vectơ $$Au$$ và $$u$$ trực giao với mọi vectơ cột $$u \in \mathbb{R}^3$$. Chứng minh rằng:

a) $$A^\top = -A$$, trong đó $$A^\top$$ là ma trận chuyển vị của $$A$$;

b) tồn tại một vectơ $$v \in \mathbb{R}^3$$ sao cho $$Au = v \times u$$ với mọi $$u \in \mathbb{R}^3$$, trong đó $$v \times u$$ là tích có hướng trong $$\mathbb{R}^3$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 2.** *(15 điểm)* Cho $$\{b_n\}_{n=0}^\infty$$ là dãy số thực dương thỏa mãn $$b_0 = 1$$ và

$$
b_n = 2 + \sqrt{b_{n-1}} - 2\sqrt{1 + \sqrt{b_{n-1}}}.
$$

Tính tổng

$$
\sum_{n=1}^\infty b_n 2^n.
$$
</div>

<div class="textbook-statement" markdown="1">
**Bài 3.** *(15 điểm)* Giả sử tất cả các nghiệm của đa thức bậc $$n$$ là $$P(z)$$ với hệ số phức đều nằm trên đường tròn đơn vị trong mặt phẳng phức. Chứng minh rằng tất cả các nghiệm của đa thức

$$
2zP'(z) - nP(z)
$$

cũng nằm trên cùng đường tròn đó.
</div>

<div class="textbook-statement" markdown="1">
**Bài 4.** *(15 điểm)*

a) Chứng minh rằng với mọi $$\varepsilon > 0$$, tồn tại một số nguyên dương $$n$$ và các số thực $$\lambda_1, \ldots, \lambda_n$$ sao cho

$$
\max_{x \in [-1, 1]} \left\lvert x - \sum_{k=1}^n \lambda_k x^{2k+1} \right\rvert < \varepsilon.
$$

b) Chứng minh rằng với mọi hàm lẻ liên tục $$f$$ trên $$[-1, 1]$$ và với mọi $$\varepsilon > 0$$, tồn tại một số nguyên dương $$n$$ và các số thực $$\mu_1, \ldots, \mu_n$$ sao cho

$$
\max_{x \in [-1, 1]} \left\lvert f(x) - \sum_{k=1}^n \mu_k x^{2k+1} \right\rvert < \varepsilon.
$$

Nhắc lại rằng $$f$$ là hàm lẻ nghĩa là $$f(x) = -f(-x)$$ với mọi $$x \in [-1, 1]$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 5.** *(10 + 15 điểm)*

a) Chứng minh rằng mọi hàm có dạng

$$
f(x) = \frac{a_0}{2} + \cos x + \sum_{n=2}^N a_n \cos(nx)
$$

với $$\lvert a_0 \rvert < 1$$ đều nhận cả giá trị dương lẫn giá trị âm trong chu kỳ $$[0, 2\pi)$$.

b) Chứng minh rằng hàm

$$
F(x) = \sum_{n=1}^{100} \cos\bigl(n^{3/2} x\bigr)
$$

có ít nhất $$40$$ nghiệm trong khoảng $$(0, 1000)$$.
</div>

<div class="textbook-statement" markdown="1">
**Bài 6.** *(20 điểm)* Giả sử $$\{f_n\}_{n=1}^\infty$$ là một dãy hàm liên tục trên đoạn $$[0, 1]$$ sao cho

$$
\int_0^1 f_m(x) f_n(x)\,dx = \begin{cases} 1 & \text{nếu } n = m, \\ 0 & \text{nếu } n \neq m, \end{cases}
$$

và

$$
\sup\{\lvert f_n(x) \rvert : x \in [0, 1] \text{ và } n = 1, 2, \ldots\} < +\infty.
$$

Chứng minh rằng không tồn tại dãy con $$\{f_{n_k}\}$$ của $$\{f_n\}$$ sao cho $$\lim_{k \to \infty} f_{n_k}(x)$$ tồn tại với mọi $$x \in [0, 1]$$.
</div>

## Lời giải

<details markdown="1">
<summary>Bài 1</summary>

a) Đặt $$A = (a_{ij})$$, $$u = (u_1, u_2, u_3)^\top$$. Nếu áp dụng điều kiện trực giao

$$
(Au, u) = 0 \tag{1}
$$

với $$u_i = \delta_{ik}$$, ta được $$a_{kk} = 0$$. Nếu áp dụng (1) với $$u_i = \delta_{ik} + \delta_{im}$$, ta được

$$
a_{kk} + a_{km} + a_{mk} + a_{mm} = 0,
$$

suy ra $$a_{km} = -a_{mk}$$. Do đó $$A^\top = -A$$.

b) Đặt $$v_1 = -a_{23}$$, $$v_2 = a_{13}$$, $$v_3 = -a_{12}$$. Khi đó

$$
Au = (v_2 u_3 - v_3 u_2,\ v_3 u_1 - v_1 u_3,\ v_1 u_2 - v_2 u_1)^\top = v \times u.
$$

</details>

<details markdown="1">
<summary>Bài 2</summary>

Đặt $$a_n = 1 + \sqrt{b_n}$$ với $$n \geqslant 0$$. Khi đó $$a_n > 1$$, $$a_0 = 2$$ và

$$
a_n = 1 + \sqrt{1 + a_{n-1} - 2\sqrt{a_{n-1}}} = \sqrt{a_{n-1}},
$$

do đó $$a_n = 2^{2^{-n}}$$. Suy ra

$$
\begin{aligned}
\sum_{n=1}^N b_n 2^n &= \sum_{n=1}^N (a_n - 1)^2 2^n = \sum_{n=1}^N \bigl[a_n^2 2^n - a_n 2^{n+1} + 2^n\bigr] \\
&= \sum_{n=1}^N \bigl[(a_{n-1} - 1) 2^n - (a_n - 1) 2^{n+1}\bigr] \\
&= (a_0 - 1) 2^1 - (a_N - 1) 2^{N+1} = 2 - 2\,\frac{2^{2^{-N}} - 1}{2^{-N}}.
\end{aligned}
$$

Đặt $$x = 2^{-N}$$. Khi $$N \to \infty$$ thì $$x \to 0$$, nên

$$
\sum_{n=1}^\infty b_n 2^n = \lim_{N \to \infty} \left(2 - 2\,\frac{2^{2^{-N}} - 1}{2^{-N}}\right) = \lim_{x \to 0} \left(2 - 2\,\frac{2^x - 1}{x}\right) = 2 - 2\ln 2.
$$

</details>

<details markdown="1">
<summary>Bài 3</summary>

Không mất tính tổng quát, ta chỉ cần xét đa thức có hệ số cao nhất bằng $$1$$. Giả sử

$$
P(z) = (z - \alpha_1)(z - \alpha_2) \cdots (z - \alpha_n)
$$

với $$\lvert \alpha_j \rvert = 1$$ (các số phức $$\alpha_1, \alpha_2, \ldots, \alpha_n$$ có thể trùng nhau).

Đặt $$\widetilde{P}(z) \equiv 2zP'(z) - nP(z)$$. Ta có

$$
\begin{aligned}
\widetilde{P}(z) &= (z + \alpha_1)(z - \alpha_2) \cdots (z - \alpha_n) \\
&\quad + (z - \alpha_1)(z + \alpha_2) \cdots (z - \alpha_n) + \cdots + (z - \alpha_1)(z - \alpha_2) \cdots (z + \alpha_n).
\end{aligned}
$$

Do đó

$$
\frac{\widetilde{P}(z)}{P(z)} = \sum_{k=1}^n \frac{z + \alpha_k}{z - \alpha_k}.
$$

Vì $$\operatorname{Re}\frac{z + \alpha}{z - \alpha} = \frac{\lvert z \rvert^2 - \lvert \alpha \rvert^2}{\lvert z - \alpha \rvert^2}$$ với mọi số phức $$z, \alpha$$ thỏa mãn $$z \neq \alpha$$, ta suy ra trong trường hợp này

$$
\operatorname{Re}\frac{\widetilde{P}(z)}{P(z)} = \sum_{k=1}^n \frac{\lvert z \rvert^2 - 1}{\lvert z - \alpha_k \rvert^2}.
$$

Nếu $$\lvert z \rvert \neq 1$$ thì $$\operatorname{Re}\frac{\widetilde{P}(z)}{P(z)} \neq 0$$, nên $$\widetilde{P}(z) \neq 0$$. Vậy $$\widetilde{P}(z) = 0$$ kéo theo $$\lvert z \rvert = 1$$.

</details>

<details markdown="1">
<summary>Bài 4</summary>

a) Chọn số nguyên dương $$n$$ sao cho $$(1 - \varepsilon^2)^n \leqslant \varepsilon$$. Khi đó $$\lvert x(1 - x^2)^n \rvert < \varepsilon$$ với mọi $$x \in [-1, 1]$$. Thật vậy: nếu $$\lvert x \rvert < \varepsilon$$ thì $$\lvert x(1 - x^2)^n \rvert \leqslant \lvert x \rvert < \varepsilon$$; nếu $$\varepsilon \leqslant \lvert x \rvert \leqslant 1$$ thì $$0 \leqslant 1 - x^2 \leqslant 1 - \varepsilon^2$$ nên $$\lvert x(1 - x^2)^n \rvert \leqslant (1 - \varepsilon^2)^n \leqslant \varepsilon$$ (với $$\varepsilon < 1$$; nếu $$\varepsilon \geqslant 1$$ thì lấy $$n = 1$$ cũng thỏa mãn). Do đó ta có thể chọn $$\lambda_k = (-1)^{k+1} \binom{n}{k}$$, vì khi đó

$$
x - \sum_{k=1}^n \lambda_k x^{2k+1} = \sum_{k=0}^n (-1)^k \binom{n}{k} x^{2k+1} = x(1 - x^2)^n.
$$

b) Theo định lý Weierstrass, tồn tại một đa thức $$p \in \Pi_m$$ sao cho

$$
\max_{x \in [-1, 1]} \lvert f(x) - p(x) \rvert < \frac{\varepsilon}{2}.
$$

Đặt $$q(x) = \frac{1}{2}\{p(x) - p(-x)\}$$. Vì $$f$$ là hàm lẻ nên

$$
f(x) - q(x) = \frac{1}{2}\{f(x) - p(x)\} - \frac{1}{2}\{f(-x) - p(-x)\},
$$

và suy ra

$$
\max_{\lvert x \rvert \leqslant 1} \lvert f(x) - q(x) \rvert \leqslant \frac{1}{2}\max_{\lvert x \rvert \leqslant 1} \lvert f(x) - p(x) \rvert + \frac{1}{2}\max_{\lvert x \rvert \leqslant 1} \lvert f(-x) - p(-x) \rvert < \frac{\varepsilon}{2}. \tag{1}
$$

Vì $$q$$ là một đa thức lẻ trong $$\Pi_m$$, nó có thể được viết dưới dạng

$$
q(x) = \sum_{k=0}^m b_k x^{2k+1} = b_0 x + \sum_{k=1}^m b_k x^{2k+1}.
$$

Nếu $$b_0 = 0$$ thì (1) đã chứng minh câu b). Nếu $$b_0 \neq 0$$ thì áp dụng câu a) với $$\frac{\varepsilon}{2\lvert b_0 \rvert}$$ thay cho $$\varepsilon$$, ta tìm được $$n$$ và $$\lambda_1, \lambda_2, \ldots, \lambda_n$$ thích hợp sao cho

$$
\max_{\lvert x \rvert \leqslant 1} \left\lvert b_0 x - \sum_{k=1}^n b_0 \lambda_k x^{2k+1} \right\rvert < \frac{\varepsilon}{2}. \tag{2}
$$

Từ (1) và (2) (bằng bất đẳng thức tam giác), câu b) được suy ra với bậc chỉ số là $$\max\{n, m\}$$.

</details>

<details markdown="1">
<summary>Bài 5</summary>

a) Xét tích phân

$$
\int_0^{2\pi} f(x)(1 \pm \cos x)\,dx = \pi(a_0 \pm 1).
$$

Giả sử $$f(x) \geqslant 0$$ với mọi $$x \in [0, 2\pi)$$, chọn dấu $$-$$ ta được $$a_0 - 1 \geqslant 0$$, tức $$a_0 \geqslant 1$$. Tương tự, nếu $$f(x) \leqslant 0$$ với mọi $$x \in [0, 2\pi)$$, chọn dấu $$+$$ ta được $$a_0 \leqslant -1$$. Trong cả hai trường hợp đều mâu thuẫn với giả thiết $$\lvert a_0 \rvert < 1$$.

b) Ta sẽ chứng minh rằng với mọi số nguyên $$N$$, mọi số thực $$h \geqslant 24$$ và mọi số thực $$y$$, hàm

$$
F_N(x) = \sum_{n=1}^N \cos\bigl(xn^{3/2}\bigr)
$$

đổi dấu trên khoảng $$(y, y + h)$$. Khi đó khẳng định của bài toán suy ra ngay vì khoảng $$(0, 1000)$$ chứa ít nhất $$\lfloor 1000/24 \rfloor = 41 > 40$$ khoảng con rời nhau có độ dài $$24$$.

Xét hai tích phân

$$
I_1 = \int_y^{y+h} F_N(x)\,dx, \qquad I_2 = \int_y^{y+h} F_N(x)\cos x\,dx.
$$

Nếu $$F_N(x)$$ không đổi dấu trên $$(y, y + h)$$ thì

$$
\lvert I_2 \rvert \leqslant \int_y^{y+h} \lvert F_N(x) \rvert\,dx = \left\lvert \int_y^{y+h} F_N(x)\,dx \right\rvert = \lvert I_1 \rvert.
$$

Do đó, chỉ cần chứng minh $$\lvert I_2 \rvert > \lvert I_1 \rvert$$.

Hiển nhiên, với mọi $$\alpha \neq 0$$ ta có

$$
\left\lvert \int_y^{y+h} \cos(\alpha x)\,dx \right\rvert \leqslant \frac{2}{\lvert \alpha \rvert}.
$$

Do đó

$$
\lvert I_1 \rvert = \left\lvert \sum_{n=1}^N \int_y^{y+h} \cos\bigl(xn^{3/2}\bigr)\,dx \right\rvert \leqslant 2 \sum_{n=1}^N \frac{1}{n^{3/2}} < 2\left(1 + \int_1^\infty \frac{dt}{t^{3/2}}\right) = 6. \tag{1}
$$

Mặt khác, ta có

$$
\begin{aligned}
I_2 &= \sum_{n=1}^N \int_y^{y+h} \cos x \cos\bigl(xn^{3/2}\bigr)\,dx \\
&= \frac{1}{2} \int_y^{y+h} (1 + \cos(2x))\,dx + \frac{1}{2} \sum_{n=2}^N \int_y^{y+h} \Bigl(\cos\bigl(x(n^{3/2} - 1)\bigr) + \cos\bigl(x(n^{3/2} + 1)\bigr)\Bigr)\,dx \\
&= \frac{1}{2}h + \Delta,
\end{aligned}
$$

trong đó

$$
\lvert \Delta \rvert \leqslant \frac{1}{2}\left(1 + 2\sum_{n=2}^N \left(\frac{1}{n^{3/2} - 1} + \frac{1}{n^{3/2} + 1}\right)\right) \leqslant \frac{1}{2} + 2\sum_{n=2}^N \frac{1}{n^{3/2} - 1}.
$$

Sử dụng đánh giá $$n^{3/2} - 1 \geqslant \frac{2}{3} n^{3/2}$$ với mọi $$n \geqslant 3$$, ta được

$$
\lvert \Delta \rvert \leqslant \frac{1}{2} + \frac{2}{2^{3/2} - 1} + 3\sum_{n=3}^N \frac{1}{n^{3/2}} < \frac{1}{2} + \frac{2}{2\sqrt{2} - 1} + 3\int_2^\infty \frac{dt}{t^{3/2}} < 6.
$$

Từ đó

$$
\lvert I_2 \rvert > \frac{1}{2}h - 6. \tag{2}
$$

Kết hợp $$h \geqslant 24$$ với (1) và (2), ta thu được $$\lvert I_2 \rvert > \lvert I_1 \rvert$$. Chứng minh hoàn tất.

</details>

<details markdown="1">
<summary>Bài 6</summary>

Hiển nhiên ta có thể bổ sung thêm một số hàm $$\{g_m\}$$ thỏa mãn các giả thiết của bài toán sao cho bao đóng của các tổ hợp tuyến tính hữu hạn của $$\{f_n\} \cup \{g_m\}$$ là $$L^2[0, 1]$$. Do đó không mất tính tổng quát, ta giả sử hệ $$\{f_n\}$$ sinh ra $$L^2[0, 1]$$ (tức là đầy đủ trong $$L^2[0, 1]$$).

Giả sử phản chứng rằng tồn tại một dãy con $$\{n_k\}$$ và một hàm $$f$$ sao cho

$$
f_{n_k}(x) \xrightarrow[k \to \infty]{} f(x) \quad \text{với mọi } x \in [0, 1].
$$

Cố định $$m \in \mathbb{N}$$. Theo định lý hội tụ bị chặn Lebesgue (do dãy $$\{f_n\}$$ bị chặn đều trên $$[0, 1]$$), ta có

$$
0 = \int_0^1 f_m(x) f_{n_k}(x)\,dx \xrightarrow[k \to \infty]{} \int_0^1 f_m(x) f(x)\,dx.
$$

Do đó $$\int_0^1 f_m(x) f(x)\,dx = 0$$ với mọi $$m \in \mathbb{N}$$, điều này suy ra $$f(x) = 0$$ hầu khắp nơi trên $$[0, 1]$$. Sử dụng định lý Lebesgue thêm một lần nữa, ta nhận được

$$
1 = \int_0^1 f_{n_k}^2(x)\,dx \xrightarrow[k \to \infty]{} \int_0^1 f^2(x)\,dx = 0.
$$

Mâu thuẫn thu được chứng tỏ điều phải chứng minh.

</details>
</article>

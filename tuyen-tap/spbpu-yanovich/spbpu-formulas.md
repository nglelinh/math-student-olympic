---
layout: page
title: "Một số công thức và định lý đặc biệt (SPbPU, Yanovich)"
lang: vi
permalink: /tuyen-tap/spbpu-yanovich/spbpu-formulas/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Olympic Toán Sinh viên</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Tuyển tập</a> / <a href="{{ '/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>Phần 3 · Công thức &amp; định lý</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Phần 3 (tr. 72–84) &middot; Cẩm nang công thức &amp; định lý
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Phần 3 của tuyển tập Yanovich tổng hợp các công thức và định lý cổ điển thường xuyên được sử dụng trong các bài toán Olympic Toán sinh viên, chia thành bốn mục: Giới hạn, Bất đẳng thức, Chuỗi số và Các công thức, định lý khác.

## 3.1 Giới hạn

1. **Tiệm cận tổng riêng của chuỗi điều hòa:**

$$
\sum_{k=1}^{n} \frac{1}{k} = \ln n + C + o(1), \qquad n \to \infty,
$$

trong đó $$C \approx 0{,}577$$ là hằng số Euler–Mascheroni.

2. **Tiệm cận của tổng:** nếu hàm số $$f(x)$$ đơn điệu trên $$[1, +\infty)$$, $$\displaystyle\int_{1}^{+\infty} f(x)\,dx = +\infty$$ và $$f(x) = o\!\left(\int_{1}^{x} f(t)\,dt\right)$$ khi $$x \to \infty$$, thì

$$
\sum_{k=1}^{n} f(k) \sim \int_{1}^{n} f(t)\,dt, \qquad n \to \infty.
$$

3. **Định lý Cauchy (trung bình cộng):** nếu giới hạn bên trái tồn tại (hữu hạn hoặc vô hạn), thì

$$
\lim_{n \to \infty} a_n = \lim_{n \to \infty} \frac{a_1 + a_2 + \cdots + a_n}{n}.
$$

4. **Định lý Stolz–Cesàro:** giả sử $$y_n \to +\infty$$ và tăng ngặt từ một chỉ số nào đó ($$y_{n+1} > y_n$$). Nếu giới hạn bên trái tồn tại (hữu hạn hoặc vô hạn), thì

$$
\lim_{n \to \infty} \frac{x_n - x_{n-1}}{y_n - y_{n-1}} = \lim_{n \to \infty} \frac{x_n}{y_n}.
$$

5. **Định lý Cauchy (trung bình nhân):** với $$a_n > 0$$, nếu giới hạn bên trái tồn tại (hữu hạn hoặc vô hạn), thì

$$
\lim_{n \to \infty} a_n = \lim_{n \to \infty} \sqrt[n]{a_1 a_2 \cdots a_n}.
$$

6. **Giới hạn thương và căn bậc $$n$$:** với $$a_n > 0$$, nếu giới hạn bên trái tồn tại (hữu hạn hoặc vô hạn), thì

$$
\lim_{n \to \infty} \frac{a_{n+1}}{a_n} = \lim_{n \to \infty} \sqrt[n]{a_n}.
$$

7. **Định lý xấp xỉ Weierstrass:** với mọi $$f \in C[a, b]$$ và mọi $$\varepsilon > 0$$, tồn tại đa thức đại số $$P(x)$$ sao cho $$\lvert P(x) - f(x) \rvert < \varepsilon$$ với mọi $$x \in [a, b]$$. Nói cách khác, tồn tại dãy đa thức $$P_n(x)$$ hội tụ đều về $$f(x)$$ trên $$[a, b]$$.

8. **Định lý Arzelà (chuyển giới hạn dưới dấu tích phân):** cho dãy hàm $$f_n$$ khả tích Riemann trên $$[a, b]$$, bị chặn đều $$\lvert f_n(x) \rvert \leqslant C$$ với mọi $$x \in [a, b]$$ và mọi $$n$$. Nếu $$f_n(x) \to f(x)$$ từng điểm trên $$[a, b]$$ và $$f$$ cũng khả tích Riemann trên $$[a, b]$$, thì

$$
\lim_{n \to \infty} \int_{a}^{b} f_n(x)\,dx = \int_{a}^{b} f(x)\,dx.
$$

9. **Liên phân số và định lý Seidel:** liên phân số vô hạn

$$
b_0 + \cfrac{a_0}{b_1 + \cfrac{a_1}{b_2 + \cfrac{a_2}{\ddots}}}
$$

được gọi là hội tụ nếu dãy phân số hội tụ $$\dfrac{P_n}{Q_n}$$ có giới hạn hữu hạn khi $$n \to \infty$$.

- **Định lý Seidel:** nếu $$a_n = 1$$ và $$b_n > 0$$ với mọi $$n$$, thì liên phân số hội tụ khi và chỉ khi chuỗi $$\displaystyle\sum_{n} b_n$$ phân kỳ.

10. **Phép biến đổi chính quy và định lý Toeplitz–Schur:** xét phép biến đổi tuyến tính $$\displaystyle t_m = \sum_{n=0}^{\infty} c_{m,n} s_n$$ ($$m = 0, 1, 2, \ldots$$). Phép biến đổi được gọi là *chính quy* nếu từ $$s_n \to a$$ luôn suy ra $$t_m \to a$$. Điều kiện cần và đủ để phép biến đổi chính quy là:
    1. Tồn tại hằng số $$H$$ không phụ thuộc $$m$$ sao cho $$\displaystyle\sum_{n=0}^{\infty} \lvert c_{m,n} \rvert < H$$ với mọi $$m$$.
    2. $$\displaystyle\lim_{m \to \infty} c_{m,n} = 0$$ với mọi $$n$$ cố định.
    3. $$\displaystyle\lim_{m \to \infty} \sum_{n=0}^{\infty} c_{m,n} = 1$$.

    *(Nếu chỉ xét các dãy hội tụ về $$0$$, có thể bỏ điều kiện 3.)*

## 3.2 Bất đẳng thức

1. **Bất đẳng thức Hölder** (với $$k, k' > 1$$, $$\dfrac{1}{k} + \dfrac{1}{k'} = 1$$):
   - Dạng tổng ($$a_i, b_i > 0$$):

$$
\sum_{i=1}^{n} a_i b_i \leqslant \left(\sum_{i=1}^{n} a_i^k\right)^{1/k}\left(\sum_{i=1}^{n} b_i^{k'}\right)^{1/k'}.
$$

   - Dạng tích phân ($$f, g \geqslant 0$$):

$$
\int_{a}^{b} f(x)g(x)\,dx \leqslant \left(\int_{a}^{b} f^k(x)\,dx\right)^{1/k}\left(\int_{a}^{b} g^{k'}(x)\,dx\right)^{1/k'}.
$$

2. **Bất đẳng thức Minkowski** (với $$k > 1$$):
   - Dạng tổng ($$a_i, b_i > 0$$):

$$
\left(\sum_{i=1}^{n} (a_i + b_i)^k\right)^{1/k} \leqslant \left(\sum_{i=1}^{n} a_i^k\right)^{1/k} + \left(\sum_{i=1}^{n} b_i^k\right)^{1/k}.
$$

   - Dạng tích phân ($$f, g \geqslant 0$$):

$$
\left(\int_{a}^{b} \big(f(x) + g(x)\big)^k\,dx\right)^{1/k} \leqslant \left(\int_{a}^{b} f^k(x)\,dx\right)^{1/k} + \left(\int_{a}^{b} g^k(x)\,dx\right)^{1/k}.
$$

3. **Bất đẳng thức Jensen:** nếu $$f$$ lồi trên khoảng $$X$$:
   - Dạng tổng ($$q_i > 0$$, $$\sum_{i=1}^n q_i = 1$$, $$x_i \in X$$):

$$
f(q_1 x_1 + \cdots + q_n x_n) \leqslant q_1 f(x_1) + \cdots + q_n f(x_n).
$$

   - Dạng tích phân ($$\varphi : [a, b] \to X$$, $$p(x) > 0$$):

$$
f\!\left(\frac{\displaystyle\int_a^b p(x)\varphi(x)\,dx}{\displaystyle\int_a^b p(x)\,dx}\right) \leqslant \frac{\displaystyle\int_a^b p(x)f(\varphi(x))\,dx}{\displaystyle\int_a^b p(x)\,dx}.
$$

4. **Bất đẳng thức Chebyshev:**
   - Dạng tổng ($$p_n > 0$$, $$(a_n - a_k)(b_n - b_k) \geqslant 0$$ với mọi $$n, k$$):

$$
\left(\sum_{n=1}^{N} p_n\right)\left(\sum_{n=1}^{N} p_n a_n b_n\right) \geqslant \left(\sum_{n=1}^{N} p_n a_n\right)\left(\sum_{n=1}^{N} p_n b_n\right).
$$

   - Dạng tích phân ($$p(x) > 0$$, $$(f(x) - f(x'))(g(x) - g(x')) \geqslant 0$$ trên $$[a, b]$$):

$$
\left(\int_{a}^{b} p(x)\,dx\right)\left(\int_{a}^{b} p(x)f(x)g(x)\,dx\right) \geqslant \left(\int_{a}^{b} p(x)f(x)\,dx\right)\left(\int_{a}^{b} p(x)g(x)\,dx\right).
$$

   *(Nếu hai dãy/hàm đơn điệu ngược chiều, dấu bất đẳng thức đảo ngược.)*

5. **Bất đẳng thức Young:** nếu $$\varphi$$ liên tục, tăng ngặt trên $$[0, +\infty)$$, $$\varphi(0) = 0$$ và $$\psi = \varphi^{-1}$$, thì với mọi $$a, b \geqslant 0$$:

$$
ab \leqslant \int_{0}^{a} \varphi(x)\,dx + \int_{0}^{b} \psi(x)\,dx.
$$

6. **Bất đẳng thức Hardy** (với $$p > 1$$):
   - Dạng tổng ($$a_n \geqslant 0$$, $$A_n = \sum_{k=1}^n a_k$$):

$$
\sum_{n=1}^{N} \left(\frac{A_n}{n}\right)^p \leqslant \left(\frac{p}{p - 1}\right)^p \sum_{n=1}^{N} a_n^p.
$$

   - Dạng tích phân ($$f(x) \geqslant 0$$, $$F(x) = \int_0^x f(t)\,dt$$):

$$
\int_{0}^{+\infty} \left(\frac{F(x)}{x}\right)^p dx \leqslant \left(\frac{p}{p - 1}\right)^p \int_{0}^{+\infty} f^p(x)\,dx.
$$

7. **Bất đẳng thức Carleman** ($$a_n \geqslant 0$$):

$$
\sum_{n=1}^{N} (a_1 a_2 \cdots a_n)^{1/n} \leqslant e \sum_{n=1}^{N} a_n.
$$

8. **Tiêu chuẩn khả nghịch Hadamard:** nếu ma trận vuông $$A = (a_{ij})$$ cấp $$n$$ chéo trội ngặt theo hàng, tức $$\lvert a_{ii} \rvert > \sum_{k \neq i} \lvert a_{ik} \rvert$$ với mọi $$i = 1, \ldots, n$$, thì $$A$$ khả nghịch ($$\det A \neq 0$$).

9. **Bất đẳng thức Hadamard về định thức:** với $$\Delta = \det A$$,

$$
\lvert \Delta \rvert \leqslant \prod_{j=1}^{n} \left(\sum_{i=1}^{n} \lvert a_{ij} \rvert^2\right)^{1/2}.
$$

10. **Bất đẳng thức Bernstein:** nếu $$T(x) = A + \sum_{k=1}^n (a_k \cos kx + b_k \sin kx)$$ là đa thức lượng giác bậc $$n$$, thì

$$
\lvert T'(x) \rvert \leqslant n \max_{t \in \mathbb{R}} \lvert T(t) \rvert.
$$

## 3.3 Chuỗi số

1. **Tiêu chuẩn Kummer:** cho chuỗi số dương $$\sum a_n$$ và dãy số dương $$\{c_n\}$$ sao cho $$\sum \frac{1}{c_n}$$ phân kỳ.
   - Nếu từ một chỉ số nào đó $$c_n \dfrac{a_n}{a_{n+1}} - c_{n+1} \geqslant \delta > 0$$, thì $$\sum a_n$$ hội tụ.
   - Nếu từ một chỉ số nào đó $$c_n \dfrac{a_n}{a_{n+1}} - c_{n+1} \leqslant 0$$, thì $$\sum a_n$$ phân kỳ.

2. **Tiêu chuẩn Gauss:** cho chuỗi số dương $$\sum a_n$$ có $$\dfrac{a_n}{a_{n+1}} = 1 + \dfrac{\mu}{n} + \dfrac{\delta_n}{n^2}$$, trong đó $$\mu$$ là hằng số và $$\{\delta_n\}$$ bị chặn. Khi đó $$\sum a_n$$ hội tụ nếu $$\mu > 1$$ và phân kỳ nếu $$\mu \leqslant 1$$.

3. **Điều kiện cần cho chuỗi số dương giảm:** nếu $$\sum a_n$$ hội tụ với $$a_n > 0$$ đơn điệu giảm, thì $$a_n = o\!\left(\dfrac{1}{n}\right)$$ khi $$n \to \infty$$.

4. **Định lý Abel–Dini:** cho dãy số dương $$\{a_n\}$$.
   - Nếu $$\sum a_n$$ phân kỳ với tổng riêng $$S_n$$, thì $$\sum \dfrac{a_n}{S_n}$$ phân kỳ, còn $$\sum \dfrac{a_n}{S_n^{1+\sigma}}$$ hội tụ với mọi $$\sigma > 0$$.
   - Nếu $$\sum a_n$$ hội tụ với phần dư $$r_{n-1} = \sum_{k=n}^{\infty} a_k$$, thì $$\sum \dfrac{a_n}{r_{n-1}}$$ phân kỳ, còn $$\sum \dfrac{a_n}{r_{n-1}^{1-\sigma}}$$ hội tụ với mọi $$0 < \sigma < 1$$.

5. **Định lý Tauber–Frobenius:** nếu $$S_n$$ là tổng riêng thứ $$n$$ của $$\sum a_n$$, $$a_n = o(1/n)$$ và $$\dfrac{S_1 + S_2 + \cdots + S_n}{n} \to A$$, thì $$S_n \to A$$.

## 3.4 Các công thức và định lý khác

1. **Diện tích tam giác theo tọa độ đỉnh** $$(x_i, y_i)$$ ($$i = 1, 2, 3$$):

$$
S = \frac{\lvert \delta \rvert}{2}, \qquad \delta = \det\begin{pmatrix} 1 & x_1 & y_1 \\ 1 & x_2 & y_2 \\ 1 & x_3 & y_3 \end{pmatrix}.
$$

2. **Diện tích tam giác theo phương trình ba cạnh** $$a_i x + b_i y + c_i = 0$$ ($$i = 1, 2, 3$$):

$$
S = \frac{\Delta^2}{2\lvert \Delta_1 \Delta_2 \Delta_3 \rvert}, \qquad \Delta = \det\begin{pmatrix} a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \\ a_3 & b_3 & c_3 \end{pmatrix},
$$

với $$\Delta_i$$ là phần bù đại số của $$c_i$$.

3. **Định lý định thức dịch chuyển:** cho $$A = (a_{ij})$$ cấp $$n$$ với các phần bù đại số $$A_{ij}$$. Nếu $$A' = (a_{ij} + x)$$, thì

$$
\det A' = \det A + x \sum_{i,j=1}^{n} A_{ij}.
$$

4. **Tích phân Frullani:** với $$f \in C[0, +\infty)$$ có giới hạn hữu hạn $$f(+\infty) = \lim_{x \to +\infty} f(x)$$ và $$a, b > 0$$:

$$
\int_{0}^{+\infty} \frac{f(ax) - f(bx)}{x}\,dx = \big(f(0) - f(+\infty)\big)\ln\frac{b}{a}.
$$

5. **Tích phân Euler–Poisson** ($$\alpha > 0$$):

$$
\int_{-\infty}^{+\infty} e^{-\alpha x^2}\,dx = \sqrt{\frac{\pi}{\alpha}}, \qquad \int_{-\infty}^{+\infty} x^2 e^{-\alpha x^2}\,dx = \frac{1}{2}\alpha^{-3/2}\sqrt{\pi}, \qquad \int_{-\infty}^{+\infty} x^4 e^{-\alpha x^2}\,dx = \frac{3}{4}\alpha^{-5/2}\sqrt{\pi}.
$$

6. **Công thức Stirling:**

$$
n! \sim \sqrt{2\pi}\, n^{n+1/2} e^{-n}, \qquad n \to \infty.
$$

7. **Định lý Rolle trên nửa trục vô hạn:** nếu $$f \in C^1[a, +\infty)$$ và $$f(a) = \lim_{x \to +\infty} f(x)$$, thì tồn tại $$c \in (a, +\infty)$$ sao cho $$f'(c) = 0$$.

8. **Đưa đồng thời hai dạng toàn phương về chính tắc:** nếu $$A, B$$ là ma trận của hai dạng toàn phương thực trong đó có một dạng xác định dương, thì tồn tại ma trận khả nghịch $$T$$ đưa đồng thời cả hai ma trận về dạng chéo (theo phép đồng dạng tương đẳng $$T^T A T, T^T B T$$).

9. **Định lý Gauss–Lucas:** mọi nghiệm của đạo hàm $$P'(z)$$ của một đa thức phức $$P(z)$$ đều nằm trong bao lồi của các nghiệm của $$P(z)$$.

10. **Dãy phân bố đều và tiêu chuẩn Weyl:** dãy $$\{x_n\} \subset [0, 1]$$ phân bố đều trên $$[0, 1]$$ khi và chỉ khi với mọi số nguyên $$k \geqslant 1$$,

$$
\sum_{m=1}^{n} e^{2\pi i k x_m} = o(n), \qquad n \to \infty.
$$

    Ví dụ: $$\{n\alpha\}$$, $$\{n^2\alpha\}$$ với $$\alpha$$ vô tỷ, hoặc tổng quát hơn $$\{P(n)\}$$ với đa thức $$P$$ có ít nhất một hệ số vô tỷ (ngoài hệ số tự do).

11. **Tiêu chuẩn hội tụ Dirichlet cho hàm tuần hoàn:** nếu $$f$$ có chu kỳ $$T > 0$$ trên $$[a, +\infty)$$, $$g$$ đơn điệu và tiến về $$0$$ khi $$x \to +\infty$$:
    - Nếu $$\displaystyle\int_{a}^{a+T} f(x)\,dx = 0$$, thì $$\displaystyle\int_{a}^{+\infty} f(x)g(x)\,dx$$ hội tụ.
    - Nếu $$\displaystyle\int_{a}^{a+T} f(x)\,dx = K \neq 0$$, thì tích phân trên cùng bản chất hội tụ/phân kỳ với $$\displaystyle\int_{a}^{+\infty} g(x)\,dx$$.

12. **Định lý Courant–Fischer (cực tiểu–cực đại):** cho toán tử tự liên hợp $$A$$ trên không gian Hilbert $$H$$ có các giá trị riêng $$\lambda_1 \leqslant \lambda_2 \leqslant \cdots$$ và hệ vectơ riêng đầy đủ. Khi đó

$$
\lambda_n = \max_{z_1, \ldots, z_{n-1} \in H} \min_{\substack{\|x\| = 1 \\ x \perp z_1, \ldots, z_{n-1}}} \langle Ax, x \rangle.
$$

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-tech-2008/' | relative_url }}">&larr; Liên trường KT 2008</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/tuyen-tap/spbpu-yanovich/spbpu-self-study/' | relative_url }}">Phần 4 · Tự luyện &amp; Internet 2009 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Nguồn: Э. А. Янович, <em>Задачи студенческих математических олимпиад</em>, СПбГПУ, 2009, Phần 3 (tr. 72–84). Bản dịch tiếng Việt.</p>
</article>

<style>
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

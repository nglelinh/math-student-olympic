---
layout: page
title: "Selected Formulas and Theorems (SPbPU, Yanovich)"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-formulas/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>Part 3 · Formulas &amp; Theorems</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Part 3 (pp. 72–84) &middot; Reference handbook
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
Part 3 of Yanovich's collection summarizes classical formulas and theorems frequently invoked in university student mathematics olympiads, organized into four sections: Limits, Inequalities, Series, and Miscellaneous Formulas and Theorems.

## 3.1 Limits

1. **Harmonic series asymptotics:**

$$
\sum_{k=1}^{n} \frac{1}{k} = \ln n + C + o(1), \qquad n \to \infty,
$$

where $$C \approx 0.577$$ is the Euler–Mascheroni constant.

2. **Sum asymptotics:** if $$f(x)$$ is monotone on $$[1, +\infty)$$, $$\displaystyle\int_{1}^{+\infty} f(x)\,dx = +\infty$$, and $$f(x) = o\!\left(\int_{1}^{x} f(t)\,dt\right)$$ as $$x \to \infty$$, then

$$
\sum_{k=1}^{n} f(k) \sim \int_{1}^{n} f(t)\,dt, \qquad n \to \infty.
$$

3. **Cauchy's arithmetic mean theorem:** if the left-hand limit exists (finite or infinite), then

$$
\lim_{n \to \infty} a_n = \lim_{n \to \infty} \frac{a_1 + a_2 + \cdots + a_n}{n}.
$$

4. **Stolz–Cesàro theorem:** if $$y_n \to +\infty$$ and $$y_{n+1} > y_n$$ eventually, and the left-hand limit exists (finite or infinite), then

$$
\lim_{n \to \infty} \frac{x_n - x_{n-1}}{y_n - y_{n-1}} = \lim_{n \to \infty} \frac{x_n}{y_n}.
$$

5. **Cauchy's geometric mean theorem:** for $$a_n > 0$$, if the left-hand limit exists (finite or infinite), then

$$
\lim_{n \to \infty} a_n = \lim_{n \to \infty} \sqrt[n]{a_1 a_2 \cdots a_n}.
$$

6. **Ratio-to-root limit:** for $$a_n > 0$$, if the left-hand limit exists (finite or infinite), then

$$
\lim_{n \to \infty} \frac{a_{n+1}}{a_n} = \lim_{n \to \infty} \sqrt[n]{a_n}.
$$

7. **Weierstrass approximation theorem:** for any $$f \in C[a, b]$$ and $$\varepsilon > 0$$, there exists a polynomial $$P(x)$$ such that $$\lvert P(x) - f(x) \rvert < \varepsilon$$ for all $$x \in [a, b]$$.

8. **Arzelà's bounded convergence theorem (Riemann integrals):** let $$\{f_n\}$$ be Riemann integrable on $$[a, b]$$ and uniformly bounded, $$\lvert f_n(x) \rvert \leqslant C$$. If $$f_n(x) \to f(x)$$ pointwise on $$[a, b]$$ and $$f$$ is Riemann integrable, then

$$
\lim_{n \to \infty} \int_{a}^{b} f_n(x)\,dx = \int_{a}^{b} f(x)\,dx.
$$

9. **Continued fractions and Seidel's theorem:** a continued fraction converges if its convergents $$P_n / Q_n$$ approach a finite limit. For $$a_n = 1$$ and $$b_n > 0$$, **Seidel's theorem** states that the continued fraction converges if and only if $$\sum b_n$$ diverges.

10. **Regular transformations (Toeplitz–Schur theorem):** a linear transformation $$\displaystyle t_m = \sum_{n=0}^{\infty} c_{m,n} s_n$$ is *regular* (i.e., $$s_n \to a \implies t_m \to a$$) if and only if:
    1. There exists $$H$$ independent of $$m$$ with $$\sum_{n=0}^{\infty} \lvert c_{m,n} \rvert < H$$ for all $$m$$.
    2. $$\lim_{m \to \infty} c_{m,n} = 0$$ for every fixed $$n$$.
    3. $$\lim_{m \to \infty} \sum_{n=0}^{\infty} c_{m,n} = 1$$.

    *(For null sequences $$s_n \to 0$$, condition 3 may be omitted.)*

## 3.2 Inequalities

1. **Hölder's inequality** ($$k, k' > 1$$, $$\dfrac{1}{k} + \dfrac{1}{k'} = 1$$):

$$
\sum_{i=1}^{n} a_i b_i \leqslant \left(\sum_{i=1}^{n} a_i^k\right)^{1/k}\left(\sum_{i=1}^{n} b_i^{k'}\right)^{1/k'}, \qquad \int_{a}^{b} f(x)g(x)\,dx \leqslant \left(\int_{a}^{b} f^k(x)\,dx\right)^{1/k}\left(\int_{a}^{b} g^{k'}(x)\,dx\right)^{1/k'}.
$$

2. **Minkowski's inequality** ($$k > 1$$):

$$
\left(\sum_{i=1}^{n} (a_i + b_i)^k\right)^{1/k} \leqslant \left(\sum_{i=1}^{n} a_i^k\right)^{1/k} + \left(\sum_{i=1}^{n} b_i^k\right)^{1/k},
$$

$$
\left(\int_{a}^{b} \big(f(x) + g(x)\big)^k\,dx\right)^{1/k} \leqslant \left(\int_{a}^{b} f^k(x)\,dx\right)^{1/k} + \left(\int_{a}^{b} g^k(x)\,dx\right)^{1/k}.
$$

3. **Jensen's inequality** (for convex $$f$$ on $$X$$, $$q_i > 0$$, $$\sum q_i = 1$$, $$p(x) > 0$$):

$$
f(q_1 x_1 + \cdots + q_n x_n) \leqslant q_1 f(x_1) + \cdots + q_n f(x_n),
$$

$$
f\!\left(\frac{\int_a^b p(x)\varphi(x)\,dx}{\int_a^b p(x)\,dx}\right) \leqslant \frac{\int_a^b p(x)f(\varphi(x))\,dx}{\int_a^b p(x)\,dx}.
$$

4. **Chebyshev's inequality:** if $$(a_n - a_k)(b_n - b_k) \geqslant 0$$ (or $$(f(x)-f(x'))(g(x)-g(x')) \geqslant 0$$) with positive weights $$p$$:

$$
\left(\sum_{n=1}^{N} p_n\right)\left(\sum_{n=1}^{N} p_n a_n b_n\right) \geqslant \left(\sum_{n=1}^{N} p_n a_n\right)\left(\sum_{n=1}^{N} p_n b_n\right),
$$

$$
\left(\int_{a}^{b} p(x)\,dx\right)\left(\int_{a}^{b} p(x)f(x)g(x)\,dx\right) \geqslant \left(\int_{a}^{b} p(x)f(x)\,dx\right)\left(\int_{a}^{b} p(x)g(x)\,dx\right).
$$

5. **Young's inequality:** for continuous strictly increasing $$\varphi$$ on $$[0, +\infty)$$ with $$\varphi(0) = 0$$, inverse $$\psi = \varphi^{-1}$$, and $$a, b \geqslant 0$$:

$$
ab \leqslant \int_{0}^{a} \varphi(x)\,dx + \int_{0}^{b} \psi(x)\,dx.
$$

6. **Hardy's inequality** ($$p > 1$$, $$A_n = \sum_{k=1}^n a_k$$, $$F(x) = \int_0^x f(t)\,dt$$):

$$
\sum_{n=1}^{N} \left(\frac{A_n}{n}\right)^p \leqslant \left(\frac{p}{p - 1}\right)^p \sum_{n=1}^{N} a_n^p, \qquad \int_{0}^{+\infty} \left(\frac{F(x)}{x}\right)^p dx \leqslant \left(\frac{p}{p - 1}\right)^p \int_{0}^{+\infty} f^p(x)\,dx.
$$

7. **Carleman's inequality** ($$a_n \geqslant 0$$):

$$
\sum_{n=1}^{N} (a_1 a_2 \cdots a_n)^{1/n} \leqslant e \sum_{n=1}^{N} a_n.
$$

8. **Hadamard's invertibility criterion:** if $$A = (a_{ij})$$ satisfies $$\lvert a_{ii} \rvert > \sum_{k \neq i} \lvert a_{ik} \rvert$$ for all $$i$$, then $$A$$ is invertible.

9. **Hadamard's determinant inequality:**

$$
\lvert \det A \rvert \leqslant \prod_{j=1}^{n} \left(\sum_{i=1}^{n} \lvert a_{ij} \rvert^2\right)^{1/2}.
$$

10. **Bernstein's inequality:** for any trigonometric polynomial $$T(x)$$ of degree $$n$$,

$$
\lvert T'(x) \rvert \leqslant n \max_{t \in \mathbb{R}} \lvert T(t) \rvert.
$$

## 3.3 Series

1. **Kummer's test:** let $$a_n > 0$$, $$c_n > 0$$, and $$\sum 1/c_n = +\infty$$. If $$c_n \frac{a_n}{a_{n+1}} - c_{n+1} \geqslant \delta > 0$$ eventually, then $$\sum a_n$$ converges; if it is $$\leqslant 0$$ eventually, then $$\sum a_n$$ diverges.

2. **Gauss's test:** if $$\dfrac{a_n}{a_{n+1}} = 1 + \dfrac{\mu}{n} + \dfrac{\delta_n}{n^2}$$ with $$\{\delta_n\}$$ bounded, then $$\sum a_n$$ converges for $$\mu > 1$$ and diverges for $$\mu \leqslant 1$$.

3. **Necessary condition for decreasing positive series:** if $$\sum a_n$$ converges and $$a_n > 0$$ is decreasing, then $$a_n = o(1/n)$$.

4. **Abel–Dini theorems:** for $$a_n > 0$$:
   - If $$\sum a_n$$ diverges with partial sums $$S_n$$, then $$\sum \dfrac{a_n}{S_n}$$ diverges while $$\sum \dfrac{a_n}{S_n^{1+\sigma}}$$ converges ($$\sigma > 0$$).
   - If $$\sum a_n$$ converges with tails $$r_{n-1} = \sum_{k=n}^\infty a_k$$, then $$\sum \dfrac{a_n}{r_{n-1}}$$ diverges while $$\sum \dfrac{a_n}{r_{n-1}^{1-\sigma}}$$ converges ($$0 < \sigma < 1$$).

5. **Tauber–Frobenius theorem:** if $$S_n$$ are the partial sums of $$\sum a_n$$, $$a_n = o(1/n)$$, and $$\frac{S_1 + \cdots + S_n}{n} \to A$$, then $$S_n \to A$$.

## 3.4 Miscellaneous Formulas and Theorems

1. **Triangle area from vertices** $$(x_i, y_i)$$: $$S = \dfrac{\lvert \delta \rvert}{2}$$, where $$\delta = \det\begin{pmatrix} 1 & x_1 & y_1 \\ 1 & x_2 & y_2 \\ 1 & x_3 & y_3 \end{pmatrix}$$.

2. **Triangle area from side equations** $$a_i x + b_i y + c_i = 0$$: $$S = \dfrac{\Delta^2}{2\lvert \Delta_1 \Delta_2 \Delta_3 \rvert}$$, where $$\Delta = \det(a_i, b_i, c_i)$$ and $$\Delta_i$$ is the cofactor of $$c_i$$.

3. **Shifted determinant theorem:** if $$A' = (a_{ij} + x)$$, then $$\det A' = \det A + x \sum_{i,j=1}^n A_{ij}$$, where $$A_{ij}$$ are the cofactors of $$A$$.

4. **Frullani's integral:** for $$f \in C[0, +\infty)$$ with finite limit $$f(+\infty)$$ and $$a, b > 0$$:

$$
\int_{0}^{+\infty} \frac{f(ax) - f(bx)}{x}\,dx = \big(f(0) - f(+\infty)\big)\ln\frac{b}{a}.
$$

5. **Euler–Poisson (Gaussian) integrals** ($$\alpha > 0$$):

$$
\int_{-\infty}^{+\infty} e^{-\alpha x^2}\,dx = \sqrt{\frac{\pi}{\alpha}}, \qquad \int_{-\infty}^{+\infty} x^2 e^{-\alpha x^2}\,dx = \frac{1}{2}\alpha^{-3/2}\sqrt{\pi}, \qquad \int_{-\infty}^{+\infty} x^4 e^{-\alpha x^2}\,dx = \frac{3}{4}\alpha^{-5/2}\sqrt{\pi}.
$$

6. **Stirling's formula:** $$n! \sim \sqrt{2\pi}\, n^{n+1/2} e^{-n}$$ as $$n \to \infty$$.

7. **Rolle's theorem on a half-line:** if $$f \in C^1[a, +\infty)$$ and $$f(a) = \lim_{x \to +\infty} f(x)$$, then $$f'(c) = 0$$ for some $$c \in (a, +\infty)$$.

8. **Simultaneous diagonalization of quadratic forms:** if one of two real quadratic forms is positive definite, there exists an invertible transformation reducing both to canonical (diagonal) form simultaneously.

9. **Gauss–Lucas theorem:** the roots of $$P'(z)$$ lie inside the convex hull of the roots of the complex polynomial $$P(z)$$.

10. **Weyl's equidistribution criterion:** $$\{x_n\} \subset [0, 1]$$ is equidistributed if and only if $$\sum_{m=1}^{n} e^{2\pi i k x_m} = o(n)$$ for every integer $$k \geqslant 1$$.

11. **Periodic Dirichlet test:** if $$f$$ has period $$T > 0$$ on $$[a, +\infty)$$ and $$g$$ decreases monotonically to $$0$$ as $$x \to +\infty$$, then $$\int_a^{+\infty} f(x)g(x)\,dx$$ converges whenever $$\int_a^{a+T} f(x)\,dx = 0$$; otherwise it converges or diverges together with $$\int_a^{+\infty} g(x)\,dx$$.

12. **Courant–Fischer min-max theorem:** for a self-adjoint operator $$A$$ on a Hilbert space $$H$$ with eigenvalues $$\lambda_1 \leqslant \lambda_2 \leqslant \cdots$$:

$$
\lambda_n = \max_{z_1, \ldots, z_{n-1} \in H} \min_{\substack{\|x\| = 1 \\ x \perp z_1, \ldots, z_{n-1}}} \langle Ax, x \rangle.
$$

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2008/' | relative_url }}">&larr; SPb Tech 2008</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-self-study/' | relative_url }}">Part 4 · Self-Study &amp; Internet 2009 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Part 3 (pp. 72–84). English translation.</p>
</article>

<style>
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

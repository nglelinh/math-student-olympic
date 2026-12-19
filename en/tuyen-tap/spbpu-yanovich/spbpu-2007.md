---
layout: page
title: "SPbPU Student Mathematics Olympiad 2007"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-2007/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPbPU 2007</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 1.4 &middot; 6 problems, with solutions
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2007 SPbPU student mathematics olympiad consists of 6 problems (5 points each) on a weak form of Fermat's Last Theorem, symmetric extrema, nested $$p$$-th roots, a polynomial determinant, the Abel–Dini criterion ($$\ell^2$$ duality), and Hölder's inequality for integrals.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(5 points)*. Prove that if $$x, y, z, n$$ are positive integers with $$n \geqslant z$$, then the equation

$$
x^n + y^n = z^n
$$

has no solution *(a weak form of Fermat's Last Theorem)*.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(5 points)*. Find the maximum value of

$$
x_1 x_2 + x_1 x_3 + \cdots + x_{n-1} x_n
$$

subject to $$x_1 + x_2 + \cdots + x_n = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(5 points)*. Let $$\{c_n\}$$ be a non-negative sequence and $$p > 1$$. Prove that the sequence

$$
z_n = \sqrt[p]{c_1 + \sqrt[p]{c_2 + \cdots + \sqrt[p]{c_n}}}
$$

converges if and only if the sequence $$\dfrac{1}{p^n}\ln c_n$$ is bounded above.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(5 points)*. Prove that for $$\lvert q \rvert \leqslant 1$$ and every $$n \in \mathbb{N}$$,

$$
\begin{vmatrix}
n & q & q^2 & \cdots & q^{n-1} \\
q & n & q^2 & \cdots & q^{n-1} \\
q & q^2 & n & \cdots & q^{n-1} \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
q & q^2 & q^3 & \cdots & n
\end{vmatrix} \neq 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(5 points)*. Let $$\{a_n\}_{n=1}^{\infty}$$ be a real sequence. Suppose that for every real sequence $$\{x_n\}_{n=1}^{\infty}$$ satisfying $$\displaystyle\sum_{n=1}^{\infty} x_n^2 < +\infty$$, the series $$\displaystyle\sum_{n=1}^{\infty} a_n x_n$$ converges. Prove that

$$
\sum_{n=1}^{\infty} a_n^2 < +\infty.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(5 points)*. Let $$p > 1$$ and $$f(x) \geqslant 0$$ such that $$f^p(x)$$ is integrable (possibly improperly) on every finite interval $$[0, A]$$. Setting $$F(x) = \displaystyle\int_{0}^{x} f(t)\, dt$$, prove that

$$
F^p(x) = o(x^{p-1}) \qquad \text{as } x \to 0^+.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Suppose for contradiction that positive integers $$x, y, z, n$$ exist with $$n \geqslant z$$ and $$x^n + y^n = z^n$$. By symmetry assume $$x \leqslant y$$. Clearly $$y < z$$, so $$z - y \geqslant 1$$, and hence

$$
z^n - y^n = (z - y)(z^{n-1} + y z^{n-2} + \cdots + y^{n-1}) > n y^{n-1} \geqslant z y^{n-1} > y^n \geqslant x^n,
$$

contradicting $$x^n + y^n = z^n$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

Rewrite the expression as

$$
\sum_{1 \leqslant i < j \leqslant n} x_i x_j = \frac{1}{2}\left[(x_1 + \cdots + x_n)^2 - \sum_{i=1}^{n} x_i^2\right] = \frac{1}{2}\left[1 - \sum_{i=1}^{n} x_i^2\right].
$$

Thus the maximum occurs when $$\sum_{i=1}^{n} x_i^2$$ is minimized. By Jensen's inequality for the convex function $$f(x) = x^2$$ (or geometrically, by finding the smallest sphere tangent to the hyperplane $$x_1 + \cdots + x_n = 1$$, or by Lagrange multipliers),

$$
\sum_{i=1}^{n} x_i^2 \geqslant n\left(\frac{x_1 + \cdots + x_n}{n}\right)^2 = \frac{1}{n},
$$

with equality at $$x_1 = \cdots = x_n = \dfrac{1}{n}$$. Therefore the maximum value is

$$
\frac{1}{2}\left(1 - \frac{1}{n}\right) = \frac{n - 1}{2n}.
$$
</details>

<details markdown="1">
<summary>Problem 3</summary>

The sequence $$z_n$$ is non-decreasing.

**Necessity.** If $$z_n \to C < +\infty$$, then $$c_n^{1/p^n} \leqslant z_n \leqslant C$$, so $$\dfrac{1}{p^n}\ln c_n \leqslant \ln C$$.

**Sufficiency.** Conversely, if $$\dfrac{1}{p^n}\ln c_n \leqslant \ln C$$ for some $$C > 0$$, then $$c_n \leqslant C^{p^n}$$, and hence

$$
z_n \leqslant C\,\underbrace{\sqrt[p]{1 + \sqrt[p]{1 + \cdots + \sqrt[p]{1}}}}_{n\text{ radicals}} = C y_n.
$$

Since $$y_n$$ is strictly increasing, $$y_n < y_{n+1} = \sqrt[p]{1 + y_n} \leqslant \sqrt[p]{2 y_n}$$, which implies $$y_n < 2^{1/(p-1)}$$. Therefore $$z_n$$ is non-decreasing and bounded above, so it converges.
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Method 1 (explicit factorization).* Treating the diagonal entry as a variable $$t$$, the determinant is a monic polynomial of degree $$n$$ in $$t$$. It vanishes at $$t = q, q^2, \ldots, q^{n-1}$$ (since two consecutive rows coincide) and at $$t = -(q + q^2 + \cdots + q^{n-1})$$ (adding all remaining columns to the first yields a zero column). Hence

$$
D_n = (n - q)(n - q^2)\cdots(n - q^{n-1})\big(n + q + q^2 + \cdots + q^{n-1}\big) \neq 0
$$

because $$\lvert q \rvert \leqslant 1$$ implies $$\lvert q^k \rvert \leqslant 1 < n$$ and $$\lvert q + \cdots + q^{n-1}\rvert \leqslant n - 1 < n$$ for all $$n \geqslant 2$$ (and $$D_1 = 1$$).

*Method 2 (Hadamard diagonal dominance).* In each row, the sum of absolute values of the off-diagonal entries satisfies $$\lvert q \rvert + \lvert q \rvert^2 + \cdots + \lvert q \rvert^{n-1} \leqslant n - 1 < n$$, so the matrix is strictly diagonally dominant and therefore nonsingular.
</details>

<details markdown="1">
<summary>Problem 5</summary>

Suppose for contradiction that $$\sum_{n=1}^{\infty} a_n^2 = +\infty$$. Let $$A_n = \sum_{k=1}^{n} a_k^2$$ (assuming without loss of generality $$A_n > 0$$) and define $$x_n = a_n / A_n$$. By the Abel–Dini theorem, $$\sum_{n=1}^{\infty} x_n^2 = \sum_{n=1}^{\infty} a_n^2 / A_n^2$$ converges while $$\sum_{n=1}^{\infty} a_n x_n = \sum_{n=1}^{\infty} a_n^2 / A_n$$ diverges—contradicting the hypothesis. Hence $$\sum_{n=1}^{\infty} a_n^2 < +\infty$$.
</details>

<details markdown="1">
<summary>Problem 6</summary>

Since $$f \geqslant 0$$ and $$f^p$$ is integrable on $$[0, A]$$, $$f$$ is also integrable on $$[0, A]$$ (split into $$E_1 = \{f \leqslant 1\}$$ and $$E_2 = \{f > 1\}$$, where $$f < f^p$$). Applying Hölder's inequality to $$F(x) = \int_0^x f(t)\,dt$$ gives

$$
F(x) \leqslant \left(\int_{0}^{x} f^p(t)\, dt\right)^{1/p}\left(\int_{0}^{x} dt\right)^{(p-1)/p},
$$

so

$$
0 \leqslant F^p(x) \leqslant x^{p-1}\int_{0}^{x} f^p(t)\, dt.
$$

Because $$\displaystyle\int_{0}^{x} f^p(t)\, dt \to 0$$ as $$x \to 0^+$$, it follows that $$F^p(x) = o(x^{p-1})$$ as $$x \to 0^+$$.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-2006/' | relative_url }}">&larr; SPbPU 2006</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-2008/' | relative_url }}">SPbPU 2008 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 1.4 (pp. 24–28). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

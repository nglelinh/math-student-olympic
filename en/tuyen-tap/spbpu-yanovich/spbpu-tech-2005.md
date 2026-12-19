---
layout: page
title: "Saint Petersburg Technical Universities Student Olympiad 2005"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-tech-2005/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPb Tech 2005</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 2.2 &middot; 12 problems, with solutions &middot; 1 SVG figure
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2005 Saint Petersburg inter-university technical student mathematics olympiad (Part 2, Section 2.2) consists of 12 problems (2 to 10 points) covering irrational-valued continuous functions, Vieta's formulas, eigenvalues of even integer matrices, circle packing in an equilateral triangle, integral equations, recursive integrals, convexity inequalities, double telescoping series, shifted determinants, second-order ODEs, order-3 functional equations, and the trace of a product of positive-definite matrices.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(2 points)*. A continuous function $$f$$ on $$\mathbb{R}$$ takes only irrational values. Given $$f(\sqrt{2}) = \sqrt{e}$$, find $$f(2)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(3 points)*. Let $$x_1, \ldots, x_5$$ be the roots of $$x^5 - x - 1 = 0$$. Find $$x_1^6 + x_2^6 + \cdots + x_5^6$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(3 points)*. Let $$A$$ be an $$n \times n$$ matrix whose entries are all even integers. Can any of its eigenvalues be an odd integer?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(4 points)*. Equal circles are packed inside an equilateral triangle of area $$S$$ as shown in the figure. Let $$S_n$$ be the total area of all $$n$$ circles. Find $$\displaystyle\lim_{n \to \infty} \frac{S_n}{S}$$.

<p style="text-align:center;margin:12px 0;">
  <img src="{{ '/public/tuyen-tap/spbpu-yanovich/figures/spbpu-tech-2005-p4-circles.svg' | relative_url }}" alt="Equal circles packed inside an equilateral triangle" style="max-width:220px;height:auto;">
</p>
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(4 points)*. Find all differentiable functions $$\varphi(x)$$ satisfying

$$
\int_{0}^{1} \varphi(ax)\, da = n\varphi(x).
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(5 points)*. Evaluate the integral

$$
I_n = \int_{0}^{\pi/4} \left(\frac{\sin x - \cos x}{\sin x + \cos x}\right)^{2n+1} dx, \qquad n \in \mathbb{N}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 7** *(5 points)*. Prove the inequality

$$
\ln\frac{x + y}{2\sqrt{xy}} \geqslant \frac{x + y}{4xy} - \frac{1}{x + y}, \qquad x > 1,\; y > 1.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 8** *(6 points)*. Find the sum $$\displaystyle\sum_{n=1}^{\infty} a_n$$ where

$$
a_n = \sum_{m=1}^{\infty} \frac{1}{m(n + 1)^{2m}}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 9** *(7 points)*. Find $$\displaystyle\lim_{n \to \infty} \frac{D_n}{n!\,\ln n}$$, where

$$
D_n = \begin{vmatrix}
3 & 1 & \cdots & 1 & 1 \\
1 & 4 & \cdots & 1 & 1 \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
1 & 1 & \cdots & n & 1 \\
1 & 1 & \cdots & 1 & n + 1
\end{vmatrix}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 10** *(7 points)*. Find the general solution of the differential equation

$$
x y'' - y' + 4x^3 y = 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 11** *(9 points)*. Find a function $$f(x)$$ continuous everywhere on $$\mathbb{R}$$ except at $$x = 0$$ and $$x = 1$$, satisfying

$$
f\!\left(\frac{x}{x + 1}\right) + 2 f(x + 1) = x + 1.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 12** *(10 points)*. Let $$A$$ and $$B$$ be real symmetric $$3 \times 3$$ matrices satisfying

$$
a_{11} > 0, \quad \begin{vmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{vmatrix} > 0, \quad \det A > 0, \qquad b_{11} > 0, \quad \begin{vmatrix} b_{11} & b_{12} \\ b_{21} & b_{22} \end{vmatrix} > 0, \quad \det B > 0.
$$

Prove that $$\displaystyle\sum_{i=1}^{3}\sum_{j=1}^{3} a_{ij} b_{ji} > 0$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

By the intermediate value theorem, a continuous function taking two distinct irrational values would also take rational values between them. Thus $$f$$ is constant, so $$f(2) = \sqrt{e}$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

Each root satisfies $$x_i^6 = x_i^2 + x_i$$. By Vieta's formulas, $$\sum x_i = 0$$ and $$\sum_{i < j} x_i x_j = 0$$, so $$\sum x_i^6 = (\sum x_i)^2 - 2\sum_{i < j} x_i x_j + \sum x_i = 0$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**No.** The characteristic equation has the form $$\lambda^n = P_{n-1}(\lambda)$$ where $$P_{n-1}$$ has all even integer coefficients. Any integer eigenvalue makes the right-hand side even, so $$\lambda^n$$ and hence $$\lambda$$ must be even.
</details>

<details markdown="1">
<summary>Problem 4</summary>

With $$m$$ circles in the bottom row, $$n = \dfrac{m(m + 1)}{2}$$ and the side length is $$a = 2r(m - 1) + 2r\sqrt{3}$$, giving $$r = \dfrac{a}{2m - 2 + 2\sqrt{3}}$$. Hence

$$
\lim_{n \to \infty} \frac{S_n}{S} = \lim_{m \to \infty} \frac{4\pi m(m + 1)}{2\sqrt{3}(2m - 2 + 2\sqrt{3})^2} = \frac{\pi}{2\sqrt{3}}.
$$
</details>

<details markdown="1">
<summary>Problem 5</summary>

For $$x \neq 0$$, substituting $$t = ax$$ yields $$\displaystyle\int_{0}^{x} \varphi(t)\, dt = n x \varphi(x)$$. Differentiating gives $$n x \varphi'(x) = (1 - n)\varphi(x)$$, so for $$n > 0$$,

$$
\varphi(x) = C \lvert x \rvert^{\frac{1-n}{n}}.
$$

*(Note: the source PDF contains a typo giving $$C\exp\!\left(\frac{1-n}{2n}x^2\right)$$, from solving $$n\varphi' = (1-n)x\varphi$$ instead of $$nx\varphi' = (1-n)\varphi$$. Direct substitution confirms $$\int_0^1 C(ax)^{(1-n)/n}\,da = n C x^{(1-n)/n}$$ for $$x > 0, n > 0$$.)*
</details>

<details markdown="1">
<summary>Problem 6</summary>

Integrating by parts gives the recurrence $$I_n = -\dfrac{1}{2n} - I_{n-1}$$, with base case $$I_0 = -\dfrac{\ln 2}{2}$$. Iterating yields

$$
I_n = -\frac{1}{2n} + \frac{1}{2(n - 1)} - \frac{1}{2(n - 2)} + \cdots + (-1)^n \frac{1}{2} + (-1)^{n+1}\frac{\ln 2}{2}.
$$
</details>

<details markdown="1">
<summary>Problem 7</summary>

The inequality rearranges to

$$
2\ln\frac{x + y}{2} + \frac{1}{\frac{x + y}{2}} \geqslant \frac{1}{2}\left[\left(2\ln x + \frac{1}{x}\right) + \left(2\ln y + \frac{1}{y}\right)\right].
$$

Since $$f(t) = 2\ln t + \dfrac{1}{t}$$ satisfies $$f''(t) = -\dfrac{2(t - 1)}{t^3} < 0$$ for $$t > 1$$, $$f$$ is concave on $$(1, +\infty)$$ and the result follows from Jensen's inequality.
</details>

<details markdown="1">
<summary>Problem 8</summary>

Using $$-\ln(1 - z) = \sum_{m=1}^{\infty} z^m/m$$ gives $$a_n = -\ln\!\left(1 - \dfrac{1}{(n + 1)^2}\right) = -\ln\dfrac{n(n + 2)}{(n + 1)^2}$$. The partial sum telescopes to $$S_N = \ln 2 + \ln\dfrac{N + 1}{N + 2} \to \ln 2$$.
</details>

<details markdown="1">
<summary>Problem 9</summary>

Writing the matrix as $$\operatorname{diag}(2, 3, \ldots, n)$$ shifted by $$1$$ and applying the shifted-determinant identity gives

$$
D_n = n!\left(1 + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n}\right).
$$

Since $$H_n \sim \ln n$$, we obtain $$\displaystyle\lim_{n \to \infty} \frac{D_n}{n!\,\ln n} = 1$$.
</details>

<details markdown="1">
<summary>Problem 10</summary>

Substituting $$t = x^2$$ transforms the equation into $$4 t^{3/2}(y''_{tt} + y) = 0$$, so $$y(t) = C_1 \sin t + C_2 \cos t$$, and hence

$$
y(x) = C_1 \sin(x^2) + C_2 \cos(x^2).
$$
</details>

<details markdown="1">
<summary>Problem 11</summary>

Setting $$z = x + 1$$ gives $$f\!\left(\dfrac{z - 1}{z}\right) + 2 f(z) = z$$. The map $$y(z) = \dfrac{z - 1}{z}$$ has period 3 ($$y^2(z) = -\dfrac{1}{z - 1}$$, $$y^3(z) = z$$). Substituting $$z \mapsto y(z)$$ and $$z \mapsto y^2(z)$$ produces a $$3 \times 3$$ linear system whose solution is

$$
f(z) = \frac{4}{9}z - \frac{1}{9(z - 1)} - \frac{2(z - 1)}{9z}.
$$
</details>

<details markdown="1">
<summary>Problem 12</summary>

The double sum is $$\operatorname{tr}(AB)$$. By Sylvester's criterion, both $$A$$ and $$B$$ are symmetric positive definite. Writing $$A = P^{\mathsf{T}} P$$ with $$P$$ invertible, we obtain $$\operatorname{tr}(AB) = \operatorname{tr}(P B P^{\mathsf{T}}) > 0$$ since $$P B P^{\mathsf{T}}$$ is symmetric positive definite and therefore has strictly positive diagonal entries.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2004/' | relative_url }}">&larr; SPb Tech 2004</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2006/' | relative_url }}">SPb Tech 2006 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 2.2 (pp. 44–49). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

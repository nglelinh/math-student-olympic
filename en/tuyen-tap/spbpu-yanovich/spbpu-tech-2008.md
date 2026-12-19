---
layout: page
title: "Saint Petersburg Technical Universities Student Olympiad 2008"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-tech-2008/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPb Tech 2008</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 2.5 &middot; 12 problems, with solutions &middot; 1 SVG figure
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2008 Saint Petersburg inter-university student mathematics olympiad for technical universities (Part 2, Section 2.5) completes Part 2 of Yanovich's collection. It contains 12 problems (worth 3 to 10 points) covering determinant scaling by $$2008^{i-k}$$, symmetric integral, the series $$\sum x^{4n}/(4n)!$$, locus of circle centers, qualitative graphs of second-order linear ODE solutions, Clairaut-type ODE, polynomial divisibility, Gauss–Lucas theorem, making a matrix invertible via diagonal entries in $$\{0,1\}$$, double logarithmic integral, parameterized harmonic series, and an inequality for anticommuting Hermitian projections.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(3 points)*. How does a determinant $$\det\{a_{ik}\}$$ of order $$2008$$ change if every entry $$a_{ik}$$ is multiplied by $$2008^{i-k}$$? What about a determinant of order $$2007$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(3 points)*. Evaluate

$$
\int_{0}^{2008} x(x - 4)(x - 8)\cdots(x - 2008)\,dx.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(4 points)*. Find the sum of the series

$$
\sum_{n=0}^{\infty} \frac{x^{4n}}{(4n)!}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(4 points)*. Find the locus of the centers of all circles tangent to a given circle and passing through a given point.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(5 points)*. Can the graphs of two distinct solutions of $$y'' + q(x)y = 0$$ (where $$q(x)$$ is continuous) be arranged as shown in the figures below?

<p style="text-align:center;margin:12px 0;">
  <img src="{{ '/public/tuyen-tap/spbpu-yanovich/figures/spbpu-tech-2008-p5-ode-graphs.svg' | relative_url }}" alt="Three pairs of solution graphs for y'' + q(x)y = 0" style="max-width:480px;height:auto;">
</p>
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(6 points)*. Find the general solution *(and any singular solution)* of

$$
5y + (y')^2 = x(x + y').
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 7** *(6 points)*. Prove that for every $$n \in \mathbb{N}$$, the polynomial

$$
x^{18n}(x^5 + 1) + x^{12n+1}(x^2 + 1) + x^{6n+2}(x^2 + 1)
$$

is divisible by $$x^5 + x^4 + x^3 + x^2 + x + 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8** *(7 points)*. Let $$c_1, c_2, \ldots, c_n \in \mathbb{C}$$ be the vertices of a convex $$n$$-gon in the complex plane. Prove that if

$$
\frac{1}{z - c_1} + \frac{1}{z - c_2} + \cdots + \frac{1}{z - c_n} = 0,
$$

then $$z$$ lies inside (or on the boundary of) this convex $$n$$-gon.
</div>

<div class="textbook-statement" markdown="1">
**Problem 9** *(7 points)*. All off-diagonal entries of a real square matrix are fixed. Prove that one can fill the diagonal entries with $$0$$s and $$1$$s so that the resulting matrix is invertible.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10** *(7 points)*. Evaluate

$$
\int_{0}^{\infty}\int_{0}^{\infty} \lvert \ln x - \ln y \rvert e^{-(x+y)}\,dx\,dy.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 11** *(9 points)*. Show that for any fixed integer $$m \geqslant 2$$, the series

$$
1 + \frac{1}{2} + \cdots + \frac{1}{m - 1} - \frac{x}{m} + \frac{1}{m + 1} + \cdots + \frac{1}{2m - 1} - \frac{x}{2m} + \frac{1}{2m + 1} + \cdots + \frac{1}{3m - 1} - \frac{x}{3m} + \cdots
$$

converges for only one value of $$x$$, and find its sum for that value.
</div>

<div class="textbook-statement" markdown="1">
**Problem 12** *(10 points)*. Let $$A$$ and $$B$$ be $$n \times n$$ Hermitian matrices satisfying $$A^2 = A$$, $$B^2 = B$$, and $$AB = -BA$$. For any column vector $$X \in \mathbb{C}^n$$ with $$X^* X = 1$$, prove that

$$
(X^* A X)^2 + (X^* B X)^2 \leqslant 1.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

For any order $$N$$, factor $$N^i$$ out of row $$i$$ and $$N^{-k}$$ out of column $$k$$:

$$
\det\{N^{i-k} a_{ik}\} = \left(\prod_{i=1}^{N} N^i\right)\left(\prod_{k=1}^{N} N^{-k}\right)\det\{a_{ik}\} = \det\{a_{ik}\}.
$$

Thus the determinant is **unchanged** for both $$N = 2008$$ and $$N = 2007$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

Substitute $$y = x - 1004$$. The integral becomes

$$
\int_{-1004}^{1004} y(y^2 - 4^2)(y^2 - 8^2)\cdots(y^2 - 1004^2)\,dy = 0,
$$

as it integrates an odd function over a symmetric interval.
</details>

<details markdown="1">
<summary>Problem 3</summary>

Averaging the Maclaurin series of $$\cosh x$$ and $$\cos x$$ cancels all odd-$$k$$ terms:

$$
\sum_{n=0}^{\infty} \frac{x^{4n}}{(4n)!} = \frac{\cosh x + \cos x}{2}.
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

Let $$(O, r)$$ be the given circle and $$A$$ the given point:

- **$$A$$ on $$(O, r)$$:** the **line $$OA$$ minus points $$O$$ and $$A$$**.
- **$$A$$ inside $$(O, r)$$:** internal tangency requires $$\lvert O_1 A \rvert + \lvert O_1 O \rvert = r$$, an **ellipse** with foci $$O, A$$ and major axis $$r$$.
- **$$A$$ outside $$(O, r)$$:** external or internal tangency requires $$\big\lvert \lvert O_1 O \rvert - \lvert O_1 A \rvert \big\rvert = r$$, a **hyperbola** with foci $$O, A$$ and transverse axis $$r$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

- **(a) No.** At the point of tangency $$x_0$$, both solutions share the same values of $$y(x_0)$$ and $$y'(x_0)$$, contradicting the uniqueness theorem for the Cauchy problem.
- **(b) Yes.** For $$q(x) = -1$$, $$y'' - y = 0$$ has solutions $$y = c_1 e^x + c_2 e^{-x}$$; choosing two distinct pairs $$(c_1, c_2)$$ with $$c_1, c_2 > 0$$ gives two U-shaped graphs intersecting transversely.
- **(c) No.** At the intersection $$x_0$$, the graphs have opposite concavities (nonzero $$y''$$ of opposite signs), contradicting $$y''(x_0) = -q(x_0)y(x_0)$$.
</details>

<details markdown="1">
<summary>Problem 6</summary>

Set $$p = y'$$ and differentiate $$5y + p^2 = x^2 + xp$$ with respect to $$x$$:

$$
(p' + 2)(2p - x) = 0.
$$

- If $$p' = -2$$, then $$p = -2x + C$$, yielding the general solution $$y = -x^2 + Cx - \dfrac{C^2}{5}$$.
- If $$p = \dfrac{x}{2}$$, substituting gives the singular solution $$y = \dfrac{x^2}{4}$$.
</details>

<details markdown="1">
<summary>Problem 7</summary>

Let $$P_1(x) = x^5 + x^4 + x^3 + x^2 + x + 1 = \dfrac{x^6 - 1}{x - 1}$$. Every root $$x_0$$ of $$P_1$$ is simple and satisfies $$x_0^6 = 1$$, so $$x_0^{18n} = x_0^{12n} = x_0^{6n} = 1$$. Evaluating the given polynomial at $$x_0$$ gives

$$
(x_0^5 + 1) + x_0(x_0^2 + 1) + x_0^2(x_0^2 + 1) = P_1(x_0) = 0.
$$

Hence it is divisible by $$P_1(x)$$.
</details>

<details markdown="1">
<summary>Problem 8</summary>

Let $$P(z) = \prod_{i=1}^{n}(z - c_i)$$. Then $$\dfrac{P'(z)}{P(z)} = \sum_{i=1}^{n} \dfrac{1}{z - c_i}$$, so $$z$$ is a root of $$P'(z)$$. By the **Gauss–Lucas theorem**, all roots of $$P'$$ lie in the convex hull of the roots of $$P$$, i.e., in the convex $$n$$-gon with vertices $$c_1, \ldots, c_n$$.
</details>

<details markdown="1">
<summary>Problem 9</summary>

Proceed by induction on the order $$n$$. The base case $$n = 1$$ is immediate (pick $$1$$). For the inductive step, place $$x$$ at entry $$(1, 1)$$ and apply the inductive hypothesis to the trailing $$(n - 1) \times (n - 1)$$ minor $$M$$ so that $$M \neq 0$$. Expanding along the first row gives $$\det A = xM + R$$, where $$R$$ is independent of $$x$$. Since $$M \neq 0$$, at least one of $$x = 0$$ or $$x = 1$$ yields $$\det A \neq 0$$.
</details>

<details markdown="1">
<summary>Problem 10</summary>

By symmetry across $$y = x$$:

$$
I = 2\int_{0}^{\infty}\int_{0}^{x} \ln\!\left(\frac{x}{y}\right) e^{-(x+y)}\,dy\,dx.
$$

Substituting $$y = tx$$ ($$t \in (0, 1)$$) and swapping the order of integration (Tonelli's theorem):

$$
I = -2\int_{0}^{1} \ln t \left(\int_{0}^{\infty} x e^{-(1+t)x}\,dx\right) dt = -2\int_{0}^{1} \frac{\ln t}{(1 + t)^2}\,dt.
$$

Integrating by parts gives

$$
I = 2\lim_{\varepsilon \to 0^+}\left[\frac{\ln t}{1 + t} - \ln t + \ln(1 + t)\right]_{\varepsilon}^{1} = 2\ln 2.
$$
</details>

<details markdown="1">
<summary>Problem 11</summary>

Grouping terms into blocks of length $$m$$ gives partial sums

$$
S_n(x) = H_{nm} - \frac{1 + x}{m} H_n.
$$

Using $$H_N = \ln N + \gamma + o(1)$$:

$$
S_n(x) = \left(1 - \frac{1 + x}{m}\right)\ln n + \ln m + \gamma\left(1 - \frac{1 + x}{m}\right) + o(1).
$$

This converges if and only if $$1 - \dfrac{1 + x}{m} = 0$$, i.e. $$x = m - 1$$, with limit $$\ln m$$. Since every term in block $$n$$ tends to $$0$$ as $$n \to \infty$$ and each block has fixed length $$m$$, the ungrouped series also converges solely at $$x = m - 1$$ to $$\ln m$$.
</details>

<details markdown="1">
<summary>Problem 12</summary>

Both $$A$$ and $$B$$ are orthogonal projections. Because $$AB = -BA$$, we also have $$(A + B)^* = A + B$$ and $$(A + B)^2 = A^2 + AB + BA + B^2 = A + B$$, so $$A + B$$ is an orthogonal projection as well.

For any orthogonal projection $$Q$$ and any unit vector $$X$$, $$X^* Q X = \lVert Q X \rVert^2 \in [0, 1]$$. Hence $$(X^* A X)^2 \leqslant X^* A X$$ and $$(X^* B X)^2 \leqslant X^* B X$$, so

$$
(X^* A X)^2 + (X^* B X)^2 \leqslant X^* A X + X^* B X = X^*(A + B)X = \lVert (A + B)X \rVert^2 \leqslant \lVert X \rVert^2 = 1.
$$

*(Note: the source PDF mistakenly wrote the Frobenius norm formula while claiming $$\|A\| = 1$$; the direct proof via $$X^* Q X = \|QX\|^2 \leqslant \|X\|^2$$ holds rigorously for all ranks, including $$A = 0$$.)*
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2007/' | relative_url }}">&larr; SPb Tech 2007</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-formulas/' | relative_url }}">Part 3 · Formulas &amp; Theorems &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 2.5 (pp. 64–71). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

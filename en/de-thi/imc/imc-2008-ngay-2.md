---
layout: page
title: "IMC 2008, Day 2 (28 July 2008)"
lang: en
permalink: /en/de-thi/imc/imc-2008-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2008, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, 28 July 2008, Blagoevgrad, Bulgaria &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 6 problems, numbered from 1 to 6. The problems and official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$n, k$$ be positive integers and suppose that $$x^{2k} - x^k + 1$$ divides $$x^{2n} + x^n + 1$$. Prove that $$x^{2k} + x^k + 1$$ also divides $$x^{2n} + x^n + 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Two distinct ellipses share one focus. Prove that they have at most two points in common.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$n$$ be a positive integer. Prove that $$2^{n-1}$$ divides

$$
\sum_{0 \leqslant k < n/2} \binom{n}{2k + 1} 5^k.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$f(x), g(x) \in \mathbb{Z}[x]$$ be nonconstant polynomials with integer coefficients such that $$g(x)$$ divides $$f(x)$$ in $$\mathbb{Z}[x]$$. Prove that if $$f(x) - 2008$$ has at least $$81$$ distinct integer roots, then $$\deg g > 5$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$n$$ be a positive integer, and define the $$n \times n$$ matrix $$A = (a_{ij})_{1 \leqslant i, j \leqslant n}$$ by

$$
a_{ij} = \begin{cases}
1 & \text{if } i + j \text{ is prime,} \\
0 & \text{otherwise.}
\end{cases}
$$

Prove that $$\lvert \det A \rvert = k^2$$ for some integer $$k$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$\mathcal{H}$$ be an infinite-dimensional real Hilbert space, let $$d > 0$$, and suppose $$S \subset \mathcal{H}$$ is a set (not necessarily countable) such that every two distinct points of $$S$$ are at distance $$d$$. Prove that there exists $$y \in \mathcal{H}$$ such that

$$
\left\{\frac{\sqrt{2}}{d}(x - y) : x \in S\right\}
$$

is an orthonormal system in $$\mathcal{H}$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** Set $$f(x) = x^{2n} + x^n + 1$$, $$g(x) = x^{2k} - x^k + 1$$, and $$h(x) = x^{2k} + x^k + 1$$. The complex number $$x_1 = \cos\left(\frac{\pi}{3k}\right) + i\sin\left(\frac{\pi}{3k}\right)$$ satisfies $$g(x_1) = 0$$, hence $$f(x_1) = 0$$ since $$g \mid f$$.

Put $$\alpha = \frac{\pi n}{3k}$$. Then

$$
0 = x_1^{2n} + x_1^n + 1 = (\cos 2\alpha + i\sin 2\alpha) + (\cos \alpha + i\sin \alpha) + 1 = (2\cos \alpha + 1)(\cos \alpha + i\sin \alpha),
$$

so $$2\cos \alpha + 1 = 0$$, i.e., $$\alpha = \pm \frac{2\pi}{3} + 2\pi c$$ for some $$c \in \mathbb{Z}$$.

The polynomial $$h(x) = \frac{x^{3k} - 1}{x^k - 1}$$ has distinct roots of the form $$x_2 = \cos\frac{2\pi s}{3k} + i\sin\frac{2\pi s}{3k}$$ with $$s = 3a \pm 1$$ ($$a \in \mathbb{Z}$$). For each such root,

$$
f(x_2) = x_2^{2n} + x_2^n + 1 = (2\cos 2s\alpha + 1)(\cos 2s\alpha + i\sin 2s\alpha) = 0,
$$

because $$2\cos(2s\alpha) + 1 = 2\cos\bigl(\frac{4\pi s}{3}\bigr) + 1 = 2\cos\bigl(\frac{4\pi}{3}(3a \pm 1)\bigr) + 1 = 0$$. Thus every root of $$h$$ is a root of $$f$$, and since $$h$$ has simple roots, $$h \mid f$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** Recall the focus–directrix characterization of an ellipse: given a focus $$F$$ and directrix $$\ell$$, the ellipse consists of all points $$X$$ with $$FX = e \cdot d(X, \ell)$$, where $$0 < e < 1$$ is the eccentricity.

If $$X$$ lies on both ellipses sharing focus $$F$$ with directrices $$\ell_1, \ell_2$$ and eccentricities $$e_1, e_2$$, then

$$
e_1 \cdot l_1(X) = FX = e_2 \cdot l_2(X),
$$

where $$l_1, l_2$$ are normalized linear functions defining $$\ell_1, \ell_2$$ chosen positive at $$F$$ (since each ellipse lies on the same side of its directrix as $$F$$). Thus all intersection points lie on the single line $$e_1 l_1(X) - e_2 l_2(X) = 0$$. (This equation is non-degenerate because the ellipses are distinct.) A line intersects an ellipse in at most two points.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** By Binet's formula for the $$n$$-th Fibonacci number,

$$
F_n = \frac{1}{\sqrt{5}}\left(\left(\frac{1 + \sqrt{5}}{2}\right)^n - \left(\frac{1 - \sqrt{5}}{2}\right)^n\right).
$$

Expanding by the binomial theorem cancels all even powers of $$\sqrt{5}$$ and yields

$$
F_n = \frac{1}{2^{n-1}} \sum_{0 \leqslant k < n/2} \binom{n}{2k + 1} 5^k.
$$

Since $$F_n$$ is an integer, $$2^{n-1}$$ divides $$\sum_{0 \leqslant k < n/2} \binom{n}{2k + 1} 5^k$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Write $$f(x) = g(x)h(x)$$ with $$h(x) \in \mathbb{Z}[x]$$. Let $$a_1, \ldots, a_{81}$$ be $$81$$ distinct integer roots of $$f(x) - 2008$$. Then $$g(a_i)h(a_i) = 2008$$ for each $$i$$, so every $$g(a_i)$$ is an integer divisor of $$2008$$.

Since $$2008 = 2^3 \cdot 251$$ (with $$2$$ and $$251$$ prime), $$2008$$ has exactly $$2 \cdot (3 + 1)(1 + 1) = 16$$ integer divisors (counting both positive and negative ones). Because $$81 > 16 \cdot 5$$, the pigeonhole principle guarantees at least $$6$$ indices where $$g(a_i)$$ takes the same value $$c$$. Then $$g(x) - c$$ is a nonconstant polynomial with at least $$6$$ distinct roots, so $$\deg g = \deg(g - c) \geqslant 6 > 5$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** Call a $$(2k - 1) \times (2k - 1)$$ matrix of *type (B)* if its nonzero entries occur only where $$i + j$$ is odd:

$$
\begin{pmatrix}
0 & b_{12} & 0 & \ldots & b_{1,2k-2} & 0 \\
b_{21} & 0 & b_{23} & \ldots & 0 & b_{2,2k-1} \\
0 & b_{32} & 0 & \ldots & b_{3,2k-2} & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
b_{2k-2,1} & 0 & b_{2k-2,3} & \ldots & 0 & b_{2k-2,2k-1} \\
0 & b_{2k-1,2} & 0 & \ldots & b_{2k-1,2k-2} & 0
\end{pmatrix}.
$$

Every type-(B) matrix has determinant $$0$$, because its $$k$$ odd-indexed columns are supported on only $$k - 1$$ even-indexed rows and are therefore linearly dependent.

Call a $$2k \times 2k$$ matrix $$C'$$ of *type (C)* if it has the form

$$
C' = \begin{pmatrix}
0 & c_{11} & 0 & c_{12} & \ldots & 0 & c_{1,k} \\
c_{11} & 0 & c_{12} & 0 & \ldots & c_{1,k} & 0 \\
0 & c_{21} & 0 & c_{22} & \ldots & 0 & c_{2,k} \\
c_{21} & 0 & c_{22} & 0 & \ldots & c_{2,k} & 0 \\
\vdots & \vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
0 & c_{k,1} & 0 & c_{k,2} & \ldots & 0 & c_{k,k} \\
c_{k,1} & 0 & c_{k,2} & 0 & \ldots & c_{k,k} & 0
\end{pmatrix}.
$$

Grouping odd-indexed rows/columns before even-indexed rows/columns gives

$$
\lvert \det C' \rvert = \left\lvert \det \begin{pmatrix} C & 0 \\ 0 & C \end{pmatrix} \right\rvert = \lvert \det C \rvert^2,
$$

where $$C = (c_{ij})_{1 \leqslant i, j \leqslant k}$$. Hence $$\lvert \det C' \rvert$$ is a perfect square.

Now let $$X'$$ be obtained from $$A$$ by replacing row $$1$$ with $$(1, 0, \ldots, 0)$$, and let $$Y$$ be obtained from $$A$$ by replacing $$a_{11} = 1$$ with $$0$$. By multilinearity in the first row, $$\det A = \det X' + \det Y = \det X + \det Y$$, where $$X$$ is the $$(n - 1) \times (n - 1)$$ bottom-right submatrix of $$A$$.
- If $$n$$ is odd, $$X$$ is of type (C) and $$Y$$ is of type (B), so $$\lvert \det A \rvert = \lvert \det X \rvert$$ is a perfect square.
- If $$n$$ is even, $$X$$ is of type (B) and $$Y$$ is of type (C), so $$\lvert \det A \rvert = \lvert \det Y \rvert$$ is a perfect square.

*(Remark: the set of primes may be replaced by any subset of $$\{2\} \cup \{3, 5, 7, 9, 11, \ldots\}$$.)*
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** For any orthonormal system $$\mathcal{B} \subset \mathcal{H}$$, the set $$\{(d/\sqrt{2})e : e \in \mathcal{B}\}$$ has all pairwise distances equal to $$d$$. Conversely, for any four distinct points $$x_1, x_2, x_3, x_4 \in S$$, we have

$$
\begin{aligned}
\langle x_2 - x_1, x_2 - x_1 \rangle &= d^2, \\
\langle x_2 - x_1, x_3 - x_1 \rangle &= \frac{1}{2}\bigl(\lVert x_2 - x_1 \rVert^2 + \lVert x_3 - x_1 \rVert^2 - \lVert x_2 - x_3 \rVert^2\bigr) = \frac{1}{2}d^2, \\
\langle x_2 - x_1, x_4 - x_3 \rangle &= \frac{1}{2}d^2 - \frac{1}{2}d^2 = 0.
\end{aligned}
$$

Hence all inner products among finite linear combinations $$\sum \lambda_i x_i$$ with $$\sum \lambda_i = 0$$ are independent of $$\mathcal{H}$$ and $$S$$, and can be computed using the standard model $$\{(d/\sqrt{2})e_i\} \subset \mathbb{R}^n$$.

**Case 1: $$S = \{x_1, \ldots, x_n\}$$ is finite.**

Put $$x = \frac{1}{n}(x_1 + \cdots + x_n)$$. Since $$\dim \mathcal{H} = \infty$$, choose a nonzero vector $$z \in [\operatorname{span}(x_1 - x, \ldots, x_n - x)]^\perp$$ and set $$y = x + \lambda z$$. For $$i \neq j$$,

$$
\langle x_i - y, x_j - y \rangle = \langle x_i - x, x_j - x \rangle + \lambda^2 \lVert z \rVert^2.
$$

From the standard model in $$\mathbb{R}^n$$,

$$
\langle x_1 - x, x_2 - x \rangle = \frac{d^2}{2}\left(\frac{2}{n}\left(\frac{1}{n} - 1\right) + \frac{n - 2}{n^2}\right) = -\frac{d^2}{2n}.
$$

Choosing $$\lambda = \frac{d}{\sqrt{2n}\lVert z \rVert}$$ makes all vectors $$\frac{\sqrt{2}}{d}(x_i - y)$$ pairwise orthogonal and of unit length (since $$\lVert x_i - x \rVert^2 = \frac{d^2}{2}\frac{n - 1}{n}$$).

**Case 2: $$S$$ is infinite.**

Pick a countably infinite sequence $$T = \{x_1, x_2, \ldots\} \subset S$$ and define

$$
y_n = \frac{1}{n}(x_1 + \cdots + x_n).
$$

For $$m > n$$, computing in the standard model $$\mathbb{R}^m$$ gives

$$
\lVert y_m - y_n \rVert^2 = \frac{d^2}{2}\left(\frac{n(m - n)^2}{m^2 n^2} + \frac{m - n}{m^2}\right) = \frac{d^2}{2}\left(\frac{1}{n} - \frac{1}{m}\right) \to 0 \quad (m, n \to \infty).
$$

Thus $$(y_n)$$ is Cauchy in $$\mathcal{H}$$, and by completeness converges to some $$y \in \mathcal{H}$$. For fixed distinct $$n, p$$ and $$m > \max(n, p)$$,

$$
\lVert x_n - y_m \rVert^2 = \frac{d^2}{2} \cdot \frac{m - 1}{m} \to \frac{d^2}{2}, \qquad \langle x_n - y_m, x_p - y_m \rangle = -\frac{d^2}{2m} \to 0 \quad (m \to \infty).
$$

Hence $$\left\{\frac{\sqrt{2}}{d}(x_n - y) : n \in \mathbb{N}\right\}$$ is orthonormal.

Finally, for any two distinct points $$x', x'' \in S \setminus T$$, applying the same argument to $$T' = \{x', x'', x_1, x_2, \ldots\}$$ produces the exact same limit:

$$
\lim_{n \to \infty} \frac{x' + x'' + x_1 + \cdots + x_n}{n + 2} = \lim_{n \to \infty} \frac{x_1 + \cdots + x_n}{n} = y.
$$

Therefore $$\left\{\frac{\sqrt{2}}{d}(x' - y), \frac{\sqrt{2}}{d}(x'' - y)\right\} \cup \left\{\frac{\sqrt{2}}{d}(x_n - y) : n \in \mathbb{N}\right\}$$ is orthonormal. As this holds for all distinct $$x', x'' \in S \setminus T$$, the entire set $$\left\{\frac{\sqrt{2}}{d}(x - y) : x \in S\right\}$$ is an orthonormal system in $$\mathcal{H}$$.
</details>

<p class="mp-credit">Source: IMC 2008, Blagoevgrad, Bulgaria, Day 2, July 28, 2008, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

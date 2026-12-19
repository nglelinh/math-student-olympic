---
layout: page
title: "SPbPU Student Mathematics Olympiad 2008"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-2008/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPbPU 2008</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 1.5 &middot; 11 problems, with solutions
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2008 SPbPU student mathematics olympiad consists of 11 problems (3 to 20 points) covering power series sums, ellipse tangent geometry, shifted determinants, matrix ODEs, a determinantal Rolle's theorem, Bernoulli ODEs, Lebesgue measure, recurrence ratios, a 3D Gaussian integral, and the equivalence of norms on finite-dimensional spaces.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(3 points)*. Find the sum of the series

$$
\sum_{n=1}^{\infty} \frac{n^2 + 1}{n(n + 1)\,2^n}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(3 points)*. On the ellipse $$\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} = 1$$, find a point $$(x_0, y_0)$$ such that the area of the triangle bounded by the tangent line at that point and the coordinate axes is minimal.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(3 points)*. Evaluate the $$n \times n$$ determinant with entries $$a_{ii} = 5$$ and $$a_{ij} = 2$$ for $$i \neq j$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(5 points)*. Find the matrix $$X(t)$$ satisfying

$$
X'(t) = A X(t) - X(t) A, \qquad X(0) = B, \qquad A = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}, \quad B = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(5 points)*. Let $$f, g, h \in C^1[a, b]$$. Prove that there exists $$c \in (a, b)$$ such that

$$
\begin{vmatrix}
f(a) & g(a) & h(a) \\
f(b) & g(b) & h(b) \\
f'(c) & g'(c) & h'(c)
\end{vmatrix} = 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(6 points)*. Find the general solution of the differential equation

$$
2y' + e^{2y} = x.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 7** *(7 points)*. Let $$A_1, A_2, \ldots, A_n$$ be measurable subsets of $$[0, 1]$$ such that the sum of their Lebesgue measures satisfies

$$
\mu(A_1) + \mu(A_2) + \cdots + \mu(A_n) > n - 1.
$$

Prove that $$\mu\!\left(\displaystyle\bigcap_{i=1}^{n} A_i\right) > 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8** *(7 points)*. Two sequences $$P_n$$ and $$Q_n$$ ($$n = 0, 1, 2, \ldots$$) satisfy the recurrence $$D_{n+1} = D_n + a D_{n-1}$$ with initial conditions $$P_0 = 0, P_1 = a$$ and $$Q_0 = 1, Q_1 = 1$$, respectively. Prove that for all $$a \geqslant -\dfrac{1}{4}$$,

$$
\lim_{n \to \infty} \frac{P_n}{Q_n} = \frac{\sqrt{1 + 4a} - 1}{2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 9** *(7 points)*. Does there exist a sequence $$a_n \neq 0$$ such that both $$\displaystyle\sum_{n=1}^{\infty} a_n$$ and $$\displaystyle\sum_{n=1}^{\infty} \frac{1}{n^2 a_n}$$ converge? Does there exist a positive sequence $$a_n > 0$$ with this property?
</div>

<div class="textbook-statement" markdown="1">
**Problem 10** *(10 points)*. Evaluate the improper triple integral

$$
\int_{-\infty}^{+\infty}\int_{-\infty}^{+\infty}\int_{-\infty}^{+\infty} e^{-(6x_1^2 + 5x_2^2 + 7x_3^2 - 4x_1 x_2 + 4x_1 x_3)}\, dx_1\, dx_2\, dx_3.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 11** *(20 points)*. Let $$L$$ be a finite-dimensional linear space and let $$\lVert \cdot \rVert_1$$ and $$\lVert \cdot \rVert_2$$ be any two norms on $$L$$. Prove that they are equivalent, i.e., there exist constants $$c_1, c_2 > 0$$ such that

$$
c_1 \lVert x \rVert_1 \leqslant \lVert x \rVert_2 \leqslant c_2 \lVert x \rVert_1, \qquad \forall x \in L.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Decompose the general term:

$$
\frac{n^2 + 1}{n(n + 1)\,2^n} = \frac{1}{2^n} + \frac{1}{n\,2^n} - \frac{2}{(n + 1)\,2^n}.
$$

Using the series for $$\ln(1 + x)$$, we obtain

$$
\sum_{n=1}^{\infty} \frac{1}{2^n} = 1, \qquad \sum_{n=1}^{\infty} \frac{1}{n\,2^n} = \ln 2, \qquad \sum_{n=1}^{\infty} \frac{2}{(n + 1)\,2^n} = -2 + 4\ln 2.
$$

Therefore the sum equals $$1 + \ln 2 - (-2 + 4\ln 2) = 3 - 3\ln 2$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

The tangent line at $$(x_0, y_0)$$ is $$\dfrac{x x_0}{a^2} + \dfrac{y y_0}{b^2} = 1$$, with axis intercepts $$\bar{x} = a^2/x_0$$ and $$\bar{y} = b^2/y_0$$. The triangle area is

$$
S = \frac{a^2 b^2}{2\lvert x_0 y_0 \rvert}.
$$

By symmetry consider the first quadrant. Minimizing $$S$$ is equivalent to maximizing $$x_0 y_0 = b x_0 \sqrt{1 - x_0^2/a^2}$$, i.e., maximizing $$x_0^2 - x_0^4/a^2$$, which occurs at $$x_0 = a/\sqrt{2}$$, $$y_0 = b/\sqrt{2}$$. By symmetry, the four minimizing points are $$\left(\pm\dfrac{a}{\sqrt{2}},\; \pm\dfrac{b}{\sqrt{2}}\right)$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

Set $$A_0 = \operatorname{diag}(3, 3, \ldots, 3)$$, so $$A$$ is obtained from $$A_0$$ by adding $$2$$ to every entry. By the shifted-determinant formula,

$$
\det A = \det A_0 + 2\sum_{i,j=1}^{n} A_{ij} = 3^n + 2n \cdot 3^{n-1} = 3^{n-1}(3 + 2n).
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

Writing $$X(t) = \begin{pmatrix} x_1 & x_2 \\ x_3 & x_4 \end{pmatrix}$$, the equation $$X' = AX - XA$$ gives

$$
\dot{x}_1 = x_3 + x_2, \qquad \dot{x}_2 = \dot{x}_3 = x_4 - x_1, \qquad \dot{x}_4 = -x_2 - x_3.
$$

From $$\dot{x}_2 - \dot{x}_3 = 0$$, $$\dot{x}_1 + \dot{x}_4 = 0$$, and $$X(0) = B$$, we get $$x_3 = x_2$$ and $$x_4 = 2 - x_1$$. Thus $$\dot{x}_1 = 2x_2$$ and $$\dot{x}_2 = 2 - 2x_1$$, yielding $$\ddot{x}_1 + 4x_1 = 4$$ with $$x_1(0) = 1$$, $$\dot{x}_1(0) = 2$$. Hence $$x_1(t) = 1 + \sin 2t$$, $$x_2(t) = x_3(t) = \cos 2t$$, and $$x_4(t) = 1 - \sin 2t$$:

$$
X(t) = \begin{pmatrix} 1 + \sin 2t & \cos 2t \\ \cos 2t & 1 - \sin 2t \end{pmatrix}.
$$
</details>

<details markdown="1">
<summary>Problem 5</summary>

Consider

$$
F(x) = \begin{vmatrix}
f(a) & g(a) & h(a) \\
f(b) & g(b) & h(b) \\
f(x) & g(x) & h(x)
\end{vmatrix}.
$$

Clearly $$F \in C^1[a, b]$$ and $$F(a) = F(b) = 0$$. By Rolle's theorem there exists $$c \in (a, b)$$ such that $$F'(c) = 0$$, which gives the desired identity.
</details>

<details markdown="1">
<summary>Problem 6</summary>

Substituting $$z = e^{2y}$$ gives the Bernoulli equation $$z' = xz - z^2$$. Setting $$u = 1/z$$ reduces it to the linear ODE $$u' = -xu + 1$$, whose general solution is

$$
u(x) = e^{-x^2/2}\left(C + \int e^{x^2/2}\, dx\right).
$$

Therefore

$$
y(x) = \frac{x^2}{4} - \frac{1}{2}\ln\!\left(C + \int e^{x^2/2}\, dx\right).
$$
</details>

<details markdown="1">
<summary>Problem 7</summary>

Let $$\overline{A}_i = [0, 1] \setminus A_i$$, so $$\mu(\overline{A}_i) = 1 - \mu(A_i)$$. By De Morgan's law and subadditivity of Lebesgue measure,

$$
\mu\!\left(\bigcap_{i=1}^{n} A_i\right) = 1 - \mu\!\left(\bigcup_{i=1}^{n} \overline{A}_i\right) \geqslant 1 - \sum_{i=1}^{n} \mu(\overline{A}_i) = 1 - n + \sum_{i=1}^{n} \mu(A_i) > 0.
$$
</details>

<details markdown="1">
<summary>Problem 8</summary>

The characteristic equation is $$p^2 - p - a = 0$$ with discriminant $$1 + 4a \geqslant 0$$.

- **Case $$a > -\frac{1}{4}$$:** Two distinct real roots $$p_{1,2} = \dfrac{1 \mp \sqrt{1 + 4a}}{2}$$ satisfy $$\lvert p_1 \rvert < p_2$$. Using the initial conditions,

$$
P_n = \frac{a}{p_1 - p_2}(p_1^n - p_2^n), \qquad Q_n = \frac{1}{p_1 - p_2}(p_1^{n+1} - p_2^{n+1}),
$$

so $$\lim_{n \to \infty} \dfrac{P_n}{Q_n} = \dfrac{a}{p_2} = -p_1 = \dfrac{\sqrt{1 + 4a} - 1}{2}$$.

- **Case $$a = -\frac{1}{4}$$:** Double root $$p = \frac{1}{2}$$ gives $$P_n = -\dfrac{n}{2^{n+1}}$$ and $$Q_n = \dfrac{1 + n}{2^n}$$, so $$\lim_{n \to \infty} \dfrac{P_n}{Q_n} = -\dfrac{1}{2} = \dfrac{\sqrt{1 + 4a} - 1}{2}$$.
</details>

<details markdown="1">
<summary>Problem 9</summary>

- **Arbitrary sign: Yes.** For example, $$a_n = \dfrac{(-1)^n}{n}$$, for which both $$\sum a_n$$ and $$\sum \dfrac{1}{n^2 a_n}$$ equal the convergent alternating harmonic series.
- **Positive sequence: No.** If $$a_n > 0$$, then by AM–GM,

$$
a_n + \frac{1}{n^2 a_n} \geqslant \frac{2}{n}.
$$

Since $$\sum \dfrac{2}{n}$$ diverges, the two series cannot both converge.
</details>

<details markdown="1">
<summary>Problem 10</summary>

The symmetric matrix of the quadratic form is

$$
A = \begin{pmatrix} 6 & -2 & 2 \\ -2 & 5 & 0 \\ 2 & 0 & 7 \end{pmatrix},
$$

whose eigenvalues are $$\lambda_1 = 3$$, $$\lambda_2 = 6$$, and $$\lambda_3 = 9$$. An orthogonal change of variables (with Jacobian $$\lvert J \rvert = 1$$) diagonalizes the exponent, splitting the integral into three Euler–Poisson integrals:

$$
I = \sqrt{\frac{\pi}{6}}\cdot\sqrt{\frac{\pi}{9}}\cdot\sqrt{\frac{\pi}{3}} = \sqrt{\frac{\pi^3}{162}}.
$$
</details>

<details markdown="1">
<summary>Problem 11</summary>

It suffices to show that any norm $$\lVert \cdot \rVert_1$$ is equivalent to the Euclidean norm $$\lVert x \rVert = \sqrt{x_1^2 + \cdots + x_n^2}$$ with respect to a fixed basis of $$L$$. On the compact unit sphere $$S = \{x \in L : \lVert x \rVert = 1\}$$, the continuous function $$f(x) = \lVert x \rVert_1$$ attains its minimum $$A > 0$$ and maximum $$B$$. For every $$x \in L \setminus \{0\}$$, applying $$A \leqslant f(x/\lVert x \rVert) \leqslant B$$ gives

$$
A\lVert x \rVert \leqslant \lVert x \rVert_1 \leqslant B\lVert x \rVert,
$$

which also holds trivially for $$x = 0$$. Transitivity then yields the equivalence of any two norms $$\lVert \cdot \rVert_1$$ and $$\lVert \cdot \rVert_2$$.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-2007/' | relative_url }}">&larr; SPbPU 2007</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2004/' | relative_url }}">SPb Tech 2004 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 1.5 (pp. 29–37). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

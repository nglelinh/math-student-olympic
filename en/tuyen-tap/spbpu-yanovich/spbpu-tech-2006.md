---
layout: page
title: "Saint Petersburg Technical Universities Student Olympiad 2006"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-tech-2006/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPb Tech 2006</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 2.3 &middot; 12 problems, with solutions
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2006 Saint Petersburg inter-university student mathematics olympiad for technical universities (Part 2, Section 2.3) contains 12 problems (worth 2 to 8 points) covering an integral equation, squeeze-theorem limit, diagonal matrix decomposition, trace of a commutator, geometric extrema on a parabola and ellipse, negative power of $$E - A$$, dyadic exponential series, recurrence for derivatives of $$\arctan x$$, L'Hôpital's rule, monotone integral inequality, and Euler's differential equation.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(2 points)*. Find a continuous function $$f(x)$$ such that

$$
\int_{-x}^{0} f(x + t)\,\frac{dt}{e^x + e^{-t}} = \frac{1}{1 + e^x}, \qquad \forall x \in \mathbb{R}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(2 points)*. Evaluate the limit

$$
\lim_{n \to \infty} \left(\frac{1}{\sqrt{n^4 + 1}} + \frac{2}{\sqrt{n^4 + 2}} + \cdots + \frac{n}{\sqrt{n^4 + n}}\right).
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(2 points)*. Prove that any nonzero $$n \times n$$ diagonal matrix (with $$n > 1$$) can be written as the sum of two matrices, each having determinant $$1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(4 points)*. Let $$X$$ and $$Y$$ be $$n \times n$$ matrices, with $$X$$ invertible. Can their commutator $$XY - YX$$ be equal to $$X$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(5 points)*. Find a point on the parabola $$y^2 = 2px$$ ($$p > 0$$) such that the normal line to the parabola at this point cuts off a segment of minimum area.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(5 points)*. Let $$A$$ be the $$n \times n$$ matrix ($$n = 2006$$) with all entries equal to $$1$$, and let $$E$$ be the identity matrix of the same order. Find $$(E - A)^{-2006}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7** *(7 points)*. Find the sum of the series

$$
\sum_{n=1}^{\infty} \frac{a_n}{e^{a_n x} + 1} \qquad (x > 0),
$$

where $$a_1 = 1$$ and $$a_{n+1} = 2a_n$$ for $$n = 1, 2, \ldots$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 8** *(8 points)*. Let $$P_n(x)$$ be the degree-$$n$$ polynomial defined by

$$
\frac{P_n(x)}{(1 + x^2)^{n+1}} = \left(\frac{1}{1 + x^2}\right)^{(n)}.
$$

Prove that

$$
P_{n+1}(x) + 2x(n + 1)P_n(x) + n(n + 1)(1 + x^2)P_{n-1}(x) = 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 9** *(8 points)*. Let $$f(x)$$ be twice continuously differentiable on $$\mathbb{R}$$ such that

$$
\lvert f''(x) + 2xf'(x) + (x^2 + 1)f(x) \rvert \leqslant 1, \qquad \forall x \in \mathbb{R}.
$$

Find $$\displaystyle\lim_{x \to \infty} f(x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10** *(8 points)*. A light source $$S$$ moves along the line $$x + y = 2\sqrt{a^2 + b^2}$$. At what position of $$S$$ does the shadow cast by the ellipse $$\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} = 1$$ onto the line $$x + y = -2\sqrt{a^2 + b^2}$$ have minimum length?
</div>

<div class="textbook-statement" markdown="1">
**Problem 11** *(8 points)*. Let $$g \in C^1[0, 2)$$ with $$g'(x) \geqslant 0$$ for all $$x \in [0, 2)$$. Prove that for every $$n \in \mathbb{N}$$,

$$
\int_{1}^{\frac{2}{n+1}} g(x)\,dx + \int_{1}^{\frac{4}{n+1}} g(x)\,dx + \int_{1}^{\frac{6}{n+1}} g(x)\,dx + \cdots + \int_{1}^{\frac{2n}{n+1}} g(x)\,dx \geqslant 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 12** *(8 points)*. Solve the initial value problem

$$
4y^2 y'' = x(y')^3, \qquad y(1) = 1, \quad y'(1) = 2.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Setting $$x = 0$$ gives $$0 = \frac{1}{1 + e^0} = \frac{1}{2}$$, a contradiction. Thus **no such continuous function** exists.
</details>

<details markdown="1">
<summary>Problem 2</summary>

For each $$k \in \{1, \ldots, n\}$$, $$\sqrt{n^4 + 1} \leqslant \sqrt{n^4 + k} \leqslant \sqrt{n^4 + n}$$. Hence

$$
\frac{n(n + 1)}{2\sqrt{n^4 + n}} \leqslant \sum_{k=1}^{n} \frac{k}{\sqrt{n^4 + k}} \leqslant \frac{n(n + 1)}{2\sqrt{n^4 + 1}}.
$$

Both bounds converge to $$\dfrac{1}{2}$$ as $$n \to \infty$$, so by the squeeze theorem the limit is $$\dfrac{1}{2}$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

- **For $$n = 2$$:** any diagonal matrix satisfies

$$
\begin{pmatrix} a & 0 \\ 0 & b \end{pmatrix} = \begin{pmatrix} a & 1 \\ -1 & 0 \end{pmatrix} + \begin{pmatrix} 0 & -1 \\ 1 & b \end{pmatrix},
$$

where both summands have determinant $$1$$.

- **For $$n = 3$$ with $$c \neq 0$$:** if $$c > 0$$, set $$r = \sqrt{2/c}$$:

$$
\begin{pmatrix} a & 0 & 0 \\ 0 & b & 0 \\ 0 & 0 & c \end{pmatrix} = \begin{pmatrix} a & -r & 0 \\ r & 0 & 0 \\ 0 & 0 & c/2 \end{pmatrix} + \begin{pmatrix} 0 & r & 0 \\ -r & b & 0 \\ 0 & 0 & c/2 \end{pmatrix}.
$$

If $$c < 0$$, set $$r = \sqrt{-2/c}$$ and flip the sign of the $$(1,2)$$ entries:

$$
\begin{pmatrix} a & 0 & 0 \\ 0 & b & 0 \\ 0 & 0 & c \end{pmatrix} = \begin{pmatrix} a & r & 0 \\ r & 0 & 0 \\ 0 & 0 & c/2 \end{pmatrix} + \begin{pmatrix} 0 & -r & 0 \\ -r & b & 0 \\ 0 & 0 & c/2 \end{pmatrix}.
$$

In both cases, both summands have determinant $$1$$.

For general $$n > 1$$: if $$n$$ is even, decompose into $$2 \times 2$$ blocks. If $$n$$ is odd ($$n \geqslant 3$$), because the matrix is nonzero, permute the diagonal entries (conjugation by a permutation matrix $$P$$ preserves determinants) so that a nonzero entry $$c$$ sits at position $$(n, n)$$, decompose into $$2 \times 2$$ blocks plus a final $$3 \times 3$$ block with $$c \neq 0$$, and conjugate back by $$P^{-1}$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**No.** If $$XY - YX = X$$, multiplying on the right by $$X^{-1}$$ yields $$XYX^{-1} - Y = E$$. Since $$XYX^{-1}$$ and $$Y$$ are similar, they have the same trace, giving $$\operatorname{tr}(XYX^{-1} - Y) = 0$$, whereas $$\operatorname{tr}(E) = n \neq 0$$, a contradiction.
</details>

<details markdown="1">
<summary>Problem 5</summary>

Let $$M_0(x_0, y_0)$$ lie on $$y^2 = 2px$$; by symmetry take $$y_0 < 0$$. The normal line at $$M_0$$ is

$$
x(y) = -\frac{p}{y_0}y + p + \frac{y_0^2}{2p}.
$$

It intersects the parabola again at ordinate $$y_1 = -\dfrac{2p^2}{y_0} - y_0$$. The enclosed area is

$$
S(y_0) = \int_{y_0}^{y_1} \left(x(y) - \frac{y^2}{2p}\right) dy = \frac{(y_1 - y_0)^3}{12p} = \frac{2}{3p}\left(\frac{p^2}{\vert y_0\vert} + \vert y_0\vert\right)^3.
$$

By AM–GM, $$\dfrac{p^2}{\vert y_0\vert} + \vert y_0\vert \geqslant 2p$$, with equality if and only if $$\vert y_0\vert = p$$, i.e. $$M_0 = \left(\dfrac{p}{2},\, \pm p\right)$$ (minimum area $$\dfrac{16}{3}p^2$$).

*(Note: the source PDF omitted a factor of $$2$$ in $$y_1$$, though its final answer $$\left(\frac{p}{2}, \pm p\right)$$ is exact.)*
</details>

<details markdown="1">
<summary>Problem 6</summary>

Since $$A^2 = nA$$, we have $$(E - A)\left(E - \dfrac{1}{n - 1}A\right) = E$$, so $$(E - A)^{-1} = E - \dfrac{1}{n - 1}A$$. Using $$A^k = n^{k-1}A$$ for $$k \geqslant 1$$ and the binomial theorem:

$$
(E - A)^{-n} = E + \sum_{k=1}^{n} \binom{n}{k}\left(-\frac{1}{n - 1}\right)^k n^{k-1} A = E + \frac{1}{n}\left[\left(\frac{-1}{n - 1}\right)^n - 1\right] A.
$$

For $$n = 2006$$:

$$
(E - A)^{-2006} = E + \frac{1}{2006}\left(\frac{1}{2005^{2006}} - 1\right)A.
$$
</details>

<details markdown="1">
<summary>Problem 7</summary>

With $$a_n = 2^{n-1}$$, the partial sum is

$$
S_N(x) = \sum_{n=1}^{N} \frac{a_n e^{-a_n x}}{1 + e^{-a_n x}} = -\left(\ln \prod_{n=1}^{N}(1 + e^{-2^{n-1}x})\right)'.
$$

Multiplying and dividing by $$(1 - e^{-x})$$ telescopes the product:

$$
\prod_{n=1}^{N}(1 + e^{-2^{n-1}x}) = \frac{1 - e^{-2^N x}}{1 - e^{-x}}.
$$

Differentiating gives

$$
S_N(x) = \frac{e^{-x}}{1 - e^{-x}} - \frac{2^N e^{-2^N x}}{1 - e^{-2^N x}}.
$$

For $$x > 0$$, as $$N \to \infty$$ the second term vanishes, so

$$
S(x) = \frac{e^{-x}}{1 - e^{-x}} = \frac{1}{e^x - 1}.
$$
</details>

<details markdown="1">
<summary>Problem 8</summary>

Differentiating $$(\arctan x)'(1 + x^2) = 1$$ a total of $$n + 1$$ times via the Leibniz rule gives

$$
(\arctan x)^{(n+2)}(1 + x^2) + 2x(n + 1)(\arctan x)^{(n+1)} + n(n + 1)(\arctan x)^{(n)} = 0.
$$

Substituting $$(\arctan x)^{(k+1)} = \dfrac{P_k(x)}{(1 + x^2)^{k+1}}$$ for $$k = n+1, n, n-1$$ and multiplying through by $$(1 + x^2)^{n+1}$$ yields

$$
P_{n+1}(x) + 2x(n + 1)P_n(x) + n(n + 1)(1 + x^2)P_{n-1}(x) = 0.
$$
</details>

<details markdown="1">
<summary>Problem 9</summary>

Observe that $$\big(e^{x^2/2}f(x)\big)'' = e^{x^2/2}\big(f''(x) + 2xf'(x) + (x^2 + 1)f(x)\big)$$. Applying L'Hôpital's rule twice:

$$
\lim_{x \to \infty} f(x) = \lim_{x \to \infty} \frac{e^{x^2/2}f(x)}{e^{x^2/2}} = \lim_{x \to \infty} \frac{e^{x^2/2}(f'(x) + xf(x))}{xe^{x^2/2}} = \lim_{x \to \infty} \frac{f''(x) + 2xf'(x) + (x^2 + 1)f(x)}{x^2 + 1} = 0,
$$

since the numerator is bounded by $$1$$.
</details>

<details markdown="1">
<summary>Problem 10</summary>

Apply the affine transformation $$z = x/a$$, $$t = y/b$$ (i.e., $$x = az$$, $$y = bt$$), which preserves length ratios along parallel lines. The ellipse becomes the unit circle $$z^2 + t^2 = 1$$, and the two lines become $$az + bt = \pm 2\sqrt{a^2 + b^2}$$.

For a circle, the shadow length on a parallel line is minimized when $$S$$ is the orthogonal projection of the center $$(0, 0)$$ onto $$az + bt = 2\sqrt{a^2 + b^2}$$:

$$
z = \frac{2a}{\sqrt{a^2 + b^2}}, \qquad t = \frac{2b}{\sqrt{a^2 + b^2}}.
$$

Transforming back gives

$$
x = \frac{2a^2}{\sqrt{a^2 + b^2}}, \qquad y = \frac{2b^2}{\sqrt{a^2 + b^2}}.
$$

*(Note: the source PDF mistakenly wrote $$z/a + t/b = \pm 2\sqrt{a^2 + b^2}$$, swapping $$a$$ and $$b$$ in the final answer.)*
</details>

<details markdown="1">
<summary>Problem 11</summary>

If $$n$$ is odd, the middle term $$k = (n+1)/2$$ vanishes. Pair the remaining terms $$k$$ and $$n + 1 - k$$ for $$1 \leqslant k \leqslant \lfloor n/2 \rfloor$$, and let $$L_k = 1 - \dfrac{2k}{n+1} = \dfrac{2(n+1-k)}{n+1} - 1 = \dfrac{n + 1 - 2k}{n + 1} > 0$$. Then

$$
\sum_{k=1}^{n} \int_{1}^{\frac{2k}{n+1}} g(x)\,dx = \sum_{k=1}^{\lfloor n/2 \rfloor} \left(\int_{1}^{1+L_k} g(x)\,dx - \int_{1-L_k}^{1} g(x)\,dx\right) = \sum_{k=1}^{\lfloor n/2 \rfloor} L_k \big(g(c_{2k}) - g(c_{1k})\big),
$$

for some $$c_{1k} \in [1 - L_k, 1]$$ and $$c_{2k} \in [1, 1 + L_k]$$ by the mean value theorem. Since $$c_{2k} \geqslant c_{1k}$$ and $$g$$ is nondecreasing, every term is nonnegative.
</details>

<details markdown="1">
<summary>Problem 12</summary>

Locally treat $$x$$ as a function of $$y$$. Using $$y' = \dfrac{1}{x'}$$ and $$y'' = -\dfrac{x''}{(x')^3}$$, the ODE reduces to the Euler equation

$$
y^2 x'' + \frac{1}{4}x = 0.
$$

Its characteristic equation $$\left(\lambda - \dfrac{1}{2}\right)^2 = 0$$ gives the general solution

$$
x(y) = C_1 \sqrt{y} + C_2 \sqrt{y}\ln y.
$$

From $$x(1) = 1$$ and $$x'(1) = \dfrac{1}{y'(1)} = \dfrac{1}{2}$$, we obtain $$C_1 = 1$$ and $$C_2 = 0$$, so $$x(y) = \sqrt{y}$$, i.e. $$y(x) = x^2$$ ($$x > 0$$).
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2005/' | relative_url }}">&larr; SPb Tech 2005</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2007/' | relative_url }}">SPb Tech 2007 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 2.3 (pp. 50–56). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

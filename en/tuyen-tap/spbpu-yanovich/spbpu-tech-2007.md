---
layout: page
title: "Saint Petersburg Technical Universities Student Olympiad 2007"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-tech-2007/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPb Tech 2007</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 2.4 &middot; 12 problems, with solutions
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2007 Saint Petersburg inter-university student mathematics olympiad for technical universities (Part 2, Section 2.4) contains 12 problems (worth 3 to 9 points) covering a telescoping factorial sum, power-series equation, ODE system, characterization of quadratic functions, doubly indexed recurrence, determinant of $$a_i a_j + k\delta_{ij}$$, difference of increasing polynomials, third-order functional equation, parabola tangent triangle area, Grönwall's inequality, reciprocal fundamental solutions of a second-order ODE, and roots of a cubic on the unit circle.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(3 points)*. Evaluate

$$
\lim_{n \to \infty} \frac{1}{(n + 1)!}\sum_{k=1}^{n} k \cdot k!.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(3 points)*. Solve the equation

$$
\sum_{n=0}^{\infty} \frac{2n + 1}{n!} x^{2n} = e^{x^2}(5x + 1).
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(3 points)*. Solve the system of differential equations (with $$x = x(t)$$, $$y = y(t)$$)

$$
\begin{cases}
y'' + \dfrac{(y')^2}{y} = x' + \dfrac{xy'}{y}, \\[6pt]
x'y + xy' = 1.
\end{cases}
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(4 points)*. Let $$f(x)$$ be continuous and twice differentiable on $$\mathbb{R}$$ and satisfy

$$
f(x + h) - f(x) = h f'\!\left(x + \frac{h}{2}\right), \qquad \forall x, h \in \mathbb{R}.
$$

Prove that $$f(x) = ax^2 + bx + c$$ for some constants $$a, b, c$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(4 points)*. Let $$x \in \mathbb{R}$$. Define $$a_{i,0} = \dfrac{x}{2^i}$$ and $$a_{i,j+1} = a_{i,j}^2 + 2a_{i,j}$$. Find

$$
\lim_{n \to \infty} a_{n,n}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(4 points)*. The matrix $$M = [m_{ij}]_{i,j=1}^{n}$$ is defined by $$m_{ij} = a_i a_j$$ for $$i \neq j$$ and $$m_{ii} = a_i^2 + k$$. Compute $$\det M$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7** *(5 points)*. Show that every polynomial can be written as the difference of two strictly increasing polynomials on $$\mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8** *(5 points)*. A nondecreasing, three-times differentiable function $$f : \mathbb{R} \to \mathbb{R}$$ satisfies

$$
f(f(t)) = 3t + \sin t, \qquad \forall t \in \mathbb{R}.
$$

Compute $$f'''(0)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 9** *(5 points)*. The tangents to the parabola $$y^2 = 2px$$ at three distinct points $$A, B, C$$ form a triangle $$KLM$$. If the area of $$\triangle ABC$$ is $$S$$, find the area of $$\triangle KLM$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10** *(6 points)*. Let $$f, g, h \in C[a, b]$$ with $$h(x) > 0$$ on $$[a, b]$$. Suppose that for all $$x \in [a, b]$$,

$$
f(x) \leqslant g(x) + \int_{a}^{x} h(t)f(t)\,dt.
$$

Prove that on $$[a, b]$$,

$$
f(x) \leqslant g(x) + \int_{a}^{x} h(t)g(t)\exp\!\left(\int_{t}^{x} h(u)\,du\right) dt.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 11** *(8 points)*. On an interval $$X$$, let $$a(x)$$ be continuous and $$b(x) < 0$$ be differentiable with $$b'(x) + 2a(x)b(x) = 0$$. Prove that the ODE $$y'' + a(x)y' + b(x)y = 0$$ admits a fundamental system of solutions $$\{\varphi_1(x), \varphi_2(x)\}$$ on $$X$$ satisfying $$\varphi_1(x)\varphi_2(x) = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 12** *(9 points)*. Let $$a, b, c \in \mathbb{C}$$ be such that all roots of $$z^3 + az^2 + bz + c = 0$$ lie on the unit circle $$\lvert z \rvert = 1$$. What can be said about the location of the roots of $$z^3 + \lvert a \rvert z^2 + \lvert b \rvert z + \lvert c \rvert = 0$$ in the complex plane?
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

The sum telescopes:

$$
\sum_{k=1}^{n} k \cdot k! = \sum_{k=1}^{n}\big((k + 1)! - k!\big) = (n + 1)! - 1.
$$

Hence

$$
\lim_{n \to \infty} \frac{(n + 1)! - 1}{(n + 1)!} = 1.
$$
</details>

<details markdown="1">
<summary>Problem 2</summary>

The left-hand side simplifies to

$$
\sum_{n=0}^{\infty} \frac{2n + 1}{n!}x^{2n} = 2x^2 \sum_{n=1}^{\infty} \frac{(x^2)^{n-1}}{(n - 1)!} + \sum_{n=0}^{\infty} \frac{(x^2)^n}{n!} = e^{x^2}(2x^2 + 1).
$$

Cancelling $$e^{x^2} > 0$$ yields

$$
2x^2 + 1 = 5x + 1 \iff x(2x - 5) = 0 \iff x_1 = 0, \quad x_2 = \frac{5}{2}.
$$

*(Note: the printed problem statement has $$e^{x^2}(5x + 1)$$, whereas the source PDF's solution mistakenly wrote $$e^{x^2}(5x + 4)$$, giving $$x_1 = 3, x_2 = -1/2$$. Above we solve the stated equation.)*
</details>

<details markdown="1">
<summary>Problem 3</summary>

Multiply the first equation by $$y$$ to rewrite the system as

$$
\begin{cases}
(yy')' = x'y + xy', \\
(xy)' = 1.
\end{cases}
$$

Thus $$(yy')' = 1$$ and $$(xy)' = 1$$. Integrating gives $$yy' = t + C_1 \implies y^2 = (t + C_1)^2 + C_2$$, so

$$
y = \pm\sqrt{(t + C_1)^2 + C_2}, \qquad x = \frac{t + C_3}{y} = \pm\frac{t + C_3}{\sqrt{(t + C_1)^2 + C_2}}.
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

Differentiating with respect to $$h$$ gives

$$
f'(x + h) = f'\!\left(x + \frac{h}{2}\right) + \frac{h}{2}f''\!\left(x + \frac{h}{2}\right).
$$

Setting $$x = -h/2$$ yields $$f'(h/2) = f'(0) + (h/2)f''(0)$$, so $$f'$$ is linear and hence $$f(x) = ax^2 + bx + c$$. Direct substitution confirms it satisfies the identity.
</details>

<details markdown="1">
<summary>Problem 5</summary>

Let $$b_{i,j} = a_{i,j} + 1$$. Then $$b_{i,j+1} = b_{i,j}^2$$, so $$b_{i,n} = (b_{i,0})^{2^n}$$. Therefore

$$
\lim_{n \to \infty} a_{n,n} = \lim_{n \to \infty}\left[\left(1 + \frac{x}{2^n}\right)^{2^n} - 1\right] = e^x - 1.
$$
</details>

<details markdown="1">
<summary>Problem 6</summary>

Let $$D_n = \det M$$. Splitting the last column into $$(0, \ldots, 0, k)^T + a_n(a_1, \ldots, a_n)^T$$ gives

$$
D_n = k D_{n-1} + a_n \det \begin{pmatrix}
a_1^2 + k & a_1 a_2 & \cdots & a_1 \\
a_1 a_2 & a_2^2 + k & \cdots & a_2 \\
\vdots & \vdots & \ddots & \vdots \\
a_1 a_n & a_2 a_n & \cdots & a_n
\end{pmatrix}.
$$

Subtracting $$a_j$$ times the last column from column $$j$$ ($$1 \leqslant j \leqslant n - 1$$) reduces the second determinant to upper-triangular form with diagonal $$(k, \ldots, k, a_n)$$, yielding $$D_n = k D_{n-1} + k^{n-1}a_n^2$$. By induction (with $$D_1 = k + a_1^2$$):

$$
\det M = k^{n-1}\big(k + a_1^2 + a_2^2 + \cdots + a_n^2\big).
$$
</details>

<details markdown="1">
<summary>Problem 7</summary>

Let $$q_\pm(x) = (P'(x))^2 \pm P'(x) + 1 > 0$$, and let $$Q_\pm(x)$$ be antiderivatives of $$q_\pm(x)$$. Both $$Q_+$$ and $$Q_-$$ are strictly increasing polynomials. Since $$P'(x) = \frac{1}{2}(q_+(x) - q_-(x))$$, we obtain

$$
P(x) = \left(\frac{1}{2}Q_+(x) + C\right) - \frac{1}{2}Q_-(x).
$$
</details>

<details markdown="1">
<summary>Problem 8</summary>

If $$f(0) < 0$$, monotonicity gives $$0 = f(f(0)) \leqslant f(0) < 0$$, a contradiction; similarly $$f(0) > 0$$ gives a contradiction. Hence $$f(0) = 0$$.

Differentiating $$f(f(t)) = 3t + \sin t$$ three times:

$$
f'(f(t))f'(t) = 3 + \cos t,
$$

$$
f''(f(t))(f'(t))^2 + f'(f(t))f''(t) = -\sin t,
$$

$$
f'''(f(t))(f'(t))^3 + 3f''(f(t))f'(t)f''(t) + f'(f(t))f'''(t) = -\cos t.
$$

Setting $$t = 0$$ and using $$f(0) = 0$$ and $$f'(0) \geqslant 0$$ yields $$f'(0) = 2$$, $$f''(0) = 0$$, and $$10f'''(0) = -1 \implies f'''(0) = -\dfrac{1}{10}$$.
</details>

<details markdown="1">
<summary>Problem 9</summary>

Writing the three points as $$\left(\dfrac{y_i^2}{2p}, y_i\right)$$, the area of $$\triangle ABC$$ is

$$
S = \frac{\lvert (y_1 - y_2)(y_2 - y_3)(y_3 - y_1) \rvert}{4p}.
$$

The tangent lines are $$px - y_i y + y_i^2/2 = 0$$. Using the triangle-area formula for lines $$a_i x + b_i y + c_i = 0$$:

$$
S_{KLM} = \frac{\Delta^2}{2\lvert \Delta_1 \Delta_2 \Delta_3 \rvert}, \qquad \Delta = \det\begin{pmatrix} p & -y_1 & y_1^2/2 \\ p & -y_2 & y_2^2/2 \\ p & -y_3 & y_3^2/2 \end{pmatrix}.
$$

Computing directly gives $$\lvert \Delta \rvert = 2p^2 S$$ and $$\lvert \Delta_1 \Delta_2 \Delta_3 \rvert = p^3 \lvert (y_1 - y_2)(y_2 - y_3)(y_3 - y_1) \rvert = 4p^4 S$$. Therefore

$$
S_{KLM} = \frac{(2p^2 S)^2}{2 \cdot 4p^4 S} = \frac{S}{2}.
$$
</details>

<details markdown="1">
<summary>Problem 10</summary>

Let $$R(x) = \displaystyle\int_{a}^{x} h(t)f(t)\,dt$$. Multiplying the inequality by $$h(x) > 0$$ gives $$R'(x) - h(x)R(x) \leqslant h(x)g(x)$$. Multiplying by the integrating factor $$\exp\!\left(-\int_a^x h(t)\,dt\right)$$:

$$
\left[R(x)\exp\!\left(-\int_{a}^{x} h(t)\,dt\right)\right]' \leqslant h(x)g(x)\exp\!\left(-\int_{a}^{x} h(t)\,dt\right).
$$

Integrating from $$a$$ to $$x$$ (with $$R(a) = 0$$) yields

$$
R(x) \leqslant \int_{a}^{x} h(t)g(t)\exp\!\left(\int_{t}^{x} h(u)\,du\right) dt,
$$

and substituting into $$f(x) \leqslant g(x) + R(x)$$ finishes the proof.
</details>

<details markdown="1">
<summary>Problem 11</summary>

Let $$c(x)$$ be an antiderivative of $$\sqrt{-b(x)}$$ on $$X$$, and set $$\varphi_1(x) = e^{c(x)}$$, $$\varphi_2(x) = e^{-c(x)}$$. Clearly $$\varphi_1\varphi_2 = 1$$. Using $$c' = \sqrt{-b}$$ and $$b' + 2ab = 0$$, we have

$$
(c')^2 + b = 0, \qquad c'' + ac' = \frac{-b'}{2\sqrt{-b}} - \frac{b'}{2b}\sqrt{-b} = 0.
$$

Thus $$\pm c'' + (c')^2 \pm ac' + b = 0$$, so both $$\varphi_1$$ and $$\varphi_2$$ solve the ODE. Their Wronskian is $$W(\varphi_1, \varphi_2) = -2c' = -2\sqrt{-b} \neq 0$$, so they form a fundamental system.
</details>

<details markdown="1">
<summary>Problem 12</summary>

All roots of $$z^3 + \lvert a \rvert z^2 + \lvert b \rvert z + \lvert c \rvert = 0$$ also lie on the unit circle $$\lvert z \rvert = 1$$.

Let $$z_1, z_2, z_3$$ be the roots of $$z^3 + az^2 + bz + c = 0$$. Then $$\lvert c \rvert = \lvert z_1 z_2 z_3 \rvert = 1$$ and

$$
b = z_1 z_2 z_3\left(\frac{1}{z_1} + \frac{1}{z_2} + \frac{1}{z_3}\right) = (-c)(\overline{z_1} + \overline{z_2} + \overline{z_3}) = c\overline{a},
$$

so $$\lvert b \rvert = \lvert a \rvert$$. The second equation factors as

$$
z^3 + \lvert a \rvert z^2 + \lvert a \rvert z + 1 = (z + 1)\big(z^2 + (\lvert a \rvert - 1)z + 1\big) = 0.
$$

One root is $$z = -1$$. Moreover, $$0 \leqslant \lvert a \rvert = \lvert z_1 + z_2 + z_3 \rvert \leqslant 3$$ implies $$-1 \leqslant \lvert a \rvert - 1 \leqslant 2$$, so the quadratic factor has discriminant $$\Delta = (\lvert a \rvert - 1)^2 - 4 \leqslant 0$$. Its two roots are therefore complex conjugates (or the double root $$-1$$ when $$\lvert a \rvert = 3$$) with product $$1$$, hence $$\lvert z \rvert = 1$$.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2006/' | relative_url }}">&larr; SPb Tech 2006</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2008/' | relative_url }}">SPb Tech 2008 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 2.4 (pp. 57–63). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

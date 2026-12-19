---
layout: page
title: "IMC 1995, Day 1 (Plovdiv)"
lang: en
permalink: /en/de-thi/imc/imc-1995-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1995, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      2nd International Mathematics Competition for University Students (IMC) &middot; Plovdiv, Bulgaria, 1995 &middot; Day 1 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper (2nd IMC, Plovdiv, Bulgaria, 1995) consists of 6 problems, numbered from 1 to 6. The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** *(10 points)* Let $$X$$ be a nonsingular matrix with columns $$X_1, X_2, \ldots, X_n$$. Let $$Y$$ be a matrix with columns $$X_2, X_3, \ldots, X_n, 0$$. Show that the matrices $$A = YX^{-1}$$ and $$B = X^{-1}Y$$ have rank $$n - 1$$ and have only $$0$$'s for eigenvalues.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** *(15 points)* Let $$f$$ be a continuous function on $$[0, 1]$$ such that for every $$x \in [0, 1]$$ we have

$$
\int_x^1 f(t)\,dt \geqslant \frac{1 - x^2}{2}.
$$

Show that

$$
\int_0^1 f^2(t)\,dt \geqslant \frac{1}{3}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** *(15 points)* Let $$f$$ be twice continuously differentiable on $$(0, +\infty)$$ such that $$\lim_{x \to 0^+} f'(x) = -\infty$$ and $$\lim_{x \to 0^+} f''(x) = +\infty$$. Show that

$$
\lim_{x \to 0^+} \frac{f(x)}{f'(x)} = 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** *(15 points)* Let $$F : (1, \infty) \to \mathbb{R}$$ be the function defined by

$$
F(x) := \int_x^{x^2} \frac{dt}{\ln t}.
$$

Show that $$F$$ is one-to-one (i.e. injective) and find the range (i.e. set of values) of $$F$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** *(20 points)* Let $$A$$ and $$B$$ be real $$n \times n$$ matrices. Assume that there exist $$n + 1$$ different real numbers $$t_1, t_2, \ldots, t_{n+1}$$ such that the matrices

$$
C_i = A + t_i B, \qquad i = 1, 2, \ldots, n + 1,
$$

are nilpotent (i.e. $$C_i^n = 0$$).

Show that both $$A$$ and $$B$$ are nilpotent.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** *(25 points)* Let $$p > 1$$. Show that there exists a constant $$K_p > 0$$ such that for every $$x, y \in \mathbb{R}$$ satisfying $$\lvert x \rvert^p + \lvert y \rvert^p = 2$$, we have

$$
(x - y)^2 \leqslant K_p \bigl(4 - (x + y)^2\bigr).
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Let $$J = (a_{ij})$$ be the $$n \times n$$ matrix where $$a_{ij} = 1$$ if $$i = j + 1$$ and $$a_{ij} = 0$$ otherwise. The rank of $$J$$ is $$n - 1$$ and its only eigenvalues are $$0$$'s. Moreover $$Y = XJ$$ and

$$
A = YX^{-1} = XJX^{-1}, \qquad B = X^{-1}Y = J.
$$

It follows that both $$A$$ and $$B$$ have rank $$n - 1$$ with only $$0$$'s for eigenvalues.

</details>

<details markdown="1">
<summary>Problem 2</summary>

From the inequality

$$
0 \leqslant \int_0^1 (f(x) - x)^2\,dx = \int_0^1 f^2(x)\,dx - 2 \int_0^1 x f(x)\,dx + \int_0^1 x^2\,dx
$$

we get

$$
\int_0^1 f^2(x)\,dx \geqslant 2 \int_0^1 x f(x)\,dx - \int_0^1 x^2\,dx = 2 \int_0^1 x f(x)\,dx - \frac{1}{3}.
$$

From the hypotheses we have

$$
\int_0^1 \int_x^1 f(t)\,dt\,dx \geqslant \int_0^1 \frac{1 - x^2}{2}\,dx,
$$

or

$$
\int_0^1 t f(t)\,dt \geqslant \frac{1}{3}.
$$

This completes the proof.

</details>

<details markdown="1">
<summary>Problem 3</summary>

Since $$f'$$ tends to $$-\infty$$ and $$f''$$ tends to $$+\infty$$ as $$x$$ tends to $$0^+$$, there exists an interval $$(0, r)$$ such that $$f'(x) < 0$$ and $$f''(x) > 0$$ for all $$x \in (0, r)$$. Hence $$f$$ is decreasing and $$f'$$ is increasing on $$(0, r)$$. By the mean value theorem, for every $$0 < x < x_0 < r$$ we obtain

$$
f(x) - f(x_0) = f'(\xi)(x - x_0) > 0,
$$

for some $$\xi \in (x, x_0)$$. Taking into account that $$f'$$ is increasing, $$f'(x) < f'(\xi) < 0$$, we get

$$
x - x_0 < \frac{f'(\xi)}{f'(x)}(x - x_0) = \frac{f(x) - f(x_0)}{f'(x)} < 0.
$$

Taking limits as $$x$$ tends to $$0^+$$ we obtain

$$
-x_0 \leqslant \liminf_{x \to 0^+} \frac{f(x)}{f'(x)} \leqslant \limsup_{x \to 0^+} \frac{f(x)}{f'(x)} \leqslant 0.
$$

Since this happens for all $$x_0 \in (0, r)$$, we deduce that $$\lim_{x \to 0^+} \frac{f(x)}{f'(x)}$$ exists and equals $$0$$.

</details>

<details markdown="1">
<summary>Problem 4</summary>

From the definition we have

$$
F'(x) = \frac{x - 1}{\ln x}, \qquad x > 1.
$$

Therefore $$F'(x) > 0$$ for $$x \in (1, \infty)$$. Thus $$F$$ is strictly increasing and hence one-to-one. Since

$$
F(x) \geqslant (x^2 - x) \min\left\{\frac{1}{\ln t} : x \leqslant t \leqslant x^2\right\} = \frac{x^2 - x}{\ln(x^2)} \longrightarrow \infty
$$

as $$x \to \infty$$, it follows that the range of $$F$$ is $$(F(1^+), \infty)$$. In order to determine $$F(1^+)$$ we substitute $$t = e^v$$ in the definition of $$F$$ and we get

$$
F(x) = \int_{\ln x}^{2\ln x} \frac{e^v}{v}\,dv.
$$

Hence

$$
F(x) < e^{2\ln x} \int_{\ln x}^{2\ln x} \frac{1}{v}\,dv = x^2 \ln 2,
$$

and similarly $$F(x) > x \ln 2$$. Thus $$F(1^+) = \ln 2$$, and the range of $$F$$ is $$(\ln 2, \infty)$$.

</details>

<details markdown="1">
<summary>Problem 5</summary>

We have that

$$
(A + tB)^n = A^n + tP_1 + t^2 P_2 + \cdots + t^{n-1} P_{n-1} + t^n B^n
$$

for some matrices $$P_1, P_2, \ldots, P_{n-1}$$ not depending on $$t$$.

Assume that $$a, p_1, p_2, \ldots, p_{n-1}, b$$ are the $$(i, j)$$-th entries of the corresponding matrices $$A^n, P_1, P_2, \ldots, P_{n-1}, B^n$$. Then the polynomial

$$
bt^n + p_{n-1} t^{n-1} + \cdots + p_2 t^2 + p_1 t + a
$$

has at least $$n + 1$$ roots $$t_1, t_2, \ldots, t_{n+1}$$. Hence all its coefficients vanish. Therefore $$A^n = 0$$, $$B^n = 0$$, $$P_i = 0$$; and $$A$$ and $$B$$ are nilpotent.

</details>

<details markdown="1">
<summary>Problem 6</summary>

Let $$0 < \delta < 1$$. First we show that there exists $$K_{p,\delta} > 0$$ such that

$$
f(x, y) = \frac{(x - y)^2}{4 - (x + y)^2} \leqslant K_{p,\delta}
$$

for every $$(x, y) \in D_\delta = \{(x, y) : \lvert x - y \rvert \geqslant \delta,\ \lvert x \rvert^p + \lvert y \rvert^p = 2\}$$.

Since $$D_\delta$$ is compact it is enough to show that $$f$$ is continuous on $$D_\delta$$. For this we show that the denominator of $$f$$ is different from zero. Assume the contrary. Then $$\lvert x + y \rvert = 2$$, and $$\left\lvert \frac{x + y}{2} \right\rvert^p = 1$$. Since $$p > 1$$, the function $$g(t) = \lvert t \rvert^p$$ is strictly convex, in other words

$$
\left\lvert \frac{x + y}{2} \right\rvert^p < \frac{\lvert x \rvert^p + \lvert y \rvert^p}{2}
$$

whenever $$x \neq y$$. So for some $$(x, y) \in D_\delta$$ we have

$$
\left\lvert \frac{x + y}{2} \right\rvert^p < \frac{\lvert x \rvert^p + \lvert y \rvert^p}{2} = 1 = \left\lvert \frac{x + y}{2} \right\rvert^p.
$$

We get a contradiction.

If $$x$$ and $$y$$ have different signs then $$(x, y) \in D_\delta$$ for all $$0 < \delta < 1$$ because then $$\lvert x - y \rvert \geqslant \max\{\lvert x \rvert, \lvert y \rvert\} \geqslant 1 > \delta$$. So we may further assume without loss of generality that $$x > 0$$, $$y > 0$$ and $$x^p + y^p = 2$$. Set $$x = 1 + t$$. Then

$$
\begin{aligned}
y &= (2 - x^p)^{1/p} = \bigl(2 - (1 + t)^p\bigr)^{1/p} \\
  &= \left(2 - \left(1 + pt + \frac{p(p-1)}{2} t^2 + o(t^2)\right)\right)^{1/p} \\
  &= \left(1 - pt - \frac{p(p-1)}{2} t^2 + o(t^2)\right)^{1/p} \\
  &= 1 + \frac{1}{p}\left(-pt - \frac{p(p-1)}{2} t^2 + o(t^2)\right) + \frac{1}{2p}\left(\frac{1}{p} - 1\right)(-pt + o(t))^2 + o(t^2) \\
  &= 1 - t - \frac{p - 1}{2} t^2 + o(t^2) - \frac{p - 1}{2} t^2 + o(t^2) \\
  &= 1 - t - (p - 1)t^2 + o(t^2).
\end{aligned}
$$

We have

$$
(x - y)^2 = (2t + o(t))^2 = 4t^2 + o(t^2)
$$

and

$$
4 - (x + y)^2 = 4 - \bigl(2 - (p - 1)t^2 + o(t^2)\bigr)^2 = 4 - 4 + 4(p - 1)t^2 + o(t^2) = 4(p - 1)t^2 + o(t^2).
$$

So there exists $$\delta_p > 0$$ such that if $$\lvert t \rvert < \delta_p$$ we have $$(x - y)^2 < 5t^2$$ and $$4 - (x + y)^2 > 3(p - 1)t^2$$. Then

$$
(x - y)^2 < 5t^2 = \frac{5}{3(p - 1)} \cdot 3(p - 1)t^2 < \frac{5}{3(p - 1)}\bigl(4 - (x + y)^2\bigr) \tag{*}
$$

if $$\lvert x - 1 \rvert < \delta_p$$. From the symmetry we have that this also holds when $$\lvert y - 1 \rvert < \delta_p$$.

To finish the proof it is enough to show that $$\lvert x - y \rvert \geqslant 2\delta_p$$ whenever $$\lvert x - 1 \rvert \geqslant \delta_p$$, $$\lvert y - 1 \rvert \geqslant \delta_p$$ and $$x^p + y^p = 2$$. Indeed, since $$x^p + y^p = 2$$ we have that $$\max\{x, y\} \geqslant 1$$. So let $$x - 1 \geqslant \delta_p$$. Since $$\left(\frac{x + y}{2}\right)^p \leqslant \frac{x^p + y^p}{2} = 1$$ we get $$x + y \leqslant 2$$. Then $$x - y \geqslant 2(x - 1) \geqslant 2\delta_p$$.

</details>
</article>

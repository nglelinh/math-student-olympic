---
layout: page
title: "SPbPU Student Mathematics Olympiad 2004"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-2004/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPbPU 2004</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 1.1 &middot; 10 problems, with solutions
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2004 Saint Petersburg State Polytechnical University (SPbPU) student mathematics olympiad consists of 10 problems weighted from 2 to 15 points, covering limits, inequalities, definite and improper integrals, series, continued fractions, and matrix calculus.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(2 points)*. Find $$x$$ given that

$$
\lim_{n \to \infty} \frac{n^{2004}}{n^x - (n - 1)^x} = \frac{1}{2005}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(3 points)*. Prove the inequality

$$
x^2 > (1 + x)\ln^2(1 + x), \qquad x > -1,\; x \neq 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(5 points)*. Let $$f \in C(-\infty, +\infty)$$ satisfy $$f(f(x)) = x$$ for all $$x \in \mathbb{R}$$. Prove that there exists a point $$x_0$$ such that $$f(x_0) = x_0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(5 points)*. Evaluate the integral

$$
\int_{0}^{\pi/2} \ln(\sin x) \, dx.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(5 points)*. Prove that

$$
2\arctan x + \arcsin \frac{2x}{1 + x^2} = \pi, \qquad x \geqslant 1.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(6 points)*. Given that $$\displaystyle\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}$$, find the sum of the series

$$
\sum_{n=1}^{\infty} \frac{1}{(2n - 1)^2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 7** *(7 points)*. Let $$x_n > 0$$, $$x_{n+1} > x_n$$, and $$x_n < C$$ for all $$n \in \mathbb{N}$$ (for some constant $$C$$). Prove that the series

$$
\sum_{n=1}^{\infty} \left(1 - \frac{x_n}{x_{n+1}}\right)
$$

converges.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8** *(10 points)*. Let $$x_1 = 2$$, $$x_2 = 2 + \dfrac{1}{2}$$, $$x_3 = 2 + \dfrac{1}{2 + \dfrac{1}{2}}$$, $$\ldots$$ Prove that the sequence $$x_n$$ converges and find its limit.
</div>

<div class="textbook-statement" markdown="1">
**Problem 9** *(15 points)*. Let $$A(t)$$ be a square matrix that is differentiable and nonsingular at $$t$$. Setting $$\Delta(t) = \det A(t)$$, prove that

$$
\frac{d(\ln \Delta(t))}{dt} = \operatorname{tr}\!\left[A^{-1}(t)\,\frac{dA(t)}{dt}\right].
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 10** *(15 points)*. Let $$f \in C[0, +\infty)$$ and suppose the finite limit $$\displaystyle\lim_{x \to +\infty} f(x) = f(+\infty)$$ exists. Prove Frullani's formula:

$$
\int_{0}^{+\infty} \frac{f(ax) - f(bx)}{x}\, dx = \big(f(0) - f(+\infty)\big)\ln\frac{b}{a}, \qquad (a, b > 0).
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Rewrite the limit as

$$
\lim_{n \to \infty} \frac{n^{2004}}{n^x - (n - 1)^x} = \lim_{n \to \infty} \frac{n^{2004}}{n^x\big(1 - (1 - 1/n)^x\big)} = \lim_{n \to \infty} n^{2005 - x} \left[\frac{1/n}{1 - (1 - 1/n)^x}\right].
$$

The bracketed expression is a standard limit tending to $$\dfrac{1}{x}$$ as $$n \to \infty$$. Therefore

$$
\lim_{n \to \infty} \frac{n^{2004}}{n^x - (n - 1)^x} = \frac{1}{x}\lim_{n \to \infty} n^{2005 - x},
$$

which equals $$\dfrac{1}{2005}$$ if and only if $$x = 2005$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

Consider the function

$$
y(x) = \frac{x^2}{1 + x} - \ln^2(1 + x).
$$

The desired inequality is equivalent to $$y(x) > 0$$ for $$x > -1$$, $$x \neq 0$$. Differentiating gives

$$
y'(x) = \frac{x^2 + 2x - 2(1 + x)\ln(1 + x)}{(1 + x)^2} = \frac{z(x)}{(1 + x)^2}.
$$

To determine the sign of $$z(x)$$, observe that $$z(0) = 0$$ and

$$
z'(x) = 2\big(x - \ln(1 + x)\big) \geqslant 0,
$$

with $$z'(x) > 0$$ for $$x \neq 0$$. Hence $$z(x) > 0$$ for $$x > 0$$ and $$z(x) < 0$$ for $$-1 < x < 0$$. Consequently $$y'(x) > 0$$ for $$x > 0$$ and $$y'(x) < 0$$ for $$-1 < x < 0$$, so $$x = 0$$ is a strict global minimum of $$y(x)$$. Since $$y(0) = 0$$, the inequality follows immediately.
</details>

<details markdown="1">
<summary>Problem 3</summary>

Suppose for contradiction that $$f(x) \neq x$$ for all $$x \in \mathbb{R}$$. By continuity, either $$f(x) > x$$ everywhere or $$f(x) < x$$ everywhere. In the first case $$f(f(x)) > f(x) > x$$; in the second case $$f(f(x)) < f(x) < x$$. Both contradict $$f(f(x)) = x$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

We have

$$
\int_{0}^{\pi/2} \ln(\sin x)\, dx = \int_{0}^{\pi/2} \ln\!\big(2\sin(x/2)\cos(x/2)\big)\, dx = \frac{\pi\ln 2}{2} + \int_{0}^{\pi/2} \ln(\sin(x/2))\, dx + \int_{0}^{\pi/2} \ln(\cos(x/2))\, dx.
$$

Substituting $$t = x/2$$ in the last two integrals yields

$$
\int_{0}^{\pi/2} \ln(\sin x)\, dx = \frac{\pi\ln 2}{2} + 2\int_{0}^{\pi/4} \ln(\sin t)\, dt + 2\int_{0}^{\pi/4} \ln(\cos t)\, dt.
$$

Finally, substituting $$x = \pi/2 - t$$ in the last integral gives

$$
\int_{0}^{\pi/2} \ln(\sin x)\, dx = \frac{\pi\ln 2}{2} + 2\int_{0}^{\pi/4} \ln(\sin t)\, dt + 2\int_{\pi/4}^{\pi/2} \ln(\sin x)\, dx = \frac{\pi\ln 2}{2} + 2\int_{0}^{\pi/2} \ln(\sin x)\, dx.
$$

Hence

$$
\int_{0}^{\pi/2} \ln(\sin x)\, dx = -\frac{\pi\ln 2}{2}.
$$
</details>

<details markdown="1">
<summary>Problem 5</summary>

Let

$$
y(x) = 2\arctan x + \arcsin \frac{2x}{1 + x^2}.
$$

Its derivative for $$x \neq 1$$ is

$$
y'(x) = \frac{2}{1 + x^2}\left(1 + \frac{1 - x^2}{\lvert 1 - x^2 \rvert}\right),
$$

so $$y'(x) = 0$$ for all $$x > 1$$. Since $$y(x)$$ is continuous everywhere (in particular at $$x = 1$$), it is constant on $$[1, +\infty)$$, giving $$y(x) = y(1) = \pi$$ for all $$x \geqslant 1$$.
</details>

<details markdown="1">
<summary>Problem 6</summary>

Splitting into odd and even indices:

$$
\sum_{n=1}^{\infty} \frac{1}{n^2} = \sum_{n=1}^{\infty} \frac{1}{(2n - 1)^2} + \sum_{n=1}^{\infty} \frac{1}{(2n)^2} = \sum_{n=1}^{\infty} \frac{1}{(2n - 1)^2} + \frac{1}{4}\sum_{n=1}^{\infty} \frac{1}{n^2}.
$$

Therefore

$$
\sum_{n=1}^{\infty} \frac{1}{(2n - 1)^2} = \frac{\pi^2}{6}\left(1 - \frac{1}{4}\right) = \frac{\pi^2}{8}.
$$
</details>

<details markdown="1">
<summary>Problem 7</summary>

Because $$x_n$$ is increasing and bounded above, it converges to a finite limit $$a > 0$$. Thus the positive telescoping series

$$
\sum_{n=1}^{\infty} (x_{n+1} - x_n)
$$

converges. Moreover,

$$
\lim_{n \to \infty} \frac{x_{n+1} - x_n}{1 - \dfrac{x_n}{x_{n+1}}} = \lim_{n \to \infty} x_{n+1} = a \in (0, +\infty).
$$

By the limit comparison test, the original series also converges.
</details>

<details markdown="1">
<summary>Problem 8</summary>

The sequence satisfies $$x_{n+1} = 2 + \dfrac{1}{x_n}$$ with $$x_1 = 2$$. If a limit $$a$$ exists, then $$a = 2 + \dfrac{1}{a}$$, so $$a = 1 + \sqrt{2}$$ (since $$x_n > 0$$).

To prove convergence, set $$x_n = 1 + \sqrt{2} + y_n$$. Then

$$
y_{n+1} = \frac{y_n(1 - \sqrt{2})}{1 + \sqrt{2} + y_n}.
$$

We prove by induction that $$\lvert y_n \rvert < 1$$. Clearly $$\lvert y_1 \rvert = \sqrt{2} - 1 < 1$$. Assuming $$\lvert y_{n-1} \rvert < 1$$, we obtain

$$
\lvert y_n \rvert < \lvert y_{n-1} \rvert \frac{\sqrt{2} - 1}{\sqrt{2}} = \lvert y_{n-1} \rvert \delta,
$$

where $$0 < \delta < 1$$. This gives both $$\lvert y_n \rvert < 1$$ and $$\lvert y_n \rvert < \lvert y_1 \rvert \delta^{n-1}$$, so $$y_n \to 0$$ and $$\lim_{n \to \infty} x_n = 1 + \sqrt{2}$$.

*Remark.* Convergence also follows directly from Seidel's theorem for the continued fraction $$[2; 2, 2, \ldots]$$.
</details>

<details markdown="1">
<summary>Problem 9</summary>

Differentiability of $$A(t)$$ at $$t$$ means each entry $$a_{ij}(t)$$ is differentiable at $$t$$. Expanding the determinant along a column gives

$$
\Delta(t) = \sum_{i} A_{ij}(t)\, a_{ij}(t),
$$

where $$A_{ij}(t)$$ is the cofactor of $$a_{ij}(t)$$. Hence

$$
\frac{\partial \Delta(t)}{\partial a_{ij}} = A_{ij}(t).
$$

By the chain rule,

$$
\Delta'(t) = \sum_{i,j} \frac{\partial \Delta(t)}{\partial a_{ij}}\, a'_{ij}(t) = \sum_{i,j} A_{ij}(t)\, a'_{ij}(t).
$$

Since $$\Delta(t) \neq 0$$ and $$\big(A^{-1}(t)\big)_{ji} = \dfrac{A_{ij}(t)}{\Delta(t)}$$, we obtain

$$
\frac{d(\ln \Delta(t))}{dt} = \frac{\Delta'(t)}{\Delta(t)} = \sum_{i,j} \frac{A_{ij}(t)}{\Delta(t)}\, a'_{ij}(t) = \sum_{i,j} \big(A^{-1}(t)\big)_{ji}\, a'_{ij}(t) = \sum_{j} \left(A^{-1}(t)\,\frac{dA(t)}{dt}\right)_{jj} = \operatorname{tr}\!\left[A^{-1}(t)\,\frac{dA(t)}{dt}\right].
$$
</details>

<details markdown="1">
<summary>Problem 10</summary>

Consider the proper integral on $$[\delta, \Delta]$$ with $$0 < \delta < \Delta$$:

$$
\int_{\delta}^{\Delta} \frac{f(ax) - f(bx)}{x}\, dx = \int_{a\delta}^{a\Delta} \frac{f(t)}{t}\, dt - \int_{b\delta}^{b\Delta} \frac{f(t)}{t}\, dt = \int_{a\delta}^{b\delta} \frac{f(t)}{t}\, dt - \int_{a\Delta}^{b\Delta} \frac{f(t)}{t}\, dt.
$$

Applying the generalized mean value theorem for integrals to each term gives

$$
\int_{a\delta}^{b\delta} \frac{f(t)}{t}\, dt = f(\xi)\ln\frac{b}{a}, \qquad \int_{a\Delta}^{b\Delta} \frac{f(t)}{t}\, dt = f(\eta)\ln\frac{b}{a},
$$

where $$\xi$$ lies between $$a\delta$$ and $$b\delta$$, and $$\eta$$ lies between $$a\Delta$$ and $$b\Delta$$. As $$\delta \to 0^+$$ we have $$\xi \to 0^+$$, and as $$\Delta \to +\infty$$ we have $$\eta \to +\infty$$. Taking limits yields

$$
\int_{0}^{+\infty} \frac{f(ax) - f(bx)}{x}\, dx = \left(\lim_{\delta \to 0^+} f(\xi) - \lim_{\Delta \to +\infty} f(\eta)\right)\ln\frac{b}{a} = \big(f(0) - f(+\infty)\big)\ln\frac{b}{a}.
$$
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">&larr; SPbPU Index</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-2005/' | relative_url }}">SPbPU 2005 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 1.1 (pp. 6–12). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

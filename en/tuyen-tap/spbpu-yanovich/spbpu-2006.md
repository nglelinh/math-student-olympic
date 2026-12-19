---
layout: page
title: "SPbPU Student Mathematics Olympiad 2006"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-2006/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPbPU 2006</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 1.3 &middot; 10 problems, with solutions
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2006 SPbPU student mathematics olympiad consists of 10 problems (4 to 15 points) covering analytic inequalities, series over trigonometric roots, parameter-dependent integrals, first-order ODEs, low-rank determinants, the Euler–Mascheroni constant, the Cantor–Lebesgue lemma, and geometric-mean inequalities.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(4 points)*. Prove the inequality

$$
\frac{x}{1 + \dfrac{2}{\pi}x} < \arctan x, \qquad x > 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(4 points)*. Investigate the convergence of the series $$\displaystyle\sum_{n=1}^{\infty} \frac{1}{\lambda_n^2}$$, where $$\lambda_1 < \lambda_2 < \cdots$$ are the positive roots of $$\tan x = x$$ arranged in increasing order.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(5 points)*. Let $$x_n = \underbrace{\sqrt{a + \sqrt{a + \cdots + \sqrt{a}}}}_{n\text{ radicals}}$$ with $$a > 0$$. Prove that $$\displaystyle\lim_{n \to \infty} x_n$$ exists and find its value.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(5 points)*. Evaluate the integral

$$
\int_{0}^{+\infty} e^{-\gamma x^2}\cos(\delta x)\, dx \qquad (\gamma > 0,\; \delta \in \mathbb{R}).
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(6 points)*. Find the general integral of the differential equation

$$
y' + \tan y = \frac{x}{\cos y}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(6 points)*. Evaluate the $$n \times n$$ determinant ($$x_i, y_i \in \mathbb{R}$$):

$$
I_n = \begin{vmatrix}
1 + x_1 y_1 & 1 + x_1 y_2 & \cdots & 1 + x_1 y_n \\
1 + x_2 y_1 & 1 + x_2 y_2 & \cdots & 1 + x_2 y_n \\
\vdots & \vdots & \ddots & \vdots \\
1 + x_n y_1 & 1 + x_n y_2 & \cdots & 1 + x_n y_n
\end{vmatrix}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 7** *(7 points)*. Prove that there exists a constant $$C$$ such that

$$
\sum_{k=1}^{n} \frac{1}{k} = \ln n + C + o(1), \qquad n \to \infty.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 8** *(10 points)*. Let $$f(x)$$ be defined in a neighborhood of $$x_0$$ and suppose $$f''(x_0)$$ exists. Find the limit

$$
\lim_{h \to 0} \frac{f(x_0 + h) - 2f(x_0) + f(x_0 - h)}{h^2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 9** *(15 points)*. Prove that if $$\displaystyle\lim_{n \to \infty} (a_n \cos nx + b_n \sin nx) = 0$$ for all $$x \in [a, b]$$ ($$a < b$$), then $$\displaystyle\lim_{n \to \infty} a_n = \lim_{n \to \infty} b_n = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10** *(15 points)*. Let $$a_k \geqslant 0$$, $$b_k \geqslant 0$$ for $$k = 1, 2, \ldots, n$$. Prove that

$$
\sqrt[n]{(a_1 + b_1)\cdots(a_n + b_n)} \geqslant \sqrt[n]{a_1 \cdots a_n} + \sqrt[n]{b_1 \cdots b_n}.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Consider $$f(x) = \arctan x - \dfrac{x}{1 + \frac{2}{\pi}x}$$ on $$[0, +\infty)$$. Differentiating gives

$$
f'(x) = \frac{1}{1 + x^2} - \frac{1}{\left(1 + \frac{2}{\pi}x\right)^2}.
$$

For $$x > 0$$, $$f'(x) = 0$$ has the unique solution $$x_0 = \dfrac{4}{\pi - 4/\pi} > 0$$, with $$f'(x) > 0$$ on $$(0, x_0)$$ and $$f'(x) < 0$$ on $$(x_0, +\infty)$$. Thus $$x_0$$ is a unique local maximum. Since $$f(0) = 0$$ and $$\lim_{x \to +\infty} f(x) = 0$$, we conclude that $$f(x) > 0$$ for all $$x > 0$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

Comparing the graphs of $$y = x$$ and $$y = \tan x$$ shows that $$\lambda_n > \pi n - \dfrac{\pi}{2}$$ for every $$n = 1, 2, \ldots$$ Hence

$$
\frac{1}{\lambda_n^2} < \frac{1}{\left(\pi n - \frac{\pi}{2}\right)^2},
$$

so the series converges by the comparison test.
</details>

<details markdown="1">
<summary>Problem 3</summary>

Clearly $$x_n$$ is strictly increasing, and by induction $$x_n < \sqrt{a} + 1$$ for all $$n$$. Hence $$L = \lim_{n \to \infty} x_n > 0$$ exists. Passing to the limit in $$x_{n+1} = \sqrt{a + x_n}$$ gives $$L^2 - L - a = 0$$, so

$$
\lim_{n \to \infty} x_n = \frac{1}{2} + \sqrt{a + \frac{1}{4}}.
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

Denote the integral by $$I(\delta)$$. Differentiating under the integral sign with respect to $$\delta$$ (justified since $$\lvert x e^{-\gamma x^2}\sin(\delta x)\rvert \leqslant x e^{-\gamma x^2}$$) gives

$$
I'(\delta) = -\int_{0}^{+\infty} e^{-\gamma x^2} x\sin(\delta x)\, dx.
$$

Integrating by parts yields

$$
I'(\delta) = -\frac{\delta}{2\gamma}\int_{0}^{+\infty} e^{-\gamma x^2}\cos(\delta x)\, dx = -\frac{\delta}{2\gamma} I(\delta).
$$

Solving this ODE with the initial condition $$I(0) = \dfrac{1}{2}\sqrt{\dfrac{\pi}{\gamma}}$$ (the Euler–Poisson integral) gives

$$
I(\delta) = \frac{1}{2}\sqrt{\frac{\pi}{\gamma}}\, e^{-\delta^2/(4\gamma)}.
$$
</details>

<details markdown="1">
<summary>Problem 5</summary>

Rewriting the equation as $$\cos y \cdot y' + \sin y = x$$ and substituting $$z(x) = \sin y$$ gives the first-order linear ODE $$z' + z = x$$, whose general solution is $$z(x) = C e^{-x} + x - 1$$. Hence $$\sin y = C e^{-x} + x - 1$$.
</details>

<details markdown="1">
<summary>Problem 6</summary>

By the shifted-determinant identity,

$$
I_n = \begin{vmatrix}
x_1 y_1 & x_1 y_2 & \cdots & x_1 y_n \\
x_2 y_1 & x_2 y_2 & \cdots & x_2 y_n \\
\vdots & \vdots & \ddots & \vdots \\
x_n y_1 & x_n y_2 & \cdots & x_n y_n
\end{vmatrix} + \sum_{i,j=1}^{n} A_{ij} = K_n + \sum_{i,j=1}^{n} A_{ij},
$$

where $$A_{ij}$$ are the cofactors of $$K_n$$. For $$n > 1$$, $$K_n = 0$$ because any two rows are proportional; for $$n > 2$$, every $$A_{ij} = 0$$ for the same reason, so $$I_n = 0$$. Direct evaluation for $$n = 1, 2$$ gives $$I_1 = 1 + x_1 y_1$$ and $$I_2 = (x_1 - x_2)(y_1 - y_2)$$.
</details>

<details markdown="1">
<summary>Problem 7</summary>

The statement is equivalent to the convergence of $$x_n = \sum_{k=1}^{n} \frac{1}{k} - \ln n$$. Since $$\ln(n + 1) - \ln n \to 0$$, consider

$$
y_n = \sum_{k=1}^{n} \frac{1}{k} - \ln(n + 1) = \sum_{k=1}^{n} \left(\frac{1}{k} - \ln\frac{k + 1}{k}\right).
$$

Using $$\dfrac{1}{k + 1} < \ln\!\left(1 + \dfrac{1}{k}\right) < \dfrac{1}{k}$$, we obtain

$$
0 < \frac{1}{k} - \ln\!\left(1 + \frac{1}{k}\right) < \frac{1}{k} - \frac{1}{k + 1} = \frac{1}{k(k + 1)} < \frac{1}{k^2}.
$$

Thus $$y_n$$ is increasing and bounded above by $$\sum_{k=1}^{\infty} k^{-2}$$, so it converges to a finite constant $$C$$.
</details>

<details markdown="1">
<summary>Problem 8</summary>

Since $$f''(x_0)$$ exists, $$f$$ and $$f'$$ exist in a neighborhood of $$x_0$$. By Taylor's formula with Peano remainder,

$$
f(x_0 \pm h) = f(x_0) \pm f'(x_0)h + \frac{f''(x_0)}{2}h^2 + o(h^2), \qquad h \to 0.
$$

Therefore $$f(x_0 + h) - 2f(x_0) + f(x_0 - h) = f''(x_0)h^2 + o(h^2)$$, so the limit equals $$f''(x_0)$$.
</details>

<details markdown="1">
<summary>Problem 9</summary>

Set $$r_n = \sqrt{a_n^2 + b_n^2}$$ so that $$a_n \cos nx + b_n \sin nx = r_n \cos(nx + \varphi_n)$$ for some $$\varphi_n$$. Suppose for contradiction that $$r_n \not\to 0$$; then there exists a subsequence $$n_1 < n_2 < \cdots$$ with $$r_{n_k} > \varepsilon > 0$$. Consequently $$f_k(x) = \cos(n_k x + \varphi_{n_k}) \to 0$$ pointwise on $$[a, b]$$. Since $$\big(f_k(x)\big)^2$$ is uniformly bounded by $$1$$ and its pointwise limit $$0$$ is Riemann integrable, Arzelà's bounded convergence theorem gives

$$
\lim_{k \to \infty} \int_{a}^{b} \cos^2(n_k x + \varphi_{n_k})\, dx = 0.
$$

On the other hand,

$$
\lim_{k \to \infty} \int_{a}^{b} \cos^2(n_k x + \varphi_{n_k})\, dx = \frac{1}{2}\lim_{k \to \infty}\int_{a}^{b} \big(1 + \cos(2n_k x + 2\varphi_{n_k})\big)\, dx = \frac{b - a}{2} > 0,
$$

a contradiction. Therefore $$r_n \to 0$$, so $$\lim a_n = \lim b_n = 0$$.
</details>

<details markdown="1">
<summary>Problem 10</summary>

If $$a_i + b_i = 0$$ for some $$i$$, the inequality is trivial. Otherwise $$a_i + b_i > 0$$ for all $$i$$, and dividing through by the left-hand side reduces the inequality to

$$
\sqrt[n]{\frac{a_1}{a_1 + b_1}\cdots\frac{a_n}{a_n + b_n}} + \sqrt[n]{\frac{b_1}{a_1 + b_1}\cdots\frac{b_n}{a_n + b_n}} \leqslant 1.
$$

Applying the AM–GM inequality to each term on the left gives

$$
\sqrt[n]{\frac{a_1}{a_1 + b_1}\cdots\frac{a_n}{a_n + b_n}} + \sqrt[n]{\frac{b_1}{a_1 + b_1}\cdots\frac{b_n}{a_n + b_n}} \leqslant \frac{1}{n}\sum_{k=1}^{n} \frac{a_k}{a_k + b_k} + \frac{1}{n}\sum_{k=1}^{n} \frac{b_k}{a_k + b_k} = 1,
$$

completing the proof.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-2005/' | relative_url }}">&larr; SPbPU 2005</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-2007/' | relative_url }}">SPbPU 2007 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 1.3 (pp. 18–23). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

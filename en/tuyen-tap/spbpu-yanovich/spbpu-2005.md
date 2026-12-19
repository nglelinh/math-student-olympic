---
layout: page
title: "SPbPU Student Mathematics Olympiad 2005"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-2005/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPbPU 2005</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 1.2 &middot; 6 problems, with solutions
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2005 SPbPU student mathematics olympiad consists of 6 problems (5 to 15 points) on recursive sequences, improper integrals, eigenvalues of matrix products, bounded twice-differentiable functions, and Wirtinger's inequality.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(5 points)*. A sequence $$x_n$$ is defined by

$$
x_{n+1} = \left(1 - \frac{1}{n}\right)x_n + \frac{1}{n}x_{n-1} \quad (n \in \mathbb{N}), \qquad x_0 = a,\; x_1 = b \quad (a, b \in \mathbb{R}).
$$

Prove that $$\displaystyle\lim_{n \to \infty} x_n$$ exists and find its value.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(5 points)*. Does there exist a continuous, non-negative, unbounded function $$f(x)$$ on $$[0, +\infty)$$ such that the improper integral

$$
\int_{0}^{+\infty} f(x)\, dx
$$

converges?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(5 points)*. Let $$x_n \to 0$$. Find the limit of the sequence

$$
z_n = \frac{x_1}{(n + 1)^2} + \frac{x_2}{n^2} + \cdots + \frac{x_{n-1}}{3^2} + \frac{x_n}{2^2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(10 points)*. Let $$A$$ and $$B$$ be arbitrary square matrices of the same order. Prove that $$AB$$ and $$BA$$ have the same eigenvalues.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(10 points)*. Let $$f(x)$$ be twice differentiable and bounded on the entire real line. Prove that there exists a point $$x_0$$ such that $$f''(x_0) = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(15 points)*. Let $$f \in C^1[0, \pi]$$ with $$f(0) = f(\pi) = 0$$. Prove the inequality

$$
\int_{0}^{\pi} f^2(x)\, dx \leqslant \int_{0}^{\pi} \big(f'(x)\big)^2\, dx.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

From the recurrence we get

$$
x_{n+1} - x_n = -\frac{1}{n}(x_n - x_{n-1}) = \frac{(-1)^n}{n!}(x_1 - x_0) = \frac{(-1)^n}{n!}(b - a).
$$

Summing for $$k = 0, \ldots, n$$ gives

$$
x_{n+1} - x_0 = \sum_{k=0}^{n} (x_{k+1} - x_k) = (b - a)\sum_{k=0}^{n} \frac{(-1)^k}{k!}.
$$

Taking $$n \to \infty$$ yields

$$
\lim_{n \to \infty} x_n = a + (b - a)\sum_{k=0}^{\infty} \frac{(-1)^k}{k!} = a + \frac{b - a}{e}.
$$
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Yes.** Define $$f(x) = 0$$ outside the intervals $$\left[n - \dfrac{1}{n^3},\; n + \dfrac{1}{n^3}\right]$$ for $$n = 2, 3, \ldots$$, set $$f(n) = n$$ for $$n = 2, 3, \ldots$$, and let $$f(x)$$ be linear and continuous on each subinterval $$\left[n - \dfrac{1}{n^3},\; n\right]$$ and $$\left[n,\; n + \dfrac{1}{n^3}\right]$$. Then $$f$$ is continuous, non-negative, unbounded, and its improper integral is the convergent sum of triangle areas:

$$
\int_{0}^{+\infty} f(x)\, dx = \sum_{n=2}^{\infty} \frac{1}{n^2} < +\infty.
$$
</details>

<details markdown="1">
<summary>Problem 3</summary>

For any $$\varepsilon > 0$$, choose $$k$$ such that $$\lvert x_n \rvert < \varepsilon$$ for all $$n > k$$. Fixing this $$k$$, for $$n > k$$ we have

$$
\lvert z_n \rvert \leqslant \sum_{i=1}^{k} \frac{\lvert x_i \rvert}{(n - i + 2)^2} + \sum_{i=k+1}^{n} \frac{\lvert x_i \rvert}{(n - i + 2)^2} \leqslant \sum_{i=1}^{k} \frac{\lvert x_i \rvert}{(n - i + 2)^2} + \varepsilon A,
$$

where $$A = \displaystyle\sum_{i=2}^{\infty} \frac{1}{i^2}$$. For fixed $$k$$, choose $$n$$ sufficiently large so that the first finite sum is less than $$\varepsilon$$. Then $$\lvert z_n \rvert < \varepsilon(1 + A)$$ for all sufficiently large $$n$$, whence $$z_n \to 0$$.

*Remark.* This also follows immediately from the Toeplitz–Schur theorem for the regular transformation matrix $$c_{n,k} = (n + 2 - k)^{-2}$$ for $$k \leqslant n$$ and $$c_{n,k} = 0$$ for $$k > n$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

First suppose that at least one of the matrices, say $$A$$, is nonsingular. Then $$AB = A(BA)A^{-1}$$ is similar to $$BA$$, so their characteristic polynomials coincide: $$\det(AB - \lambda I) = \det(BA - \lambda I)$$, and hence their eigenvalues coincide.

Now suppose both matrices are singular. Choose a sequence $$s_n \to 0$$ such that no $$s_n$$ is an eigenvalue of $$A$$, and set $$A_n = A - s_n I$$. Each $$A_n$$ is nonsingular and $$A_n \to A$$ as $$n \to \infty$$. By the nonsingular case, $$\det(A_n B - \lambda I) = \det(B A_n - \lambda I)$$. Passing to the limit as $$n \to \infty$$ gives $$\det(AB - \lambda I) = \det(BA - \lambda I)$$, so $$AB$$ and $$BA$$ have the same eigenvalues.
</details>

<details markdown="1">
<summary>Problem 5</summary>

Since $$f''$$ exists on $$\mathbb{R}$$, both $$f$$ and $$f'$$ are continuous on $$\mathbb{R}$$. If $$f' \equiv 0$$, the claim is trivial. Otherwise, we show $$f'$$ cannot be monotonic. Suppose for contradiction that $$f'$$ is monotonically increasing (the decreasing case is analogous). Then either $$f'(x) \geqslant A > 0$$ for all $$x \geqslant x'$$, or $$f'(x) \leqslant A < 0$$ for all $$x \leqslant x'$$. Integrating gives $$f(x) \geqslant Ax + B \to +\infty$$ as $$x \to +\infty$$ in the first case, and $$f(x) \leqslant Ax + B$$ with $$A < 0$$ (so $$f(x) \to +\infty$$ as $$x \to -\infty$$) in the second case—contradicting the boundedness of $$f$$. Thus $$f'$$ is not monotonic; by continuity, there exist $$x_1 < x_2$$ with $$f'(x_1) = f'(x_2)$$, and Rolle's theorem yields $$x_0 \in (x_1, x_2)$$ with $$f''(x_0) = 0$$.
</details>

<details markdown="1">
<summary>Problem 6</summary>

The inequality follows directly from the identity

$$
\int_{0}^{\pi} \Big(\big(f'(x)\big)^2 - f^2(x)\Big)\, dx = \int_{0}^{\pi} \big(f'(x) - f(x)\cot x\big)^2\, dx.
$$

To establish this identity, it suffices to show that

$$
2\int_{0}^{\pi} f(x)f'(x)\cot x\, dx = \int_{0}^{\pi} f^2(x)(1 + \cot^2 x)\, dx = \int_{0}^{\pi} \frac{f^2(x)}{\sin^2 x}\, dx.
$$

Interpreted as improper integrals, all of these converge because by Taylor's formula at the endpoints,

$$
f(x) = f'(0)\,x + o(x) \quad (x \to 0^+), \qquad f(x) = f'(\pi)(x - \pi) + o(x - \pi) \quad (x \to \pi^-).
$$

Integrating the last integral by parts gives

$$
\int_{0}^{\pi} \frac{f^2(x)}{\sin^2 x}\, dx = -\int_{0}^{\pi} f^2(x)\, d(\cot x) = \lim_{x \to 0^+}\big(f^2(x)\cot x\big) - \lim_{x \to \pi^-}\big(f^2(x)\cot x\big) + 2\int_{0}^{\pi} f(x)f'(x)\cot x\, dx = 2\int_{0}^{\pi} f(x)f'(x)\cot x\, dx,
$$

which completes the proof.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-2004/' | relative_url }}">&larr; SPbPU 2004</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-2006/' | relative_url }}">SPbPU 2006 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 1.2 (pp. 13–17). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

---
layout: page
title: "Saint Petersburg Technical Universities Student Olympiad 2004"
lang: en
permalink: /en/tuyen-tap/spbpu-yanovich/spbpu-tech-2004/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/spbpu-yanovich/' | relative_url }}">SPbPU (Yanovich)</a> / <strong>SPb Tech 2004</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>Задачи студенческих математических олимпиад</em> (E. A. Yanovich, SPbPU, 2009) &middot; Section 2.1 &middot; 12 problems, with solutions
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The 2004 Saint Petersburg inter-university technical student mathematics olympiad (Part 2, Section 2.1) consists of 12 problems (2 to 10 points) covering L'Hôpital limits, complex inequalities, inverse asymptotes, nowhere-continuous products, geometric probability, improper integrals, integral equations, positive symmetric matrices, calculus of variations, and a Laguerre–Rolle theorem for real-rooted polynomials.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1** *(2 points)*. Find the limit

$$
\lim_{x \to +\infty} \frac{\left(\displaystyle\int_{0}^{x} e^{t^2}\, dt\right)^2}{\displaystyle\int_{0}^{x} e^{2t^2}\, dt}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2** *(3 points)*. Sketch in the complex plane the set of points satisfying

$$
\lvert z^2 - 3z \rvert + 1 < \lvert z \rvert + \lvert z - 3 \rvert.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3** *(4 points)*. Find the asymptotes of the inverse function $$f^{-1}$$, given

$$
f(x) = 4x - \arctan x.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4** *(5 points)*. The functions $$fg$$, $$gh$$, and $$fh$$ are infinitely differentiable on $$\mathbb{R}$$. Does it follow that at least one of $$f, g, h$$ is continuous at at least one point?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5** *(6 points)*. Two distinct diagonals of a convex $$n$$-gon ($$n \geqslant 4$$) are chosen at random. What is the probability that they intersect inside the polygon?
</div>

<div class="textbook-statement" markdown="1">
**Problem 6** *(6 points)*. Evaluate the integral

$$
I = \int_{-1}^{1} \frac{dx}{(e^x + 1)(x^2 + 1)}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 7** *(6 points)*. Investigate the convergence of the improper integral

$$
\int_{0}^{+\infty} \frac{dx}{1 + x^4 \cos^2 x}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 8** *(7 points)*. A sequence $$\{a_n\}$$ satisfies $$a_1 = 3$$ and

$$
a_n = a_{n-1} - \frac{1}{(n - 1)\cdot n \cdot n!}, \qquad n = 2, 3, \ldots
$$

Find $$\displaystyle\lim_{n \to \infty} a_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 9** *(8 points)*. Does there exist a continuous function $$f(t)$$ on $$(1, +\infty)$$ such that

$$
\int_{x}^{x^2} f(t)\, dt = 1, \qquad \forall x > 1?
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 10** *(8 points)*. Every entry of an $$n \times n$$ real symmetric matrix is positive. Prove that it has at least one positive eigenvalue.
</div>

<div class="textbook-statement" markdown="1">
**Problem 11** *(10 points)*. Let $$a > 0$$ and let $$f(x)$$ be a differentiable function satisfying

$$
\int_{0}^{+\infty} \Big(a f^2(x) + \big(f'(x)\big)^2\Big)\, dx = 1.
$$

Find the maximum possible value of $$f(0)$$ in terms of $$a$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 12** *(10 points)*. Let $$f(x)$$ be a real polynomial of degree $$n$$ and define

$$
\Phi(x) = f(x) + \frac{f'(x)}{2} + \frac{f''(x)}{2^2} + \cdots + \frac{f^{(n)}(x)}{2^n}.
$$

Prove that if all roots of $$\Phi(x)$$ are real, then all roots of $$f(x)$$ are also real.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Applying L'Hôpital's rule twice gives

$$
\lim_{x \to +\infty} \frac{\left(\displaystyle\int_{0}^{x} e^{t^2}\, dt\right)^2}{\displaystyle\int_{0}^{x} e^{2t^2}\, dt} = \lim_{x \to +\infty} \frac{2\displaystyle\int_{0}^{x} e^{t^2}\, dt}{e^{x^2}} = \lim_{x \to +\infty} \frac{2 e^{x^2}}{2x e^{x^2}} = 0.
$$
</details>

<details markdown="1">
<summary>Problem 2</summary>

Factoring gives $$\big(\lvert z - 3 \rvert - 1\big)\big(\lvert z \rvert - 1\big) < 0$$. Since the two open disks $$\lvert z \rvert < 1$$ and $$\lvert z - 3 \rvert < 1$$ are disjoint, the solution set is the union of the two open disks centered at $$(0, 0)$$ and $$(3, 0)$$ with radius $$1$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

The asymptotes of $$f(x) = 4x - \arctan x$$ are $$y = 4x - \dfrac{\pi}{2}$$ as $$x \to +\infty$$ and $$y = 4x + \dfrac{\pi}{2}$$ as $$x \to -\infty$$. Swapping $$x$$ and $$y$$ yields the asymptotes of $$f^{-1}$$:

$$
y = \frac{x}{4} + \frac{\pi}{8} \quad (x \to +\infty), \qquad y = \frac{x}{4} - \frac{\pi}{8} \quad (x \to -\infty).
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

**No.** Partition $$\mathbb{R}$$ into three pairwise disjoint dense sets $$A, B, C$$ (e.g., $$A = \mathbb{Q}$$, $$B = \mathbb{Q} + \sqrt{2}$$, $$C = \mathbb{R} \setminus (A \cup B)$$), and let $$f, g, h$$ be their characteristic functions. Then $$fg = gh = fh \equiv 0$$ are smooth, while each of $$f, g, h$$ is discontinuous everywhere.
</details>

<details markdown="1">
<summary>Problem 5</summary>

There are $$d = \dfrac{n(n - 3)}{2}$$ diagonals, so $$N = \binom{d}{2} = \dfrac{n(n - 3)(n(n - 3) - 2)}{8}$$ unordered pairs of distinct diagonals. Each set of 4 vertices determines a unique intersecting pair, giving $$M = \binom{n}{4}$$. Hence

$$
P = \frac{M}{N} = \frac{8\binom{n}{4}}{n(n - 3)\big(n(n - 3) - 2\big)}.
$$
</details>

<details markdown="1">
<summary>Problem 6</summary>

Substituting $$t = -x$$ gives

$$
I = \int_{-1}^{1} \frac{e^t\, dt}{(e^t + 1)(t^2 + 1)} = \int_{-1}^{1} \frac{dt}{t^2 + 1} - I = \frac{\pi}{2} - I,
$$

so $$I = \dfrac{\pi}{4}$$.
</details>

<details markdown="1">
<summary>Problem 7</summary>

On $$[\pi n, \pi(n + 1)]$$ we have $$x^4 \geqslant \pi^4 n^4$$, so

$$
\int_{\pi n}^{\pi(n+1)} \frac{dx}{1 + x^4 \cos^2 x} \leqslant \int_{0}^{\pi} \frac{dx}{1 + \pi^4 n^4 \cos^2 x} = \frac{\pi}{\sqrt{1 + \pi^4 n^4}}.
$$

Since $$\displaystyle\sum_{n=0}^{\infty} \frac{\pi}{\sqrt{1 + \pi^4 n^4}} < +\infty$$, the positive integrand has a finite integral over $$[0, +\infty)$$, so the integral converges.
</details>

<details markdown="1">
<summary>Problem 8</summary>

Rewriting the recurrence as

$$
a_n = 3 - \sum_{k=2}^{n} \left(\frac{1}{(k - 1)\,k!} - \frac{1}{k\,k!}\right)
$$

and regrouping gives

$$
a_n = 2 + \frac{1}{2!} + \frac{1}{3!} + \cdots + \frac{1}{n!} + \frac{1}{n\,n!},
$$

whence $$\displaystyle\lim_{n \to \infty} a_n = e$$.
</details>

<details markdown="1">
<summary>Problem 9</summary>

**Yes.** Differentiating gives $$2x f(x^2) - f(x) = 0$$, so setting $$F(x) = x f(x)$$ yields $$2 F(x^2) = F(x)$$. Taking $$F(x) = c / \ln x$$ gives $$f(x) = c / (x \ln x)$$. Substituting into the integral gives $$c \ln 2 = 1$$, so

$$
f(x) = \frac{1}{\ln 2 \cdot x \ln x}
$$

is continuous on $$(1, +\infty)$$ and satisfies the condition.
</details>

<details markdown="1">
<summary>Problem 10</summary>

Since the matrix is real symmetric, all its eigenvalues are real. Their sum equals the trace $$\operatorname{tr}(A) = \sum_{i=1}^{n} a_{ii} > 0$$, so at least one eigenvalue must be positive.
</details>

<details markdown="1">
<summary>Problem 11</summary>

Convergence of the integral implies $$f(+\infty) = 0$$. By AM–GM,

$$
1 = \int_{0}^{+\infty} \Big(a f^2(x) + \big(f'(x)\big)^2\Big)\, dx \geqslant \left\lvert \int_{0}^{+\infty} 2\sqrt{a}\, f(x) f'(x)\, dx \right\rvert = \sqrt{a}\, f^2(0),
$$

so $$\lvert f(0) \rvert \leqslant \dfrac{1}{\sqrt[4]{a}}$$. Equality is achieved by $$f(x) = \dfrac{e^{-x\sqrt{a}}}{\sqrt[4]{a}}$$.
</details>

<details markdown="1">
<summary>Problem 12</summary>

Consider $$\varphi(x) = e^{-2x}\Phi(x)$$. Its derivative is $$\varphi'(x) = e^{-2x}\big(\Phi'(x) - 2\Phi(x)\big) = -2 e^{-2x} f(x)$$. If $$\Phi$$ has $$k$$ distinct real roots $$x_1 < \cdots < x_k$$ with multiplicities $$r_1, \ldots, r_k$$ summing to $$n$$, then each $$x_i$$ is a root of $$\varphi'$$ of multiplicity at least $$r_i - 1$$ (contributing $$n - k$$ roots), Rolle's theorem gives $$k - 1$$ roots in the intervals $$(x_i, x_{i+1})$$, and since $$\lim_{x \to +\infty} \varphi(x) = 0$$, the generalized Rolle's theorem gives one more root in $$(x_k, +\infty)$$. Thus $$f(x)$$ has at least $$n$$ real roots (counted with multiplicity), so all its roots are real.
</details>

<nav class="thtt-nav-footer">
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-2008/' | relative_url }}">&larr; SPbPU 2008 (Part 1)</a>
  </div>
  <div>
    <a class="thtt-nav-btn" href="{{ '/en/tuyen-tap/spbpu-yanovich/spbpu-tech-2005/' | relative_url }}">SPb Tech 2005 &rarr;</a>
  </div>
</nav>

<p class="mp-credit">Source: E. A. Yanovich, <em>Задачи студенческих математических олимпиад</em>, SPbPU, 2009, Section 2.1 (pp. 38–43). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

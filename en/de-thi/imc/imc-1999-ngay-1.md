---
layout: page
title: "IMC 1999, Day 1 (Keszthely, July 29–August 2, 1999)"
lang: en
permalink: /en/de-thi/imc/imc-1999-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1999, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 1, Keszthely, July 29–August 2, 1999 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper consists of 6 problems, numbered from 1 to 6. The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** a) Show that for every $$m \in \mathbb{N}$$ there exists a real $$m \times m$$ matrix $$A$$ such that $$A^3 = A + I$$, where $$I$$ is the $$m \times m$$ identity matrix. *(6 points)*

b) Show that $$\det A > 0$$ for every real $$m \times m$$ matrix $$A$$ satisfying $$A^3 = A + I$$. *(14 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Does there exist a bijection $$\pi : \mathbb{N} \to \mathbb{N}$$ such that

$$
\sum_{n=1}^{\infty} \frac{\pi(n)}{n^2} < \infty?
$$

*(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Suppose a function $$f : \mathbb{R} \to \mathbb{R}$$ satisfies

$$
\left\vert \sum_{k=1}^{n} 3^k \bigl(f(x + ky) - f(x - ky)\bigr) \right\vert \le 1 \tag{1}
$$

for every positive integer $$n$$ and all $$x, y \in \mathbb{R}$$. Prove that $$f$$ is constant. *(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Find all strictly monotonic functions $$f : (0, +\infty) \to (0, +\infty)$$ such that $$f\left(\frac{x^2}{f(x)}\right) \equiv x$$. *(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Suppose $$2n$$ points of an $$n \times n$$ grid are marked. Show that for some $$k > 1$$ one can choose $$2k$$ distinct marked points $$a_1, \ldots, a_{2k}$$ such that $$a_1, a_2$$ lie in the same row, $$a_2, a_3$$ lie in the same column, ..., $$a_{2k-1}, a_{2k}$$ lie in the same row, and $$a_{2k}, a_1$$ lie in the same column. *(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** a) For each $$1 < p < \infty$$, find a constant $$c_p < \infty$$ such that if $$f : [-1, 1] \to \mathbb{R}$$ is continuously differentiable with $$f(1) > f(-1)$$ and $$\vert f'(y)\vert \le 1$$ for all $$y \in [-1, 1]$$, then there exists $$x \in [-1, 1]$$ with $$f'(x) > 0$$ and

$$
\vert f(y) - f(x)\vert \le c_p (f'(x))^{1/p} \vert y - x\vert \qquad \text{for all } y \in [-1, 1].
$$

*(10 points)*

b) Does such a constant exist for $$p = 1$$? *(10 points)*
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** a) The diagonal matrix $$A = \lambda I$$ solves $$A^3 = A + I$$ if and only if $$\lambda^3 = \lambda + 1$$, since $$A^3 - A - I = (\lambda^3 - \lambda - 1)I$$. Being a cubic equation, it always has a real root.

b) The polynomial $$p(x) = x^3 - x - 1$$ has one positive real root $$\lambda_1$$ (since $$p(0) = -1 < 0$$) and two complex conjugate roots $$\lambda_2, \lambda_3$$ (its discriminant is $$\left(\frac{-1}{3}\right)^3 + \left(\frac{-1}{2}\right)^2 = \frac{23}{108} > 0$$, or by checking local extrema).

If $$A^3 = A + I$$, the only possible eigenvalues of $$A$$ are $$\lambda_1, \lambda_2, \lambda_3$$. Since $$A$$ is real, its characteristic polynomial has real coefficients, so $$\lambda_2$$ and $$\lambda_3$$ occur with the same multiplicity $$\beta$$. Letting $$\alpha$$ be the multiplicity of $$\lambda_1$$,

$$
\det A = \lambda_1^\alpha \lambda_2^\beta \lambda_3^\beta = \lambda_1^\alpha (\lambda_2 \lambda_3)^\beta > 0,
$$

because $$\lambda_1 > 0$$ and $$\lambda_2 \lambda_3 = \vert\lambda_2\vert^2 > 0$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution 1.** No. Let $$\pi$$ be any permutation of $$\mathbb{N}$$ and take any $$N \in \mathbb{N}$$. Among the $$2N$$ values $$\pi(N + 1), \ldots, \pi(3N)$$, at most $$N$$ can be $$\le N$$, so at least $$N$$ of them exceed $$N$$. Therefore

$$
\sum_{n=N+1}^{3N} \frac{\pi(n)}{n^2} \ge \frac{1}{(3N)^2} \sum_{n=N+1}^{3N} \pi(n) > \frac{1}{9N^2} \cdot N^2 = \frac{1}{9}.
$$

Hence the series diverges.

**Solution 2.** For every $$n \in \mathbb{N}$$, the numbers $$\pi(1), \ldots, \pi(n)$$ are distinct positive integers, so $$\pi(1) + \cdots + \pi(n) \ge 1 + \cdots + n = \frac{n(n+1)}{2}$$. Summing by parts,

$$
\begin{aligned}
\sum_{n=1}^{\infty} \frac{\pi(n)}{n^2} &= \sum_{n=1}^{\infty} (\pi(1) + \cdots + \pi(n)) \left(\frac{1}{n^2} - \frac{1}{(n + 1)^2}\right) \\
&\ge \sum_{n=1}^{\infty} \frac{n(n + 1)}{2} \cdot \frac{2n + 1}{n^2 (n + 1)^2} = \sum_{n=1}^{\infty} \frac{2n + 1}{2n(n + 1)} \ge \sum_{n=1}^{\infty} \frac{1}{n + 1} = \infty.
\end{aligned}
$$
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** Replacing $$n$$ by $$n - 1$$ in (1) gives

$$
\left\vert \sum_{k=1}^{n-1} 3^k \bigl(f(x + ky) - f(x - ky)\bigr) \right\vert \le 1. \tag{2}
$$

Subtracting (2) from (1) yields

$$
\bigl\vert3^n (f(x + ny) - f(x - ny))\bigr\vert \le 2,
$$

so

$$
\vert f(x + ny) - f(x - ny)\vert \le \frac{2}{3^n}. \tag{3}
$$

For arbitrary $$u, v \in \mathbb{R}$$ and $$n \in \mathbb{N}$$, set $$x = \frac{u + v}{2}$$ and $$y = \frac{v - u}{2n}$$ so that $$x - ny = u$$ and $$x + ny = v$$. Then (3) gives

$$
\vert f(u) - f(v)\vert \le \frac{2}{3^n}.
$$

Since $$\frac{2}{3^n}$$ can be made arbitrarily small, $$f(u) = f(v)$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Set $$g(x) = \frac{f(x)}{x}$$. Then $$g\left(\frac{x}{g(x)}\right) = g(x)$$. By induction, $$g\left(\frac{x}{g^n(x)}\right) = g(x)$$, i.e.

$$
f\left(\frac{x}{g^n(x)}\right) = \frac{x}{g^{n-1}(x)}, \qquad n \in \mathbb{N}. \tag{1}
$$

On the other hand, substituting $$f(x)$$ for $$x$$ in $$f\left(\frac{x^2}{f(x)}\right) = x$$ and using injectivity of $$f$$ gives $$\frac{f^2(x)}{f(f(x))} = x$$, i.e. $$g(xg(x)) = g(x)$$. By induction, $$g(xg^n(x)) = g(x)$$, which rewrites as

$$
f(xg^n(x)) = xg^{n-1}(x), \qquad n \in \mathbb{N}. \tag{2}
$$

Let $$f^{(m)} = \underbrace{f \circ f \circ \cdots \circ f}_{m\text{ times}}$$. From (1) and (2) we get

$$
f^{(m)}(xg^n(x)) = xg^{n-m}(x), \qquad m, n \in \mathbb{N}. \tag{3}
$$

Now we prove $$g$$ is constant. Suppose $$g(x_1) < g(x_2)$$. Choose $$n \in \mathbb{N}$$ so that $$x_1 g^n(x_1) \le x_2 g^n(x_2)$$. For even $$m$$, $$f^{(m)}$$ is strictly increasing, and applying (3) yields $$x_1^m g^{n-m}(x_1) \le x_2^m g^{n-m}(x_2)$$ *(as stated in the official solution)*. For fixed $$n$$ and sufficiently large $$m$$, the reverse inequality holds, a contradiction. Hence $$g$$ is constant, i.e. $$f(x) = Cx$$ with $$C > 0$$.

Conversely, every function $$f(x) = Cx$$ ($$C > 0$$) satisfies the equation.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution 1.** We prove the stronger claim that whenever at least $$n + k$$ points are marked in an $$n \times k$$ grid, such a cycle of marked points exists.

Repeatedly delete any row or column containing at most one marked point. Each deletion decreases $$n + k$$ by $$1$$ and removes at most $$1$$ marked point, so the inequality is preserved. Because there are at least two marked points, not all points can be removed, and we arrive at a subgrid where every row and column contains at least two marked points.

Construct a sequence $$b_1, b_2, \ldots$$ of marked points: pick $$b_1$$ arbitrarily; for each $$n \ge 1$$, let $$b_{2n}$$ be another marked point in the row of $$b_{2n-1}$$, and let $$b_{2n+1}$$ be another marked point in the column of $$b_{2n}$$.

Let $$m$$ be the first index with $$b_m = b_l$$ for some $$l < m$$.
- If $$m - l$$ is even, the segments $$b_l b_{l+1}, b_{l+1} b_{l+2}, \ldots, b_{m-1} b_m$$ alternate between horizontal and vertical. Choose $$2k = m - l$$ and $$(a_1, \ldots, a_{2k}) = (b_l, \ldots, b_{m-1})$$ (for odd $$l$$) or $$(b_{l+1}, \ldots, b_m)$$ (for even $$l$$).
- If $$m - l$$ is odd, then $$b_l = b_m$$, $$b_{l+1}$$, and $$b_{m-1}$$ lie in the same row or column. Choose $$2k = m - l - 1$$ and $$(a_1, \ldots, a_{2k}) = (b_{l+1}, \ldots, b_{m-1})$$ (for even $$l$$) or $$(b_{l+2}, \ldots, b_{m-1}, b_{l+1})$$ (for odd $$l$$).

**Solution 2.** Form a bipartite graph $$G$$ whose vertices are the $$n$$ rows and $$n$$ columns of the grid, connecting row $$r$$ and column $$c$$ by an edge whenever the cell $$(r, c)$$ is marked.

Then $$G$$ has $$2n$$ vertices and $$2n$$ edges. Since an acyclic graph on $$N$$ vertices has at most $$N - 1$$ edges, $$G$$ must contain a cycle. The cycle alternates between rows and columns, and the intersections of consecutive pairs give the desired $$2k$$ marked points.
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** (a) Set $$g(x) = \max(0, f'(x))$$. Then

$$
0 < \int_{-1}^{1} f'(x)\,dx = \int_{-1}^{1} g(x)\,dx + \int_{-1}^{1} (f'(x) - g(x))\,dx,
$$

so

$$
\int_{-1}^{1} \vert f'(x)\vert\,dx = \int_{-1}^{1} g(x)\,dx + \int_{-1}^{1} (g(x) - f'(x))\,dx < 2 \int_{-1}^{1} g(x)\,dx.
$$

Fix $$p$$ and $$c$$ (to be chosen below). For any $$t > 0$$ and any $$x$$ with $$g(x) > t$$, pick an interval $$I_x$$ with endpoints $$x$$ and $$y$$ such that $$\vert f(y) - f(x)\vert > c g(x)^{1/p}\vert y - x\vert > c t^{1/p}\vert I_x\vert$$, and choose disjoint intervals $$I_{x_i}$$ covering at least one third of the measure of $$\{g > t\}$$. Setting $$I = \bigcup_i I_{x_i}$$, we have

$$
c t^{1/p} \vert I\vert \le \int_I \vert f'(x)\vert\,dx \le \int_{-1}^{1} \vert f'(x)\vert\,dx < 2 \int_{-1}^{1} g(x)\,dx,
$$

so

$$
\vert\{g > t\}\vert \le 3\vert I\vert < \frac{6}{c} t^{-1/p} \int_{-1}^{1} g(x)\,dx.
$$

Integrating over $$t \in (0, 1]$$ yields

$$
\int_{-1}^{1} g(x)\,dx = \int_{0}^{1} \vert\{g > t\}\vert\,dt < \frac{6}{c} \cdot \frac{p}{p - 1} \int_{-1}^{1} g(x)\,dx,
$$

which is a contradiction for $$c_p = \frac{6p}{p - 1}$$.

(b) No. Given $$c > 1$$, set $$\alpha = 1/c$$ and pick $$0 < \varepsilon < 1$$ so that $$\left(\frac{1 + \varepsilon}{2\varepsilon}\right)^{-\alpha} < \frac{1}{4}$$. Take an even continuous function $$g : [-1, 1] \to [-1, 1]$$ with $$g(x) = -1$$ for $$\vert x\vert \le \varepsilon$$ and $$0 \le g(x) < \alpha\left(\frac{\vert x\vert + \varepsilon}{2\varepsilon}\right)^{-\alpha - 1}$$ for $$\varepsilon < \vert x\vert \le 1$$ such that

$$
\int_{\varepsilon}^{1} g(t)\,dt > -\frac{\varepsilon}{2} + \int_{\varepsilon}^{1} \alpha\left(\frac{t + \varepsilon}{2\varepsilon}\right)^{-\alpha - 1} dt = -\frac{\varepsilon}{2} + 2\varepsilon\left(1 - \left(\frac{1 + \varepsilon}{2\varepsilon}\right)^{-\alpha}\right) > \varepsilon.
$$

Let $$f(x) = \int_0^x g(t)\,dt$$. Then $$f(1) - f(-1) \ge -2\varepsilon + 2 \int_{\varepsilon}^{1} g(t)\,dt > 0$$. For $$\varepsilon < x < 1$$ and $$y = -\varepsilon$$,

$$
\vert f(x) - f(y)\vert \ge 2\varepsilon - \int_{\varepsilon}^{x} g(t)\,dt \ge 2\varepsilon - \int_{\varepsilon}^{x} \alpha\left(\frac{t + \varepsilon}{2\varepsilon}\right)^{-\alpha - 1} dt = 2\varepsilon\left(\frac{x + \varepsilon}{2\varepsilon}\right)^{-\alpha} > \frac{g(x)\vert x - y\vert}{\alpha} = c f'(x)\vert x - y\vert.
$$

The case $$-1 < x < -\varepsilon$$ follows symmetrically with $$y = \varepsilon$$.
</details>

<p class="mp-credit">Source: IMC 1999 (6th IMC), Keszthely, Hungary, Day 1, July 29–August 2, 1999, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

---
layout: page
title: "The 87th Putnam Competition (2026) — A1 to D3"
lang: en
permalink: /en/de-thi/putnam/putnam-2026/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2026</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 87th Edition (5 Dec 2026) &middot; 12 problems (A1–D3)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 87th Putnam Competition (Saturday, December 5, 2026) features 12 problems arranged in four sessions A, B, C, D (3 problems each). Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/). Below are the statements with concise original solution write-ups.

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Let $$S$$ be the set of positive integers of the form $$(3a-1)(3b-1)$$, where $$a$$ and $$b$$ are positive integers. Determine how many of the integers $$1, 2, \dots, 2026$$ can be written as the difference of two elements of $$S$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$X$$ denote the set of $$11$$-tuples $$(x_1, x_2, \dots, x_{11})$$ of nonzero real numbers satisfying
$$x_1 + x_2 + \cdots + x_{11} = 0, \qquad x_1 + 2x_2 + \cdots + 11x_{11} = 0.$$
Determine the number of $$11$$-tuples of the form
$$\left(\frac{x_1}{\lvert x_1 \rvert}, \frac{x_2}{\lvert x_2 \rvert}, \dots, \frac{x_{11}}{\lvert x_{11} \rvert}\right)$$
as $$(x_1, x_2, \dots, x_{11})$$ ranges over $$X$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$f\colon [0, \infty) \to [0, \infty)$$ be a continuous function such that
$$f(x) + f(y) + f(x+y) \leq 1$$
for all $$x, y \geq 0$$. Prove that
$$\int_0^\infty f(x)e^{-x}\,dx \leq \frac{1}{3}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$P_n$$ be the probability that the number of heads obtained in $$n$$ flips of a fair coin is an integer multiple of $$4$$. Find all positive integers $$n$$ such that $$P_n = \frac{1}{4}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** For positive integers $$r, s$$, set $$a_0 = b_0 = 0$$ and define
$$a_n = r^2 a_{n-1} + 1, \qquad b_n = rs\, b_{n-1} + 1 \qquad (n \geq 1).$$
For which pairs $$(r, s)$$ does there exist $$n \geq 2$$ such that $$b_n$$ divides $$a_n$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$n$$ be a positive integer, and let $$F$$ be a family of $$n$$ distinct nonempty subsets of $$\{1, 2, \dots, n\}$$ such that for all distinct $$S, T \in F$$,
$$\lvert S \cap T \rvert \leq \frac{7}{9}\cdot \frac{\lvert S \rvert \cdot \lvert T \rvert}{n}.$$
Show that some set $$S \in F$$ has at most $$3$$ elements.
</div>

<div class="textbook-statement" markdown="1">
**Problem C1.** Find the number of ordered quintuples $$(a, b, c, d, e)$$ of integers in $$\{-100, -99, \dots, 99, 100\}$$ such that
$$(2!)^a (3!)^b (4!)^c (5!)^d (6!)^e = 1.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem C2.** Given distinct positive real numbers $$r_1, r_2, \dots, r_n$$, prove that there exists a positive real number $$x$$ such that
$$\sin(e^{r_1 x}) < \sin(e^{r_2 x}) < \cdots < \sin(e^{r_n x}).$$
</div>

<div class="textbook-statement" markdown="1">
**Problem C3.** An equilateral triangle of side length $$n$$ is tiled with $$n^2$$ congruent equilateral triangles of side length $$1$$, and each vertex of the tiling is colored black or white. Show that there must be a simple path along the edges of the tiling connecting at least $$\lceil 2n/3 \rceil + 1$$ vertices all of the same color.

<div style="text-align:center;margin:1rem 0;">
<svg width="240" height="210" viewBox="0 0 240 210" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Triangular grid example n=3">
  <g stroke="#64748b" stroke-width="1.5" fill="none">
    <polygon points="120,20 30,176 210,176"/>
    <line x1="90" y1="72" x2="150" y2="72"/>
    <line x1="60" y1="124" x2="180" y2="124"/>
    <line x1="90" y1="72" x2="150" y2="176"/>
    <line x1="60" y1="124" x2="90" y2="176"/>
    <line x1="150" y1="72" x2="90" y2="176"/>
    <line x1="180" y1="124" x2="150" y2="176"/>
  </g>
  <polyline points="90,72 150,72 120,124" fill="none" stroke="#0f172a" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
  <circle cx="120" cy="20" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="90" cy="72" r="7" fill="#0f172a"/>
  <circle cx="150" cy="72" r="7" fill="#0f172a"/>
  <circle cx="60" cy="124" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="120" cy="124" r="7" fill="#0f172a"/>
  <circle cx="180" cy="124" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="30" cy="176" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="90" cy="176" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="150" cy="176" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <circle cx="210" cy="176" r="6" fill="#fff" stroke="#0f172a" stroke-width="2"/>
  <text x="120" y="200" text-anchor="middle" font-size="12" fill="#475569">n = 3: path through 3 black vertices</text>
</svg>
</div>
</div>

<div class="textbook-statement" markdown="1">
**Problem D1.** Squares $$Q_1, Q_2, Q_3, \dots$$ sit along the positive $$x$$-axis touching one another, with $$Q_1$$ touching the $$y$$-axis and the upper-right corner of each square lying on the hyperbola $$xy = 1$$. Let $$s_i$$ be the side length of $$Q_i$$. Show that the series
$$\sum_{i=1}^\infty s_i s_{i+1}^2$$
converges, and find its sum.

<div style="text-align:center;margin:1rem 0;">
<svg width="280" height="190" viewBox="0 0 280 190" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Squares under the hyperbola xy=1">
  <g stroke="#334155" stroke-width="1.5">
    <line x1="25" y1="160" x2="265" y2="160"/>
    <line x1="35" y1="170" x2="35" y2="15"/>
  </g>
  <rect x="35" y="70" width="90" height="90" fill="#e0f2fe" stroke="#0284c7" stroke-width="2"/>
  <rect x="125" y="105" width="55" height="55" fill="#ede9fe" stroke="#6366f1" stroke-width="2"/>
  <rect x="180" y="119" width="41" height="41" fill="#dcfce7" stroke="#16a34a" stroke-width="2"/>
  <rect x="221" y="128" width="32" height="32" fill="#fef3c7" stroke="#d97706" stroke-width="2"/>
  <path d="M 85 18 Q 105 52 125 70 Q 152 92 180 105 Q 205 114 221 119 Q 245 125 262 128" fill="none" stroke="#dc2626" stroke-width="2"/>
  <text x="80" y="120" text-anchor="middle" font-size="13" fill="#0369a1" font-weight="bold">Q₁</text>
  <text x="152" y="137" text-anchor="middle" font-size="12" fill="#4338ca" font-weight="bold">Q₂</text>
  <text x="200" y="144" text-anchor="middle" font-size="11" fill="#15803d" font-weight="bold">Q₃</text>
  <text x="237" y="148" text-anchor="middle" font-size="10" fill="#b45309" font-weight="bold">Q₄</text>
  <text x="255" y="112" text-anchor="end" font-size="12" fill="#dc2626" font-style="italic">xy = 1</text>
</svg>
</div>
</div>

<div class="textbook-statement" markdown="1">
**Problem D2.** For positive integers $$k$$ and $$n$$, let $$S_k(n)$$ be the number of integer solutions $$(x_1, \dots, x_k)$$ to
$$x_1^2 + \cdots + x_k^2 = n.$$
Let $$d = \gcd(S_k(1), S_k(2), S_k(3), \dots)$$. Prove that $$d - 1$$ divides the sum of all positive divisors of $$k$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem D3.** Fix $$n \geq 2$$. A directed graph on $$\{1, 2, \dots, n\}$$ is generated by placing an arrow $$i \to j$$ for each pair $$i > j$$ independently with probability $$\frac{1}{n}$$.

Two players alternate moving a token starting at $$n$$ along directed arrows; a player with no legal move loses. Prove that the probability that the first player has a winning strategy is at most $$\frac{1}{2}$$.
</div>

## Solutions and Proof Sketches

### Problem A1

**Answer:** $$675$$.

Every element of $$S$$ satisfies $$(3a-1)(3b-1) \equiv 1 \pmod 3$$, so every difference of two elements in $$S$$ is divisible by $$3$$. Conversely, for any integer $$n \geq 1$$:
$$6n = (3(n+1)-1)(3\cdot 1 - 1) - (3\cdot 1 - 1)(3\cdot 1 - 1),$$
$$6n-3 = (3(n+4)-1)(3\cdot 1 - 1) - (3\cdot 2 - 1)(3\cdot 2 - 1).$$
Hence the representable integers in $$\{1, \dots, 2026\}$$ are precisely the multiples of $$3$$, giving $$\lfloor 2026/3 \rfloor = 675$$.

### Problem A2

**Answer:** $$2^{11} - 22 = 2026$$.

Let $$I_+ = \{i : x_i > 0\}$$ and $$I_- = \{i : x_i < 0\}$$. The linear system means $$I_+$$ and $$I_-$$ admit positive weights whose centroids coincide, which holds if and only if the open convex hulls of $$I_+$$ and $$I_-$$ intersect — i.e., no cut $$k \in \{1, \dots, 10\}$$ separates $$I_+$$ and $$I_-$$. Excluding the $$2$$ constant sign patterns and the $$2 \times 10 = 20$$ separated sign patterns leaves $$2^{11} - 22 = 2026$$.

### Problem A3

Set $$g(t) = \int_0^\infty f(x)e^{-tx}\,dx$$ for $$t > 0$$. Since $$0 \leq f(x) \leq 1$$, we have $$0 \leq g(t) \leq 1/t$$. Multiplying $$f(x) + f(y) + f(x+y) \leq 1$$ by $$e^{-t(x+y)}$$ and integrating over $$[0, \infty)^2$$ yields
$$\frac{2}{t}g(t) + \int_0^\infty u f(u)e^{-tu}\,du \leq \frac{1}{t^2},$$
which rearranges to $$2t\,g(t) - t^2 g'(t) \leq 1$$. Dividing by $$t^4$$ gives $$-\frac{d}{dt}(t^{-2}g(t)) \leq t^{-4}$$. Integrating from $$t = 1$$ to $$\infty$$ and using $$\lim_{t\to\infty} t^{-2}g(t) = 0$$ gives $$g(1) \leq \int_1^\infty t^{-4}\,dt = \frac{1}{3}$$.

### Problem B1

**Answer:** $$n \equiv 2 \pmod 4$$.

By the roots-of-unity filter with $$\{1, i, -1, -i\}$$,
$$P_n = \frac{1}{4} + \frac{(1+i)^n + (1-i)^n}{2^{n+2}}.$$
Thus $$P_n = \frac{1}{4} \iff (1+i)^n + (1-i)^n = 0 \iff i^n = -1 \iff n \equiv 2 \pmod 4.$$

### Problem B2

**Answer:** $$s = 1$$ or $$r = s$$.

We have $$a_n = 1 + r^2 + \cdots + r^{2n-2}$$ and $$b_n = 1 + rs + \cdots + (rs)^{n-1}$$. If $$r = s$$, then $$a_n = b_n$$ for all $$n$$. If $$s = 1$$, taking $$n = 3$$ gives $$a_3 = (r^2 + r + 1)(r^2 - r + 1)$$, divisible by $$b_3 = r^2 + r + 1$$. Otherwise, $$s \neq r$$ and $$s \geq 2$$ yields no solution (see [Putnam Archive](https://kskedlaya.org/putnam-archive/) for the full divisibility proof).

### Problem B3

Associate each $$S \in F$$ with its indicator vector $$v_S \in \mathbb{R}^n$$. Assuming $$\lvert S \rvert \geq 4$$ for all $$S \in F$$, apply a positive-semidefinite / Cauchy–Schwarz bound to the intersection matrix $$G_{S,T} = \lvert S \cap T \rvert$$ shifted by $$\frac{7}{9n}\lvert S \rvert \lvert T \rvert$$ (full proof at [Putnam Archive](https://kskedlaya.org/putnam-archive/)).

### Problem C1

**Answer:** $$17751$$.

Prime factorization gives $$2^{a+b+3c+3d+4e}\,3^{b+c+d+2e}\,5^{d+e} = 1$$, which is equivalent to $$d = -e$$, $$a = -2c$$, and $$b + e = -c$$. Hence $$-50 \leq c \leq 50$$, and for each $$c$$ there are $$201 - \lvert c \rvert$$ valid pairs $$(b, e)$$, giving
$$\sum_{c=-50}^{50}(201 - \lvert c \rvert) = 17751.$$

### Problem C2

Prove more generally that every ordering $$\sigma$$ of $$\{1, \dots, n\}$$ is achievable by induction on $$n$$: assuming without loss of generality $$0 < r_1 < \cdots < r_n$$, choose a short interval where $$\sin(e^{r_1 x}), \dots, \sin(e^{r_{n-1}x})$$ stay in the desired order while $$e^{r_n x}$$ sweeps through multiple full $$2\pi$$ periods, allowing $$\sin(e^{r_n x})$$ to be placed anywhere in $$(-1, 1)$$.

### Problem C3

Model the grid as the triangular graph $$T_n$$ with barycentric coordinates $$(i, j, k) \in \mathbb{Z}_{\geq 0}^3$$, $$i + j + k = n$$. By analyzing monochromatic connected components relative to the three sides $$S_1, S_2, S_3$$ (full details at [Putnam Archive](https://kskedlaya.org/putnam-archive/)), one extracts a simple monochromatic path on at least $$\lceil 2n/3 \rceil + 1$$ vertices.

### Problem D1

**Answer:** Converges to $$1$$.

Let $$t_n = s_1 + \cdots + s_n$$ with $$t_1 = s_1 = 1$$. The upper-right corner $$(t_n, s_n)$$ lies on $$xy = 1$$, so $$s_n = 1/t_n$$. Therefore
$$\sum_{i=1}^n s_i s_{i+1}^2 = \sum_{i=1}^n \frac{t_{i+1} - t_i}{t_i t_{i+1}} = \sum_{i=1}^n \left(\frac{1}{t_i} - \frac{1}{t_{i+1}}\right) = 1 - \frac{1}{t_{n+1}}.$$
The increasing sequence $$\{t_n\}$$ cannot converge to a finite limit $$L$$ since taking limits in $$t_n(t_n - t_{n-1}) = 1$$ would give $$0 = 1$$. Thus $$t_n \to \infty$$ and the series converges to $$1$$.

### Problem D2

Write $$k = 2^a b$$ with $$b$$ odd and $$a \geq 0$$. One shows $$d = 2^{a+1}$$, so $$d - 1 = 2^{a+1} - 1 = \sigma(2^a)$$, which divides $$\sigma(2^a)\sigma(b) = \sigma(k)$$ by multiplicativity of $$\sigma$$ (note $$S_k(1) = 2k = 2^{a+1}b$$).

### Problem D3

Set $$q = 1 - 1/n$$ and let $$p_k$$ be the probability that vertex $$k$$ is a losing position (no arrow to any smaller losing vertex). Let $$M$$ be the number of losing vertices among $$\{1, \dots, k-1\}$$; then $$p_k = \mathbb{E}[q^M]$$. An inductive bound yields $$p_n \geq \frac{1}{2}$$, so the first player wins with probability $$1 - p_n \leq \frac{1}{2}$$.

</article>

---
layout: page
title: "The 67th Putnam Competition (2006) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2006/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2006</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 67th Edition (2 Dec 2006) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 67th Putnam Competition (Saturday, December 2, 2006) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Find the volume of the region of points $$(x, y, z)$$ satisfying $$(x^2 + y^2 + z^2 + 8)^2 \leq 36(x^2 + y^2)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Alice and Bob alternate removing $$p - 1$$ stones (for some prime $$p$$) from a heap of $$n$$ stones (Alice first; last stone wins). Prove there are infinitely many $$n$$ for which Bob has a winning strategy.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Define $$x_k = k$$ for $$1 \leq k \leq 2006$$ and $$x_{k+1} = x_k + x_{k-2005}$$ for $$k \geq 2006$$. Show that the sequence contains $$2005$$ consecutive terms each divisible by $$2006$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Find the average number of local maxima of a uniformly random permutation of $$\{1, \dots, n\}$$ ($$n > 1$$).
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$n$$ be a positive odd integer and $$\theta/\pi$$ irrational. Set $$a_k = \tan(\theta + k\pi/n)$$ for $$k = 1, \dots, n$$. Show that $$\frac{a_1 + \cdots + a_n}{a_1 \cdots a_n}$$ is an integer and find its value.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Four points are chosen uniformly and independently inside a circle. Find the probability that they are the vertices of a convex quadrilateral.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Show that the curve $$x^3 + 3xy + y^3 = 1$$ contains a unique equilateral triangle, and find its area.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Prove that for any $$n$$ real numbers $$X = \{x_1, \dots, x_n\}$$, there exist a nonempty subset $$S \subseteq X$$ and an integer $$m$$ with $$\left\lvert m + \sum_{s \in S} s \right\rvert \leq \frac{1}{n + 1}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** For a finite planar set $$S$$, let $$L_S$$ be the number of unordered partitions $$\{A, B\}$$ of $$S$$ separable by a line disjoint from $$S$$. Find $$\max_{\lvert S \rvert = n} L_S$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$Z = \{0, 1\}^n \subset \mathbb{R}^n$$. Find the maximum of $$\lvert V \cap Z \rvert$$ over all $$k$$-dimensional subspaces $$V \subseteq \mathbb{R}^n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Find the maximum of $$\int_0^1 x^2 f(x)\,dx - \int_0^1 x f(x)^2\,dx$$ over all continuous $$f: [0, 1] \to \mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$k > 1$$ be an integer, $$a_0 > 0$$, and $$a_{n+1} = a_n + a_n^{-1/k}$$ for $$n \geq 0$$. Evaluate $$\lim_{n \to \infty} \frac{a_n^{k+1}}{n^k}$$.
</div>

## Solutions & Sketches

### Problem A1

**Answer:** $$6\pi^2$$.

In cylindrical coordinates $$r = \sqrt{x^2 + y^2}$$, the region is the solid torus $$(r - 3)^2 + z^2 \leq 1$$, whose volume by Pappus's theorem is $$2\pi \cdot 3 \cdot \pi = 6\pi^2$$.

### Problem A2

If only finitely many losing positions $$B = \{0, b_1, \dots, b_m\}$$ existed, the Chinese Remainder Theorem yields $$N > \max B$$ such that $$N - b_j + 1$$ is composite for every $$j$$, so Alice cannot move from $$N$$ into $$B$$, contradicting $$N \notin B$$.

### Problem A3

Since the recurrence is reversible modulo $$2006$$, it is purely periodic. Running it backward from $$x_1, \dots, x_{2006}$$ produces $$2005$$ consecutive zeros at negative indices, which reappear at positive indices by periodicity.

### Problem A4

**Answer:** $$\frac{n + 1}{3}$$.

By linearity of expectation, the probability of a local maximum is $$1/2$$ at $$k = 1, n$$ and $$1/3$$ at each interior index $$1 < k < n$$, summing to $$\frac{n + 1}{3}$$.

### Problem A5

**Answer:** $$n$$ if $$n \equiv 1 \pmod{4}$$, and $$-n$$ if $$n \equiv 3 \pmod{4}$$.

The numbers $$a_k$$ are the roots of $$(1 + it)^n - e^{2in\theta}(1 - it)^n = 0$$; Vieta's formulas give $$\frac{\sum a_k}{\prod a_k} = i^{n-1} n = (-1)^{(n-1)/2} n$$.

### Problem A6

**Answer:** $$1 - \frac{35}{12\pi^2}$$.

The complement occurs when one point falls inside the triangle of the other three, with probability $$4 \cdot \mathbb{E}[\text{Area}(\triangle P_1 P_2 P_3)] / \pi = \frac{35}{12\pi^2}$$ (Sylvester's four-point problem).

### Problem B1

**Answer:** $$\frac{3\sqrt{3}}{2}$$.

Factoring gives $$(x + y - 1)\cdot \frac{1}{2}\bigl((x + 1)^2 + (y + 1)^2 + (x - y)^2\bigr) = 0$$, which is the union of the line $$x + y = 1$$ and the isolated point $$(-1, -1)$$. The unique equilateral triangle has apex $$(-1, -1)$$ and altitude $$h = \frac{3}{\sqrt{2}}$$, giving area $$\frac{h^2}{\sqrt{3}} = \frac{3\sqrt{3}}{2}$$.

### Problem B2

Sort the fractional parts of the $$n + 1$$ prefix sums $$s_0 = 0, s_1, \dots, s_n$$ on the unit circle; by the pigeonhole principle two adjacent fractional parts lie within $$\frac{1}{n + 1}$$, giving a nonempty subset $$S$$ with the desired bound.

### Problem B3

**Answer:** $$\binom{n}{2} + 1$$.

By projective duality, $$n$$ lines divide the plane into at most $$\binom{n}{2} + 1$$ regions (counting opposite half-spaces once plus the empty partition), attained by vertices of a convex $$n$$-gon.

### Problem B4

**Answer:** $$2^k$$.

Achieved by $$x_1 = \dots = x_{n-k} = 0$$. Induct on $$n$$ by intersecting $$V$$ with the two hyperplanes $$x_n = 0$$ and $$x_n = 1$$ (each affine slice has dimension at most $$k - 1$$ if both are nonempty).

### Problem B5

**Answer:** $$\frac{1}{16}$$.

Completing the square gives $$I(f) - J(f) = \int_0^1 \bigl(\frac{x^3}{4} - x(f(x) - \frac{x}{2})^2\bigr)\,dx \leq \frac{1}{16}$$, attained at $$f(x) = x/2$$.

### Problem B6

**Answer:** $$\left(\frac{k + 1}{k}\right)^k$$.

Since $$a_n \to \infty$$, $$a_{n+1}^{(k+1)/k} - a_n^{(k+1)/k} \to \frac{k + 1}{k}$$. By Stolz–Cesàro, $$a_n^{(k+1)/k} / n \to \frac{k + 1}{k}$$, so $$a_n^{k+1} / n^k \to \left(\frac{k + 1}{k}\right)^k$$.

</article>

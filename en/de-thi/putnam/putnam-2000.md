---
layout: page
title: "The 61st Putnam Competition (2000) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2000/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2000</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 61st Edition (2 Dec 2000) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 61st Putnam Competition (Saturday, December 2, 2000) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Given $$A > 0$$, what are the possible values of $$\sum_{j=0}^\infty x_j^2$$ for positive reals $$x_j$$ with $$\sum_{j=0}^\infty x_j = A$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Prove there exist infinitely many integers $$n$$ such that $$n, n + 1, n + 2$$ are each a sum of two integer squares.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Octagon $$P_1 \cdots P_8$$ is inscribed in a circle. Given that $$P_1 P_3 P_5 P_7$$ is a square of area $$5$$ and $$P_2 P_4 P_6 P_8$$ is a rectangle of area $$4$$, find the maximum possible area of the octagon.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Show that $$\lim_{B \to \infty} \int_0^B \sin(x)\sin(x^2)\,dx$$ converges.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Three distinct lattice points lie on a circle of radius $$r > 0$$. Show that two of them are at distance at least $$r^{1/3}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$f \in \mathbb{Z}[x]$$, $$a_0 = 0$$, and $$a_{n+1} = f(a_n)$$. Prove that if $$a_m = 0$$ for some $$m \geq 1$$, then $$a_1 = 0$$ or $$a_2 = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Given $$N$$ integer triples $$(a_j, b_j, c_j)$$ with at least one odd entry in each, show there exist integers $$r, s, t$$ such that $$r a_j + s b_j + t c_j$$ is odd for at least $$4N / 7$$ values of $$j$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Prove that $$\frac{\gcd(m, n)}{n}\binom{n}{m}$$ is an integer for all $$n \geq m \geq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$f(t) = \sum_{j=1}^N a_j \sin(2\pi jt)$$ ($$a_N \neq 0$$) and let $$N_k$$ count zeros (with multiplicity) of $$f^{(k)}$$ in $$[0, 1)$$. Prove $$N_0 \leq N_1 \leq \cdots$$ and $$\lim_{k \to \infty} N_k = 2N$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$f$$ be continuous with $$f(2x^2 - 1) = 2x f(x)$$ for all $$x$$. Show that $$f(x) = 0$$ for $$-1 \leq x \leq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$S_0$$ be a finite set of positive integers, and define $$a \in S_{n+1}$$ iff exactly one of $$a - 1, a$$ lies in $$S_n$$. Show there exist infinitely many $$N$$ with $$S_N = S_0 \cup \{N + a : a \in S_0\}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$B$$ be a set of more than $$2^{n+1} / n$$ vertices of $$\{\pm 1\}^n$$ ($$n \geq 3$$). Show that $$B$$ contains three vertices forming an equilateral triangle.
</div>

## Solutions & Sketches

### Problem A1

**Answer:** $$(0, A^2)$$.

Clearly $$0 < \sum x_j^2 < (\sum x_j)^2 = A^2$$, and geometric progressions $$x_j = A(1 - r)r^j$$ ($$0 < r < 1$$) realize every value $$A^2 \frac{1 - r}{1 + r} \in (0, A^2)$$.

### Problem A2

For any even $$a$$ with $$a^2 + 1 = rs$$ composite ($$r \geq s > 1$$ odd), setting $$x = (r + s)/2$$, $$b = (r - s)/2$$ gives $$n = x^2 - 1 = a^2 + b^2$$, $$n + 1 = x^2 + 0^2$$, and $$n + 2 = x^2 + 1^2$$.

### Problem A3

**Answer:** $$3\sqrt{5}$$.

The circle has radius $$\sqrt{5/2}$$ and the rectangle has sides $$\sqrt{2}, 2\sqrt{2}$$; maximizing the four side-triangles over the circle gives area $$3\sqrt{5}$$.

### Problem A4

Integrating by parts on $$[\epsilon, B]$$ with $$u = \frac{\sin x}{2x}$$ and $$dv = 2x \sin(x^2)\,dx$$ (and once more on the $$\frac{\cos x \cos(x^2)}{2x}$$ term) reduces the tail to absolutely convergent integrals bounded by $$O(x^{-2})$$.

### Problem A5

A nondegenerate lattice triangle has area $$S \geq 1/2$$, so $$abc = 4rS \geq 2r > r$$, forcing $$\max(a, b, c) \geq r^{1/3}$$.

### Problem A6

Let $$b_n = a_{n+1} - a_n$$. Then $$b_n \mid b_{n+1}$$ and periodicity forces $$\lvert b_n \rvert = \lvert b_0 \rvert$$ for all $$n$$. Since $$\sum_{k=0}^{m-1} b_k = 0$$, if $$a_1 \neq 0$$ then some $$b_k = -b_{k-1}$$, forcing $$a_{k+1} = a_{k-1}$$ and hence period $$2$$ ($$a_2 = 0$$).

### Problem B1

Among the $$7$$ nonzero triples $$(r, s, t) \in \{0, 1\}^3$$, each $$j$$ gives an odd sum for exactly $$4$$ triples; by averaging, some triple works for at least $$4N/7$$ indices.

### Problem B2

By Bézout's identity $$\gcd(m, n) = um + vn$$, $$\frac{\gcd(m, n)}{n}\binom{n}{m} = u\binom{n - 1}{m - 1} + v\binom{n}{m} \in \mathbb{Z}$$.

### Problem B3

Rolle's theorem on the circle gives $$N_0 \leq N_1 \leq \cdots \leq 2N$$; for large $$k$$, the $$j = N$$ harmonic dominates and has $$2N$$ sign changes on $$[0, 1)$$, forcing $$N_k = 2N$$.

### Problem B4

Setting $$g(t) = f(\cos t)/\sin t$$ gives $$g(2t) = g(t)$$, $$g(t + \pi) = g(t)$$, and $$g(-t) = -g(t)$$. Continuity and density of dyadic multiples of $$\pi$$ force $$g \equiv 0$$, hence $$f \equiv 0$$ on $$[-1, 1]$$.

### Problem B5

Encoding $$S_n$$ as $$P_n(x) = \sum_{a \in S_n} x^a \in \mathbb{F}_2[x]$$ gives $$P_N(x) = (1 + x)^N P_0(x)$$. For every $$N = 2^k > \max S_0$$, $$(1 + x)^{2^k} = 1 + x^{2^k}$$ in $$\mathbb{F}_2[x]$$ yields $$S_N = S_0 \cup (N + S_0)$$.

### Problem B6

Each $$P \in B$$ has $$n$$ Hamming-distance-$$1$$ neighbors in $$\{\pm 1\}^n$$. Since $$n \lvert B \rvert > 2 \cdot 2^n$$, some vertex $$Q \in \{\pm 1\}^n$$ is adjacent to at least three points $$P_1, P_2, P_3 \in B$$, which pairwise lie at distance $$2\sqrt{2}$$ and form an equilateral triangle.

</article>

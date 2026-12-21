---
layout: page
title: "The 70th Putnam Competition (2009) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2009/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2009</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 70th Edition (5 Dec 2009) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 70th Putnam Competition (Saturday, December 5, 2009) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Let $$f$$ be a real-valued function on the plane such that $$f(A) + f(B) + f(C) + f(D) = 0$$ for every square $$ABCD$$. Does it follow that $$f(P) = 0$$ for all points $$P$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Functions $$f, g, h$$ are differentiable near $$0$$ and satisfy
$$f' = 2f^2gh + \frac{1}{gh}, \quad g' = fg^2h + \frac{4}{fh}, \quad h' = 3fgh^2 + \frac{1}{fg}, \qquad f(0) = g(0) = h(0) = 1.$$
Find an explicit formula for $$f(x)$$ valid in some open interval around $$0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$d_n$$ be the determinant of the $$n \times n$$ matrix with entries $$\cos 1, \cos 2, \dots, \cos(n^2)$$ (in radians) from left to right, top to bottom. Evaluate $$\lim_{n \to \infty} d_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$S \subset \mathbb{Q}$$ satisfy: (a) $$0 \in S$$; (b) $$x \in S \implies x \pm 1 \in S$$; (c) $$x \in S \setminus \{0, 1\} \implies \frac{1}{x(x - 1)} \in S$$. Must $$S = \mathbb{Q}$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Is there a finite abelian group $$G$$ such that the product of the orders of all its elements is $$2^{2009}$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$f: [0, 1]^2 \to \mathbb{R}$$ be continuous on $$[0, 1]^2$$ with continuous partial derivatives on $$(0, 1)^2$$. Let $$a = \int_0^1 f(0, y)\,dy$$, $$b = \int_0^1 f(1, y)\,dy$$, $$c = \int_0^1 f(x, 0)\,dx$$, $$d = \int_0^1 f(x, 1)\,dx$$. Prove or disprove: there exists $$(x_0, y_0) \in (0, 1)^2$$ with $$f_x(x_0, y_0) = b - a$$ and $$f_y(x_0, y_0) = d - c$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Show that every positive rational number can be written as a quotient of products of factorials of (not necessarily distinct) primes.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Jumping right on $$\mathbb{R}$$ from $$a$$ to $$b$$ ($$b > a$$) costs $$b^3 - a b^2$$. For which real numbers $$c$$ can one travel from $$0$$ to $$1$$ in finitely many jumps with total cost $$c$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Call $$S \subseteq \{1, \dots, n\}$$ *mediocre* if whenever $$a, b \in S$$ have an integer average, $$(a + b)/2 \in S$$. Let $$A(n)$$ be the number of mediocre subsets of $$\{1, \dots, n\}$$. Find all positive integers $$n$$ such that $$A(n + 2) - 2A(n + 1) + A(n) = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** A real polynomial $$P(x, y)$$ is *balanced* if its average on every circle centered at the origin is $$0$$. Find the dimension of the space $$V$$ of balanced polynomials of degree at most $$2009$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$f: (1, \infty) \to \mathbb{R}$$ be differentiable with
$$f'(x) = \frac{x^2 - f(x)^2}{x^2 (f(x)^2 + 1)} \qquad \text{for all } x > 1.$$
Prove that $$\lim_{x \to \infty} f(x) = \infty$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Prove that for every positive integer $$n$$, there is a sequence of integers $$a_0, \dots, a_{2009}$$ with $$a_0 = 0$$ and $$a_{2009} = n$$ such that each term after $$a_0$$ is either an earlier term plus $$2^k$$ ($$k \geq 0$$) or $$b \bmod c$$ for earlier positive terms $$b, c$$.
</div>

## Solutions & Sketches

### Problem A1

**Answer:** Yes.

Take a square $$ABCD$$ centered at $$P$$ with edge midpoints $$E, F, G, H$$. Summing the four corner subsquares yields $$4f(P) + 2\sum_{E,F,G,H} f + \sum_{A,B,C,D} f = 0$$. Since $$ABCD$$ and $$EFGH$$ are squares, both sums vanish, so $$f(P) = 0$$.

### Problem A2

**Answer:** $$f(x) = 2^{-1/12}\left(\frac{\sin(6x + \pi/4)}{\cos^2(6x + \pi/4)}\right)^{1/6} = (\sec 12x)^{1/12}(\sec 12x + \tan 12x)^{1/4}$$.

Setting $$k = fgh$$ gives $$k' = 6k^2 + 6$$, $$k(0) = 1$$, so $$k(x) = \tan(6x + \pi/4)$$. Integrating $$\frac{f'}{f} = 2k + \frac{1}{k}$$ with $$f(0) = 1$$ yields the closed form.

### Problem A3

**Answer:** $$0$$.

Since $$\cos((i - 1)n + j) = \cos((i - 1)n)\cos j - \sin((i - 1)n)\sin j$$, every row lies in a $$2$$-dimensional subspace. Hence $$d_n = 0$$ for all $$n \geq 3$$, so $$\lim_{n \to \infty} d_n = 0$$.

### Problem A4

**Answer:** No.

The set $$S = \mathbb{Q} \setminus \{n + 2/5 : n \in \mathbb{Z}\}$$ satisfies (a)–(c): checking modulo $$5$$ on reduced fractions $$x = p/q$$ shows $$\frac{1}{x(x - 1)} \equiv \frac{2}{5} \pmod{\mathbb{Z}}$$ has no solution in $$S$$.

### Problem A5

**Answer:** No.

$$G$$ must be a finite abelian $$2$$-group. Let $$\lvert G[2^m] \rvert = 2^{a_m}$$ ($$a_1 \geq 1$$). The exponent of $$2$$ in the product of orders is $$E = (2^{a_1} - 1) + \sum_{m \geq 2} m(2^{a_m} - 2^{a_{m-1}})$$. Every $$m \geq 2$$ term is divisible by $$2^{a_1 + 1}$$, so $$v_2(E + 1) = a_1$$. For $$E = 2009$$, $$v_2(2010) = 1$$ forces $$G \cong \mathbb{Z}/2^k\mathbb{Z}$$, giving $$E = (k - 1)2^k + 1$$, which skips $$2009$$ ($$E(8) = 1793 < 2009 < 4097 = E(9)$$).

### Problem A6

**Answer:** False (disproved).

Take $$f(x, y) = 3(1 + y)(2x - 1)^2 - y$$. Symmetry $$f(x, y) = f(1 - x, y)$$ gives $$b - a = 0$$, and direct integration gives $$c = d = 1$$ ($$d - c = 0$$). Yet $$f_x = 12(1 + y)(2x - 1) = 0$$ on $$(0, 1)^2$$ forces $$x = 1/2$$, where $$f_y(1/2, y) = -1 \neq 0$$.

### Problem B1

Induct on the largest prime $$p$$ dividing the numerator or denominator of $$r = a/b$$ in lowest terms (base $$1 = 2!/2!$$). Multiplying $$r$$ by $$(p!)^{-v_p(r)}$$ eliminates $$p$$ and leaves only smaller primes.

### Problem B2

**Answer:** $$\frac{1}{3} < c \leq 1$$.

The total cost $$\sum_{i=1}^m x_i^2(x_i - x_{i-1})$$ is an upper Riemann sum for $$\int_0^1 t^2\,dt = \frac{1}{3}$$, so $$\frac{1}{3} < c \leq 1$$, and continuity over partitions realizes every value in $$(\frac{1}{3}, 1]$$.

### Problem B3

**Answer:** $$n = 2^k - 1$$ for $$k \geq 1$$.

$$A(n + 2) - 2A(n + 1) + A(n)$$ counts mediocre subsets of $$\{1, \dots, n + 2\}$$ containing both $$1$$ and $$n + 2$$. If $$n + 1$$ has an odd divisor $$d > 1$$, both the full set and $$\{1, 1+d, \dots, n+2\}$$ work; if $$n + 1 = 2^k$$, induction forces the full set uniquely.

### Problem B4

**Answer:** $$2020050$$.

Polynomials of degree $$\leq 2009$$ form a space of dimension $$\binom{2011}{2} = 2021055$$. Decomposing into homogeneous parts $$P_m$$, odd degrees automatically average to $$0$$ on centered circles, while each of the $$1005$$ even degrees $$0, 2, \dots, 2008$$ imposes one nontrivial linear constraint, leaving $$2021055 - 1005 = 2020050$$.

### Problem B5

If $$f(x_0) < x_0$$ for some $$x_0 > 1$$, then $$f'(x) < 1$$ whenever $$f(x) \leq x$$ keeps $$f(x) < x$$ for all $$x > x_0$$, and $$f'(x) > 0$$ whenever $$\lvert f(x) \rvert < x$$. If $$f$$ remained bounded above by $$M$$, then $$f'(x) \geq \frac{3/4}{M^2 + 1}$$ for large $$x$$, contradicting boundedness. Thus $$\lim_{x \to \infty} f(x) = \infty$$.

### Problem B6

By doubling, reduce to odd $$n$$. Choosing a large power $$x = 2^h > n$$ and using a small constant number of addition and modulo steps (with moduli of the form $$2^m - 1$$ or $$2^m + k$$) produces $$n$$ in far fewer than $$2009$$ steps, which can be padded to length $$2009$$ via $$n \bmod (n + 2^m)$$.

</article>

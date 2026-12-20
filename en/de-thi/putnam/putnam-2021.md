---
layout: page
title: "The 82nd Putnam Competition (2021) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2021/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2021</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 82nd Edition (4 Dec 2021) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 82nd Putnam Competition (Saturday, December 4, 2021) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** A grasshopper starts at $$(0, 0)$$ and makes hops of length $$5$$ between integer lattice points ($$12$$ possible step vectors). What is the minimum number of hops needed to reach $$(2021, 2021)$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** For every $$x > 0$$, let $$g(x) = \lim_{r \to 0} \bigl((x+1)^{r+1} - x^{r+1}\bigr)^{1/r}$$. Find $$\lim_{x \to \infty} \frac{g(x)}{x}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Determine all positive integers $$N$$ for which the sphere $$x^2 + y^2 + z^2 = N$$ has an inscribed regular tetrahedron with integer vertex coordinates.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let
$$I(R) = \iint_{x^2+y^2 \leq R^2} \left( \frac{1+2x^2}{1+x^4+6x^2y^2+y^4} - \frac{1+y^2}{2+x^4+y^4} \right)\,dx\,dy.$$
Find $$\lim_{R \to \infty} I(R)$$ or show it does not exist.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$A = \{n \in \{1, \dots, 2021\}\colon \gcd(n, 2021) = 1\}$$, and let $$S(j) = \sum_{n \in A} n^j$$ for $$j \geq 0$$. Determine all $$j$$ such that $$2021 \mid S(j)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$P(x)$$ be a polynomial with all coefficients in $$\{0, 1\}$$. If $$P(x)$$ factors into two nonconstant polynomials in $$\mathbb{Z}[x]$$, must $$P(2)$$ be composite?
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** If a unit square is dropped uniformly at random (position and angle) onto an infinite checkerboard tiling of unit squares, what is the probability it covers no grid corner?
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Determine the maximum value of
$$S = \sum_{n=1}^\infty \frac{n}{2^n} (a_1 a_2 \cdots a_n)^{1/n}$$
over all nonnegative real sequences with $$\sum_{k=1}^\infty a_k = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$h\colon \mathbb{R}^2 \to \mathbb{R}$$ be $$C^2$$ and set $$\rho(x, y) = y h_x - x h_y$$. Prove or disprove: for any $$d > r > 0$$, there is a circle $$\mathcal{S}$$ of radius $$r$$ centered at distance $$d$$ from the origin such that $$\iint_{\mathrm{int}(\mathcal{S})} \rho = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$F_0 = 0, F_1 = 1, F_n = F_{n-1} + F_{n-2}$$. For $$m > 2$$, let $$R_m$$ be the remainder when $$\prod_{k=1}^{F_m - 1} k^k$$ is divided by $$F_m$$. Prove that $$R_m$$ is a Fibonacci number.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Call an $$n \times n$$ integer matrix *very odd* if every nonempty principal submatrix has odd determinant. Prove that if $$A$$ is very odd, then $$A^k$$ is very odd for every $$k \geq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Starting with $$3^{2021}$$ i.i.d. $$\operatorname{Uniform}[0, 1]$$ numbers, repeatedly replace each consecutive triple by its median until one number $$X$$ remains. Show that $$\mu = \mathbb{E}[\lvert X - \frac{1}{2} \rvert] \geq \frac{1}{4}\bigl(\frac{2}{3}\bigr)^{2021}$$.
</div>

## Solutions and Proof Sketches

### Problem A1

**Answer:** $$578$$.

Each hop increases $$x + y$$ by at most $$7$$, and $$2021 + 2021 = 4042 = 577 \cdot 7 + 3$$ forces at least $$578$$ hops. Equality is achieved by $$288(3, 4) + 288(4, 3) + (0, 5) + (5, 0)$$.

### Problem A2

**Answer:** $$e$$.

By L'Hôpital's rule, $$\ln g(x) = (x+1)\ln(x+1) - x\ln x$$, so $$\frac{g(x)}{x} = \frac{x+1}{x}(1 + 1/x)^x \to e$$.

### Problem A3

**Answer:** $$N = 3m^2$$ for positive integers $$m$$.

When $$N = 3m^2$$, take $$(m, m, m), (m, -m, -m), (-m, m, -m), (-m, -m, m)$$. Conversely, edge-length and centroid constraints force $$N = 3m^2$$.

### Problem A4

**Answer:** $$\frac{\sqrt{2}}{2}\pi \ln 2$$.

Symmetrize in $$x$$ and $$y$$, convert to polar coordinates, and evaluate the angular and radial integrals as $$R \to \infty$$.

### Problem A5

**Answer:** All nonnegative integers $$j$$ divisible by neither $$42$$ nor $$46$$.

Since $$2021 = 43 \cdot 47$$ and $$\sum_{n=1}^{p-1} n^j \equiv 0 \pmod p \iff (p-1) \nmid j$$ for prime $$p$$, we need $$42 \nmid j$$ and $$46 \nmid j$$.

### Problem A6

**Answer:** Yes, $$P(2)$$ is composite.

Write $$P(x) = Q(x)R(x)$$ with nonconstant $$Q, R \in \mathbb{Z}[x]$$; bounding the complex roots of $$0$$–$$1$$ polynomials forces $$\lvert Q(2) \rvert, \lvert R(2) \rvert \geq 2$$, so $$P(2)$$ is composite.

### Problem B1

**Answer:** $$2 - \frac{6}{\pi}$$.

Average over rotation angle $$\theta \in [0, \pi/2]$$ the area of centers in $$[0, 1]^2$$ avoiding all four lattice corners of the unit square.

### Problem B2

**Answer:** $$\frac{2}{3}$$.

Weighted AM–GM gives $$2^{n+1}(a_1 \cdots a_n)^{1/n} \leq \frac{1}{n}\sum_{k=1}^n 4^k a_k$$. Summing over $$n$$ and swapping the order yields $$S \leq \frac{2}{3}$$, attained at $$a_k = 3 \cdot 4^{-k}$$.

### Problem B3

In polar coordinates, $$\rho = -h_\theta$$. Rotating the center of $$\mathcal{S}$$ around the origin gives a continuous function of the angle with average value $$0$$, so it must vanish somewhere by the Intermediate Value Theorem.

### Problem B4

For composite $$F_m = ab$$, the product is divisible by $$a^a b^b$$ so $$R_m = 0 = F_0$$. For prime $$F_m$$, pairing $$k$$ with $$F_m - k$$ and applying Wilson's theorem shows $$R_m$$ is always a Fibonacci number.

### Problem B5

Work over $$\mathbb{F}_2$$; structural analysis of principal submatrices over $$\mathbb{F}_2$$ shows the very odd property is preserved under taking positive matrix powers.

### Problem B6

The CDF after $$k$$ trims satisfies $$F_{k+1}(x) = 3F_k(x)^2 - 2F_k(x)^3$$. An inductive lower bound on $$\int_0^1 \lvert F_k(x) - \frac{1}{2} \rvert\,dx$$ gives $$\mu \geq \frac{1}{4}(2/3)^{2021}$$.

</article>

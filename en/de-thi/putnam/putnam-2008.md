---
layout: page
title: "The 69th Putnam Competition (2008) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2008/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2008</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 69th Edition (6 Dec 2008) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 69th Putnam Competition (Saturday, December 6, 2008) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Let $$f: \mathbb{R}^2 \to \mathbb{R}$$ satisfy $$f(x, y) + f(y, z) + f(z, x) = 0$$ for all $$x, y, z \in \mathbb{R}$$. Prove there exists $$g: \mathbb{R} \to \mathbb{R}$$ with $$f(x, y) = g(x) - g(y)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Alan and Barbara alternate filling entries of an initially empty $$2008 \times 2008$$ matrix with real numbers (Alan first). Alan wins if the resulting determinant is nonzero; Barbara wins if it is zero. Who has a winning strategy?
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Start with a finite sequence of positive integers $$a_1, \dots, a_n$$. Whenever $$j < k$$ and $$a_j \nmid a_k$$, replace $$(a_j, a_k)$$ by $$(\gcd(a_j, a_k), \operatorname{lcm}(a_j, a_k))$$. Prove this process terminates and the final sequence is unique.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Define $$f(x) = x$$ for $$x \leq e$$ and $$f(x) = x f(\ln x)$$ for $$x > e$$. Does $$\sum_{n=1}^\infty \frac{1}{f(n)}$$ converge?
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$n \geq 3$$ and let $$f, g \in \mathbb{R}[x]$$ be polynomials such that $$(f(1), g(1)), \dots, (f(n), g(n))$$ are the vertices of a regular $$n$$-gon in counterclockwise order. Prove that $$\max(\deg f, \deg g) \geq n - 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Prove there exists a constant $$c > 0$$ such that every nontrivial finite group $$G$$ has a sequence of length at most $$c \ln \lvert G \rvert$$ whose subsequence products cover every element of $$G$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** What is the maximum number of rational points that can lie on a circle in $$\mathbb{R}^2$$ whose center is not a rational point?
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Let $$F_0(x) = \ln x$$ and $$F_{n+1}(x) = \int_0^x F_n(t)\,dt$$ for $$n \geq 0, x > 0$$. Evaluate $$\lim_{n \to \infty} \frac{n!\, F_n(1)}{\ln n}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** What is the largest possible radius of a circle contained in a 4-dimensional unit hypercube?
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$p$$ be prime and $$h \in \mathbb{Z}[x]$$ such that $$h(0), \dots, h(p^2 - 1)$$ are distinct modulo $$p^2$$. Show that $$h(0), \dots, h(p^3 - 1)$$ are distinct modulo $$p^3$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Find all $$C^1$$ functions $$f: \mathbb{R} \to \mathbb{R}$$ such that for every rational $$q$$, $$f(q)$$ is rational with the same reduced denominator as $$q$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** A permutation $$\sigma$$ of $$\{1, \dots, n\}$$ is *$$k$$-limited* if $$\lvert \sigma(i) - i \rvert \leq k$$ for all $$i$$. Prove that the number of $$k$$-limited permutations is odd if and only if $$n \equiv 0$$ or $$1 \pmod{2k + 1}$$.
</div>

## Solutions & Sketches

### Problem A1

Setting $$x = y = z = 0$$ gives $$f(0, 0) = 0$$; setting $$y = z = 0$$ gives $$f(x, 0) + f(0, x) = 0$$; setting $$z = 0$$ yields $$f(x, y) = f(x, 0) - f(y, 0)$$, so $$g(x) = f(x, 0)$$ works.

### Problem A2

**Answer:** Barbara wins.

Pair each cell in row $$1$$ with the cell directly below it in row $$2$$, and pair the remaining cells arbitrarily. Whenever Alan fills a cell in row $$1$$ or $$2$$, Barbara copies the exact same number into its partner cell, forcing rows $$1$$ and $$2$$ to be identical and $$\det = 0$$.

### Problem A3

For each prime $$p$$, the exponents $$v_p(a_i)$$ undergo bubble-sort swaps $$(e_j, e_k) \mapsto (\min, \max)$$ whenever $$e_j > e_k$$. The total number of inversions across all primes strictly decreases, terminating uniquely when each prime's exponent sequence is sorted in nondecreasing order.

### Problem A4

**Answer:** Diverges.

On each block $$(e_{k-1}, e_k]$$ (where $$e_0 = 1, e_{k+1} = e^{e_k}$$), $$\frac{1}{f(x)} = \frac{d}{dx}\ln^{(k)} x$$, so $$\int_{e_{k-1}}^{e_k} \frac{dx}{f(x)} = 1$$. By the integral test, the series diverges.

### Problem A5

Set $$P(z) = f(z) + i g(z)$$. After an affine change of coordinates, $$P(k) = \zeta^k$$ ($$\zeta = e^{2\pi i / n}$$). The $$(n - 1)$$-th forward difference is $$\Delta^{n-1} P(1) = \zeta(\zeta - 1)^{n-1} \neq 0$$, forcing $$\deg P \geq n - 1$$.

### Problem A6

Whenever the set $$S$$ of achieved subsequence products has $$\lvert S \rvert \leq \lvert G \rvert / 2$$, averaging over $$g \in G$$ yields some $$g$$ with $$\lvert S \cup Sg \rvert \geq \frac{3}{2}\lvert S \rvert$$. After $$O(\ln \lvert G \rvert)$$ steps, $$\lvert S \rvert > \lvert G \rvert / 2$$; repeating the sequence once more gives $$S \cdot S = G$$.

### Problem B1

**Answer:** $$2$$.

Two points such as $$(0, 0), (1, 0)$$ lie on a circle with center $$(1/2, \sqrt{2})$$. Any three noncollinear rational points uniquely determine their circumcenter as the intersection of two rational perpendicular bisectors, forcing a rational center.

### Problem B2

**Answer:** $$-1$$.

By induction, $$F_n(x) = \frac{x^n}{n!}(\ln x - H_n)$$, so $$n!\, F_n(1) = -H_n$$ and $$\frac{-H_n}{\ln n} \to -1$$.

### Problem B3

**Answer:** $$\frac{\sqrt{2}}{2}$$.

Scaling to $$[-1, 1]^4$$, a circle of radius $$r$$ in the plane spanned by orthonormal $$u, v \in \mathbb{R}^4$$ must satisfy $$r\sqrt{u_i^2 + v_i^2} \leq 1$$ for $$i = 1, \dots, 4$$. Summing squares gives $$2r^2 \leq 4 \implies r \leq \sqrt{2}$$, achieved by $$u = \frac{1}{2}(1,1,1,1), v = \frac{1}{2}(1,1,-1,-1)$$. Halving gives $$\frac{\sqrt{2}}{2}$$.

### Problem B4

By Taylor's theorem, $$h(x + k p^2) \equiv h(x) + k p^2 h'(x) \pmod{p^3}$$. Distinctness modulo $$p^2$$ implies $$h$$ is bijective modulo $$p$$ and $$p \nmid h'(x)$$ for all $$x$$, so $$k \mapsto h(x + k p^2)$$ hits all $$p$$ lifts modulo $$p^3$$.

### Problem B5

**Answer:** $$f(x) = x + n$$ and $$f(x) = -x + n$$ for $$n \in \mathbb{Z}$$.

For any rational $$q = a/b$$ and large primes $$p \nmid b$$, comparing $$f(q + 1/p) - f(q)$$ with $$f'(q)/p$$ forces $$f'(q) \in \mathbb{Z}$$. Continuity makes $$f(x) = mx + c$$ with $$m, c \in \mathbb{Z}$$, and checking $$q = 1/m$$ forces $$m = \pm 1$$.

### Problem B6

Pairing each permutation with its inverse reduces the parity to counting $$k$$-limited involutions (or computing the permanent/determinant of a banded matrix over $$\mathbb{F}_2$$), which is periodic modulo $$2k + 1$$ and equals $$1 \pmod 2$$ iff $$n \equiv 0, 1 \pmod{2k + 1}$$.

</article>

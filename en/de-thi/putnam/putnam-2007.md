---
layout: page
title: "The 68th Putnam Competition (2007) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2007/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2007</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 68th Edition (1 Dec 2007) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 68th Putnam Competition (Saturday, December 1, 2007) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Find all values of $$\alpha$$ for which the curves $$y = \alpha x^2 + \alpha x + \frac{1}{24}$$ and $$x = \alpha y^2 + \alpha y + \frac{1}{24}$$ are tangent to each other.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Find the least possible area of a convex set in the plane that intersects both branches of $$xy = 1$$ and both branches of $$xy = -1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$k \geq 1$$. The integers $$1, 2, \dots, 3k + 1$$ are written in random order. Find the probability in closed form that no prefix sum is divisible by $$3$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** A *repunit* is a positive integer whose base-10 digits are all $$1$$s. Find all real polynomials $$f$$ that map every repunit to a repunit.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Suppose a finite group has exactly $$n$$ elements of prime order $$p$$. Prove that $$n = 0$$ or $$p \mid (n + 1)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** A triangulation $$\mathcal{T}$$ of an $$n$$-gon $$P$$ is *admissible* if every internal vertex belongs to at least $$6$$ triangles. Prove there is a bound $$M_n$$ depending only on $$n$$ on the number of triangles in any admissible triangulation of $$P$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$f$$ be a nonconstant polynomial with positive integer coefficients. Prove that for a positive integer $$n$$, $$f(n) \mid f(f(n) + 1)$$ if and only if $$n = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Suppose $$f: [0, 1] \to \mathbb{R}$$ is $$C^1$$ with $$\int_0^1 f(x)\,dx = 0$$. Prove that for every $$\alpha \in (0, 1)$$,
$$\left\lvert \int_0^\alpha f(x)\,dx \right\rvert \leq \frac{1}{8} \max_{0 \leq x \leq 1} \lvert f'(x) \rvert.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$x_0 = 1$$ and $$x_{n+1} = 3x_n + \lfloor x_n \sqrt{5} \rfloor$$ for $$n \geq 0$$. Find a closed-form expression for $$x_{2007}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$n \geq 1$$. Find the number of pairs $$(P, Q)$$ of real polynomials such that $$P(X)^2 + Q(X)^2 = X^{2n} + 1$$ and $$\deg P > \deg Q$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$k \geq 1$$. Prove there exist polynomials $$P_0(n), \dots, P_{k-1}(n)$$ such that for every integer $$n$$,
$$\left\lfloor \frac{n}{k} \right\rfloor^k = P_0(n) + P_1(n) \left\lfloor \frac{n}{k} \right\rfloor + \cdots + P_{k-1}(n) \left\lfloor \frac{n}{k} \right\rfloor^{k-1}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$f(n)$$ be the number of ways to make $$n!$$ cents using coins of denominations $$k!$$ ($$1 \leq k \leq n$$). Prove there exists a constant $$C$$ such that
$$n^{n^2/2 - Cn} e^{-n^2/4} \leq f(n) \leq n^{n^2/2 + Cn} e^{-n^2/4}.$$
</div>

## Solutions & Sketches

### Problem A1

**Answer:** $$\alpha \in \left\{\frac{2}{3}, \frac{3}{2}, \frac{13 \pm \sqrt{601}}{12}\right\}$$.

By symmetry across $$y = x$$, a tangency point either lies on $$y = x$$ with slope $$\pm 1$$ (giving $$\alpha = \frac{2}{3}, \frac{3}{2}$$) or occurs off-diagonal with $$x + y = -1 - \frac{1}{\alpha}$$ and $$4\alpha^2 xy + 2\alpha^2(x+y) + \alpha^2 = 1$$ (giving $$\alpha = \frac{13 \pm \sqrt{601}}{12}$$).

### Problem A2

**Answer:** $$4$$.

Achieved by $$[-1, 1]^2$$. Choosing one point on each of the four branches $$(x_1, 1/x_1), (-x_2, 1/x_2), (-x_3, -1/x_3), (x_4, -1/x_4)$$ ($$x_i > 0$$), the convex hull contains a quadrilateral whose area is $$\frac{1}{2}(x_1 + x_3)(x_2^{-1} + x_4^{-1}) + \frac{1}{2}(x_2 + x_4)(x_1^{-1} + x_3^{-1}) \geq 4$$ by AM–GM.

### Problem A3

**Answer:** $$\frac{k!\,(k + 1)!}{(3k + 1)(2k)!}$$.

The first term must not be a multiple of $$3$$ (probability $$\frac{2k + 1}{3k + 1}$$), and after removing multiples of $$3$$, the remaining residues mod $$3$$ must follow the unique pattern $$1, 1, -1, 1, -1, \dots$$ (probability $$1 / \binom{2k + 1}{k}$$). Multiplying independent probabilities gives the result.

### Problem A4

**Answer:** $$f(x) = \frac{10^c (9x + 1)^d - 1}{9}$$ for integers $$d \geq 0$$ and $$c \geq 1 - d$$.

Setting $$g(u) = 9 f((u - 1)/9) + 1$$, $$g$$ sends every $$10^m$$ ($$m \geq 1$$) to a power of $$10$$. Asymptotic growth forces $$g(u) = 10^c u^d$$ with $$d \geq 0$$ and $$c + d \geq 1$$.

### Problem A5

If $$p \nmid \lvert G \rvert$$ then $$n = 0$$. Otherwise, $$\mathbb{Z}/p\mathbb{Z}$$ acts by cyclic shift on $$S = \{(a_0, \dots, a_{p-1}) \in G^p : a_0 \cdots a_{p-1} = e\}$$ ($$\lvert S \rvert = \lvert G \rvert^{p-1} \equiv 0 \pmod{p}$$). Fixed points are $$(a, \dots, a)$$ with $$a^p = e$$, numbering $$n + 1$$, so $$p \mid (n + 1)$$.

### Problem A6

Euler's formula combined with internal vertex degree $$\geq 6$$ bounds the sum of boundary vertex degrees by $$4n - 6$$; induction on $$n$$ then bounds the total number of triangles by a constant $$M_n$$ depending only on $$n$$.

### Problem B1

Since $$f(f(n) + 1) \equiv f(1) \pmod{f(n)}$$, we need $$f(n) \mid f(1)$$. Because $$f$$ is nonconstant with positive coefficients, $$f(n) > f(1) > 0$$ for all $$n \geq 2$$, so $$n = 1$$ is the unique solution.

### Problem B2

Let $$B = \max \lvert f' \rvert$$ and $$g(x) = \int_0^x f(t)\,dt$$. Since $$g(0) = g(1) = 0$$, $$\lvert g \rvert$$ is maximized at a critical point $$y \in (0, 1)$$ with $$f(y) = 0$$. Integrating $$\lvert f(x) \rvert \leq B \lvert x - y \rvert$$ from $$0$$ to $$y$$ and $$y$$ to $$1$$ gives $$\lvert g(y) \rvert \leq \frac{B}{2}\min(y^2, (1 - y)^2) \leq \frac{B}{8}$$.

### Problem B3

**Answer:** $$x_{2007} = 2^{2006} F_{4017} = \frac{2^{2006}}{\sqrt{5}}\left(\alpha^{4017} + \alpha^{-4017}\right)$$ where $$\alpha = \frac{1 + \sqrt{5}}{2}$$.

By induction $$x_n = 2^{n-1} F_{2n+3}$$, using $$3 F_{2n+3} + L_{2n+3} = 2 F_{2n+5}$$ and checking $$\lfloor 2^{n-1} F_{2n+3} \sqrt{5} \rfloor = 2^{n-1} L_{2n+3}$$.

### Problem B4

**Answer:** $$2^{n + 1}$$.

Fixing the leading coefficient of $$P$$ to be $$1$$ (and multiplying by $$2$$ at the end), write $$(P + iQ)(P - iQ) = X^{2n} + 1$$. Choosing one root from each of the $$n$$ conjugate pairs of roots of $$X^{2n} + 1$$ gives $$2^n$$ monic choices for $$P + iQ$$, all with $$\deg Q < n$$, yielding $$2^{n + 1}$$ pairs.

### Problem B5

Since $$\lfloor n/k \rfloor = (n - j)/k$$ for the unique $$j \in \{0, \dots, k - 1\}$$ with $$j \equiv n \pmod{k}$$, we have $$\prod_{j=0}^{k-1}\left(\lfloor n/k \rfloor - \frac{n - j}{k}\right) = 0$$; expanding gives the desired polynomials $$P_0, \dots, P_{k-1}$$.

### Problem B6

Counting lattice points in the $$(n - 1)$$-dimensional simplex defined by the $$k!$$-cent coin counts approximates $$f(n)$$ by the simplex volume $$\frac{1}{(n - 1)!}\prod_{k=2}^n \frac{n!}{k!}$$, which by Stirling's formula yields $$n^{n^2/2 \pm Cn} e^{-n^2/4}$$.

</article>

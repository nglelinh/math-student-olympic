---
layout: page
title: "The 71st Putnam Competition (2010) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2010/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2010</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 71st Edition (4 Dec 2010) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 71st Putnam Competition (Saturday, December 4, 2010) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Given a positive integer $$n$$, what is the largest $$k$$ such that the numbers $$1, 2, \dots, n$$ can be partitioned into $$k$$ boxes with equal sums?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Find all differentiable functions $$f: \mathbb{R} \to \mathbb{R}$$ such that
$$f'(x) = \frac{f(x + n) - f(x)}{n}$$
for all real numbers $$x$$ and all positive integers $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Suppose $$h: \mathbb{R}^2 \to \mathbb{R}$$ has continuous partial derivatives and satisfies
$$h(x, y) = a \frac{\partial h}{\partial x}(x, y) + b \frac{\partial h}{\partial y}(x, y)$$
for some constants $$a, b$$. Prove that if $$\lvert h(x, y) \rvert \leq M$$ for all $$(x, y) \in \mathbb{R}^2$$, then $$h$$ is identically zero.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Prove that for each positive integer $$n$$, the number $$10^{10^{10^n}} + 10^{10^n} + 10^n - 1$$ is not prime.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$G \subset \mathbb{R}^3$$ be a group with operation $$*$$ such that for all $$\mathbf{a}, \mathbf{b} \in G$$, either $$\mathbf{a} \times \mathbf{b} = \mathbf{a} * \mathbf{b}$$ or $$\mathbf{a} \times \mathbf{b} = \mathbf{0}$$ (or both), where $$\times$$ is the usual cross product in $$\mathbb{R}^3$$. Prove that $$\mathbf{a} \times \mathbf{b} = \mathbf{0}$$ for all $$\mathbf{a}, \mathbf{b} \in G$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$f: [0, \infty) \to \mathbb{R}$$ be a strictly decreasing continuous function with $$\lim_{x \to \infty} f(x) = 0$$. Prove that
$$\int_0^\infty \frac{f(x) - f(x + 1)}{f(x)} \, dx$$
diverges.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Is there an infinite sequence of real numbers $$a_1, a_2, a_3, \dots$$ such that
$$a_1^m + a_2^m + a_3^m + \cdots = m$$
for every positive integer $$m$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Given that $$A, B, C$$ are noncollinear lattice points in the plane such that $$AB, AC, BC$$ are integers, what is the smallest possible value of $$AB$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** There are $$2010$$ boxes $$B_1, \dots, B_{2010}$$ containing $$2010n$$ balls in total. Each move selects an index $$i$$ and moves *exactly* $$i$$ balls from $$B_i$$ into any other box. For which positive integers $$n$$ can one always reach $$n$$ balls in each box regardless of the initial distribution?
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Find all pairs of real polynomials $$p(x)$$ and $$q(x)$$ for which
$$p(x) q(x + 1) - p(x + 1) q(x) = 1.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Is there a strictly increasing function $$f: \mathbb{R} \to \mathbb{R}$$ such that $$f'(x) = f(f(x))$$ for all $$x$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$A$$ be an $$n \times n$$ real matrix ($$n \geq 1$$), and let $$A^{[k]}$$ denote the entrywise $$k$$-th power of $$A$$. Show that if $$A^k = A^{[k]}$$ for $$k = 1, 2, \dots, n + 1$$, then $$A^k = A^{[k]}$$ for all $$k \geq 1$$.
</div>

## Solutions & Sketches

### Problem A1

**Answer:** $$k = \left\lfloor \frac{n + 1}{2} \right\rfloor = \left\lceil \frac{n}{2} \right\rceil$$.

The box containing $$n$$ has sum at least $$n$$, so $$kn \leq \frac{n(n+1)}{2} \implies k \leq \lfloor (n+1)/2 \rfloor$$. Pairing $$\{1, n\}, \{2, n-1\}, \dots$$ (for even $$n$$) or $$\{n\}, \{1, n-1\}, \dots$$ (for odd $$n$$) achieves this maximum.

### Problem A2

**Answer:** $$f(x) = cx + d$$ for arbitrary constants $$c, d \in \mathbb{R}$$.

From $$2f'(x) = f(x+2) - f(x) = f'(x+1) + f'(x)$$ we get $$f'(x+1) = f'(x)$$, and inductively $$f'(x+n) = f'(x)$$. Differentiating $$f(x+n) = f(x) + n f'(x)$$ shows $$f'$$ is differentiable and $$f'(x+n) = f'(x) + n f''(x)$$, hence $$f''(x) = 0$$ everywhere.

### Problem A3

Along the characteristic line $$g(t) = h(x_0 + at, y_0 + bt)$$, the PDE gives $$g'(t) = g(t)$$, so $$g(t) = g(0) e^t$$. Boundedness as $$t \to +\infty$$ forces $$g(0) = h(x_0, y_0) = 0$$.

### Problem A4

Write $$n = 2^m k$$ with $$k$$ odd, and set $$M = 10^{2^m} + 1$$. Then $$10^n \equiv -1 \pmod{M}$$, while $$2^{m+1} \mid 10^n$$ implies $$10^{10^n} \equiv 1$$ and $$10^{10^{10^n}} \equiv 1 \pmod{M}$$. Thus the given number is divisible by $$M$$ and strictly larger than $$M$$, hence composite.

### Problem A5

If $$\mathbf{a} \times \mathbf{b} = \mathbf{c} \neq \mathbf{0}$$, then the identity $$\mathbf{e} \in G$$ must satisfy $$\mathbf{e} \times \mathbf{x} = \mathbf{0}$$ for all $$\mathbf{x} \in G$$ (forcing $$\mathbf{e} = \mathbf{0}$$). Associativity of $$*$$ on $$\mathbf{a}, \mathbf{b}, \mathbf{a}$$ then gives $$\mathbf{a} \times (\mathbf{b} \times \mathbf{a}) = (\mathbf{a} \times \mathbf{b}) \times \mathbf{a} = -\mathbf{a} \times (\mathbf{b} \times \mathbf{a})$$, contradicting $$\mathbf{a} \times (\mathbf{b} \times \mathbf{a}) \neq \mathbf{0}$$.

### Problem A6

Using $$1 - t \geq -\ln t$$ for $$t = f(x+1)/f(x) \in (0, 1)$$,
$$\int_0^N \frac{f(x) - f(x+1)}{f(x)} \, dx \geq \int_0^1 \ln f(x)\,dx - \int_N^{N+1} \ln f(x)\,dx \xrightarrow{N \to \infty} +\infty,$$
since $$f(x) \to 0^+$$.

### Problem B1

**Answer:** No.

By Cauchy–Schwarz, $$9 = \left(\sum a_i^3\right)^2 \leq \left(\sum a_i^2\right)\left(\sum a_i^4\right) = 2 \cdot 4 = 8$$, a contradiction.

### Problem B2

**Answer:** $$3$$.

Attained by $$(0, 0), (3, 0), (0, 4)$$ with sides $$3, 4, 5$$. By the triangle inequality $$\lvert AC - BC \rvert < AB$$, $$AB = 1$$ forces $$AC = BC$$ and a half-integer coordinate, while $$AB = 2$$ (say $$A(0,0), B(2,0)$$) makes $$AC^2 - BC^2 = 4(1 - x_C)$$ even, ruling out $$\lvert AC - BC \rvert = 1$$, and $$AC = BC$$ forces $$1 + y_C^2$$ to be a square with $$y_C \neq 0$$, impossible.

### Problem B3

**Answer:** $$n \geq 1005$$.

For $$n \leq 1004$$, $$2010n < \sum_{i=1}^{2010} (i - 1)$$ allows an unbalanced stuck configuration with $$< i$$ balls in every $$B_i$$. For $$n \geq 1005$$, by the pigeonhole principle a move is always possible, allowing one to collect enough balls into $$B_1$$ and then distribute exactly $$n$$ balls to every box.

### Problem B4

**Answer:** $$p(x) = ax + b$$, $$q(x) = cx + d$$ with $$bc - ad = 1$$.

Equating the identity at $$x$$ and $$x + 1$$ gives $$p(x+1)(q(x+2) + q(x)) = q(x+1)(p(x+2) + p(x))$$. Since $$\gcd(p(x+1), q(x+1)) = 1$$, there is a polynomial $$r(x)$$ with $$p(x+2) + p(x) = r(x)p(x+1)$$ and $$q(x+2) + q(x) = r(x)q(x+1)$$. Comparing degrees forces $$r(x) \equiv 2$$, so $$\Delta^2 p = \Delta^2 q = 0$$ and $$\deg p, \deg q \leq 1$$.

### Problem B5

**Answer:** No.

Since $$f$$ is strictly increasing, $$f' = f \circ f$$ is strictly increasing, so $$f$$ is strictly convex. Hence $$f(x)$$ eventually grows faster than linear, then faster than exponential, and eventually satisfies $$f'(x) \geq f(x)^2$$ on some ray $$[x_2, \infty)$$, which blows up in finite time—contradicting global existence on $$\mathbb{R}$$.

### Problem B6

Let $$P(x) = x^n + c_{n-1} x^{n-1} + \cdots + c_0$$ be the characteristic polynomial of $$A$$. By Cayley–Hamilton, $$A P(A) = 0$$; since $$A^k = A^{[k]}$$ for $$1 \leq k \leq n + 1$$, every entry $$A_{ij}$$ satisfies $$A_{ij} P(A_{ij}) = 0$$. Thus both $$A^k$$ and $$A^{[k]}$$ obey the same order-$$(n+1)$$ linear recurrence with identical first $$n + 1$$ terms, so $$A^k = A^{[k]}$$ for all $$k \geq 1$$.

</article>

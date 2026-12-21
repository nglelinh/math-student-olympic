---
layout: page
title: "The 62nd Putnam Competition (2001) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2001/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2001</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 62nd Edition (1 Dec 2001) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 62nd Putnam Competition (Saturday, December 1, 2001) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Let $$*$$ be a binary operation on $$S$$ satisfying $$(a * b) * a = b$$ for all $$a, b \in S$$. Prove that $$a * (b * a) = b$$ for all $$a, b \in S$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Coins $$C_1, \dots, C_n$$ fall heads with probabilities $$1/(2k + 1)$$ respectively. Find the probability of an odd number of heads as a rational function of $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** For which integers $$m$$ is $$P_m(x) = x^4 - (2m + 4)x^2 + (m - 2)^2$$ reducible over $$\mathbb{Z}[x]$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Triangle $$ABC$$ has area $$1$$. Points $$E, F, G$$ on $$BC, CA, AB$$ satisfy that $$AE$$ bisects $$BF$$ at $$R$$, $$BF$$ bisects $$CG$$ at $$S$$, and $$CG$$ bisects $$AE$$ at $$T$$. Find $$\operatorname{Area}(RST)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Prove there are unique positive integers $$a, n$$ with $$a^{n+1} - (a + 1)^n = 2001$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Can an arc of a parabola inside a circle of radius $$1$$ have length greater than $$4$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$n$$ be even, fill an $$n \times n$$ grid row-by-row with $$1, \dots, n^2$$, and color half the squares in each row and column red and half black. Prove the red sum equals the black sum.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Find all real pairs $$(x, y)$$ satisfying $$\frac{1}{x} + \frac{1}{2y} = (x^2 + 3y^2)(3x^2 + y^2)$$ and $$\frac{1}{x} - \frac{1}{2y} = 2(y^4 - x^4)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$\langle n \rangle$$ be the nearest integer to $$\sqrt{n}$$. Evaluate $$\sum_{n=1}^\infty \frac{2^{\langle n \rangle} + 2^{-\langle n \rangle}}{2^n}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$S = \mathbb{Q} \setminus \{-1, 0, 1\}$$ and $$f(x) = x - 1/x$$. Prove or disprove that $$\bigcap_{n=1}^\infty f^{(n)}(S) = \emptyset$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$a, b \in (0, 1/2)$$ and let $$g: \mathbb{R} \to \mathbb{R}$$ be continuous with $$g(g(x)) = a g(x) + b x$$. Prove $$g(x) = cx$$ for some constant $$c$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$(a_n)_{n \geq 1}$$ be an increasing sequence of positive reals with $$a_n / n \to 0$$. Must there exist infinitely many $$n$$ such that $$a_{n-i} + a_{n+i} < 2a_n$$ for $$i = 1, \dots, n - 1$$?
</div>

## Solutions & Sketches

### Problem A1

Replacing $$a$$ by $$b * a$$ in $$(a * b) * a = b$$ gives $$((b * a) * b) * (b * a) = b$$; since $$(b * a) * b = a$$, this becomes $$a * (b * a) = b$$.

### Problem A2

**Answer:** $$\frac{n}{2n + 1}$$.

With $$f(x) = \prod_{k=1}^n \frac{x + 2k}{2k + 1}$$, the desired probability is $$\frac{f(1) - f(-1)}{2} = \frac{1 - 1/(2n + 1)}{2} = \frac{n}{2n + 1}$$.

### Problem A3

**Answer:** $$m = k^2$$ or $$m = 2k^2$$ for some integer $$k$$.

The roots are $$\pm \sqrt{m} \pm \sqrt{2}$$. Factoring into monic integer quadratics succeeds iff $$m = 2k^2$$ or $$m = k^2$$ (giving $$(x^2 - 2(k \pm 1)^2)$$ or $$(x^2 \pm 2kx + k^2 - 2)$$).

### Problem A4

**Answer:** $$\frac{7 - 3\sqrt{5}}{4}$$.

Letting $$EC/BC = r, FA/CA = s, GB/AB = t$$, area relations yield $$r(1 + s) = s(1 + t) = t(1 + r) = 1$$, so $$r = s = t = \frac{\sqrt{5} - 1}{2}$$ and $$\operatorname{Area}(RST) = 1 - \frac{3r}{2} = \frac{7 - 3\sqrt{5}}{4}$$.

### Problem A5

**Answer:** Unique solution $$(a, n) = (13, 2)$$.

Divisibility gives $$a \mid 2002$$; checking mod $$3$$ forces $$a \equiv 1 \pmod{3}$$, mod $$4$$ forces $$n$$ even (so $$a + 1 \mid 2002$$), leaving only $$a = 13$$, and mod $$8$$ rules out even $$n > 2$$.

### Problem A6

**Answer:** Yes.

Taking the parabola $$y = A x^2$$ inside $$x^2 + (y - 1)^2 \leq 1$$ for suitably large $$A > 1/2$$ yields an arc of length strictly exceeding $$4$$.

### Problem B1

Entry $$(r, c)$$ equals $$rn + c + 1$$. Since every row and column has equally many red and black cells, the sums of $$r$$, $$c$$, and $$1$$ over red cells equal those over black cells.

### Problem B2

**Answer:** $$(x, y) = \left(\frac{3^{1/5} + 1}{2},\; \frac{3^{1/5} - 1}{2}\right)$$.

Adding/subtracting gives $$2/x = x^4 + 10x^2 y^2 + 5y^4$$ and $$1/y = 5x^4 + 10x^2 y^2 + y^4$$; multiplying by $$x, y$$ and adding/subtracting yields $$(x + y)^5 = 3$$ and $$(x - y)^5 = 1$$.

### Problem B3

**Answer:** $$3$$.

Splitting by $$\langle n \rangle = k \iff k^2 - k + 1 \leq n \leq k^2 + k$$ telescopes the two geometric sums to $$2 + 1 = 3$$.

### Problem B4

**Answer:** True (the intersection is empty).

For reduced $$p/q \in S$$, the height $$H(p/q) = \lvert p \rvert + \lvert q \rvert$$ satisfies $$H(f(p/q)) = \lvert p^2 - q^2 \rvert + \lvert pq \rvert > H(p/q)$$, so heights strictly increase on every iteration and no element has arbitrarily deep preimages.

### Problem B5

Continuity and injectivity make $$g$$ strictly monotone; solving the linear recurrence $$g^{(n+2)}(x) = a g^{(n+1)}(x) + b g^{(n)}(x)$$ with roots $$r_1 \in (0, 1)$$ and $$r_2 \in (-1, 0)$$ forces $$g(x) = r_1 x$$ or $$r_2 x$$.

### Problem B6

**Answer:** Yes.

Since $$a_n$$ increases and $$a_n / n \to 0$$, the upper convex hull of $$\{(n, a_n)\}$$ has infinitely many extreme vertices $$(n, a_n)$$, each satisfying $$a_{n-i} + a_{n+i} < 2a_n$$ for $$1 \leq i \leq n - 1$$.

</article>

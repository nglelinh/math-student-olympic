---
layout: page
title: "The 63rd Putnam Competition (2002) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2002/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2002</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 63rd Edition (7 Dec 2002) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 63rd Putnam Competition (Saturday, December 7, 2002) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Fix $$k \geq 1$$. The $$n$$-th derivative of $$\frac{1}{x^k - 1}$$ has the form $$\frac{P_n(x)}{(x^k - 1)^{n+1}}$$ for a polynomial $$P_n$$. Find $$P_n(1)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Given any five points on a sphere, show that some four lie on a closed hemisphere.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$T_n$$ be the number of nonempty subsets of $$\{1, \dots, n\}$$ ($$n \geq 2$$) with an integer average. Prove that $$T_n - n$$ is even.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** In Determinant Tic-Tac-Toe, Player 1 and Player 0 alternate placing $$1$$s and $$0$$s into a $$3 \times 3$$ matrix (Player 1 first). Player 0 wins iff the determinant is $$0$$. Who wins with optimal play?
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Define $$a_0 = 1$$, $$a_{2n+1} = a_n$$, $$a_{2n+2} = a_n + a_{n+1}$$. Prove every positive rational appears as $$a_{n-1} / a_n$$ for some $$n \geq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Fix $$b \geq 2$$. Set $$f(1) = 1, f(2) = 2$$, and $$f(n) = n f(d)$$ for $$n \geq 3$$ where $$d$$ is the number of base-$$b$$ digits of $$n$$. For which $$b$$ does $$\sum_{n=1}^\infty \frac{1}{f(n)}$$ converge?
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** A player makes her first free throw, misses her second, and thereafter succeeds with probability equal to her current proportion of makes. What is the probability she hits exactly $$50$$ of her first $$100$$ shots?
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** On a polyhedron with at least five faces and degree-$$3$$ vertices, two players alternate signing faces; the first to sign three faces meeting at a vertex wins. Show the first player has a winning strategy.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Show that for all integers $$n > 1$$, $$\frac{1}{2ne} < \frac{1}{e} - \left(1 - \frac{1}{n}\right)^n < \frac{1}{ne}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** An integer $$n$$ is chosen uniformly from $$[1, 2002]$$. Show there is a high/low guessing strategy that identifies $$n$$ in an odd number of guesses with probability strictly greater than $$2/3$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Prove there is a positive integer that is a 3-digit palindrome in at least $$2002$$ different bases $$b$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** For prime $$p$$, prove that $$\det\begin{pmatrix} x & y & z \\ x^p & y^p & z^p \\ x^{p^2} & y^{p^2} & z^{p^2} \end{pmatrix}$$ is congruent modulo $$p$$ to a product of linear forms $$ax + by + cz$$ with integer coefficients.
</div>

## Solutions & Sketches

### Problem A1

**Answer:** $$(-k)^n n!$$.

Differentiating gives $$P_{n+1}(x) = (x^k - 1)P_n'(x) - (n + 1)k x^{k-1} P_n(x)$$, so $$P_{n+1}(1) = -(n + 1)k P_n(1)$$ and $$P_n(1) = (-k)^n n!$$.

### Problem A2

Draw a great circle through two of the points; by the pigeonhole principle, two of the remaining three points lie in the same closed hemisphere, giving four points in that hemisphere.

### Problem A3

Exclude the $$n$$ singletons; toggling the integer average $$m$$ in or out of any multi-element subset $$S$$ defines a fixed-point-free involution on the remaining $$T_n - n$$ sets.

### Problem A4

**Answer:** Player 0 wins.

By pairing cells according to Player 1's opening move, Player 0 can always force an all-zero row, all-zero column, or $$2 \times 2$$ all-zero submatrix, making the determinant $$0$$.

### Problem A5

Induct on $$r + s$$ to show every coprime pair $$(r, s)$$ occurs as $$(a_n, a_{n+1})$$, using $$(a_{2k+1}, a_{2k+2}) = (a_k, a_k + a_{k+1})$$ and $$(a_{2k+2}, a_{2k+3}) = (a_k + a_{k+1}, a_{k+1})$$.

### Problem A6

**Answer:** Converges iff $$b = 2$$.

Grouping by digit length $$d$$ gives $$\sum_{n \geq 3} \frac{1}{f(n)} = \sum_{d \geq 2} \frac{H_d}{f(d)}$$ where $$H_d \approx \ln b$$. For $$b \geq 3$$, $$H_d > 1$$ forces divergence; for $$b = 2$$, $$H_d < 1$$ for $$d \geq 2$$ yields convergence.

### Problem B1

**Answer:** $$\frac{1}{99}$$.

By induction (Pólya's urn), after $$n$$ shots the number of makes is uniform on $$\{1, \dots, n - 1\}$$, giving probability $$1/99$$ for $$n = 100$$.

### Problem B2

Since the polyhedron has $$\geq 5$$ faces and degree-$$3$$ vertices, some face $$F_1$$ has $$\geq 4$$ sides. Signing $$F_1$$ first and then a suitable adjacent face $$F_2$$ creates a double threat at the two endpoints of $$F_1 \cap F_2$$.

### Problem B3

Taking logarithms reduces the inequalities to $$\sum_{k \geq 1} \frac{1}{k(2n)^k} < \sum_{k \geq 1} \frac{1}{(k + 1)n^k} < \sum_{k \geq 1} \frac{1}{k n^k}$$, which holds termwise for $$n > 1$$.

### Problem B4

Guessing $$1, 3, 4, 6, 7, 9, \dots$$ wins on an odd turn whenever $$n \equiv 1$$ or $$2 \pmod{3}$$, giving $$1335 / 2002 > 2/3$$.

### Problem B5

Set $$N = 2002!$$. For each $$d \in \{1, \dots, 2002\}$$, $$N^2$$ in base $$b = N/d - 1$$ has the 3-digit palindromic expansion $$(d^2, 2d^2, d^2)_b$$.

### Problem B6

Over $$\mathbb{F}_p[x, y, z]$$, the Moore determinant factors as $$x \prod_{i=0}^{p-1} (y + ix) \prod_{i, j = 0}^{p-1} (z + ix + jy)$$ by checking linear divisibility and matching degree $$1 + p + p^2$$ and leading term $$x y^p z^{p^2}$$.

</article>

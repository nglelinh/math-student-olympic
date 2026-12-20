---
layout: page
title: "The 86th Putnam Competition (2025) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2025/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2025</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 86th Edition (6 Dec 2025) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 86th Putnam Competition (Saturday, December 6, 2025) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Let $$m_0$$ and $$n_0$$ be distinct positive integers. For every positive integer $$k$$, let $$m_k, n_k$$ be the relatively prime positive integers such that
$$\frac{m_k}{n_k} = \frac{2m_{k-1} + 1}{2n_{k-1} + 1}.$$
Prove that $$2m_k + 1$$ and $$2n_k + 1$$ are relatively prime for all but finitely many positive integers $$k$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Find the largest real number $$a$$ and the smallest real number $$b$$ such that
$$ax(\pi - x) \leq \sin x \leq bx(\pi - x)$$
for all $$x \in [0, \pi]$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Alice and Bob play a game with a string of $$n$$ digits in $$\{0, 1, 2\}$$, starting at $$(0, \dots, 0)$$. A legal move adds or subtracts $$1$$ from one digit to reach a string never visited before. A player with no legal move loses. Alice moves first. For each $$n \geq 1$$, determine who has a winning strategy.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Find the minimal $$k$$ such that there exist $$k \times k$$ real matrices $$A_1, \dots, A_{2025}$$ satisfying $$A_i A_j = A_j A_i$$ if and only if $$\lvert i - j \rvert \in \{0, 1, 2024\}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** For $$n \geq 2$$ and $$s = (s_1, \dots, s_{n-1}) \in \{\pm 1\}^{n-1}$$, let $$f(s)$$ be the number of permutations $$(a_1, \dots, a_n)$$ of $$\{1, \dots, n\}$$ such that $$s_i(a_{i+1} - a_i) > 0$$ for all $$i$$. Determine the sequences $$s$$ maximizing $$f(s)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$b_0 = 0$$ and $$b_{n+1} = 2b_n^2 + b_n + 1$$ for $$n \geq 0$$. For each $$k \geq 1$$, show that $$b_{2^{k+1}} - 2b_{2^k}$$ is divisible by $$2^{2k+2}$$ but not by $$2^{2k+3}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Every point in the plane is colored red or green such that for any three noncollinear points of the same color, their circumcenter has the same color. Prove that all points in the plane have the same color.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Let $$f\colon [0, 1] \to [0, \infty)$$ be strictly increasing and continuous. Let $$R$$ be the region under $$y = f(x)$$ on $$[0, 1]$$, let $$x_1$$ be the $$x$$-coordinate of the centroid of $$R$$, and let $$x_2$$ be the $$x$$-coordinate of the centroid of the solid obtained by rotating $$R$$ about the $$x$$-axis. Prove that $$x_1 < x_2$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Suppose $$S$$ is a nonempty set of positive integers such that whenever $$n \in S$$, every positive divisor of $$2025^n - 15^n$$ belongs to $$S$$. Must $$S$$ contain all positive integers?
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** For $$n \geq 2$$, let $$A = [a_{i,j}]_{i,j=1}^n$$ be a nonnegative integer matrix with (a) $$a_{i,j} = 0$$ for $$i + j \leq n$$; (b) $$a_{i+1,j} \in \{a_{i,j}, a_{i,j} + 1\}$$; (c) $$a_{i,j+1} \in \{a_{i,j}, a_{i,j} + 1\}$$. Let $$S$$ be the sum of all entries and $$N$$ the number of nonzero entries. Prove that
$$S \leq \frac{(n+2)N}{3}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$p > 3$$ be prime. For $$k \in \{1, \dots, p-1\}$$, let $$I(k) \in \{1, \dots, p-1\}$$ satisfy $$k \cdot I(k) \equiv 1 \pmod p$$. Prove that the number of $$k \in \{1, \dots, p-2\}$$ with $$I(k+1) < I(k)$$ exceeds $$\frac{p}{4} - 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Find the largest real constant $$r$$ such that there exists $$g\colon \mathbb{N} \to \mathbb{N}$$ satisfying
$$g(n+1) - g(n) \geq \bigl(g(g(n))\bigr)^r$$
for all $$n \in \mathbb{N}$$.
</div>

## Solutions and Proof Sketches

### Problem A1

Let $$d_k = \gcd(2m_k + 1, 2n_k + 1)$$, which is odd. Letting $$\operatorname{Odd}(t)$$ denote the largest odd factor of $$t$$, we have $$\operatorname{Odd}(m_k - n_k) = \operatorname{Odd}(m_{k-1} - n_{k-1}) / d_{k-1}$$. This positive integer strictly decreases whenever $$d_{k-1} > 1$$, so $$d_k > 1$$ can occur only finitely many times.

### Problem A2

**Answer:** $$a = \frac{1}{\pi}$$ and $$b = \frac{4}{\pi^2}$$.

By symmetry around $$x = \pi/2$$, restrict to $$(0, \pi/2]$$. The ratio $$h(x) = \frac{\sin x}{x(\pi - x)}$$ is strictly increasing on $$(0, \pi/2]$$, with $$\lim_{x\to 0^+} h(x) = \frac{1}{\pi}$$ and $$h(\pi/2) = \frac{4}{\pi^2}$$.

### Problem A3

**Answer:** Bob wins for all $$n \geq 1$$.

After removing the starting vertex $$(0, \dots, 0)$$ from the grid graph on $$\{0, 1, 2\}^n$$, the remaining $$3^n - 1$$ vertices admit a perfect matching. Bob always responds by moving to the matched partner of Alice's move.

### Problem A4

**Answer:** $$k = 3$$.

In $$M_2(\mathbb{R})$$, commuting with a non-scalar matrix is transitive, ruling out $$k \leq 2$$. For $$k = 3$$, take rank-$$1$$ orthogonal projections $$A_i = u_i u_i^T$$ with $$u_i \perp u_j \iff \lvert i - j \rvert \in \{1, 2024\}$$.

### Problem A5

**Answer:** The two alternating sequences $$((-1)^i)_{i=1}^{n-1}$$ and $$((-1)^{i+1})_{i=1}^{n-1}$$.

By induction on $$n$$ and symmetric decomposition of $$f(s)$$, the alternating sign patterns maximize $$f(s)$$.

### Problem A6

Define $$c_{m,n} = b_{m+n} - b_n$$ and $$d_{m,n} = 2(b_{m+n} + b_n) + 1$$. Tracking their $$2$$-adic valuations inductively along powers of $$2$$ gives $$v_2(b_{2^{k+1}} - 2b_{2^k}) = 2k + 2$$.

### Problem B1

Suppose for contradiction that a red point $$P_1$$ and a green point $$P_2$$ exist. Build equilateral triangles $$P_1 P_2 P_3$$ and $$P_1 P_2 P_4$$ and apply the circumcenter rule repeatedly to reach a contradiction.

### Problem B2

Writing $$x_1 = \frac{\int_0^1 xf(x)\,dx}{\int_0^1 f(x)\,dx}$$ and $$x_2 = \frac{\int_0^1 xf(x)^2\,dx}{\int_0^1 f(x)^2\,dx}$$, cross-multiplying yields
$$\frac{1}{2}\int_0^1\!\!\int_0^1 (x - y)\,f(x)f(y)\bigl(f(x) - f(y)\bigr)\,dx\,dy > 0$$
since $$f$$ is nonnegative and strictly increasing.

### Problem B3

**Answer:** Yes, $$S$$ must contain all positive integers.

We have $$1 \in S$$ immediately, and strong induction on $$n$$ using divisors of $$2025^m - 15^m = 15^m(135^m - 1)$$ forces every $$n \in S$$.

### Problem B4

Let $$d_{i,j}$$ be the Manhattan distance from $$(i, j)$$ to the zero set of $$A$$. Conditions (b) and (c) imply $$a_{i,j} \leq d_{i,j}$$, and summing $$d_{i,j}$$ over all nonzero entries yields $$S \leq \frac{(n+2)N}{3}$$.

### Problem B5

Counting inversions of $$k \mapsto I(k)$$ on $$\{1, \dots, p-1\}$$ via identities in $$\mathbb{F}_p$$ yields an exact formula implying $$f(p) > \frac{p}{4} - 1$$ for all primes $$p > 3$$ (see [Putnam Archive](https://kskedlaya.org/putnam-archive/)).

### Problem B6

**Answer:** $$r = \frac{1}{4}$$.

The function $$g(n) = n^2$$ achieves $$r = \frac{1}{4}$$ since $$2n + 1 > n = (n^4)^{1/4}$$. For $$r > \frac{1}{4}$$, growth-rate bootstrapping yields a contradiction (heuristically, $$g(n) \approx n^\alpha$$ forces $$\alpha - 1 \geq \alpha^2 r \implies r \leq \frac{1}{4}$$).

</article>

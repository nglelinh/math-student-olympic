---
layout: page
title: "The 83rd Putnam Competition (2022) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2022/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2022</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 83rd Edition (3 Dec 2022) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 83rd Putnam Competition (Saturday, December 3, 2022) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Determine all ordered pairs of real numbers $$(a, b)$$ such that the line $$y = ax + b$$ intersects the curve $$y = \ln(1 + x^2)$$ in exactly one point.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$n \geq 2$$ be an integer. Over all real polynomials $$p(x)$$ of degree $$n$$, what is the largest possible number of negative coefficients of $$p(x)^2$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$p > 5$$ be prime. Let $$f(p)$$ be the number of infinite sequences $$(a_n)_{n \geq 1}$$ in $$\{1, \dots, p-1\}$$ with $$a_n a_{n+2} \equiv 1 + a_{n+1} \pmod p$$ for all $$n \geq 1$$. Prove that $$f(p) \equiv 0$$ or $$2 \pmod 5$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$X_1, X_2, \dots$$ be i.i.d. $$\operatorname{Uniform}[0, 1]$$. Let $$S = \sum_{i=1}^k X_i / 2^i$$, where $$k$$ is the least positive integer with $$X_k < X_{k+1}$$ (or $$\infty$$ if none exists). Find $$\mathbb{E}[S]$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Alice and Bob alternately place non-overlapping dominoes on a row of $$2022$$ consecutive squares, Alice first, until no move remains. Alice maximizes and Bob minimizes the number of uncovered squares. What is the maximum number Alice can guarantee?
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** For $$n \geq 1$$, determine the largest integer $$m$$ such that there exist $$-1 < x_1 < \cdots < x_{2n} < 1$$ for which the sum of lengths of $$[x_1^{2k-1}, x_2^{2k-1}], \dots, [x_{2n-1}^{2k-1}, x_{2n}^{2k-1}]$$ equals $$1$$ for all $$1 \leq k \leq m$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$P(x) = a_1 x + \cdots + a_n x^n \in \mathbb{Z}[x]$$ with $$a_1$$ odd, and write $$e^{P(x)} = \sum_{k=0}^\infty b_k x^k$$. Prove that $$b_k \neq 0$$ for all $$k \geq 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** For which positive integers $$n$$ does there exist a set $$S \subset \mathbb{R}^3$$ of size $$n$$ such that $$S = \{v \times w\colon v, w \in S\}$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Color each positive real red or blue. Let $$D$$ be the set of distances $$d > 0$$ occurring between two points of the same color. Recolor $$D$$ red and $$\mathbb{R}^+ \setminus D$$ blue. Must all positive reals eventually become red after finitely many steps?
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Find all integers $$n \geq 4$$ for which there exist distinct real numbers $$x_1, \dots, x_n$$ such that each cyclic triple $$\{x_i, x_{i+1}, x_{i+2}\}$$ forms a 3-term arithmetic progression when sorted.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** For $$0 \leq p \leq 1/2$$, let $$X_i$$ be i.i.d. taking values $$1, -1, 0$$ with probabilities $$p, p, 1-2p$$. Let $$P(b, a_1, \dots, a_n) = \mathbb{P}(\sum_{j=1}^n a_j X_j = b)$$. For which $$p$$ does $$P(0, a_1, \dots, a_n) \geq P(b, a_1, \dots, a_n)$$ hold for all $$n \geq 1$$ and integers $$b, a_1, \dots, a_n$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Find all continuous functions $$f\colon \mathbb{R}^+ \to \mathbb{R}^+$$ such that
$$f(xf(y)) + f(yf(x)) = 1 + f(x + y)$$
for all $$x, y > 0$$.
</div>

## Solutions and Proof Sketches

### Problem A1

Analyzing $$g(x) = \ln(1 + x^2) - ax - b$$ via its critical points $$r_\pm = \frac{1 \pm \sqrt{1-a^2}}{a}$$ gives: $$a = b = 0$$; or $$\lvert a \rvert \geq 1$$ with any $$b \in \mathbb{R}$$; or $$0 < \lvert a \rvert < 1$$ with $$b < \ln(1 + r_-^2) - \lvert a \rvert r_-$$ or $$b > \ln(1 + r_+^2) - \lvert a \rvert r_+$$ (using $$\lvert a \rvert$$ in $$r_\pm$$).

### Problem A2

**Answer:** $$2n - 2$$.

Both leading and constant coefficients of $$p(x)^2$$ are nonnegative, and not all middle $$2n-1$$ coefficients can be negative. Equality is achievable by explicit degree-$$n$$ constructions.

### Problem A3

The Lyness recurrence $$a_{n+2} = (1 + a_{n+1})/a_n$$ in $$\mathbb{F}_p^\times$$ is $$5$$-periodic. Grouping sequences into shift orbits of size $$5$$ leaves only constant sequences satisfying $$a^2 - a - 1 \equiv 0 \pmod p$$, of which there are $$0$$ or $$2$$.

### Problem A4

**Answer:** $$2e^{1/2} - 3$$.

The $$i$$-th term contributes iff $$X_1 \geq \cdots \geq X_i$$, which gives contribution $$\frac{1}{2^i(i+1)!}$$. Summing over $$i \geq 1$$ yields $$2e^{1/2} - 3$$.

### Problem A5

**Answer:** $$290$$.

Optimal scores satisfy period-$$7$$ reduction $$a(n) = \lfloor n/7 \rfloor + a(n \bmod 7)$$, giving $$a(2022) = 288 + a(6) = 290$$.

### Problem A6

**Answer:** $$m = n$$.

Choose $$x_j = \cos\frac{(2n+1-j)\pi}{2n+1}$$ for $$m = n$$. An odd polynomial of degree $$2n+1$$ with suitable sign changes rules out $$m > n$$.

### Problem B1

In fact $$k!\,b_k$$ is odd for all $$k \geq 0$$: in $$\sum_{n=0}^k \frac{k!}{n!} P(x)^n$$, all $$n < k$$ terms are even and the $$n = k$$ term has $$x^k$$-coefficient $$a_1^k$$, which is odd.

### Problem B2

**Answer:** $$n \in \{1, 7\}$$.

Clearly $$S = \{0\}$$ works. For $$S \neq \{0\}$$, every nonzero vector must have unit norm, forcing $$S = \{0, \pm e_1, \pm e_2, \pm e_3\}$$ up to rotation.

### Problem B3

**Answer:** Yes.

In fact $$R_2 = \mathbb{R}^+$$: every element of $$B_1$$ implies $$y/2 \in R_1$$, and analyzing the resulting colorings forces every positive distance to appear between two points of the same color after one step.

### Problem B4

**Answer:** Multiples of $$3$$ starting at $$9$$.

Comparing common differences forces $$3 \mid n$$; $$n = 6$$ is impossible, while every $$n = 3k \geq 9$$ admits an explicit construction.

### Problem B5

**Answer:** $$0 \leq p \leq \frac{1}{4}$$.

For $$p > 1/4$$, binary powers give counterexamples. For $$p \leq 1/4$$, each characteristic function $$\varphi_j(t) = (1 - 2p) + 2p\cos t$$ is nonnegative, so Fourier inversion directly gives $$P(b, \mathbf{a}) \leq P(0, \mathbf{a})$$.

### Problem B6

**Answer:** $$f(x) = \frac{1}{1 + cx}$$ for any $$c \geq 0$$.

Show $$f$$ is decreasing and bounded above by $$1$$, then reduce to Cauchy's equation for $$g(x) = 1/f(x) - 1$$.

</article>

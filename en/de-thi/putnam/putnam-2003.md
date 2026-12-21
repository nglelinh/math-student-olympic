---
layout: page
title: "The 64th Putnam Competition (2003) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2003/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2003</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 64th Edition (6 Dec 2003) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 64th Putnam Competition (Saturday, December 6, 2003) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** How many ways can a positive integer $$n$$ be written as $$n = a_1 + \cdots + a_k$$ ($$k \geq 1$$) with integers $$1 \leq a_1 \leq \cdots \leq a_k \leq a_1 + 1$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** For nonnegative reals $$a_1, \dots, a_n$$ and $$b_1, \dots, b_n$$, show that
$$(a_1 \cdots a_n)^{1/n} + (b_1 \cdots b_n)^{1/n} \leq \bigl((a_1 + b_1) \cdots (a_n + b_n)\bigr)^{1/n}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Find the minimum value of $$\lvert \sin x + \cos x + \tan x + \cot x + \sec x + \csc x \rvert$$ for real $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Suppose $$\lvert a x^2 + b x + c \rvert \leq \lvert A x^2 + B x + C \rvert$$ for all $$x \in \mathbb{R}$$ ($$a, A \neq 0$$). Show that $$\lvert b^2 - 4ac \rvert \leq \lvert B^2 - 4AC \rvert$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Show that there is a bijection between Dyck $$n$$-paths with no return of even length and Dyck $$(n - 1)$$-paths.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** For $$S \subseteq \mathbb{Z}_{\geq 0}$$, let $$r_S(n)$$ count ordered pairs $$(s_1, s_2) \in S^2$$ with $$s_1 \neq s_2$$ and $$s_1 + s_2 = n$$. Can $$\mathbb{Z}_{\geq 0}$$ be partitioned into $$A \sqcup B$$ with $$r_A(n) = r_B(n)$$ for all $$n$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Do there exist polynomials $$a(x), b(x), c(y), d(y)$$ with $$1 + xy + x^2 y^2 = a(x)c(y) + b(x)d(y)$$ identically?
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Starting from $$1, \frac{1}{2}, \dots, \frac{1}{n}$$, repeatedly replace a sequence by averages of consecutive pairs until one number $$x_n$$ remains. Show that $$x_n < 2/n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Show that for each positive integer $$n$$, $$n! = \prod_{i=1}^n \operatorname{lcm}\{1, \dots, \lfloor n/i \rfloor\}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$f(z) = a z^4 + b z^3 + c z^2 + d z + e = a(z - r_1)(z - r_2)(z - r_3)(z - r_4) \in \mathbb{Z}[z]$$ ($$a \neq 0$$). If $$r_1 + r_2 \in \mathbb{Q}$$ and $$r_1 + r_2 \neq r_3 + r_4$$, show that $$r_1 r_2 \in \mathbb{Q}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$A, B, C$$ be equidistant on the unit circle centered at $$O$$, and let $$P$$ lie inside the circle at distances $$a, b, c$$ from $$A, B, C$$. Show that $$a, b, c$$ form a triangle whose area depends only on $$OP$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** For continuous $$f: [0, 1] \to \mathbb{R}$$, show that $$\int_0^1 \int_0^1 \lvert f(x) + f(y) \rvert\,dx\,dy \geq \int_0^1 \lvert f(x) \rvert\,dx$$.
</div>

## Solutions & Sketches

### Problem A1

**Answer:** $$n$$.

For each $$k \in \{1, \dots, n\}$$, dividing $$n = qk + r$$ ($$0 \leq r < k$$) gives a unique representation using $$k - r$$ copies of $$q$$ and $$r$$ copies of $$q + 1$$.

### Problem A2

Assuming $$a_i + b_i > 0$$, applying AM–GM to $$\prod \frac{a_i}{a_i + b_i}$$ and $$\prod \frac{b_i}{a_i + b_i}$$ and summing gives $$\le \frac{1}{n}\sum 1 = 1$$.

### Problem A3

**Answer:** $$2\sqrt{2} - 1$$.

With $$t = \sin x + \cos x \in [-\sqrt{2}, \sqrt{2}]$$, the expression simplifies to $$t + \frac{2}{t - 1} = 1 + (t - 1) + \frac{2}{t - 1}$$. For $$t < 1$$, letting $$u = 1 - t$$ gives $$-f(x) = u + \frac{2}{u} - 1 \geq 2\sqrt{2} - 1$$, achieved at $$t = 1 - \sqrt{2}$$.

### Problem A4

Comparing leading terms gives $$\lvert A \rvert \geq \lvert a \rvert$$. If $$B^2 - 4AC > 0$$, both quadratics share the same two real roots so $$ax^2 + bx + c = \lambda(Ax^2 + Bx + C)$$ with $$\lvert \lambda \rvert \leq 1$$; if $$B^2 - 4AC \leq 0$$, shifting so $$B = 0$$ and comparing values yields $$\lvert b^2 - 4ac \rvert \leq \lvert B^2 - 4AC \rvert$$.

### Problem A5

An explicit bijection maps each Dyck $$(n - 1)$$-path $$P$$ to a Dyck $$n$$-path with no even return by inserting a $$UD$$ pair at the end (if $$P$$ has no even return) or splitting the first even return.

### Problem A6

**Answer:** Yes.

Use the Thue–Morse partition ($$A$$ = even binary weight, $$B$$ = odd binary weight). With $$P(x) = \sum_{a \in A} x^a - \sum_{b \in B} x^b = \prod_{k \geq 0}(1 - x^{2^k})$$, the identity $$P(x) = (1 - x) P(x^2)$$ implies $$\sum (r_A(n) - r_B(n)) x^n = 0$$.

### Problem B1

**Answer:** No.

Evaluating at $$y = -1, 0, 1$$ puts the three linearly independent polynomials $$1 - x + x^2, 1, 1 + x + x^2$$ into the $$2$$-dimensional span of $$a(x)$$ and $$b(x)$$, contradiction.

### Problem B2

By induction, $$x_n = \frac{1}{2^{n-1}}\sum_{i=1}^n \binom{n - 1}{i - 1}\frac{1}{i} = \frac{1}{n 2^{n-1}}\sum_{i=1}^n \binom{n}{i} = \frac{2^n - 1}{n 2^{n-1}} < \frac{2}{n}$$.

### Problem B3

For each prime $$p$$, the $$p$$-adic valuation of the RHS is $$\sum_{i=1}^n \max\{k : p^k \leq n/i\} = \sum_{k \geq 1} \lfloor n/p^k \rfloor = v_p(n!)$$.

### Problem B4

Let $$g = r_1 + r_2 \in \mathbb{Q}$$, $$h = r_3 + r_4 \neq g$$, $$u = r_1 r_2$$, $$v = r_3 r_4$$. Vieta's formulas give $$h \in \mathbb{Q}$$, $$u + v \in \mathbb{Q}$$, and $$hu + gv \in \mathbb{Q}$$; solving the nonsingular linear system yields $$u \in \mathbb{Q}$$.

### Problem B5

Identifying $$A, B, C$$ with $$1, \omega, \omega^2$$ ($$\omega = e^{2\pi i/3}$$) and $$P$$ with $$z$$ ($$\lvert z \rvert < 1$$), the identity $$(z - 1) + \omega(z - \omega) + \omega^2(z - \omega^2) = 0$$ shows $$a, b, c$$ form a triangle of area $$\frac{\sqrt{3}}{4}(1 - \lvert z \rvert^2) = \frac{\sqrt{3}}{4}(1 - OP^2)$$.

### Problem B6

Splitting $$[0, 1]$$ into $$E_+ = \{f \geq 0\}$$ (measure $$p$$, integral $$A$$) and $$E_- = \{f < 0\}$$ (measure $$q = 1 - p$$, integral $$-B$$), the double integral is at least $$2pA + 2qB + 2\lvert qA - pB \rvert \geq (p + q)(A + B) = \int_0^1 \lvert f \rvert$$.

</article>

---
layout: page
title: "The 79th Putnam Competition (2018) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2018/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2018</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 79th Edition (1 Dec 2018) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 79th Putnam Competition (Saturday, December 1, 2018) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Find all ordered pairs $$(a, b)$$ of positive integers with $$\frac{1}{a} + \frac{1}{b} = \frac{3}{2018}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$S_1, \dots, S_{2^n - 1}$$ be the nonempty subsets of $$\{1, \dots, n\}$$, and let $$M$$ have entry $$m_{ij} = 0$$ if $$S_i \cap S_j = \emptyset$$ and $$1$$ otherwise. Compute $$\det(M)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Determine the greatest value of $$\sum_{i=1}^{10} \cos(3x_i)$$ subject to $$\sum_{i=1}^{10} \cos(x_i) = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$\gcd(m, n) = 1$$ and $$a_k = \lfloor mk/n \rfloor - \lfloor m(k-1)/n \rfloor$$ for $$1 \leq k \leq n$$. If $$g, h \in G$$ satisfy $$gh^{a_1} gh^{a_2} \cdots gh^{a_n} = e$$, prove $$gh = hg$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$f\colon \mathbb{R} \to \mathbb{R}$$ be $$C^\infty$$ with $$f(0) = 0, f(1) = 1$$, and $$f(x) \geq 0$$ everywhere. Show there exist $$n \geq 1$$ and $$x \in \mathbb{R}$$ with $$f^{(n)}(x) < 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$A, B, C, D$$ be four distinct points in the plane, no three collinear. If all six squared distances among them are rational, prove $$\frac{\mathrm{area}(\triangle ABC)}{\mathrm{area}(\triangle ABD)} \in \mathbb{Q}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$\mathcal{P} = \{(a, b)^T \in \mathbb{Z}^2\colon 0 \leq a \leq 2, 0 \leq b \leq 100\}$$. Find all $$\mathbf{v} \in \mathcal{P}$$ such that $$\mathcal{P} \setminus \{\mathbf{v}\}$$ can be partitioned into two sets of equal size and equal sum.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** For $$n \geq 1$$, prove $$f_n(z) = n + (n-1)z + \cdots + z^{n-1}$$ has no roots in $$\{z \in \mathbb{C}\colon \lvert z \rvert \leq 1\}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Find all positive integers $$n < 10^{100}$$ such that $$n \mid 2^n$$, $$(n-1) \mid (2^n - 1)$$, and $$(n-2) \mid (2^n - 2)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Define $$x_0 = 1, x_1 = x_2 = a$$, and $$x_{n+1} = 2x_n x_{n-1} - x_{n-2}$$ for $$n \geq 2$$. Prove that if $$x_n = 0$$ for some $$n$$, the sequence is periodic.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$f = (f_1, f_2)\colon \mathbb{R}^2 \to \mathbb{R}^2$$ have continuous positive partial derivatives everywhere satisfying $$\frac{\partial f_1}{\partial x_1}\frac{\partial f_2}{\partial x_2} - \frac{1}{4}\bigl(\frac{\partial f_1}{\partial x_2} + \frac{\partial f_2}{\partial x_1}\bigr)^2 > 0$$. Prove $$f$$ is injective.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$S$$ be the set of length-$$2018$$ sequences in $$\{1, 2, 3, 4, 5, 6, 10\}$$ summing to $$3860$$. Prove $$\lvert S \rvert \leq 2^{3860} \bigl(\frac{2018}{2048}\bigr)^{2018}$$.
</div>

## Solutions and Proof Sketches

### Problem A1

**Answer:** $$(673, 1358114), (674, 340033), (1009, 2018), (2018, 1009), (340033, 674), (1358114, 673)$$.

Rewrite as $$(3a - 2018)(3b - 2018) = 2018^2 = 2^2 \cdot 1009^2$$ and enumerate the six positive divisors congruent to $$1 \pmod 3$$.

### Problem A2

**Answer:** $$1$$ for $$n = 1$$, and $$-1$$ for $$n > 1$$.

Use inclusion–exclusion row/column operations on the subset lattice to evaluate $$\det(M_n)$$.

### Problem A3

**Answer:** $$\frac{480}{49}$$.

Maximize $$4\sum_{i=1}^{10} y_i^3$$ for $$y_i \in [-1, 1]$$ with $$\sum y_i = 0$$; the maximum occurs with seven values at $$3/7$$ and three at $$-1$$, giving $$480/49$$.

### Problem A4

Proceed by induction on $$m + n$$, mirroring the Euclidean algorithm, to reduce the word to one proving $$gh = hg$$.

### Problem A5

Suppose all $$f^{(n)} \geq 0$$ everywhere; Taylor bounds and monotonicity yield a contradiction with $$f(0) = 0$$ and $$f(1) = 1$$.

### Problem A6

Place the origin at the midpoint of $$AB$$ with $$AB$$ on the $$x$$-axis. Rationality of the squared distances implies $$y_1^2, y_2^2, y_1 y_2 \in \mathbb{Q}$$, hence $$\lvert y_1 / y_2 \rvert \in \mathbb{Q}$$.

### Problem B1

**Answer:** $$(1, b)^T$$ for even $$b$$ with $$0 \leq b \leq 100$$.

Parity and balance conditions on the total sum $$(303, 15150)^T$$ force $$a = 1$$ and $$b$$ even.

### Problem B2

Clearly $$f_n(1) > 0$$. For $$\lvert z \rvert \leq 1, z \neq 1$$, the triangle inequality gives $$\lvert (z-1)f_n(z) \rvert = \lvert z^n + \cdots + z - n \rvert > 0$$.

### Problem B3

**Answer:** $$n = 2^{2^\ell}$$ for $$\ell \in \{1, 2, 4, 8\}$$.

From $$n \mid 2^n$$ write $$n = 2^m$$ with $$m < 340$$; the remaining two divisibility conditions narrow $$m$$ to $$2^\ell$$ with $$\ell \in \{1, 2, 4, 8\}$$.

### Problem B4

For $$\lvert a \rvert > 1$$, $$\lvert x_n \rvert$$ is nondecreasing and nonzero. For $$\lvert a \rvert \leq 1$$, write $$a = \cos\theta$$ so $$x_n = \cos(F_n \theta)$$; a zero forces $$\theta/\pi \in \mathbb{Q}$$, and Fibonacci numbers are periodic modulo any integer.

### Problem B5

For distinct $$a, a'$$, set $$v = a' - a$$ and $$g(t) = v \cdot f(a + tv)$$. Positive-definiteness of the symmetric part of $$Df$$ gives $$g'(t) > 0$$, so $$f(a) \neq f(a')$$.

### Problem B6

By double induction on $$n + k$$ and $$n - k$$, prove $$a(k, n) \leq 2^n (2018/2048)^k$$ using $$\sum_{d \in \{1,2,3,4,5,6,10\}} 2^{-d} = \frac{1009}{1024} = \frac{2018}{2048}$$.

</article>

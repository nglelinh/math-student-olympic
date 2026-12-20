---
layout: page
title: "The 66th Putnam Competition (2005) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2005/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2005</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 66th Edition (3 Dec 2005) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 66th Putnam Competition (Saturday, December 3, 2005) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Show that every positive integer is a sum of one or more numbers of the form $$2^r 3^s$$ ($$r, s \geq 0$$) such that no summand divides another.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** How many rook tours (Hamiltonian paths of unit steps) on the $$n \times 3$$ grid $$\{1, \dots, n\} \times \{1, 2, 3\}$$ start at $$(1, 1)$$ and end at $$(n, 1)$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$p(z)$$ be a degree-$$n$$ polynomial whose roots all have absolute value $$1$$, and set $$g(z) = p(z) / z^{n/2}$$. Show that all zeros of $$g'(z) = 0$$ have absolute value $$1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$H$$ be an $$n \times n$$ matrix of $$\pm 1$$ entries with mutually orthogonal rows. If $$H$$ has an $$a \times b$$ all-$$1$$ submatrix, show that $$ab \leq n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Evaluate $$\int_0^1 \frac{\ln(x + 1)}{x^2 + 1}\,dx$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Given $$n \geq 4$$ uniformly random points on a circle, find the probability that the resulting convex $$n$$-gon has at least one acute angle.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Find a nonzero polynomial $$P(x, y)$$ such that $$P(\lfloor a \rfloor, \lfloor 2a \rfloor) = 0$$ for all real $$a$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Find all positive integers $$n, k_1, \dots, k_n$$ such that $$k_1 + \cdots + k_n = 5n - 4$$ and $$\frac{1}{k_1} + \cdots + \frac{1}{k_n} = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Find all differentiable $$f: (0, \infty) \to (0, \infty)$$ for which there exists $$a > 0$$ with $$f'(a/x) = x / f(x)$$ for all $$x > 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$f(m, n)$$ be the number of integer $$n$$-tuples $$(x_1, \dots, x_n)$$ with $$\lvert x_1 \rvert + \cdots + \lvert x_n \rvert \leq m$$. Show that $$f(m, n) = f(n, m)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$P(x_1, \dots, x_n)$$ be a real harmonic polynomial ($$\Delta P = 0$$) divisible by $$x_1^2 + \cdots + x_n^2$$. Show that $$P \equiv 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$\sigma(\pi)$$ be the sign and $$\nu(\pi)$$ the number of fixed points of $$\pi \in S_n$$. Show that
$$\sum_{\pi \in S_n} \frac{\sigma(\pi)}{\nu(\pi) + 1} = (-1)^{n+1} \frac{n}{n + 1}.$$
</div>

## Solutions & Sketches

### Problem A1

By strong induction: if $$n$$ is even, double a representation of $$n/2$$; if $$n$$ is odd, take the largest power $$3^k \leq n$$, represent $$(n - 3^k)/2$$, double it, and add $$3^k$$ (every other summand is even and smaller than $$3^k$$, so no divisibility occurs).

### Problem A2

**Answer:** $$0$$ for $$n = 1$$, and $$2^{n - 2}$$ for $$n \geq 2$$.

Let $$A_n, B_n$$ count rook tours from $$(1, 1)$$ to $$(n, 1)$$ and $$(n, 3)$$ respectively. Then $$A_1 = 0, B_1 = 1$$, and for $$n \geq 2$$, $$A_n = B_n = A_{n-1} + B_{n-1}$$, giving $$A_n = 2^{n - 2}$$.

### Problem A3

Writing $$p(z) = c \prod (z - r_j)$$ gives $$\frac{g'(z)}{g(z)} = \frac{1}{2z} \sum_{j=1}^n \frac{z + r_j}{z - r_j}$$. Since $$\operatorname{Re}\!\left(\frac{z + r_j}{z - r_j}\right) = \frac{\lvert z \rvert^2 - 1}{\lvert z - r_j \rvert^2}$$ has the same sign as $$\lvert z \rvert - 1$$ for all $$j$$, $$g'(z) = 0$$ forces $$\lvert z \rvert = 1$$.

### Problem A4

Let $$r_1, \dots, r_a$$ be the $$a$$ rows containing the $$a \times b$$ all-$$1$$ submatrix. Orthogonality gives $$\Vert \sum_{i=1}^a r_i\Vert ^2 = a n$$, while the $$b$$ columns of the submatrix contribute $$b a^2$$ to this squared norm, so $$a^2 b \leq an \implies ab \leq n$$.

### Problem A5

**Answer:** $$\frac{\pi \ln 2}{8}$$.

Substituting $$x = \tan\theta$$ gives $$I = \int_0^{\pi/4} \ln(1 + \tan\theta)\,d\theta$$; replacing $$\theta$$ by $$\frac{\pi}{4} - \theta$$ and averaging yields $$2I = \int_0^{\pi/4} \ln 2\,d\theta = \frac{\pi \ln 2}{4}$$.

### Problem A6

**Answer:** $$n(n - 2) 2^{-n + 1}$$.

A vertex angle is acute iff all other $$n - 1$$ points lie in the opposite open semicircle; analyzing antipodal pairs shows at most two consecutive acute angles can occur and counting valid semicircle choices gives $$n(n - 2) 2^{-n + 1}$$.

### Problem B1

**Answer:** $$P(x, y) = (y - 2x)(y - 2x - 1)$$.

Since $$\lfloor 2a \rfloor \in \{2\lfloor a \rfloor, 2\lfloor a \rfloor + 1\}$$ for all $$a \in \mathbb{R}$$, $$P(\lfloor a \rfloor, \lfloor 2a \rfloor) = 0$$ identically.

### Problem B2

**Answer:** $$n = 1: (1)$$; $$n = 3:$$ permutations of $$(2, 3, 6)$$; $$n = 4: (4, 4, 4, 4)$$.

By Cauchy–Schwarz, $$5n - 4 \geq n^2 \implies 1 \leq n \leq 4$$. Checking each $$n \in \{1, 2, 3, 4\}$$ gives precisely these solutions.

### Problem B3

**Answer:** $$f(x) = c x^d$$ with $$c, d > 0$$ (and $$c = 1$$ if $$d = 1$$).

Differentiating the product $$f(x)f(a/x)$$ or substituting $$h(t) = \ln f(e^t)$$ forces $$x f'(x) / f(x)$$ to be a positive constant $$d$$, giving $$f(x) = c x^d$$ with $$c^2 d a^{d-1} = 1$$.

### Problem B4

Grouping tuples by the number $$k$$ of nonzero entries gives $$f(m, n) = \sum_{k=0}^{\min(m, n)} 2^k \binom{n}{k} \binom{m}{k}$$, which is manifestly symmetric in $$m$$ and $$n$$.

### Problem B5

Reduce to homogeneous $$P = Q^k S$$ with $$Q = \sum x_i^2$$ and $$k \geq 1$$ maximal. Applying $$\Delta$$ and Euler's homogeneous function theorem gives $$Q \mid 2k(2k + 2\deg S + n - 2) S$$, contradicting $$Q \nmid S$$.

### Problem B6

For $$J_x = (x - 1)I + J$$, eigenvalues give $$\det(J_x) = (x - 1)^{n-1}(x + n - 1)$$, while the Leibniz expansion gives $$\sum_{\pi \in S_n} \sigma(\pi) x^{\nu(\pi)}$$. Integrating both sides over $$[0, 1]$$ yields the identity.

</article>

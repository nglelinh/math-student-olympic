---
layout: page
title: "The 57th Putnam Competition (1996) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1996/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1996</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 57th Edition (7 Dec 1996) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 57th Putnam Competition (Saturday, December 7, 1996) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Find the least number $$A$$ such that for any two squares of combined area $$1$$, a rectangle of area $$A$$ exists in which the two squares can be packed without interior overlap (sides parallel to the rectangle).
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$C_1$$ and $$C_2$$ be circles whose centers are $$10$$ units apart, and whose radii are $$1$$ and $$3$$. Find, with proof, the locus of all points $$M$$ for which there exist points $$X \in C_1$$ and $$Y \in C_2$$ such that $$M$$ is the midpoint of $$XY$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Suppose that each of $$20$$ students has chosen anywhere from $$0$$ to $$6$$ courses from a total of $$6$$ courses offered. Prove or disprove: there are $$5$$ students and $$2$$ courses such that all $$5$$ have chosen both courses or all $$5$$ have chosen neither course.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$S$$ be a set of ordered triples $$(a, b, c)$$ of distinct elements of a finite set $$A$$ satisfying: (1) $$(a, b, c) \in S \iff (b, c, a) \in S$$; (2) $$(a, b, c) \in S \iff (c, b, a) \notin S$$; (3) $$(a, b, c), (c, d, a) \in S \iff (b, c, d), (d, a, b) \in S$$. Prove that there exists an injective function $$g: A \to \mathbb{R}$$ such that $$g(a) < g(b) < g(c) \implies (a, b, c) \in S$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** If $$p$$ is a prime greater than $$3$$ and $$k = \lfloor 2p/3 \rfloor$$, prove that
$$\binom{p}{1} + \binom{p}{2} + \cdots + \binom{p}{k}$$
is divisible by $$p^2$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$c > 0$$ be a constant. Give a complete description, with proof, of the set of all continuous functions $$f: \mathbb{R} \to \mathbb{R}$$ such that $$f(x) = f(x^2 + c)$$ for all $$x \in \mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Define a **selfish** set to be a set containing its own cardinality. Find, with proof, the number of subsets of $$\{1, 2, \dots, n\}$$ that are *minimal* selfish sets (no proper subset is selfish).
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Show that for every positive integer $$n$$,
$$\left(\frac{2n - 1}{e}\right)^{\frac{2n - 1}{2}} < 1 \cdot 3 \cdot 5 \cdots (2n - 1) < \left(\frac{2n + 1}{e}\right)^{\frac{2n + 1}{2}}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Given that $$\{x_1, x_2, \dots, x_n\} = \{1, 2, \dots, n\}$$ with $$n \geq 2$$, find the largest possible value, as a function of $$n$$, of
$$x_1 x_2 + x_2 x_3 + \cdots + x_{n-1} x_n + x_n x_1.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Defining $$\sin A = \sum_{n=0}^\infty \frac{(-1)^n}{(2n+1)!} A^{2n+1}$$ for any square matrix $$A$$, prove or disprove: there exists a $$2 \times 2$$ real matrix $$A$$ such that
$$\sin A = \begin{pmatrix} 1 & 1996 \\ 0 & 1 \end{pmatrix}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** For a finite string $$S$$ of $$X$$'s and $$O$$'s, let $$\Delta(S)$$ be the number of $$X$$'s minus the number of $$O$$'s. Call $$S$$ **balanced** if every contiguous substring $$T$$ satisfies $$-2 \leq \Delta(T) \leq 2$$. Find the number of balanced strings of length $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$(a_1, b_1), \dots, (a_n, b_n)$$ be the vertices of a convex polygon containing the origin in its interior. Prove that there exist positive real numbers $$x$$ and $$y$$ such that
$$(a_1, b_1) x^{a_1} y^{b_1} + (a_2, b_2) x^{a_2} y^{b_2} + \cdots + (a_n, b_n) x^{a_n} y^{b_n} = (0, 0).$$
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** Let the square sides be $$x \geq y$$ with $$x^2 + y^2 = 1$$. A packing rectangle needs area at least $$x(x + y)$$. Writing $$x = \cos\theta, y = \sin\theta$$ with $$\theta \in [0, \pi/4]$$ gives $$x(x + y) = \frac{1}{2} + \frac{\sqrt{2}}{2}\cos(2\theta - \pi/4) \leq \frac{1 + \sqrt{2}}{2}$$, achieved at $$\theta = \pi/8$$. Thus $$A = \frac{1 + \sqrt{2}}{2}$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** The locus is the closed annulus centered at the midpoint of $$O_1 O_2$$ with inner radius $$1$$ and outer radius $$2$$. Fixing $$Y \in C_2$$, the midpoints of $$XY$$ for $$X \in C_1$$ form a circle of radius $$1/2$$ centered at the midpoint of $$O_1 Y$$; as $$Y$$ varies over $$C_2$$, this center traces a circle of radius $$3/2$$ around the midpoint of $$O_1 O_2$$, sweeping out radii from $$1$$ to $$2$$.
</div>

<div class="textbook-solution" markdown="1">
**A3.** **False.** Assign each of the $$20$$ students a distinct $$3$$-element subset of the $$6$$ courses ($$\binom{6}{3} = 20$$). Then every pair of courses is taken by exactly $$\binom{4}{1} = 4$$ students and avoided by exactly $$\binom{4}{3} = 4$$ students.
</div>

<div class="textbook-solution" markdown="1">
**A4.** Induct on $$\lvert A \rvert$$ to construct $$g$$ such that $$(a, b, c) \in S$$ iff some cyclic permutation of $$(a, b, c)$$ is increasing under $$g$$. Removing an element $$z$$ and ordering $$A \setminus \{z\}$$ cyclically, axiom (3) guarantees a unique consistent slot in the cyclic order where $$z$$ can be inserted while preserving all triple orientations.
</div>

<div class="textbook-solution" markdown="1">
**A5.** For $$1 \leq n \leq p - 1$$, $$\frac{1}{p}\binom{p}{n} \equiv \frac{(-1)^{n-1}}{n} \pmod{p}$$, reducing the problem to showing $$\sum_{n=1}^k \frac{(-1)^{n-1}}{n} \equiv 0 \pmod{p}$$. Splitting even and odd terms and pairing modulo $$p$$ (via $$n \mapsto p - n$$ and $$n \mapsto 2n$$) collapses the sum to $$0 \pmod{p}$$.
</div>

<div class="textbook-solution" markdown="1">
**A6.** Clearly $$f$$ is even. If $$c \leq 1/4$$, $$x^2 - x + c = 0$$ has real roots $$r_1 \leq r_2$$, and backward/forward orbits under $$x \mapsto x^2 + c$$ connect all of $$\mathbb{R}$$ to $$r_1, r_2$$, forcing $$f$$ to be **constant**. If $$c > 1/4$$, $$x_0 = 0, x_{n+1} = x_n^2 + c$$ increases strictly to $$+\infty$$; the solutions are precisely the functions obtained by choosing any continuous $$f$$ on $$[0, c]$$ with $$f(0) = f(c)$$, extending to $$[x_n, x_{n+1}]$$ via $$f(x^2 + c) = f(x)$$, and extending evenly to $$x < 0$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** Let $$f_n$$ count minimal selfish subsets of $$\{1, \dots, n\}$$. Those omitting $$n$$ number $$f_{n-1}$$. Any minimal selfish subset containing $$n$$ cannot contain $$1$$; deleting $$n$$ and subtracting $$1$$ from each remaining element bijects them with minimal selfish subsets of $$\{1, \dots, n - 2\}$$, giving $$f_n = f_{n-1} + f_{n-2}$$ with $$f_1 = f_2 = 1$$. Hence $$f_n = F_n$$ (the $$n$$-th Fibonacci number).
</div>

<div class="textbook-solution" markdown="1">
**B2.** Bounding the area under the increasing curve $$\ln x$$ by rectangles of width $$2$$ gives $$\int_1^{2n-1} \ln x\,dx < 2\sum_{k=2}^n \ln(2k - 1) < \int_3^{2n+1} \ln x\,dx$$. Evaluating $$\int \ln x\,dx = x\ln x - x$$, exponentiating, and taking square roots yields the inequality.
</div>

<div class="textbook-solution" markdown="1">
**B3.** By reversing segments to remove inversions (or inducting by inserting $$n$$ between $$n - 1$$ and $$n - 2$$), the optimal cyclic order is $$\dots, n - 4, n - 2, n, n - 1, n - 3, \dots$$. Its value is $$\frac{2n^3 + 3n^2 - 11n + 18}{6}$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** **No such matrix exists.** If $$A$$ had distinct complex eigenvalues it would be diagonalizable, making $$\sin A$$ diagonalizable, a contradiction. Hence $$A$$ is conjugate over $$\mathbb{C}$$ to $$\begin{pmatrix} x & y \\ 0 & x \end{pmatrix}$$, so $$\sin A$$ is conjugate to $$\begin{pmatrix} \sin x & y\cos x \\ 0 & \sin x \end{pmatrix}$$. Then $$\sin x = 1 \implies \cos x = 0 \implies \sin A = I$$, contradiction.
</div>

<div class="textbook-solution" markdown="1">
**B5.** Cover each adjacent pair of identical letters in a balanced string with a $$1 \times 2$$ domino. Dominoes are disjoint and separated by an even number of squares, so all dominoes start at positions of the same parity ($$2^{\lfloor n/2 \rfloor}$$ even-start or $$2^{\lfloor (n-1)/2 \rfloor}$$ odd-start placements, minus $$1$$ for the empty placement counted twice). Doubling for the first letter gives $$2^{\lfloor (n+2)/2 \rfloor} + 2^{\lfloor (n+1)/2 \rfloor} - 2$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Put $$x = e^u, y = e^v$$ and consider $$F(u, v) = \sum_{i=1}^n e^{a_i u + b_i v}$$. Because $$(0, 0)$$ lies strictly inside the convex hull of $$(a_i, b_i)$$, $$F(u, v) \to +\infty$$ as $$u^2 + v^2 \to \infty$$. Thus $$F$$ attains a global minimum at some $$(u, v) \in \mathbb{R}^2$$, where $$\nabla F(u, v) = (0, 0)$$, giving the required equation.
</div>

</article>

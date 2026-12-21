---
layout: page
title: "The 55th Putnam Competition (1994) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1994/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1994</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 55th Edition (3 Dec 1994) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 55th Putnam Competition (Saturday, December 3, 1994) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA) via [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/); concise solutions are written and verified independently.

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Suppose a sequence $$(a_n)_{n \geq 1}$$ satisfies $$0 < a_n \leq a_{2n} + a_{2n+1}$$ for all $$n \geq 1$$. Prove that $$\sum_{n=1}^\infty a_n$$ diverges.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$A$$ be the area in the first quadrant bounded by $$y = \frac{1}{2}x$$, the $$x$$-axis, and the ellipse $$\frac{1}{9}x^2 + y^2 = 1$$. Find $$m > 0$$ such that $$A$$ equals the area in the first quadrant bounded by $$y = mx$$, the $$y$$-axis, and the same ellipse.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Show that if the points of an isosceles right triangle of leg length $$1$$ are colored with four colors, some two points of the same color lie at distance at least $$2 - \sqrt{2}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$A$$ and $$B$$ be $$2 \times 2$$ integer matrices such that $$A, A + B, A + 2B, A + 3B, A + 4B$$ are all invertible over $$\mathbb{Z}$$. Show that $$A + 5B$$ is also invertible over $$\mathbb{Z}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$(r_n)_{n \geq 0}$$ be a sequence of positive reals with $$\lim_{n \to \infty} r_n = 0$$, and let $$S$$ be the set of sums $$r_{i_1} + \cdots + r_{i_{1994}}$$ with $$i_1 < \cdots < i_{1994}$$. Show that every nonempty interval $$(a, b)$$ contains a nonempty subinterval $$(c, d)$$ disjoint from $$S$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$f_1, \dots, f_{10}$$ be bijections of $$\mathbb{Z}$$ such that for each $$n \in \mathbb{Z}$$, some composition $$f_{i_1} \circ \cdots \circ f_{i_m}$$ maps $$0$$ to $$n$$. Show that for any nonempty finite set $$A \subset \mathbb{Z}$$, at most $$512$$ of the $$1024$$ functions $$f_1^{e_1} \circ \cdots \circ f_{10}^{e_{10}}$$ ($$e_i \in \{0, 1\}$$) map $$A$$ to itself.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Find all positive integers $$n$$ that are within $$250$$ of exactly $$15$$ perfect squares.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** For which real numbers $$c$$ does there exist a straight line intersecting $$y = x^4 + 9x^3 + cx^2 + 9x + 4$$ in four distinct points?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Find all real numbers $$k$$ such that for every positive differentiable function $$f$$ with $$f'(x) > f(x)$$ for all $$x$$, there exists $$N$$ with $$f(x) > e^{kx}$$ for all $$x > N$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** For $$n \geq 1$$, let $$d_n$$ be the gcd of the entries of $$A^n - I$$, where $$A = \begin{pmatrix} 3 & 2 \\ 4 & 3 \end{pmatrix}$$. Show that $$\lim_{n \to \infty} d_n = \infty$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** For $$\alpha \in \mathbb{R}$$, define $$f_\alpha(x) = \lfloor \alpha x \rfloor$$. Given a positive integer $$n$$, show there exists $$\alpha$$ such that $$f_\alpha^k(n^2) = n^2 - k = f_{\alpha^k}(n^2)$$ for all $$1 \leq k \leq n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Set $$n_a = 101a - 100 \cdot 2^a$$. Show that for $$0 \leq a, b, c, d \leq 99$$, $$n_a + n_b \equiv n_c + n_d \pmod{10100}$$ implies $$\{a, b\} = \{c, d\}$$.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** By induction on $$k \geq 0$$, $$a_1 \leq \sum_{j=2^k}^{2^{k+1}-1} a_j$$. Since these index blocks are disjoint, $$\sum_{n=1}^{2^{M+1}-1} a_n \geq (M + 1)a_1 \to \infty$$, so the series diverges.
</div>

<div class="textbook-solution" markdown="1">
**A2.** The linear map $$(X, Y) = (x, 3y)$$ scales areas by $$3$$, sending the ellipse to $$X^2 + Y^2 = 1$$ and $$y = \frac{1}{2}x$$ to $$Y = \frac{3}{2}X$$. Reflecting across $$Y = X$$ gives $$Y = \frac{2}{3}X$$, which maps back to $$y = \frac{2}{9}x$$, so $$m = \frac{2}{9}$$.
</div>

<div class="textbook-solution" markdown="1">
**A3.** Place the triangle at $$A(0,0), B(1,0), C(0,1)$$ and assume no two same-colored points are at distance $$\geq 2 - \sqrt{2}$$. Then $$A, B, C$$ have three distinct colors and the hypotenuse midpoint $$M(1/2, 1/2)$$ has the fourth color. Analyzing the boundary points at distance $$2 - \sqrt{2}$$ from $$A, B, C$$ along the legs and hypotenuse forces a monochrome pair at distance $$\geq 2 - \sqrt{2}$$.
</div>

<div class="textbook-solution" markdown="1">
**A4.** An integer $$2 \times 2$$ matrix is invertible over $$\mathbb{Z}$$ iff its determinant is $$\pm 1$$. The degree-$$\leq 2$$ polynomial $$P(t) = \det(A + tB)$$ takes values in $$\{1, -1\}$$ at $$t = 0, 1, 2, 3, 4$$, so by pigeonhole it repeats a value three times and must be constant. Hence $$\det(A + 5B) = P(5) = \pm 1$$.
</div>

<div class="textbook-solution" markdown="1">
**A5.** Induct on $$k$$ that $$S_k$$ (sums of $$k$$ distinct terms) is nowhere dense. For $$k > 1$$, shrink $$(a, b)$$ to $$(a', b') \subset (0, \infty)$$; every element of $$S_k \cap (a', b')$$ contains one of the finitely many terms $$r_i \geq a'/k$$, so $$S_k \cap (a', b')$$ is covered by finitely many translates $$r_i + S_{k-1}$$, and applying the inductive hypothesis to each yields a disjoint subinterval $$(c, d)$$.
</div>

<div class="textbook-solution" markdown="1">
**A6.** Transitivity on $$\mathbb{Z}$$ and finiteness of $$A$$ ensure some $$f_i(A) \neq A$$. Let $$k$$ be the largest such index; then every tail $$g = f_{k+1}^{e_{k+1}} \circ \cdots \circ f_{10}^{e_{10}}$$ fixes $$A$$. Pairing the $$1024$$ compositions by flipping $$e_k \in \{0, 1\}$$ maps $$A$$ to $$h(A)$$ and $$h(f_k(A))$$ (distinct since $$h$$ is bijective), so at most one function per pair fixes $$A$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** Counting $$0 = 0^2$$ as a perfect square (official Putnam convention), since $$25^2 - 11^2 = 504 > 500$$ no $$n > 371$$ has $$15$$ squares in $$[n - 250, n + 250]$$. Direct interval checking gives $$315 \leq n \leq 325$$ and $$332 \leq n \leq 350$$.
</div>

<div class="textbook-solution" markdown="1">
**B2.** A line $$y = ax + b$$ hits the quartic four times iff $$g(x) = x^4 + 9x^3 + cx^2 + (9 - a)x + (4 - b)$$ has four distinct real roots. By Rolle's theorem, $$g''(x) = 12x^2 + 54x + 2c$$ must have two distinct real roots, giving $$c < \frac{243}{8}$$. Conversely, for $$c < \frac{243}{8}$$, shifting $$x = u - \frac{9}{4}$$ and choosing $$a, b$$ produces $$(u^2 - k^2)^2 - \frac{k^4}{2}$$ with four distinct real roots.
</div>

<div class="textbook-solution" markdown="1">
**B3.** The answer is $$k < 1$$. Since $$(e^{-x} f(x))' > 0$$, we have $$f(x) > f(0) e^x$$ for $$x > 0$$, which eventually exceeds $$e^{kx}$$ for all $$k < 1$$. For $$k \geq 1$$, $$f(x) = e^x\left(1 - \frac{1}{e^x + 2}\right)$$ satisfies $$f' > f > 0$$ yet $$f(x) < e^x \leq e^{kx}$$ for all $$x > 0$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** Writing $$A^n = \begin{pmatrix} x_n & y_n \\ 2y_n & x_n \end{pmatrix}$$ gives $$x_n + y_n\sqrt{2} = (1 + \sqrt{2})^{2n}$$ and $$d_n = \gcd(x_n - 1, y_n)$$. Putting $$(1 + \sqrt{2})^n = a_n + b_n\sqrt{2}$$, factoring $$(1 + \sqrt{2})^{2n} - 1$$ in $$\mathbb{Z}[\sqrt{2}]$$ shows $$2b_n \mid d_n$$ for even $$n$$ and $$2a_n \mid d_n$$ for odd $$n$$, whence $$d_n \to \infty$$.
</div>

<div class="textbook-solution" markdown="1">
**B5.** Take $$\alpha = 1 - \frac{1}{n^2 + 1/2}$$. Binomial bounds show $$n^2 - k \leq \alpha^k n^2 < n^2 - k + 1$$ for all $$1 \leq k \leq n$$, so $$f_{\alpha^k}(n^2) = n^2 - k$$. Likewise $$n^2 - j - 1 < \alpha(n^2 - j) < n^2 - j$$ for $$0 \leq j < n$$, so $$f_\alpha^k(n^2) = n^2 - k$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Modulo $$100$$ we get $$a + b \equiv c + d \pmod{100}$$, and modulo $$101$$ we get $$2^a + 2^b \equiv 2^c + 2^d \pmod{101}$$. Since $$2$$ is a primitive root modulo $$101$$ (order $$100$$), $$a + b \equiv c + d \pmod{100}$$ implies $$2^a \cdot 2^b \equiv 2^c \cdot 2^d \pmod{101}$$. Thus $$\{2^a, 2^b\}$$ and $$\{2^c, 2^d\}$$ are the roots of the same quadratic over $$\mathbb{F}_{101}$$, forcing $$\{a, b\} = \{c, d\}$$.
</div>

</article>

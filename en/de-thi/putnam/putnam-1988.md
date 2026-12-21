---
layout: page
title: "The 49th Putnam Competition (1988) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1988/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1988</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 49th Edition (3 Dec 1988) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 49th Putnam Competition (Saturday, December 3, 1988) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA) via [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/); concise solutions are written and verified independently.

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Let $$R$$ be the region of points $$(x, y)$$ in the plane satisfying $$\lvert x \rvert - \lvert y \rvert \leq 1$$ and $$\lvert y \rvert \leq 1$$. Sketch $$R$$ and find its area.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** For $$f(x) = e^{x^2}$$, determine with proof whether there exist an open interval $$(a, b)$$ and a nonzero function $$g$$ on $$(a, b)$$ satisfying the mistaken product rule $$(fg)' = f'g'$$ on $$(a, b)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Determine, with proof, all real numbers $$x$$ for which $$\sum_{n=1}^\infty \left(\frac{1}{n} \csc \frac{1}{n} - 1\right)^x$$ converges.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.**
1. If every point of the plane is colored with one of three colors, must there exist two points of the same color at distance $$1$$?
2. What if "three" is replaced by "nine"?
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Prove that there is a unique function $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ such that $$f(f(x)) = 6x - f(x)$$ and $$f(x) > 0$$ for all $$x > 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** If a linear transformation $$A$$ on an $$n$$-dimensional vector space has $$n + 1$$ eigenvectors such that any $$n$$ of them are linearly independent, must $$A$$ be a scalar multiple of the identity? Prove your answer.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Show that every composite positive integer $$ab$$ ($$a, b \geq 2$$) can be written as $$xy + xz + yz + 1$$ for positive integers $$x, y, z$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Prove or disprove: if $$x, y \in \mathbb{R}$$ satisfy $$y \geq 0$$ and $$y(y + 1) \leq (x + 1)^2$$, then $$y(y - 1) \leq x^2$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** For each integer $$n \geq 1$$, let $$r_n = \min\{\lvert c - d\sqrt{3} \rvert : c, d \in \mathbb{Z}_{\geq 0},\, c + d = n\}$$. Find, with proof, the least positive real number $$g$$ such that $$r_n \leq g$$ for all $$n \geq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Prove that if $$\sum_{n=1}^\infty a_n$$ is a convergent series of positive reals, then so is $$\sum_{n=1}^\infty a_n^{n/(n+1)}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** For $$n \geq 1$$, let $$M_n$$ be the $$(2n + 1) \times (2n + 1)$$ skew-symmetric matrix whose first $$n$$ subdiagonals below the main diagonal have entries $$1$$ and whose remaining entries below the main diagonal are $$-1$$. Find, with proof, the rank of $$M_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Prove that there exist infinitely many ordered pairs $$(a, b)$$ of integers such that for every positive integer $$t$$, $$at + b$$ is a triangular number if and only if $$t$$ is a triangular number.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** Area **$$6$$**. By symmetry across both axes, the first-quadrant portion $$0 \leq y \leq 1, 0 \leq x \leq y + 1$$ is a right trapezoid of bases $$1, 2$$ and height $$1$$ (area $$\frac{3}{2}$$), so total area is $$4 \cdot \frac{3}{2} = 6$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** **Yes.** Substituting $$f(x) = e^{x^2}$$ into $$f'g + fg' = f'g'$$ gives $$(2x - 1)g' = 2xg \implies \frac{g'}{g} = 1 + \frac{1}{2x - 1}$$. Integrating on $$\left(\frac{1}{2}, \infty\right)$$ gives the nonzero solution $$g(x) = C e^x \sqrt{2x - 1}$$ ($$C \neq 0$$).
</div>

<div class="textbook-solution" markdown="1">
**A3.** Converges iff **$$x > \frac{1}{2}$$**. As $$n \to \infty$$, $$\frac{1}{n} \csc \frac{1}{n} - 1 = \frac{1}{6n^2} + O(n^{-4})$$, so the general term is asymptotic to $$6^{-x} n^{-2x}$$, which converges iff $$2x > 1 \iff x > \frac{1}{2}$$.
</div>

<div class="textbook-solution" markdown="1">
**A4.**
1. **Yes.** The 7-vertex Moser spindle unit-distance graph has chromatic number $$4$$, so every 3-coloring contains a monochromatic unit segment.
2. **No.** Tile the plane with squares of side $$0.6 < \frac{1}{\sqrt{2}}$$ and color them periodically in $$3 \times 3$$ blocks using $$9$$ colors. Points in the same square have distance $$< 1$$, while distinct squares of the same color are at least $$1.2 > 1$$ apart.
</div>

<div class="textbook-solution" markdown="1">
**A5.** The unique solution is **$$f(x) = 2x$$**. For any $$x > 0$$, the orbit $$a_0 = x, a_{k+1} = f(a_k) > 0$$ satisfies $$a_{k+2} + a_{k+1} - 6 a_k = 0$$, hence $$a_k = c_1 2^k + c_2 (-3)^k$$. If $$c_2 \neq 0$$, $$a_k$$ would eventually become negative for large $$k$$ of the appropriate parity. Thus $$c_2 = 0$$, giving $$a_k = x \cdot 2^k$$ and $$f(x) = a_1 = 2x$$.
</div>

<div class="textbook-solution" markdown="1">
**A6.** **Yes.** Let $$v_1, \dots, v_{n+1}$$ be the eigenvectors with eigenvalues $$\lambda_1, \dots, \lambda_{n+1}$$. Expanding $$v_{n+1} = \sum_{i=1}^n c_i v_i$$ in the basis $$\{v_1, \dots, v_n\}$$, every $$c_i \neq 0$$ (otherwise some $$n$$ eigenvectors would be dependent). Applying $$A$$ gives $$\sum_{i=1}^n (\lambda_i - \lambda_{n+1}) c_i v_i = 0 \implies \lambda_i = \lambda_{n+1}$$ for all $$i$$, so $$A = \lambda_{n+1} I$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** For $$a, b \geq 2$$, take $$x = a - 1, y = b - 1, z = 1$$ (all positive integers); then $$xy + xz + yz + 1 = (a - 1)(b - 1) + (a - 1) + (b - 1) + 1 = ab$$.
</div>

<div class="textbook-solution" markdown="1">
**B2.** **True.** If $$0 \leq y \leq 1$$, then $$y(y - 1) \leq 0 \leq x^2$$. For $$y > 1$$: if $$x \geq 0$$, then $$x \geq \sqrt{y^2 + y} - 1 \geq \sqrt{y^2 - y}$$ (since squaring reduces to $$4y^2 + 4y + 1 \geq 4y^2 + 4y$$); if $$x < 0$$, then $$(-x - 1)^2 \geq y(y + 1) > 2 \implies -x > 1 + \sqrt{y^2 + y} > \sqrt{y^2 - y}$$. In both cases $$x^2 \geq y(y - 1)$$.
</div>

<div class="textbook-solution" markdown="1">
**B3.** **$$g = \frac{1 + \sqrt{3}}{2}$$**. Since $$c - d\sqrt{3} = n - (1 + \sqrt{3})d$$ steps from $$n$$ down to $$-n\sqrt{3}$$ in increments of $$1 + \sqrt{3}$$, some integer $$d \in [0, n]$$ lands within half a step of $$0$$, so $$r_n \leq \frac{1 + \sqrt{3}}{2}$$. By irrationality of $$\frac{1}{1 + \sqrt{3}}$$, fractional parts of $$\frac{n}{1 + \sqrt{3}}$$ are dense in $$[0, 1]$$ and approach $$\frac{1}{2}$$, so $$\sup_n r_n = \frac{1 + \sqrt{3}}{2}$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** For each $$n \geq 1$$, if $$a_n \leq 2^{-(n + 1)}$$ then $$a_n^{n/(n+1)} \leq 2^{-n}$$, while if $$a_n > 2^{-(n + 1)}$$ then $$a_n^{n/(n+1)} = a_n \cdot a_n^{-1/(n+1)} < 2 a_n$$. Hence $$a_n^{n/(n+1)} \leq 2 a_n + 2^{-n}$$ for all $$n$$, and comparison yields convergence.
</div>

<div class="textbook-solution" markdown="1">
**B5.** Rank is **$$2n$$**. Any odd-order skew-symmetric matrix has determinant $$0$$, so $$\operatorname{rank}(M_n) \leq 2n$$. Deleting the last row and column leaves a $$2n \times 2n$$ submatrix $$A$$ satisfying $$A \equiv J_{2n} - I_{2n} \pmod{2}$$, whose determinant is $$(2n - 1)(-1)^{2n-1} \equiv 1 \pmod{2}$$, hence nonzero. Thus $$\operatorname{rank}(M_n) = 2n$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** A nonnegative integer $$t$$ is triangular iff $$8t + 1$$ is an odd square. For any integer $$k \geq 1$$, set $$a = (2k + 1)^2$$ and $$b = \frac{k(k + 1)}{2}$$; then $$8(at + b) + 1 = (2k + 1)^2(8t + 1)$$, which is an odd square iff $$8t + 1$$ is an odd square. This yields infinitely many pairs $$(a, b)$$.
</div>

</article>

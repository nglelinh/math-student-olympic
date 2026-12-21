---
layout: page
title: "The 52nd Putnam Competition (1991) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1991/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1991</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 52nd Edition (7 Dec 1991) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 52nd Putnam Competition (Saturday, December 7, 1991) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA) via [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/); concise solutions are written and verified independently.

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** A $$2 \times 3$$ rectangle with vertices $$(0, 0), (2, 0), (0, 3), (2, 3)$$ rotates $$90^\circ$$ clockwise successively about $$(2, 0), (5, 0), (7, 0)$$, and $$(10, 0)$$. Find the area above the $$x$$-axis and below the curve traced by the point initially at $$(1, 1)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$\mathbf{A}$$ and $$\mathbf{B}$$ be distinct $$n \times n$$ real matrices with $$\mathbf{A}^3 = \mathbf{B}^3$$ and $$\mathbf{A}^2 \mathbf{B} = \mathbf{B}^2 \mathbf{A}$$. Can $$\mathbf{A}^2 + \mathbf{B}^2$$ be invertible?
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Find all real polynomials $$p(x)$$ of degree $$n \geq 2$$ having real roots $$r_1 < \cdots < r_n$$ such that $$p'\left(\frac{r_i + r_{i+1}}{2}\right) = 0$$ for all $$1 \leq i \leq n - 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Does there exist an infinite sequence of closed discs $$D_1, D_2, \dots$$ in the plane whose centers have no finite limit point, whose total area is finite, and such that every line in the plane intersects at least one $$D_i$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Find the maximum value of $$\int_0^y \sqrt{x^4 + (y - y^2)^2}\,dx$$ for $$0 \leq y \leq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$A(n)$$ count sums $$a_1 + \cdots + a_r = n$$ of positive integers with $$a_i > a_{i+1} + a_{i+2}$$ ($$i \leq r - 2$$) and $$a_{r-1} > a_r$$. Let $$B(n)$$ count sums $$b_1 + \cdots + b_s = n$$ with $$b_1 \geq \cdots \geq b_s$$ drawn from $$g_1 = 1, g_2 = 2, g_j = g_{j-1} + g_{j-2} + 1$$ such that every $$g_1, \dots, g_k$$ appears at least once when $$b_1 = g_k$$. Prove that $$A(n) = B(n)$$ for all $$n \geq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$S(n) = n - \lfloor \sqrt{n} \rfloor^2$$, $$a_0 = A$$, and $$a_{k+1} = a_k + S(a_k)$$. For which positive integers $$A$$ is $$(a_k)$$ eventually constant?
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Let $$f, g: \mathbb{R} \to \mathbb{R}$$ be non-constant differentiable functions with $$f(x + y) = f(x)f(y) - g(x)g(y)$$, $$g(x + y) = f(x)g(y) + g(x)f(y)$$, and $$f'(0) = 0$$. Prove that $$(f(x))^2 + (g(x))^2 = 1$$ for all $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Does there exist $$L \in \mathbb{R}$$ such that every $$m \times n$$ rectangle with integers $$m, n > L$$ can be tiled by $$4 \times 6$$ and $$5 \times 7$$ rectangles?
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** For any odd prime $$p$$, prove that $$\sum_{j=0}^p \binom{p}{j} \binom{p + j}{j} \equiv 2^p + 1 \pmod{p^2}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** For an odd prime $$p$$, find the size of $$\{x^2 : x \in \mathbb{Z}_p\} \cap \{y^2 + 1 : y \in \mathbb{Z}_p\}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Given $$a, b > 0$$, find the largest $$c$$ such that
$$a^x b^{1 - x} \leq a \frac{\sinh(ux)}{\sinh u} + b \frac{\sinh(u(1 - x))}{\sinh u}$$
for all $$0 < \lvert u \rvert \leq c$$ and all $$0 < x < 1$$.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** The point traces four $$90^\circ$$ circular arcs of radii $$\sqrt{2}, \sqrt{5}, \sqrt{5}, \sqrt{2}$$ between $$(1,1), (3,1), (6,2), (9,1), (11,1)$$. Summing each quarter-circle plus its two flanking right triangles gives $$\left(\frac{\pi}{2} + 1\right) + \left(\frac{5\pi}{4} + 2\right) + \left(\frac{5\pi}{4} + 2\right) + \left(\frac{\pi}{2} + 1\right) = \frac{7\pi}{2} + 6$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** **No.** Expanding gives $$(\mathbf{A}^2 + \mathbf{B}^2)(\mathbf{A} - \mathbf{B}) = \mathbf{A}^3 - \mathbf{A}^2 \mathbf{B} + \mathbf{B}^2 \mathbf{A} - \mathbf{B}^3 = \mathbf{0}$$. Since $$\mathbf{A} \neq \mathbf{B}$$, $$\mathbf{A}^2 + \mathbf{B}^2$$ must be singular.
</div>

<div class="textbook-solution" markdown="1">
**A3.** Only **quadratics with two distinct real roots**, $$p(x) = c(x - r_1)(x - r_2)$$. For $$n \geq 3$$, at $$m_1 = \frac{r_1 + r_2}{2}$$ the first two terms of $$\frac{p'(m_1)}{p(m_1)} = \sum_{j=1}^n \frac{1}{m_1 - r_j}$$ cancel while every remaining term ($$j \geq 3$$) is strictly negative, contradicting $$p'(m_1) = 0$$.
</div>

<div class="textbook-solution" markdown="1">
**A4.** **Yes.** Place small discs of rapidly shrinking radii $$r_k$$ densely along concentric circles of rapidly growing radii $$R_k$$ (so every line meeting the ball of radius $$k$$ hits some disc on circle $$k$$ while $$\sum N_k r_k^2 < \infty$$, since the number of discs needed scales as $$R_k / r_k$$ while total area scales as $$R_k r_k$$).
</div>

<div class="textbook-solution" markdown="1">
**A5.** The maximum value is **$$\frac{1}{3}$$**, attained at $$y = 1$$. Bounding the integrand carefully on $$[0, y]$$ (splitting at $$x = \sqrt{y - y^2}$$ or comparing against the $$y = 1$$ integral $$\int_0^1 x^2\,dx = \frac{1}{3}$$) shows $$\int_0^y \sqrt{x^4 + (y - y^2)^2}\,dx \leq \frac{1}{3}$$ for all $$0 \leq y \leq 1$$.
</div>

<div class="textbook-solution" markdown="1">
**A6.** Set $$c_r = a_r$$, $$c_{r-1} = a_{r-1} - a_r \geq 1$$, and $$c_i = a_i - a_{i+1} - a_{i+2} \geq 1$$. Unrolling the recurrence yields $$n = \sum_{j=1}^r c_j g_{r + 1 - j}$$, where each $$g_1, \dots, g_r$$ occurs $$c_{r + 1 - j} \geq 1$$ times, giving an explicit bijection proving $$A(n) = B(n)$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** Precisely the **perfect squares** $$A = m^2$$. If $$a_k = m_k^2 + r_k$$ with $$0 < r_k \leq 2m_k$$, then $$a_{k+1} = m_k^2 + 2r_k$$ leaves remainder $$2r_k$$ (if $$r_k \leq m_k$$) or $$2r_k - 2m_k - 1$$ (odd, hence nonzero, if $$r_k > m_k$$). Thus a non-square never reaches a square.
</div>

<div class="textbook-solution" markdown="1">
**B2.** Set $$h(x) = f(x) + i g(x)$$. Then $$h(x + y) = h(x) h(y)$$ and $$h \not\equiv 0$$, so $$h(0) = 1$$ and $$h'(x) = h'(0) h(x)$$. Since $$f'(0) = 0$$, $$h'(0) = i g'(0)$$ is purely imaginary, giving $$h(x) = e^{i g'(0) x}$$ and $$(f(x))^2 + (g(x))^2 = \lvert h(x) \rvert^2 = 1$$.
</div>

<div class="textbook-solution" markdown="1">
**B3.** **Yes.** Combining $$4 \times 6$$ and $$5 \times 7$$ tiles (in both orientations) builds larger rectangular modules with coprime dimensions along both axes, so by the Frobenius coin theorem in two dimensions, every sufficiently large $$m \times n$$ rectangle can be tiled.
</div>

<div class="textbook-solution" markdown="1">
**B4.** For $$1 \leq j \leq p - 1$$, $$p \mid \binom{p}{j}$$ and $$\binom{p + j}{j} \equiv 1 \pmod{p}$$, so $$\binom{p}{j}\binom{p + j}{j} \equiv \binom{p}{j} \pmod{p^2}$$. Adding $$j = 0$$ (term $$1$$) and $$j = p$$ ($$\binom{2p}{p} \equiv 2 \pmod{p^2}$$) yields $$1 + (2^p - 2) + 2 = 2^p + 1 \pmod{p^2}$$.
</div>

<div class="textbook-solution" markdown="1">
**B5.** The count is $$\left\lfloor \frac{p + 3}{4} \right\rfloor$$. The equation $$x^2 - y^2 = 1$$ has $$p - 1$$ solutions $$(x, y) \in \mathbb{Z}_p^2$$ (parametrized by $$x - y = u \in \mathbb{Z}_p^*$$). Each nonzero $$x^2 \neq 1$$ arises from $$4$$ pairs $$(\pm x, \pm y)$$, $$x^2 = 1$$ from $$2$$ pairs $$(\pm 1, 0)$$, and $$x^2 = 0$$ from $$2$$ pairs iff $$p \equiv 1 \pmod{4}$$, giving $$\lfloor (p + 3)/4 \rfloor$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** The largest value is $$c = \left\lvert \ln\frac{a}{b} \right\rvert$$. For $$r = \ln(a/b) > 0$$, direct substitution at $$u = r$$ gives exact equality $$a \frac{\sinh(rx)}{\sinh r} + b \frac{\sinh(r(1 - x))}{\sinh r} = a^x b^{1 - x}$$ for all $$x \in (0, 1)$$. Because $$u \mapsto \frac{\sinh(ux)}{\sinh u}$$ is strictly decreasing on $$(0, \infty)$$, the inequality holds for all $$0 < \lvert u \rvert \leq r$$ and fails for $$\lvert u \rvert > r$$.
</div>

</article>

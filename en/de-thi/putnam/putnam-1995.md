---
layout: page
title: "The 56th Putnam Competition (1995) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1995/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1995</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 56th Edition (2 Dec 1995) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 56th Putnam Competition (Saturday, December 2, 1995) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Let $$S$$ be a set of real numbers closed under multiplication, and let $$T$$ and $$U$$ be disjoint subsets with $$T \cup U = S$$. Given that the product of any three (not necessarily distinct) elements of $$T$$ lies in $$T$$ and the product of any three elements of $$U$$ lies in $$U$$, show that at least one of $$T, U$$ is closed under multiplication.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** For what pairs $$(a, b)$$ of positive real numbers does the improper integral
$$\int_b^\infty \left(\sqrt{\sqrt{x + a} - \sqrt{x}} - \sqrt{\sqrt{x} - \sqrt{x - b}}\right) dx$$
converge?
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** The number $$d_1 d_2 \dots d_9$$ has nine decimal digits. The number $$e_1 e_2 \dots e_9$$ has the property that replacing any single digit $$d_i$$ in $$d_1 \dots d_9$$ by $$e_i$$ yields a multiple of $$7$$. The number $$f_1 f_2 \dots f_9$$ is related to $$e_1 \dots e_9$$ in the same way. Show that $$7 \mid (d_i - f_i)$$ for each $$1 \leq i \leq 9$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** A necklace of $$n$$ beads is labeled with integers summing to $$n - 1$$. Prove that the necklace can be cut into a string $$x_1, x_2, \dots, x_n$$ satisfying
$$\sum_{i=1}^k x_i \leq k - 1 \quad \text{for } k = 1, 2, \dots, n.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$x_1, \dots, x_n$$ be differentiable real-valued functions satisfying
$$\frac{dx_i}{dt} = \sum_{j=1}^n a_{ij} x_j \quad (i = 1, \dots, n)$$
for constants $$a_{ij} > 0$$. Suppose $$x_i(t) \to 0$$ as $$t \to \infty$$ for all $$i$$. Are $$x_1, \dots, x_n$$ necessarily linearly dependent?
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Each of $$n$$ people writes $$1, 2, 3$$ in uniformly random, independent order in one column of a $$3 \times n$$ matrix. Sort the row sums as $$a \leq b \leq c$$. Show that for some $$n \geq 1995$$, the event $$(b = a + 1 \text{ and } c = a + 2)$$ is at least four times as likely as $$a = b = c$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** For a partition $$\pi$$ of $$\{1, 2, \dots, 9\}$$, let $$\pi(x)$$ be the size of the part containing $$x$$. Prove that for any two partitions $$\pi$$ and $$\pi'$$, there exist distinct $$x, y \in \{1, \dots, 9\}$$ with $$\pi(x) = \pi(y)$$ and $$\pi'(x) = \pi'(y)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** An ellipse with semi-axes $$a$$ and $$b$$ rolls without slipping along $$y = c \sin(x/a)$$. How are $$a, b, c$$ related if the ellipse completes one revolution as it traverses one period of the curve?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** To each $$n^2$$-digit positive integer (nonzero leading digit), associate the determinant of the $$n \times n$$ matrix formed by writing its digits row by row. Find, as a function of $$n$$, the sum of all such determinants.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Evaluate
$$\sqrt[8]{2207 - \frac{1}{2207 - \frac{1}{2207 - \cdots}}}$$
in the form $$\frac{a + b\sqrt{c}}{d}$$ with integers $$a, b, c, d$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** A game begins with four heaps of $$3, 4, 5, 6$$ beans. Players alternate moves: (a) remove $$1$$ bean from a heap leaving at least $$2$$ beans, or (b) remove an entire heap of $$2$$ or $$3$$ beans. The player taking the last heap wins. Should you move first or second, and what is a winning strategy?
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** For $$\alpha > 0$$, define $$S(\alpha) = \{\lfloor n\alpha \rfloor : n = 1, 2, 3, \dots\}$$. Prove that $$\mathbb{Z}^+$$ cannot be written as the disjoint union of three sets $$S(\alpha), S(\beta), S(\gamma)$$.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** If neither is closed, pick $$t_1, t_2 \in T$$ with $$t_1 t_2 \in U$$ and $$u_1, u_2 \in U$$ with $$u_1 u_2 \in T$$. Then $$(t_1 t_2) u_1 u_2 \in U$$ while $$t_1 t_2 (u_1 u_2) \in T$$, contradicting $$T \cap U = \emptyset$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** Expanding as $$x \to \infty$$ gives $$\sqrt{\sqrt{x + a} - \sqrt{x}} = \sqrt{\frac{a}{2}} x^{-1/4}\bigl(1 - \frac{a}{8x} + O(x^{-2})\bigr)$$ and $$\sqrt{\sqrt{x} - \sqrt{x - b}} = \sqrt{\frac{b}{2}} x^{-1/4}\bigl(1 + \frac{b}{8x} + O(x^{-2})\bigr)$$. The integrand decays as $$O(x^{-5/4})$$ (convergent) if $$a = b$$, and as $$\Theta(x^{-1/4})$$ (divergent) if $$a \neq b$$. Thus it converges iff $$a = b$$.
</div>

<div class="textbook-solution" markdown="1">
**A3.** Let $$D, E$$ be $$d_1 \dots d_9$$ and $$e_1 \dots e_9$$. We are given $$(e_i - d_i)10^{9-i} + D \equiv 0$$ and $$(f_i - e_i)10^{9-i} + E \equiv 0 \pmod{7}$$. Summing the first congruence over $$i = 1, \dots, 9$$ gives $$(E - D) + 9D \equiv 0 \implies E + D \equiv 0 \pmod{7}$$. Adding the two congruences for a fixed $$i$$ then gives $$(f_i - d_i)10^{9-i} \equiv 0 \pmod{7}$$, so $$7 \mid (d_i - f_i)$$.
</div>

<div class="textbook-solution" markdown="1">
**A4.** Define $$s_k = (x_1 + \cdots + x_k) - k\frac{n - 1}{n}$$, so $$s_0 = s_n = 0$$. Cut the necklace right after an index $$m$$ maximizing $$s_m$$; in the resulting string every prefix satisfies $$x_1 + \cdots + x_k \leq k\frac{n - 1}{n} < k$$, and integrality gives $$\sum_{i=1}^k x_i \leq k - 1$$ for all $$k = 1, \dots, n$$.
</div>

<div class="textbook-solution" markdown="1">
**A5.** **Yes.** Since $$\operatorname{tr}(A) = \sum a_{ii} > 0$$, $$A$$ has at least one eigenvalue with positive real part, whose corresponding solution does not decay to $$0$$. Thus any solution with $$x(t) \to 0$$ lies in a proper invariant subspace of dimension $$< n$$, so there is a nonzero constant vector $$w$$ with $$w \cdot x(t) = 0$$ for all $$t$$.
</div>

<div class="textbook-solution" markdown="1">
**A6.** Model the row-sum deviations from $$2n$$ as a symmetric random walk on the hexagonal lattice (six permutations of $$(1, 0, -1)$$). Writing the probabilities via Fourier inversion of the characteristic function shows that the ratio of the probability of the $$6$$ permutations of $$(-1, 0, 1)$$ to that of $$(0, 0, 0)$$ tends to $$6 > 4$$ as $$n \to \infty$$, so the bound holds for sufficiently large $$n \geq 1995$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** Any partition $$\pi$$ of a $$9$$-element set has at most $$3$$ distinct part sizes (as $$1 + 2 + 3 + 4 = 10 > 9$$). If all $$9$$ pairs $$(\pi(x), \pi'(x))$$ were distinct, each of the $$3$$ part sizes of $$\pi$$ would occur for exactly $$3$$ elements, forcing $$3$$ distinct positive divisors of $$3$$—impossible.
</div>

<div class="textbook-solution" markdown="1">
**B2.** Rolling without slipping equates the ellipse's perimeter to one period's arc length: $$\int_0^{2\pi} \sqrt{a^2 \sin^2\theta + b^2 \cos^2\theta}\,d\theta = \int_0^{2\pi a} \sqrt{1 + \frac{c^2}{a^2}\cos^2(x/a)}\,dx$$. Substituting $$\theta = x/a$$ on the right turns it into $$\int_0^{2\pi} \sqrt{a^2 \sin^2\theta + (a^2 + c^2)\cos^2\theta}\,d\theta$$. Strict monotonicity in $$b > 0$$ yields $$b^2 = a^2 + c^2$$.
</div>

<div class="textbook-solution" markdown="1">
**B3.** For $$n = 1$$ the sum is $$45$$. For $$n \geq 3$$, swapping rows $$2$$ and $$3$$ negates the determinant while preserving the set of matrices, so the sum is $$0$$. For $$n = 2$$, by multilinearity the sum equals the determinant of the matrix whose rows are the sums of all valid first rows $$(450, 405)$$ and second rows $$(450, 450)$$, giving $$450 \cdot 450 - 450 \cdot 405 = 20250$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** The continued fraction limit $$L$$ is the larger root of $$L^2 - 2207L + 1 = 0$$. Taking successive positive square roots maps $$x^2 - bx + 1 = 0$$ to $$x^2 - \sqrt{b + 2}\,x + 1 = 0$$: $$2207 \to 47 \to 7 \to 3$$. Hence $$L^{1/8}$$ is the larger root of $$x^2 - 3x + 1 = 0$$, which is $$\frac{3 + \sqrt{5}}{2}$$.
</div>

<div class="textbook-solution" markdown="1">
**B5.** **Move first.** Computing single-heap Sprague–Grundy nim-values gives $$g(0) = 0, g(2) = 1, g(3) = 2, g(4) = 0, g(5) = 1, g(6) = 0$$. The initial nim-sum is $$2 \oplus 0 \oplus 1 \oplus 0 = 3 \neq 0$$. Remove $$1$$ bean from the heap of $$3$$ (leaving $$2$$, nim-value $$1$$) to reach nim-sum $$0$$, and thereafter always restore nim-sum $$0$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Density forces $$\frac{1}{\alpha} + \frac{1}{\beta} + \frac{1}{\gamma} = 1$$. At most one of $$\alpha, \beta, \gamma$$ can be rational, and analyzing the generating functions $$\sum_{m \in S(\alpha)} z^m$$ (or applying Graham's/Fraenkel's theorem via the fractional-part distribution of $$n/\alpha$$) shows that three Beatty sequences cannot partition $$\mathbb{Z}^+$$ without overlap or gaps.
</div>

</article>

---
layout: page
title: "The 47th Putnam Competition (1986) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1986/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1986</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 47th Edition (6 Dec 1986) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 47th Putnam Competition (Saturday, December 6, 1986) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA) via [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/); concise solutions are written and verified independently.

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Find, with explanation, the maximum value of $$f(x) = x^3 - 3x$$ over all real $$x$$ satisfying $$x^4 + 36 \leq 13x^2$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** What is the units digit of $$\left\lfloor \frac{10^{20000}}{10^{100} + 3} \right\rfloor$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Evaluate $$\sum_{n=0}^\infty \operatorname{arccot}(n^2 + n + 1)$$, where $$\operatorname{arccot} t \in (0, \pi/2]$$ for $$t \geq 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$f(n)$$ be the number of $$n \times n$$ matrices with entries in $$\{-1, 0, 1\}$$ such that every transversal (one entry per row and column) has the same sum. Determine with proof a formula $$f(n) = a_1 b_1^n + a_2 b_2^n + a_3 b_3^n + a_4$$ with rational $$a_i, b_i$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$f_1, \dots, f_n \in C^2(\mathbb{R}^n)$$ satisfy $$\frac{\partial f_i}{\partial x_j} - \frac{\partial f_j}{\partial x_i} = c_{ij}$$ (constants) for all $$i, j$$. Prove that there exists $$g$$ on $$\mathbb{R}^n$$ such that $$f_i + \frac{\partial g}{\partial x_i}$$ is affine-linear for all $$i$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$a_1, \dots, a_n \in \mathbb{R}$$ and distinct positive integers $$b_1, \dots, b_n$$ satisfy $$(1 - x)^n f(x) = 1 + \sum_{i=1}^n a_i x^{b_i}$$ for a polynomial $$f(x)$$. Find a simple closed-form expression for $$f(1)$$ in terms of $$b_1, \dots, b_n$$ and $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Inscribe a rectangle of base $$b$$ and height $$h$$ in a unit circle, and inscribe an isosceles triangle on top of one base of the rectangle in the cut-off circular segment. For what $$h$$ do they have the same area?
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Prove that there are only finitely many possibilities for $$T = (x - y, y - z, z - x)$$ over all $$x, y, z \in \mathbb{C}$$ satisfying $$x(x - 1) + 2yz = y(y - 1) + 2zx = z(z - 1) + 2xy$$, and list all such $$T$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$p$$ be prime, $$n \geq 1$$, and $$f, g, h, r, s \in \mathbb{Z}[x]$$ satisfy $$rf + sg \equiv 1 \pmod{p}$$ and $$fg \equiv h \pmod{p}$$. Prove that there exist $$F, G \in \mathbb{Z}[x]$$ with $$F \equiv f \pmod{p}$$, $$G \equiv g \pmod{p}$$, and $$FG \equiv h \pmod{p^n}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** For $$r > 0$$, let $$G(r) = \min_{m, n \in \mathbb{Z}} \bigl\lvert r - \sqrt{m^2 + 2n^2} \bigr\rvert$$. Prove or disprove that $$\lim_{r \to \infty} G(r) = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$f(x, y, z) = x^2 + y^2 + z^2 + xyz$$. Prove or disprove: if real polynomials $$p, q, r$$ satisfy $$f(p, q, r) = f(x, y, z)$$, then $$(p, q, r)$$ must be a permutation of $$(\pm x, \pm y, \pm z)$$ with $$0$$ or $$2$$ minus signs.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$A, B, C, D$$ be $$n \times n$$ matrices over a field $$F$$ such that $$AB^T$$ and $$CD^T$$ are symmetric and $$AD^T - BC^T = I$$. Prove that $$A^T D - C^T B = I$$.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** **$$18$$**. The constraint factors as $$(x^2 - 4)(x^2 - 9) \leq 0$$, i.e., $$x \in [-3, -2] \cup [2, 3]$$. Since $$f'(x) = 3(x^2 - 1) > 0$$ on both intervals, the maximum is $$\max\{f(-2), f(3)\} = \max\{-2, 18\} = 18$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** **$$3$$**. Let $$x = 10^{100}$$, so $$\frac{x^{200}}{x + 3} = Q + \frac{3^{200}}{x + 3}$$ where $$Q = \frac{x^{200} - 3^{200}}{x + 3} = \sum_{k=0}^{199} (-3)^k x^{199 - k} \in \mathbb{Z}$$. Since $$0 < \frac{3^{200}}{10^{100} + 3} < 1$$, the floor equals $$Q$$, whose units digit is $$(-3)^{199} \equiv -27 \equiv 3 \pmod{10}$$.
</div>

<div class="textbook-solution" markdown="1">
**A3.** **$$\frac{\pi}{2}$$**. Since $$\operatorname{arccot}(n^2 + n + 1) = \arctan(n + 1) - \arctan n$$, the series telescopes to $$\lim_{N \to \infty} \arctan(N + 1) - \arctan 0 = \frac{\pi}{2}$$.
</div>

<div class="textbook-solution" markdown="1">
**A4.** **$$f(n) = 4^n + 2 \cdot 3^n - 4 \cdot 2^n + 1$$**. Constant transversal sum holds iff $$A_{ij} = r_i + c_j$$ for integer vectors $$r, c$$. Normalizing uniquely with $$\min_i r_i = 0$$ forces $$\max_i r_i \in \{0, 1, 2\}$$:
- $$\max r_i = 0$$: $$1 \cdot 3^n = 3^n$$ matrices;
- $$\max r_i = 1$$: $$(2^n - 2) \cdot 2^n = 4^n - 2 \cdot 2^n$$ matrices;
- $$\max r_i = 2$$: $$(3^n - 2 \cdot 2^n + 1) \cdot 1$$ matrices.
Summing gives $$f(n) = 4^n + 2 \cdot 3^n - 4 \cdot 2^n + 1$$.
</div>

<div class="textbook-solution" markdown="1">
**A5.** Since $$c_{ji} = -c_{ij}$$, the modified field $$h_i(x) = f_i(x) - \frac{1}{2} \sum_{j=1}^n c_{ij} x_j$$ satisfies $$\frac{\partial h_i}{\partial x_j} = \frac{\partial h_j}{\partial x_i}$$ on simply connected $$\mathbb{R}^n$$. Thus $$h = -\nabla g$$ for some $$g$$, making $$f_i + \frac{\partial g}{\partial x_i} = \frac{1}{2}\sum_{j=1}^n c_{ij} x_j$$ linear.
</div>

<div class="textbook-solution" markdown="1">
**A6.** **$$f(1) = \frac{b_1 b_2 \cdots b_n}{n!}$$**. Applying the commuting operators $$D_k = x \frac{d}{dx} - b_k$$ for $$k = 1, \dots, n$$ annihilates every $$x^{b_k}$$ on the right-hand side, leaving $$(-1)^n b_1 \cdots b_n$$. On the left-hand side, evaluating at $$x = 1$$ kills all terms retaining a factor of $$1 - x$$, leaving $$(-1)^n n!\, f(1)$$. Equating gives $$f(1) = \frac{b_1 \cdots b_n}{n!}$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** **$$h = \frac{2}{5}$$**. The isosceles triangle inscribed in the segment has height $$1 - \frac{h}{2}$$, so equal areas give $$bh = \frac{1}{2} b\left(1 - \frac{h}{2}\right) \implies h = \frac{2}{5}$$.
</div>

<div class="textbook-solution" markdown="1">
**B2.** The $$4$$ triples are **$$(0, 0, 0),\, (1, 0, -1),\, (-1, 1, 0),\, (0, -1, 1)$$**. Writing $$u = x - y, v = y - z, w = z - x$$ ($$u + v + w = 0$$), subtracting pairs of equations gives $$u(u + 2v - 1) = v(v + 2w - 1) = w(w + 2u - 1) = 0$$. They cannot all be nonzero (summing $$u + 2v = v + 2w = w + 2u = 1$$ contradicts $$u + v + w = 0$$), so at least one vanishes, yielding exactly the four listed triples, all realized.
</div>

<div class="textbook-solution" markdown="1">
**B3.** Induct on $$n$$ (Hensel lifting). Given $$F_k G_k \equiv h \pmod{p^k}$$ with $$F_k \equiv f, G_k \equiv g \pmod{p}$$, write $$h - F_k G_k = p^k q$$ and set $$F_{k+1} = F_k + p^k s q$$, $$G_{k+1} = G_k + p^k r q$$. Then $$F_{k+1} G_{k+1} \equiv F_k G_k + p^k q(rf + sg) \equiv h \pmod{p^{k+1}}$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** **True.** For $$r \geq 1$$, set $$m = \lfloor r \rfloor$$, $$\delta = r - m \in [0, 1)$$, and $$n = \lfloor \sqrt{m\delta} \rfloor$$. Then $$\bigl\lvert r^2 - (m^2 + 2n^2) \bigr\rvert = O(\sqrt{r})$$, so dividing by $$r + \sqrt{m^2 + 2n^2} \geq r$$ gives $$G(r) = O(r^{-1/2}) \to 0$$.
</div>

<div class="textbook-solution" markdown="1">
**B5.** **False.** Counterexample: $$(p, q, r) = (x, y, -z - xy)$$, which satisfies $$f(x, y, -z - xy) = f(x, y, z)$$ by Vieta involution.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Setting $$M = \begin{pmatrix} A & B \\ C & D \end{pmatrix}$$ and $$J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix}$$, the hypotheses state $$M J M^T = J$$. Hence $$M$$ is invertible with $$M^{-1} = -J M^T J$$, so $$M^{-1} M = I \implies M^T J M = J$$, whose $$(1, 2)$$ block is $$A^T D - C^T B = I$$.
</div>

</article>

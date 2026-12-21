---
layout: page
title: "The 53rd Putnam Competition (1992) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1992/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1992</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 53rd Edition (5 Dec 1992) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 53rd Putnam Competition (Saturday, December 5, 1992) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA) via [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/); concise solutions are written and verified independently.

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Prove that $$f(n) = 1 - n$$ is the only integer-valued function on $$\mathbb{Z}$$ satisfying: (i) $$f(f(n)) = n$$; (ii) $$f(f(n + 2) + 2) = n$$; (iii) $$f(0) = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$C(\alpha)$$ be the coefficient of $$x^{1992}$$ in the power series of $$(1 + x)^\alpha$$. Evaluate
$$\int_0^1 \left(C(-y - 1) \sum_{k=1}^{1992} \frac{1}{y + k}\right) dy.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** For a given positive integer $$m$$, find all triples $$(n, x, y)$$ of positive integers with $$\gcd(n, m) = 1$$ satisfying $$(x^2 + y^2)^m = (xy)^n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$f: \mathbb{R} \to \mathbb{R}$$ be infinitely differentiable with $$f(1/n) = \frac{n^2}{n^2 + 1}$$ for all $$n = 1, 2, 3, \dots$$ Compute $$f^{(k)}(0)$$ for all $$k \geq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$a_n = 0$$ or $$1$$ according as the binary representation of $$n$$ has an even or odd number of $$1$$'s. Show there do not exist positive integers $$k, m$$ with $$a_{k + j} = a_{k + m + j} = a_{k + 2m + j}$$ for all $$0 \leq j \leq m - 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Four points are chosen independently and uniformly on a sphere. What is the probability that the center of the sphere lies inside their tetrahedron?
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$S$$ be a set of $$n \geq 2$$ distinct reals and $$A_S$$ the set of averages of pairs of distinct elements of $$S$$. Find the minimum possible size of $$A_S$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Let $$Q(n, k)$$ be the coefficient of $$x^k$$ in $$(1 + x + x^2 + x^3)^n$$. Prove that $$Q(n, k) = \sum_{j=0}^k \binom{n}{j} \binom{n}{k - 2j}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Define $$a_0(x, y) = x$$ and $$a_{n+1}(x, y) = \frac{(a_n(x, y))^2 + y^2}{2}$$. Find the area of $$\{(x, y) : (a_n(x, y))_{n \geq 0} \text{ converges}\}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$p(x)$$ be a nonzero polynomial of degree $$< 1992$$ coprime to $$x^3 - x$$. Writing $$\frac{d^{1992}}{dx^{1992}}\left(\frac{p(x)}{x^3 - x}\right) = \frac{f(x)}{g(x)}$$ for polynomials $$f, g$$, find the smallest possible degree of $$f(x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$D_n$$ be the $$(n - 1) \times (n - 1)$$ determinant with diagonal entries $$3, 4, \dots, n + 1$$ and all off-diagonal entries $$1$$. Is $$\left\{\frac{D_n}{n!}\right\}_{n \geq 2}$$ bounded?
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$\mathcal{M}$$ be a set of real $$n \times n$$ matrices with: (i) $$I \in \mathcal{M}$$; (ii) for $$A, B \in \mathcal{M}$$, exactly one of $$AB, -AB$$ is in $$\mathcal{M}$$; (iii) $$AB = \pm BA$$ for all $$A, B \in \mathcal{M}$$; (iv) for every $$A \in \mathcal{M} \setminus \{I\}$$, some $$B \in \mathcal{M}$$ has $$AB = -BA$$. Prove that $$\lvert \mathcal{M} \rvert \leq n^2$$.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** Applying $$f$$ to (ii) and using (i) gives $$f(n + 2) = f(n) - 2$$ for all $$n$$. Since $$f(0) = 1$$ and $$f(1) = f(f(0)) = 0$$, induction on even and odd integers forces $$f(n) = 1 - n$$ for all $$n \in \mathbb{Z}$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** Since $$C(-y - 1) = \frac{1}{1992!}\prod_{k=1}^{1992} (y + k)$$, the integrand is precisely $$\frac{d}{dy} C(-y - 1)$$. Thus the integral equals $$C(-2) - C(-1) = \frac{1993! - 1992!}{1992!} = 1992$$.
</div>

<div class="textbook-solution" markdown="1">
**A3.** Writing $$x = du, y = dv$$ with $$\gcd(u, v) = 1$$ gives $$d^{2m - 2n}(u^2 + v^2)^m = (uv)^n$$, which forces $$u = v = 1$$ and $$2^m = d^{2(n - m)}$$. Since $$\gcd(m, n) = 1$$, we need $$2(n - m) \mid m$$ and $$\gcd(n - m, m) = 1$$, so $$m$$ must be even, $$n = m + 1$$, and $$x = y = 2^{m/2}$$ (no solutions if $$m$$ is odd).
</div>

<div class="textbook-solution" markdown="1">
**A4.** Putting $$g(x) = f(x) - \frac{1}{1 + x^2}$$, we have $$g(1/n) = 0$$ for all $$n \geq 1$$, so Rolle's theorem gives $$g^{(k)}(0) = 0$$ for all $$k \geq 0$$. Thus $$f^{(k)}(0) = 0$$ for odd $$k$$ and $$(-1)^{k/2} k!$$ for even $$k$$.
</div>

<div class="textbook-solution" markdown="1">
**A5.** Take a minimal counterexample $$m$$. Using $$a_{2n} = a_n$$ and $$a_{2n + 1} = 1 - a_n$$, an even $$m$$ halves to a smaller counterexample, while an odd $$m$$ leads to a parity contradiction on consecutive pairs $$(2r, 2r + 1)$$ (the Thue–Morse sequence is cube-free).
</div>

<div class="textbook-solution" markdown="1">
**A6.** The probability is $$\frac{1}{8}$$. The three great circles through $$P_1, P_2, P_3$$ and their antipodes partition the sphere into $$8$$ spherical triangles, and the origin lies inside $$P_1 P_2 P_3 P_4$$ iff $$P_4$$ lands in the antipodal triangle $$(-P_1)(-P_2)(-P_3)$$, whose expected fractional area is $$\frac{1}{8}$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** The minimum is $$2n - 3$$. Sorting $$x_1 < \cdots < x_n$$ produces at least $$2n - 3$$ distinct averages $$\frac{x_1 + x_2}{2} < \cdots < \frac{x_1 + x_n}{2} < \frac{x_2 + x_n}{2} < \cdots < \frac{x_{n-1} + x_n}{2}$$, with equality for any arithmetic progression.
</div>

<div class="textbook-solution" markdown="1">
**B2.** Factoring $$(1 + x + x^2 + x^3)^n = (1 + x)^n (1 + x^2)^n$$ and equating coefficients of $$x^k$$ immediately gives $$Q(n, k) = \sum_{j=0}^k \binom{n}{j} \binom{n}{k - 2j}$$.
</div>

<div class="textbook-solution" markdown="1">
**B3.** Fixed points of $$t \mapsto \frac{t^2 + y^2}{2}$$ exist iff $$\lvert y \rvert \leq 1$$, at $$1 \pm \sqrt{1 - y^2}$$. The sequence converges iff $$\lvert y \rvert \leq 1$$ and $$\lvert x \rvert \leq 1 + \sqrt{1 - y^2}$$, giving area $$2\int_{-1}^1 \bigl(1 + \sqrt{1 - y^2}\bigr)\,dy = 4 + \pi$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** Partial fractions give $$\frac{p(x)}{x^3 - x} = q(x) + \frac{a}{x} + \frac{b}{x - 1} + \frac{c}{x + 1}$$ with $$a, b, c \neq 0$$. Differentiating $$1992$$ times kills $$q(x)$$ and leaves numerator $$a(x^2 - 1)^{1993} + b x^{1993}(x + 1)^{1993} + c x^{1993}(x - 1)^{1993}$$ (coprime to $$x^3 - x$$). Setting $$a + b + c = 0$$ and $$b = c$$ cancels degrees $$3986$$ and $$3985$$, leaving nonzero $$x^{3984}$$ coefficient $$1992 \cdot 1995\, b$$. Thus the minimum degree is $$3984$$.
</div>

<div class="textbook-solution" markdown="1">
**B5.** **Unbounded.** Writing the matrix as $$D + \mathbf{1}\mathbf{1}^T$$ with $$D = \operatorname{diag}(2, 3, \dots, n)$$ gives $$D_n = n!\left(1 + \frac{1}{2} + \cdots + \frac{1}{n}\right) = n! H_n$$, so $$\frac{D_n}{n!} = H_n \to \infty$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Every $$A \in \mathcal{M} \setminus \{I\}$$ anticommutes with some $$B \in \mathcal{M}$$, forcing $$\operatorname{tr}(A) = 0$$ (and every element of $$\mathcal{M}$$ is invertible). For distinct $$A, C \in \mathcal{M}$$, $$\pm A^{-1} C \in \mathcal{M} \setminus \{I\}$$ has trace $$0$$, whereas $$\operatorname{tr}(A^{-1} A) = n \neq 0$$. Thus $$\mathcal{M}$$ is linearly independent in $$M_n(\mathbb{R})$$, so $$\lvert \mathcal{M} \rvert \leq n^2$$.
</div>

</article>

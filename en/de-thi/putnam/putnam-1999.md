---
layout: page
title: "The 60th Putnam Competition (1999) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1999/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1999</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 60th Edition (4 Dec 1999) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 60th Putnam Competition (Saturday, December 4, 1999) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Find polynomials $$f(x)$$, $$g(x)$$, and $$h(x)$$, if they exist, such that for all $$x$$,
$$\lvert f(x) \rvert - \lvert g(x) \rvert + h(x) = \begin{cases} -1 & \text{if } x < -1, \\ 3x + 2 & \text{if } -1 \leq x \leq 0, \\ -2x + 2 & \text{if } x > 0. \end{cases}$$
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$p(x)$$ be a polynomial that is nonnegative for all real $$x$$. Prove that for some $$k$$, there are polynomials $$f_1(x), \dots, f_k(x)$$ such that $$p(x) = \sum_{j=1}^k (f_j(x))^2$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Consider the power series expansion $$\frac{1}{1 - 2x - x^2} = \sum_{n=0}^\infty a_n x^n$$. Prove that, for each integer $$n \geq 0$$, there is an integer $$m$$ such that $$a_n^2 + a_{n+1}^2 = a_m$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Sum the series
$$\sum_{m=1}^\infty \sum_{n=1}^\infty \frac{m^2 n}{3^m (n 3^m + m 3^n)}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Prove that there is a constant $$C$$ such that, if $$p(x)$$ is a polynomial of degree $$1999$$, then
$$\lvert p(0) \rvert \leq C \int_{-1}^1 \lvert p(x) \rvert \,dx.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** The sequence $$(a_n)_{n \geq 1}$$ is defined by $$a_1 = 1$$, $$a_2 = 2$$, $$a_3 = 24$$, and, for $$n \geq 4$$,
$$a_n = \frac{6a_{n-1}^2 a_{n-3} - 8a_{n-1} a_{n-2}^2}{a_{n-2} a_{n-3}}.$$
Show that, for all $$n$$, $$a_n$$ is an integer multiple of $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Right triangle $$ABC$$ has right angle at $$C$$ and $$\angle BAC = \theta$$; the point $$D$$ is chosen on $$AB$$ so that $$\lvert AC \rvert = \lvert AD \rvert = 1$$; the point $$E$$ is chosen on $$BC$$ so that $$\angle CDE = \theta$$. The perpendicular to $$BC$$ at $$E$$ meets $$AB$$ at $$F$$. Evaluate $$\lim_{\theta \to 0} \lvert EF \rvert$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Let $$P(x)$$ be a polynomial of degree $$n$$ such that $$P(x) = Q(x) P''(x)$$, where $$Q(x)$$ is a quadratic polynomial and $$P''(x)$$ is the second derivative of $$P(x)$$. Show that if $$P(x)$$ has at least two distinct roots then it must have $$n$$ distinct roots.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$A = \{(x, y) : 0 \leq x, y < 1\}$$. For $$(x, y) \in A$$, let
$$S(x, y) = \sum_{\frac{1}{2} \leq \frac{m}{n} \leq 2} x^m y^n,$$
where the sum ranges over all pairs $$(m, n)$$ of positive integers satisfying the indicated inequalities. Evaluate
$$\lim_{(x, y) \to (1, 1),\, (x, y) \in A} (1 - xy^2)(1 - x^2y)\, S(x, y).$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$f$$ be a real function with a continuous third derivative such that $$f(x), f'(x), f''(x), f'''(x)$$ are positive for all $$x$$. Suppose that $$f'''(x) \leq f(x)$$ for all $$x$$. Show that $$f'(x) < 2f(x)$$ for all $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** For an integer $$n \geq 3$$, let $$\theta = 2\pi / n$$. Evaluate the determinant of the $$n \times n$$ matrix $$I + A$$, where $$I$$ is the $$n \times n$$ identity matrix and $$A = (a_{jk})$$ has entries $$a_{jk} = \cos(j\theta + k\theta)$$ for all $$j, k$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$S$$ be a finite set of integers, each greater than $$1$$. Suppose that for each integer $$n$$ there is some $$s \in S$$ such that $$\gcd(s, n) = 1$$ or $$\gcd(s, n) = s$$. Show that there exist $$s, t \in S$$ such that $$\gcd(s, t)$$ is prime.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** Using $$\max(r, s) = \frac{r + s + \lvert r - s \rvert}{2}$$, rewrite the target function as $$\max\{-3x - 3, 0\} - \max\{5x, 0\} + 3x + 2 = \left\lvert \frac{3x + 3}{2} \right\rvert - \left\lvert \frac{5x}{2} \right\rvert - x + \frac{1}{2}$$. Thus $$f(x) = \frac{3x + 3}{2}$$, $$g(x) = \frac{5x}{2}$$, and $$h(x) = -x + \frac{1}{2}$$ work.
</div>

<div class="textbook-solution" markdown="1">
**A2.** Factor $$p(x) = q(x) r(x)$$ where $$q$$ has all real roots and $$r$$ has all nonreal roots. Nonnegativity forces every real root to have even multiplicity, so $$q(x) = s(x)^2$$ with $$s \in \mathbb{R}[x]$$. Pairing conjugate roots of $$r$$ yields $$r(x) = (t(x) + iu(x))(t(x) - iu(x)) = t(x)^2 + u(x)^2$$ for real $$t, u$$, so $$p(x) = (s(x)t(x))^2 + (s(x)u(x))^2$$ (with $$k = 2$$).
</div>

<div class="textbook-solution" markdown="1">
**A3.** The coefficients satisfy $$a_{n+1} = 2a_n + a_{n-1}$$ with $$a_0 = 1, a_1 = 2$$. For $$A = \begin{pmatrix} 0 & 1 \\ 1 & 2 \end{pmatrix}$$, induction gives $$A^{n+2} = \begin{pmatrix} a_n & a_{n+1} \\ a_{n+1} & a_{n+2} \end{pmatrix}$$ for all $$n \geq 0$$. Comparing top-left entries in $$A^{n+2} A^{n+2} = A^{2n+4}$$ yields $$a_n^2 + a_{n+1}^2 = a_{2n+2}$$ (so $$m = 2n + 2$$).
</div>

<div class="textbook-solution" markdown="1">
**A4.** Setting $$a_n = 3^n / n$$ gives $$S = \sum_{m, n \geq 1} \frac{1}{a_m(a_m + a_n)}$$. Swapping $$m$$ and $$n$$ and adding yields $$2S = \sum_{m, n \geq 1} \frac{1}{a_m a_n} = \left(\sum_{n=1}^\infty \frac{n}{3^n}\right)^2 = \left(\frac{3}{4}\right)^2$$, hence $$S = \frac{9}{32}$$.
</div>

<div class="textbook-solution" markdown="1">
**A5.** On the finite-dimensional space of real polynomials of degree at most $$1999$$, the sup norm $$\lVert p \rVert_\infty = \sup_{x \in [-1, 1]} \lvert p(x) \rvert$$ and the $$L^1$$ norm $$\lVert p \rVert_1 = \int_{-1}^1 \lvert p(x) \rvert \,dx$$ are equivalent by compactness. Thus there is a constant $$C$$ with $$\lvert p(0) \rvert \leq \lVert p \rVert_\infty \leq C \lVert p \rVert_1$$.
</div>

<div class="textbook-solution" markdown="1">
**A6.** Putting $$b_n = a_n / a_{n-1}$$ gives $$b_n = 6b_{n-1} - 8b_{n-2}$$ with $$b_2 = 2, b_3 = 12$$, so $$b_n = 2^{n-1}(2^{n-1} - 1)$$ and $$a_n = 2^{n(n-1)/2} \prod_{i=1}^{n-1} (2^i - 1)$$. Writing $$n = 2^k m$$ with $$m$$ odd, we have $$k \leq \frac{n(n-1)}{2}$$ and $$m \mid 2^{\phi(m)} - 1$$ with $$\phi(m) \leq m - 1 \leq n - 1$$, whence $$n \mid a_n$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** Let $$G$$ be the reflection of $$C$$ across $$AB$$. Then $$\angle BDE = \frac{\pi - \theta}{2} = \pi - \angle BDG$$, so $$E, D, G$$ are collinear. By similar triangles and the Law of Sines in $$\triangle BDG$$, $$\lvert EF \rvert = \frac{\lvert BE \rvert}{\lvert BC \rvert} = \frac{\lvert BE \rvert}{\lvert BG \rvert} = \frac{\sin(\theta/2)}{\sin(3\theta/2)} \to \frac{1}{3}$$ as $$\theta \to 0$$.
</div>

<div class="textbook-solution" markdown="1">
**B2.** Suppose $$P$$ has a root of multiplicity $$k \geq 2$$, WLOG at $$x = 0$$, so $$P(x) = x^k R(x)$$ with $$R(0) \neq 0$$. The highest power of $$x$$ dividing $$P''(x)$$ is $$x^{k-2}$$, forcing $$Q(x) = Cx^2$$ with $$C = \frac{1}{n(n-1)}$$. Comparing coefficients of $$x^j$$ in $$P = C x^2 P''$$ gives $$a_j = C j(j-1) a_j$$, so $$a_j = 0$$ for $$j < n$$ and $$P(x) = a_n x^n$$, contradicting the existence of two distinct roots.
</div>

<div class="textbook-solution" markdown="1">
**B3.** Subtracting $$\sum_{m \geq 2n + 1} x^m y^n = \frac{x^3 y}{(1 - x)(1 - x^2 y)}$$ and $$\sum_{n \geq 2m + 1} x^m y^n = \frac{x y^3}{(1 - y)(1 - x y^2)}$$ from $$\frac{xy}{(1 - x)(1 - y)}$$ simplifies to $$S(x, y) = \frac{xy(1 + x + y + xy - x^2 y^2)}{(1 - x^2 y)(1 - x y^2)}$$. Hence the limit is $$1 \cdot 1 \cdot (1 + 1 + 1 + 1 - 1) = 3$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** If $$g' > 0$$ on $$\mathbb{R}$$ and $$\lim_{x \to -\infty} g(x) \geq 0$$, then $$g > 0$$. Since $$f'' f''' \leq f f'' < (f f')'$$ and $$f, f', f'' > 0$$ are increasing, integrating from $$-\infty$$ gives $$\frac{1}{2}(f'')^2 < f f'$$. Similarly $$2f' f'' < (2f f'')'$$ gives $$(f')^2 < 2f f''$$. Combining yields $$\frac{(f')^4}{8f^2} < f f'$$, so $$f'(x) < 2f(x)$$.
</div>

<div class="textbook-solution" markdown="1">
**B5.** With $$x = e^{i\theta}$$, $$u = (x, \dots, x^n)$$, and $$v = (x^{-1}, \dots, x^{-n})$$, we have $$A = \frac{1}{2}(u^T u + v^T v)$$. By Sylvester's determinant identity and $$\sum_{k=1}^n x^{\pm 2k} = 0$$ (for $$n \geq 3$$), $$\det(I_n + A) = \frac{1}{4}\det\begin{pmatrix} 2 & n \\ n & 2 \end{pmatrix} = 1 - \frac{n^2}{4}$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Let $$n$$ be the least positive integer with $$\gcd(s, n) > 1$$ for all $$s \in S$$. By hypothesis, some $$s \in S$$ divides $$n$$. Pick a prime $$p \mid s$$; by minimality of $$n$$, some $$t \in S$$ satisfies $$\gcd(t, n/p) = 1$$. Since $$\gcd(t, n) > 1$$, we must have $$p \mid t$$ and no other prime factor of $$n$$ divides $$t$$, so $$\gcd(s, t) = p$$.
</div>

</article>

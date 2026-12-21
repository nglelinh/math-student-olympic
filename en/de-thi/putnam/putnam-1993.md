---
layout: page
title: "The 54th Putnam Competition (1993) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1993/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1993</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 54th Edition (4 Dec 1993) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 54th Putnam Competition (Saturday, December 4, 1993) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA) via [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/); concise solutions are written and verified independently.

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** The horizontal line $$y = c$$ intersects $$y = 2x - 3x^3$$ in the first quadrant at two points. Find $$c$$ so that the area bounded by the $$y$$-axis, $$y = c$$, and the curve equals the area under the curve and above $$y = c$$ between the two intersections.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$(x_n)_{n \geq 0}$$ be a sequence of nonzero real numbers satisfying $$x_n^2 - x_{n-1} x_{n+1} = 1$$ for $$n \geq 1$$. Prove there exists a real number $$a$$ such that $$x_{n+1} = a x_n - x_{n-1}$$ for all $$n \geq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$\mathcal{P}_n$$ be the power set of $$\{1, \dots, n\}$$ and $$c(n, m)$$ the number of functions $$f: \mathcal{P}_n \to \{1, \dots, m\}$$ such that $$f(A \cap B) = \min\{f(A), f(B)\}$$. Prove that $$c(n, m) = \sum_{j=1}^m j^n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$x_1, \dots, x_{19}$$ be positive integers $$\leq 93$$ and $$y_1, \dots, y_{93}$$ be positive integers $$\leq 19$$. Prove that some nonempty sum of $$x_i$$'s equals some nonempty sum of $$y_j$$'s.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Show that
$$\int_{-100}^{-10} \left(\frac{x^2 - x}{x^3 - 3x + 1}\right)^2 dx + \int_{\frac{1}{101}}^{\frac{1}{11}} \left(\frac{x^2 - x}{x^3 - 3x + 1}\right)^2 dx + \int_{\frac{101}{100}}^{\frac{11}{10}} \left(\frac{x^2 - x}{x^3 - 3x + 1}\right)^2 dx$$
is rational.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** The infinite sequence $$2, 3, 3, 2, 3, 3, 3, 2, 3, 3, 3, 2, 3, 3, 2, \dots$$ of $$2$$'s and $$3$$'s has the property that the counts of $$3$$'s between successive $$2$$'s form the same sequence. Show there exists a real $$r$$ such that the $$n$$-th term is $$2$$ iff $$n = 1 + \lfloor rm \rfloor$$ for some integer $$m \geq 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Find the smallest positive integer $$n$$ such that for every integer $$0 < m < 1993$$, there is an integer $$k$$ with
$$\frac{m}{1993} < \frac{k}{n} < \frac{m + 1}{1994}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** A shuffled deck of $$2n$$ cards numbered $$1, \dots, 2n$$ is dealt evenly to players $$A$$ and $$B$$. Starting with $$A$$, they alternate discarding a card; the game ends when the sum of discarded cards is divisible by $$2n + 1$$, and the last player to discard wins. Under optimal play, what is the probability that $$A$$ wins?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Two reals $$x, y$$ are chosen independently and uniformly in $$(0, 1)$$. Find the probability that the nearest integer to $$x/y$$ is even, in the form $$r + s\pi$$ with $$r, s \in \mathbb{Q}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$K(x, y)$$ be positive and continuous on $$[0, 1]^2$$, and $$f, g$$ positive and continuous on $$[0, 1]$$ such that $$\int_0^1 f(y) K(x, y)\,dy = g(x)$$ and $$\int_0^1 g(y) K(x, y)\,dy = f(x)$$ for all $$x \in [0, 1]$$. Show that $$f \equiv g$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Show there do not exist four points in the Euclidean plane whose pairwise distances are all odd integers.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$S$$ be a multiset of three positive integers. Show that $$S$$ can be transformed into a multiset containing $$0$$ by finitely many steps of choosing two elements $$x \leq y$$ and replacing them with $$2x$$ and $$y - x$$.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** Let $$x_2 > 0$$ be the right intersection of $$y = c$$ with $$y = 2x - 3x^3$$. Equal areas mean $$\int_0^{x_2} (2x - 3x^3 - c)\,dx = 0$$ with $$c = 2x_2 - 3x_2^3$$, which simplifies to $$\frac{9}{4}x_2^4 = x_2^2 \implies x_2 = \frac{2}{3}$$ and $$c = \frac{4}{9}$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** Equating $$x_n^2 - x_{n-1} x_{n+1} = x_{n+1}^2 - x_n x_{n+2}$$ rearranges to $$\frac{x_{n+2} + x_n}{x_{n+1}} = \frac{x_{n+1} + x_{n-1}}{x_n}$$. Thus this ratio is a constant $$a$$ independent of $$n$$, giving $$x_{n+1} = a x_n - x_{n-1}$$.
</div>

<div class="textbook-solution" markdown="1">
**A3.** For each $$k$$, $$\{A : f(A) \geq k\}$$ is closed under intersection, so it consists of all supersets of a unique minimal set $$B_k$$. Fixing $$j = f(\{1, \dots, n\})$$, the chain $$\emptyset = B_1 \subseteq B_2 \subseteq \cdots \subseteq B_j \subseteq \{1, \dots, n\}$$ corresponds bijectively to assigning each $$i \in \{1, \dots, n\}$$ one of $$j$$ labels, giving $$j^n$$ functions and total $$\sum_{j=1}^m j^n$$.
</div>

<div class="textbook-solution" markdown="1">
**A4.** Assume WLOG $$\sum x_i \leq \sum y_j$$, and let $$X_k = \sum_{i=1}^k x_i$$, $$Y_l = \sum_{j=1}^l y_j$$. For each $$0 \leq k \leq 19$$, pick the smallest $$l(k)$$ with $$Y_{l(k)} \geq X_k$$. The $$20$$ differences $$Y_{l(k)} - X_k$$ lie in $$\{0, 1, \dots, 18\}$$, so two coincide: $$Y_{l(k_1)} - X_{k_1} = Y_{l(k_2)} - X_{k_2}$$, yielding equal nonempty subsums.
</div>

<div class="textbook-solution" markdown="1">
**A5.** The order-3 Möbius map $$T(x) = \frac{1}{1 - x}$$ permutes the three integration intervals cyclically. Pulling the second and third integrals back to $$[-100, -10]$$ combines the integrands into a rational function whose residues at the roots of $$x^3 - 3x + 1 = 0$$ vanish, so it has a rational antiderivative over $$\mathbb{Q}$$ and evaluates to a rational number.
</div>

<div class="textbook-solution" markdown="1">
**A6.** Let $$r = \frac{3 + \sqrt{13}}{2}$$ (the positive root of $$r^2 - 3r - 1 = 0$$). Analyzing the successive differences $$\lfloor r(m + 1) \rfloor - \lfloor rm \rfloor \in \{3, 4\}$$ shows that the gaps between indices $$1 + \lfloor rm \rfloor$$ reproduce the exact self-describing sequence of $$2$$'s and $$3$$'s.
</div>

<div class="textbook-solution" markdown="1">
**B1.** The minimum is $$n = 3987$$. Setting $$m = 996$$ requires $$\frac{996}{1993} < \frac{k}{n} < \frac{1}{2}$$, so $$2k \leq n - 1$$ and $$1993k \geq 996n + 1$$, forcing $$n \geq 3987$$. Conversely, for $$n = 3987$$, $$k = 2m + 1$$ works for every $$0 < m < 1993$$.
</div>

<div class="textbook-solution" markdown="1">
**B2.** The probability is **$$0$$** ($$B$$ always wins). Both players have perfect information, and $$A$$ cannot win on turn 1. On each of $$B$$'s turns, $$B$$ holds one more card than $$A$$, and different plays by $$B$$ leave distinct residues modulo $$2n + 1$$, so $$B$$ can always avoid letting $$A$$ win on the next move. Since all $$2n$$ cards sum to $$n(2n + 1) \equiv 0 \pmod{2n + 1}$$, $$B$$ must win.
</div>

<div class="textbook-solution" markdown="1">
**B3.** Summing the triangular areas for $$x/y < 1/2$$ (area $$1/4$$) and $$2k - \frac{1}{2} < x/y < 2k + \frac{1}{2}$$ (area $$\frac{1}{4k - 1} - \frac{1}{4k + 1}$$) gives $$\frac{1}{4} + \left(\frac{1}{3} - \frac{1}{5} + \frac{1}{7} - \cdots\right) = \frac{1}{4} + \left(1 - \frac{\pi}{4}\right) = \frac{5}{4} - \frac{1}{4}\pi$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** Let $$M = \max_{x \in [0, 1]} \frac{f(x)}{g(x)} = \frac{f(x_0)}{g(x_0)}$$. Since $$f(y) \leq M g(y)$$ and $$K > 0$$, integrating yields $$g(x) \leq M f(x)$$ everywhere and $$M g(x_0) = f(x_0) = \int_0^1 g(y) K(x_0, y)\,dy \leq M \int_0^1 f(y) K(x_0, y)\,dy = M g(x_0)$$, forcing $$g(y) = M f(y)$$ identically and hence $$M = 1$$. Similarly $$\min(f/g) = 1$$, so $$f \equiv g$$.
</div>

<div class="textbook-solution" markdown="1">
**B5.** Place one point at the origin and form the $$3 \times 3$$ Gram matrix $$G$$ of the other three position vectors. Since all squared odd distances are $$\equiv 1 \pmod{8}$$, $$2G$$ has diagonal entries $$\equiv 2 \pmod{8}$$ and off-diagonal entries $$\equiv 1 \pmod{8}$$, giving $$\det(2G) \equiv 4 \pmod{8}$$. Thus $$\det(2G) \neq 0$$, contradicting that three vectors in $$\mathbb{R}^2$$ are linearly dependent.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Induct on the smallest element $$a$$ of $$(a, b, c)$$ with $$0 < a \leq b \leq c$$. Write $$b = qa + r$$ ($$0 \leq r < a$$) and expand $$q$$ in binary. Repeatedly doubling the $$a$$-pile by pairing it with $$b$$ on $$1$$-bits of $$q$$ and with $$c$$ on $$0$$-bits reduces $$b$$ to $$r < a$$ (or earlier reduces $$c$$ below $$a$$), strictly decreasing the minimum until $$0$$ is reached.
</div>

</article>

---
layout: page
title: "The 50th Putnam Competition (1989) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1989/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1989</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 50th Edition (2 Dec 1989) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 50th Putnam Competition (Saturday, December 2, 1989) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA) via [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/); concise solutions are written and verified independently.

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** How many primes among the positive integers, written in base 10, consist of alternating $$1$$'s and $$0$$'s beginning and ending with $$1$$ (i.e., $$1, 101, 10101, \dots$$)?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Evaluate $$\int_0^a \int_0^b e^{\max\{b^2 x^2,\, a^2 y^2\}}\,dy\,dx$$ where $$a$$ and $$b$$ are positive real numbers.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Prove that if $$11 z^{10} + 10i z^9 + 10i z - 11 = 0$$ for a complex number $$z$$, then $$\lvert z \rvert = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** If $$\alpha$$ is an irrational number with $$0 < \alpha < 1$$, is there a finite game with a fair coin (probability $$\frac{1}{2}$$ each for heads and tails) such that one player wins with probability $$\alpha$$? (A game is finite if it terminates in finitely many moves with probability $$1$$.)
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$m \geq 1$$ be an integer and $$\mathcal{G}$$ be a regular $$(2m + 1)$$-gon inscribed in the unit circle. Show that there is a positive constant $$A$$ independent of $$m$$ such that for every point $$p$$ inside $$\mathcal{G}$$, there exist two distinct vertices $$v_1, v_2$$ of $$\mathcal{G}$$ with $$\bigl\lvert \lvert p - v_1 \rvert - \lvert p - v_2 \rvert \bigr\rvert < \frac{1}{m} - \frac{A}{m^3}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$\alpha = 1 + a_1 x + a_2 x^2 + \cdots \in \mathbb{F}_2[[x]]$$ where $$a_n = 1$$ if every block of zeros in the binary expansion of $$n$$ has even length, and $$a_n = 0$$ otherwise. Prove that $$\alpha^3 + x\alpha + 1 = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** A dart is thrown uniformly at random at a square target. Find the probability that it lands nearer to the center than to any edge, expressed in the form $$\frac{a\sqrt{b} + c}{d}$$ with integers $$a, b, c, d$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Let $$S$$ be a nonempty set with an associative operation that is left and right cancellative, such that $$\{a^n : n \geq 1\}$$ is finite for every $$a \in S$$. Must $$S$$ be a group?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$f$$ be differentiable on $$[0, \infty)$$ with $$f'(x) = -3f(x) + 6f(2x)$$ for $$x > 0$$ and $$\lvert f(x) \rvert \leq e^{-\sqrt{x}}$$ for $$x \geq 0$$. Define $$\mu_n = \int_0^\infty x^n f(x)\,dx$$ for $$n \geq 0$$.
1. Express $$\mu_n$$ in terms of $$\mu_0$$.
2. Prove that $$\left\{\frac{3^n \mu_n}{n!}\right\}$$ always converges, and its limit is $$0$$ only if $$\mu_0 = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Can a countably infinite set have an uncountable collection of nonempty subsets such that the intersection of any two of them is finite?
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let trapezoid $$T = ABCD$$ (with $$AB \parallel CD$$ in counterclockwise order) be inscribed in the unit circle centered at $$O$$. Let $$E$$ be the intersection of the diagonals, and set $$s_1 = AB, s_2 = CD, d = OE$$. Determine the least upper bound of $$\frac{s_1 - s_2}{d}$$ over all such $$T$$ with $$d \neq 0$$, and describe all cases in which it is attained.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$(x_1, \dots, x_n)$$ be chosen uniformly at random from $$0 < x_1 < \cdots < x_n < 1$$, with $$x_0 = 0$$ and $$x_{n+1} = 1$$. For any continuous $$f$$ on $$[0, 1]$$ with $$f(1) = 0$$, show that the expected value of $$\sum_{i=0}^n (x_{i+1} - x_i) f(x_{i+1})$$ is $$\int_0^1 f(t) P(t)\,dt$$, where $$P$$ is a polynomial of degree $$n$$ independent of $$f$$ satisfying $$0 \leq P(t) \leq 1$$ on $$[0, 1]$$.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** **$$1$$ prime** (namely $$101$$). The $$n$$-th term is $$N_n = \frac{10^{2n} - 1}{99} = \frac{(10^n - 1)(10^n + 1)}{99}$$. We have $$N_1 = 1$$ (not prime) and $$N_2 = 101$$ (prime). For every $$n \geq 3$$, both $$10^n - 1$$ and $$10^n + 1$$ exceed $$99$$, so canceling $$99$$ leaves a product of two integers strictly greater than $$1$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** **$$\frac{e^{a^2 b^2} - 1}{ab}$$**. Substituting $$u = bx, v = ay$$ gives $$\frac{1}{ab} \int_0^{ab} \int_0^{ab} e^{\max\{u^2, v^2\}}\,dv\,du = \frac{2}{ab} \int_0^{ab} u e^{u^2}\,du = \frac{e^{a^2 b^2} - 1}{ab}$$.
</div>

<div class="textbook-solution" markdown="1">
**A3.** Rewrite the equation as $$z^9 = \frac{11 - 10iz}{11z + 10i}$$. Computing $$\lvert 11 - 10iz \rvert^2 - \lvert 11z + 10i \rvert^2 = 21(1 - \lvert z \rvert^2)$$ shows that $$\lvert z \rvert > 1$$ forces $$\lvert z \rvert^9 > 1 > \left\lvert \frac{11 - 10iz}{11z + 10i} \right\rvert$$, while $$\lvert z \rvert < 1$$ reverses the inequality. Hence $$\lvert z \rvert = 1$$.
</div>

<div class="textbook-solution" markdown="1">
**A4.** **Yes.** Expand $$\alpha = \sum_{k=1}^\infty b_k 2^{-k}$$ in binary ($$b_k \in \{0, 1\}$$). Toss the fair coin repeatedly to produce bits $$c_1, c_2, \dots$$, stopping at the first index $$k$$ where $$c_k \neq b_k$$; the player wins iff $$b_k = 1$$. The game stops in finitely many flips with probability $$1$$ and wins with probability $$\sum_{k : b_k = 1} 2^{-k} = \alpha$$.
</div>

<div class="textbook-solution" markdown="1">
**A5.** The $$2m + 1$$ distances $$\lvert p - v_k \rvert$$ lie in $$[1 - r, 1 + r]$$ where $$r = \lvert p \rvert < 1$$, immediately giving a gap at most $$\frac{r}{m}$$ by pigeonhole. If $$r \leq 1 - \frac{c}{m^2}$$, this already yields $$\frac{1}{m} - \frac{c}{m^3}$$. When $$p$$ is within $$O(m^{-2})$$ of the unit circle (inside the inscribed regular $$(2m + 1)$$-gon), radial symmetry of vertices on both sides of the ray $$Op$$ forces two vertices to have nearly equal distances to $$p$$, refining the bound to $$\frac{1}{m} - \frac{A}{m^3}$$ for an absolute constant $$A > 0$$.
</div>

<div class="textbook-solution" markdown="1">
**A6.** A positive integer $$n$$ has only even-length zero blocks iff either $$n = 2k + 1$$ or $$n = 4k$$ ($$k \geq 1$$) where $$k$$ has the same property. Working in $$\mathbb{F}_2[[x]]$$ (where $$P(x^2) = P(x)^2$$ and $$+1 = -1$$), we obtain $$\alpha(x) = 1 + x \alpha(x^2) + (\alpha(x^4) - 1) = x \alpha^2 + \alpha^4$$. Dividing by $$\alpha \neq 0$$ gives $$\alpha^3 + x\alpha + 1 = 0$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** **$$\frac{4\sqrt{2} - 5}{3}$$**. On the square $$[-1, 1]^2$$, by 8-fold symmetry consider the triangle $$0 \leq y \leq x \leq 1$$ (area $$\frac{1}{2}$$). Nearer to $$(0, 0)$$ than to $$x = 1$$ means $$\sqrt{x^2 + y^2} < 1 - x \iff x < \frac{1 - y^2}{2}$$. Integrating $$\frac{1 - y^2}{2} - y$$ from $$y = 0$$ to $$y = \sqrt{2} - 1$$ gives area $$\frac{4\sqrt{2} - 5}{6}$$; dividing by $$\frac{1}{2}$$ yields $$\frac{4\sqrt{2} - 5}{3}$$.
</div>

<div class="textbook-solution" markdown="1">
**B2.** **Yes.** For any $$a \in S$$, finiteness of $$\{a^n\}$$ gives $$a^m = a^k$$ for some $$m > k \geq 1$$. Setting $$e = a^{m-k}$$ yields $$e^2 = e$$ by cancellation; then $$e(eb) = eb \implies eb = b$$ and similarly $$be = b$$ for all $$b \in S$$, so $$e$$ is a two-sided identity. Finally, $$a^{m-k} = e$$ provides a two-sided inverse for $$a$$, proving $$S$$ is a group.
</div>

<div class="textbook-solution" markdown="1">
**B3.**
1. Integrating by parts yields $$-n \mu_{n-1} = \int_0^\infty x^n f'(x)\,dx = -3 \mu_n + \frac{6}{2^{n+1}} \mu_n = -3(1 - 2^{-n})\mu_n$$, so $$\mu_n = \frac{n!}{3^n \prod_{k=1}^n (1 - 2^{-k})}\,\mu_0$$.
2. Thus $$\frac{3^n \mu_n}{n!} = \frac{\mu_0}{\prod_{k=1}^n (1 - 2^{-k})}$$. Since $$\sum_{k=1}^\infty 2^{-k} < \infty$$, the infinite product $$P = \prod_{k=1}^\infty (1 - 2^{-k})$$ converges to a positive limit, so the sequence converges to $$\frac{\mu_0}{P}$$, which is $$0$$ iff $$\mu_0 = 0$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** **Yes.** Identify the countable set with $$\mathbb{Q}$$. For each $$r \in \mathbb{R}$$, choose a sequence of distinct rationals converging to $$r$$ and let $$A_r \subset \mathbb{Q}$$ be its underlying set. The family $$\{A_r : r \in \mathbb{R}\}$$ is uncountable, and any two distinct sets $$A_{r_1}, A_{r_2}$$ intersect in only finitely many points (otherwise a common subsequence would converge to both $$r_1$$ and $$r_2$$).
</div>

<div class="textbook-solution" markdown="1">
**B5.** The least upper bound is **$$2$$**, attained whenever $$s_1 > s_2$$ and the non-parallel sides $$AD, BC$$ subtend $$90^\circ$$ at the center $$O$$ (i.e., $$OB \perp OC$$, equivalently $$AD \perp BC$$). Placing $$A = (-\cos\alpha, \sin\alpha), B = (\cos\alpha, \sin\alpha), C = (\cos\beta, \sin\beta), D = (-\cos\beta, \sin\beta)$$ with $$-\frac{\pi}{2} < \beta < \alpha < \frac{\pi}{2}$$ gives $$s_1 = 2\cos\alpha$$, $$s_2 = 2\cos\beta$$, and $$d = \frac{\lvert \sin(\alpha + \beta) \rvert}{\cos\alpha + \cos\beta}$$, hence $$\left\lvert \frac{s_1 - s_2}{d} \right\rvert = 2\lvert \sin(\alpha - \beta) \rvert \leq 2$$, with equality $$\frac{s_1 - s_2}{d} = 2$$ iff $$s_1 > s_2$$ and $$\alpha - \beta = \frac{\pi}{2}$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Since $$f(1) = 0$$, the $$i = n$$ term vanishes. Viewing $$x_1 < \dots < x_n$$ as order statistics of $$n$$ i.i.d. $$\operatorname{Uniform}(0, 1)$$ variables, conditional on $$x_k = t$$ we have $$\mathbb{E}[x_k - x_{k-1} \mid x_k = t] = \frac{t}{k}$$ for every $$k = 1, \dots, n$$, while the density of $$x_k$$ is $$n \binom{n - 1}{k - 1} t^{k - 1}(1 - t)^{n - k}$$. Summing over $$k = 1, \dots, n$$ gives the expectation $$\int_0^1 f(t) P(t)\,dt$$ with
$$P(t) = \sum_{k=1}^n \binom{n}{k} t^k (1 - t)^{n - k} = 1 - (1 - t)^n,$$
a degree-$$n$$ polynomial independent of $$f$$ satisfying $$0 \leq P(t) \leq 1$$ on $$[0, 1]$$.
</div>

</article>

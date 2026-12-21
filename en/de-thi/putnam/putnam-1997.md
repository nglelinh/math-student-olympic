---
layout: page
title: "The 58th Putnam Competition (1997) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1997/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1997</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 58th Edition (6 Dec 1997) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 58th Putnam Competition (Saturday, December 6, 1997) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** A rectangle $$HOMF$$ has sides $$HO = 11$$ and $$OM = 5$$. A triangle $$ABC$$ has $$H$$ as the intersection of the altitudes, $$O$$ the center of the circumscribed circle, $$M$$ the midpoint of $$BC$$, and $$F$$ the foot of the altitude from $$A$$. What is the length of $$BC$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Players $$1, 2, 3, \dots, n$$ are seated around a table, and each has a single penny. Player 1 passes a penny to player 2, who then passes two pennies to player 3, who passes one penny to player 4, and so on, alternately passing one or two pennies to the next player who still has some pennies. A player who runs out of pennies drops out. Find an infinite set of numbers $$n$$ for which some player ends up with all $$n$$ pennies.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Evaluate
$$\int_0^\infty \left(x - \frac{x^3}{2} + \frac{x^5}{2 \cdot 4} - \frac{x^7}{2 \cdot 4 \cdot 6} + \cdots\right)\left(1 + \frac{x^2}{2^2} + \frac{x^4}{2^2 \cdot 4^2} + \frac{x^6}{2^2 \cdot 4^2 \cdot 6^2} + \cdots\right) dx.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$G$$ be a group with identity $$e$$ and $$\phi: G \to G$$ a function such that
$$\phi(g_1)\phi(g_2)\phi(g_3) = \phi(h_1)\phi(h_2)\phi(h_3)$$
whenever $$g_1 g_2 g_3 = e = h_1 h_2 h_3$$. Prove that there exists an element $$a \in G$$ such that $$\psi(x) = a\phi(x)$$ is a homomorphism.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$N_n$$ denote the number of ordered $$n$$-tuples of positive integers $$(a_1, a_2, \dots, a_n)$$ such that $$\frac{1}{a_1} + \frac{1}{a_2} + \cdots + \frac{1}{a_n} = 1$$. Determine whether $$N_{10}$$ is even or odd.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** For a positive integer $$n$$ and any real number $$c$$, define $$x_k$$ recursively by $$x_0 = 0$$, $$x_1 = 1$$, and for $$k \geq 0$$,
$$x_{k+2} = \frac{c x_{k+1} - (n - k) x_k}{k + 1}.$$
Fix $$n$$ and then take $$c$$ to be the largest value for which $$x_{n+1} = 0$$. Find $$x_k$$ in terms of $$n$$ and $$k$$, $$1 \leq k \leq n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$\{x\}$$ denote the distance between the real number $$x$$ and the nearest integer. For each positive integer $$n$$, evaluate
$$F_n = \sum_{m=1}^{6n - 1} \min\left(\left\{\frac{m}{6n}\right\}, \left\{\frac{m}{3n}\right\}\right).$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Let $$f$$ be a twice-differentiable real-valued function satisfying
$$f(x) + f''(x) = -x g(x) f'(x),$$
where $$g(x) \geq 0$$ for all real $$x$$. Prove that $$\lvert f(x) \rvert$$ is bounded.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** For each positive integer $$n$$, write $$\sum_{m=1}^n \frac{1}{m} = \frac{p_n}{q_n}$$ in lowest terms with positive integers $$p_n, q_n$$. Determine all $$n$$ such that $$5$$ does not divide $$q_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$a_{m, n}$$ denote the coefficient of $$x^n$$ in the expansion of $$(1 + x + x^2)^m$$. Prove that for all integers $$k \geq 0$$,
$$0 \leq \sum_{i=0}^{\lfloor 2k/3 \rfloor} (-1)^i a_{k-i, i} \leq 1.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Prove that for $$n \geq 2$$,
$$\underbrace{2^{2^{\cdot^{\cdot^{2}}}}}_{n \text{ terms}} \equiv \underbrace{2^{2^{\cdot^{\cdot^{2}}}}}_{n - 1 \text{ terms}} \pmod{n}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Dissecting a $$3\text{–}4\text{–}5$$ triangle into four congruent right triangles similar to it gives diameter $$5/2$$. Find the least diameter of a dissection of this triangle into four parts.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** By the Euler line, the centroid lies $$2/3$$ of the way from $$A$$ to $$M$$, so $$AH = 2OM = 10$$ and $$AF = 15$$. Similar right triangles $$\triangle BFH \sim \triangle AFC$$ give $$BF \cdot FC = FH \cdot AF = 75$$. Since $$\lvert BF - FC \rvert = 2MF = 22$$, we get $$BC = \sqrt{22^2 + 4 \cdot 75} = \sqrt{784} = 28$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** The game ends with one player holding all pennies iff $$n = 2^m + 1$$ or $$n = 2^m + 2$$ for some $$m \geq 0$$. In each round, alternating players drop out while the remaining players' penny counts double, inductively reducing $$2^m + 1$$ (or $$2^m + 2$$) players to a single winner.
</div>

<div class="textbook-solution" markdown="1">
**A3.** The first series is $$x e^{-x^2/2}$$. Integration by parts gives $$\int_0^\infty x^{2n+1} e^{-x^2/2}\,dx = 2^n n!$$. Integrating term by term yields $$\sum_{n=0}^\infty \frac{2^n n!}{(2^n n!)^2} = \sum_{n=0}^\infty \frac{1}{2^n n!} = \sqrt{e}$$.
</div>

<div class="textbook-solution" markdown="1">
**A4.** Take $$a = \phi(e)^{-1}$$. From $$\phi(g)\phi(e)\phi(g^{-1}) = \phi(e)\phi(g)\phi(g^{-1})$$, $$\phi(g)$$ commutes with $$\phi(e)$$ for all $$g$$. Then $$\phi(x)\phi(y)\phi(y^{-1}x^{-1}) = \phi(e)\phi(xy)\phi(y^{-1}x^{-1})$$ implies $$\phi(x)\phi(y) = \phi(e)\phi(xy)$$; multiplying by $$a^2$$ gives $$\psi(x)\psi(y) = \psi(xy)$$.
</div>

<div class="textbook-solution" markdown="1">
**A5.** Pairing solutions with $$a_1 \neq a_2$$ (and similarly $$a_3 \neq a_4, \dots, a_9 \neq a_{10}$$) leaves parity unchanged, reducing to $$\frac{2}{a_1} + \frac{2}{a_3} + \frac{2}{a_5} + \frac{2}{a_7} + \frac{2}{a_9} = 1$$. Repeating with $$a_1 = a_3$$, $$a_5 = a_7$$, then $$a_1 = a_5$$ gives $$\frac{8}{a_1} + \frac{2}{a_9} = 1 \iff (a_1 - 8)(a_9 - 2) = 16$$, which has $$5$$ solutions. Hence $$N_{10}$$ is odd.
</div>

<div class="textbook-solution" markdown="1">
**A6.** As a polynomial in $$c$$, $$x_{n+1}$$ has degree $$n$$. For each $$r \in \{0, \dots, n - 1\}$$, $$c = n - 1 - 2r$$ gives $$x_{n+1} = 0$$ via the generating function $$f(t) = (1 - t)^r (1 + t)^{n - 1 - r}$$, which satisfies $$(1 - t^2)f'(t) = [(n - 1 - 2r) - (n - 1)t]f(t)$$. The largest root is $$c = n - 1$$ ($$r = 0$$), yielding $$x_k = \binom{n - 1}{k - 1}$$ for $$1 \leq k \leq n$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** Splitting $$m$$ into $$[1, 2n-1]$$, $$[2n, 3n-1]$$, $$[3n, 4n-1]$$, and $$[4n, 6n-1]$$ where the minimum equals $$\frac{m}{6n}$$, $$1 - \frac{m}{3n}$$, $$\frac{m}{3n} - 1$$, and $$1 - \frac{m}{6n}$$ respectively, summing the arithmetic progressions yields $$F_n = n$$.
</div>

<div class="textbook-solution" markdown="1">
**B2.** By symmetry it suffices to bound $$f$$ for $$x \geq 0$$. Differentiating $$E(x) = f(x)^2 + f'(x)^2$$ gives $$E'(x) = 2f'(x)(f(x) + f''(x)) = -2x g(x) (f'(x))^2 \leq 0$$ for $$x \geq 0$$. Thus $$f(x)^2 \leq f(0)^2 + f'(0)^2$$, so $$\lvert f(x) \rvert$$ is bounded.
</div>

<div class="textbook-solution" markdown="1">
**B3.** Let $$H_n = \sum_{m=1}^n \frac{1}{m}$$ and $$I_n = \sum_{1 \leq m \leq n,\, 5 \nmid m} \frac{1}{m}$$. Then $$I_n \equiv 1, -1, 1, 0, 0 \pmod{5}$$ for $$n \equiv 1, 2, 3, 4, 5 \pmod{5}$$ and $$H_n = \sum_{j \geq 0} 5^{-j} I_{\lfloor n/5^j \rfloor}$$. Tracking $$5$$-adic valuations shows $$5 \nmid q_n$$ iff $$n \in \{1\text{–}4,\; 20\text{–}24,\; 100\text{–}104,\; 120\text{–}124\}$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** Let $$s_k = \sum_{i=0}^{\lfloor 2k/3 \rfloor} (-1)^i a_{k-i, i}$$. Using $$a_{m+1, n} = a_{m, n} + a_{m, n-1} + a_{m, n-2}$$ yields the recurrence $$s_{k+3} = s_{k+2} - s_{k+1} + s_k$$ with $$s_0 = 1, s_1 = 1, s_2 = 0, s_3 = 0$$. Hence $$s_k$$ is periodic with period $$4$$ and values $$1, 1, 0, 0 \in [0, 1]$$.
</div>

<div class="textbook-solution" markdown="1">
**B5.** Let $$x_1 = 2, x_n = 2^{x_{n-1}}$$. By induction on $$n$$, show $$x_m \equiv x_{m+1} \equiv \cdots \pmod{n}$$ for some $$m < n$$. Write $$n = 2^a b$$ with $$b$$ odd: modulo $$2^a$$, $$x_{n-1} \geq a$$ gives $$x_n \equiv x_{n-1} \equiv 0 \pmod{2^a}$$; modulo $$b$$, the induction hypothesis for $$\phi(b) < n$$ gives $$x_{n-1} \equiv x_{n-2} \pmod{\phi(b)}$$, so $$2^{x_{n-1}} \equiv 2^{x_{n-2}} \pmod{b}$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** The minimum diameter is $$\frac{25}{13}$$. With $$C = (0, 0), A = (0, 3), B = (4, 0)$$, the five points $$A, B, C$$, $$D = \left(\frac{20}{13}, \frac{24}{13}\right)$$, and $$E = \left(\frac{27}{13}, 0\right)$$ are pairwise at distance $$\geq \frac{25}{13}$$, forcing diameter $$\geq \frac{25}{13}$$ by pigeonhole. Covering the triangle with four appropriate regions around these points achieves $$\frac{25}{13}$$.
</div>

</article>

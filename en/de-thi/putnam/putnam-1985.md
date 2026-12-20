---
layout: page
title: "The 46th Putnam Competition (1985) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1985/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1985</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 46th Edition (7 Dec 1985) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 46th Putnam Competition (Saturday, December 7, 1985) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA) via [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/); concise solutions are written and verified independently.

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Determine, with proof, the number of ordered triples $$(A_1, A_2, A_3)$$ of sets such that $$A_1 \cup A_2 \cup A_3 = \{1, \dots, 10\}$$ and $$A_1 \cap A_2 \cap A_3 = \emptyset$$. Express the answer as $$2^a 3^b 5^c 7^d$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$T$$ be an acute triangle. Inscribe rectangle $$R$$ in $$T$$ with one side along a side of $$T$$, and then inscribe rectangle $$S$$ in the remaining top triangle with one side along the opposite side of $$R$$. Find the maximum value of $$\frac{A(R) + A(S)}{A(T)}$$, or show no maximum exists.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** For $$d \in \mathbb{R}$$ and integer $$m \geq 0$$, define $$a_m(0) = \frac{d}{2^m}$$ and $$a_m(j + 1) = (a_m(j))^2 + 2 a_m(j)$$ for $$j \geq 0$$. Evaluate $$\lim_{n \to \infty} a_n(n)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Define $$a_1 = 3$$ and $$a_{i+1} = 3^{a_i}$$ for $$i \geq 1$$. Which two-digit endings from $$00$$ to $$99$$ occur for infinitely many $$a_i$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$I_m = \int_0^{2\pi} \cos(x) \cos(2x) \cdots \cos(mx)\,dx$$. For which integers $$1 \leq m \leq 10$$ is $$I_m \neq 0$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** For a real polynomial $$p(x) = \sum a_k x^k$$, let $$\Gamma(p) = \sum a_k^2$$. Given $$f(x) = 3x^2 + 7x + 2$$, find a real polynomial $$g(x)$$ with $$g(0) = 1$$ and $$\Gamma(f(x)^n) = \Gamma(g(x)^n)$$ for all integers $$n \geq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$k$$ be the smallest positive integer for which there exist five distinct integers $$m_1, \dots, m_5$$ such that $$p(x) = \prod_{i=1}^5 (x - m_i)$$ has exactly $$k$$ nonzero coefficients. Find, with proof, a set of five integers achieving this minimum $$k$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Define polynomials $$f_n(x)$$ by $$f_0(x) = 1$$, $$f_n(0) = 0$$ for $$n \geq 1$$, and $$f_{n+1}'(x) = (n + 1) f_n(x + 1)$$ for $$n \geq 0$$. Find the prime factorization of $$f_{100}(1)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$(a_{m, n})_{m, n \geq 1}$$ be a doubly infinite array of positive integers in which each positive integer appears exactly eight times. Prove that $$a_{m, n} > mn$$ for some $$(m, n)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Choose $$p$$ uniformly at random on the unit circle $$C : x^2 + y^2 = 1$$ and $$q$$ independently and uniformly inside $$C$$. Let $$R$$ be the axes-aligned rectangle with diagonal $$pq$$. What is the probability that $$R$$ lies entirely inside $$C$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Evaluate $$\int_0^\infty t^{-1/2} e^{-1985(t + t^{-1})}\,dt$$ (assuming $$\int_{-\infty}^\infty e^{-x^2}\,dx = \sqrt{\pi}$$).
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$G = \{M_1, \dots, M_r\}$$ be a finite group of real $$n \times n$$ matrices under multiplication with $$\sum_{i=1}^r \operatorname{tr}(M_i) = 0$$. Prove that $$\sum_{i=1}^r M_i = 0$$.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** **$$2^{10} 3^{10} 5^0 7^0$$**. Each element $$k \in \{1, \dots, 10\}$$ has $$2^3 - 2 = 6$$ valid membership patterns in $$(A_1, A_2, A_3)$$ (excluding belonging to none or to all three), giving $$6^{10} = 2^{10} 3^{10}$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** **$$\frac{2}{3}$$**. If $$R$$ and $$S$$ have heights $$xh$$ and $$yh$$ ($$x, y > 0, x + y < 1$$), similar triangles give $$\frac{A(R) + A(S)}{A(T)} = 2\bigl[x(1 - x) + y(1 - x - y)\bigr] = \frac{2}{3} - 2\left(x + \frac{y}{2} - \frac{1}{2}\right)^2 - \frac{3}{2}\left(y - \frac{1}{3}\right)^2 \leq \frac{2}{3}$$, attained at $$x = y = \frac{1}{3}$$.
</div>

<div class="textbook-solution" markdown="1">
**A3.** **$$e^d - 1$$**. Since $$a_m(j + 1) + 1 = (a_m(j) + 1)^2$$, induction gives $$a_m(j) + 1 = \left(1 + \frac{d}{2^m}\right)^{2^j}$$. Setting $$m = j = n$$ yields $$a_n(n) = \left(1 + \frac{d}{2^n}\right)^{2^n} - 1 \to e^d - 1$$.
</div>

<div class="textbook-solution" markdown="1">
**A4.** Only **$$87$$**. Since $$a_i$$ is odd for all $$i$$, $$a_i = 3^{a_{i-1}} \equiv 3 \pmod{4}$$ for $$i \geq 2$$, whence $$a_i \equiv 3^3 = 27 \pmod{40}$$ for $$i \geq 3$$ (as $$3^4 \equiv 1 \pmod{40}$$). Finally, because $$3^{20} \equiv 1 \pmod{100}$$ and $$27 \equiv 7 \pmod{20}$$, $$a_i \equiv 3^7 = 2187 \equiv 87 \pmod{100}$$ for all $$i \geq 4$$.
</div>

<div class="textbook-solution" markdown="1">
**A5.** **$$m \in \{3, 4, 7, 8\}$$**. Expanding $$\cos(kx) = \frac{e^{ikx} + e^{-ikx}}{2}$$ shows $$I_m > 0$$ iff $$\sum_{k=1}^m \varepsilon_k k = 0$$ has a solution with $$\varepsilon_k = \pm 1$$. This requires $$\frac{m(m + 1)}{2}$$ to be even, i.e., $$m \equiv 0, 3 \pmod{4}$$, and every such $$m \geq 3$$ is achievable.
</div>

<div class="textbook-solution" markdown="1">
**A6.** **$$g(x) = 6x^2 + 5x + 1$$**. By Parseval's identity, $$\Gamma(p) = \frac{1}{2\pi} \int_0^{2\pi} \lvert p(e^{i\theta}) \rvert^2\,d\theta$$. Factor $$f(x) = (3x + 1)(x + 2)$$ and replace $$x + 2$$ by its reciprocal polynomial $$2x + 1$$, which has identical modulus on $$\lvert z \rvert = 1$$. Thus $$g(x) = (3x + 1)(2x + 1) = 6x^2 + 5x + 1$$ satisfies $$g(0) = 1$$ and $$\Gamma(g^n) = \Gamma(f^n)$$ for all $$n \geq 1$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** Minimum **$$k = 3$$**, achieved by **$$\{-2, -1, 0, 1, 2\}$$** ($$p(x) = x^5 - 5x^3 + 4x$$). By Descartes' rule of signs, a polynomial with at most $$2$$ nonzero terms can have at most $$1$$ positive root, $$1$$ negative root, and $$0$$ (at most $$3$$ distinct real roots), so $$k \geq 3$$.
</div>

<div class="textbook-solution" markdown="1">
**B2.** **$$101^{99}$$** (with $$101$$ prime). By induction, $$f_n(x) = x(x + n)^{n - 1}$$ for all $$n \geq 1$$, since $$f_n(0) = 0$$ and $$\frac{d}{dx}\bigl[x(x + n + 1)^n\bigr] = (n + 1)(x + 1)(x + n + 1)^{n - 1} = (n + 1) f_n(x + 1)$$. Hence $$f_{100}(1) = 101^{99}$$.
</div>

<div class="textbook-solution" markdown="1">
**B3.** Suppose $$a_{m, n} \leq mn$$ for all $$m, n \geq 1$$. For any $$N \geq 1$$, the number of pairs $$(m, n)$$ with $$mn \leq N$$ is $$\sum_{m=1}^N \lfloor N/m \rfloor > N \ln N - N$$. Every such pair has $$a_{m, n} \leq N$$, but at most $$8N$$ entries in the entire array can be $$\leq N$$, yielding a contradiction for large $$N$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** **$$\frac{4}{\pi^2}$$**. Fixing $$p = (\cos\theta, \sin\theta)$$ in the first quadrant, $$R \subset C$$ iff $$q = (x, y)$$ lies in the rectangle $$\lvert x \rvert \leq \cos\theta, \lvert y \rvert \leq \sin\theta$$ of area $$2\sin(2\theta)$$. Averaging over $$\theta \in (0, \pi/2)$$ and dividing by $$\pi$$ gives $$\frac{1}{\pi} \cdot \frac{2}{\pi} \int_0^{\pi/2} 2\sin(2\theta)\,d\theta = \frac{4}{\pi^2}$$.
</div>

<div class="textbook-solution" markdown="1">
**B5.** **$$\sqrt{\frac{\pi}{1985}}\, e^{-3970}$$**. Setting $$a = 1985$$ and $$t = x^2$$ gives $$I = 2 e^{-2a} \int_0^\infty e^{-a(x - x^{-1})^2}\,dx$$. Averaging with the substitution $$x \mapsto x^{-1}$$ and setting $$u = x - x^{-1}$$ yields $$I = e^{-2a} \int_{-\infty}^\infty e^{-a u^2}\,du = \sqrt{\frac{\pi}{1985}}\, e^{-3970}$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Let $$S = \sum_{i=1}^r M_i$$. Group closure implies $$S M_j = S$$ for every $$M_j \in G$$, so $$S^2 = r S$$. Hence $$P = \frac{1}{r} S$$ is idempotent ($$P^2 = P$$), which implies $$\operatorname{rank}(P) = \operatorname{tr}(P) = \frac{1}{r}\sum_{i=1}^r \operatorname{tr}(M_i) = 0$$, so $$S = 0$$.
</div>

</article>

---
layout: page
title: "IMC 2018, Day 2 (25 July 2018)"
lang: en
permalink: /en/de-thi/imc/imc-2018-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2018, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, 25 July 2018 &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 5 problems, numbered from 6 to 10. The problems and the official solutions of all 5 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$k$$ be a positive integer. Find the smallest positive integer $$n$$ for which there exist $$k$$ nonzero vectors $$v_1, \ldots, v_k$$ in $$\mathbb{R}^n$$ such that for every pair $$i, j$$ of indices with $$\vert i - j\vert > 1$$ the vectors $$v_i$$ and $$v_j$$ are orthogonal.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Let $$(a_n)_{n=0}^{\infty}$$ be a sequence of real numbers such that $$a_0 = 0$$ and

$$
a_{n+1}^3 = a_n^2 - 8 \quad \text{for } n = 0, 1, 2, \ldots
$$

Prove that the following series is convergent:

$$
\sum_{n=0}^{\infty} \vert a_{n+1} - a_n\vert. \tag{1}
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Let $$\Omega = \{(x, y, z) \in \mathbb{Z}^3 : y + 1 \geqslant x \geqslant y \geqslant z \geqslant 0\}$$. A frog moves along the points of $$\Omega$$ by jumps of length 1. For every positive integer $$n$$, determine the number of paths the frog can take to reach $$(n, n, n)$$ starting from $$(0, 0, 0)$$ in exactly $$3n$$ jumps.
</div>

<div class="textbook-statement" markdown="1">
**Problem 9.** Determine all pairs $$P(x), Q(x)$$ of complex polynomials with leading coefficient 1 such that $$P(x)$$ divides $$Q(x)^2 + 1$$ and $$Q(x)$$ divides $$P(x)^2 + 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10.** For $$R > 1$$ let $$D_R = \{(a, b) \in \mathbb{Z}^2 : 0 < a^2 + b^2 < R\}$$. Compute

$$
\lim_{R \to \infty} \sum_{(a, b) \in D_R} \frac{(-1)^{a+b}}{a^2 + b^2}.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by Alexey Balitskiy, Moscow Institute of Physics and Technology and M.I.T.*

**Solution.** First we prove that if $$2n + 1 \leqslant k$$ then no sequence $$v_1, \ldots, v_k$$ of vectors can satisfy the condition. Suppose to the contrary that $$v_1, \ldots, v_k$$ are vectors with the required property and consider the vectors

$$
v_1, v_3, v_5, \ldots, v_{2n+1}.
$$

By the condition these $$n + 1$$ vectors should be pairwise orthogonal, but this is not possible in $$\mathbb{R}^n$$.

Next we show a possible construction for every pair $$k, n$$ of positive integers with $$2n \geqslant k$$. Take an orthogonal basis $$(e_1, \ldots, e_n)$$ of $$\mathbb{R}^n$$ and consider the vectors

$$
v_1 = v_2 = e_1, \quad v_3 = v_4 = e_2, \quad \ldots, \quad v_{2n-1} = v_{2n} = e_n.
$$

For every pair $$(i, j)$$ of indices with $$1 \leqslant i, j \leqslant 2n$$ and $$\vert i - j\vert > 1$$ the vectors $$v_i$$ and $$v_j$$ are distinct basis vectors, so they are orthogonal. Evidently the subsequence $$v_1, v_2, \ldots, v_k$$ also satisfies the same property.

Hence, such a sequence of vectors exists if and only if $$2n \geqslant k$$; that is, for a fixed $$k$$, the smallest suitable $$n$$ is $$\left\lceil \dfrac{k}{2} \right\rceil$$.
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by Orif Ibrogimov, National University of Uzbekistan.*

**Solution.** We will estimate the ratio between the terms $$\vert a_{n+2} - a_{n+1}\vert$$ and $$\vert a_{n+1} - a_n\vert$$.

Before doing that, we localize the numbers $$a_n$$; we prove that

$$
-2 \leqslant a_n \leqslant -\sqrt[3]{4} \quad \text{for } n \geqslant 1. \tag{2}
$$

The lower bound simply follows from the recurrence: $$a_n = \sqrt[3]{a_{n-1}^2 - 8} \geqslant \sqrt[3]{-8} = -2$$. The proof of the upper bound can be done by induction: we have $$a_1 = -2 < -\sqrt[3]{4}$$, and whenever $$-2 \leqslant a_n < 0$$, it follows that $$a_{n+1} = \sqrt[3]{a_n^2 - 8} \leqslant \sqrt[3]{2^2 - 8} = -\sqrt[3]{4}$$.

Now compare $$\vert a_{n+2} - a_{n+1}\vert$$ with $$\vert a_{n+1} - a_n\vert$$. By applying $$x^3 - y^3 = (x - y)(x^2 + xy + y^2)$$, $$x^2 - y^2 = (x - y)(x + y)$$ and the recurrence,

$$
(a_{n+2}^2 + a_{n+2} a_{n+1} + a_{n+1}^2) \cdot \vert a_{n+2} - a_{n+1}\vert = \vert a_{n+2}^3 - a_{n+1}^3\vert = \vert(a_{n+1}^2 - 8) - (a_n^2 - 8)\vert = \vert a_{n+1} + a_n\vert \cdot \vert a_{n+1} - a_n\vert.
$$

On the left-hand side we have

$$
a_{n+2}^2 + a_{n+2} a_{n+1} + a_{n+1}^2 \geqslant 3 \cdot 4^{2/3};
$$

on the right-hand side

$$
\vert a_{n+1} + a_n\vert \leqslant 4.
$$

Hence,

$$
\vert a_{n+2} - a_{n+1}\vert \leqslant \frac{4}{3 \cdot 4^{2/3}} \vert a_{n+1} - a_n\vert = \frac{\sqrt[3]{4}}{3} \vert a_{n+1} - a_n\vert.
$$

By a trivial induction it follows that

$$
\vert a_{n+1} - a_n\vert < \left(\frac{\sqrt[3]{4}}{3}\right)^{n-1} \vert a_2 - a_1\vert.
$$

Hence the series $$\sum_{n=0}^{\infty} \vert a_{n+1} - a_n\vert$$ can be majorized by a geometric series with quotient $$\dfrac{\sqrt[3]{4}}{3} < 1$$; that proves that the series converges.
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by Fedor Petrov and Anatoly Vershik, St. Petersburg State University.*

**Solution.** Let $$\Psi = \{(u, v) \in \mathbb{Z}^2 : v \geqslant 0,\; u \geqslant 2v\}$$ *(minor typo in official PDF: writes $$\mathbb{Z}^3$$)*. Notice that the map $$\pi : \Omega \to \Psi$$, $$\pi(x, y, z) = (x + y, z)$$ is a bijection between the two sets; moreover $$\pi$$ projects all allowed paths of the frog to paths inside the set $$\Psi$$, using only unit jump vectors. Hence, we are interested in the number of paths from $$\pi(0, 0, 0) = (0, 0)$$ to $$\pi(n, n, n) = (2n, n)$$ in the set $$\Psi$$, using only jumps $$(1, 0)$$ and $$(0, 1)$$.

For every lattice point $$(u, v) \in \Psi$$, let $$f(u, v)$$ be the number of paths from $$(0, 0)$$ to $$(u, v)$$ in $$\Psi$$ with $$u + v$$ jumps. Evidently we have $$f(0, 0) = 1$$. Extend this definition to the points with $$v = -1$$ and $$2v = u + 1$$ by setting

$$
f(u, -1) = 0, \qquad f(2v - 1, v) = 0. \tag{3}
$$

To any point $$(u, v)$$ of $$\Psi$$ other than the origin, the path can come either from $$(u - 1, v)$$ or from $$(u, v - 1)$$, so

$$
f(u, v) = f(u - 1, v) + f(u, v - 1) \quad \text{for } (u, v) \in \Psi \setminus \{(0, 0)\}. \tag{4}
$$

If we ignore the boundary condition (3), there is a wide family of functions that satisfy (4); namely, for every integer $$c$$, $$(u, v) \mapsto \binom{u + v}{v + c}$$ is such a function, defining this binomial coefficient to be $$0$$ if $$v + c$$ is negative or greater than $$u + v$$.

Along the line $$2v = u + 1$$ we have $$\binom{u + v}{v} = \binom{3v - 1}{v} = 2\binom{3v - 1}{v - 1} = 2\binom{u + v}{v - 1}$$. Hence, the function

$$
f^*(u, v) = \binom{u + v}{v} - 2\binom{u + v}{v - 1}
$$

satisfies (3), (4) and $$f^*(0, 0) = 1$$. These properties uniquely define the function $$f$$, so $$f = f^*$$.

In particular, the number of paths of the frog from $$(0, 0, 0)$$ to $$(n, n, n)$$ is

$$
f(\pi(n, n, n)) = f(2n, n) = \binom{3n}{n} - 2\binom{3n}{n - 1} = \frac{\binom{3n}{n}}{2n + 1}.
$$

*Remark.* There exist direct proofs for the formula $$\binom{3n}{n}/(2n + 1)$$. For instance, we can replicate the well-known proof of the formula for the Catalan numbers using the Cycle Lemma of Dvoretzky and Motzkin (related to the petrol station replenishment problem). See [Wikipedia: Catalan number (Sixth proof)](https://en.wikipedia.org/wiki/Catalan_number#Sixth_proof).
</details>

<details markdown="1">
<summary>Problem 9</summary>

*Proposed by Rodrigo Angelo, Princeton University, and Matheus Secco, PUC, Rio de Janeiro.*

**Solution.** The answer is all pairs $$(1, 1)$$ and $$(P, P + i)$$, $$(P, P - i)$$, where $$P$$ is a non-constant monic polynomial in $$\mathbb{C}[x]$$ and $$i$$ is the imaginary unit.

Notice that if $$P \mid Q^2 + 1$$ and $$Q \mid P^2 + 1$$ then $$P$$ and $$Q$$ are coprime and the condition is equivalent to $$PQ \mid P^2 + Q^2 + 1$$.

**Lemma.** If $$P, Q \in \mathbb{C}[x]$$ are monic polynomials such that $$P^2 + Q^2 + 1$$ is divisible by $$PQ$$, then $$\deg P = \deg Q$$.

*Proof.* Assume for the sake of contradiction that there is a pair $$(P, Q)$$ with $$\deg P \neq \deg Q$$. Among all these pairs, take the one with smallest sum $$\deg P + \deg Q$$ and let $$(P, Q)$$ be such a pair. Without loss of generality, suppose that $$\deg P > \deg Q$$. Let $$S$$ be the polynomial such that

$$
\frac{P^2 + Q^2 + 1}{PQ} = S.
$$

Notice that $$P$$ is a solution of the polynomial equation $$X^2 - QSX + Q^2 + 1 = 0$$ in the variable $$X$$. By Vieta's formulas, the other solution is $$R = QS - P = \dfrac{Q^2 + 1}{P}$$. By $$R = QS - P$$, $$R$$ is indeed a polynomial, and because $$P, Q$$ are monic, $$R = \dfrac{Q^2 + 1}{P}$$ is also monic. Therefore the pair $$(R, Q)$$ satisfies the conditions of the Lemma. Notice that $$\deg R = 2\deg Q - \deg P < \deg P$$, which contradicts the minimality of $$\deg P + \deg Q$$. This contradiction establishes the Lemma.

By the Lemma, we have $$\deg(PQ) = \deg(P^2 + Q^2 + 1)$$ and therefore $$\dfrac{P^2 + Q^2 + 1}{PQ}$$ is a constant polynomial. If $$P$$ and $$Q$$ are constant polynomials, we have $$P = Q = 1$$. Assuming that $$\deg P = \deg Q \geqslant 1$$, as $$P$$ and $$Q$$ are monic, the leading coefficient of $$P^2 + Q^2 + 1$$ is $$2$$ and the leading coefficient of $$PQ$$ is $$1$$, which gives $$\dfrac{P^2 + Q^2 + 1}{PQ} = 2$$. Finally we have $$P^2 + Q^2 + 1 = 2PQ$$ and therefore $$(P - Q)^2 = -1$$, i.e. $$Q = P + i$$ or $$Q = P - i$$. It is easy to check that these pairs are indeed solutions of the problem.
</details>

<details markdown="1">
<summary>Problem 10</summary>

*Proposed by Rodrigo Angelo, Princeton University, and Matheus Secco, PUC, Rio de Janeiro.*

**Solution.** Define $$E_R = \{(a, b) \in \mathbb{Z}^2 \setminus \{(0, 0)\} : a^2 + b^2 < R \text{ and } a + b \text{ is even}\}$$. Then

$$
\sum_{(a, b) \in D_R} \frac{(-1)^{a+b}}{a^2 + b^2} = 2 \sum_{(a, b) \in E_R} \frac{1}{a^2 + b^2} - \sum_{(a, b) \in D_R} \frac{1}{a^2 + b^2}. \tag{5}
$$

But $$a + b$$ is even if and only if one can write $$(a, b) = (m - n, m + n)$$, and such $$m, n$$ are unique. Notice also that $$a^2 + b^2 = (m - n)^2 + (m + n)^2 = 2m^2 + 2n^2$$, hence $$a^2 + b^2 < R$$ if and only if $$m^2 + n^2 < R/2$$. With that we get:

$$
2 \sum_{(a, b) \in E_R} \frac{1}{a^2 + b^2} = 2 \sum_{(m, n) \in D_{R/2}} \frac{1}{(m - n)^2 + (m + n)^2} = \sum_{(m, n) \in D_{R/2}} \frac{1}{m^2 + n^2}. \tag{6}
$$

Replacing (6) in (5), we obtain

$$
\sum_{(a, b) \in D_R} \frac{(-1)^{a+b}}{a^2 + b^2} = - \sum_{R/2 \leqslant a^2 + b^2 < R} \frac{1}{a^2 + b^2},
$$

where the second sum is evaluated for $$a$$ and $$b$$ integers.

Denote by $$N(r)$$ the number of lattice points in the open disk $$x^2 + y^2 < r^2$$. Along the circle with radius $$r$$ with $$\sqrt{R/2} \leqslant r < \sqrt{R}$$, there are $$N(r + 0) - N(r - 0)$$ lattice points; each of them contributes $$\dfrac{1}{r^2}$$ in the sum. So we can rewrite the sum as a Stieltjes integral:

$$
\sum_{R/2 \leqslant a^2 + b^2 < R} \frac{1}{a^2 + b^2} = \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{1}{r^2}\,dN(r).
$$

It is well-known that $$N(r) = \pi r^2 + O(r)$$. (Putting a unit square around each lattice point, these squares cover the disk with radius $$r - 1$$ and lie inside the disk with radius $$r + 1$$, so their total area is between $$\pi(r - 1)^2$$ and $$\pi(r + 1)^2$$.) By integrating by parts,

$$
\begin{aligned}
\int_{\sqrt{R/2}}^{\sqrt{R}} \frac{1}{r^2}\,dN(r) &= \left[\frac{1}{r^2} N(r)\right]_{\sqrt{R/2}}^{\sqrt{R}} + \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{2}{r^3} N(r)\,dr \\
&= \left[\frac{\pi r^2 + O(r)}{r^2}\right]_{\sqrt{R/2}}^{\sqrt{R}} + 2 \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{\pi r^2 + O(r)}{r^3}\,dr \\
&= 2\pi \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{dr}{r} + O\bigl(1/\sqrt{R}\bigr) = \pi \log 2 + O\bigl(1/\sqrt{R}\bigr).
\end{aligned}
$$

Therefore,

$$
\lim_{R \to \infty} \sum_{(a, b) \in D_R} \frac{(-1)^{a+b}}{a^2 + b^2} = -\lim_{R \to \infty} \sum_{R/2 \leqslant a^2 + b^2 < R} \frac{1}{a^2 + b^2} = -\lim_{R \to \infty} \int_{\sqrt{R/2}}^{\sqrt{R}} \frac{1}{r^2}\,dN(r) = -\pi \log 2.
$$
</details>

<p class="mp-credit">Source: IMC 2018, Blagoevgrad, Bulgaria, Day 2, July 25, 2018, Questions and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

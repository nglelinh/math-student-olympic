---
layout: page
title: "Chapter 8: Algebra III (Basics on Polynomials) — A Brief IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch08-algebra-3/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 8: Algebra III</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 8 &middot; Pages 65–70
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Polynomials often make for interesting problems because by their very nature, they exist on the crossroads of algebra and analysis; those who enjoy algebraic geometry might also add this field into the mix. In many problems about polynomials, one requires ideas from at least two of these fields; a dichotomy which is reflected in both the introductory texts and the problems themselves.

## 8.1 Basics on polynomials

A *monomial* is a term of the form $$ax^n$$ with $$n \geqslant 0$$ and typically $$a \in k$$ with $$k \in \{\mathbb{Z}, \mathbb{Q}, \mathbb{R}, \mathbb{C}\}$$. A *polynomial* is a finite linear combination of monomials. All non-zero polynomials have a *degree*, which is defined as the largest power of $$x$$ whose coefficient is non-zero; one typically writes $$\deg(0) = -\infty$$. We can do division with remainder.

**Lemma 8.1.** *Let $$k$$ be a field and let $$p(x), g(x) \in k[x]$$ (with $$g \neq 0$$). Then there exist unique polynomials $$q(x), r(x) \in k[x]$$ with $$\deg(r) < \deg(g)$$ such that $$p(x) = q(x)g(x) + r(x)$$. In particular, we see that $$x - a$$ is a divisor of $$p(x) - p(a)$$ for any $$a \in k$$.*

The above can be used to show that the ring $$k[x]$$ is always a principal ideal domain. By the above, the number of zeroes of a non-zero polynomial is bounded from above by its degree. If $$p(x) \in \mathbb{R}[x]$$ and $$\alpha \in \mathbb{C}$$ is a zero of $$p$$, then so is $$\overline{\alpha}$$. As a result, a real polynomial of odd degree must have at least one real zero. The following is more specific to $$\mathbb{C}$$.

**Theorem 8.2 (Fundamental Theorem of Algebra).** *A polynomial in $$\mathbb{C}[X]$$ of degree $$n \geqslant 0$$ can be written as $$c(x - r_1) \cdots (x - r_n)$$ for certain $$r_1, \dots, r_n \in \mathbb{C}$$, unique up to reordering.*

The number of times a certain complex number appears in the multiset $$\{r_1, \dots, r_n\}$$ is called the *multiplicity* of the zero at that point. Given the zeroes $$r_1, \dots, r_n$$ of a polynomial, it is easy to reconstruct its coefficients using symmetric polynomials, which is illustrated by the example

$$(x - a)(x - b)(x - c) = x^3 - (a + b + c)x^2 + (ab + bc + ca)x - abc.$$

It follows from all the above that a polynomial of degree $$n$$ is uniquely determined by its values at $$n + 1$$ different points.

---

## 8.2 Examples

**Example 8.3.** Determine all polynomials $$P$$ satisfying $$P(0) = 1$$ and $$P(x^2 + 1) = P(x)^2 + 1$$.

*Solution.* Define the sequence $$a_0 = 0$$ and $$a_{n+1} = a_n^2 + 1$$ for all $$n \geqslant 0$$. We claim that $$P(a_n) = a_n^2 + 1$$ for all $$n \geqslant 0$$. Indeed, $$P(0) = 0^2 + 1$$ and if this holds for a given $$n$$, then we compute that

$$P(a_{n+1}) = P(a_n^2 + 1) = P(a_n)^2 + 1 = (a_n^2 + 1)^2 + 1 = a_{n+1}^2 + 1;$$

proving our claim by induction. This means that the polynomial $$Q(x) = P(x) - x^2 - 1$$ satisfies $$Q(a_n) = 0$$ for all $$n \geqslant 0$$. However, only the zero polynomial can have infinitely many zeroes. As such, $$Q = 0$$ and hence $$P(x) = x^2 + 1$$. One checks that this polynomial indeed satisfies the given equation tautologically, showing that it is the only one. $$\triangle$$

**Example 8.4.** Determine all real polynomials $$p(x)$$ of degree $$n \geqslant 0$$ such that

$$(n - 2)p'(x)p''(x) = np(x)p'''(x)$$

for all $$x \in \mathbb{R}$$.

*Solution.* If $$n \leqslant 1$$, then both sides of the equation vanish. If $$n = 2$$, then the same happens, as $$n - 2 = 0$$ and $$p''' = 0$$ in that case. We thus henceforth assume that $$n \geqslant 3$$.

Consider the functions $$f(x) = (n - 2)\log p(x)$$ and $$g(x) = n\log p''(x)$$. We claim that $$f'(x) = g'(x)$$ for all $$x \in \mathbb{R}$$. Indeed, we compute that

$$f'(x) = (n - 2)\frac{p'(x)}{p(x)} \qquad \text{and} \qquad g'(x) = n\frac{p'''(x)}{p''(x)}.$$

Therefore, we find that

$$f'(x) = g'(x) \iff (n - 2)\frac{p'(x)}{p(x)} = n\frac{p'''(x)}{p''(x)} \iff (n - 2)p'(x)p''(x) = np(x)p'''(x);$$

this is precisely our assumption. We conclude that $$f(x) = g(x) + c$$ for a certain fixed $$c \in \mathbb{R}$$. In other words,

$$f(x) - g(x) = c \iff (n - 2)\log p(x) - n\log p''(x) = c \iff \log\left(\frac{p(x)^{n-2}}{p''(x)^n}\right) = c.$$

We claim that for some constant $$C \in \mathbb{R}$$, it must hold that $$p(x)^{n-2} = Cp''(x)^n$$ for all $$x \in \mathbb{R}$$. Let $$\alpha \in \mathbb{C}$$ be any root of either side of the equation with multiplicity $$d$$. Then the left hand side implies that $$n - 2 \mid d$$, whereas the right hand side yields that $$n \mid d$$.

If $$n$$ is odd, these two relations imply that $$n(n - 2) \mid d$$ and as $$d \leqslant n(n - 2)$$ as this is the degree of the polynomial on both sides, equality must follow. This shows that $$p(x) = a(x - b)^n$$ for some $$a, b \in \mathbb{R}$$ and we leave it to the reader to check that such polynomials always satisfy the given equation.

If $$n$$ is even, then using similar reasoning we find that $$d$$ must be either $$n(n - 2)$$ or $$n(n - 2)/2$$. The former option is identical to the case treated above, so suppose we are in the latter. Then there must be two distinct roots of multiplicity $$n(n - 2)/2$$, so that $$p(x) = a(x - b)^{n/2}(x - \overline{b})^{n/2}$$ for some $$a \in \mathbb{R}$$ and $$b \in \mathbb{C}$$. One checks again that such polynomials always satisfy the given equation, solving the problem. $$\triangle$$

---

## 8.3 Exercises

**Problem 8.1.** Prove that $$x^2 + x + 1$$ divides $$x^{2n} + x^n + 1$$ if and only if $$n$$ is not divisible by $$3$$.

**Problem 8.2.** Determine all polynomials $$p(x) \in \mathbb{R}[x]$$ satisfying $$p(x^2) = p(x) \cdot p(x + 2)$$.

**Problem 8.3.** Let $$a, b, c$$ be the roots of $$p(x) = 3x^3 - 14x^2 + x + 62$$. Determine

$$\frac{1}{a + 3} + \frac{1}{b + 3} + \frac{1}{c + 3}.$$

**Problem 8.4.** Let $$a_0, \dots, a_n > 0$$. Prove that the polynomial

$$p(x) = x^{n+1} - a_n x^n - \dots - a_1 x - a_0$$

has a unique positive zero.

**Problem 8.5.** Define the function $$f : \mathbb{N} \to \mathbb{N}$$ by $$f(n) = 1! + 2! + \dots + n!$$. Determine polynomials $$p(x), q(x) \in \mathbb{Z}[x]$$ such that $$f(n + 2) = p(n)f(n + 1) + q(n)f(n)$$ for all $$n \in \mathbb{N}$$.

**Problem 8.6.** What is the smallest number of non-zero coefficients a degree $$5$$ polynomial $$p(x) \in \mathbb{Z}[x]$$ can have such that all its zeroes are real?

**Problem 8.7.** Does there exist an infinite sequence of non-zero reals $$a_0, a_1, \dots$$ such that for each $$n \geqslant 1$$, the polynomial $$p_n(x) = a_0 + a_1 x + \dots + a_n x^n$$ has $$n$$ distinct real zeroes?

**Problem 8.8.** Consider all lines that intersect the graph of $$p(x) = 2x^4 + 7x^3 + 3x - 5$$ in four distinct points with $$x$$-coordinates $$x_1, x_2, x_3, x_4$$. Prove that $$x_1 + x_2 + x_3 + x_4$$ is independent of the choice of such a line. What is its value?

**Problem 8.9.** Let $$a, b, c$$ denote the three real zeroes of $$p(x) = 5x^3 + 4x^2 - 8x + 6$$. Determine

$$a(1 + b + c) + b(1 + a + c) + c(1 + a + b).$$

**Problem 8.10.** Does there exist a polynomial $$p(x) \in \mathbb{R}[x]$$ such that $$p(1/k) = (k + 2)/k$$ for all positive integers $$k$$? What about $$p(k) = 1/(2k + 1)$$?

**Problem 8.11.** Determine all triples of complex numbers $$x, y, z \in \mathbb{C}$$ satisfying

$$\begin{cases} x + y + z = 3; \\ x^2 + y^2 + z^2 = 11; \\ x^3 + y^3 + z^3 = 27. \end{cases}$$

**Problem 8.12.** Let $$a_1, \dots, a_n$$ and $$b_1, \dots, b_n$$ be complex numbers. Consider the $$n \times n$$-array of numbers with the number $$a_i + b_j$$ in cell $$(i, j)$$ for all $$1 \leqslant i, j \leqslant n$$. Suppose that the product of all numbers in any given row is independent from the choice of this row. Prove that the product of the numbers in any given column is also independent from the choice of the column.

**Problem 8.13.** Suppose that the product of two of the roots of the polynomial $$x^4 - 18x^3 + kx^2 + 200x - 1984$$ is equal to $$-32$$. Determine $$k$$.

**Problem 8.14.** In a tournament, $$n$$ teams each play one game against every other team; no game can end in a draw. Let $$w_i$$ be the number of wins of team $$i$$ and let $$\ell_i$$ denote the number of losses. Prove that $$\sum_{i=1}^{n} w_i^2 = \sum_{i=1}^{n} \ell_i^2$$.

**Problem 8.15.** On a blackboard, some numbers are written. A move consists of choosing two of them, say $$a$$ and $$b$$, and replacing them by $$2ab - a - b + 1$$. If we start with the numbers $$49/1, 49/2, \dots, 49/97$$, what possibilities are there for the final number on the board? And what if we start with $$1/2016, 2/2016, \dots, 2015/2016$$?

**Problem 8.16.** Prove that for all $$\lvert x \rvert < 1$$,

$$\sum_{k=0}^{\infty} x^k \frac{1 + x^{2k+2}}{(1 - x^{2k+2})^2} = \sum_{k=0}^{\infty} (-1)^k \frac{x^k}{(1 - x^{k+1})^2}.$$

**Problem 8.17.** Let $$p(x) = (x - 1)(x - 2)(x - 3)$$. How many $$q \in \mathbb{R}[x]$$ are there with the property that for some polynomial $$r(x)$$ of degree at most $$3$$, it holds that $$p(q(x)) = p(x) \cdot r(x)$$?

**Problem 8.18.** Let $$p(x) \in \mathbb{C}[x]$$ be a polynomial with the property that $$p'(x)$$ has at least two distinct zeroes. Prove that

$$\inf_{r \in \mathbb{R}} \max\{\lvert z - w \rvert : p(z) = p(w) = r\} > 0.$$

**Problem 8.19.** Can we find polynomials $$a(x), b(x), c(y)$$ and $$d(y)$$ such that

$$1 + xy + x^2y^2 = a(x)c(y) + b(x)d(y)?$$

**Problem 8.20.** Let $$p(x) \in \mathbb{R}[x]$$ be a polynomial with the property that $$p(x) \geqslant 0$$ for all $$x \in \mathbb{R}$$. Prove that there exist polynomials $$f_1, \dots, f_k \in \mathbb{R}[x]$$ such that

$$p(x) = \sum_{j=1}^{k} f_j(x)^2.$$

**Problem 8.21.** Determine all polynomials $$p(x) \in \mathbb{R}[x]$$ of degree $$n \geqslant 2$$ with the property that there exist real $$r_1 < \dots < r_n$$ with $$p(r_i) = 0$$ for all $$1 \leqslant i \leqslant n$$ and $$p'((r_i + r_{i+1})/2) = 0$$ for all $$1 \leqslant i < n$$.

**Problem 8.22. (∗)** For any polynomial $$p(x) \in \mathbb{R}[x]$$, let $$\Gamma(p)$$ denote the sum of the squares of its coefficients. Given $$f(x) = 3x^2 + 7x + 2$$, determine a polynomial $$g(x)$$ with $$g(0) = 1$$ and the property that $$\Gamma(g^n) = \Gamma(f^n)$$ for all $$n \geqslant 1$$.

---

## 8.4 IMC Problems

**Problem 8.23. (1994)** Let $$A$$ and $$B$$ be real $$n \times n$$ matrices. Assume that there exist $$n + 1$$ distinct real numbers $$t_0, \dots, t_n$$ such that the matrices $$A + t_i B$$ are nilpotent for all $$0 \leqslant i \leqslant n$$. Prove that both $$A$$ and $$B$$ must be nilpotent themselves.

**Problem 8.24. (1995)** Let $$p(x) \in \mathbb{C}[x]$$ be a polynomial of degree $$n$$ all of whose zeroes lie on the complex unit circle. Prove that all the roots of the polynomial $$2xp'(x) - np(x)$$ also lie on the unit circle.

**Problem 8.25. (1998)** Let $$p(x) \in \mathbb{R}[x]$$ be a polynomial of degree $$n$$ with only real zeroes. Prove that for all $$x \in \mathbb{R}$$, it holds that $$(n - 1)p'(x)^2 \geqslant np(x)p''(x)$$. When does equality hold?

**Problem 8.26. (1998)** Let $$P$$ be the set of real polynomials of degree at most $$3$$ with the property that $$\lvert f(\pm 1) \rvert \leqslant 1$$ and $$\lvert f(\pm 1/2) \rvert \leqslant 1$$. Determine $$\sup_{f \in P} \max_{x \in [-1, 1]} \lvert f''(x) \rvert$$.

**Problem 8.27. (2000)** Let $$p(x) = x^5 + x$$ and $$q(x) = x^5 + x^2$$. Determine all pairs of distinct complex numbers $$w, z \in \mathbb{C}$$ such that $$p(w) = p(z)$$ and $$q(w) = q(z)$$.

**Problem 8.28. (2000)** Let $$p$$ be a complex polynomial of degree $$n \geqslant 1$$. Prove that there are at least $$n + 1$$ distinct $$z \in \mathbb{C}$$ such that $$p(z) \in \{0, 1\}$$.

**Problem 8.29. (2001)** Let $$k$$ be a positive integer and let $$p(x)$$ be a polynomial of degree $$n$$, each of whose coefficients is taken from the set $$\{0, \pm 1\}$$, which is also required to be divisible by $$(x - 1)^k$$. Let $$q$$ be a prime such that $$q\log(n + 1) < k\log(q)$$. Prove that the complex $$q$$-th roots of unity are roots of $$p(x)$$.

**Problem 8.30. (2001)** Suppose that for some positive integer $$k$$, the polynomial $$1 + x + \dots + x^k$$ is written as the product of two real polynomials with non-negative coefficients. Prove that all coefficients from both polynomials in the factorisation are taken from the set $$\{0, 1\}$$.

**Problem 8.31. (2003)(∗)** Let $$f(z) = a_n z^n + \dots + a_1 z + a_0 \in \mathbb{R}[z]$$. Prove that if all roots $$z$$ of $$f$$ satisfy $$\Re(z) < 0$$, then $$a_k a_{k+3} < a_{k+1} a_{k+2}$$ for all $$0 \leqslant k \leqslant n - 3$$.

**Problem 8.32. (2004)** Let $$p(x) = x^2 - 1$$. How many distinct real solutions does the equation $$(p \circ p \circ \dots \circ p)(x) = 0$$ have, where we compose $$p$$ with itself $$2004$$ times?

**Problem 8.33. (2005)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a function with the property that $$f(x)^n \in \mathbb{R}[x]$$ for all $$n \geqslant 2$$. Prove that $$f \in \mathbb{R}[x]$$.

**Problem 8.34. (2007)** Call a polynomial $$p(x_1, \dots, x_k)$$ *good* if there exist real $$2 \times 2$$-matrices $$A_1, \dots, A_k$$ such that

$$p(x_1, \dots, x_k) = \det\left(\sum_{i=1}^{k} x_i A_i\right).$$

Find all values of $$k$$ for which all homogeneous polynomials with $$k$$ variables of degree $$2$$ are good.

**Problem 8.35. (2007)(∗)** Let $$f(x) \in \mathbb{R}[x]$$ be a non-zero polynomial. Define the sequence $$f_0, f_1, \dots$$ of polynomials by $$f_0 = f$$ and $$f_{n+1} = f_n + f'_n$$ for every $$n \geqslant 0$$. Prove that there exists some $$N \in \mathbb{N}$$ such that for every $$n \geqslant N$$, all roots of $$f_n$$ are real.

**Problem 8.36. (2008)** Let $$V$$ be the real vector space of all real polynomials in one variable and let $$P : V \to \mathbb{R}$$ be a linear map. Suppose that for all $$f, g \in V$$ with $$P(fg) = 0$$, we have either $$P(f) = 0$$ or $$P(g) = 0$$. Prove that there exist $$x_0, c \in \mathbb{R}$$ such that $$P(f) = cf(x_0)$$ for all $$f \in V$$.

**Problem 8.37. (2008)** Let $$n, k \in \mathbb{N}$$ and suppose that the polynomial $$x^{2k} - x^k + 1$$ divides $$x^{2n} + x^n + 1$$. Prove that also $$x^{2k} + x^k + 1$$ divides $$x^{2n} + x^n + 1$$.

**Problem 8.38. (2009)(∗)** Let $$p(z) = a_0 + a_1 z + \dots + a_n z^n$$ be a complex polynomial. Suppose that $$1 = c_0 \geqslant c_1 \geqslant \dots \geqslant c_n \geqslant 0$$ is a sequence of real numbers satisfying $$2c_k \leqslant c_{k-1} + c_{k+1}$$ for all $$1 \leqslant k \leqslant n - 1$$. Define $$q(z) = c_0 a_0 + c_1 a_1 z + \dots + c_n a_n z^n$$. Prove that

$$\max_{\lvert z \rvert \leqslant 1} \lvert q(z) \rvert \leqslant \max_{\lvert z \rvert \leqslant 1} \lvert p(z) \rvert.$$

**Problem 8.39. (2010)** Suppose that for a function $$f : \mathbb{R} \to \mathbb{R}$$ and real numbers $$a < b$$, one has $$f(x) = 0$$ for all $$x \in (a, b)$$. Prove that $$f(x) = 0$$ for all $$x \in \mathbb{R}$$ if

$$\sum_{k=0}^{p-1} f\left(y + \frac{k}{p}\right) = 0$$

for every prime number $$p$$ and every $$y \in \mathbb{R}$$.

**Problem 8.40. (2012)** Homer Simpson and Albert Einstein are playing a game. They take turns choosing a coefficient $$a_i$$ of the polynomial $$p(x) = x^{2012} + a_{2011} x^{2011} + \dots + a_1 x + a_0$$ and assigning it some real value. Once a coefficient has been assigned, it can never be changed again. Homer starts and it is his goal to ensure that $$p(x)$$ is divisible by some agreed upon polynomial $$m(x)$$. Who has the winning strategy for $$m(x) = x - 2012$$? And what about $$m(x) = x^2 + 1$$?

**Problem 8.41. (2014)** Let $$n \geqslant 1$$ be an integer. Prove that we can find $$a_0, \dots, a_n > 0$$ such that for every choice of signs, the polynomial $$\pm a_n x^n \pm a_{n-1} x^{n-1} \pm \dots \pm a_1 x \pm a_0$$ has precisely $$n$$ distinct real zeroes.

**Problem 8.42. (2015)(∗)** Let $$n$$ be a positive integer and let $$p(x) \in \mathbb{Z}[x]$$ be a polynomial of degree $$n$$. Prove that $$\max_{0 \leqslant x \leqslant 1} \lvert p(x) \rvert > 1/e^n$$.

**Problem 8.43. (2017)(∗)** Let $$k, n \in \mathbb{N}$$ with $$n \geqslant k^2 - 3k + 3$$, and let $$f(z) = z^{n-1} + c_{n-2} z^{n-2} + \dots + c_0$$ be a complex polynomial such that $$c_i c_j = 0$$ whenever $$i + j = n - 2$$. Prove that $$f(z)$$ and $$z^n - 1$$ have at most $$n - k$$ common roots.

**Problem 8.44. (2017)(∗)** Let $$p(x) \in \mathbb{R}[x]$$ be non-constant. For every $$n \in \mathbb{N}$$, define $$q_n(x) = (x + 1)^n p(x) + x^n p(x + 1)$$. Prove that there are only finitely many $$n$$ for which all roots of $$q_n(x)$$ are real.

**Problem 8.45. (2019)(∗)** Determine all pairs $$p(x), q(x)$$ of monic complex polynomials such that $$p(x)$$ divides $$q(x)^2 + 1$$ and $$q(x)$$ divides $$p(x)^2 + 1$$.

**Problem 8.46. (2020)(∗)** A polynomial $$p(x) \in \mathbb{R}[x]$$ satisfies the equation $$p(x + 1) - p(x) = x^{100}$$ for all $$x \in \mathbb{R}$$. Prove that $$p(1 - t) \geqslant p(t)$$ for all $$0 \leqslant t \leqslant 1/2$$.

**Problem 8.47. (2021)** Let $$D \subset \mathbb{C}$$ be an open set containing the closed unit disk $$\{z : \lvert z \rvert \leqslant 1\}$$. Let $$f : D \to \mathbb{C}$$ be a holomorphic function and let $$p(z)$$ be a monic polynomial. Prove that

$$\lvert f(0) \rvert \leqslant \max_{\lvert z \rvert = 1} \lvert f(z)p(z) \rvert.$$

**Problem 8.48. (2023)** Find all polynomials $$P$$ in two variables with real coefficients satisfying the identity

$$P(x, y)P(z, t) = P(xz - yt, xt + yz).$$

</article>

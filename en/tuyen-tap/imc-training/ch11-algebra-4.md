---
layout: page
title: "Chapter 11: Algebra IV — IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch11-algebra-4/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 11: Algebra IV</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 11 &middot; Pages 87–90
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

We conclude our treatment of algebra by discussing some somewhat more advanced ideas surrounding the theory of polynomials that can sometimes be useful to settle subtle questions about these rich objects.

## 11.1 Advanced ideas on polynomials

We know that $$n + 1$$ distinct values uniquely determine a degree $$n$$ polynomial. Explicitly, given $$x_0, \dots, x_n \in \mathbb{C}$$ and $$y_0, \dots, y_n \in \mathbb{C}$$, the Lagrange-polynomial

$$p(x) = \sum_{i=0}^n y_i \prod_{\substack{0 \leqslant j \leqslant n \\ j \neq i}} \frac{x - x_j}{x_i - x_j}$$

satisfies $$p(x_i) = y_i$$ for all $$0 \leqslant i \leqslant n$$. More analytically, we can take derivatives of polynomials. If $$p(x) = c(x - r_1) \cdots (x - r_n)$$ as above, then by the product rule,

$$p'(x) = p(x) \sum_{i=1}^n \frac{1}{x - r_i}.$$

From this, it follows that if $$\alpha$$ is a zero of $$p$$ with multiplicity $$k \geqslant 1$$, then $$\alpha$$ is a zero of $$p'$$ with multiplicity $$k - 1$$. We have the following theorem.

**Theorem 11.1.** *(Gauss-Lucas Theorem)* *For $$p \in \mathbb{C}[x]$$, the zeroes of $$p'$$ are contained in the convex hull of the zeroes of $$p$$.*

The space of polynomials of bounded degree is a vector space; it is possible to apply some knowledge from linear algebra to these spaces!

Finally, we remark that polynomials with integer coefficients, those $$p(x) \in \mathbb{Z}[x]$$, allow for very interesting number theoretical applications. The most basic observation is that

$$a \equiv b \pmod{n} \implies p(a) \equiv p(b) \pmod{n}.$$

Phrased differently, this says that for any $$a, b \in \mathbb{Z}$$, it holds that

$$a - b \mid p(a) - p(b).$$

For example, if both $$p(0)$$ and $$p(1)$$ are odd, then $$p$$ cannot have any integral zeroes, simply because all its values must be odd. If $$g(x) \in \mathbb{Z}[x]$$ is monic and we divide $$p$$ by $$g$$ with remainder, then both $$q(x)$$ and $$r(x)$$ from polynomial division have integral coefficients as well. In particular, the polynomial

$$\frac{p(x) - p(a)}{x - a}$$

is also a member of $$\mathbb{Z}[x]$$, which is sometimes useful to know. Finally, we remark that if it is known that $$p(a_i) = 0$$ for some $$\{a_1, \dots, a_k\}$$, then

$$(x - a_1) \dots (x - a_k) \mid p(x);$$

this can have striking applications to the possible values $$p(x)$$ can take for a given $$x$$.

## 11.2 Examples

**Example 11.2.** Does there exist some $$p(x) \in \mathbb{Z}[x]$$ such that $$p(0)p(2) = -2$$?

**Solution:** By the above, it follows that $$2 \mid p(2) - p(0)$$, so $$p(0)$$ and $$p(2)$$ must have the same parity. If they are both odd, so is their product; so they must both be even. However, then their product is a multiple of $$4$$, and thus in particular not $$-2$$. Such a polynomial can therefore not exist. $$\triangle$$

**Example 11.3.** Does there exist some polynomial $$p(x) \in \mathbb{Z}[x]$$ such that

$$p(0) = 2, \quad p(2) = 4 \quad \text{and} \quad p(4) = 18?$$

**Solution:** Suppose that $$p \in \mathbb{Z}[x]$$ is such that $$p(0) = 2$$ and $$p(2) = 4$$. Let $$q(x) = p(x) - x - 2 \in \mathbb{Z}[x]$$. Then by construction, $$q(0) = q(2) = 0$$ and as such,

$$x(x - 2) \mid q(x) = p(x) - x - 2.$$

Plugging in $$x = 4$$ now yields that $$8 \mid p(4) - 6$$, so in particular $$p(4) \neq 18$$. $$\triangle$$

## 11.3 Exercises

**Problem 11.1.** *Let $$p(x) \in \mathbb{Z}[x]$$ be a polynomial such that the equation $$p(x) = 1$$ has three distinct integer solutions. Prove that $$p$$ does not have any integer zeroes.*

**Problem 11.2.** *Let $$p(x) \in \mathbb{Z}[x]$$ be a polynomial with $$p(1) = 44$$, $$p(5) = 0$$ and $$p(9) = -12$$. Prove that $$p(12)$$ is divisible by $$231$$.*

**Problem 11.3.** *Let $$p(x) \in \mathbb{Z}[x]$$ be a polynomial with the property that there exist four distinct $$a, b, c, d \in \mathbb{Z}$$ such that $$p(a) = p(b) = p(c) = p(d) = 5$$. Prove that there exists no integer such that $$p(k) = 8$$.*

**Problem 11.4.** *Let $$p(x) \in \mathbb{Z}[x]$$ be a polynomial with $$p(1) = 4$$, $$p(5) = 16$$ and $$p(9) = 60$$. Prove that $$p$$ does not have an integral zero.*

**Problem 11.5.** *Let $$p(x)$$ be the unique degree $$n$$ polynomial satisfying $$p(k) = 2^k$$ for all integers $$0 \leqslant k \leqslant n$$. Determine $$p(n + 1)$$.*

**Problem 11.6.** *Let $$p(x) \in \mathbb{R}[x]$$ be the unique degree $$n$$ polynomial satisfying $$p(k) = k/(k + 1)$$ for all integers $$0 \leqslant k \leqslant n$$. Determine $$p(n + 1)$$.*

**Problem 11.7.** *Let $$r, s$$ and $$t$$ be the three zeroes of some cubic polynomial $$p$$. Now let $$q$$ be the unique cubic polynomial satisfying $$q(r) = s + t$$, $$q(s) = t + r$$ and $$q(t) = r + s$$. Express $$q(0)$$ in the coefficients of $$p$$.*

**Problem 11.8.** *Let $$a, b, c \in \mathbb{R}$$ and let $$p$$ be the unique quadratic polynomial with $$p(a) = bc$$, $$p(b) = ca$$ and $$p(c) = ab$$. Determine $$p(a + b + c)$$.*

**Problem 11.9.** *Let $$p(x) \in \mathbb{Z}[x]$$ be such that $$p(x)$$ and $$p(p(p(x)))$$ share a common zero. Show that they even share a common integral zero.*

**Problem 11.10.** *Let $$a_1, \dots, a_n$$ be distinct integers for some $$n \geqslant 2$$. Prove that the polynomial $$p(x) = (x - a_1) \cdots (x - a_n) - 1$$ is irreducible in $$\mathbb{Z}[x]$$.*

**Problem 11.11.** *Let $$p(x) \in \mathbb{Z}[x]$$ be a degree $$5$$ polynomial satisfying $$p(0) = 100$$, $$p(1) = 105$$, $$p(2) = 110$$, $$p(3) = 115$$ and $$p(4) > 0$$. Determine the smallest possible value of $$p(4)$$.*

**Problem 11.12.** *Let $$n \geqslant 1$$ be an integer. Determine all polynomials $$p(x) \in \mathbb{Z}[x]$$ of degree $$n$$ such that $$p(p(x)) = p(x^n) + p(x) - 1$$.*

**Problem 11.13.** *Let $$p(x) \in \mathbb{Z}[x]$$ be a monic polynomial such that $$\lvert p(0) \rvert$$ is not a square. Prove that the polynomial $$p(x^2)$$ is irreducible in $$\mathbb{Z}[x]$$.*

**Problem 11.14.** *Let $$p(x) \in \mathbb{Z}[x]$$ be a polynomial with the property that for two distinct $$c, d \in \mathbb{Z}$$ it holds that $$p(c) = d$$ and $$p(d) = c$$. Prove that the equation $$p(x) = x$$ has at most one integer solution.*

**Problem 11.15.** *Consider $$a_1, a_2, a_3 \in \mathbb{Z}$$ and set $$a_4 = a_1$$. Prove that there exists no polynomial $$p(x) \in \mathbb{Z}[x]$$ with the property that $$p(a_i) = a_{i+1}$$ for $$i \in \{1, 2, 3\}$$.*

**Problem 11.16.** *Determine all natural numbers $$n$$ with the property that there exists some polynomial $$p \in \mathbb{Z}[x]$$ such that for all positive divisors $$d \mid n$$, it holds that $$p(d) = (n/d)^2$$.*

**Problem 11.17.** *Let $$p(x) \in \mathbb{Z}[x]$$ be a monic polynomial of degree $$4$$. Let $$r_1, r_2, r_3, r_4$$ denote its zeroes and suppose that $$r_1 + r_2 \in \mathbb{Q}$$, whereas $$r_1 + r_2 \neq r_3 + r_4$$. Prove that also $$r_1 r_2 \in \mathbb{Q}$$.*

**Problem 11.18. (*)** *Let $$p(x) \in \mathbb{Z}[x]$$ be a polynomial and let $$m \neq 0$$ be an integer. Define the sequence $$(a_n)$$ by setting $$a_1 = m$$ and $$a_{n+1} = p(a_n)$$ for all $$n \geqslant 1$$. Suppose that $$a_n \neq 0$$ and that $$a_n \mid a_{n+1}$$ for all $$n \geqslant 1$$. Prove that if all $$a_i$$ are distinct, it must hold that $$p(0) = 0$$. Also show that if $$p(0) \neq 0$$, then the sequence eventually becomes periodic with period $$1$$ or $$2$$.*

**Problem 11.19. (*)** *Let $$p(x) \in \mathbb{Z}[x]$$ be a polynomial with the property that for any integer $$n \geqslant 1$$, it holds that $$p(n) > n$$. Define the sequence $$(a_n)$$ by setting $$a_1 = 1$$ and $$a_{n+1} = p(a_n)$$ for all $$n \geqslant 1$$. Suppose that for any $$m \in \mathbb{N}$$, there exists some $$n \geqslant 1$$ such that $$m \mid a_n$$. Prove that $$p(x) = x + 1$$.*

**Problem 11.20. (*)** *Let $$p \in \mathbb{Z}[x]$$ be a polynomial of degree $$n$$ and let $$q$$ be a polynomial of the form $$(p \circ p \circ \dots \circ p)(x)$$. Prove that there are at most $$n$$ distinct integers $$t$$ such that $$q(t) = t$$.*

## 11.4 IMC Problems

**Problem 11.21. (2005)** *Find all polynomials of degree $$n$$ whose coefficients are a permutation of the numbers $$\{0, 1, \dots, n\}$$ and all of whose roots are rational numbers.*

**Problem 11.22. (2006)** *Let $$p, q \in \mathbb{R}[x]$$ be polynomials such that for infinitely many integers $$n$$, it holds that $$p(n)/q(n)$$ is an integer. Prove that $$q \mid p$$.*

**Problem 11.23. (2007)** *Let $$p(x) \in \mathbb{Z}[x]$$ be a polynomial of degree $$2$$. Suppose that $$p(n)$$ is divisible by $$5$$ for every integer $$n$$. Prove that all coefficients of $$p$$ are divisible by $$5$$.*

**Problem 11.24. (2007)** *Let $$n$$ be a positive integer and $$a_1, \dots, a_n$$ be arbitrary integers. Suppose that a function $$f : \mathbb{Z} \to \mathbb{R}$$ satisfies $$\sum_{i=1}^n f(k + a_i \ell) = 0$$ whenever $$k, \ell \in \mathbb{Z}$$ and $$\ell \neq 0$$. Prove that $$f = 0$$.*

**Problem 11.25. (2007)(*)** *How many nonzero coefficients can a polynomial $$p(x) \in \mathbb{Z}[x]$$ have if $$\lvert p(z) \rvert \leqslant 2$$ for any $$z \in \mathbb{C}$$ with $$\lvert z \rvert = 1$$?*

**Problem 11.26. (2008)** *Let $$p(x) \in \mathbb{Z}[x]$$ and let $$a_1 < \dots < a_k$$ be integers. Prove that there exists some $$a \in \mathbb{Z}$$ such that $$p(a_i)$$ divides $$p(a)$$ for all $$1 \leqslant i \leqslant k$$. Does there exist some integer $$a$$ such that the product $$p(a_1) \cdots p(a_k)$$ divides $$p(a)$$?*

**Problem 11.27. (2008)** *Let $$f(x), g(x) \in \mathbb{Z}[x]$$ be non-constant polynomials such that $$g(x) \mid f(x)$$. Prove that if the polynomial $$f(x) - 2008$$ has at least $$81$$ distinct roots, then the degree of $$g(x)$$ is greater than $$5$$.*

**Problem 11.28. (2009)** *Let $$p$$ be a prime number and let $$W$$ be the smallest subset of $$\mathbb{F}_p[x]$$ such that $$x + 1 \in W$$ and $$x^{p-2} + x^{p-3} + \dots + x^2 + 2x + 1 \in W$$, and in addition for any $$h_1(x), h_2(x) \in W$$, the remainder of $$h_1(h_2(x))$$ upon division by $$x^p - x$$ is also in $$W$$. How many polynomials does $$W$$ contain?*

**Problem 11.29. (2011)** *Let $$p$$ be a prime number. We say a positive integer $$n$$ is* interesting *if*

$$x^n - 1 = (x^p - x + 1)f(x) + pg(x)$$

*for some $$f, g \in \mathbb{Z}[x]$$. Prove that $$p^p - 1$$ is interesting. For which primes $$p$$ is $$p^p - 1$$ the smallest interesting number?*

**Problem 11.30. (2011)(*)** *Let $$f(x) \in \mathbb{R}[x]$$ be a polynomial of degree $$n$$. Suppose that $$\frac{f(k) - f(m)}{k - m}$$ is an integer for all integers $$0 \leqslant k < m \leqslant n$$. Prove that $$a - b$$ divides $$f(a) - f(b)$$ for all pairs of distinct integers $$a$$ and $$b$$.*

**Problem 11.31. (2012)(*)** *Let $$a \in \mathbb{Q}$$ and $$n \in \mathbb{N}$$. Prove that the polynomial $$x^{2^n}(x + a)^{2^n} + 1$$ is irreducible in $$\mathbb{Q}[x]$$.*

</article>

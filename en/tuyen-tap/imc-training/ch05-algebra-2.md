---
layout: page
title: "Chapter 5: Algebra II (Number Theory) — A Brief IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch05-algebra-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 5: Algebra II</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 5 &middot; Pages 39–46
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

We continue with a brief treatment of some elementary number theory. IMC problems rarely require advanced knowledge of this very deep and active field, so we will content ourselves with only some very basic concepts.

## 5.1 Number Theory

Number theory, in its simplest terms, describes the study of the natural numbers and their properties. We list some very basic ones.

- If $$d \mid m$$ and $$d \mid n$$, then also $$d \mid am + bn$$ for any $$a, b \in \mathbb{Z}$$.
- If $$d \mid m$$ and $$m \mid n$$, then also $$d \mid n$$.
- If $$p$$ is a prime and $$p \mid mn$$, then $$p \mid m$$ or $$p \mid n$$.
- Every positive integer has a unique prime factorisation.
- If $$\gcd(m, n) = 1$$, then $$\mathbb{Z}/mn\mathbb{Z} \cong \mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$$. *(Chinese Remainder Theorem)*

A very important arithmetic function is the Euler-totient function $$\varphi : \mathbb{N} \to \mathbb{N}$$, which is defined by $$\varphi(n) = \#(\mathbb{Z}/n\mathbb{Z})^\times$$. The following properties are easy to show, yet very important.

- If $$p$$ is a prime and $$k \in \mathbb{N}$$, then $$\varphi(p^k) = p^{k-1}(p - 1)$$.
- If $$\gcd(m, n) = 1$$, then by the CRT, $$\varphi(mn) = \varphi(m)\varphi(n)$$.
- For any $$n \in \mathbb{N}$$ we have the direct formula

$$\varphi(n) = n \prod_{p \mid n} \frac{p - 1}{p}.$$

The following result is a direct consequence of Lagrange's Theorem in group theory.

**Proposition 5.1 (Fermat's Little Theorem).** *If $$\gcd(a, n) = 1$$, then $$a^{\varphi(n)} \equiv 1 \pmod{n}$$. In particular, for primes $$p$$, it holds that $$a^p \equiv a \pmod{p}$$ for all $$a \in \mathbb{Z}$$.*

Finally, the following is almost immediate from the fact that $$(\mathbb{Z}/p\mathbb{Z})^\times$$ is a group.

**Proposition 5.2 (Wilson).** *For any prime number $$p$$, it holds that $$(p - 1)! \equiv -1 \pmod{p}$$.*

To solve number theory problems, it is very often a good idea to apply modular arithmetic; especially powers of numbers often display great regularity when considering the right modulus. It is also useful to keep the Legendre symbol in mind:

$$\left(\frac{a}{p}\right) \equiv a^{(p-1)/2} \pmod{p} \in \{-1, 0, 1\}.$$

It decides whether or not a number is a quadratic residue modulo $$p$$. Its most striking property is quadratic reciprocity.

**Theorem 5.3.** *Let $$p$$ and $$q$$ be two distinct odd primes. Then*

$$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{(p-1)(q-1)/4}.$$

The prime $$2$$ is a tad more subtle; $$\left(\frac{2}{p}\right)$$ is equal to $$1$$ precisely when $$p \equiv \pm 1 \pmod{8}$$.

---

## 5.2 Examples

**Example 5.4.** Let $$p$$ be a prime and let $$d > 1$$ be a divisor of $$2^p - 1$$. Prove that $$d > p$$.

*Solution.* It suffices to show that every prime divisor $$q$$ of $$2^p - 1$$ is larger than $$p$$. To this end, suppose that $$q \mid 2^p - 1$$, or in other words, that $$2^p \equiv 1 \pmod{q}$$. This means that the order of the element $$2 \bmod q$$ in the group $$(\mathbb{Z}/q\mathbb{Z})^\times$$ divides $$p$$. Since it is not $$1$$, this order must equal $$p$$. But this order must also divide the order of the group itself. We find that $$p \mid q - 1$$, and so in particular $$p < q$$; this completes the proof. $$\triangle$$

**Example 5.5.** Determine all pairs of integers $$x, y \in \mathbb{N}$$ such that

$$1! + 2! + \dots + x! = y^2.$$

*Solution.* Note that $$5 \mid x!$$ as soon as $$x \geqslant 5$$. This implies that for $$x \geqslant 4$$,

$$1! + 2! + \dots + x! \equiv 1 + 2 + 6 + 24 + 0 + \dots + 0 = 33 \equiv 3 \pmod{5}.$$

However, $$3$$ is not a square modulo $$5$$, so we find no solutions for $$x \geqslant 4$$. We manually check the cases $$x \leqslant 3$$, to find only the pairs $$(1, 1)$$ and $$(3, 3)$$ as solutions. $$\triangle$$

**Example 5.6.** Let $$m, n \in \mathbb{N}$$. Prove that $$4mn - m - n$$ is not a square.

*Solution.* Suppose that $$4mn - m - n = k^2$$ for some integer $$k$$. Then we find that

$$16mn - 4m - 4n = 4k^2 \implies (4m - 1)(4n - 1) = (2k)^2 + 1.$$

We claim that any prime number $$p \mid (2k)^2 + 1$$ must be $$1 \pmod{4}$$. This would complete the proof, as this would show that it is impossible for $$(2k)^2 + 1$$ to admit a factor $$4m - 1 \equiv -1 \pmod{4}$$. To show the claim, we note that for such a prime $$p$$, it holds that $$(2k)^2 \equiv -1 \pmod{p}$$. This means that $$-1$$ is a square modulo $$p$$, and as such, the claim follows from the theory about Legendre symbols above. $$\triangle$$

**Example 5.7.** How many primes are of the form $$3711\ldots 11$$?

*Solution.* Let $$a_n = 3711\ldots 11$$, containing precisely $$n$$ ones at the end. Our first observation will be that $$111 = 3 \cdot 37$$. Appending three ones to a number $$k$$ is equivalent to the operation $$k \mapsto 1000k + 111$$. In particular, divisibility by $$3$$ and $$37$$ is preserved. As $$37 \mid a_0$$, this shows that $$37 \mid a_n$$ as soon as $$3 \mid n$$. Similarly, by considering the sum of its digits, one finds that $$3 \mid 3711 = a_2$$ *(note: source writes $$a_1$$)*, and as such, $$3 \mid a_n$$ as soon as $$n \equiv 2 \pmod{3}$$. We thus reduce to analysing the case that $$n \equiv 1 \pmod{3}$$. We look for small prime factors for these remaining numbers, to find

$$371 = 7 \cdot 53, \qquad \text{and} \qquad 371111 = 13 \cdot 28547.$$

Could similar patterns as above exist for these primes? Note that

$$111111 = 1001 \cdot 111 = (7 \cdot 11 \cdot 13) \cdot (3 \cdot 37).$$

With similar reasoning as above, we find that $$7 \mid a_n \implies 7 \mid a_{n+6}$$ and similarly $$13 \mid a_n \implies 13 \mid a_{n+6}$$. Our calculations show that $$7 \mid a_1$$ and $$13 \mid a_4$$, and as such, we have identified a prime factor of every $$a_n$$. So, such numbers can never be prime. $$\triangle$$

---

## 5.3 Exercises

**Problem 5.1.** Determine all $$n \in \mathbb{Z}$$ such that $$n^2 + 1$$ is divisible by $$n + 1$$.

**Problem 5.2.** Let $$p > 3$$ be a prime. Show that $$p^2 - 1$$ is divisible by $$24$$.

**Problem 5.3.** Is it possible for a power of $$2$$ to end in the digits $$2012$$?

**Problem 5.4.** Determine all prime numbers $$p$$ for which there exist primes $$q, q'$$ and $$r, r'$$ such that $$p = q + q' = r - r'$$.

**Problem 5.5.** Find the largest positive integer $$m$$ with the property that for any $$n \in \mathbb{N}$$, the number $$n(n + 1)(2n + 1)$$ is divisible by $$m$$.

**Problem 5.6.** Let $$n \geqslant 2$$ be an integer. What is the final digit of the Fermat-number $$2^{2^n} + 1$$?

**Problem 5.7.** Determine all pairs of integers $$k, \ell \in \mathbb{N}$$ such that $$k^2 = 2^\ell + 3$$.

**Problem 5.8.** Prove that for any positive integer $$n$$, the number $$n^2 + 2n + 12$$ is not divisible by $$121$$.

**Problem 5.9.** An $$m \times n$$ grid of unit squares has the property that the border consists of precisely $$8\%$$ of the total number of squares. What possible areas can the board have?

**Problem 5.10.** Let $$p > 5$$ be a prime number. Prove that the number consisting of $$p - 1$$ ones in a row is divisible by $$p$$.

**Problem 5.11.** Let $$a, b \in \mathbb{N}$$ be coprime. Prove that $$\gcd(a + b, a^2 - ab + b^2) \in \{1, 3\}$$.

**Problem 5.12.** Determine all quintuples of primes $$p, q, r, s, t$$ such that $$p^2 + q^2 = r^2 + s^2 + t^2$$.

**Problem 5.13.** Determine all pairs of positive integers $$x, y \in \mathbb{Z}$$ such that $$1/x + 1/y = 1/14$$.

**Problem 5.14.** Determine all integer solutions to the equation $$x^{25} - y^{12} = x + 3$$.

**Problem 5.15.** Prove that for any $$n \geqslant 2$$, the number $$2^n - 1$$ is not divisible by $$n$$.

**Problem 5.16.** Prove that every positive composite integer can be written as $$xy + yz + zx + 1$$ for some positive integers $$x, y, z$$.

**Problem 5.17.** Prove that

$$\frac{\gcd(m, n)}{n} \binom{n}{m}$$

is an integer for any $$n \geqslant m \geqslant 1$$.

**Problem 5.18.** Let $$n = 9^{2023}$$. Determine $$\gcd(n^2 + 2, n^3 + 1)$$.

**Problem 5.19.** Determine all pairs of integers $$x, y \in \mathbb{Z}$$ such that $$x^4 + y^3 = 2613527$$.

**Problem 5.20.** Let $$u, v \in \mathbb{N}$$ be coprime integers. Prove that there exist integers $$a, b > 1$$ and $$m, n \in \mathbb{N}$$ such that $$a^{n^u} = b^{m^v}$$ and $$a^u = b^v$$.

**Problem 5.21.** Determine all Fibonacci numbers that are also of the form $$2^{2^m} + 1$$.

**Problem 5.22.** Determine the largest proper divisor of $$2015^5 + 2035^4 + 1$$.

**Problem 5.23.** Determine all pairs of positive integers $$a, b \in \mathbb{N}$$ such that $$a^2 + 2b^2 = 2023$$.

**Problem 5.24.** Determine all pairs of positive integers such that $$3n^2 + 3n + 7 = m^3$$.

**Problem 5.25.** Suppose that $$\{a_1, \dots, a_n\}$$ and $$\{b_1, \dots, b_n\}$$ are a set of representatives for the classes of $$\mathbb{Z}/n\mathbb{Z}$$. If also $$\{a_1b_1, \dots, a_nb_n\}$$ is such a set, prove that $$n \in \{1, 2\}$$.

**Problem 5.26.** Find all right-angled triangles with integral side lengths $$a < b < c$$ such that $$c - b = b - a$$.

**Problem 5.27.** How many numbers of the form $$10101\ldots 101$$ are prime?

**Problem 5.28.** Show that for any positive integer $$n$$, it holds that

$$n! = \prod_{i=1}^{n} \operatorname{lcm}(1, 2, \dots, \lfloor n/i \rfloor).$$

**Problem 5.29.** Determine all triples of integers $$x, y, z \in \mathbb{Z}$$ satisfying $$x^2 + 10y^2 = 3z^2$$.

**Problem 5.30.** Determine all quadruples of positive integers $$(m, n, x, y)$$ with $$\gcd(n, m) = 1$$ further satisfying $$(x^2 + y^2)^m = (xy)^n$$.

**Problem 5.31.** Let $$p$$ be an odd prime. Prove that the function

$$F : \mathbb{Z}/p\mathbb{Z} : n \mapsto 1 + 2n + 3n^2 + \dots + (p - 1)n^{p-2}$$

is bijective.

**Problem 5.32.** Let $$S = \mathbb{Q} \setminus \{0, \pm 1\}$$. Let $$f : S \to S$$ be given by $$f(x) = x - 1/x$$. Prove that

$$\bigcap_{n=1}^{\infty} f^n(S) = \varnothing.$$

**Problem 5.33.** Determine all pairs of $$a, n \in \mathbb{N}$$ such that $$a^{n+1} - (a + 1)^n = 2001$$.

**Problem 5.34.** Define the sequence $$(a_n)$$ through $$a_0 = 1$$ and further $$a_{2n+1} = a_n$$ and $$a_{2n+2} = a_n + a_{n+1}$$ for all $$n \geqslant 0$$. Prove that every positive rational number can be written as $$a_n / a_{n+1}$$ for some $$n \geqslant 0$$.

**Problem 5.35.** Let three positive integers be written on a blackboard. A move consists of choosing two of the numbers on the board, say $$x$$ and $$y$$, wiping them out and replacing them by $$2x$$ and $$y - x$$. Prove that it is possible to at some point write a $$0$$ on the board.

**Problem 5.36.** Let $$S$$ be a finite set of integers exceeding $$1$$. Suppose that for any integer $$n$$, there exists some $$s \in S$$ such that either $$\gcd(s, n) = 1$$ or $$\gcd(s, n) = s$$. Prove that there exist $$s, t \in S$$ such that $$\gcd(s, t)$$ is prime.

**Problem 5.37.** Determine all positive integers $$n$$ with the property that if $$a$$ and $$b$$ are positive integers such that $$1/n = 1/a + 1/b$$, then either $$a \mid b$$ or $$b \mid a$$.

**Problem 5.38.** Determine the remainder upon dividing $$2^{2^n}$$ by $$2^n - 1$$ if $$n$$ itself is also a power of $$2$$. What if $$n$$ is a prime?

**Problem 5.39.** Let $$p$$ be a prime. Determine $$\binom{2p}{p} \bmod p$$.

**Problem 5.40.** Determine all pairs of integers $$k, m \in \mathbb{Z}$$ such that $$3 \cdot 2^k = m^3 + 5m + 6$$.

**Problem 5.41.** Determine for every prime $$p$$ an explicit integer $$n$$ such that $$2^n + 3^n + 6^n - 1$$ is divisible by $$p$$.

**Problem 5.42.** Let $$m$$ and $$a$$ be positive integers such that $$a^5 + 1$$ is divisible by $$m$$. Prove that either $$a + 1$$ is divisible by $$m$$, or that $$\varphi(m)$$ is divisible by $$5$$.

**Problem 5.43.** Does there exist a positive integer $$n$$ with the property that $$103 \mid n$$ and $$2^{2n+1} \equiv 2 \pmod{n}$$?

**Problem 5.44.** Let $$p$$ and $$q \neq 5$$ be primes such that $$q \mid 2^p + 3^p$$. Prove that $$q > 2p$$.

**Problem 5.45.** Is $$712! + 1$$ a prime?

**Problem 5.46.** Let $$n$$ be a positive integer, let $$p$$ be a prime and let $$d$$ be a divisor of the number $$(n + 1)^p - n^p$$. Prove that $$d - 1$$ is divisible by $$p$$.

**Problem 5.47.** Let $$m, n \geqslant 3$$ be odd integers. Prove that $$2^m - 1$$ is not a divisor of $$3^n - 1$$.

**Problem 5.48.** Let $$x, y \geqslant 2$$ be positive integers with $$\gcd(x, y) = 1$$. Prove that $$x^7 + y^7$$ is divisible by $$7$$ or by a prime that is $$1$$ modulo $$7$$.

**Problem 5.49.** Starting with the number $$7^{1996}$$, we repeatedly remove the first digit and add it to the remaining number. Prove that, when we have reached a $$10$$-digit number, at least two digits are equal.

**Problem 5.50.** Prove that for any $$k \geqslant 1$$, the number $$512 \cdot 12^k + 1$$ is composite.

**Problem 5.51.** The number $$2^{29}$$ is a $$9$$-digit number of which it is known that all digits are distinct. Which digit does not occur?

**Problem 5.52.** Determine all positive integers that cannot be written as the sum of two or more consecutive positive integers.

**Problem 5.53.** How many prime numbers are of the form $$3811\ldots 11$$?

**Problem 5.54.** Determine all pairs of integers $$x, y$$ satisfying $$2x^6 + y^7 = 11$$.

**Problem 5.55.** Prove that $$n^n + (n + 1)^{n+1}$$ is composite for infinitely many choices of $$n$$.

**Problem 5.56.** Prove that the number $$10101$$ is composite in every possible base $$b \geqslant 2$$.

**Problem 5.57.** Determine all positive even numbers that can be written as the sum of two composite odd numbers.

**Problem 5.58.** Is the set of positive integers $$n$$ such that $$2^n - 8$$ is divisible by $$n$$ finite or infinite?

**Problem 5.59.** Define the sequence $$(a_n)$$ by $$a_0 = 1$$ and $$a_{n+1} = 2^{a_n}$$ for every $$n \geqslant 0$$. Prove that $$a_n \equiv a_{n-1} \pmod{n}$$ for every $$n \geqslant 2$$.

**Problem 5.60.** Prove that there exist infinitely many composite $$n$$ such that $$3^{n-1} - 2^{n-1}$$ is divisible by $$n$$.

**Problem 5.61.** Let $$A$$ be the sum of the decimal digits of $$4444^{4444}$$ and let $$B$$ be the sum of the digits of $$A$$. Determine the sum of the digits of $$B$$.

**Problem 5.62.** Let $$a, b, c \in \mathbb{N}$$ be such that $$a^2 - bc$$ is a square. Prove that $$2a + b + c$$ is not a prime.

**Problem 5.63.** Prove that for every positive integer $$n$$, the number $$10^{10^{10^n}} + 10^{10^n} + 10^n - 1$$ is not a prime.

**Problem 5.64.** Consider the set $$S = \{2^k - 3 \mid k \in \{2, 3, \dots\}\}$$. Prove that there exists an infinite subset $$T \subset S$$ such that any two elements of $$T$$ are coprime.

**Problem 5.65. (∗)** Let $$n > 1$$ be an integer such that $$n \mid 3^n + 4^n$$. Prove that $$7 \mid n$$.

**Problem 5.66. (∗)** Determine all primes $$p$$ such that the number of solutions $$x, y \in \mathbb{Z}$$ with $$0 \leqslant x, y < p$$ to the equation $$y^2 \equiv x^3 - x \pmod{p}$$ is precisely equal to $$p$$.

---

## 5.4 IMC Problems

**Problem 5.67. (1994)** Let $$n \in \mathbb{N}$$ and let $$S$$ be a set of $$2n - 1$$ distinct irrational numbers. Prove that there are $$n$$ distinct elements $$x_1, \dots, x_n \in S$$ such that for all non-negative rational numbers $$a_1, \dots, a_n$$ with $$a_1 + \dots + a_n > 0$$, we have that $$a_1x_1 + \dots + a_nx_n$$ is an irrational number.

**Problem 5.68. (1996)** Let $$y$$ be a real number for which $$\cosh(y)$$ is an integer. Show that $$\cosh(ny)$$ is an integer for any $$n \in \mathbb{N}$$. Use this to show that if $$\cosh(ny)$$ and $$\cosh((n + 1)y)$$ are both rational for some $$n \geqslant 1$$, then $$\cosh(my)$$ must be rational for all $$m \in \mathbb{N}$$.

**Problem 5.69. (1997)(∗)** Let $$\alpha \in (1, 2)$$ be a real number. Show that $$\alpha$$ has a unique representation as an infinite product

$$\alpha = \left(1 + \frac{1}{n_1}\right)\left(1 + \frac{1}{n_2}\right)\cdots$$

where each $$n_i$$ is a positive integer satisfying $$n_i^2 \leqslant n_{i+1}$$ for each $$i \geqslant 1$$. Show further that $$\alpha$$ is rational if and only if for some $$m \geqslant 1$$ and all $$k \geqslant m$$, it holds that $$n_{k+1} = n_k^2$$.

**Problem 5.70. (2003)** Determine the set of all pairs $$(a, b)$$ of positive integers for which the set $$\mathbb{N}$$ of positive integers can be decomposed into two sets $$A$$ and $$B$$ such that $$a \cdot A = b \cdot B$$.

**Problem 5.71. (2006)** Find the number of positive integers $$x < 10^{2006}$$ such that $$x^2 - x$$ is divisible by $$10^{2006}$$.

**Problem 5.72. (2006)** Prove that there exists an infinite number of relatively prime pairs $$(m, n)$$ of positive integers such that the equation $$(x + m)^3 = nx$$ has three distinct integer roots.

**Problem 5.73. (2007)** Let $$x, y, z \in \mathbb{Z}$$ be such that $$S = x^4 + y^4 + z^4$$ is divisible by $$29$$. Prove that $$S$$ is even divisible by $$29^4$$.

**Problem 5.74. (2008)** Let $$n$$ be a positive integer. Prove that $$2^{n-1}$$ divides

$$\sum_{0 \leqslant k < n/2} \binom{n}{2k + 1} 5^k.$$

**Problem 5.75. (2010)** Let $$a, b \in \mathbb{Z}$$ and suppose that $$n$$ is a positive integer for which the set $$\mathbb{Z} \setminus \{ax^n + by^n \mid x, y \in \mathbb{Z}\}$$ is finite. Prove that $$n = 1$$.

**Problem 5.76. (2012)** Determine whether or not the set of positive integers $$n$$ for which $$n! + 1$$ is a divisor of $$(2012n)!$$ is finite or infinite.

**Problem 5.77. (2013)** Let $$p, q \in \mathbb{N}$$ satisfy $$\gcd(p, q) = 1$$. Prove that

$$\sum_{k=0}^{pq-1} (-1)^{\lfloor k/p \rfloor + \lfloor k/q \rfloor} = \begin{cases} 0 & \text{if } pq \text{ is even;} \\ 1 & \text{if } pq \text{ is odd.} \end{cases}$$

**Problem 5.78. (2013)(∗)** Does there exist an infinite subset $$M \subset \mathbb{N}$$ such that for any $$a, b \in M$$, the sum $$a + b$$ is square-free?

**Problem 5.79. (2014)** Let $$n > 6$$ be a perfect number and let $$n = p_1^{e_1} \cdots p_k^{e_k}$$ be its prime factorisation with $$p_1 < \dots < p_k$$. Prove that $$e_1$$ must be even.

**Problem 5.80. (2014)** For a positive integer $$x$$, let $$d_n(x)$$ denote its $$n$$-th decimal digit. Suppose that for some sequence $$(a_n)$$, there are only finitely many zeroes in the sequence $$(d_n(a_n))$$. Prove that there are infinitely many positive integers that do not occur in the sequence $$(a_n)$$.

**Problem 5.81. (2015)** For a positive integer $$n$$, let $$f(n)$$ be the number obtained by writing $$n$$ in binary and replacing every $$0$$ with $$1$$ and vice versa. Prove that $$4 \sum_{k=1}^{n} f(k) \leqslant n^2$$. When does equality hold?

**Problem 5.82. (2015)** Determine whether or not there exist $$15$$ integers $$m_1, \dots, m_{15}$$ such that

$$\sum_{k=1}^{15} m_k \cdot \arctan(k) = \arctan(16).$$

**Problem 5.83. (2017)** For any positive integer $$m$$, let $$P(m)$$ denote the product of the positive divisors of $$m$$. For every positive integer $$n$$, define the sequence $$a_1(n), a_2(n), \dots$$ through $$a_1(n) = n$$ and $$a_{k+1}(n) = P(a_k(n))$$. Prove that for every subset $$S \subset \{1, 2, \dots, 2007\}$$, there exists a positive integer $$n$$ such that for every $$1 \leqslant k \leqslant 2007$$, the number $$a_k(n)$$ is a perfect square if and only if $$k \in S$$.

**Problem 5.84. (2018)(∗)** Let $$p < q$$ be prime numbers. Suppose that in a convex polygon $$P_1 P_2 \ldots P_{pq}$$ all angles are equal and all side lengths are distinct positive integers. Prove that

$$\lvert P_1 P_2 \rvert + \lvert P_2 P_3 \rvert + \dots + \lvert P_k P_{k+1} \rvert \geqslant \frac{k^3 + k}{2}$$

for all integers $$1 \leqslant k \leqslant p$$.

**Problem 5.85. (2019)** Let $$C$$ denote the set of composite integers. For each $$n \in C$$, let $$a_n$$ denote the smallest positive integer $$k$$ such that $$k!$$ is divisible by $$n$$. Determine whether the following series converges:

$$\sum_{n \in C} \left(\frac{a_n}{n}\right)^n.$$

**Problem 5.86. (2020)** Find all prime numbers $$p$$ for which there exists a unique integer $$1 \leqslant a \leqslant p$$ such that $$a^3 - 3a + 1$$ is divisible by $$p$$.

**Problem 5.87. (2022)** Let $$p > 2$$ be a prime number. Prove that there is a permutation $$(x_1, x_2, \dots, x_{p-1})$$ of $$\{1, 2, \dots, p - 1\}$$ such that $$x_1 x_2 + x_2 x_3 + \dots + x_{p-2} x_{p-1} \equiv 2 \pmod{p}$$.

**Problem 5.88. (2023)(∗)** Let $$p$$ be a prime number and let $$k$$ be a positive integer. Suppose that the numbers $$a_i = i^k + i$$ for $$i = 0, 1, \dots, p - 1$$ form a complete residue system modulo $$p$$. What is the set of possible remainders of $$a_2$$ upon division by $$p$$?

**Problem 5.89. (2023)(∗)** For every positive integer $$n$$, let $$f(n)$$ and $$g(n)$$ be the minimal positive integers such that

$$1 + \frac{1}{1!} + \frac{1}{2!} + \dots + \frac{1}{n!} = \frac{f(n)}{g(n)}.$$

Determine whether there exists a positive integer $$n$$ for which $$g(n) > n^{0.999n}$$.

</article>

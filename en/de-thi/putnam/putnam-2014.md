---
layout: page
title: "The 75th Putnam Competition (2014) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2014/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2014</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 75th Edition (6 Dec 2014) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 75th Putnam Competition (Saturday, December 6, 2014) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Prove that every nonzero coefficient of the Taylor series of $$(1 - x + x^2)e^x$$ about $$x = 0$$ is a rational number whose numerator (in lowest terms) is either $$1$$ or a prime number.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$A$$ be the $$n \times n$$ matrix with $$(i, j)$$-entry $$\frac{1}{\min(i,j)}$$ for $$1 \leq i, j \leq n$$. Compute $$\det(A)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$a_0 = 5/2$$ and $$a_k = a_{k-1}^2 - 2$$ for $$k \geq 1$$. Compute $$\prod_{k=0}^\infty \left(1 - \frac{1}{a_k}\right)$$ in closed form.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Suppose $$X$$ is a nonnegative integer-valued random variable with $$E[X] = 1$$, $$E[X^2] = 2$$, and $$E[X^3] = 5$$. Determine the smallest possible value of $$P(X = 0)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$P_n(x) = 1 + 2x + 3x^2 + \cdots + n x^{n-1}$$. Prove that $$P_j(x)$$ and $$P_k(x)$$ are relatively prime for all positive integers $$j \neq k$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$n$$ be a positive integer. What is the largest $$k$$ for which there exist real $$n \times n$$ matrices $$M_1, \dots, M_k$$ and $$N_1, \dots, N_k$$ such that $$M_i N_j$$ has a zero entry on its diagonal if and only if $$i \neq j$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** A *base 10 over-expansion* of a positive integer $$N$$ is an expression $$N = d_k 10^k + \cdots + d_0 10^0$$ with $$d_k \neq 0$$ and $$d_i \in \{0, 1, \dots, 10\}$$. Which positive integers have a unique base 10 over-expansion?
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Suppose $$f$$ is integrable on $$[1, 3]$$ with $$-1 \leq f(x) \leq 1$$ and $$\int_1^3 f(x)\,dx = 0$$. How large can $$\int_1^3 \frac{f(x)}{x}\,dx$$ be?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$A$$ be an $$m \times n$$ rational matrix whose entries' absolute values include at least $$m + n$$ distinct primes. Show that $$\operatorname{rank}(A) \geq 2$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Show that for each positive integer $$n$$, all roots of $$\sum_{k=0}^n 2^{k(n-k)} x^k$$ are real.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Patniss and Keeta alternate choosing distinct elements of $$GL_n(\mathbb{Z}/p\mathbb{Z})$$ such that each new element commutes with all previously chosen elements; the first player unable to move loses. Patniss moves first. Who has a winning strategy?
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$f: [0, 1] \to \mathbb{R}$$ satisfy $$\lvert f(x) - f(y) \rvert \leq K \lvert x - y \rvert$$ for some $$K > 0$$. Suppose for every rational $$r \in [0, 1]$$ there exist integers $$a, b$$ with $$f(r) = a + br$$. Prove that $$[0, 1]$$ is a finite union of intervals on each of which $$f$$ is linear.
</div>

## Solutions & Sketches

### Problem A1

For $$n = 0, 1, 2$$ the coefficients are $$1, 0, \frac{1}{2}$$. For $$n \geq 3$$, the $$x^n$$-coefficient is $$\frac{1}{n!} - \frac{1}{(n-1)!} + \frac{1}{(n-2)!} = \frac{n-1}{n(n-2)!}$$. If $$n - 1$$ is prime, the reduced numerator is $$1$$ or $$n - 1$$; if $$n - 1$$ is composite, $$n - 1$$ divides $$(n-2)!$$ (except $$n = 5$$ giving $$\frac{2}{15}$$), so the reduced numerator is always $$1$$ or prime.

### Problem A2

**Answer:** $$\frac{(-1)^{n-1}}{(n-1)!\,n!}$$.

Replacing row $$v_k$$ by $$v_k - v_{k-1}$$ for $$k = n, \dots, 2$$ produces an upper triangular matrix with diagonal entries $$1, \frac{1}{2}-1, \dots, \frac{1}{n}-\frac{1}{n-1}$$, whose product is $$\frac{(-1)^{n-1}}{(n-1)!\,n!}$$.

### Problem A3

**Answer:** $$\frac{3}{7}$$.

By induction $$a_k = 2^{2^k} + 2^{-2^k}$$. Using $$\frac{x^2+1+x^{-2}}{x+1+x^{-1}} = x - 1 + x^{-1}$$ and $$\frac{x^2-x^{-2}}{x-x^{-1}} = x + x^{-1}$$, the partial product telescopes to $$\frac{2^{2^m}+1+2^{-2^m}}{7/2} \cdot \frac{3/2}{2^{2^m}-2^{-2^m}} \to \frac{3}{7}$$.

### Problem A4

**Answer:** $$\frac{1}{3}$$.

Let $$g(n) = (n-1)(n-2)(n-3) \geq 0$$ for all integers $$n \geq 1$$, with $$g(0) = -6$$. Taking expectations gives $$-2 = E[g(X)] \geq -6 P(X = 0)$$, so $$P(X = 0) \geq \frac{1}{3}$$, attained by $$P(0)=\frac{1}{3}, P(1)=\frac{1}{2}, P(3)=\frac{1}{6}$$.

### Problem A5

If $$P_j(z) = P_k(z) = 0$$ with $$j \neq k$$, set $$w = z^{-1} \neq 0, 1$$. Then $$w^m = mw - m + 1$$ for $$m \in \{j+1, k+1\}$$. Pairing with complex conjugates and comparing moduli/arguments yields a contradiction.

### Problem A6

**Answer:** $$k = n^n$$.

Take all $$n^n$$ matrices $$M_{i_1,\dots,i_n}$$ with rows $$e_{i_1}, \dots, e_{i_n}$$ and $$N = M^T$$ to achieve $$n^n$$. For the upper bound, the multilinear forms $$f_i(x_1,\dots,x_n) = \prod_{r=1}^n (M_i x_r)_r$$ live in an $$n^n$$-dimensional space and are linearly independent.

### Problem B1

**Answer:** Positive integers with no $$0$$ digit in their ordinary base 10 expansion.

Any $$0$$ digit lets one borrow from the next nonzero digit to replace $$d_{i+1} 10^{i+1} + 0 \cdot 10^i$$ with $$(d_{i+1}-1)10^{i+1} + 10 \cdot 10^i$$; conversely, if no digit is $$0$$, induction from the units digit forces uniqueness.

### Problem B2

**Answer:** $$\ln \frac{4}{3}$$.

Let $$g(x) = 1$$ on $$[1, 2]$$ and $$-1$$ on $$(2, 3]$$, and set $$h = g - f$$. Since $$\int_1^3 h = 0$$ and $$h$$ changes sign at $$x = 2$$, $$\int_1^3 \frac{h(x)}{x}\,dx \geq \frac{1}{2}\int_1^3 h(x)\,dx = 0$$, so $$\int_1^3 \frac{f(x)}{x}\,dx \leq \int_1^3 \frac{g(x)}{x}\,dx = \ln \frac{4}{3}$$.

### Problem B3

If $$\operatorname{rank}(A) \leq 1$$, write $$A_{ij} = a_i b_j$$. Each prime $$p = \lvert A_{ij} \rvert$$ contributes an edge in a bipartite graph between rows and columns where $$v_p(a_i) + v_p(b_j) = 1$$; a forest on $$m + n$$ vertices has at most $$m + n - 1$$ edges, contradicting $$m + n$$ distinct primes.

### Problem B4

For $$n \geq 3$$, evaluating $$f_n(x)$$ at $$x_j = -2^{2j - n}$$ ($$j = 0, \dots, n$$) shows the $$k = j$$ term dominates the remaining sum, so $$f_n(x_j)$$ alternates in sign and the intermediate value theorem yields $$n$$ distinct real roots.

### Problem B5

**Answer:** Patniss wins for $$p = 2$$; Keeta wins for $$p > 2$$ (for all $$n$$).

For $$p > 2$$, pairing each move $$g$$ with $$-g \neq g$$ inside the current centralizer gives Keeta a winning pairing strategy (except on $$I, -I$$ which pair with each other); for $$p = 2$$, parity analysis of centralizers gives Patniss the win.

### Problem B6

Using Farey sequences $$F_m$$ on $$[0, 1]$$ and the Lipschitz bound $$\lvert b \rvert \leq K$$, adjacent Farey fractions $$p_1/q_1, p_2/q_2$$ with large denominators must share the same integer linear representation $$a + bx$$, allowing at most finitely many slope changes.

</article>

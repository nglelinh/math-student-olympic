---
layout: page
title: "The 76th Putnam Competition (2015) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2015/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2015</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 76th Edition (5 Dec 2015) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 76th Putnam Competition (Saturday, December 5, 2015) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Let $$A, B$$ lie on one branch of $$xy = 1$$ and let $$P$$ between them maximize $$\mathrm{area}(\triangle APB)$$. Show the region bounded by the hyperbola and chord $$AP$$ has the same area as that bounded by the hyperbola and chord $$PB$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$a_0 = 1, a_1 = 2$$, and $$a_n = 4a_{n-1} - a_{n-2}$$ for $$n \geq 2$$. Find an odd prime factor of $$a_{2015}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Compute $$\log_2 \left(\prod_{a=1}^{2015}\prod_{b=1}^{2015} (1 + e^{2\pi i ab/2015})\right)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$f(x) = \sum_{n \in S_x} 2^{-n}$$, where $$S_x = \{n \geq 1\colon \lfloor nx \rfloor \text{ even}\}$$. Find the largest $$L$$ such that $$f(x) \geq L$$ for all $$x \in [0, 1)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** For odd $$q \geq 1$$, let $$N_q$$ count integers $$a$$ with $$0 < a < q/4$$ and $$\gcd(a, q) = 1$$. Show $$N_q$$ is odd iff $$q = p^k$$ with $$k \geq 1$$ and prime $$p \equiv 5$$ or $$7 \pmod 8$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$A, B, M$$ be $$n \times n$$ real matrices with $$AM = MB$$ and $$A, B$$ having the same characteristic polynomial. Prove $$\det(A - MX) = \det(B - XM)$$ for all real $$n \times n$$ matrices $$X$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** If $$f\colon \mathbb{R} \to \mathbb{R}$$ is three times differentiable with at least $$5$$ distinct real zeros, prove $$f + 6f' + 12f'' + 8f'''$$ has at least $$2$$ distinct real zeros.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Repeatedly cross off the three smallest remaining positive integers and their sum (producing $$6, 16, 27, 36, \dots$$). Prove or disprove that some term ends in $$2015$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$S$$ be the set of real matrices $$M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$ whose entries $$a, b, c, d$$ form an arithmetic progression. Find all $$M \in S$$ such that $$M^k \in S$$ for some integer $$k > 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$T$$ be the set of positive integer triples $$(a, b, c)$$ forming triangles. Evaluate $$\sum_{(a, b, c) \in T} \frac{2^a}{3^b 5^c}$$ in lowest terms.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$P_n$$ count permutations $$\pi$$ of $$\{1, \dots, n\}$$ with $$\lvert i - j \rvert = 1 \implies \lvert \pi(i) - \pi(j) \rvert \leq 2$$. Show $$P_{n+5} - P_{n+4} - P_{n+3} + P_n$$ is constant for $$n \geq 2$$ and find its value.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$A(k)$$ be the number of odd divisors of $$k$$ in $$[1, \sqrt{2k})$$. Evaluate $$\sum_{k=1}^\infty (-1)^{k-1} \frac{A(k)}{k}$$.
</div>

## Solutions and Proof Sketches

### Problem A1

If $$A = (t_1, 1/t_1), B = (t_2, 1/t_2)$$, maximizing area puts $$P$$ at $$t = \sqrt{t_1 t_2}$$. The area-preserving map $$(x, y) \mapsto (cx, y/c)$$ with $$c = \sqrt{t_2/t_1}$$ preserves $$xy = 1$$ and sends chord $$AP$$ to $$PB$$.

### Problem A2

**Answer:** E.g. $$181$$.

Since $$a_n = \frac{(2+\sqrt{3})^n + (2-\sqrt{3})^n}{2}$$, $$a_5 \mid a_{2015}$$; and $$a_5 = 362 = 2 \cdot 181$$.

### Problem A3

**Answer:** $$13725$$.

For odd $$n$$, $$\prod_{b=1}^n (1 + e^{2\pi i ab/n}) = 2^{\gcd(a, n)}$$, so the answer is $$\sum_{a=1}^{2015} \gcd(a, 2015) = 13725$$.

### Problem A4

**Answer:** $$L = \frac{4}{7}$$.

Binary analysis shows $$f(x) \geq \sum_{m=0}^\infty 2^{-(3m+1)} = 4/7$$, approached as $$x \to 2/3$$.

### Problem A5

By inclusion–exclusion mod $$2$$, $$N_q \equiv \sum_{d \mid q\text{ squarefree}} \lfloor (q/d)/4 \rfloor \pmod 2$$, which is odd iff $$q = p^k$$ with $$p \equiv 5, 7 \pmod 8$$.

### Problem A6

Reduce $$M$$ to $$\begin{pmatrix} I_r & 0 \\ 0 & 0 \end{pmatrix}$$ via $$U^{-1} M V$$; equal characteristic polynomials match the remaining diagonal blocks, yielding $$\det(A - MX) = \det(B - XM)$$.

### Problem B1

Apply Rolle's theorem three times to $$g(x) = e^{x/2} f(x)$$; then $$g'''(x) = \frac{1}{8} e^{x/2}(f + 6f' + 12f'' + 8f''')$$ has at least $$2$$ distinct real zeros.

### Problem B2

**Answer:** True (e.g. $$42015$$ appears in the sequence).

Tracking the triples inductively in blocks of $$3$$ yields an explicit formula showing $$42015$$ occurs.

### Problem B3

**Answer:** Scalar multiples of $$A = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$$ or $$B = \begin{pmatrix} -3 & -1 \\ 1 & 3 \end{pmatrix}$$.

Write $$M = \alpha A + \beta B$$. We have $$A^2 = 4A \in S$$ and $$B^3 = 8B \in S$$; diagonalizing rules out $$\alpha\beta \neq 0$$.

### Problem B4

**Answer:** $$\frac{17}{21}$$.

Summing over $$a \in (\lvert b-c \rvert, b+c)$$ gives $$\sum_{b, c \geq 1} \frac{2^{b+c} - 2^{\lvert b-c \rvert + 1}}{3^b 5^c} = \frac{17}{21}$$.

### Problem B5

**Answer:** $$4$$.

Classifying valid permutations by the positions of $$n-1$$ and $$n$$ gives a linear recurrence with $$P_{n+5} - P_{n+4} - P_{n+3} + P_n = 4$$.

### Problem B6

**Answer:** $$\frac{\pi^2}{16}$$.

Carefully rearranging the sum over odd divisors $$d < \sqrt{2k}$$ reduces it to $$\frac{1}{2}\sum_{d\text{ odd}} \frac{1}{d^2} = \frac{\pi^2}{16}$$.

</article>

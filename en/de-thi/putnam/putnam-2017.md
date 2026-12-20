---
layout: page
title: "The 78th Putnam Competition (2017) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2017/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2017</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 78th Edition (2 Dec 2017) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 78th Putnam Competition (Saturday, December 2, 2017) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Let $$S$$ be the smallest set of positive integers such that $$2 \in S$$, $$n^2 \in S \implies n \in S$$, and $$n \in S \implies (n + 5)^2 \in S$$. Which positive integers are not in $$S$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$Q_0(x) = 1$$, $$Q_1(x) = x$$, and $$Q_n(x) = (Q_{n-1}(x)^2 - 1)/Q_{n-2}(x)$$ for $$n \geq 2$$. Show that $$Q_n(x) \in \mathbb{Z}[x]$$ for all $$n \geq 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$f, g\colon [a, b] \to (0, \infty)$$ be continuous with $$\int_a^b f = \int_a^b g$$ and $$f \neq g$$. Set $$I_n = \int_a^b f^{n+1}/g^n$$. Show $$(I_n)$$ is strictly increasing and $$\lim_{n \to \infty} I_n = \infty$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** A class of $$2N$$ students takes a quiz with scores in $$\{0, 1, \dots, 10\}$$, each occurring at least once, and average exactly $$7.4$$. Show the class can be split into two groups of $$N$$ students each averaging $$7.4$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Three players $$A, B, C$$ cyclically draw a random card from a deck of $$1, \dots, n$$, discarding the drawn card and all higher cards until someone draws $$1$$ and wins. Show each player has the highest win probability for arbitrarily large $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** In how many ways can the $$30$$ labeled edges of a regular icosahedron be colored red, white, or blue so that each of the $$20$$ triangular faces has two edges of one color and one of another?
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Prove distinct lines $$L_1, L_2$$ in the plane intersect iff for every $$\lambda \neq 0$$ and $$P \notin L_1 \cup L_2$$, there exist $$A_1 \in L_1, A_2 \in L_2$$ with $$\overrightarrow{PA_2} = \lambda \overrightarrow{PA_1}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** If $$N$$ can be written as a sum of $$k$$ consecutive positive integers $$a + (a+1) + \cdots + (a+k-1)$$ for $$k = 2017$$ and no other $$k > 1$$, find the smallest possible $$a$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$f(x) = \sum_{i=0}^\infty c_i x^i$$ with $$c_i \in \{0, 1\}$$. Show that if $$f(2/3) = 3/2$$, then $$f(1/2)$$ is irrational.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Evaluate
$$\sum_{k=0}^\infty \left( 3\frac{\ln(4k+2)}{4k+2} - \frac{\ln(4k+3)}{4k+3} - \frac{\ln(4k+4)}{4k+4} - \frac{\ln(4k+5)}{4k+5} \right).$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** An *equalizer* splits a triangle into two regions of equal area and equal perimeter. Find positive integers $$a > b > c$$ with $$a$$ minimal such that a triangle with sides $$a, b, c$$ has exactly two distinct equalizers.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Count ordered $$64$$-tuples $$(x_0, \dots, x_{63})$$ of distinct elements of $$\{1, \dots, 2017\}$$ such that $$x_0 + x_1 + 2x_2 + \cdots + 63x_{63} \equiv 0 \pmod{2017}$$.
</div>

## Solutions and Proof Sketches

### Problem A1

**Answer:** $$1$$ and all positive multiples of $$5$$.

The complement of $$\{1\} \cup 5\mathbb{Z}_{>0}$$ is closed under both rules, and every element $$\geq 2$$ not divisible by $$5$$ is generated inductively.

### Problem A2

Show by induction that $$Q_n(x) = P_n(x)$$, where $$P_0 = 1, P_1 = x, P_n = xP_{n-1} - P_{n-2} \in \mathbb{Z}[x]$$.

### Problem A3

By Cauchy–Schwarz, $$I_{n-1}^2 < I_n I_{n-2}$$, and $$I_1 - I_0 = \int_a^b (f-g)^2/g > 0$$, so $$I_n/I_{n-1}$$ strictly increases above $$I_1/I_0 > 1$$, forcing $$I_n \to \infty$$.

### Problem A4

Order the scores and examine consecutive $$N$$-element sliding sums $$s_i$$; adjust across the threshold $$7.4N$$ using the guaranteed presence of every score in $$\{0, \dots, 10\}$$.

### Problem A5

Write the linear recurrence for win probabilities $$(a_n, b_n, c_n)$$ and analyze the oscillatory behavior of its roots of unity to show each player leads for infinitely many $$n$$.

### Problem A6

**Answer:** $$2^{20} \cdot 3^{10} = 61917364224$$.

Identify colors with $$\mathbb{F}_3$$; each face has a nonzero sum of its three edge colors. Solving the linear system over $$\mathbb{F}_3$$ yields $$2^{20} \cdot 3^{10}$$.

### Problem B1

Homothety centered at $$P$$ with factor $$\lambda$$ maps $$L_1$$ to a parallel line, which meets $$L_2$$ iff $$L_1 \nparallel L_2$$.

### Problem B2

**Answer:** $$a = 16$$.

Write $$2N = 2017(2a + 2016)$$; uniqueness of factorization into opposite-parity factors larger than $$1$$ gives $$2a + 2016 = 2^{11} = 2048$$, so $$a = 16$$.

### Problem B3

If $$f(1/2) \in \mathbb{Q}$$, then $$(c_i)$$ is eventually periodic, making $$f(x)$$ rational with denominator dividing $$1 - x^m$$; evaluating at $$x = 2/3$$ yields a contradiction.

### Problem B4

**Answer:** $$(\ln 2)^2$$.

Express via the Dirichlet eta function / integral representation and evaluate the regularized limit to obtain $$(\ln 2)^2$$.

### Problem B5

**Answer:** $$(a, b, c) = (9, 8, 7)$$.

Every equalizer passes through the incenter; testing integer triangles yields $$(9, 8, 7)$$ as the minimal triangle with exactly two distinct equalizers.

### Problem B6

**Answer:** $$\frac{2016!}{1953!} - 63! \cdot 2016$$.

Work over $$\mathbb{F}_{2017}$$ and apply inclusion–exclusion using $$1 + 1 + 2 + \cdots + 63 = 2017$$ to obtain $$\frac{2016!}{1953!} - 63! \cdot 2016$$.

</article>

---
layout: page
title: "The 81st Putnam Competition (2020) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2020/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2020</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 81st Edition (20 Feb 2021) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 81st Putnam Competition (held Saturday, February 20, 2021) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** How many positive integers $$N$$ are divisible by $$2020$$, have at most $$2020$$ decimal digits, and consist of a block of consecutive ones followed by a block of consecutive zeros?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** For a nonnegative integer $$k$$, evaluate
$$\sum_{j=0}^k 2^{k-j} \binom{k+j}{j}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$a_0 = \pi/2$$ and $$a_n = \sin(a_{n-1})$$ for $$n \geq 1$$. Determine whether $$\sum_{n=1}^\infty a_n^2$$ converges.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** A strip of $$N+2$$ squares starts with the two ends black and the middle $$N$$ white. Repeatedly pick a random white square and color a random neighbor black until no white square has a white neighbor. Let $$w(N)$$ be the expected number of white squares left. Find $$\lim_{N \to \infty} \frac{w(N)}{N}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$a_n$$ be the number of sets $$S$$ of positive integers with $$\sum_{k \in S} F_k = n$$, where $$F_1 = F_2 = 1$$ and $$F_{k+2} = F_{k+1} + F_k$$. Find the largest integer $$n$$ with $$a_n = 2020$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** For $$N \geq 1$$, let
$$f_N(x) = \sum_{n=0}^N \frac{N + 1/2 - n}{(N+1)(2n+1)} \sin((2n+1)x).$$
Determine the smallest constant $$M$$ such that $$f_N(x) \leq M$$ for all $$N$$ and all real $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$d(n)$$ be the binary digit sum of $$n$$. Determine
$$S = \sum_{k=1}^{2020} (-1)^{d(k)} k^3 \pmod{2020}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** For $$1 \leq k < n$$, Alice and Bob play with $$k$$ pegs in a row of $$n$$ holes, initially leftmost. A move shifts any peg to any vacant hole further right. Players alternate, Alice first; no legal move loses. For which $$(n, k)$$ does Alice win?
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Start with $$x_0 = 1$$ and $$0 < \delta < 1$$. Repeatedly sample $$x_{n+1} \sim \operatorname{Uniform}[0, x_n]$$, and let $$Z$$ be the least $$n$$ with $$x_n < \delta$$. Find $$\mathbb{E}[Z]$$ in terms of $$\delta$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$V_n$$ be the set of $$(2n+1)$$-tuples $$(s_0, \dots, s_{2n}) \in \mathbb{Z}^{2n+1}$$ with $$s_0 = s_{2n} = 0$$ and $$\lvert s_j - s_{j-1} \rvert = 1$$. Let $$q(\mathbf{v}) = 1 + \sum_{j=1}^{2n-1} 3^{s_j}$$, and let $$M(n)$$ be the average of $$1/q(\mathbf{v})$$ over $$V_n$$. Evaluate $$M(2020)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** For $$z_1, z_2, z_3, z_4 \in \mathbb{C}$$ with $$\lvert z_j \rvert = 1$$ and $$z_j \neq 1$$, prove that
$$3 - z_1 - z_2 - z_3 - z_4 + z_1 z_2 z_3 z_4 \neq 0.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** For every positive integer $$n$$, prove that
$$\sum_{k=1}^n (-1)^{\lfloor k(\sqrt{2} - 1) \rfloor} \geq 0.$$
</div>

## Solutions and Proof Sketches

### Problem A1

**Answer:** $$508536$$.

Write $$N = (10^a - 10^b)/9$$ with $$0 \leq b < a \leq 2020$$. Divisibility by $$2020 = 2^2 \cdot 5 \cdot 101$$ requires $$b \geq 2$$ and $$4 \mid (a - b)$$, yielding $$\sum_{b=2}^{2019} \lfloor (2020 - b)/4 \rfloor = 504 \cdot 1009 = 508536$$.

### Problem A2

**Answer:** $$4^k$$.

Applying Pascal's identity gives the recurrence $$S_k = 4S_{k-1}$$ with $$S_0 = 1$$, so $$S_k = 4^k$$.

### Problem A3

**Answer:** Diverges.

Since $$a_1 = 1$$ and $$\sin x \geq x - x^3/6$$ on $$[0, 1]$$, induction yields $$a_n \geq 1/\sqrt{n}$$, so $$a_n^2 \geq 1/n$$ and the series diverges by comparison with the harmonic series.

### Problem A4

**Answer:** $$\frac{1}{e}$$.

Establish a recurrence for $$w(N)$$ by conditioning on the first white square colored black and pass to the limit to get $$\lim_{N\to\infty} w(N)/N = e^{-1}$$.

### Problem A5

**Answer:** $$n = F_{4040} - 1$$.

Using $$F_1 + \cdots + F_{m-2} = F_m - 1$$ and analyzing the Fibonacci representation count $$a_n$$ shows the largest $$n$$ with $$a_n = k$$ is $$F_{2k} - 1$$.

### Problem A6

**Answer:** $$M = \frac{\pi}{4}$$.

Rewriting $$f_N(x) = \frac{1}{2}\sum_{n=0}^N \bigl(\frac{2}{2n+1} - \frac{1}{N+1}\bigr)\sin((2n+1)x)$$ and bounding the trigonometric sum shows the supremum is $$\frac{\pi}{4}$$.

### Problem B1

**Answer:** $$1990 \pmod{2020}$$ (equivalently $$-30 \pmod{2020}$$).

Applying $$\bigl(x\frac{d}{dx}\bigr)^3$$ at $$x = 1$$ to $$\prod_{j=0}^{10} (1 - x^{2^j})$$ and $$x^{2016}\prod_{j=0}^{4}(1 - x^{2^j})$$ gives $$\sum_{k=0}^{2047} (-1)^{d(k)} k^3 = \sum_{k=2016}^{2047} (-1)^{d(k)} k^3 = 0$$, leaving $$S \equiv -30 \equiv 1990 \pmod{2020}$$.

### Problem B2

**Answer:** Alice wins iff at least one of $$n, k$$ is odd.

When both $$n$$ and $$k$$ are even, Bob maintains a winning invariant by pairing; otherwise Alice reduces to an even–even state on move $$1$$.

### Problem B3

**Answer:** $$1 - \ln\delta$$.

Conditioning on $$x_1 = c$$ gives $$f(\delta) = 1 + \delta \int_\delta^1 \frac{f(u)}{u^2}\,du$$. Differentiating gives $$f'(\delta) = -1/\delta$$, and $$f(1) = 1$$ yields $$f(\delta) = 1 - \ln\delta$$.

### Problem B4

**Answer:** $$\frac{1}{4040}$$.

More generally, replacing $$3$$ by any $$a > 0$$, cyclic shifts group $$V_n$$ into orbits of size $$2n$$ whose reciprocals sum to $$1$$, so $$M(n) = \frac{1}{2n}$$ and $$M(2020) = \frac{1}{4040}$$.

### Problem B5

Show that $$\lvert 3 - z_1 - z_2 - z_3 \rvert^2 - \lvert 1 - z_1 z_2 z_3 \rvert^2 > 0$$ whenever $$z_1, z_2, z_3$$ lie on the unit circle away from $$1$$, contradicting $$\lvert 3 - z_1 - z_2 - z_3 - z_4 \rvert = 1$$.

### Problem B6

The sign sequence forms alternating blocks of $$+1$$ and $$-1$$ whose lengths follow the Sturmian pattern tied to $$\sqrt{2}$$, keeping every partial sum nonnegative.

</article>

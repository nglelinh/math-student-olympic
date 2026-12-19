---
layout: page
title: "Chapter 4: Analysis II — IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch04-analysis-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 4: Analysis II</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 4 &middot; Pages 29–38
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Before moving on to the theory of functions, continuity and integration, we will momentarily pause to consider a natural extension of the realm of sequences: namely, the concept of series. Problems about series are ubiquitous at the IMC and as such deserve their own section for practice.

## 4.1 Series

For a sequence $$(a_n)$$ of real numbers, the sum $$\sum_{n=1}^\infty a_n$$ is the *series* associated with $$a_n$$. If this series converges, then $$\lim_{n \to \infty} a_n = 0$$, but the converse is not true. However, if $$(a_n)$$ does not converge to zero, then the series cannot converge either. Some power series are particularly important to remember, as they can be used in myriad ways. Well known is

$$(1 + x)^\alpha = \sum_{k=0}^\infty \binom{\alpha}{k} x^k; \quad \text{in particular,} \quad \frac{1}{1 - x} = \sum_{k=0}^\infty x^k.$$

Integrating the latter yields

$$\log(1 - x) = -\sum_{k=1}^\infty \frac{x^k}{k}; \quad \text{inverting yields} \quad e^x = \sum_{k=0}^\infty \frac{x^k}{k!}.$$

Of course one may only use these power series on their domains of convergence, which is $$\lvert x \rvert < 1$$ for the former and all of $$\mathbb{R}$$ for the latter. Similarly, the series

$$\sin(x) = \sum_{k=0}^\infty (-1)^k \frac{x^{2k+1}}{(2k+1)!} \quad \text{and} \quad \cos(x) = \sum_{k=0}^\infty (-1)^k \frac{x^{2k}}{(2k)!}$$

converge on all of $$\mathbb{R}$$. To determine if a given series converges, it is often good practice to compare it to a series of which convergence or divergence is already known. For example, it is useful to know that

$$\sum_{n=1}^\infty \frac{1}{n^\alpha} \quad \text{converges precisely when } \alpha > 1.$$

The following theorem is sometimes useful to settle edge-cases when it comes to convergence.

**Proposition 4.1.** (Abel's Theorem) *Suppose that a formal power series converges on an open interval $$(-r, r)$$ to a function $$f$$. If the power series at $$x = r$$ also converges to some value $$L$$, then*

$$L = \lim_{x \to r} f(x).$$

The following proposition records two more criteria that are sometimes useful.

**Proposition 4.2.** *Let $$(a_n)$$ be a sequence such that $$\limsup \lvert a_{n+1}/a_n \rvert < 1$$. Then $$\sum_{n=1}^\infty a_n$$ converges. Similarly, if $$\limsup \lvert a_n \rvert^{1/n} < 1$$, the series converges.*

These may seem complicated, but in reality these are both direct consequences of the fact that a geometric series converges precisely when the multiplicative factor is in absolute value smaller than $$1$$.

## 4.2 Manipulating Series

We record here some conditions on when we can change the order of summation, which is sometimes useful but always requires some justification.

**Proposition 4.3.** *Let $$(a_n)$$ be a sequence of real numbers. If*

$$\sum_{n=1}^\infty \lvert a_n \rvert$$

*converges, so will*

$$\sum_{n=1}^\infty a_n$$

*and this limit is independent from the order of the terms.*

**Proposition 4.4.** *Let $$(a_{m,n})$$ be a multi-indexed sequence of real numbers. If*

$$\sum_{m=1}^\infty \sum_{n=1}^\infty \lvert a_{m,n} \rvert$$

*converges, then we have that*

$$\sum_{m=1}^\infty \sum_{n=1}^\infty a_{m,n} = \sum_{n=1}^\infty \sum_{m=1}^\infty a_{m,n}.$$

As in the previous section, some sequences can be written as $$a_n = f(n)$$ for some obvious choice of function $$f : \mathbb{R} \to \mathbb{R}$$. If $$f$$ is positive yet decreasing, we have the following estimates:

$$\sum_{n=a+1}^b f(n) \leqslant \int_a^b f(x)\,dx \leqslant \sum_{n=a}^{b-1} f(n) \quad \text{for all } a, b \in \mathbb{N}.$$

This often allows one to get a very sharp bound on the growth of a series of this kind; even though it does not give much information about the precise value of the series, it is certainly true that

$$\sum_{n=1}^\infty f(n) < \infty \iff \int_1^\infty f(x)\,dx < \infty,$$

which is often quite useful for establishing convergence or divergence of a series, provided computing the integral is much easier than analysing the series directly. When dealing with infinite products, the following proposition is often critical.

**Proposition 4.5.** *Let $$(a_n)$$ be a sequence of positive numbers. Then $$L := \sum_{i=1}^\infty a_n < \infty$$ if and only if $$\prod_{i=1}^\infty (1 + a_n) < \infty$$. More precisely, if this holds, then*

$$1 + L < \prod_{i=1}^\infty (1 + a_n) < e^L.$$

## 4.3 Examples

**Example 4.6.** Determine

$$\sum_{n=1}^\infty \frac{1}{n 2^n}.$$

**Solution:** We integrate the generating function:

$$\sum_{n=0}^\infty X^n = \frac{1}{1 - X} \implies \sum_{n=0}^\infty \frac{X^{n+1}}{n+1} = -\log(1 - X) \quad \text{for } \lvert X \rvert < 1.$$

Now plug in $$X = 1/2$$ to find that the series evaluates precisely to $$\log(2)$$. $$\triangle$$

**Example 4.7.** Prove that for any $$n \in \mathbb{N}$$, it holds that

$$\left(1 + \frac{1}{2}\right)\left(1 + \frac{1}{2^2}\right) \cdots \left(1 + \frac{1}{2^n}\right) < \frac{5}{2}.$$

**Solution:** Naively applying the proposition above, using that $$1/2 + 1/4 + \ldots = 1$$, we would bound this infinite product by $$e > 5/2$$, which is too coarse. To refine our approach, we may multiply both sides by $$2/3$$ to reduce to showing that the same product without the first factor is bounded above by $$5/3$$. Now since $$1/4 + 1/8 + \ldots = 1/2$$, the above proposition bounds this infinite product by $$\sqrt{e} < 5/3$$, completing the proof. $$\triangle$$

## 4.4 Exercises

**Problem 4.1.** Determine

$$\sum_{n=2}^\infty \frac{1}{n(n - 1)}.$$

**Problem 4.2.** Determine the sum

$$\frac{1}{3} + \frac{2}{9} + \frac{3}{27} + \frac{4}{81} + \ldots$$

**Problem 4.3.** Let $$(a_n)$$ satisfy $$a_n > 0$$ and $$a_n < a_{2n} + a_{2n+1}$$ for all $$n \geqslant 1$$. Show that $$\sum_{n=1}^\infty a_n$$ diverges.

**Problem 4.4.** Let $$(a_n)$$ be a decreasing sequence of positive real numbers. Prove that $$\sum_{n=1}^\infty a_n$$ converges if and only if $$\sum_{n=1}^\infty 2^n a_{2^n}$$ converges.

**Problem 4.5.** Determine

$$\frac{0}{1!} + \frac{1}{2!} + \frac{2}{3!} + \ldots$$

**Problem 4.6.** Let $$0 < x < 1$$. Compute the product

$$\prod_{n=0}^\infty \left(1 + x^{2^n}\right).$$

**Problem 4.7.** For each positive integer $$n$$, define

$$S_n = \sum_{\substack{x, y \leqslant n \\ x + y \geqslant n}} \frac{1}{xy}.$$

Determine $$\lim_{n \to \infty} S_n$$.

**Problem 4.8.** Compute

$$\frac{3}{1 \cdot 2} - \frac{5}{2 \cdot 3} + \frac{7}{3 \cdot 4} - \frac{9}{4 \cdot 5} + \ldots$$

**Problem 4.9.** Let the Fibonacci sequence be given by $$F_0 = F_1 = 1$$ and $$F_{n+2} = F_{n+1} + F_n$$ for all $$n \geqslant 0$$. Determine

$$\sum_{n=1}^\infty \frac{F_n}{F_{n-1} F_{n+1}} \quad \text{and} \quad \sum_{n=1}^\infty \frac{1}{F_{n-1} F_{n+1}}.$$

**Problem 4.10.** Compute the infinite product

$$\prod_{n=2}^\infty \frac{n^3 - 1}{n^3 + 1}.$$

**Problem 4.11.** Prove the identity

$$4 \sum_{k=1}^n k \sin\left(\frac{k\pi}{2n}\right)^2 = (n + 1)^2 + \cot\left(\frac{\pi}{2n}\right)^2.$$

**Problem 4.12.** Determine all real $$\alpha > 0$$ with the property that

$$\sum_{n=1}^\infty \frac{2012}{(n + \alpha)(16n + 2012)} = 1.$$

**Problem 4.13.** Let $$x_1, \ldots, x_n \in \mathbb{R}$$. Show that

$$\sum_{i=1}^n \sum_{j=1}^n \min(i, j) x_i x_j \geqslant 0.$$

**Problem 4.14.** Compute

$$\sum_{n=0}^\infty \frac{n}{n^4 + n^2 + 1}.$$

**Problem 4.15.** Let $$\lvert x \rvert < 1$$ be a real number. Determine

$$\frac{x}{x + 1} + \frac{x^2}{(x + 1)(x^2 + 1)} + \frac{x^4}{(x + 1)(x^2 + 1)(x^4 + 1)} + \ldots$$

**Problem 4.16.** Determine

$$\sum_{n=1}^\infty \frac{1}{n(2n + 1)}.$$

**Problem 4.17.** Compute the series

$$\sum_{n=1}^\infty \frac{1}{n(9n^2 - 1)}.$$

**Problem 4.18.** Compute

$$\sum_{n=0}^\infty \frac{(-1)^n}{3n + 1}.$$

**Problem 4.19.** Let $$B(n)$$ denote the number of ones in the binary expansion of the positive integer $$n$$. Determine

$$\sum_{n=1}^\infty \frac{B(n)}{n(n + 1)}.$$

**Problem 4.20.** Show that the sum

$$\sum_{n=1}^\infty (-1)^n \frac{\log(n)}{n^\alpha}$$

converges for all $$\alpha > 0$$.

**Problem 4.21.** ($$\ast$$) Determine the sum

$$\sum_{k=1}^\infty \frac{6^k}{(3^{k+1} - 2^{k+1})(3^k - 2^k)}.$$

**Problem 4.22.** ($$\ast$$) Let $$T$$ be the set of triples $$(a, b, c)$$ of positive integers for which there exists a triangle with side lengths $$a, b$$ and $$c$$. Determine

$$\sum_{(a, b, c) \in T} \frac{2^a}{3^b 5^c}.$$

**Problem 4.23.** ($$\ast$$) Determine the double sum

$$\sum_{n=1}^\infty \sum_{m=1}^\infty \frac{1}{m^2 n + m n^2 + 2mn}.$$

**Problem 4.24.** ($$\ast$$) Find the value of the double sum

$$\sum_{n=1}^\infty \sum_{m=1}^\infty \frac{m^2 n}{3^m (n 3^m + m 3^n)}.$$

**Problem 4.25.** ($$\ast$$) Compute

$$\sum_{n=1}^\infty \sum_{m=1}^\infty \frac{1}{mn(m + n + 1)}.$$

What about

$$\sum_{k=1}^\infty \sum_{n=1}^\infty \sum_{m=1}^\infty \frac{1}{mnk(m + n + k + 1)}?$$

Can you generalise this to more variables?

**Problem 4.26.** ($$\ast$$) Compute

$$\sum_{n=0}^\infty \cos^{-1}(n^2 + n + 1),$$

where $$\cos^{-1}(t)$$ for $$t > 0$$ is defined as the unique $$\theta \in (0, \pi/2]$$ such that $$\cos(\theta) = t$$. *(Note: the original PDF writes $$\cos^{-1}$$, though $$\cot^{-1}$$ is standard for $$t > 0$$.)*

**Problem 4.27.** ($$\ast$$) Determine the value of the double sum

$$\sum_{k=1}^\infty \frac{(-1)^{k-1}}{k} \sum_{n=0}^\infty \frac{1}{k 2^n + 1}.$$

**Problem 4.28.** ($$\ast$$) Let $$\alpha(n)$$ denote the number of zeroes in the expansion of $$n$$ in base $$3$$. For which positive $$x$$ does the series

$$\sum_{n=1}^\infty \frac{x^{\alpha(n)}}{n^3}$$

converge?

## 4.5 IMC Problems

**Problem 4.29.** (1995) ($$\ast$$) Let $$(b_n)$$ be the sequence of real numbers defined by $$b_0 = 1$$ and $$b_{n+1} = 2 + \sqrt{b_n} - 2\sqrt{1 + \sqrt{b_n}}$$. Compute

$$\sum_{n=1}^\infty b_n 2^n.$$

**Problem 4.30.** (1996) ($$\ast$$) Show that

$$\lim_{x \to \infty} \sum_{n=1}^\infty \frac{nx}{(n^2 + x)^2} = \frac{1}{2}.$$

**Problem 4.31.** (1997) ($$\ast$$) Let $$(a_n)$$ be a sequence of positive numbers with $$\lim_{n \to \infty} a_n = 0$$. Determine

$$\lim_{n \to \infty} \frac{1}{n} \sum_{k=1}^n \log\left(\frac{k}{n} + a_n\right).$$

**Problem 4.32.** (1997) Show that

$$\sum_{n=1}^\infty \frac{(-1)^n \sin(\log(n))}{n^\alpha}$$

converges if and only if $$\alpha > 0$$.

**Problem 4.33.** (1999) Let $$\pi : \mathbb{N} \to \mathbb{N}$$ be a bijection. Show that the following sum diverges:

$$\sum_{n=1}^\infty \frac{\pi(n)}{n^2}.$$

**Problem 4.34.** (2001) Determine

$$\lim_{t \to 1} (1 - t) \sum_{n=1}^\infty \frac{t^n}{1 + t^n}.$$

**Problem 4.35.** (2003) ($$\ast$$) Let $$(a_n)$$ be the sequence defined by $$a_0 = 1$$ and

$$a_{n+1} = \frac{1}{n + 1} \sum_{k=0}^n \frac{a_k}{n - k + 2}.$$

Find the limit

$$\lim_{n \to \infty} \sum_{k=0}^n \frac{a_k}{2^k}.$$

**Problem 4.36.** (2010) ($$\ast$$) Determine

$$\sum_{k=0}^\infty \frac{1}{(4k + 1)(4k + 2)(4k + 3)(4k + 4)}.$$

**Problem 4.37.** (2011) ($$\ast$$) Determine the value of

$$\sum_{n=1}^\infty \log\left(1 + \frac{1}{n}\right) \log\left(1 + \frac{1}{2n}\right) \log\left(1 + \frac{1}{2n + 1}\right).$$

**Problem 4.38.** (2012) ($$\ast$$) Define a sequence $$(a_n)$$ by setting $$a_0 = 1$$, $$a_1 = 1/2$$ and further

$$a_{n+1} = \frac{n a_n^2}{1 + (n + 1)a_n} \quad \text{for all } n \geqslant 1.$$

Show that the series $$\sum_{k=0}^\infty \frac{a_{k+1}}{a_k}$$ converges and determine its limit.

**Problem 4.39.** (2014) ($$\ast$$) Consider the sequence

$$(a_n) = (1, 1, 2, 1, 2, 3, 1, 2, 3, 4, 1, 2, 3, 4, 5, \ldots)$$

Determine all pairs $$(\alpha, \beta)$$ of positive real numbers such that

$$\lim_{n \to \infty} \frac{1}{n^\alpha} \sum_{k=1}^n a_k = \beta.$$

**Problem 4.40.** (2015) Define a sequence $$a_n$$ by $$a_0 = 0$$, $$a_1 = 3/2$$ and $$a_{n+2} = \frac{5}{2} a_{n+1} - a_n$$ for all $$n \geqslant 0$$. Determine

$$\sum_{n=0}^\infty \frac{1}{a_{2^n}}.$$

**Problem 4.41.** (2015) Prove that

$$\sum_{n=1}^\infty \frac{1}{\sqrt{n}(n + 1)} < 2.$$

**Problem 4.42.** (2016) Let $$(x_n)$$ be a sequence of positive real numbers such that

$$\sum_{n=1}^\infty \frac{x_n}{2n - 1} = 1.$$

Show that

$$\sum_{k=1}^\infty \sum_{n=1}^k \frac{x_n}{k^2} \leqslant 2.$$

**Problem 4.43.** (2018) Let $$(a_n)$$ and $$(b_n)$$ be two sequences of positive numbers. Show that

$$\sum_{n=1}^\infty \sqrt{\frac{a_n}{b_n}} < \infty \iff \text{there exists } (c_n) \text{ such that } \sum_{n=1}^\infty \frac{a_n}{c_n} < \infty \quad \text{and} \quad \sum_{n=1}^\infty \frac{c_n}{b_n} < \infty.$$

**Problem 4.44.** (2018) Let $$(a_n)$$ be defined by $$a_0 = 0$$ and $$a_{n+1}^3 = a_n^2 - 8$$. Prove that

$$\sum_{n=0}^\infty \lvert a_{n+1} - a_n \rvert < \infty.$$

**Problem 4.45.** (2019) Evaluate the product

$$\prod_{n=3}^\infty \frac{(n^3 + 3n)^2}{n^6 - 64}.$$

</article>

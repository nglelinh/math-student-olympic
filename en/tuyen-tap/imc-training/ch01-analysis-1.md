---
layout: page
title: "Chapter 1: Analysis I — IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch01-analysis-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 1: Analysis I</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 1 &middot; Pages 5–14
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Real analysis problems are very common at the IMC. The fundamentals of this interesting field of study contain many cute yet powerful lemmas that can be exploited in non-trivial ways to solve some pleasantly tricky problems, often without the need for tedious $$\epsilon, \delta$$-proofs. Due to the scope of this topic, we split its treatment into many separate sections; the first two will cover the theory of sequences and series, whereas the latter two will focus on functions, continuity and integration. Let us start with sequences first.

## 1.1 Real sequences

Let us start by recalling a handful of topological notions about subsets of the real numbers. We assume the reader to be familiar with the standard topology on $$\mathbb{R}$$.

**Definition 1.1.** Let $$S \subset \mathbb{R}$$. We say some $$x \in S$$ is an *interior point* if there exists some open neighbourhood $$x \in U \subset S$$. We say some $$x \in S$$ is *isolated* if for some open $$U \ni x$$ we have $$U \cap S = \{x\}$$.

We say that some $$x \in \mathbb{R}$$ is a *limit point* of $$S$$ if for every open $$U \ni x$$, the set $$U \cap S$$ is infinite. We say some $$x \in \mathbb{R}$$ is an *edge point* of $$S$$ if for every open $$U \ni x$$, the sets $$U \cap S$$ and $$U \cap (\mathbb{R} \setminus S)$$ are both non-empty.

**Definition 1.2.** We say some $$x \in \mathbb{R}$$ is a *limit point* of a sequence $$(a_n)_{n \in \mathbb{N}}$$ if some subsequence of $$(a_n)$$ converges to $$x$$. The infimum of this set is denoted by $$\liminf a_n$$, and the supremum of this set is denoted $$\limsup a_n$$. Recall that a sequence converges precisely when these two notions agree.

The following elementary results are sometimes very useful when proving statements about sequences.

**Lemma 1.3.** *Every sequence of real numbers contains a monotone subsequence.*

**Lemma 1.4.** *Every bounded monotonous sequence of real numbers is convergent.*

**Proposition 1.5.** (Bolzano–Weierstraß) *Every bounded sequence in $$\mathbb{R}$$, or even $$\mathbb{R}^n$$, contains a convergent subsequence.*

## 1.2 Sequences and functions

Even though a thorough treatment of functions is left to the next chapter, it is impossible to omit them completely from any comprehensive treatment of sequences and series. Often sequences are recursively defined, which one can generally write as $$a_n = f(a_{n-1}, \ldots, a_{n-k})$$. We recall the following definition, which is typically more useful than the standard $$\epsilon, \delta$$-definition.

**Definition 1.6.** A function $$f : U \to \mathbb{R}$$ for some subset $$U \subset \mathbb{R}$$ is called *continuous* at some $$x \in U$$ if for every sequence $$(a_n)$$ of elements in $$U$$ that converges to $$x$$, the sequence $$f(a_n)$$ converges to $$f(x)$$. We say that $$f$$ is *continuous* if it is so at all $$x \in U$$.

This definition makes it very easy to determine the possible limit values of a recursively defined function.

**Proposition 1.7.** *Let $$(a_n)$$ be a recursively defined sequence by $$a_n = f(a_{n-1}, \ldots, a_{n-k})$$ for some function $$f$$. Suppose that $$(a_n)$$ converges to some limit $$L$$. Then $$L = f(L, \ldots, L)$$.*

However, it does not show that such a sequence should even converge in the first place. The following theorem sometimes helps with this.

**Proposition 1.8.** (Banach's Fixed Point Theorem) *Let $$X$$ be a closed connected subset of $$\mathbb{R}$$. Suppose that $$f$$ is a contraction; in other words, there exists some $$0 < c < 1$$ such that*

$$\lvert f(x) - f(y) \rvert \leqslant c \lvert x - y \rvert \quad \text{for all } x, y \in X.$$

*Then there exists a unique solution $$x^*$$ to the equation $$f(x) = x$$. In addition, for any $$x_0 \in X$$, the sequence defined by $$x_n = f(x_{n-1})$$ for $$n \geqslant 1$$ converges to $$x^*$$.*

By definition of the Riemann integral, we know that for an integrable function $$f$$, a sum of the form

$$\sum_{i=1}^n f(x_i)(a_{i+1} - a_i) \quad \text{converges to} \quad \int_a^b f(x)\,dx$$

if $$x_i \in (a_i, a_{i+1})$$ for some elements $$a = a_0 < \ldots < a_{n+1} = b$$ and the partition length goes to zero as $$n \to \infty$$. The definition of Riemann sums does not make it easy to actually compute the integral, so sometimes a sum is cleverly disguised as one. This way, its value can only be determined by recognising the integral that it secretly defines. However, these can be very difficult to spot when hidden well.

## 1.3 Inequalities

The real numbers enjoy the property of being totally ordered. This allows them to satisfy many interesting and useful inequalities, the most fundamental of which is the following:

$$x^2 \geqslant 0 \quad \text{for all } x \in \mathbb{R}, \text{ and} \quad x^2 = 0 \iff x = 0.$$

Another very famous and often useful inequality is the following.

**Theorem 1.9.** *Let $$a_1, \ldots, a_n > 0$$ be positive real numbers and define for $$p \neq 0$$,*

$$M_p = \left(\frac{a_1^p + \ldots + a_n^p}{n}\right)^{1/p}, \quad \text{and} \quad M_0 = \sqrt[n]{a_1 \cdots a_n}.$$

*Then if $$p < q$$, we have $$M_p \leqslant M_q$$. Equality holds if and only if all $$a_i$$ are equal. In particular, we have*

$$\frac{a_1 + \ldots + a_n}{n} \geqslant \sqrt[n]{a_1 \cdots a_n} \geqslant \frac{n}{\frac{1}{a_1} + \ldots + \frac{1}{a_n}}.$$

An even more general version using weights can be deduced from Jensen's Inequality, which is discussed in the next chapter. The following is also very famous.

**Theorem 1.10.** (Cauchy–Schwarz) *Let $$X$$ be an inner product space and let $$u, v \in X$$. Then $$\lvert u \cdot v \rvert \leqslant \lVert u \rVert \cdot \lVert v \rVert$$. Equality only holds when $$u$$ and $$v$$ are linearly dependent. In particular, for any $$x, y \in \mathbb{R}^n$$, it holds that*

$$\left(\sum_{i=1}^n x_i y_i\right)^2 \leqslant \left(\sum_{i=1}^n x_i^2\right)\left(\sum_{i=1}^n y_i^2\right).$$

The following inequality may seem obvious after digesting its content, but it can be used in non-trivial ways.

**Proposition 1.11.** (Rearrangement Inequality) *Let $$x_1 \geqslant \ldots \geqslant x_n$$ and $$y_1 \geqslant \ldots \geqslant y_n$$ be real numbers. Then for any $$\sigma \in S_n$$, we have*

$$x_1 y_1 + \ldots + x_n y_n \geqslant x_1 y_{\sigma(1)} + \ldots + x_n y_{\sigma(n)} \geqslant x_1 y_n + \ldots + x_n y_1.$$

This can be used to deduce the following.

**Theorem 1.12.** (Tsjebychev's Inequality) *Let $$x_1 \geqslant \ldots \geqslant x_n$$ and $$y_1 \geqslant \ldots \geqslant y_n$$ be real numbers. Then*

$$\frac{x_1 y_1 + \ldots + x_n y_n}{n} \geqslant \frac{x_1 + \ldots + x_n}{n} \cdot \frac{y_1 + \ldots + y_n}{n} \geqslant \frac{x_1 y_n + \ldots + x_n y_1}{n}.$$

The following inequalities help deal with arbitrary exponents.

**Proposition 1.13.** (Bernoulli's Inequality) *Let $$r \geqslant 1$$ and let $$x > -1$$. Then*

$$(1 + x)^r \geqslant 1 + rx.$$

**Proposition 1.14.** (Schur's Inequality) *Let $$x, y, z \geqslant 0$$ and $$t > 0$$. Then*

$$x^t(x - y)(x - z) + y^t(y - z)(y - x) + z^t(z - x)(z - y) \geqslant 0.$$

## 1.4 Examples

**Example 1.15.** Prove that

$$\sqrt{6 + \sqrt{6 + \sqrt{6 + \ldots}}}$$

converges and determine its limit.

**Solution:** We formalise the problem first: let $$a_1, a_2, \ldots$$ be the sequence defined by

$$a_1 = \sqrt{6} \quad \text{and} \quad a_{n+1} = \sqrt{6 + a_n}$$

for all $$n \geqslant 1$$. We are then tasked to show that $$\lim_{n \to \infty} a_n$$ converges and to find its value. To show that it converges, we will show that it is both increasing and bounded above. Indeed, it quickly follows that

$$a_n \leqslant 3 \implies a_{n+1} = \sqrt{6 + a_n} \leqslant \sqrt{9} = 3,$$

so the sequence is bounded by induction. To show it is increasing, we note that

$$a_{n+1} \geqslant a_n \iff 6 + a_n \geqslant a_n^2 \iff a_n \in [-2, 3].$$

Convergence follows. Since the function $$f(x) = \sqrt{6 + x}$$ is continuous for $$x > -6$$, it follows that the limit $$L$$ of the sequence must satisfy $$f(L) = L$$; i.e. it must hold that $$L = \sqrt{6 + L}$$. It readily follows that $$L = 3$$. $$\triangle$$

**Example 1.16.** Determine

$$\lim_{n \to \infty} \left(\frac{1}{n} + \frac{1}{n+1} + \ldots + \frac{1}{2n-1}\right).$$

**Solution:** Define a function $$f$$ by setting $$f(x) = 1/n$$ if $$x \in [n, n+1]$$ as $$n$$ ranges over the positive integers. Then note that on the interval $$[n, n+1]$$, we have that

$$\left\lvert f(x) - \frac{1}{x} \right\rvert \leqslant \frac{1}{n} - \frac{1}{n+1} = \frac{1}{n(n+1)}.$$

One may then compute that

$$\frac{1}{n+1} \geqslant \int_n^{2n} \left\lvert f(x) - \frac{1}{x} \right\rvert dx = \sum_{k=n}^{2n-1} \frac{1}{k} - \int_n^{2n} \frac{1}{x}\,dx = \sum_{k=n}^{2n-1} \frac{1}{k} - \log(2).$$

If we now let $$n \to \infty$$, the error tends to zero and we find that the limit equals $$\log(2)$$, completing the proof. $$\triangle$$

## 1.5 Exercises

**Problem 1.1.** Prove that for all $$x, y, z \in \mathbb{R}$$,

$$x^2 + y^2 + z^2 \geqslant xy + yz + zx.$$

**Problem 1.2.** Let $$(x_n)$$ be the sequence defined by $$x_0 = 1$$ and $$x_{n+1} = \sin(x_n)$$. Similarly, let $$(y_n)$$ be defined by $$y_0 = 1$$ and $$y_{n+1} = \cos(y_n)$$. Show that both sequences converge.

**Problem 1.3.** Consider the sequences

$$a_n = \frac{\operatorname{lcm}(1, 2, \ldots, n)}{n!} \quad \text{and} \quad b_n = \frac{\operatorname{lcm}(1, 2, \ldots, n-1)}{\operatorname{lcm}(1, 2, \ldots, n)}.$$

Do any of these sequences converge? If so, what is their limit?

**Problem 1.4.** Let $$a, b > 0$$ and let $$n \in \mathbb{N}$$. Show that

$$\frac{a^n + b^n}{2} \geqslant \left(\frac{a + b}{2}\right)^n.$$

**Problem 1.5.** Let $$a, b > 0$$. Now define two sequences $$(a_n)$$ and $$(b_n)$$ by setting $$a_0 = a$$ and $$b_0 = b$$, and further

$$a_n = \frac{a_{n-1} + b_{n-1}}{2} \quad \text{and} \quad b_n = \sqrt{a_{n-1} b_{n-1}} \quad \text{for all } n \geqslant 1.$$

Show that $$a_n$$ and $$b_n$$ converge to the same limit.

**Problem 1.6.** Let $$(a_n)$$ be the sequence given by $$a_1 = \sqrt{2}$$ and $$a_{n+1} = \sqrt{2}^{a_n}$$ for all $$n \geqslant 1$$. Prove that $$(a_n)$$ converges and determine its limit.

**Problem 1.7.** Prove that

$$\sqrt{1 + 2\sqrt{1 + 3\sqrt{1 + 4\sqrt{1 + \ldots}}}} = 3.$$

**Problem 1.8.** Let $$(a_n)$$ be a sequence of real numbers satisfying $$(2 - a_n)a_{n+1} = 1$$ for all $$n \geqslant 1$$. Show $$(a_n)$$ converges and determine its limit.

**Problem 1.9.** Prove that

$$\sqrt{7 - \sqrt{7 + \sqrt{7 - \sqrt{7 + \ldots}}}}$$

converges and determine its limit.

**Problem 1.10.** Show that the sequence given by

$$a_n = \sqrt{1 + \sqrt{2 + \sqrt{3 + \ldots + \sqrt{n}}}}$$

is convergent.

**Problem 1.11.** For any $$n \geqslant 1$$, define

$$a_n = \frac{1 \cdot 4 \cdot 7 \cdots (3n - 2)}{2 \cdot 5 \cdot 8 \cdots (3n - 1)}.$$

Prove that

$$\frac{1}{\sqrt{3n + 1}} \leqslant a_n \leqslant \frac{1}{\sqrt[3]{3n + 1}}.$$

**Problem 1.12.** Let $$d \in \mathbb{R}$$. For each positive integer $$m$$, define the sequence $$a_m(n)$$ by setting $$a_m(0) = d \cdot 2^{-m}$$ and $$a_m(n+1) = a_m(n)^2 + 2a_m(n)$$ for all $$n \geqslant 0$$. Determine the limit given by $$\lim_{n \to \infty} a_n(n)$$.

**Problem 1.13.** Let $$\alpha \in \mathbb{R}$$ be given and define the sequence $$(a_n)$$ by $$a_0 = \alpha$$, $$a_1 = 1$$ and further $$a_{n+2} = \lvert a_{n+1} - a_n \rvert$$ for all $$n \geqslant 0$$. For which choices of $$\alpha$$ does this sequence contain repeats? Alternatively, for which choices of $$\alpha$$ does the sequence eventually become periodic?

**Problem 1.14.** Let $$\alpha > 0$$. Prove that

$$\lim_{n \to \infty} \left(1 + \frac{\alpha}{n}\right)^n = e^{\alpha}.$$

**Problem 1.15.** Does the sequence $$a_n = \tan(\pi\sqrt{n^2 - n})$$ converge?

**Problem 1.16.** Let $$(a_n)_{n \geqslant 0}$$ be a sequence satisfying $$a_{n+1} = 4a_n(1 - a_n)$$ for all $$n \geqslant 0$$. How many such sequences satisfy $$a_{2023} = a_0$$?

**Problem 1.17.** Let $$m, n \in \mathbb{N}$$. Determine

$$\lim_{x \to 0} \frac{\cos(x)^{1/m} - \cos(x)^{1/n}}{x^2}.$$

**Problem 1.18.** Let $$x_1, \ldots, x_n \in \mathbb{R}$$ and let $$y_1, \ldots, y_n > 0$$. Prove that

$$\frac{x_1^2}{y_1} + \ldots + \frac{x_n^2}{y_n} \geqslant \frac{(x_1 + \ldots + x_n)^2}{y_1 + \ldots + y_n}.$$

**Problem 1.19.** Prove that for any integer $$n > 1$$, it holds that

$$1 \cdot 3 \cdot 5 \cdots (2n - 1) < n^n.$$

**Problem 1.20.** Prove that for all $$a, b, c > 0$$, it holds that

$$\frac{bc}{b + c} + \frac{ca}{c + a} + \frac{ab}{a + b} \leqslant \frac{a + b + c}{2}.$$

**Problem 1.21.** Prove that for all $$x, y, z \in \mathbb{R}$$, it holds that

$$x^4 + y^4 + z^2 \geqslant \sqrt{8}\,xyz.$$

**Problem 1.22.** Prove that for all $$x, y, z \in \mathbb{R}$$, it holds that

$$x^2 + y^2 + z^2 \geqslant x\sqrt{y^2 + z^2} + y\sqrt{x^2 + z^2}.$$

When does equality hold?

**Problem 1.23.** Let $$x, y, z \geqslant 0$$ satisfy $$(1 + x)(1 + y)(1 + z) = 8$$. Prove that $$xyz \leqslant 1$$.

**Problem 1.24.** Prove that for all $$x, y, z, w > 0$$, it holds that

$$\frac{1}{x} + \frac{1}{y} + \frac{4}{z} + \frac{16}{w} \geqslant \frac{64}{x + y + z + w}.$$

**Problem 1.25.** Prove that for any $$x, y \geqslant 0$$, it holds that

$$x^4 + y^4 + 8 \geqslant 8xy.$$

**Problem 1.26.** Let $$m \in \mathbb{N}$$ and let $$a, b > 0$$. Prove that

$$\left(1 + \frac{a}{b}\right)^m + \left(1 + \frac{b}{a}\right)^m \geqslant 2^{m+1}.$$

**Problem 1.27.** Let $$m, n \in \mathbb{N}$$ and $$x, y \geqslant 0$$. Prove that

$$x^m y^n \leqslant \left(\frac{mx + ny}{m + n}\right)^{m+n}.$$

**Problem 1.28.** Let $$n \geqslant 2$$ be an integer and $$a > 1$$. Prove that

$$a^n - 1 > n\left(a^{\frac{n+1}{2}} - a^{\frac{n-1}{2}}\right).$$

**Problem 1.29.** Let $$A, B$$ and $$C$$ be the angles of some triangle. Prove that

$$\sin(A) + \sin(B) + \sin(C) \geqslant \frac{3\sqrt{3}}{2}.$$

**Problem 1.30.** Let $$a_1, a_2, a_3 > 0$$. Prove that

$$\frac{a_1^2 + a_2^2 + a_3^2}{a_1^3 + a_2^3 + a_3^3} \geqslant \frac{a_1^3 + a_2^3 + a_3^3}{a_1^4 + a_2^4 + a_3^4}.$$

**Problem 1.31.** Let $$a, b, p \in \mathbb{R}$$ with $$0 \leqslant p \leqslant 1$$. Prove that

$$\lvert a + b \rvert^p \leqslant \lvert a \rvert^p + \lvert b \rvert^p.$$

**Problem 1.32.** Let $$n > 8$$. Which of $$\sqrt{n}^{\sqrt{n+1}}$$ and $$\sqrt{n+1}^{\sqrt{n}}$$ is bigger?

**Problem 1.33.** Let $$0 \leqslant p, q, r \leqslant 1$$. Prove that

$$(p - q)(q - r)(r - p) < \frac{8}{27}.$$

**Problem 1.34.** Let $$a, b, c, A, B, C \in \mathbb{R}$$ with $$a, A \neq 0$$. Suppose that

$$\lvert ax^2 + bx + c \rvert \leqslant \lvert Ax^2 + Bx + C \rvert$$

for all $$x \in \mathbb{R}$$. Prove that

$$\lvert b^2 - 4ac \rvert \leqslant \lvert B^2 - 4AC \rvert.$$

**Problem 1.35.** Let $$x_1, \ldots, x_n$$ be a permutation of the set $$\{1, 2, \ldots, n\}$$. Determine the maximal value of

$$x_1 x_2 + x_2 x_3 + \ldots + x_{n-1} x_n + x_n x_1.$$

**Problem 1.36.** Prove that for any $$n \in \mathbb{N}$$ it holds that

$$\frac{1}{2ne} < \frac{1}{e} - \left(1 - \frac{1}{n}\right)^n < \frac{1}{ne}.$$

**Problem 1.37.** ($$\ast$$) Let $$a \neq 1$$ be a positive real number. Determine

$$\lim_{x \to \infty} \left(\frac{a^x - 1}{x(a - 1)}\right)^{1/x}.$$

**Problem 1.38.** ($$\ast$$) Determine

$$\lim_{n \to \infty} \frac{1}{\sqrt{n}} \left(\frac{1}{\sqrt{1}} + \frac{1}{\sqrt{2}} + \ldots + \frac{1}{\sqrt{n}}\right).$$

**Problem 1.39.** ($$\ast$$) Determine

$$\lim_{k \to \infty} \frac{1}{k} \int_0^k (1 + \sin(2x))^{1/x}\,dx.$$

**Problem 1.40.** ($$\ast$$) Determine the limit

$$\lim_{n \to \infty} \left(\left(\frac{1}{n}\right)^1 \left(\frac{2}{n}\right)^2 \cdots \left(\frac{n}{n}\right)^n\right)^{1/n^2}.$$

**Problem 1.41.** ($$\ast$$) Given $$x \in \mathbb{R}$$, determine the value of the limit

$$\lim_{n \to \infty} \cos\frac{x}{2} \cdot \cos\frac{x}{4} \cdots \cos\frac{x}{2^n}.$$

**Problem 1.42.** ($$\ast$$) Show that

$$\lim_{n \to \infty} \frac{1}{n} \left(\frac{2 \cdot 4 \cdots (2n)}{1 \cdot 3 \cdots (2n - 1)}\right)^2 = \pi.$$

**Problem 1.43.** ($$\ast$$) Let $$a_1, \ldots, a_n \geqslant 0$$. Prove that

$$(1 + a_1) \cdots (1 + a_n) \geqslant \left(1 + \sqrt[n]{a_1 \cdots a_n}\right)^n.$$

**Problem 1.44.** ($$\ast$$) Consider $$a_1, \ldots, a_n \geqslant 0$$ such that $$a_1 + \ldots + a_n = 1$$. Prove that

$$(a_1 + a_2)(a_1 + a_2 + a_3) \cdots (a_1 + a_2 + \ldots + a_{n-1}) \geqslant 4^{n-1} a_1 \cdots a_n.$$

**Problem 1.45.** ($$\ast$$) Let $$a_1 < a_2 < \ldots < a_{2n+1}$$ be real numbers. Prove that

$$\sqrt[n]{a_1 - a_2 + a_3 - \ldots - a_{2n} + a_{2n+1}} \geqslant \sqrt[n]{a_1} - \sqrt[n]{a_2} + \sqrt[n]{a_3} - \ldots - \sqrt[n]{a_{2n}} + \sqrt[n]{a_{2n+1}}.$$

**Problem 1.46.** ($$\ast$$) Let $$n > 1$$ and $$x_1, \ldots, x_n > 0$$ such that $$x_1 + \ldots + x_n = 1$$. Prove that

$$\frac{x_1}{\sqrt{1 - x_1}} + \ldots + \frac{x_n}{\sqrt{1 - x_n}} \geqslant \frac{\sqrt{x_1} + \ldots + \sqrt{x_n}}{\sqrt{n - 1}}.$$

**Problem 1.47.** ($$\ast$$) Let $$a, b, c$$ be the sides of a triangle. Prove that

$$\frac{3}{2} \leqslant \frac{a}{b + c} + \frac{b}{c + a} + \frac{c}{a + b} \leqslant 2.$$

**Problem 1.48.** ($$\ast$$) Let $$a_1, \ldots, a_n \geqslant 0$$ and $$b_1, \ldots, b_n \geqslant 0$$. Prove that

$$(a_1 \cdots a_n)^{1/n} + (b_1 \cdots b_n)^{1/n} \leqslant \bigl((a_1 + b_1) \cdots (a_n + b_n)\bigr)^{1/n}.$$

## 1.6 IMC Problems

**Problem 1.49.** (1996) ($$\ast$$) Let $$(a_n)$$ be the sequence defined by $$a_1 = 1$$ and

$$a_n = \frac{1}{n} \sum_{k=1}^{n-1} a_k a_{n-k}$$

for all $$n \geqslant 2$$. Show that $$2/3 \leqslant \limsup \lvert a_n \rvert^{1/n} < 1/\sqrt{2}$$.

**Problem 1.50.** (1996) ($$\ast$$) Prove that for every sequence $$(a_n)$$ of positive real numbers with $$\sum_{n=1}^{\infty} a_n < \infty$$, we have

$$\sum_{n=1}^{\infty} (a_1 a_2 \cdots a_n)^{1/n} < e \sum_{n=1}^{\infty} a_n.$$

**Problem 1.51.** (1999) Let $$x_1, \ldots, x_n \geqslant -1$$ satisfy $$\sum_{i=1}^n x_i^3 = 0$$. Prove that $$\sum_{i=1}^n x_i \leqslant n/3$$.

**Problem 1.52.** (2000) Let $$(x_i)$$ be a decreasing sequence of positive numbers. Prove that

$$\left(\sum_{i=1}^n x_i^2\right)^{1/2} \leqslant \sum_{i=1}^n \frac{x_i}{\sqrt{i}}.$$

**Problem 1.53.** (2001) ($$\ast$$) Let $$a_0 = \sqrt{2}$$, $$b_0 = 2$$ and further $$a_{n+1} = \sqrt{2 - \sqrt{4 - a_n^2}}$$ and $$b_{n+1} = 2b_n / (2 + \sqrt{4 + b_n^2})$$ for all $$n \geqslant 0$$. Show that both $$a_n$$ and $$b_n$$ are decreasing and converge to zero. Further show that the sequence $$2^n a_n$$ is increasing and that $$2^n b_n$$ is decreasing, but that they converge to the same limit. Finally, show that for some $$C > 0$$, it holds that $$0 < b_n - a_n < C/8^n$$ for all $$n \in \mathbb{N}$$.

**Problem 1.54.** (2004) Let $$S \subset \mathbb{R}$$ be such that $$\lvert s_1 + s_2 + \ldots + s_k \rvert < 1$$ for any finite subset $$\{s_1, \ldots, s_k\} \subset S$$. Show that $$S$$ is finite or countable.

**Problem 1.55.** (2004) For each $$n \geqslant 2$$, let $$S_n$$ be the set of all sums $$\sum_{k=1}^n x_k$$ where we require $$0 \leqslant x_1, \ldots, x_n \leqslant \pi/2$$ and

$$\sum_{k=1}^n \sin(x_k) = 1.$$

Show that $$S_n$$ is an interval. Let $$l_n$$ be its length. Find $$\lim_{n \to \infty} l_n$$.

**Problem 1.56.** (2010) Let $$a_1 = \sqrt{5}$$ and let $$a_{n+1} = a_n^2 - 2$$. Determine

$$\lim_{n \to \infty} \frac{\prod_{k=1}^n a_k}{a_{n+1}}.$$

**Problem 1.57.** (2010) ($$\ast$$) Let $$-1 \leqslant a, b, c \leqslant 1$$ be real such that $$1 + 2abc \geqslant a^2 + b^2 + c^2$$. Show that for every positive integer $$n$$, it holds that $$1 + 2(abc)^n \geqslant a^{2n} + b^{2n} + c^{2n}$$.

**Problem 1.58.** (2010) A sequence $$(x_n)$$ of real numbers satisfies $$x_{n+1} = x_n \cos(x_n)$$ for all $$n \geqslant 1$$. Does this sequence converge for all choices of $$x_1$$? What about $$x_{n+1} = x_n \sin(x_n)$$?

**Problem 1.59.** (2010) Let $$a_0, \ldots, a_n > 0$$ be real numbers such that $$a_{k+1} - a_k \geqslant 1$$ for all $$0 \leqslant k < n$$. Show that

$$1 + \frac{1}{a_0}\left(1 + \frac{1}{a_1 - a_0}\right) \cdots \left(1 + \frac{1}{a_n - a_0}\right) \leqslant \left(1 + \frac{1}{a_0}\right)\left(1 + \frac{1}{a_1}\right) \cdots \left(1 + \frac{1}{a_n}\right).$$

**Problem 1.60.** (2011) Let $$(a_n)$$ be a sequence of real numbers with $$1/2 < a_n < 1$$ for all $$n \geqslant 0$$. Define another sequence $$x_n$$ by $$x_0 = a_0$$ and further

$$x_{n+1} = \frac{a_{n+1} + x_n}{1 + a_{n+1} x_n}.$$

Does this sequence always converge? What are its possible limits?

</article>

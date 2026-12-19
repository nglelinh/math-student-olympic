---
layout: page
title: "IMC 1998, Day 2 (Blagoevgrad, July 29–August 3, 1998)"
lang: en
permalink: /en/de-thi/imc/imc-1998-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1998, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, Blagoevgrad, July 29–August 3, 1998 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 6 problems, numbered from 1 to 6. The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** *(20 points)* Let $$V$$ be a real vector space, and let $$f, f_1, f_2, \ldots, f_k$$ be linear maps from $$V$$ to $$\mathbb{R}$$. Suppose that $$f(x) = 0$$ whenever $$f_1(x) = f_2(x) = \cdots = f_k(x) = 0$$. Prove that $$f$$ is a linear combination of $$f_1, f_2, \ldots, f_k$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** *(20 points)* Let

$$
\mathcal{P} = \left\{f : f(x) = \sum_{k=0}^{3} a_k x^k,\; a_k \in \mathbb{R},\; \vert f(\pm 1)\vert \le 1,\; \left\vert f\left(\pm\frac{1}{2}\right)\right\vert \le 1\right\}.
$$

Evaluate

$$
\sup_{f \in \mathcal{P}} \max_{-1 \le x \le 1} \vert f''(x)\vert
$$

and find all polynomials $$f \in \mathcal{P}$$ for which the above supremum is attained.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** *(20 points)* Let $$0 < c < 1$$ and

$$
f(x) = \begin{cases} \dfrac{x}{c} & \text{for } x \in [0, c], \\[6pt] \dfrac{1 - x}{1 - c} & \text{for } x \in [c, 1]. \end{cases}
$$

We say that $$p$$ is an $$n$$-periodic point if

$$
\underbrace{f(f(\ldots f}_{n}(p))) = p
$$

and $$n$$ is the smallest positive integer with this property. Prove that for every $$n \ge 1$$ the set of $$n$$-periodic points is non-empty and finite.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** *(20 points)* Let $$A_n = \{1, 2, \ldots, n\}$$, where $$n \ge 3$$. Let $$\mathcal{F}$$ be the family of all non-constant functions $$f : A_n \to A_n$$ satisfying the following conditions:

(1) $$f(k) \le f(k + 1)$$ for $$k = 1, 2, \ldots, n - 1$$;

(2) $$f(k) = f(f(k + 1))$$ for $$k = 1, 2, \ldots, n - 1$$.

Find the number of functions in $$\mathcal{F}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** *(20 points)* Suppose that $$\mathcal{S}$$ is a family of spheres (i.e., surfaces of balls of positive radius) in $$\mathbb{R}^n$$, $$n \ge 2$$, such that the intersection of any two contains at most one point. Prove that the set $$M$$ of those points that belong to at least two different spheres from $$\mathcal{S}$$ is countable.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** *(20 points)* Let $$f : (0, 1) \to [0, \infty)$$ be a function that is zero except at the distinct points $$a_1, a_2, \ldots$$. Let $$b_n = f(a_n)$$.

(a) Prove that if $$\sum_{n=1}^{\infty} b_n < \infty$$, then $$f$$ is differentiable at at least one point $$x \in (0, 1)$$.

(b) Prove that for any sequence of non-negative real numbers $$(b_n)_{n=1}^{\infty}$$ with $$\sum_{n=1}^{\infty} b_n = \infty$$, there exists a sequence $$(a_n)_{n=1}^{\infty}$$ such that the function $$f$$ defined as above is nowhere differentiable.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** We use induction on $$k$$. Passing to a subset, we may assume $$f_1, \ldots, f_k$$ are linearly independent.

Since $$f_k$$ is independent of $$f_1, \ldots, f_{k-1}$$, by the inductive hypothesis there exists $$a_k \in V$$ such that $$f_1(a_k) = \cdots = f_{k-1}(a_k) = 0$$ and $$f_k(a_k) \ne 0$$. Normalizing, we may assume $$f_k(a_k) = 1$$. Defining $$a_1, \ldots, a_{k-1}$$ similarly gives

$$
f_i(a_j) = \begin{cases} 1 & \text{if } i = j, \\ 0 & \text{if } i \ne j. \end{cases}
$$

For any $$x \in V$$ and $$1 \le i \le k$$,

$$
f_i\bigl(x - f_1(x)a_1 - f_2(x)a_2 - \cdots - f_k(x)a_k\bigr) = f_i(x) - \sum_{j=1}^{k} f_j(x) f_i(a_j) = f_i(x) - f_i(x) f_i(a_i) = 0,
$$

so $$f\bigl(x - f_1(x)a_1 - \cdots - f_k(x)a_k\bigr) = 0$$. By linearity of $$f$$,

$$
f(x) = f_1(x) f(a_1) + \cdots + f_k(x) f(a_k),
$$

expressing $$f$$ as a linear combination of $$f_1, \ldots, f_k$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** Denote $$x_0 = -1$$, $$x_1 = -\frac{1}{2}$$, $$x_2 = \frac{1}{2}$$, $$x_3 = 1$$, and set

$$
w(x) = \prod_{i=0}^{3} (x - x_i), \qquad w_k(x) = \frac{w(x)}{x - x_k}\;(k = 0, \ldots, 3), \qquad l_k(x) = \frac{w_k(x)}{w_k(x_k)}.
$$

Then for every $$f \in \mathcal{P}$$,

$$
f''(x) = \sum_{k=0}^{3} l_k''(x) f(x_k), \qquad \vert f''(x)\vert \le \sum_{k=0}^{3} \vert l_k''(x)\vert.
$$

Since $$f''$$ is linear, $$\max_{-1 \le x \le 1} \vert f''(x)\vert$$ is attained at either $$x = -1$$ or $$x = 1$$. Without loss of generality assume it is attained at $$x = 1$$. Then

$$
\sup_{f \in \mathcal{P}} \max_{-1 \le x \le 1} \vert f''(x)\vert = \sum_{k=0}^{3} \vert l_k''(1)\vert.
$$

For equality at an extremal polynomial $$f_*$$ we must have $$f_*(x_k) = \operatorname{sign} l_k''(1)$$, $$k = 0, 1, 2, 3$$. One easily checks that $$\{l_k''(1)\}_{k=0}^{3}$$ alternate in sign, so $$f_*(x_k) = (-1)^{k-1}$$ ($$k = 0, \ldots, 3$$). Hence $$f_*(x) = T_3(x) = 4x^3 - 3x$$, the Chebyshev polynomial of the first kind, and $$f_*''(1) = 24$$. The other extremal polynomial (corresponding to $$x = -1$$) is $$-T_3$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** Let $$f_n(x) = \underbrace{f(f(\ldots f}_{n}(x)))$$. Clearly $$f_n$$ is piecewise linear with $$2^n$$ segments; each segment has one endpoint on $$\{(x, y) : 0 \le x \le 1,\, y = 0\}$$ and the other on $$\{(x, y) : 0 \le x \le 1,\, y = 1\}$$. Thus the line $$y = x$$ intersects each segment exactly once, so $$f_n(x) = x$$ has exactly $$2^n$$ solutions.

Since every $$n$$-periodic point satisfies $$f_n(x) = x$$, there are finitely many $$n$$-periodic points.

A point $$x$$ is $$n$$-periodic iff $$f_n(x) = x$$ and $$f_k(x) \ne x$$ for $$k = 1, \ldots, n - 1$$. As above, $$f_k(x) = x$$ has exactly $$2^k$$ solutions, so at most $$2^1 + 2^2 + \cdots + 2^{n-1} = 2^n - 2$$ points satisfy $$f_k(x) = x$$ for some $$k \in \{1, \ldots, n - 1\}$$. Hence at least two of the $$2^n$$ solutions to $$f_n(x) = x$$ are $$n$$-periodic.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Clearly $$\mathrm{id} : A_n \to A_n$$ does not satisfy (2). Since $$\mathrm{id}$$ is the only increasing injection on $$A_n$$, $$\mathcal{F}$$ contains no injections.

Take any $$f \in \mathcal{F}$$ and suppose $$\#(f^{-1}(\{k\})) \ge 2$$. Since $$f$$ is non-decreasing, there exists $$i \in A_n$$ with $$f(i) = f(i + 1) = k$$. By (2), $$f(k) = f(f(i + 1)) = f(i) = k$$. If $$\{i < k : f(i) < k\} \ne \varnothing$$, taking $$j = \max\{i < k : f(i) < k\}$$ yields $$f(j) < f(j + 1) = k = f(f(j + 1))$$, a contradiction. Hence $$f(i) = k$$ for all $$i \le k$$.

If $$\#(f^{-1}(\{l\})) \ge 2$$ for some $$l \ge k$$, the same argument shows $$f(i) = l = k$$ for $$i \le k$$. Thus $$\#(f^{-1}(\{i\})) \in \{0, 1\}$$ for every $$i > k$$, which implies $$f(i) \le i$$ for $$i > k$$. If $$f(l) = l$$, then $$j = \max\{i < l : f(i) < l\}$$ gives $$f(j) < f(j + 1) = l = f(f(j + 1))$$, a contradiction. Therefore $$f(i) \le i - 1$$ for all $$i > k$$.

Let $$m = \max\{i : f(i) = k\}$$. Since $$f$$ is non-constant, $$m \le n - 1$$. Since $$k = f(m) = f(f(m + 1))$$, we have $$f(m + 1) \in [k + 1, m]$$. If $$f(l) > l - 1$$ for some $$l > m + 1$$, then $$l - 1$$ and $$l$$ both lie in $$f^{-1}(\{f(l)\})$$, contradicting the above. Thus $$f(i) = i - 1$$ for all $$i > m + 1$$.

Therefore every $$f \in \mathcal{F}$$ is uniquely determined by integers $$k, l, m$$ with $$1 \le k < l = f(m + 1) \le m \le n - 1$$:

$$
f(i) = \begin{cases} k & \text{if } i \le m, \\ l & \text{if } i = m + 1, \\ i - 1 & \text{if } i > m + 1. \end{cases}
$$

Hence

$$
\#(\mathcal{F}) = \binom{n}{3}.
$$
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** For every $$x \in M$$, pick distinct spheres $$S, T \in \mathcal{S}$$ with $$x \in S \cap T$$. Let $$U, V, W$$ be the three connected components of $$\mathbb{R}^n \setminus (S \cup T)$$ with $$\partial U = S$$, $$\partial V = T$$, and $$\overline{U} \cap \overline{V} = \{x\}$$. Choose rational points $$u \in U$$, $$v \in V$$, and $$w \in W$$. We claim $$x$$ is uniquely determined by the triple $$\langle u, v, w \rangle$$; since there are countably many such triples, $$M$$ is countable.

Suppose some $$x' \in M$$ yields the same triple $$\langle u, v, w \rangle$$ via spheres $$S', T' \in \mathcal{S}$$ and components $$U', V', W'$$ of $$\mathbb{R}^n \setminus (S' \cup T')$$. Since $$S \cap S'$$ contains at most one point and $$U \cap U' \ne \varnothing$$, we have $$U \subset U'$$ or $$U' \subset U$$; similarly for $$V, V'$$ and $$W, W'$$. Swapping $$x, x'$$ and/or $$U, V$$ if needed, there are only two cases:

- (a) $$U \supset U'$$ and $$V \supset V'$$: since $$\overline{U} \cap \overline{V} = \{x\}$$ and $$x' \in \overline{U'} \cap \overline{V'}$$, we get $$x = x'$$.
- (b) $$U \subset U'$$, $$V \supset V'$$, and $$W \subset W'$$: from $$W \subset W'$$ we get $$U' \subset \overline{U \cup V}$$; as $$U'$$ is open and connected and $$\overline{U} \cap \overline{V}$$ is a single point, $$U' = U$$, reducing to case (a).
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** (a) First construct a sequence of positive numbers $$(c_n)$$ with $$c_n \to \infty$$ and $$\sum_{n=1}^{\infty} c_n b_n < \frac{1}{2}$$. Let $$B = \sum_{n=1}^{\infty} b_n$$ (if $$B = 0$$, $$f \equiv 0$$ is trivially differentiable). For each $$k = 0, 1, \ldots$$, let $$N_k$$ be the first positive integer such that

$$
\sum_{n=N_k}^{\infty} b_n \le \frac{B}{4^k}.
$$

Set $$c_n = \frac{2^k}{5B}$$ for $$N_k \le n < N_{k+1}$$. Then $$c_n \to \infty$$ and

$$
\sum_{n=1}^{\infty} c_n b_n = \sum_{k=0}^{\infty} \sum_{N_k \le n < N_{k+1}} c_n b_n \le \sum_{k=0}^{\infty} \frac{2^k}{5B} \sum_{n=N_k}^{\infty} b_n \le \sum_{k=0}^{\infty} \frac{2^k}{5B} \cdot \frac{B}{4^k} = \frac{2}{5}.
$$

Consider the intervals $$I_n = (a_n - c_n b_n,\, a_n + c_n b_n)$$. Their total length is $$2\sum_{n=1}^{\infty} c_n b_n \le \frac{4}{5} < 1$$, so some point $$x_0 \in (0, 1)$$ lies outside every $$I_n$$. We show $$f'(x_0) = 0$$.

Since $$x_0 \notin I_n$$, $$x_0 \ne a_n$$ for all $$n$$, so $$f(x_0) = 0$$. For any $$x \in (0, 1) \setminus \{x_0\}$$, if $$x = a_n$$ for some $$n$$ then

$$
\left\vert\frac{f(x) - f(x_0)}{x - x_0}\right\vert = \frac{f(a_n) - 0}{\vert a_n - x_0\vert} \le \frac{b_n}{c_n b_n} = \frac{1}{c_n},
$$

and otherwise the difference quotient is $$0$$. Since $$c_n \to \infty$$, for every $$\varepsilon > 0$$ only finitely many $$x \in (0, 1) \setminus \{x_0\}$$ violate $$\left\vert\frac{f(x) - f(x_0)}{x - x_0}\right\vert < \varepsilon$$. Thus $$f'(x_0) = 0$$.

*Remark.* The function $$f$$ has finite total variation, so it is in fact differentiable almost everywhere.

(b) Remove all zero terms from $$(b_n)$$. Because $$f = 0$$ outside a countable set, if $$f$$ is differentiable at $$x_0$$ then necessarily $$f(x_0) = 0$$ and $$f'(x_0) = 0$$.

Construct a sequence $$(\beta_n)$$ with $$0 < \beta_n \le b_n$$, $$\beta_n \to 0$$, and $$\sum_{n=1}^{\infty} \beta_n = \infty$$. Choose distinct points $$a_1, a_2, \ldots \in (0, 1)$$ so that the intervals $$I_n = (a_n - \beta_n,\, a_n + \beta_n)$$ cover every point of $$(0, 1)$$ infinitely many times (possible since $$2\sum \beta_n = \infty$$). Then for any $$x_0 \in (0, 1)$$ with $$f(x_0) = 0$$ and any $$\varepsilon > 0$$, there exists $$n$$ with $$\beta_n < \varepsilon$$ and $$x_0 \in I_n$$, giving

$$
\frac{\vert f(a_n) - f(x_0)\vert}{\vert a_n - x_0\vert} > \frac{b_n}{\beta_n} \ge 1.
$$

Thus $$f$$ is not differentiable at $$x_0$$.
</details>

<p class="mp-credit">Source: IMC 1998 (5th IMC), Blagoevgrad, Bulgaria, Day 2, July 29–August 3, 1998, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

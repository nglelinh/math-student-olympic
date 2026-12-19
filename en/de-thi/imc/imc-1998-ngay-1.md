---
layout: page
title: "IMC 1998, Day 1 (Blagoevgrad, July 29–August 3, 1998)"
lang: en
permalink: /en/de-thi/imc/imc-1998-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1998, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 1, Blagoevgrad, July 29–August 3, 1998 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper consists of 6 problems, numbered from 1 to 6. The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** *(20 points)* Let $$V$$ be a $$10$$-dimensional real vector space and $$U_1, U_2$$ two linear subspaces such that $$U_1 \subseteq U_2$$, $$\dim_{\mathbb{R}} U_1 = 3$$, and $$\dim_{\mathbb{R}} U_2 = 6$$. Let $$\mathcal{E}$$ be the set of all linear maps $$T : V \to V$$ which have $$U_1$$ and $$U_2$$ as invariant subspaces (i.e. $$T(U_1) \subseteq U_1$$ and $$T(U_2) \subseteq U_2$$). Calculate the dimension of $$\mathcal{E}$$ as a real vector space.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Prove that the following proposition holds for $$n = 3$$ *(5 points)* and $$n = 5$$ *(7 points)*, and does not hold for $$n = 4$$ *(8 points)*:

"For any permutation $$\pi_1$$ of $$\{1, 2, \ldots, n\}$$ different from the identity there is a permutation $$\pi_2$$ such that any permutation $$\pi$$ can be obtained from $$\pi_1$$ and $$\pi_2$$ using only compositions (for example, $$\pi = \pi_1 \circ \pi_1 \circ \pi_2 \circ \pi_1$$)."
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$f(x) = 2x(1 - x)$$, $$x \in \mathbb{R}$$. Define

$$
f_n = \underbrace{f \circ \cdots \circ f}_{n}.
$$

a) *(10 points)* Find $$\lim_{n \to \infty} \int_0^1 f_n(x)\,dx$$.

b) *(10 points)* Compute $$\int_0^1 f_n(x)\,dx$$ for $$n = 1, 2, \ldots$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** *(20 points)* The function $$f : \mathbb{R} \to \mathbb{R}$$ is twice differentiable and satisfies $$f(0) = 2$$, $$f'(0) = -2$$, and $$f(1) = 1$$. Prove that there exists a real number $$\xi \in (0, 1)$$ for which

$$
f(\xi) \cdot f'(\xi) + f''(\xi) = 0.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$P$$ be an algebraic polynomial of degree $$n$$ having only real zeros and real coefficients.

a) *(15 points)* Prove that for every real $$x$$ the following inequality holds:

$$
(n - 1)(P'(x))^2 \ge n P(x) P''(x). \tag{2}
$$

b) *(5 points)* Examine the cases of equality.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$f : [0, 1] \to \mathbb{R}$$ be a continuous function with the property that for any $$x, y \in [0, 1]$$,

$$
xf(y) + yf(x) \le 1.
$$

a) *(15 points)* Show that

$$
\int_0^1 f(x)\,dx \le \frac{\pi}{4}.
$$

b) *(5 points)* Find a function, satisfying the condition, for which there is equality.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** First choose a basis $$\{v_1, v_2, v_3\}$$ of $$U_1$$. Extend it with vectors $$v_4, v_5, v_6$$ to a basis of $$U_2$$, and then with $$v_7, \ldots, v_{10}$$ to a basis of $$V$$.

Let $$T \in \mathcal{E}$$ be an endomorphism having $$U_1$$ and $$U_2$$ as invariant subspaces. Relative to the basis $$\{v_1, \ldots, v_{10}\}$$, the matrix of $$T$$ has the form

$$
\begin{bmatrix}
* & * & * & * & * & * & * & * & * & * \\
* & * & * & * & * & * & * & * & * & * \\
* & * & * & * & * & * & * & * & * & * \\
0 & 0 & 0 & * & * & * & * & * & * & * \\
0 & 0 & 0 & * & * & * & * & * & * & * \\
0 & 0 & 0 & * & * & * & * & * & * & * \\
0 & 0 & 0 & 0 & 0 & 0 & * & * & * & * \\
0 & 0 & 0 & 0 & 0 & 0 & * & * & * & * \\
0 & 0 & 0 & 0 & 0 & 0 & * & * & * & * \\
0 & 0 & 0 & 0 & 0 & 0 & * & * & * & *
\end{bmatrix}.
$$

Therefore

$$
\dim_{\mathbb{R}} \mathcal{E} = 9 + 18 + 40 = 67.
$$
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** Let $$S_n$$ be the group of permutations of $$\{1, 2, \ldots, n\}$$.

1) When $$n = 3$$ the claim is clear: if $$x = (12)$$ choose $$y = (123)$$; if $$x = (123)$$ choose $$y = (12)$$. (All other permutations of the same cycle type are handled analogously.)

2) When $$n = 4$$: let $$x = (12)(34)$$. Assume there exists $$y \in S_4$$ with $$S_4 = \langle x, y \rangle$$. Consider the normal subgroup

$$
K = \{\mathrm{id}, (12)(34), (13)(24), (14)(23)\}.
$$

Since $$x \in K$$ and $$x, y$$ generate $$S_4$$, the quotient group $$S_4/K$$ consists only of powers of $$\bar{y} = yK$$, i.e. $$S_4/K$$ is cyclic. However, $$S_4/K$$ is non-commutative (in fact isomorphic to $$S_3$$), a contradiction.

3) When $$n = 5$$:

a) If $$x = (12)$$, take $$y = (12345)$$.

b) If $$x = (123)$$, set $$y = (124)(35)$$. Then $$y^3 x y^3 = (125)$$ and $$y^4 = (124)$$. Thus $$(123), (124), (125) \in \langle x, y \rangle$$. Since these three $$3$$-cycles generate $$A_5$$, we have $$A_5 \subset \langle x, y \rangle$$. Moreover $$y$$ is odd, hence $$\langle x, y \rangle = S_5$$.

c) If $$x = (123)(45)$$, as in b) we may take $$y = (124)$$.

d) If $$x = (1234)$$, set $$y = (12345)$$. Then $$(yx)^3 = (24) \in \langle x, y \rangle$$, $$x^2(24) = (13) \in \langle x, y \rangle$$, and $$y^2 = (13524) \in \langle x, y \rangle$$. Since $$(13)$$ and $$(13524)$$ generate $$S_5$$, $$\langle x, y \rangle = S_5$$.

e) If $$x = (12)(34)$$, take $$y = (1354)$$. Then $$y^2 x = (125)$$, $$y^3 x = (124)(53)$$, and by c) $$S_5 = \langle x, y \rangle$$.

f) If $$x = (12345)$$, clearly we can take $$y = (12)$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** a) Fix $$x = x_0 \in (0, 1)$$. Put $$x_n = f_n(x_0)$$ for $$n = 1, 2, \ldots$$. One easily checks $$x_1 \in (0, 1/2]$$, $$x_1 \le f(x_1) \le 1/2$$, and by induction $$x_n \le f(x_n) \le 1/2$$. Thus $$(x_n)$$ is bounded and non-decreasing; its limit $$l = \lim_{n \to \infty} x_n$$ satisfies $$l = 2l(1 - l)$$, hence $$l = 1/2$$. By the monotone convergence theorem,

$$
\lim_{n \to \infty} \int_0^1 f_n(x)\,dx = \frac{1}{2}.
$$

b) We prove by induction that

$$
f_n(x) = \frac{1}{2} - 2^{2^n - 1} \left(x - \frac{1}{2}\right)^{2^n} \tag{1}
$$

holds for $$n = 1, 2, \ldots$$. For $$n = 1$$ this holds since $$f(x) = 2x(1 - x) = \frac{1}{2} - 2\left(x - \frac{1}{2}\right)^2$$. If (1) holds for $$n = k$$, then

$$
\begin{aligned}
f_{k+1}(x) = f_k(f(x)) &= \frac{1}{2} - 2^{2^k - 1}\left(\left(\frac{1}{2} - 2\left(x - \frac{1}{2}\right)^2\right) - \frac{1}{2}\right)^{2^k} \\
&= \frac{1}{2} - 2^{2^k - 1}\left(-2\left(x - \frac{1}{2}\right)^2\right)^{2^k} \\
&= \frac{1}{2} - 2^{2^{k+1} - 1}\left(x - \frac{1}{2}\right)^{2^{k+1}},
\end{aligned}
$$

which is (1) for $$n = k + 1$$.

Integrating (1) gives

$$
\int_0^1 f_n(x)\,dx = \left[\frac{1}{2}x - \frac{2^{2^n - 1}}{2^n + 1}\left(x - \frac{1}{2}\right)^{2^n + 1}\right]_{x=0}^{1} = \frac{1}{2} - \frac{1}{2(2^n + 1)}.
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Define

$$
g(x) = \frac{1}{2} f^2(x) + f'(x).
$$

Because $$g(0) = 0$$ and $$g'(x) = f(x) f'(x) + f''(x)$$, it suffices to find $$0 < \eta \le 1$$ with $$g(\eta) = 0$$.

a) If $$f$$ is never zero on $$[0, 1]$$, let

$$
h(x) = \frac{x}{2} - \frac{1}{f(x)}.
$$

Since $$h(0) = h(1) = -\frac{1}{2}$$, Rolle's theorem yields $$\eta \in (0, 1)$$ with $$h'(\eta) = 0$$. Since $$g = f^2 \cdot h'$$, we are done.

b) If $$f$$ has at least one zero in $$[0, 1]$$, let $$z_1$$ be the smallest and $$z_2$$ the largest zero (the zero set is closed). By hypothesis, $$0 < z_1 \le z_2 < 1$$.

Since $$f > 0$$ on $$[0, z_1)$$ and $$(z_2, 1]$$, we have $$f'(z_1) \le 0$$ and $$f'(z_2) \ge 0$$. Hence $$g(z_1) = f'(z_1) \le 0$$ and $$g(z_2) = f'(z_2) \ge 0$$, so there exists $$\eta \in [z_1, z_2]$$ with $$g(\eta) = 0$$.

*Remark.* For $$f(x) = \frac{2}{x + 1}$$ all conditions hold and $$f \cdot f' + f''$$ is identically $$0$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** Both sides of (2) vanish identically when $$n = 1$$. Suppose $$n > 1$$ and let $$x_1, \ldots, x_n$$ be the real zeros of $$P$$. Clearly (2) holds at $$x = x_i$$ ($$i = 1, \ldots, n$$), with equality iff $$P'(x_i) = 0$$, i.e. $$x_i$$ is a multiple zero of $$P$$.

Now suppose $$x$$ is not a zero of $$P$$. From the identities

$$
\frac{P'(x)}{P(x)} = \sum_{i=1}^{n} \frac{1}{x - x_i}, \qquad \frac{P''(x)}{P(x)} = \sum_{1 \le i < j \le n} \frac{2}{(x - x_i)(x - x_j)},
$$

we obtain

$$
(n - 1)\left(\frac{P'(x)}{P(x)}\right)^2 - n\frac{P''(x)}{P(x)} = \sum_{i=1}^{n} \frac{n - 1}{(x - x_i)^2} - \sum_{1 \le i < j \le n} \frac{2}{(x - x_i)(x - x_j)} = \sum_{1 \le i < j \le n} \left(\frac{1}{x - x_i} - \frac{1}{x - x_j}\right)^2 \ge 0.
$$

This proves (2). For equality to hold for all real $$x$$, we must have $$x_1 = x_2 = \cdots = x_n$$. Conversely, if $$P(x) = c(x - x_1)^n$$, then (2) is an identity.
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** a) By substitution, the integral equals both

$$
\int_0^{\pi/2} f(\sin\theta)\cos\theta\,d\theta \qquad \text{and} \qquad \int_0^{\pi/2} f(\cos\theta)\sin\theta\,d\theta.
$$

Adding these and applying the hypothesis to $$x = \sin\theta$$, $$y = \cos\theta$$ gives

$$
2\int_0^1 f(x)\,dx = \int_0^{\pi/2} \bigl(\sin\theta\, f(\cos\theta) + \cos\theta\, f(\sin\theta)\bigr)\,d\theta \le \int_0^{\pi/2} 1\,d\theta = \frac{\pi}{2},
$$

so $$\int_0^1 f(x)\,dx \le \frac{\pi}{4}$$.

b) Take $$f(x) = \sqrt{1 - x^2}$$. If $$x = \sin\theta$$ and $$y = \sin\phi$$ ($$\theta, \phi \in [0, \pi/2]$$), then

$$
xf(y) + yf(x) = \sin\theta\cos\phi + \sin\phi\cos\theta = \sin(\theta + \phi) \le 1,
$$

and $$\int_0^1 \sqrt{1 - x^2}\,dx = \frac{\pi}{4}$$.
</details>

<p class="mp-credit">Source: IMC 1998 (5th IMC), Blagoevgrad, Bulgaria, Day 1, July 29–August 3, 1998, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

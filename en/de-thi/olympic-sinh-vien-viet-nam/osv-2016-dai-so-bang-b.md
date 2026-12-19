---
layout: page
title: "Vietnam Student Mathematics Olympiad 2016, Algebra Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2016-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2016, Algebra Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 24th Mathematics Olympiad for University and High School Students, Quy Nhon University, Quy Nhơn, 11–17 April 2016 &middot; Official exam &middot; Algebra, Division B &middot; 2 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
In the OSV 2016 proceedings, the official Algebra Division B paper consists of 2 problems (Problems 2.5–2.6). The problems and their solutions, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$D$$ denote differentiation on the ring of real polynomials $$\mathbb{R}[x]$$, and let $$T$$ be the map from $$\mathbb{R}[x]$$ to itself given by $$T\bigl(p(x)\bigr) = xp(x)$$.

(i) Prove that $$D$$ is not injective and $$T$$ is not surjective.

(ii) Prove that the map $$D \circ T - T \circ D : \mathbb{R}[x] \to \mathbb{R}[x]$$ is bijective.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$V$$ denote the vector space of polynomials of degree at most $$n$$ with real coefficients. Consider the linear map

$$
\Phi : V \to V, \qquad \text{given by} \qquad \Phi\bigl(p(x)\bigr) = p(x + 1) - p(x).
$$

(i) Find the matrix representing $$\Phi$$ with respect to the basis $$\{1, x, x^2, \ldots, x^n\}$$ of $$V$$.

(ii) Prove that $$\Phi^{n+1} = 0$$.

(iii) Find a basis of $$V$$ with respect to which the matrix of $$\Phi$$ has the following form:

$$
\begin{pmatrix}
0 & 1 & 0 & \cdots & 0 \\
0 & 0 & 1 & \cdots & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \cdots & 1 \\
0 & 0 & 0 & \cdots & 0
\end{pmatrix}.
$$

(iv) Determine all polynomials $$p$$ satisfying $$p(a + 1) + p(a - 1) = 2p(a)$$ for every integer $$a$$.
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1</summary>

**(i)** The map $$D$$ sends every constant polynomial to $$0$$ (for example, $$D(1) = D(2) = 0$$), so $$D$$ is not injective.

The map $$T$$ sends every polynomial to a polynomial having a root at $$x = 0$$ (since $$T(p)(0) = 0$$), so there is no $$p \in \mathbb{R}[x]$$ with $$T(p) = 1$$. Hence $$T$$ is not surjective.

**(ii)** For every polynomial $$p(x) \in \mathbb{R}[x]$$,

$$
(D \circ T - T \circ D)\bigl(p(x)\bigr) = D\bigl(xp(x)\bigr) - xD\bigl(p(x)\bigr) = p(x) + xp'(x) - xp'(x) = p(x).
$$

Thus $$D \circ T - T \circ D = \operatorname{Id}_{\mathbb{R}[x]}$$ is the identity map, and is therefore bijective.

</details>

<details markdown="1">
<summary>Solution to Problem 2</summary>

**(i)** For each $$k \in \{0, 1, \ldots, n\}$$,

$$
\Phi(x^k) = (x + 1)^k - x^k = \sum_{j=0}^{k-1} C_k^j x^j.
$$

Hence the matrix representing $$\Phi$$ with respect to the basis $$\{1, x, x^2, \ldots, x^n\}$$ is

$$
\begin{bmatrix}
0 & 1 & 1 & \cdots & C_n^0 \\
0 & 0 & 2 & \cdots & C_n^1 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \cdots & C_n^{n-1} \\
0 & 0 & 0 & \cdots & 0
\end{bmatrix}.
$$

**(ii)** This follows directly from part (i) (the matrix is strictly upper triangular of order $$n + 1$$, so its $$(n + 1)$$-th power is $$0$$). One can also observe that $$\Phi$$ lowers the degree of every non-constant polynomial by 1 and maps constants to $$0$$, so $$\Phi^{n+1} = 0$$.

**(iii)** Since $$\Phi$$ lowers the degree of every non-constant polynomial by 1, choose any polynomial $$p(x)$$ of degree $$n$$ (for instance $$p(x) = x^n$$) and set

$$
e_{n+1} = p(x), \quad e_n = \Phi(p), \quad e_{n-1} = \Phi^2(p), \quad \ldots, \quad e_1 = \Phi^n(p).
$$

Because $$\deg e_k = k - 1$$ for all $$k = 1, 2, \ldots, n + 1$$, the set $$\{e_1, e_2, \ldots, e_{n+1}\}$$ is a basis of $$V$$. Moreover,

$$
\Phi(e_1) = \Phi^{n+1}(p) = 0, \qquad \Phi(e_k) = e_{k-1} \quad (\forall k = 2, \ldots, n + 1).
$$

Thus the matrix of $$\Phi$$ in the basis $$\{e_1, e_2, \ldots, e_{n+1}\}$$ has the exact required form.

**(iv)** Since $$p$$ is a polynomial, the condition $$p(a + 1) + p(a - 1) = 2p(a)$$ for all integers $$a$$ is equivalent to the polynomial identity $$p(x + 1) + p(x - 1) = 2p(x)$$, or

$$
\bigl(p(x + 1) - p(x)\bigr) - \bigl(p(x) - p(x - 1)\bigr) = 0 \iff \Phi^2\bigl(p(x - 1)\bigr) = 0.
$$

Replacing $$x$$ by $$x + 1$$, this is equivalent to $$p(x) \in \ker \Phi^2$$. Using the basis from part (iii), the matrix of $$\Phi^2$$ has rank $$n - 1$$, so $$\dim \ker \Phi^2 = (n + 1) - (n - 1) = 2$$, and $$\ker \Phi^2$$ is spanned by the first two basis vectors $$\{e_1, e_2\}$$—that is, the polynomials of degree $$\leqslant 1$$ (of the form $$p(x) = \alpha x + \beta$$ with $$\alpha, \beta \in \mathbb{R}$$).

*Alternative (analytic) argument:* Because $$p$$ is a polynomial, $$p(a) = \dfrac{1}{2}\bigl(p(a + 1) + p(a - 1)\bigr)$$ for all $$a \in \mathbb{Z}$$ is equivalent to $$p(\alpha) = \dfrac{1}{2}\bigl(p(\alpha + \beta) + p(\alpha - \beta)\bigr)$$ for all $$\alpha, \beta \in \mathbb{R}$$. Thus $$p$$ is both convex and concave on $$\mathbb{R}$$, so its graph is a straight line, i.e., $$p$$ is a polynomial of degree $$\leqslant 1$$.

</details>

<p class="mp-credit">Source: Proceedings of the 24th Mathematics Olympiad for University and High School Students, Quy Nhon University, Quy Nhơn, 11–17 April 2016, official exam and solutions, Algebra Division B (Problems 2.5–2.6). English translation. A few misprints in the solutions in the proceedings have been corrected (the basis ordering in Problem 2(iii) and the rank of $$\Phi^2$$ in Problem 2(iv)).</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

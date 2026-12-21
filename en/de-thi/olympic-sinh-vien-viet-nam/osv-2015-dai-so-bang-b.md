---
layout: page
title: "Vietnam Student Mathematics Olympiad 2015, Algebra Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2015-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2015, Algebra Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 23rd Vietnam National Student Mathematics Olympiad, University of Economics – Hue University, 13–19 April 2015 &middot; Official exam &middot; Algebra, Division B &middot; 5 problems (Problems 1–5 of the unified 7-problem sheet)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

In the 2015 Algebra exam (180 minutes), a unified 7-problem sheet was issued: **Division B** students solved Problems **1, 2, 3, 4, 5**. Source: [2015 Official Proceedings (Vietnam Mathematical Society)](https://www.vms.org.vn/storage/attachments/OTSV2015_Ky_yeu.pdf).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$\alpha, \beta, \gamma$$ be the roots of $$x^3 - 2015x + 4 = 0$$. Find the rank of the matrix
$$A = \begin{pmatrix} \alpha & \beta & \gamma \\ \gamma & \alpha & \beta \\ \beta & \gamma & \alpha \end{pmatrix}.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$V$$ be a real vector space of dimension $$2015$$ and $$W \subset V$$ a subspace of dimension $$2014$$. Prove that there exists a basis of $$V$$ containing no vector in $$W$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$D : \mathbb{R}[X] \to \mathbb{R}[X]$$ be the differentiation operator $$D(f) = f'$$. Prove that there is no $$\mathbb{R}$$-linear map $$d : \mathbb{R}[X] \to \mathbb{R}[X]$$ with $$d^2 = D$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Every point of the plane is colored blue or red. Prove that there exists a rectangle whose four vertices share the same color.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** For each natural number $$n$$, define $$\binom{x}{n} = \frac{x(x - 1)\cdots(x - n + 1)}{n!}$$ and $$\binom{x}{0} = 1$$.
1. Prove that every degree-$$n$$ polynomial $$P(x)$$ can be written as $$P(x) = c_0 \binom{x}{n} + c_1 \binom{x}{n - 1} + \cdots + c_{n - 1} \binom{x}{1} + c_n$$.
2. Let $$(a_n)_{n \geq 0}$$ be a real sequence satisfying $$\sum_{i=0}^{2015} (-1)^i \binom{2015}{i} a_{n + i} = 0$$ for all $$n \geq 0$$. Prove that there exists a polynomial $$P(x)$$ such that $$P(n) = a_n$$ for all $$n \geq 0$$.
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1</summary>

By Vieta's formulas, $$\alpha + \beta + \gamma = 0$$ and $$\alpha\beta\gamma = -4 \neq 0$$. Each row sum of $$A$$ is $$0$$, so $$\det A = 0$$ and $$\operatorname{rank}(A) \leq 2$$. The top-left $$2 \times 2$$ minor is $$M = \alpha^2 - \beta\gamma$$; multiplying by $$\alpha \neq 0$$ gives $$\alpha M = \alpha^3 - \alpha\beta\gamma = \alpha^3 + 4 = 2015\alpha \implies M = 2015 \neq 0$$. Thus **$$\operatorname{rank}(A) = 2$$**.

</details>

<details markdown="1">
<summary>Solution to Problem 2</summary>

Extend a basis $$\{e_1, \dots, e_{2014}\}$$ of $$W$$ by a vector $$e_{2015} \in V \setminus W$$ to a basis of $$V$$. Then $$\{e_1 + e_{2015}, \dots, e_{2014} + e_{2015}, e_{2015}\}$$ is a basis of $$V$$ (triangular change-of-basis matrix with determinant $$1$$) containing no element of $$W$$.

</details>

<details markdown="1">
<summary>Solution to Problem 3</summary>

If $$d^2 = D$$, then $$d$$ commutes with $$D^2$$ and preserves the $$2$$-dimensional subspace $$V = \ker(D^2)$$. Its restriction $$\delta$$ to $$V$$ satisfies $$\delta^4 = 0$$, hence $$\delta^2 = 0$$ by Cayley–Hamilton, contradicting $$D(X) = 1 \neq 0$$.

</details>

<details markdown="1">
<summary>Solution to Problem 4</summary>

In a $$3 \times 9$$ grid, there are $$2^3 = 8$$ color patterns per column, so two columns share the same pattern; two like-colored rows in those columns form a monochromatic rectangle.

</details>

<details markdown="1">
<summary>Solution to Problem 5</summary>

1. Because $$\deg \binom{x}{k} = k$$, the set $$\left\{\binom{x}{0}, \dots, \binom{x}{n}\right\}$$ forms a basis of $$\mathbb{R}_n[x]$$.
2. Induct on the difference order $$m$$: apply the inductive hypothesis to $$b_n = a_{n+1} - a_n$$, expand the resulting polynomial in the basis $$\binom{x}{k}$$, and antidifference via $$\binom{x+1}{k+1} - \binom{x}{k+1} = \binom{x}{k}$$ to obtain $$P(x)$$ of degree $$\leq 2014$$ with $$P(n) = a_n$$.

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>

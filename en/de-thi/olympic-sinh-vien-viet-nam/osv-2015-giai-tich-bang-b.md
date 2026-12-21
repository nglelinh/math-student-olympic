---
layout: page
title: "Vietnam Student Mathematics Olympiad 2015, Analysis Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2015-giai-tich-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2015, Analysis Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 23rd Vietnam National Student Mathematics Olympiad, University of Economics – Hue University, 13–19 April 2015 &middot; Official exam &middot; Analysis, Division B &middot; 5 problems (180 minutes)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The Analysis Division B paper consists of 5 problems (180 minutes). Source: [2015 Official Proceedings (Vietnam Mathematical Society)](https://www.vms.org.vn/storage/attachments/OTSV2015_Ky_yeu.pdf).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Consider the sequence $$(a_n)$$ defined by $$2 a_{n+1} - 2 a_n + a_n^2 = 0$$ for $$n = 0, 1, 2, \dots$$
1. Prove that $$(a_n)$$ is monotone.
2. Given $$a_0 = 1$$, find $$\lim_{n \to \infty} a_n$$.
3. Find the condition on $$a_0$$ for $$(a_n)$$ to have a finite limit, and evaluate $$\lim_{n \to \infty} n a_n$$ in that case.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** For each real $$\alpha \neq \pm 1$$, find all functions $$f : \mathbb{R} \to \mathbb{R}$$ continuous at $$0$$ such that $$f(\alpha x) = f(x) + x^2$$ for all $$x \in \mathbb{R}$$. Does any such function exist if $$\alpha = \pm 1$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$f : [0, 1] \to \mathbb{R}$$ be continuously differentiable. Prove that there exist $$x_1, x_2, x_3 \in (0, 1)$$ such that
$$\frac{f'(x_1)}{4 x_1} + \frac{f'(x_2)}{6 x_2^2} = f'(x_3).$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$f : [0, 1] \to (-\infty, 1]$$ be continuous with $$\int_0^1 f(x)\,dx = 0$$. Prove that $$\int_0^1 (f(x))^3\,dx \leq \frac{1}{4}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$f : [0, +\infty) \to (0, +\infty)$$ be continuous, and set $$g(x) = \sqrt[3]{f(x)} \int_0^x \frac{1}{f(t)}\,dt$$ for $$x \geq 0$$. Prove that $$g$$ is unbounded on $$[0, +\infty)$$.
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1</summary>

Identical to Problem 1 of Analysis Division A: $$(a_n)$$ is non-increasing, converges to $$0$$ iff $$0 \leq a_0 \leq 2$$, with $$\lim n a_n = 0$$ for $$a_0 \in \{0, 2\}$$ and $$\lim n a_n = 2$$ for $$0 < a_0 < 2$$.

</details>

<details markdown="1">
<summary>Solution to Problem 2</summary>

Special case $$\beta = 1$$ of Division A Problem 2: **$$f(x) = c + \frac{x^2}{\alpha^2 - 1}$$** for $$\alpha \neq \pm 1$$, and no solution for $$\alpha = \pm 1$$.

</details>

<details markdown="1">
<summary>Solution to Problem 3</summary>

Apply Lagrange's MVT to $$f$$ and Cauchy's MVT to $$(f, x^2)$$ and $$(f, x^3)$$ on $$[0, 1]$$ to obtain $$f(1) - f(0) = f'(x_3) = \frac{f'(x_1)}{2 x_1} = \frac{f'(x_2)}{3 x_2^2}$$, then average the last two.

</details>

<details markdown="1">
<summary>Solution to Problem 4</summary>

For all $$y \leq 1$$, $$y^3 - \frac{3}{4} y - \frac{1}{4} = (y - 1)\left(y + \frac{1}{2}\right)^2 \leq 0$$. Integrating $$f(x)^3 \leq \frac{3}{4} f(x) + \frac{1}{4}$$ over $$[0, 1]$$ and using $$\int_0^1 f = 0$$ gives $$\int_0^1 (f(x))^3\,dx \leq \frac{1}{4}$$.

</details>

<details markdown="1">
<summary>Solution to Problem 5</summary>

Suppose $$(g(x))^3 < M$$ for all $$x \geq 0$$. Setting $$F(x) = \int_0^x \frac{1}{f(t)}\,dt$$ gives $$\frac{F'(x)}{(F(x))^3} > \frac{1}{M}$$ for $$x > 0$$. Integrating on $$[1, t]$$ yields $$\frac{t - 1}{M} < \frac{1}{2 (F(1))^2} - \frac{1}{2 (F(t))^2} < \frac{1}{2 (F(1))^2}$$, contradicting $$t \to +\infty$$.

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>

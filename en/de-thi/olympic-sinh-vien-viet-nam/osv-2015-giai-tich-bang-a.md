---
layout: page
title: "Vietnam Student Mathematics Olympiad 2015, Analysis Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2015-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2015, Analysis Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 23rd Vietnam National Student Mathematics Olympiad, University of Economics – Hue University, 13–19 April 2015 &middot; Official exam &middot; Analysis, Division A &middot; 5 problems (180 minutes)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The Analysis Division A paper consists of 5 problems (180 minutes). Source: [2015 Official Proceedings (Vietnam Mathematical Society)](https://www.vms.org.vn/storage/attachments/OTSV2015_Ky_yeu.pdf).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Consider the sequence $$(a_n)$$ defined by $$2 a_{n+1} - 2 a_n + a_n^2 = 0$$ for $$n = 0, 1, 2, \dots$$
1. Prove that $$(a_n)$$ is monotone.
2. Given $$a_0 = 1$$, find $$\lim_{n \to \infty} a_n$$.
3. Find the condition on $$a_0$$ for $$(a_n)$$ to have a finite limit, and evaluate $$\lim_{n \to \infty} n a_n$$ in that case.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$\alpha, \beta \in \mathbb{R}$$ with $$\lvert \alpha \rvert \neq \lvert \beta \rvert$$. Find all functions $$f : \mathbb{R} \to \mathbb{R}$$ continuous at $$0$$ satisfying $$f(\alpha x) = f(\beta x) + x^2$$ for all $$x \in \mathbb{R}$$. Does any such function exist if $$\lvert \alpha \rvert = \lvert \beta \rvert$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$f : [0, 1] \to \mathbb{R}$$ be continuous. Prove that there exist $$x_1, x_2, x_3 \in (0, 1)$$ such that
$$\frac{f(x_1)}{4 x_1} + \frac{f(x_2)}{6 x_2^2} = f(x_3).$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$f : [0, \infty) \to [0, \infty)$$ be continuous such that $$\lim_{x \to \infty} f(x) \int_0^x (f(t))^2\,dt = a \in (0, \infty)$$. Find $$\lim_{x \to \infty} \sqrt[3]{x}\, f(x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$(a_n)$$ be a non-negative, non-increasing sequence such that $$\sum_{n=1}^\infty a_n$$ converges. Prove that $$\sum_{n=1}^\infty n(a_n - a_{n+1})$$ also converges.
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1</summary>

1. $$a_{n+1} - a_n = -a_n^2 / 2 \leq 0$$, so $$(a_n)$$ is non-increasing.
2. For $$a_0 = 1$$, $$0 < a_n \leq 1$$ by induction, so $$a_n \to L \geq 0$$ with $$L^2 = 0 \implies L = 0$$.
3. The sequence has a finite limit iff $$0 \leq a_0 \leq 2$$ (with limit $$0$$; for $$a_0 < 0$$ or $$a_0 > 2$$, $$a_n \to -\infty$$). When $$a_0 \in \{0, 2\}$$, $$a_n = 0$$ for $$n \geq 1$$ so $$\lim n a_n = 0$$. When $$0 < a_0 < 2$$, $$\frac{1}{a_{n+1}} - \frac{1}{a_n} = \frac{1}{2 - a_n} \to \frac{1}{2}$$, so by Stolz–Cesàro $$\lim_{n \to \infty} n a_n = 2$$.

</details>

<details markdown="1">
<summary>Solution to Problem 2</summary>

Set $$g(x) = f(x) - \frac{x^2}{\alpha^2 - \beta^2}$$; then $$g(\alpha x) = g(\beta x)$$ and $$g$$ is continuous at $$0$$. Assuming WLOG $$\lvert \alpha \rvert > \lvert \beta \rvert$$ and putting $$q = \beta / \alpha$$ ($$\lvert q \rvert < 1$$) gives $$g(x) = g(q^n x) \to g(0) = c$$. Thus **$$f(x) = c + \frac{x^2}{\alpha^2 - \beta^2}$$**. No solution exists when $$\lvert \alpha \rvert = \lvert \beta \rvert$$ (either $$x^2 = 0$$ or $$2x^2 = 0$$ after replacing $$x$$ by $$-x$$ and adding).

</details>

<details markdown="1">
<summary>Solution to Problem 3</summary>

Let $$F(x) = \int_0^x f(t)\,dt$$. Applying the Mean Value Theorem on $$[0, 1]$$ to $$F$$, and Cauchy's Mean Value Theorem to $$(F, x^2)$$ and $$(F, x^3)$$, yields $$x_3, x_1, x_2 \in (0, 1)$$ such that $$F(1) = f(x_3) = \frac{f(x_1)}{2 x_1} = \frac{f(x_2)}{3 x_2^2}$$. Averaging the last two gives $$\frac{f(x_1)}{4 x_1} + \frac{f(x_2)}{6 x_2^2} = f(x_3)$$.

</details>

<details markdown="1">
<summary>Solution to Problem 4</summary>

Let $$F(x) = \int_0^x (f(t))^2\,dt$$; then $$\frac{d}{dx}\bigl[(F(x))^3\bigr] = 3 (F(x))^2 F'(x) = 3 \bigl(f(x) F(x)\bigr)^2 \to 3 a^2 > 0$$. Hence $$(F(x))^3 \to \infty$$ and L'Hôpital's rule gives $$\lim_{x \to \infty} \frac{(F(x))^3}{x} = 3 a^2 \implies \frac{F(x)}{\sqrt[3]{x}} \to \sqrt[3]{3 a^2}$$. Dividing $$f(x) F(x) \to a$$ by this yields **$$\lim_{x \to \infty} \sqrt[3]{x}\, f(x) = \sqrt[3]{\frac{a}{3}}$$**.

</details>

<details markdown="1">
<summary>Solution to Problem 5</summary>

Each term $$n(a_n - a_{n+1})$$ is non-negative, and the partial sums satisfy
$$\sum_{n=1}^N n(a_n - a_{n+1}) = \sum_{n=1}^N a_n - N a_{N+1} \leq \sum_{n=1}^\infty a_n < \infty,$$
so the series converges (and equals $$\sum_{n=1}^\infty a_n$$ since $$N a_{N+1} \to 0$$).

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>

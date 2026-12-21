---
layout: page
title: "Vietnam Student Mathematics Olympiad 2014, Analysis"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2014-giai-tich/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2014, Analysis</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      22nd Vietnam National Student Mathematics Olympiad, Pham Van Dong University, Quang Ngai, 7–13 April 2014 &middot; Official unified exam (pre-Division A/B split) &middot; Analysis &middot; 6 problems (choose 6a or 6b)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

In the 2014 Analysis paper (180 minutes, unified exam prior to the Division A/B split), contestants solved five mandatory problems (Problems 1–5) and chose either **6a** or **6b**. Sources: [2014 Proceedings](https://cscb.vimaru.edu.vn/sites/cscb.vimaru.edu.vn/files/OTSV2014_Ky_yeu_0.pdf) and [2014 Analysis Exam Archive](https://www.scribd.com/document/841247940/OlympicSV2014-Giaitich).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$a \geq 0$$ be a real number, and define the sequence $$(u_n)$$ by
$$u_1 = 1, \qquad u_{n+1} = \sqrt{u_n^2 + a^n} \quad (n \geq 1).$$
Find all values of $$a \geq 0$$ for which $$(u_n)$$ converges, and compute its limit in those cases.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$f, g \colon \mathbb{R} \to \mathbb{R}$$ satisfy
$$\bigl(f(x) - f(y)\bigr)\bigl(g(x) - g(y)\bigr) = 0 \qquad \text{for all } x, y \in \mathbb{R}.$$
Prove that at least one of $$f$$ and $$g$$ is constant on $$\mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.**
1. Let $$f \colon [0, +\infty) \to \mathbb{R}$$ be a monotone function on $$[0, +\infty)$$ such that
$$\lim_{x \to +\infty} \frac{1}{x} \int_0^x f(t)\,dt = +\infty.$$
Prove that $$\lim_{x \to +\infty} f(x) = +\infty$$.
2. Does the conclusion remain true if "monotone" is replaced by "continuous on $$[0, +\infty)$$"?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$f$$ be continuous on $$[0, 1]$$ and differentiable on $$(0, 1)$$ with $$f(0) = f(1) = \frac{2015}{2014}$$ and
$$2013 f'(x) + 2014 f(x) \geq 2015 \qquad \text{for all } x \in (0, 1).$$
Prove that $$f(x) = \frac{2015}{2014}$$ for all $$x \in [0, 1]$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$(x_n)$$ satisfy $$x_0 \geq 4$$, $$x_1 \geq 4$$, and
$$x_{n+2} = \sqrt{x_{n+1}} + \sqrt{x_n} \qquad \text{for all } n \geq 0.$$
Prove that $$(x_n)$$ converges and find $$\lim_{n \to \infty} x_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6a (Elective).** For each positive integer $$n$$, define
$$a_n = 3 - \underbrace{\sqrt{6 + \sqrt{6 + \cdots + \sqrt{6}}}}_{n \text{ radicals}}.$$
Prove that the series $$\sum_{n=1}^{\infty} a_n$$ converges.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6b (Elective).** Let $$f$$ be continuous on $$[0, +\infty)$$ such that
$$\int_0^x f^2(t)\,dt \leq \frac{x^3}{3} \qquad \text{for all } x \geq 0.$$
Prove that
$$\int_0^x f(t)\,dt \leq \frac{x^2}{2} \qquad \text{for all } x \geq 0.$$
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1</summary>

Squaring gives $$u_{n+1}^2 - u_n^2 = a^n$$, so $$u_n^2 = 1 + a + \cdots + a^{n-1}$$. If $$0 \leq a < 1$$, then $$u_n^2 = \frac{1 - a^n}{1 - a} \to \frac{1}{1 - a}$$, so $$u_n \to \frac{1}{\sqrt{1 - a}}$$. If $$a \geq 1$$, then $$u_n^2 \geq n \to +\infty$$, so the sequence diverges.

</details>

<details markdown="1">
<summary>Solution to Problem 2</summary>

Suppose for contradiction that neither $$f$$ nor $$g$$ is constant. Choose $$x_1, x_2$$ with $$f(x_1) \neq f(x_2)$$ and $$y_1, y_2$$ with $$g(y_1) \neq g(y_2)$$. The hypothesis forces $$g(x_1) = g(x_2)$$, so some $$z \in \{y_1, y_2\}$$ satisfies $$g(z) \neq g(x_1) = g(x_2)$$. Applying the hypothesis to $$(z, x_1)$$ and $$(z, x_2)$$ yields $$f(x_1) = f(z) = f(x_2)$$, a contradiction.

</details>

<details markdown="1">
<summary>Solution to Problem 3</summary>

1. If $$f$$ were non-increasing, then $$\frac{1}{x} \int_0^x f(t)\,dt \leq f(0)$$, impossible. Thus $$f$$ is non-decreasing, so $$f(x) \geq \frac{1}{x} \int_0^x f(t)\,dt \to +\infty$$ as $$x \to +\infty$$.
2. **No.** Take $$f(x) = x \lvert \sin x \rvert$$. Then $$f(k\pi) = 0$$ for all $$k \in \mathbb{N}$$, so $$f(x) \not\to +\infty$$, while for $$n = \lfloor x/\pi \rfloor$$,
   $$\frac{1}{x} \int_0^x f(t)\,dt \geq \frac{1}{(n+1)\pi} \sum_{k=0}^{n-1} 2k\pi = \frac{n(n-1)}{n+1} \to +\infty.$$

</details>

<details markdown="1">
<summary>Solution to Problem 4</summary>

Set $$g(x) = e^{\frac{2014}{2013} x} \left(f(x) - \frac{2015}{2014}\right)$$. Then $$g'(x) = \frac{1}{2013} e^{\frac{2014}{2013} x}(2013 f'(x) + 2014 f(x) - 2015) \geq 0$$ on $$(0, 1)$$, so $$g$$ is non-decreasing on $$[0, 1]$$. Since $$g(0) = g(1) = 0$$, we get $$g \equiv 0$$ and hence $$f(x) = \frac{2015}{2014}$$ for all $$x \in [0, 1]$$.

</details>

<details markdown="1">
<summary>Solution to Problem 5</summary>

By induction, $$x_n \geq 4$$ for all $$n \geq 0$$. Let $$M = \max(x_0, x_1) \geq 4$$ and define $$b_0 = M$$, $$b_{k+1} = 2\sqrt{b_k}$$. Since $$b_k = 4(M/4)^{1/2^k} \geq 4$$ is non-increasing, induction shows $$x_{2k}, x_{2k+1} \leq b_k$$ for all $$k \geq 0$$. Because $$b_k \to 4$$, the squeeze theorem yields $$\lim_{n \to \infty} x_n = 4$$.

</details>

<details markdown="1">
<summary>Solution to Problem 6a (Elective)</summary>

Let $$u_1 = \sqrt{6}$$ and $$u_{n+1} = \sqrt{6 + u_n}$$, so $$a_n = 3 - u_n > 0$$ and $$u_n \uparrow 3$$. Multiplying by the conjugate gives
$$a_{n+1} = 3 - \sqrt{6 + u_n} = \frac{3 - u_n}{3 + u_{n+1}} = \frac{a_n}{3 + u_{n+1}}.$$
Thus $$\lim_{n \to \infty} \frac{a_{n+1}}{a_n} = \frac{1}{6} < 1$$, so $$\sum_{n=1}^{\infty} a_n$$ converges by the ratio test.

</details>

<details markdown="1">
<summary>Solution to Problem 6b (Elective)</summary>

For $$x > 0$$ and any $$\varepsilon \in (0, x)$$, AM–GM gives $$f(t) \leq \frac{t}{2} + \frac{f^2(t)}{2t}$$ for $$t > 0$$. Setting $$H(t) = \int_0^t f^2(s)\,ds \leq \frac{t^3}{3}$$ and integrating by parts:
$$\int_{\varepsilon}^{x} \frac{f^2(t)}{2t}\,dt = \left[\frac{H(t)}{2t}\right]_{\varepsilon}^{x} + \int_{\varepsilon}^{x} \frac{H(t)}{2t^2}\,dt \leq \frac{x^2}{6} + \int_{\varepsilon}^{x} \frac{t}{6}\,dt = \frac{x^2}{6} + \frac{x^2 - \varepsilon^2}{12}.$$
Adding $$\int_{\varepsilon}^{x} \frac{t}{2}\,dt = \frac{x^2 - \varepsilon^2}{4}$$ and letting $$\varepsilon \to 0^+$$ gives $$\int_0^x f(t)\,dt \leq \frac{x^2}{4} + \frac{x^2}{6} + \frac{x^2}{12} = \frac{x^2}{2}$$.

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>

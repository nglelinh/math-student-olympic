---
layout: page
title: "Vietnam Student Mathematics Olympiad 2019, Analysis Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2019-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2019, Analysis Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 27th Mathematics Olympiad for University and High School Students, Khánh Hòa, 2019 &middot; Official exam &middot; Analysis, Division A &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Analysis Division A paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$(x_n)_{n=1}^{\infty}$$ be the sequence defined by

$$
x_1 = 2019, \qquad x_{n+1} = \ln(1 + x_n) - \frac{2x_n}{2 + x_n} \qquad \forall n \geqslant 1.
$$

1. Prove that $$(x_n)_{n=1}^{\infty}$$ is a sequence of non-negative numbers.

2. Prove that there exists a real number $$c \in (0, 1)$$ such that

$$
\lvert x_{n+1} - x_n \rvert \leqslant c \lvert x_n - x_{n-1} \rvert \qquad \forall n \geqslant 2.
$$

3. Prove that the sequence $$(x_n)_{n=1}^{\infty}$$ has a finite limit. Find this limit.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$\mathcal{D}$$ be the set of all functions $$f : \mathbb{R} \to [0, +\infty)$$ such that

$$
\lvert f(x) - f(y) \rvert \leqslant \lvert x - y \rvert \quad \text{for all } x, y \in \mathbb{R}.
$$

For two given real numbers $$x_0$$ and $$y_0$$, find

$$
\max_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** A car manufacturer has the Cobb-Douglas production function

$$
Q = K^{\frac{2}{3}} L^{\frac{1}{3}},
$$

where $$K$$ and $$L$$ denote the number of units of capital and the number of units of labour that the company hires, and $$Q$$ denotes the number of cars produced.

Suppose that the rent of one unit of capital is $$w_k$$, the wage of one unit of labour is $$w_l$$, and besides the costs of labour and capital the company also pays a fixed cost $$C_0$$. Then the function

$$
C = w_k K + w_l L + C_0
$$

describes the total cost of the company; it is usually called the production cost function.

In 2019 the company plans to produce 2000 cars. If you were the owner, how many units of capital and how many units of labour would you hire in 2019 to make the production cost as low as possible, given that $$C_0 = 100$$, $$w_l = 4$$ and $$w_k = 8$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$f$$ be a continuously differentiable function on $$[0, 1]$$ with $$f(1) = 0$$.

1. Prove that

$$
\int_0^1 \lvert f(x) \rvert\, dx \leqslant \int_0^1 x \lvert f'(x) \rvert\, dx.
$$

2. Give an example of a continuously differentiable function $$f$$ on $$[0, 1]$$ with $$f(1) = 0$$ such that

$$
\int_0^1 \lvert f(x) \rvert\, dx < \int_0^1 x \lvert f'(x) \rvert\, dx.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$f : [0, +\infty) \to [0, +\infty)$$ be a continuous and non-increasing function.

1. Suppose that the following limit exists:

$$
\lim_{x \to +\infty} \left( f(x) + \int_0^x f(t)\, dt \right) < +\infty.
$$

Prove that

$$
\lim_{x \to +\infty} x f(x) = 0.
$$

2. Give an example of a continuous and non-increasing function $$f : [0, +\infty) \to [0, +\infty)$$ such that

$$
\lim_{x \to +\infty} \left( f(x) + \int_0^x f(t)\, dt \right) = +\infty \quad \text{and} \quad \lim_{x \to +\infty} x f(x) = 0.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**1.** Set

$$
f(x) = \ln(1 + x) - \frac{2x}{2 + x}.
$$

Then

$$
f'(x) = \frac{x^2}{(1 + x)(2 + x)^2} \geqslant 0 \qquad \forall x \geqslant 0.
$$

So $$f$$ is non-decreasing on $$[0, +\infty)$$, and hence $$f(x) \geqslant f(0) = 0$$ for every $$x \geqslant 0$$. Since $$x_1 \geqslant 0$$, by induction $$x_{n+1} = f(x_n)$$ is defined and non-negative for every $$n \geqslant 1$$.

**2.** We have $$(1 + x) \cdot (2 + x)^2 > x \cdot 4x = 4x^2$$, so

$$
f'(x) = \frac{x^2}{(1 + x)(2 + x)^2} < \frac{1}{4} \qquad \forall x \geqslant 0.
$$

Hence, by Lagrange's mean value theorem,

$$
\lvert f(b) - f(a) \rvert = \lvert f'(c) \rvert \cdot \lvert b - a \rvert \leqslant \frac{1}{4} \lvert b - a \rvert \tag{1}
$$

for all $$a, b \in [0, +\infty)$$ ($$c$$ lies between $$a$$ and $$b$$ and depends on them).

From (1),

$$
\lvert x_{n+1} - x_n \rvert = \lvert f(x_n) - f(x_{n-1}) \rvert \leqslant \frac{1}{4} \lvert x_n - x_{n-1} \rvert \qquad \forall n \geqslant 2.
$$

So $$c = \dfrac{1}{4}$$ satisfies the requirement.

**3. Method 1.** We prove by induction on $$n \geqslant 1$$ that

$$
\lvert x_n \rvert \leqslant \frac{2019}{4^{n-1}}. \tag{2}
$$

Clearly (2) holds for $$n = 1$$.

Suppose $$n \geqslant 2$$ and (2) holds up to $$n - 1$$. Then, by (1) and the induction hypothesis,

$$
\lvert x_n - 0 \rvert = \lvert f(x_{n-1}) - f(0) \rvert \leqslant \frac{1}{4} \lvert x_{n-1} - 0 \rvert \leqslant \frac{2019}{4^{n-1}};
$$

so (2) holds for every $$n \geqslant 1$$.

From (2), $$\lim_{n \to +\infty} x_n = 0$$.

**3. Method 2.** From part 2,

$$
\lvert x_{n+1} - x_n \rvert \leqslant \frac{1}{4} \lvert x_n - x_{n-1} \rvert \leqslant \cdots \leqslant \frac{1}{4^{n-1}} \lvert x_2 - x_1 \rvert.
$$

Hence, for all $$n, p \in \mathbb{N}^{*}$$,

$$
\begin{aligned}
\lvert x_{n+p} - x_n \rvert
&\leqslant \sum_{k=1}^{p} \lvert x_{n+k} - x_{n+k-1} \rvert \leqslant \sum_{k=1}^{p} \frac{1}{4^{n+k-2}} \lvert x_2 - x_1 \rvert \\
&= \frac{1}{4^{n-1}} \lvert x_2 - x_1 \rvert \cdot \sum_{k=1}^{p} \frac{1}{4^{k-1}}
\leqslant \frac{1}{4^{n-1}} \lvert x_2 - x_1 \rvert \cdot \frac{1}{1 - \frac{1}{4}} \to 0 \quad \text{as } n \to +\infty.
\end{aligned}
$$

So $$(x_n)$$ is a Cauchy sequence and therefore converges.

Set $$\alpha = \lim_{n \to +\infty} x_n \geqslant 0$$. Passing to the limit in the recurrence gives

$$
\alpha = \ln(1 + \alpha) - \frac{2\alpha}{2 + \alpha} \Leftrightarrow g(\alpha) = 0, \tag{3}
$$

where $$g(x) = x - \ln(1 + x) + \dfrac{2x}{2 + x} = x - f(x)$$ for every $$x \geqslant 0$$. Clearly $$\alpha = 0$$ satisfies (3). Moreover,

$$
g'(x) = 1 - f'(x) = 1 - \frac{x^2}{(1 + x)(2 + x)^2} > 0 \qquad \forall x \geqslant 0.
$$

Hence $$g$$ is strictly increasing on $$[0, +\infty)$$. So $$\alpha = 0$$ is the only non-negative solution of (3), and $$\lim_{n \to +\infty} x_n = 0$$.

</details>

<details markdown="1">
<summary>Problem 2</summary>

By the definition of $$\mathcal{D}$$, $$\lvert f(x_0) - f(y_0) \rvert \leqslant \lvert x_0 - y_0 \rvert$$ for every $$f \in \mathcal{D}$$.

Hence

$$
\sup_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert \leqslant \lvert x_0 - y_0 \rvert. \tag{1}
$$

**Method 1.** Set $$g(x) = \lvert x - x_0 \rvert \geqslant 0$$ for every $$x \in \mathbb{R}$$.

By the triangle inequality,

$$
\lvert g(x) - g(y) \rvert = \bigl\lvert \lvert x - x_0 \rvert - \lvert y - x_0 \rvert \bigr\rvert \leqslant \lvert (x - x_0) - (y - x_0) \rvert = \lvert x - y \rvert
$$

for all $$x, y \in \mathbb{R}$$. Hence $$g \in \mathcal{D}$$.

So $$\sup_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert \geqslant \lvert g(x_0) - g(y_0) \rvert = \lvert x_0 - y_0 \rvert$$. Combined with (1),

$$
\max_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert = \lvert x_0 - y_0 \rvert.
$$

**Method 2.** Set $$g(x) = \max\{x - y_0, 0\} \geqslant 0$$ for every $$x \in \mathbb{R}$$.

Take arbitrary $$x, y \in \mathbb{R}$$. We show that

$$
\lvert g(x) - g(y) \rvert \leqslant \lvert x - y \rvert. \tag{2}
$$

If $$x$$ and $$y$$ are both greater than $$y_0$$, then (2) becomes an equality. If $$x$$ and $$y$$ are both less than $$y_0$$, the left-hand side is 0, so (2) clearly holds.

In the remaining case, without loss of generality, let $$x \leqslant y_0 \leqslant y$$. Then $$\lvert g(x) - g(y) \rvert = \lvert 0 - (y - y_0) \rvert = \lvert y_0 - y \rvert \leqslant \lvert x - y \rvert$$, so (2) always holds. Hence $$g \in \mathcal{D}$$.

Similarly, if $$h(x) = \max\{x - x_0, 0\}$$ for every $$x \in \mathbb{R}$$, then $$h \in \mathcal{D}$$ as well.

Hence

$$
\begin{aligned}
\sup_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert
&\geqslant \max\bigl\{ \lvert g(x_0) - g(y_0) \rvert,\, \lvert h(y_0) - h(x_0) \rvert \bigr\} = \max\bigl\{ g(x_0),\, h(y_0) \bigr\} \\
&\geqslant \max\{ x_0 - y_0,\, y_0 - x_0 \} = \lvert x_0 - y_0 \rvert.
\end{aligned}
$$

Combined with (1),

$$
\max_{f \in \mathcal{D}} \lvert f(x_0) - f(y_0) \rvert = \lvert x_0 - y_0 \rvert.
$$

</details>

<details markdown="1">
<summary>Problem 3</summary>

From the problem, the production cost function is $$C = 8K + 4L + 100$$. We need to find $$K, L$$ such that $$C$$ is minimal under the constraint

$$
K^{\frac{2}{3}} L^{\frac{1}{3}} = 2000.
$$

**Method 1.** From the constraint, $$L = \dfrac{(2000)^3}{K^2}$$, so

$$
C = 8K + 4 \cdot \frac{(2000)^3}{K^2} + 100
$$

is a function of the single variable $$K \in (0, +\infty)$$.

We have $$C'(K) = 8 - 8 \cdot \dfrac{(2000)^3}{K^3}$$ and $$C''(K) = 24 \cdot \dfrac{(2000)^3}{K^4}$$ for every $$K \in (0, +\infty)$$.

The equation $$C' = 0$$ has the unique solution $$K = 2000$$. Note that $$C''(K) > 0$$ for every $$K$$. Hence $$C$$ attains its (global) minimum at $$K = 2000$$.

So, to make the production cost as low as possible, in 2019 the company should hire $$K = 2000$$ units of capital and $$L = 2000$$ units of labour.

**Method 2.** Apply the AM-GM inequality to 3 positive numbers and use the constraint:

$$
C = 8K + 4L + 100 = 4 \cdot (2K + L) + 100 \geqslant 4 \cdot 3 K^{\frac{2}{3}} L^{\frac{1}{3}} + 100 = 24100;
$$

equality holds if and only if $$K = L = 2000$$.

So, to make the production cost as low as possible, in 2019 the company should hire $$K = 2000$$ units of capital and $$L = 2000$$ units of labour.

</details>

<details markdown="1">
<summary>Problem 4</summary>

**1.** Set $$F(x) = \displaystyle\int_x^1 \lvert f'(t) \rvert\, dt$$. Then $$F(1) = 0$$ and $$F'(x) = -\lvert f'(x) \rvert$$ for every $$x \in [0, 1]$$.

Moreover,

$$
F(x) = \int_x^1 \lvert f'(t) \rvert\, dt \geqslant \left\lvert \int_x^1 f'(t)\, dt \right\rvert = \lvert f(1) - f(x) \rvert = \lvert f(x) \rvert \qquad (\forall x \in [0, 1]). \tag{1}
$$

Also,

$$
\int_0^1 F(x)\, dx = \bigl[ x F(x) \bigr]_0^1 - \int_0^1 x F'(x)\, dx = \int_0^1 x \lvert f'(x) \rvert\, dx. \tag{2}
$$

From (1) and (2) the required inequality follows.

**2.** Set $$f(x) = x(1 - x)$$. This $$f$$ is continuously differentiable on $$[0, 1]$$, $$f(1) = 0$$, and

$$
\int_0^1 \lvert f(x) \rvert\, dx = \frac{1}{6}, \qquad \int_0^1 x \lvert f'(x) \rvert\, dx = \frac{1}{4}.
$$

So $$f$$ satisfies the requirement.

</details>

<details markdown="1">
<summary>Problem 5</summary>

**1.** The function $$f$$ is continuous, non-increasing and bounded below by 0, so the finite limit $$\lim_{x \to +\infty} f(x)$$ exists.

The hypothesis implies that the improper integral converges:

$$
\int_0^{+\infty} f(t)\, dt = \lim_{x \to +\infty} \int_0^x f(t)\, dt.
$$

With $$F(x) = \displaystyle\int_0^x f(t)\, dt$$, the finite limit $$\lim_{x \to +\infty} F(x)$$ exists. Hence $$\lim_{x \to +\infty} \bigl( F(2x) - F(x) \bigr) = 0$$.

Since $$f \geqslant 0$$ is non-increasing,

$$
F(2x) - F(x) = \int_x^{2x} f(t)\, dt \geqslant x f(2x) \geqslant 0 \qquad \forall x \geqslant 0,
$$

so $$\lim_{x \to +\infty} x f(2x) = 0$$. Hence $$\lim_{x \to +\infty} x f(x) = 0$$, as required.

**2. Method 1.** Set $$f(x) = \dfrac{1}{(x + 2) \ln(x + 2)}$$ for every $$x \geqslant 0$$. Clearly $$f$$ is positive, continuous and decreasing on $$[0, +\infty)$$, and $$\lim_{x \to +\infty} x f(x) = 0$$. Moreover,

$$
\int_0^{+\infty} f(x)\, dx = \int_0^{+\infty} \frac{dx}{(x + 2) \ln(x + 2)} = \bigl[ \ln \ln(x + 2) \bigr]_{x=0}^{x=+\infty} = +\infty.
$$

Since $$f(x) \geqslant 0$$, we have $$f(x) + \displaystyle\int_0^x f(t)\, dt \to +\infty$$ as $$x \to +\infty$$.

**2. Method 2.** Set

$$
f(x) = \frac{2(x + 1)}{\bigl[(x + 1)^2 + 1\bigr] \ln\bigl[(x + 1)^2 + 1\bigr]}
$$

for every $$x \geqslant 0$$. Clearly $$f$$ is positive and continuous on $$[0, +\infty)$$, and $$\lim_{x \to +\infty} x f(x) = 0$$, so $$\lim_{x \to +\infty} f(x) = 0$$. Moreover,

$$
\begin{aligned}
\int_0^{+\infty} f(x)\, dx
&= \int_0^{+\infty} \frac{2(x + 1)}{\bigl[(x + 1)^2 + 1\bigr] \ln\bigl[(x + 1)^2 + 1\bigr]}\, dx = \int_{\ln 2}^{+\infty} \frac{1}{u}\, du \\
&= \bigl[ \ln u \bigr]_{u = \ln 2}^{u = +\infty} = +\infty,
\end{aligned}
$$

where $$u = \ln\bigl[(x + 1)^2 + 1\bigr]$$. Hence $$\lim_{x \to +\infty} \left( f(x) + \displaystyle\int_0^x f(t)\, dt \right) = +\infty$$.

Finally, on $$[0, +\infty)$$, the functions $$g(x) = \dfrac{x + 1}{(x + 1)^2 + 1}$$ and $$h(x) = \dfrac{2}{\ln\bigl[(x + 1)^2 + 1\bigr]}$$ are positive and decreasing, so $$f(x) = g(x) h(x)$$ is also decreasing.

</details>

<p class="mp-credit">Source: Proceedings of the 27th Mathematics Olympiad for University and High School Students, Khánh Hòa, 2019, official exam and solutions, Analysis Division A. Some reasoning steps in the solutions of the proceedings have been spelled out.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

---
layout: page
title: "Vietnam Student Mathematics Olympiad 2023, Analysis Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2023-giai-tich-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2023, Analysis Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 29th Mathematics Olympiad for University and High School Students, Huế, 2–8 April 2023 &middot; Official exam &middot; Analysis, Division B &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Analysis Division B paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$(u_n)_{n=1}^{\infty}$$ be the sequence defined by

$$
u_n = \prod_{k=1}^{n} \Bigl(1 + \frac{1}{4^k}\Bigr) = \Bigl(1 + \frac{1}{4^1}\Bigr)\Bigl(1 + \frac{1}{4^2}\Bigr) \cdots \Bigl(1 + \frac{1}{4^n}\Bigr) \quad \forall n \geqslant 1.
$$

(a) Find all positive integers $$n$$ such that $$u_n > 5/4$$.

(b) Prove that $$u_n \leqslant 2023$$ for every positive integer $$n$$.

(c) Prove that the sequence $$(u_n)_{n=1}^{\infty}$$ converges.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$f : [-1, 1] \to \mathbb{R}$$ be the function defined by

$$
f(x) =
\begin{cases}
-\dfrac{x}{2} & \text{if } x \in [-1, 1] \cap \mathbb{Q}, \\[4pt]
x & \text{if } x \in [-1, 1] \setminus \mathbb{Q}.
\end{cases}
$$

(a) Prove that $$f$$ is continuous at 0.

(b) Is $$f$$ differentiable at 0?

(c) Does $$f$$ attain a minimum value on the interval $$[-1, 1]$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.**
The figure shows part of a river whose left bank is the line $$x = 0$$ and whose right bank is the line $$x = 1$$. A boat starts from the point $$(1, 0)$$ and wants to cross the river to the intended point $$(0, 0)$$.

Because of the river current, the actual path of the boat coincides with the part of the graph of the function

$$
y = \frac{x^2 - 1}{x^3 + 2}
$$

for $$0 \leqslant x \leqslant 1$$.

(a) Does the boat reach the intended point $$(0, 0)$$?

(b) If it does not reach the intended point $$(0, 0)$$, does the boat reach the left bank?

(c) Determine the position of the boat when its distance to the destination $$(0, 0)$$ is the smallest over the whole motion.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2023-gt-bai3-dong-song-en.svg' | relative_url }}" alt="Problem 3: a river with banks x = 0 and x = 1 and the path of the boat">
  <figcaption>Problem 3: the river with left bank $x = 0$, right bank $x = 1$, and the path of the boat starting from $(1, 0)$.</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$f : [0, 1] \to \mathbb{R}$$ be a continuous function.

(a) Prove that if

$$
\int_0^1 f(x) g(x) \, dx = 0
$$

for every continuous function $$g : [0, 1] \to \mathbb{R}$$ satisfying

$$
g(0) = g(1) = 0,
$$

then $$f \equiv 0$$ on $$[0, 1]$$.

(b) Does the conclusion of part (a) still hold if the condition $$g\bigl(\tfrac{1}{2}\bigr) = 0$$ is added?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.**
The figure shows part of the graph of the function $$f$$ given by

$$
f(x) = \frac{x}{\sqrt{x - 1}}
$$

and the graph of $$f'$$ (the derivative of $$f$$).

(a) Without computing $$f'$$ and without using the figure, show that the equation $$f'(x) = 0$$ has a root in $$(1, +\infty)$$.

(b) Find a formula for $$f'(x)$$ in terms of $$x$$.

(c) Compute the area of the region (the shaded region in the figure) bounded by the $$x$$-axis, the graph of $$f'$$, and the line $$x = 4$$.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2023-gtb-bai5-do-thi-en.svg' | relative_url }}" alt="Problem 5: graphs of f and f', with the shaded region between the x-axis, the graph of f' and the line x = 4">
  <figcaption>Problem 5: the graphs of $f$ and $f'$; the shaded region is bounded by the $x$-axis, the graph of $f'$ and the line $x = 4$.</figcaption>
</figure>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**(a)** The sequence $$(u_n)$$ is increasing. By definition,

$$
u_{n+1} = \Bigl(1 + \frac{1}{4^1}\Bigr) \cdots \Bigl(1 + \frac{1}{4^{n+1}}\Bigr) > \Bigl(1 + \frac{1}{4^1}\Bigr) \cdots \Bigl(1 + \frac{1}{4^n}\Bigr) = u_n
$$

for every $$n \geqslant 1$$, so $$u_{n+1} > u_n$$ for every $$n \geqslant 1$$.

We have $$u_n > 5/4$$ for every $$n \geqslant 2$$. Since $$u_1 = 5/4$$, the monotonicity of $$(u_n)$$ gives that $$u_n > 5/4$$ if and only if $$n \geqslant 2$$.

**(b)** Recall the inequality $$\ln(1 + x) < x$$ for every $$x > 0$$. It gives

$$
\ln\Bigl(1 + \frac{1}{4^k}\Bigr) < \frac{1}{4^k} \quad \forall k \geqslant 1.
$$

Hence

$$
\ln u_n < \sum_{k=1}^{n} \frac{1}{4^k} = \frac{1}{3}\Bigl(1 - \frac{1}{4^n}\Bigr) < 1 \quad \forall n \geqslant 1.
$$

Since $$\ln u_n < 1$$ for every $$n \geqslant 1$$, we get $$u_n < e < 2023$$ for every $$n \geqslant 1$$.

**(c)** The sequence $$(u_n)$$ is increasing and bounded above, so it converges. Let $$L$$ be its limit. Recall the inequality $$x - x^2/2 < \ln(1 + x)$$ for every $$x > 0$$. Together with the inequality from the previous part, it gives

$$
\frac{1}{4^k} - \frac{1}{2}\Bigl(\frac{1}{4^k}\Bigr)^2 < \ln\Bigl(1 + \frac{1}{4^k}\Bigr) < \frac{1}{4^k} \quad \forall k \geqslant 1.
$$

Hence

$$
\sum_{k=1}^{n} \Biggl[\frac{1}{4^k} - \frac{1}{2}\Bigl(\frac{1}{4^k}\Bigr)^2\Biggr] < \ln u_n < \sum_{k=1}^{n} \frac{1}{4^k} \quad \forall n \geqslant 1.
$$

Passing to the limit as $$n \to +\infty$$,

$$
\frac{3}{10} = \frac{1/4}{1 - 1/4} - \frac{1}{2} \cdot \frac{1/16}{1 - 1/16} \leqslant \ln L \leqslant \frac{1/4}{1 - 1/4} = \frac{1}{3}.
$$

So $$e^{3/10} \leqslant L \leqslant e^{1/3}$$, and the sequence converges.

*Note.* One may use a pocket calculator or the Padé approximation $$e^x \approx \dfrac{(x+3)^2 + 3}{(x-3)^2 + 3}$$ for $$\lvert x \rvert \leqslant 1/2$$ to compute $$e^{3/10} \approx 1.349$$ and $$e^{1/3} \approx 1.395$$.

</details>

<details markdown="1">
<summary>Problem 2</summary>

**(a)** From the definition of $$f$$,

$$
\lvert f(x) \rvert =
\begin{cases}
\dfrac{\lvert x \rvert}{2} & \text{if } x \in [-1, 1] \cap \mathbb{Q}, \\[4pt]
\lvert x \rvert & \text{if } x \in [-1, 1] \setminus \mathbb{Q}.
\end{cases}
$$

Hence $$0 \leqslant \lvert f(x) \rvert \leqslant \lvert x \rvert$$ for every $$x \in [-1, 1]$$. By the squeeze theorem, $$\lim_{x \to 0} f(x) = 0$$. Since $$f(0) = 0$$, $$f$$ is continuous at 0.

**(b)** Consider whether the limit

$$
\lim_{x \to 0} \frac{f(x + 0) - f(0)}{x} = \lim_{x \to 0} \frac{f(x)}{x}
$$

exists. From the definition of $$f$$,

$$
\lim_{\mathbb{Q} \ni x \to 0} \frac{f(x)}{x} = \lim_{\mathbb{Q} \ni x \to 0} \frac{-x/2}{x} = -\frac{1}{2}, \qquad
\lim_{\mathbb{Q} \not\ni x \to 0} \frac{f(x)}{x} = \lim_{\mathbb{Q} \not\ni x \to 0} \frac{x}{x} = 1.
$$

Hence $$\lim_{x \to 0} \dfrac{f(x)}{x}$$ does not exist, so $$f$$ is not differentiable at 0.

**(c)** The function $$f$$ has no minimum value on $$[-1, 1]$$. Suppose, for a contradiction, that $$f$$ attains a minimum value $$m$$ at a point $$x_0 \in [-1, 1]$$. If $$x_0 \notin \mathbb{Q}$$, then $$m = f(x_0) = x_0 \geqslant -1$$. If $$x_0 \in \mathbb{Q}$$, then $$\lvert m \rvert = \lvert f(x_0) \rvert = \lvert x_0 \rvert / 2 \leqslant 1/2$$. So $$m \geqslant -1$$. If $$m > -1$$, take any irrational number $$y$$ between $$-1$$ and $$m$$; then $$f(y) = y < m$$, contradicting that $$m$$ is the minimum value of $$f$$ on $$[-1, 1]$$. So $$m = -1$$. But this cannot happen: the reasoning above would require $$x_0 \notin \mathbb{Q}$$ and hence $$x_0 = -1$$, yet $$-1 \in \mathbb{Q}$$.

(The proceedings also give the analogous argument for the maximum value: $$f$$ has no maximum value on $$[-1, 1]$$ either.)

*Note.* One may prove directly that 1 (respectively, −1) is the least upper bound (respectively, greatest lower bound) of $$f$$ on $$[-1, 1]$$, but this “bound” is not a value of $$f$$.

</details>

<details markdown="1">
<summary>Problem 3</summary>

**(a)** The boat reaches $$(0, 0)$$ if and only if $$(0, 0)$$ lies on the graph of

$$
y(x) = \frac{x^2 - 1}{x^3 + 2}.
$$

This clearly does not happen.

**(b)** The boat reaches the left bank if and only if $$y$$ is defined (with a finite value) at 0. Clearly

$$
y(0) = -\frac{1}{2},
$$

so the boat reaches the left bank at the point $$\bigl(0, -\tfrac{1}{2}\bigr)$$.

**(c)** Throughout the motion, the position of the boat is the point $$(x, y)$$ with

$$
y = \frac{x^2 - 1}{x^3 + 2}
$$

for $$0 \leqslant x \leqslant 1$$. The distance from $$(0, 0)$$ to $$(x, y)$$ is

$$
\sqrt{x^2 + \Bigl(\frac{x^2 - 1}{x^3 + 2}\Bigr)^2}.
$$

Consider the function $$f$$ defined by

$$
f(x) = x^2 + \Bigl(\frac{x^2 - 1}{x^3 + 2}\Bigr)^2
$$

for $$0 \leqslant x \leqslant 1$$. On $$[0, 1]$$,

$$
f'(x) = \frac{2x\bigl(x^9 + 6x^6 - x^5 + 16x^3 + 4x^2 - 3x + 4\bigr)}{(x^3 + 2)^3}.
$$

Note that

$$
\begin{gathered}
x^9 + 6x^6 - x^5 + 16x^3 + 4x^2 - 3x + 4 \\
= x^9 + 6x^6 + x^3(1 - x^2) + 15x^3 + 4x^2 + 3(1 - x) + 1 > 0,
\end{gathered}
$$

so $$f$$ is increasing on $$[0, 1]$$. Hence $$f$$ attains its minimum at $$x = 0$$, and the smallest distance is $$1/2$$, corresponding to the position of the boat when it reaches the left bank.

</details>

<details markdown="1">
<summary>Problem 4</summary>

**(a)** By continuity of $$f$$, it is enough to prove $$f \equiv 0$$ on $$(0, 1)$$. Suppose there is $$x_0 \in (0, 1)$$ with $$f(x_0) \ne 0$$. We may assume $$f(x_0) > 0$$. Then there exist

$$
0 < x_1 < x_0 < x_2 < 1
$$

such that

$$
f(x) > \frac{f(x_0)}{2} \quad \forall x \in [x_1, x_2].
$$

Define a function $$g$$ on $$[0, 1]$$ by

$$
g(x) =
\begin{cases}
0 & \text{if } 0 \leqslant x \leqslant x_1, \\[2pt]
\dfrac{f(x_0)}{x_0 - x_1}(x - x_1) & \text{if } x_1 \leqslant x \leqslant x_0, \\[6pt]
\dfrac{f(x_0)}{x_2 - x_0}(x_2 - x) & \text{if } x_0 \leqslant x \leqslant x_2, \\[6pt]
0 & \text{if } x_2 \leqslant x \leqslant 1.
\end{cases}
$$

Then $$g \geqslant 0$$, $$g$$ is continuous on $$[0, 1]$$, and $$g(0) = g(1) = 0$$. For this $$g$$,

$$
\begin{aligned}
0 &= \int_0^1 f(x) g(x) \, dx = \Biggl(\int_0^{x_1} + \int_{x_1}^{x_2} + \int_{x_2}^{1}\Biggr) f(x) g(x) \, dx \\
&= \int_{x_1}^{x_2} f(x) g(x) \, dx \geqslant \frac{f(x_0)}{2} \int_{x_1}^{x_2} g(x) \, dx \\
&= \frac{f(x_0)}{2} \cdot \frac{f(x_0)(x_2 - x_1)}{2} > 0.
\end{aligned}
$$

This is impossible.

**(b)** The conclusion of part (a) still holds: applying the argument of part (a) separately to the intervals $$\bigl[0, \tfrac{1}{2}\bigr]$$ and $$\bigl[\tfrac{1}{2}, 1\bigr]$$ gives

$$
f \equiv 0 \text{ on } \Bigl[0, \tfrac{1}{2}\Bigr] \text{ and on } \Bigl[\tfrac{1}{2}, 1\Bigr].
$$

Hence $$f \equiv 0$$ on $$[0, 1]$$.

</details>

<details markdown="1">
<summary>Problem 5</summary>

**(a)** Clearly

$$
f(x) = \frac{x}{\sqrt{x - 1}} = \sqrt{x - 1} + \frac{1}{\sqrt{x - 1}} \geqslant 2
$$

for every $$x > 1$$, with equality at $$x = 2$$. So $$f$$ attains its minimum value on $$(1, +\infty)$$ at $$x = 2$$. Hence the equation $$f'(x) = 0$$ has the root $$x = 2$$ in $$(1, +\infty)$$.

**(b)** Direct computation gives

$$
f'(x) = \frac{x - 2}{2(x - 1)^{3/2}}.
$$

**(c)** Set up the formula $$\int_2^4 f'(x) \, dx$$. The graph of $$f'$$ meets the line $$y = 0$$ at $$x = 2$$. Since $$f$$ is strictly increasing on $$(2, +\infty)$$, $$f' \geqslant 0$$ on $$[2, 4]$$. So the required area is

$$
\int_2^4 f'(x) \, dx.
$$

By the Newton–Leibniz formula,

$$
\int_2^4 f'(x) \, dx = f(4) - f(2) = \frac{4}{\sqrt{3}} - 2,
$$

and this is the required area.

</details>

<p class="mp-credit">Source: Proceedings of the 29th Mathematics Olympiad for University and High School Students, Huế, 2–8 April 2023, official exam and solutions, Analysis Division B, checked against the official marking scheme for Analysis. English translation. A few misprints in the problem and the solutions in the proceedings have been corrected.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

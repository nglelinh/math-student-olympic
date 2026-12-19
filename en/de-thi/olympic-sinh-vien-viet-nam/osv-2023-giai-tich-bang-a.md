---
layout: page
title: "Vietnam Student Mathematics Olympiad 2023, Analysis Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2023-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2023, Analysis Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 29th Mathematics Olympiad for University and High School Students, Huế, 2–8 April 2023 &middot; Official exam &middot; Analysis, Division A &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Analysis Division A paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$(u_n)_{n=1}^{\infty}$$ be the sequence defined by

$$
u_n = \prod_{k=1}^{n} \Bigl(1 + \frac{1}{4^k}\Bigr) = \Bigl(1 + \frac{1}{4^1}\Bigr)\Bigl(1 + \frac{1}{4^2}\Bigr) \cdots \Bigl(1 + \frac{1}{4^n}\Bigr) \quad \forall n \geqslant 1.
$$

(a) Find all positive integers $$n$$ such that $$u_n > 5/4$$.

(b) Prove that $$u_n \leqslant 2023$$ for every positive integer $$n$$.

(c) Prove that the sequence $$(u_n)_{n=1}^{\infty}$$ converges, and determine its limit to 1 decimal place.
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

(c) Does $$f$$ attain a maximum value on the interval $$[-1, 1]$$?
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
\int_0^1 f(x) \bigl(P(x)\bigr)^m \, dx = 0
$$

for every non-negative integer $$m$$ and every quadratic polynomial $$P$$, then $$f \equiv 0$$ on $$[0, 1]$$.

(b) Does the conclusion of part (a) still hold if the condition that $$P$$ is quadratic is replaced by the condition that $$P$$ is linear?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$f : [0, 1] \to \mathbb{R}$$ be continuous on $$[0, 1]$$, differentiable on $$(0, 1)$$, and satisfy $$f(0) = 0$$.

(a) Does there exist a real number $$d \in (0, 1)$$ such that

$$
\bigl\lvert f'(d) \bigr\rvert \leqslant \bigl(f(d)\bigr)^2?
$$

(If the answer is “yes”, prove it; if the answer is “no”, give an example of such a function $$f$$.)

(b) Prove that if

$$
\bigl\lvert f'(x) \bigr\rvert \leqslant \bigl(f(x)\bigr)^2 \quad \text{for every } x \in (0, 1),
$$

then $$f \equiv 0$$ on $$[0, 1]$$.

(c) Prove that there exists $$c \in (0, 1)$$ such that

$$
\bigl(f(c)\bigr)^2 \leqslant \bigl\lvert f'(c) \bigr\rvert.
$$
</div>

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

So $$e^{3/10} \leqslant L \leqslant e^{1/3}$$. Computing numerically, the answer is $$1.3$$.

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

**(c)** The function $$f$$ has no maximum value on $$[-1, 1]$$. Suppose, for a contradiction, that $$f$$ attains a maximum value $$M$$ at a point $$x_0 \in [-1, 1]$$. If $$x_0 \notin \mathbb{Q}$$, then $$M = f(x_0) = x_0 \leqslant 1$$. If $$x_0 \in \mathbb{Q}$$, then $$\lvert M \rvert = \lvert f(x_0) \rvert = \lvert x_0 \rvert / 2 \leqslant 1/2$$. So $$M \leqslant 1$$. If $$M < 1$$, take any irrational number $$y$$ between $$M$$ and 1; then $$f(y) = y > M$$, contradicting that $$M$$ is the maximum value of $$f$$ on $$[-1, 1]$$. So $$M = 1$$. But this cannot happen: the reasoning above would require $$x_0 \notin \mathbb{Q}$$ and hence $$x_0 = 1$$, yet $$1 \in \mathbb{Q}$$.

(The proceedings also give the analogous argument for the minimum value: $$f$$ has no minimum value on $$[-1, 1]$$ either.)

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

such that $$f(x) > 0$$ for every $$x \in [x_1, x_2]$$. Set

$$
c = \frac{x_1 + x_0}{2}, \qquad d = \frac{x_0 + x_2}{2}.
$$

Then $$x_1 < c < x_0 < d < x_2$$. Consider the polynomial

$$
P(x) = (x - c)(d - x) + 1.
$$

Clearly $$P \geqslant 0$$ on $$[0, 1]$$ and $$P \geqslant 1$$ on $$[c, d] \subset [x_1, x_2] \subset (0, 1)$$. From the monotonicity of $$P$$,

$$
0 \leqslant P(x) \leqslant P(x_1) < 1 \quad \forall x \in [0, x_1]
$$

and

$$
0 \leqslant P(x) \leqslant P(x_2) < 1 \quad \forall x \in [x_2, 1].
$$

For this polynomial $$P$$,

$$
\begin{aligned}
0 &= \int_0^1 f(x) P(x)^m \, dx \\
&= \Biggl(\int_0^{x_1} + \int_{x_1}^{c} + \int_c^{d} + \int_d^{x_2} + \int_{x_2}^{1}\Biggr) f(x) P(x)^m \, dx \\
&\geqslant \Biggl(\int_0^{x_1} + \int_c^{d} + \int_{x_2}^{1}\Biggr) f(x) P(x)^m \, dx \\
&\geqslant -P(x_1)^m \int_0^{x_1} \lvert f(x) \rvert \, dx + \int_c^{d} f(x) \, dx \\
&\qquad - P(x_2)^m \int_{x_2}^{1} \lvert f(x) \rvert \, dx.
\end{aligned}
$$

Since $$0 \leqslant P(x_1) < 1$$ and $$0 \leqslant P(x_2) < 1$$, letting $$m \to +\infty$$ gives

$$
\int_c^{d} f(x) \, dx \leqslant 0.
$$

This is impossible, because $$f$$ is continuous and $$f > 0$$ on $$[c, d]$$.

**(b)** Since every polynomial $$P(x)^m$$ can be written as a linear combination of non-negative integer powers of linear polynomials, the conclusion of part (a) still holds.

</details>

<details markdown="1">
<summary>Problem 5</summary>

**(a)** No such $$d$$ exists. Consider the function

$$
f(x) = x, \qquad 0 \leqslant x \leqslant 1.
$$

Then $$f$$ is continuous on $$[0, 1]$$, differentiable on $$(0, 1)$$, and $$f(0) = 0$$. We have $$\lvert f'(x) \rvert = 1 > x^2 = \bigl(f(x)\bigr)^2$$ for every $$x \in (0, 1)$$.

**(b)** By continuity of $$f$$, it is enough to prove $$f \equiv 0$$ on $$(0, 1)$$. Suppose there is $$x_0 \in (0, 1)$$ with $$f(x_0) \ne 0$$. Then the set

$$
E = \{x \in [0, x_0] : f(x) = 0\}
$$

is bounded (since $$E \subset [0, 1]$$) and non-empty (since $$0 \in E$$). Set $$x_1 = \sup E$$. Since $$f$$ is continuous, $$x_1 \in E$$. This means $$0 \leqslant x_1 < x_0$$, $$f(x_1) = 0$$, and $$f(x) \ne 0$$ for every $$x \in (x_1, x_0]$$. Together with the hypothesis, this gives

$$
-1 \leqslant \frac{f'(t)}{\bigl(f(t)\bigr)^2} \leqslant 1 \quad \forall t \in (x_1, x_0].
$$

Integrating with respect to $$t$$ over $$[x, x_0]$$ in all three parts of the inequality,

$$
x - x_0 \leqslant g(x) - g(x_0) \leqslant x_0 - x,
$$

where $$g$$ is the function $$g(x) = -1/f(x)$$. Hence

$$
\bigl\lvert g(x) - g(x_0) \bigr\rvert \leqslant x_0 - x \quad \forall x \in (x_1, x_0].
$$

Letting $$x \to x_1^{+}$$ gives a contradiction.

**(c)** Since $$f$$ is continuous on $$[0, 1]$$, there is $$M > 0$$ such that $$\lvert f(x) \rvert \leqslant M$$ for every $$x \in [0, 1]$$. If $$f(c) = 0$$ for some $$c \in (0, 1)$$, then this $$c$$ is the required point, so we only need to consider the case where $$f \ne 0$$ on all of $$(0, 1)$$. By continuity we may assume $$f > 0$$ on $$(0, 1)$$. Since $$f(0) = 0$$, there is $$x_0 \in (0, 1/2)$$ such that

$$
\ln f(x_0) - \ln f\Bigl(\frac{1}{2}\Bigr) \leqslant -\frac{M}{2}.
$$

By the Mean Value Theorem applied to $$\ln f(x)$$,

$$
-\frac{M}{2} \geqslant \ln f(x_0) - \ln f\Bigl(\frac{1}{2}\Bigr) = \frac{f'(c)}{f(c)} \Bigl(x_0 - \frac{1}{2}\Bigr)
$$

for some $$c \in (x_0, 1/2)$$. Hence $$\dfrac{f'(c)}{f(c)} > 0$$, and since $$-\dfrac{1}{2} < x_0 - \dfrac{1}{2} < 0$$,

$$
\frac{f'(c)}{f(c)} = \frac{\ln f(x_0) - \ln f(1/2)}{x_0 - 1/2} \geqslant \frac{-M/2}{x_0 - 1/2} > M.
$$

Since $$f(c) \leqslant M$$, we get $$\dfrac{f'(c)}{f(c)} \geqslant f(c)$$, that is, $$\bigl(f(c)\bigr)^2 \leqslant f'(c) \leqslant \bigl\lvert f'(c) \bigr\rvert$$.

*Note.* The following solution also gets full marks. If $$f \equiv 0$$, any $$c \in (0, 1)$$ works. Otherwise, if the conclusion were false, that is, if $$\bigl(f(x)\bigr)^2 > \bigl\lvert f'(x) \bigr\rvert$$ for every $$x \in (0, 1)$$, then by part (b) we would have $$f \equiv 0$$, a contradiction.

</details>

<p class="mp-credit">Source: Proceedings of the 29th Mathematics Olympiad for University and High School Students, Huế, 2–8 April 2023, official exam and solutions, Analysis Division A, checked against the official marking scheme for Analysis. English translation. A few misprints in the solutions in the proceedings have been corrected.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

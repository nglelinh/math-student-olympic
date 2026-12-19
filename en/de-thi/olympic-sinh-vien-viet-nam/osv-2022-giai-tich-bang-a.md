---
layout: page
title: "Vietnam Student Mathematics Olympiad 2022, Analysis Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2022-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2022, Analysis Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 28th Mathematics Olympiad for University and High School Students, 2022 &middot; Official exam &middot; Analysis, Division A &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Analysis Division A paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$(u_n)_{n=1}^{\infty}$$ be the sequence defined by

$$
u_n = \sum_{k=1}^{n} \frac{1}{k!} = \frac{1}{1!} + \cdots + \frac{1}{n!} \qquad \forall n \geqslant 1.
$$

(a) Find all positive integers $$n$$ such that $$u_n > 3/2$$.

(b) Prove that the sequence $$(u_n)_{n=1}^{\infty}$$ converges.

(c) Prove that the limit of the sequence $$(u_n)_{n=1}^{\infty}$$ is an irrational number.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be the function defined by

$$
f(x) =
\begin{cases}
\sin^2 x & \text{if } x \in \mathbb{Q}, \\
-\sin^2 x & \text{if } x \notin \mathbb{Q}.
\end{cases}
$$

(a) Prove that $$f$$ is continuous at $$0$$.

(b) Is $$f$$ differentiable at $$0$$?

(c) Find all points at which $$f$$ is differentiable.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a function of class $$C^2(\mathbb{R})$$ with $$\lim_{x \to +\infty} f(x) = 0$$.

(a) Prove that there exists a sequence $$(x_n)_{n=1}^{\infty}$$ tending to $$+\infty$$ such that

$$
\lim_{n \to +\infty} f'(x_n) = 0.
$$

(b) Prove that if $$f''$$ is bounded on $$\mathbb{R}$$, then

$$
\lim_{x \to +\infty} f'(x) = 0.
$$

(c) If $$f'$$ is bounded on $$\mathbb{R}$$, does $$\lim_{x \to +\infty} f'(x)$$ exist? (Prove the conclusion if the limit exists; otherwise, give a counterexample.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** In the figure, $$Cy$$ is a wall and $$Cx$$ is the ground. A support $$MNP$$ is an isosceles triangle whose base $$NP$$ is $$p$$ metres long and whose height is $$h$$ metres. The support is placed $$q$$ metres from the wall.

A ladder $$AB$$ is designed to rest on the support so that the end $$A$$ touches the wall and the end $$B$$ touches the ground. The ladder $$AB$$ is regarded as a line segment (its thickness is negligible), and the distances $$p, q, h$$ are positive.

Determine the shortest possible length of a ladder $$AB$$ satisfying all the requirements above.

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2022-gt-thang-en.svg' | relative_url }}" alt="Problem 4: ladder AB resting on the triangular support MNP, with end A touching the wall Cy and end B touching the ground Cx">
  <figcaption>Problem 4: the ladder $AB$ rests on the support $MNP$; the end $A$ touches the wall $Cy$ and the end $B$ touches the ground $Cx$; $NP = p$, $PC = q$, and the height of the support is $h$.</figcaption>
</figure>
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$\mathcal{F}$$ be the class of all functions $$f : [-1, 1] \to [0, +\infty)$$ such that $$f(-1) = f(1) = 1$$ and

$$
\lvert f(x) - f(y) \rvert \leqslant 2022 \lvert x - y \rvert
$$

for all $$x, y \in [-1, 1]$$.

(a) Prove that if $$f \in \mathcal{F}$$, then $$f$$ is continuous.

(b) Prove that if $$f \in \mathcal{F}$$, then

$$
\int_{-1}^{1} f(x)\,dx \geqslant \frac{1}{2022}.
$$

(c) Can equality hold in (b)? (If the answer is “no”, prove it; if the answer is “yes”, give an example of a function $$f$$ for which equality holds.)
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**(a)** Find all positive integers $$n$$ such that $$u_n > 3/2$$.

1. The sequence $$(u_n)$$ is strictly increasing. By definition,

$$
u_{n+1} = \frac{1}{1!} + \cdots + \frac{1}{n!} + \frac{1}{(n+1)!} > \frac{1}{1!} + \cdots + \frac{1}{n!} = u_n
$$

for every $$n \geqslant 1$$. Hence $$u_{n+1} > u_n$$ for every $$n \geqslant 1$$.

2. $$u_n > 3/2$$ if and only if $$n \geqslant 3$$. Since

$$
u_2 = 1 + \frac{1}{2} = \frac{3}{2},
$$

the monotonicity of $$(u_n)$$ gives that $$u_n > 3/2$$ if and only if $$n \geqslant 3$$.

**(b)** Prove that the sequence $$(u_n)_{n=1}^{\infty}$$ converges.

1. The sequence $$(u_n)$$ is bounded above. Using the estimate $$n! \geqslant n(n-1)$$, we see that

$$
u_n = \frac{1}{1!} + \cdots + \frac{1}{n!} \leqslant 1 + \frac{1}{1 \times 2} + \cdots + \frac{1}{(n-1) \times n} < 2
$$

for every $$n \geqslant 2$$.

2. The sequence $$(u_n)$$ is increasing and bounded above, so it converges.

**(c)** Prove that the limit of the sequence $$(u_n)_{n=1}^{\infty}$$ is an irrational number.

Suppose, for a contradiction, that the limit is rational, that is,

$$
\frac{1}{1!} + \cdots + \frac{1}{n!} + \frac{1}{(n+1)!} + \cdots = \frac{m}{n}
$$

with $$m, n$$ coprime. Multiplying both sides by $$n!$$ gives

$$
n! \left( \frac{1}{1!} + \cdots + \frac{1}{n!} \right) + \underbrace{\frac{1}{n+1} + \frac{1}{(n+1)(n+2)} + \cdots}_{S} = (n-1)!\, m.
$$

The first term on the left and the right-hand side are integers, so $$S \in \mathbb{N}^{*}$$. Hence $$nS \geqslant 1$$, that is $$(n+1)S - 1 \geqslant S$$, that is

$$
\frac{1}{n+2} + \frac{1}{(n+2)(n+3)} + \cdots \geqslant \frac{1}{n+1} + \frac{1}{(n+1)(n+2)} + \cdots .
$$

This is absurd, because the left-hand side is strictly smaller than the right-hand side: each term on the left is smaller than the corresponding term on the right.

</details>

<details markdown="1">
<summary>Problem 2</summary>

**(a)** Prove that $$f$$ is continuous at $$0$$.

1. For every $$x$$ we have

$$
0 \leqslant \lvert f(x) \rvert = \sin^2 x \leqslant x^2.
$$

Hence, by the squeeze theorem, $$\lim_{x \to 0} f(x) = 0$$.

2. The previous step gives $$\lim_{x \to 0} f(x) = 0$$. But $$0 \in \mathbb{Q}$$, so $$f(0) = \sin^2 0 = 0$$. Thus $$f$$ is continuous at $$0$$.

**(b)** Is $$f$$ differentiable at $$0$$?

1. We study the limit

$$
\lim_{x \to 0} \frac{f(0 + x) - f(0)}{x} = \lim_{x \to 0} \frac{f(x)}{x}.
$$

2. For $$x \ne 0$$ we have $$0 \leqslant \lvert f(x)/x \rvert \leqslant \lvert x \rvert$$. Hence

$$
\lim_{x \to 0} \frac{f(x)}{x} = 0.
$$

Therefore $$f$$ is differentiable at $$0$$ and $$f'(0) = 0$$.

**(c)** Find all points at which $$f$$ is differentiable.

1. The function $$f$$ is not differentiable at $$x \ne k\pi$$ with $$k \in \mathbb{Z}$$. Note that if $$x \ne k\pi$$ with $$k \in \mathbb{Z}$$, then $$\sin x \ne 0$$. There are 2 cases.

If $$x \in \mathbb{Q}$$, then $$f(x) = \sin^2 x$$. Take a sequence of points $$x_n \notin \mathbb{Q}$$ with $$x_n \to x$$. By the continuity of $$\sin$$,

$$
\lim_{n \to \infty} f(x_n) = \lim_{n \to \infty} \bigl(-\sin^2 x_n\bigr) = -\sin^2 x \ne \sin^2 x = f(x).
$$

If $$x \notin \mathbb{Q}$$, then $$f(x) = -\sin^2 x$$. Take a sequence of points $$x_n \in \mathbb{Q}$$ with $$x_n \to x$$. By the continuity of $$\sin$$,

$$
\lim_{n \to \infty} f(x_n) = \lim_{n \to \infty} \sin^2 x_n = \sin^2 x \ne -\sin^2 x = f(x).
$$

In both cases $$f$$ is not continuous at $$x$$, so $$f$$ is not differentiable at $$x$$.

2. The function $$f$$ is differentiable at $$k\pi$$ with $$k \in \mathbb{Z}$$. Note that $$f(k\pi) = 0$$ for every $$k \in \mathbb{Z}$$. Since

$$
\frac{f(k\pi + x) - f(k\pi)}{x} = \frac{f(x)}{x},
$$

arguing as in (b) shows that at the points $$k\pi$$ with $$k \in \mathbb{Z}$$, $$f$$ is differentiable with $$f'(k\pi) = 0$$.

Thus $$f$$ is differentiable exactly at the points $$k\pi$$, $$k \in \mathbb{Z}$$.

</details>

<details markdown="1">
<summary>Problem 3</summary>

**(a)** Prove that there exists a sequence $$(x_n)_{n=1}^{\infty}$$ tending to $$+\infty$$ such that $$f'(x_n) \to 0$$.

1. Apply the mean value theorem on the intervals $$[n, n+1]$$ to obtain

$$
f'(x_n) = f(n+1) - f(n)
$$

for some $$x_n \in (n, n+1)$$.

2. The sequence $$(x_n)_n$$ defined above tends to $$+\infty$$. Moreover, since $$\lim_{x \to +\infty} f(x) = 0$$,

$$
\lim_{n \to +\infty} f'(x_n) = 0.
$$

**(b)** Prove that if $$f''$$ is bounded on $$\mathbb{R}$$, then $$\lim_{x \to +\infty} f'(x) = 0$$.

1. By Taylor's formula,

$$
f(x + h) = f(x) + f'(x)\, h + \frac{f''(x + \theta h)}{2}\, h^2
$$

with $$x, h > 0$$ and $$\theta \in (0, 1)$$ depending on $$x$$ and $$h$$. Since $$f''$$ is bounded, there exists $$M > 0$$ such that $$\lvert f''(x) \rvert \leqslant M$$ for every $$x > 0$$. The expansion above then gives

$$
\lvert f'(x) \rvert \leqslant \frac{\lvert f(x+h) - f(x) \rvert}{h} + \frac{Mh}{2}.
$$

2. Since $$\lim_{x \to +\infty} f(x) = 0$$, for each $$\varepsilon > 0$$ there exists $$x_0 > 0$$ such that

$$
\lvert f(x) \rvert < \frac{\varepsilon}{2} \qquad \forall x \geqslant x_0.
$$

Hence

$$
\lvert f'(x) \rvert \leqslant \frac{\varepsilon}{h} + \frac{Mh}{2} \qquad \forall x \geqslant x_0.
$$

Now choose

$$
h = \sqrt{\frac{2\varepsilon}{M}}
$$

to obtain

$$
\lvert f'(x) \rvert \leqslant \sqrt{2\varepsilon M} \qquad \forall x \geqslant x_0.
$$

Since $$\varepsilon > 0$$ is arbitrary, $$\lim_{x \to +\infty} f'(x) = 0$$.

**(c)** If $$f'$$ is bounded on $$\mathbb{R}$$, does $$\lim_{x \to +\infty} f'(x)$$ exist?

1. Construct a function $$f$$ in $$C^2(\mathbb{R})$$ with $$\lim_{x \to +\infty} f(x) = 0$$. First consider the auxiliary function $$h(x) = \varphi(x)\, \varphi(1 - x)$$, where

$$
\varphi(x) =
\begin{cases}
x^3 & \text{if } x \geqslant 0, \\
0 & \text{if } x < 0.
\end{cases}
$$

The function $$h$$ satisfies $$h \in C^2(\mathbb{R})$$, $$h \equiv 0$$ outside $$[0, 1]$$, is symmetric about $$1/2$$, and has bounded derivative $$h'$$. The counterexample is then defined by

$$
f(x) = \sum_{n=0}^{\infty} 2^{-n}\, h\bigl(2^n (x - 2^n)\bigr).
$$

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2022-gta-bai3-phan-vi-du-en.svg' | relative_url }}" alt="Graph of the counterexample f, made of bumps of decreasing height on intervals starting at 1, 2 and 4">
  <figcaption>Graph of the counterexample $f$: the bumps lie on the intervals $[2^n,\, 2^n + 2^{-n}]$ and their heights decrease (figure shown in the solution section of the proceedings).</figcaption>
</figure>

The function $$f$$ defined above is well defined. It is nonzero only on intervals of the form

$$
\left( 2^n,\; 2^n + \frac{1}{2^n} \right), \quad n \in \mathbb{N}.
$$

Because of the factor $$2^{-n}$$, $$\lim_{x \to +\infty} f(x) = 0$$.

2. The limit $$\lim_{x \to +\infty} f'(x)$$ does not exist. For this $$f$$, the derivative $$f'$$ is bounded because $$h'$$ is bounded. At the points

$$
x_n = 2^n + \frac{1}{2} \cdot \frac{1}{2^n},
$$

near $$x_n$$ we have

$$
f(x) = \frac{1}{2^n}\, h\bigl(2^n (x - 2^n)\bigr),
$$

and therefore

$$
f'(x_n) = h'\bigl(2^n (x_n - 2^n)\bigr) = h'(1/2) = 0.
$$

However, at the points

$$
y_n = 2^n + \frac{1}{4} \cdot \frac{1}{2^n},
$$

near $$y_n$$ we still have

$$
f(x) = \frac{1}{2^n}\, h\bigl(2^n (x - 2^n)\bigr),
$$

and therefore

$$
f'(y_n) = h'\bigl(2^n (y_n - 2^n)\bigr) = h'(1/4) = \frac{27}{512}.
$$

Both sequences $$(x_n)$$ and $$(y_n)$$ tend to $$+\infty$$, but $$f'(x_n) = 0$$ while $$f'(y_n) = 27/512$$. Hence $$\lim_{x \to +\infty} f'(x)$$ does not exist.

*Remark 1.* The second derivative $$f''$$ is not bounded. Indeed,

$$
f''(x_n) = 2^n\, h''\bigl(2^n (x_n - 2^n)\bigr) = -3 \cdot 2^{n-3}.
$$

*Remark 2.* The function built from Fresnel integrals,

$$
f(x) = \int_0^x \bigl[ \sin(t^2) - \cos(t^2) \bigr]\, dt,
$$

is also a counterexample.

</details>

<details markdown="1">
<summary>Problem 4</summary>

Determine the shortest possible length of the ladder $$AB$$.

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2022-gt-thang-loi-giai-en.svg' | relative_url }}" alt="Figure in the solution of Problem 4: D is the foot of the perpendicular from M to NP, and x is the distance from B to D">
  <figcaption>Figure in the solution: $D$ is the foot of the perpendicular from $M$ to $NP$, and $BD = x$.</figcaption>
</figure>

1. Set up the problem. Let $$BD = x$$ metres with $$x \geqslant p/2$$. Then

$$
BM = \sqrt{x^2 + h^2}.
$$

Since $$\triangle BDM \sim \triangle BCA$$, we get

$$
MA = \frac{DC}{DB} \times MB = \frac{p/2 + q}{x}\, \sqrt{x^2 + h^2}.
$$

Hence

$$
AB = MA + MB = \sqrt{x^2 + h^2}\, \frac{x + p/2 + q}{x} =: f(x).
$$

2. Study $$f$$ on $$[p/2, \infty)$$. A computation gives

$$
f'(x) = \frac{2x^3 - (p + 2q)h^2}{2x^2 \sqrt{x^2 + h^2}}.
$$

So $$f'(x) = 0$$ at exactly one point,

$$
x = \left( \left( \frac{p}{2} + q \right) h^2 \right)^{1/3} =: x_0.
$$

3. Find the shortest length of the ladder $$AB$$. There are 2 cases.

Case $$4(p + 2q)h^2 \leqslant p^3$$: then $$x_0 \leqslant p/2$$, $$f$$ is increasing on $$[p/2, \infty)$$, and the required position of the ladder $$AB$$ is when $$B \equiv N$$, that is, when the ladder rests on the support. The length of the ladder $$AB$$ is then

$$
(p + q) \sqrt{1 + \left( \frac{2h}{p} \right)^2}.
$$

Case $$4(p + 2q)h^2 > p^3$$: then $$x_0 > p/2$$, $$f$$ is decreasing on $$[p/2, x_0]$$ and increasing on $$[x_0, \infty)$$, and the required position of the ladder $$AB$$ is when $$BN = x_0 - p/2$$. The length of the ladder $$AB$$ is then

$$
\left( x_0 + \frac{p}{2} + q \right) \sqrt{1 + \left( \frac{h}{x_0} \right)^2}.
$$

</details>

<details markdown="1">
<summary>Problem 5</summary>

**(a)** Prove that if $$f \in \mathcal{F}$$, then $$f$$ is continuous.

Take any $$x \in [-1, 1]$$ and $$\varepsilon > 0$$. We show that there exists $$\delta > 0$$ (which may depend on $$x$$ and $$\varepsilon$$) such that $$\lvert f(x) - f(y) \rvert < \varepsilon$$ for every $$y \in [-1, 1]$$ with $$\lvert x - y \rvert < \delta$$. Indeed, take

$$
\delta = \frac{\varepsilon}{2022}.
$$

Then for any $$y \in [-1, 1]$$ with $$\lvert x - y \rvert < \delta$$,

$$
\lvert f(x) - f(y) \rvert \leqslant 2022 \lvert x - y \rvert < 2022\, \delta = \varepsilon.
$$

**(b)** Prove that if $$f \in \mathcal{F}$$, then $$\displaystyle\int_{-1}^{1} f(x)\,dx \geqslant \dfrac{1}{2022}$$.

1. Prove that $$f(x) \geqslant \max\bigl(1 + 2022(\lvert x \rvert - 1),\, 0\bigr)$$ for every $$x \in [-1, 1]$$. Clearly

$$
\max\bigl(1 + 2022(\lvert x \rvert - 1),\, 0\bigr) = 0 \qquad \forall x \in \left[ -\frac{2021}{2022},\, \frac{2021}{2022} \right].
$$

For $$-1 \leqslant x < -\dfrac{2021}{2022}$$,

$$
f(x) \geqslant f(-1) - \lvert f(x) - f(-1) \rvert \geqslant 1 - 2022 \lvert x + 1 \rvert = 1 + 2022(\lvert x \rvert - 1).
$$

For $$\dfrac{2021}{2022} < x \leqslant 1$$,

$$
f(x) \geqslant f(1) - \lvert f(x) - f(1) \rvert \geqslant 1 - 2022 \lvert x - 1 \rvert = 1 + 2022(\lvert x \rvert - 1).
$$

2. Estimate the integral $$\displaystyle\int_{-1}^{1} f(x)\,dx$$. Since $$f \geqslant 0$$ on $$[-1, 1]$$,

$$
\begin{aligned}
\int_{-1}^{1} f(x)\,dx
&\geqslant \int_{-1}^{-\frac{2021}{2022}} \bigl( 1 - 2022(x + 1) \bigr)\, dx + \int_{\frac{2021}{2022}}^{1} \bigl( 1 + 2022(x - 1) \bigr)\, dx \\
&= \frac{1}{2022}.
\end{aligned}
$$

**(c)** Can equality hold in (b)?

Equality holds for the function $$f(x) = \max\bigl(1 + 2022(\lvert x \rvert - 1),\, 0\bigr)$$.

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2022-gta-bai5-do-thi-en.svg' | relative_url }}" alt="Graph of f(x) equal to the maximum of 1 plus 2022 times the absolute value of x minus 1, and 0, on the interval from -1 to 1">
  <figcaption>Graph of the function $f(x) = \max\bigl(1 + 2022(\lvert x \rvert - 1),\, 0\bigr)$ for which equality holds (figure shown in the solution section of the proceedings).</figcaption>
</figure>

This function satisfies $$f(-1) = f(1) = 1$$ and

$$
\lvert f(x) - f(y) \rvert \leqslant 2022 \lvert x - y \rvert \qquad \forall x, y \in [-1, 1].
$$

From the previous part we also know that

$$
\int_{-1}^{1} f(x)\,dx = \frac{1}{2022}.
$$

</details>

<p class="mp-credit">Source: Proceedings of the 28th Mathematics Olympiad for University and High School Students, 2022, official exam and solutions, Analysis Division A. Some reasoning steps in the solutions of the proceedings have been spelled out.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

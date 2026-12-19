---
layout: page
title: "Vietnam Student Mathematics Olympiad 2018, Analysis Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2018-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2018, Analysis Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 26th Mathematics Olympiad for University and High School Students, Quảng Bình, 2018 &middot; Official exam &middot; Analysis, Division A &middot; 5 problems &middot; 180 minutes
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Analysis Division A paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$(x_n)_{n=1}^{\infty}$$ be the sequence defined by

$$
x_1 = 2019, \qquad x_{n+1} = \frac{1}{2018} x_n^2 + \frac{2017}{2018} x_n \qquad \forall n \geqslant 1.
$$

1. Prove that $$(x_n)_{n=1}^{\infty}$$ is strictly increasing and not bounded above.

2. Prove that

$$
\frac{x_n}{x_{n+1} - 1} = 2018 \left( \frac{1}{x_n - 1} - \frac{1}{x_{n+1} - 1} \right) \qquad \forall n \geqslant 1.
$$

3. Find

$$
\lim_{n \to \infty} \left( \frac{x_1}{x_2 - 1} + \frac{x_2}{x_3 - 1} + \ldots + \frac{x_n}{x_{n+1} - 1} \right).
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$f : [0, 1] \to \mathbb{R}$$ be a differentiable function such that

$$
\int_0^1 f(x)\, dx = \int_0^1 x f(x)\, dx.
$$

Prove that there exists a real number $$c \in (0, 1)$$ such that

$$
f(c) = 2018 f'(c) \int_0^c f(x)\, dx.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$a < b$$ be two real numbers, and let $$f : [a, b] \to \mathbb{R}$$ be a continuously differentiable function such that

$$
\int_a^b f(x)\, dx = 0.
$$

Prove that

$$
\max_{x \in [a, b]} \int_a^x f(t)\, dt \leqslant \frac{(b - a)^2}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** An observer $$C$$ stands at a distance $$OC = 1$$ km from a running track $$Ot$$ ($$OC \perp Ot$$). Two runners $$A$$ and $$B$$ start at $$O$$ at the same time and run (to the right, as in the figure) along the track. The angle $$\theta = \angle(CA, CB)$$ is called the viewing angle from $$C$$ to the two runners. Suppose that $$B$$ always runs four times as fast as $$A$$.

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2018-gt-bai4-goc-nhin-en.svg' | relative_url }}" alt="Track Ot with observer C 1 km from the track, runners A and B, and viewing angle θ">
  <figcaption>Problem 4: the observer $C$, the track $Ot$, and the viewing angle $\theta$ from $C$ to the two runners $A$ and $B$.</figcaption>
</figure>

1. Express $$\tan \theta$$ in terms of $$x = OA$$ (km).

2. Determine the positions of the two runners on the track for which the viewing angle $$\theta$$ from $$C$$ is maximal.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$f : [0, +\infty) \to \mathbb{R}$$ be a differentiable function, with $$f'$$ positive and continuous, such that

$$
f(0) = 0 \quad \text{and} \quad \lim_{x \to +\infty} \frac{1}{f'(x)(1 + x^2 + f(x))} = +\infty.
$$

1. Prove that $$f$$ is bounded above.

2. Give an example of a differentiable function $$g : [0, +\infty) \to \mathbb{R}$$ that is bounded above, with $$g'$$ positive and continuous and $$g(0) = 0$$, such that the limit

$$
\lim_{x \to +\infty} \frac{1}{g'(x)(1 + x^2 + g(x))}
$$

exists and is finite.

3. Give an example of a function $$f$$ satisfying all the conditions of the problem.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**1.** Clearly $$x_n > 1$$ for every $$n \geqslant 1$$. Moreover,

$$
2018(x_{n+1} - x_n) = x_n^2 - x_n > 0
$$

(since $$x_n > 1$$) for every $$n \geqslant 1$$. Hence $$(x_n)_{n=1}^{\infty}$$ is strictly increasing.

Suppose the sequence $$(x_n)_{n=1}^{\infty}$$ is bounded above. Since it is increasing, the finite limit $$\lim_{n \to \infty} x_n = a > 1$$ exists.

Passing to the limit in $$2018 x_{n+1} = x_n^2 + 2017 x_n$$ gives $$2018 a = a^2 + 2017 a$$, so $$a = 0$$ or $$a = 1$$, a contradiction. Thus $$(x_n)_{n=1}^{\infty}$$ is not bounded above.

**2.** For every $$n \geqslant 1$$,

$$
\begin{aligned}
2018(x_{n+1} - 1) &= x_n^2 + 2017 x_n - 2018 = (x_n + 2018)(x_n - 1) \\
\Rightarrow \frac{1}{x_n - 1} &= \frac{x_n + 2018}{2018(x_{n+1} - 1)} = \frac{x_n}{2018(x_{n+1} - 1)} + \frac{1}{x_{n+1} - 1} \\
\Rightarrow \frac{x_n}{x_{n+1} - 1} &= 2018 \left( \frac{1}{x_n - 1} - \frac{1}{x_{n+1} - 1} \right).
\end{aligned}
$$

**3.** Hence

$$
\sum_{i=1}^{n} \frac{x_i}{x_{i+1} - 1} = 2018 \left( \frac{1}{x_1 - 1} - \frac{1}{x_{n+1} - 1} \right).
$$

Since $$\{x_n\}$$ is increasing and not bounded above, $$\lim_{n \to \infty} x_n = +\infty$$.

Thus

$$
\lim_{n \to \infty} \sum_{i=1}^{n} \frac{x_i}{x_{i+1} - 1} = \frac{2018}{x_1 - 1} = 1.
$$

</details>

<details markdown="1">
<summary>Problem 2</summary>

**Method 1.**

- Set $$F(x) = x \displaystyle\int_0^x f(t)\, dt - \int_0^x t f(t)\, dt$$. Then $$F$$ is differentiable on $$[0, 1]$$ and $$F(0) = F(1) = 0$$. By Rolle's theorem, there exists $$x_0 \in (0, 1)$$ such that $$F'(x_0) = 0$$, that is, $$\displaystyle\int_0^{x_0} f(t)\, dt = 0$$.
- Set $$G(x) = e^{-2018 f(x)} \displaystyle\int_0^x f(t)\, dt$$. Then $$G$$ is differentiable on $$[0, 1]$$ and $$G(0) = G(x_0) = 0$$. Again by Rolle's theorem, there exists $$c \in (0, x_0)$$ such that $$G'(c) = 0$$. This gives $$f(c) = 2018 f'(c) \displaystyle\int_0^c f(t)\, dt$$.

**Method 2.**

- Set $$F(x) = \displaystyle\int_0^x f(t)\, dt$$. Then $$F'(x) = f(x)$$ and

$$
\int_0^x F(t)\, dt = x F(x) - \int_0^x t f(t)\, dt = x \int_0^x f(t)\, dt - \int_0^x t f(t)\, dt.
$$

Hence $$\displaystyle\int_0^1 F(t)\, dt = 0$$. By the mean value theorem for integrals, there exists $$x_0 \in (0, 1)$$ such that $$F(x_0) = 0$$, that is, $$\displaystyle\int_0^{x_0} f(t)\, dt = 0$$.
- Set $$G(x) = e^{-2018 f(x)} \displaystyle\int_0^x f(t)\, dt$$. Then $$G$$ is differentiable on $$[0, 1]$$ and $$G(0) = G(x_0) = 0$$. By Rolle's theorem, there exists $$c \in (0, x_0)$$ such that $$G'(c) = 0$$. This gives $$f(c) = 2018 f'(c) \displaystyle\int_0^c f(t)\, dt$$.

</details>

<details markdown="1">
<summary>Problem 3</summary>

**Method 1.**

- Set $$M = \max_{x \in [a, b]} \lvert f'(x) \rvert$$ ($$0 \leqslant M < +\infty$$ since $$f'$$ is continuous) and

$$
F(x) = \int_a^x f(t)\, dt + M \frac{(x - a)(x - b)}{2} \qquad (\forall x \in [a, b]).
$$

Then $$F(a) = F(b) = 0$$ and $$F''(x) = f'(x) + M \geqslant 0$$ for every $$x \in [a, b]$$.
- Since $$F$$ is convex on $$[a, b]$$ and $$F(a) = F(b) = 0$$, we have $$F(x) \leqslant 0$$ for every $$x \in [a, b]$$; hence

$$
\int_a^x f(t)\, dt \leqslant M \frac{(x - a)(b - x)}{2} \leqslant \frac{M}{2} \left( \frac{(x - a) + (b - x)}{2} \right)^2 = \frac{(b - a)^2}{8} M
$$

for every $$x \in [a, b]$$.
- Setting $$G(x) = \displaystyle\int_a^x f(t)\, dt - M \frac{(x - a)(x - b)}{2}$$ ($$\forall x \in [a, b]$$), we see that $$G$$ is concave on $$[a, b]$$, which gives the inequality with the opposite sign:

$$
\int_a^x f(t)\, dt \geqslant -\frac{(b - a)^2}{8} M
$$

for every $$x \in [a, b]$$.

**Method 2.** Set $$F(x) = \displaystyle\int_a^x f(t)\, dt$$. Then $$F$$ is twice differentiable and continuous on $$[a, b]$$. From the hypothesis $$\displaystyle\int_a^b f(x)\, dx = 0$$ we have $$F(a) = F(b) = 0$$.

Take any $$x \in [a, b]$$. It is enough to prove

$$
\lvert F(x) \rvert \leqslant \frac{(b - a)^2}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert.
$$

The inequality is obvious for $$x = a$$ or $$x = b$$. Suppose $$x \in (a, b)$$. Taylor expansion at $$x$$ gives, for every $$y \in [a, b]$$,

$$
F(y) = F(x) + F'(x)(y - x) + \frac{1}{2} F''(\theta)(y - x)^2,
$$

where $$\theta$$ lies between $$x$$ and $$y$$.

Using this expansion with $$y = a$$ and with $$y = b$$,

$$
0 = F(a) = F(x) + F'(x)(a - x) + \frac{1}{2} F''(\theta_1)(a - x)^2, \tag{4}
$$

$$
0 = F(b) = F(x) + F'(x)(b - x) + \frac{1}{2} F''(\theta_2)(b - x)^2. \tag{5}
$$

Multiply (4) by $$b - x$$ and (5) by $$a - x$$, subtract the results and simplify:

$$
(b - a) F(x) = (b - x)(a - x) \frac{(b - x) F''(\theta_2) + (a - x) F''(\theta_1)}{2}. \tag{6}
$$

Taking absolute values in (6) and noting that

$$
\begin{aligned}
\left\lvert \frac{(b - x) F''(\theta_2) + (a - x) F''(\theta_1)}{2} \right\rvert
&\leqslant \frac{(b - x) \lvert F''(\theta_2) \rvert + (x - a) \lvert F''(\theta_1) \rvert}{2} \\
&\leqslant \frac{(b - x) \max_{x \in [a, b]} \lvert F''(x) \rvert + (x - a) \max_{x \in [a, b]} \lvert F''(x) \rvert}{2} \\
&= \frac{b - a}{2} \max_{x \in [a, b]} \lvert F''(x) \rvert
\end{aligned}
$$

and

$$
\lvert (b - x)(a - x) \rvert \leqslant \frac{(b - a)^2}{4},
$$

we obtain

$$
(b - a) \lvert F(x) \rvert \leqslant \frac{(b - a)^3}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert.
$$

Dividing both sides by $$b - a$$ gives the required inequality.

**Method 3.** Take $$c \in [a, b]$$ and set $$t = \dfrac{c - a}{b - a} x + \dfrac{ab - ac}{b - a}$$. Then $$dt = \dfrac{c - a}{b - a}\, dx$$ and

$$
\begin{aligned}
I = \int_a^c f(t)\, dt
&= \frac{c - a}{b - a} \int_b^a f\left( \frac{c - a}{b - a} x + \frac{ab - ac}{b - a} \right) dx \\
&= \frac{c - a}{b - a} \int_b^a \left[ f\left( \frac{c - a}{b - a} x + \frac{ab - ac}{b - a} \right) - f(x) \right] dx \\
&= \frac{c - a}{b - a} \int_b^a \left[ \frac{c - a}{b - a} x + \frac{ab - ac}{b - a} - x \right] f'(c_x)\, dx \\
&\qquad \left( c_x \text{ lies between } x \text{ and } \frac{c - a}{b - a} x + \frac{ab - ac}{b - a} \right) \\
&= \frac{c - a}{b - a} \int_b^a \left[ \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \right] f'(c_x)\, dx.
\end{aligned}
$$

Hence

$$
\begin{aligned}
\lvert I \rvert
&\leqslant \frac{c - a}{b - a} \int_b^a \left\lvert \left[ \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \right] f'(c_x) \right\rvert dx \\
&\leqslant \frac{c - a}{b - a} \cdot M \int_b^a \left\lvert \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \right\rvert dx \qquad \text{with } M = \max_{x \in [a, b]} \lvert f'(x) \rvert \\
&= -\frac{c - a}{b - a} \cdot M \int_b^a \left[ \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \right] dx \qquad \text{since } \frac{c - b}{b - a} x + \frac{ab - ac}{b - a} \leqslant 0 \\
&= -\left[ \frac{c - b}{b - a} \cdot \frac{b^2 - a^2}{2} + \frac{ab - ac}{b - a} \cdot (b - a) \right] \frac{c - a}{b - a} \cdot M \\
&= \frac{(b - c)(b - a)}{2} \cdot \frac{c - a}{b - a} \cdot M = \frac{(c - a)(b - c)}{2} \cdot M \leqslant \frac{(b - a)^2}{8} \cdot M.
\end{aligned}
$$

Therefore

$$
\left\lvert \int_a^c f(t)\, dt \right\rvert \leqslant \frac{(b - a)^2}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert \qquad \forall c \in [a, b],
$$

and so

$$
\max_{x \in [a, b]} \int_a^x f(t)\, dt \leqslant \frac{(b - a)^2}{8} \max_{x \in [a, b]} \lvert f'(x) \rvert.
$$

</details>

<details markdown="1">
<summary>Problem 4</summary>

By the hypothesis, $$OA = x$$ ($$\geqslant 0$$) and $$OB = 4x$$. We have

$$
4x = \frac{OB}{OC} = \tan(\widehat{OCA} + \theta) = \frac{\tan \widehat{OCA} + \tan \theta}{1 - \tan \widehat{OCA} \cdot \tan \theta} = \frac{x + \tan \theta}{1 - x \tan \theta}.
$$

Thus $$\tan \theta = \dfrac{3x}{1 + 4x^2}$$.

The angle $$\theta$$ is maximal when $$\tan \theta$$ is maximal. We look for the value of $$x$$ at which $$\tan \theta$$ is maximal.

Set $$f(x) = \dfrac{3x}{1 + 4x^2}$$. Then $$f'(x) = \dfrac{3(1 - 4x^2)}{(1 + 4x^2)^2}$$, so $$f'(x) = 0$$ if and only if $$x = \dfrac{1}{2}$$. Clearly $$f'(x) > 0$$ for $$0 \leqslant x < \dfrac{1}{2}$$ and $$f'(x) < 0$$ for $$x > \dfrac{1}{2}$$.

Hence $$f$$ attains its maximum at $$x = \dfrac{1}{2}$$. The positions of the two runners on the track for which the viewing angle $$\theta$$ is maximal are given by $$OA = \dfrac{1}{2}$$ (km) and $$OB = 2$$ (km).

</details>

<details markdown="1">
<summary>Problem 5</summary>

**1.** By the hypothesis, $$f'$$ is positive, so $$f$$ is increasing on $$[0, +\infty)$$; hence $$f(x) \geqslant f(0) = 0$$ for every $$x \geqslant 0$$.

Since

$$
\lim_{x \to +\infty} \frac{1}{f'(x)(1 + x^2 + f(x))} = +\infty,
$$

there exists $$x_0 > 0$$ such that

$$
\frac{1}{f'(x)(1 + x^2 + f(x))} \geqslant 1 \quad \text{for every } x \geqslant x_0.
$$

Hence $$f'(x) \leqslant \dfrac{1}{1 + x^2 + f(x)} \leqslant \dfrac{1}{1 + x^2}$$ for every $$x \geqslant x_0$$.

Now $$f(x) - f(x_0) = \displaystyle\int_{x_0}^x f'(t)\, dt \leqslant \int_{x_0}^x \frac{dt}{1 + t^2} = \arctan x - \arctan x_0$$ for every $$x \geqslant x_0$$.

Therefore $$f(x) \leqslant \dfrac{\pi}{2} - \arctan x_0 + f(x_0)$$ for every $$x \geqslant x_0$$. So $$f$$ is bounded above.

**2.** Consider $$g(x) = \arctan x$$, which is bounded above. We have $$g(0) = 0$$ and $$g'(x) = \dfrac{1}{1 + x^2} > 0$$ on $$[0, +\infty)$$. Moreover,

$$
\lim_{x \to +\infty} \frac{1}{g'(x)(1 + x^2 + g(x))} = \lim_{x \to +\infty} \frac{1 + x^2}{1 + x^2 + \arctan x} = 1.
$$

This limit is finite, so $$g(x) = \arctan x$$ is an example for part 2.

**3. Method 1.** Consider $$f(x) = \arctan(x^2 + x)$$. We have $$f(0) = 0$$ and $$f'(x) = \dfrac{2x + 1}{1 + (x^2 + x)^2} > 0$$ on $$[0, +\infty)$$. Moreover,

$$
\lim_{x \to +\infty} \frac{1}{f'(x)(1 + x^2 + f(x))} = \lim_{x \to +\infty} \frac{1 + (x^2 + x)^2}{(2x + 1)\bigl(1 + x^2 + \arctan(x^2 + x)\bigr)} = +\infty.
$$

**3. Method 2.** Consider $$f(x) = 1 - e^{-x}$$. We have $$f(0) = 0$$ and $$f'(x) = e^{-x} > 0$$ on $$[0, +\infty)$$. Moreover,

$$
\lim_{x \to +\infty} \frac{1}{f'(x)(1 + x^2 + f(x))} = \lim_{x \to +\infty} \frac{e^x}{2 + x^2 - \dfrac{1}{e^x}} = +\infty.
$$

</details>

<p class="mp-credit">Source: Proceedings of the 26th Mathematics Olympiad for University and High School Students, Quảng Bình, 2018, official exam and solutions, Analysis Division A. The figure of Problem 4 has been redrawn. The examples of Problem 5 have been arranged to match the parts of the problem.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article figure.thtt-fig img{max-width:100%;height:auto}
</style>

---
layout: page
title: "Vietnam Student Mathematics Olympiad 2016, Analysis Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2016-giai-tich-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2016, Analysis Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 24th Mathematics Olympiad for University and High School Students, Quy Nhon University, Quy Nhơn, 11–17 April 2016 &middot; Official exam &middot; Analysis, Division B &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Analysis Division B paper consists of 5 problems (Problems 3.6–3.10 in the proceedings). The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$(u_n)_{n=1}^{\infty}$$ be the sequence defined by

$$
u_1 = a, \qquad u_{n+1} = u_n + (u_n - 2016)^2 \qquad \forall n \geqslant 1.
$$

1. Find all real values of $$a$$ for which the sequence $$(u_n)_{n=1}^{\infty}$$ converges.
2. Find the limit of the sequence when it converges.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$\alpha$$ be a real number and let $$f : [0, 1] \to \mathbb{R}$$ be defined by

$$
f(x) = \begin{cases}
x^\alpha \sin \dfrac{1}{x} & \text{if } x \ne 0, \\
0 & \text{if } x = 0.
\end{cases}
$$

Prove the following statements:

1. $$f$$ is continuous if and only if $$\alpha > 0$$.
2. $$f$$ is differentiable if and only if $$\alpha > 1$$.
3. $$f$$ is continuously differentiable if and only if $$\alpha > 2$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$a \geqslant 1$$ be a real number and let $$f : \mathbb{R} \to \mathbb{R}$$ be a function satisfying both of the following conditions:

- $$\bigl(f(ax)\bigr)^2 \leqslant a^3 x^2 f(x)$$ for all real $$x$$;
- $$f$$ is bounded above on the interval $$(-1, 1)$$.

Prove that $$\lvert f(x) \rvert \leqslant \dfrac{x^2}{a}$$ for all real $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Suppose $$f : \mathbb{R} \to \mathbb{R}$$ is a twice continuously differentiable function satisfying

$$
\lim_{\lvert x \rvert \to +\infty} \frac{f(x)}{x} = 0.
$$

Prove that the equation $$f''(x) = 0$$ has at least one solution.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$f : (1, \infty) \to \mathbb{R}$$ be defined by

$$
f(x) = \int_{\sqrt{x}}^{x} \frac{\mathrm{d}t}{\ln t} \qquad (\forall x > 1).
$$

Find the set of all values of $$f$$ (its range).
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1</summary>

From the recurrence, the sequence $$(u_n)_{n=1}^{\infty}$$ is immediately non-decreasing. If it converges to $$\ell$$, then $$\ell = \ell + (\ell - 2016)^2 \implies \ell = 2016$$. Since the sequence is non-decreasing, convergence to $$\ell$$ implies $$u_n \leqslant \ell = 2016$$ ($$\forall n \geqslant 1$$). In particular,

$$
a + (a - 2016)^2 = u_2 \leqslant 2016 \implies (a - 2016)(a - 2015) \leqslant 0 \implies 2015 \leqslant a \leqslant 2016.
$$

Conversely, suppose $$2015 \leqslant a \leqslant 2016$$. Then $$2015 \leqslant u_1 \leqslant 2016$$. Assume that for some $$n \geqslant 1$$ we have $$2015 \leqslant u_n \leqslant 2016$$. Then

$$
(u_n - 2016)(u_n - 2016 + 1) \leqslant 0 \implies (u_n - 2016)^2 + u_n - 2016 \leqslant 0.
$$

By the recurrence, this reads $$u_{n+1} \leqslant 2016$$; thus $$2015 \leqslant u_n \leqslant u_{n+1} \leqslant 2016$$. By induction, $$2015 \leqslant u_n \leqslant 2016$$ for all $$n \geqslant 1$$.

Being monotone and bounded, the sequence converges.

**Conclusion:** The required values of $$a$$ are $$2015 \leqslant a \leqslant 2016$$, and in this case $$\lim_{n \to \infty} u_n = 2016$$.

</details>

<details markdown="1">
<summary>Solution to Problem 2</summary>

1. Clearly $$f$$ is continuous on $$(0, 1]$$, so $$f$$ is continuous on $$[0, 1]$$ if and only if it is right-continuous at $$0$$.

If $$\alpha > 0$$, then $$\lim_{x \to 0^+} x^\alpha = 0$$, and since $$\lvert f(x) \rvert \leqslant x^\alpha$$ for all $$x \in (0, 1]$$, it follows that $$\lim_{x \to 0^+} f(x) = 0 = f(0)$$, so $$f$$ is right-continuous at $$0$$.

Conversely, setting $$x_n := \bigl(\frac{\pi}{2} + 2n\pi\bigr)^{-1} \xrightarrow[(n \to +\infty)]{} 0^+$$ gives $$\sin \frac{1}{x_n} \equiv 1$$. If $$f$$ is right-continuous at $$0$$, then $$\lim_{n \to +\infty} x_n^\alpha = \lim_{n \to +\infty} f(x_n) = f(0) = 0$$, which implies $$\alpha > 0$$.

2. Clearly $$f$$ is differentiable on $$(0, 1]$$, so $$f$$ is differentiable on $$[0, 1]$$ if and only if it has a right derivative at $$0$$.

If $$\alpha > 1$$, then $$\lim_{x \to 0^+} \dfrac{f(x) - f(0)}{x - 0} = \lim_{x \to 0^+} x^{\alpha - 1} \sin \dfrac{1}{x} = 0$$ (by part 1, since $$\alpha - 1 > 0$$), so $$f_+'(0) = 0$$ exists.

Conversely, setting $$y_n := (2n\pi)^{-1} \xrightarrow[(n \to +\infty)]{} 0^+$$ gives $$\sin \frac{1}{y_n} \equiv 0$$. If $$f$$ has a right derivative at $$0$$, then $$f_+'(0) = \lim_{n \to +\infty} \dfrac{f(y_n) - f(0)}{y_n - 0} = 0$$.

Thus, for $$x_n$$ as in part 1, $$0 = f_+'(0) = \lim_{n \to +\infty} \dfrac{f(x_n) - f(0)}{x_n - 0} = \lim_{n \to +\infty} x_n^{\alpha - 1}$$, which holds only if $$\alpha > 1$$.

3. Clearly $$f$$ is continuously differentiable on $$(0, 1]$$ with

$$
f'(x) = \alpha x^{\alpha - 1} \sin \frac{1}{x} - x^{\alpha - 2} \cos \frac{1}{x} \qquad \forall x \in (0, 1], \tag{1}
$$

so $$f$$ is continuously differentiable on $$[0, 1]$$ if and only if $$f_+'(0) = 0$$ exists (part 2) and $$\lim_{x \to 0^+} f'(x) = f_+'(0)$$.

If $$\alpha > 2$$, then from (1),

$$
\lvert f'(x) \rvert \leqslant \lvert \alpha \rvert x^{\alpha - 1} + x^{\alpha - 2} \xrightarrow[(x \to 0^+)]{} 0 \implies \lim_{x \to 0^+} f'(x) = 0 = f_+'(0).
$$

Conversely, for $$y_n$$ as in part 2 we have $$\cos \frac{1}{y_n} \equiv 1$$. If $$\lim_{x \to 0^+} f'(x) = f_+'(0) = 0$$, then $$0 = -\lim_{n \to +\infty} f'(y_n) = \lim_{n \to +\infty} y_n^{\alpha - 2}$$, which holds only if $$\alpha > 2$$.

</details>

<details markdown="1">
<summary>Solution to Problem 3</summary>

*(Identical to Problem 3 of Analysis Division A, with $$m = 1$$.)*

Setting $$x = 0$$ in the first condition gives $$f(0)^2 \leqslant 0 \implies f(0) = 0$$. For $$x \ne 0$$, the same condition gives $$f(x) \geqslant \dfrac{f(ax)^2}{a^3 x^2} \geqslant 0$$. Thus $$f(x) \geqslant 0$$ for all $$x$$.

If $$a = 1$$, the first condition becomes $$f(x)^2 \leqslant x^2 f(x)$$, so $$0 \leqslant f(x) \leqslant x^2$$ for all real $$x$$, proving the claim.

Now suppose $$a > 1$$. Define $$g(x) := \dfrac{\lvert f(x) \rvert}{x^2 / a} = \dfrac{f(x)}{x^2 / a} \geqslant 0$$ for all $$x \ne 0$$. Fix $$x \ne 0$$; it suffices to prove $$g(x) \leqslant 1$$. Since $$f(x) = \dfrac{x^2}{a} g(x)$$, the first condition rewrites as

$$
\left(\frac{(ax)^2}{a} g(ax)\right)^2 \leqslant a^3 x^2 \frac{x^2}{a} g(x) \iff g(ax)^2 \leqslant g(x). \tag{1}
$$

By induction on $$n \in \mathbb{N}$$, (1) gives

$$
g(x) \leqslant g\!\left(\frac{x}{a^n}\right)^{2^{-n}} \qquad \forall n \in \mathbb{N}. \tag{2}
$$

By the second condition, there exists $$M \in (0, \infty)$$ such that $$(0 \leqslant)\; f(t) \leqslant M$$ whenever $$\lvert t \rvert < 1$$. Since $$a > 1$$, there exists $$n_0 \in \mathbb{N}$$ (depending on $$x$$) such that $$\left\lvert \dfrac{x}{a^n} \right\rvert < 1$$ for all $$n \geqslant n_0$$. For all such $$n$$, (2) yields

$$
g(x) \leqslant \left(\frac{f\!\left(\frac{x}{a^n}\right)}{\left(\frac{x}{a^n}\right)^2 / a}\right)^{2^{-n}} \leqslant \frac{a^{\frac{2n+1}{2^n}}}{\lvert x \rvert^{2^{1-n}}} M^{2^{-n}}. \tag{3}
$$

Since $$\lim_{n \to \infty} \dfrac{2n + 1}{2^n} = 0$$ (for example by L'Hôpital's rule), letting $$n \to \infty$$ in (3) gives $$g(x) \leqslant 1$$, as required.

</details>

<details markdown="1">
<summary>Solution to Problem 4</summary>

Suppose for the sake of contradiction that $$f''(x) = 0$$ has no real solution. Since $$f''$$ is continuous, it does not change sign on $$\mathbb{R}$$. Replacing $$f$$ by $$-f$$ if necessary, we may assume $$f''(x) > 0$$ for all $$x \in \mathbb{R}$$.

Then $$f'$$ is strictly increasing. If there exists $$a$$ with $$f'(a) > 0$$, then for all $$x > a$$,

$$
f(x) = f(a) + \int_{a}^{x} f'(t)\,\mathrm{d}t > f(a) + \int_{a}^{x} f'(a)\,\mathrm{d}t = f(a) + f'(a)(x - a).
$$

Dividing both sides by $$x > \max\{a, 0\}$$ and letting $$x \to +\infty$$ gives

$$
0 = \lim_{x \to +\infty} \frac{f(x)}{x} \geqslant \lim_{x \to +\infty} \frac{f(a)}{x} + f'(a) \lim_{x \to +\infty} \frac{x - a}{x} = f'(a),
$$

a contradiction!

Hence $$f'(x) \leqslant 0$$ for all $$x \in \mathbb{R}$$. Since $$f'$$ is strictly increasing, there exists $$b$$ with $$f'(b) < 0$$. For all $$x < b$$,

$$
f(x) = f(b) - \int_{x}^{b} f'(t)\,\mathrm{d}t > f(b) - \int_{x}^{b} f'(b)\,\mathrm{d}t = f(b) + f'(b)(x - b).
$$

Dividing both sides by $$x < \min\{b, 0\}$$ and letting $$x \to -\infty$$ gives

$$
0 = \lim_{x \to -\infty} \frac{f(x)}{x} \leqslant \lim_{x \to -\infty} \frac{f(b)}{x} + f'(b) \lim_{x \to -\infty} \frac{x - b}{x} = f'(b),
$$

again a contradiction! Therefore the equation $$f''(x) = 0$$ must have at least one solution.

*Remark:* It actually suffices to assume $$f$$ is twice differentiable ($$f''$$ need not be continuous). By the intermediate value property of derivatives (Darboux's theorem), if $$f''(x) = 0$$ has no solution then $$f''$$ still does not change sign on $$\mathbb{R}$$.

</details>

<details markdown="1">
<summary>Solution to Problem 5</summary>

By the Fundamental Theorem of Calculus,

$$
f'(x) = \frac{1}{\ln x} - \frac{(1/2)x^{-1/2}}{\ln x^{1/2}} = \frac{1 - x^{-1/2}}{\ln x} = \frac{\sqrt{x} - 1}{\sqrt{x}\,\ln x} > 0 \qquad \forall x > 1,
$$

so $$f$$ is strictly increasing and continuous on $$I := (1, \infty)$$.

To find the range $$J$$ of $$f$$, estimate

$$
f(x) \geqslant (x - \sqrt{x}) \min\!\left\{\frac{1}{\ln t} : \sqrt{x} \leqslant t \leqslant x\right\} = \frac{x - \sqrt{x}}{\ln x}. \tag{1}
$$

By L'Hôpital's rule, $$f(x) \to +\infty$$ as $$x \to +\infty$$.

Substituting $$t = e^u$$ gives $$f(x) = \int_{(1/2)\ln x}^{\ln x} e^u \dfrac{\mathrm{d}u}{u}$$. For every $$x > 1$$ and $$(1/2)\ln x < u < \ln x$$, we have $$\sqrt{x} < e^u < x$$, so

$$
\sqrt{x}\,\ln 2 = \sqrt{x} \int_{(1/2)\ln x}^{\ln x} \frac{\mathrm{d}u}{u} < f(x) < x \int_{(1/2)\ln x}^{\ln x} \frac{\mathrm{d}u}{u} = x \ln 2 \implies \lim_{x \to 1^+} f(x) = \ln 2. \tag{2}
$$

From (1) and (2), we conclude that $$J = (\ln 2, +\infty)$$.

*Remark:* To show $$f(x) \to +\infty$$ as $$x \to +\infty$$, one may also use $$e^t \geqslant 1 + t > t \implies \ln t < t \implies \dfrac{1}{\ln t} > \dfrac{1}{t}$$ for all $$t > 1$$. Thus $$f(x) > \int_{\sqrt{x}}^{x} \dfrac{\mathrm{d}t}{t} = \ln \sqrt{x} \xrightarrow[(x \to +\infty)]{} +\infty$$.

</details>

<p class="mp-credit">Source: Proceedings of the 24th Mathematics Olympiad for University and High School Students, Quy Nhon University, Quy Nhơn, 11–17 April 2016, official exam and solutions, Analysis Division B (Problems 3.6–3.10). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

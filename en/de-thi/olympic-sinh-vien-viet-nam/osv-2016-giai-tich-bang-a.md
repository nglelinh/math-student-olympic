---
layout: page
title: "Vietnam Student Mathematics Olympiad 2016, Analysis Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2016-giai-tich-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2016, Analysis Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 24th Mathematics Olympiad for University and High School Students, Quy Nhon University, Quy Nhơn, 11–17 April 2016 &middot; Official exam &middot; Analysis, Division A &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Analysis Division A paper consists of 5 problems (Problems 3.1–3.5 in the proceedings). The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$(u_n)_{n=1}^{\infty}$$ be the sequence defined by

$$
u_1 = a, \qquad u_{n+1} = u_n^2 - u_n + 1 \qquad \forall n \geqslant 1.
$$

1. Find all real values of $$a$$ for which the sequence $$(u_n)_{n=1}^{\infty}$$ converges.
2. Find the limit of $$(u_n)_{n=1}^{\infty}$$ when it converges.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** The integer part of a real number $$x$$ is defined as the greatest integer not exceeding $$x$$, denoted $$[x]$$. The difference $$x - [x]$$ is called the fractional part of $$x$$, denoted $$\{x\}$$.

Let $$a, b$$ be positive real numbers and $$n$$ a natural number. Prove that

$$
\lim_{n \to \infty} \bigl(a\{nb\} + b\{na\}\bigr) = 0
$$

if and only if $$a$$ and $$b$$ are integers.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$a \geqslant 1$$ be a real number and let $$f : \mathbb{R} \to \mathbb{R}$$ be a function satisfying both of the following conditions:

- $$\bigl(f(ax)\bigr)^2 \leqslant a^3 x^2 f(x)$$ for all real $$x$$;
- $$f$$ is bounded above on some neighborhood of $$0$$.

Prove that $$\lvert f(x) \rvert \leqslant \dfrac{x^2}{a}$$ for all real $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be an infinitely differentiable function satisfying both

$$
f(0)f'(0) \geqslant 0, \qquad \lim_{x \to +\infty} f(x) = 0.
$$

1. Prove that there exists a strictly increasing sequence of non-negative numbers $$(x_n)_{n=1}^{\infty}$$ such that

$$
f^{(n)}(x_n) = 0
$$

for every positive integer $$n$$ (where $$f^{(n)}$$ denotes the $$n$$-th derivative of $$f$$).

2. Does there exist a function $$f$$ satisfying all conditions of the problem that is not identically zero?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** For each real number $$0 < \alpha \ne 1$$, let $$f_\alpha$$ be the function defined on $$(1, \infty)$$ by

$$
f_\alpha(x) = \int_{x}^{x^\alpha} \frac{\mathrm{d}t}{\ln t} \qquad (\forall x > 1).
$$

1. Prove that $$f_\alpha$$ is a homeomorphism—that is, a continuous bijection—from $$(1, \infty)$$ onto some interval $$I_\alpha \subset \mathbb{R}$$ whose inverse $$f_\alpha^{-1} : I_\alpha \to (1, \infty)$$ is also continuous.
2. Find $$I_\alpha$$.
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1</summary>

Rewrite the recurrence as $$u_{n+1} = u_n + (u_n - 1)^2$$; hence the sequence $$(u_n)_{n=1}^{\infty}$$ is non-decreasing. If it converges to $$\ell$$, then $$\ell = \ell + (\ell - 1)^2 \implies \ell = 1$$.

Since the sequence is non-decreasing, convergence to $$\ell$$ implies $$u_n \leqslant \ell = 1$$ ($$\forall n \geqslant 1$$). In particular,

$$
a^2 - a + 1 = u_2 \leqslant 1 \implies 0 \leqslant a \leqslant 1.
$$

Conversely, suppose $$0 \leqslant a \leqslant 1$$. Then $$0 \leqslant u_1 \leqslant 1$$. Assume that for some $$n \geqslant 1$$ we have $$0 \leqslant u_n \leqslant 1$$. Then

$$
u_n(u_n - 1) \leqslant 0 \implies u_n^2 - u_n + 1 \leqslant 1.
$$

By the recurrence, this reads $$u_{n+1} \leqslant 1$$; thus $$0 \leqslant u_n \leqslant u_{n+1} \leqslant 1$$. By induction, $$0 \leqslant u_n \leqslant 1$$ for all $$n \geqslant 1$$. Being monotone and bounded, the sequence converges.

**Conclusion:** The required values of $$a$$ are $$0 \leqslant a \leqslant 1$$, and in this case $$\lim_{n \to \infty} u_n = 1$$.

</details>

<details markdown="1">
<summary>Solution to Problem 2</summary>

If $$a, b \in \mathbb{N}^*$$, then immediately

$$
\lim_{n \to \infty} \bigl(a\{nb\} + b\{na\}\bigr) = 0. \tag{1}
$$

Conversely, assume (1) holds. Since $$0 \leqslant \{na\} \leqslant \dfrac{1}{b}\bigl(a\{nb\} + b\{na\}\bigr)$$, the squeeze theorem implies

$$
\lim_{n \to \infty} \{na\} = 0, \qquad \text{and similarly,} \qquad \lim_{n \to \infty} \{nb\} = 0. \tag{2}
$$

From here we can prove $$a, b \in \mathbb{N}^*$$ in two ways:

*Method 1:* Suppose $$a$$ is irrational. Then in its decimal expansion

$$
a = (C, c_1 c_2 \ldots)_{10} = C + \sum_{i=1}^{\infty} \frac{c_i}{10^i},
$$

there is a nonzero digit $$c \ne 0$$ appearing infinitely often; that is, there exist indices $$i_1 < i_2 < \cdots$$ with $$c = c_{i_1} = c_{i_2} = \cdots$$. Taking $$n = 10^{i_k - 1} \xrightarrow[(k \to \infty)]{} \infty$$, we get

$$
na = (C c_1 \ldots c_{i_k - 1}, c_{i_k} \ldots c_{i_{k+1}} \ldots)_{10} \implies \{na\} > (0, c)_{10} = \frac{c}{10} > 0,
$$

contradicting (2).

Hence $$a$$ is rational: $$a = \dfrac{p}{q}$$ with $$p, q \in \mathbb{N}^*$$. Taking $$n = kq + 1 \xrightarrow[(k \to \infty)]{} \infty$$, we have $$\{na\} = \{kp + a\} = \{a\}$$, so (2) gives $$\{a\} = 0$$, and thus $$a \in \mathbb{N}^*$$. Similarly, $$b \in \mathbb{N}^*$$.

*Method 2:* We prove $$\{a\} = 0$$. Suppose to the contrary that $$0 < \{a\} < 1$$. Set $$\varepsilon := \min\{1 - \{a\}, \{a\}\} > 0$$. By (2), there exists $$n_0 \in \mathbb{N}^*$$ such that $$0 \leqslant \{na\} < \varepsilon$$ for all $$n \geqslant n_0$$. In particular,

$$
0 \leqslant \{n_0 a\},\; \{(n_0 + 1)a\} < \varepsilon. \tag{3}
$$

On the other hand,

$$
\{(n_0 + 1)a\} = \bigl\{[a] + \{a\} + [n_0 a] + \{n_0 a\}\bigr\} = \bigl\{\{a\} + \{n_0 a\}\bigr\}. \tag{4}
$$

Since $$0 < \{a\} \leqslant \{a\} + \{n_0 a\} < \{a\} + \varepsilon \leqslant 1$$, (3) and (4) yield

$$
\varepsilon > \{(n_0 + 1)a\} = \{a\} + \{n_0 a\} \geqslant \{a\},
$$

contradicting the definition of $$\varepsilon$$. Hence $$\{a\} = 0$$, i.e., $$a \in \mathbb{N}^*$$. Similarly, $$b \in \mathbb{N}^*$$.

</details>

<details markdown="1">
<summary>Solution to Problem 3</summary>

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

By the second condition, there exist $$m, M \in (0, \infty)$$ such that $$(0 \leqslant)\; f(t) \leqslant M$$ whenever $$\lvert t \rvert < m$$. Since $$a > 1$$, there exists $$n_0 \in \mathbb{N}$$ (depending on $$x$$) such that $$\left\lvert \dfrac{x}{a^n} \right\rvert < m$$ for all $$n \geqslant n_0$$. For all such $$n$$, (2) yields

$$
g(x) \leqslant \left(\frac{f\!\left(\frac{x}{a^n}\right)}{\left(\frac{x}{a^n}\right)^2 / a}\right)^{2^{-n}} \leqslant \frac{a^{\frac{2n+1}{2^n}}}{\lvert x \rvert^{2^{1-n}}} M^{2^{-n}}. \tag{3}
$$

Since $$\lim_{n \to \infty} \dfrac{2n + 1}{2^n} = 0$$ (for example by L'Hôpital's rule), letting $$n \to \infty$$ in (3) gives $$g(x) \leqslant 1$$, as required.

</details>

<details markdown="1">
<summary>Solution to Problem 4</summary>

1. If $$f'(x) > 0$$ for all $$x \geqslant 0$$, then in particular $$f'(0) > 0$$, so the first condition implies $$f(0) \geqslant 0$$; then $$f$$ is strictly increasing on $$[0, \infty)$$, contradicting $$\lim_{x \to +\infty} f(x) = 0$$. Similarly, $$f'(x) < 0$$ for all $$x \geqslant 0$$ also leads to a contradiction. Hence there exists $$x_1 \geqslant 0$$ such that $$f'(x_1) = 0$$.

Assume inductively that for some $$k \geqslant 1$$ there exist $$0 \leqslant x_1 < x_2 < \cdots < x_k$$ such that $$f^{(n)}(x_n) = 0$$ for all positive integers $$n \leqslant k$$. If $$f^{(k+1)}(x) > 0$$ for all $$x > x_k$$, then $$f^{(k)}$$ is strictly increasing on $$[x_k, \infty)$$, so

$$
f^{(k)}(x) \geqslant f^{(k)}(x_k + 1) > f^{(k)}(x_k) = 0 \qquad \forall x \geqslant x_k + 1.
$$

Integrating both sides of $$f^{(k)}(t) \geqslant f^{(k)}(x_k + 1)$$ from $$x_k + 1$$ to $$x$$ (for $$x \geqslant x_k + 1$$) a total of $$k$$ times yields an inequality of the form

$$
f(x) \geqslant \frac{f^{(k)}(x_k + 1)}{k!} x^k + (\text{a polynomial in } x \text{ of degree less than } k).
$$

Therefore $$\lim_{x \to +\infty} f(x) = +\infty$$, contradicting the second condition. Similarly, if $$f^{(k+1)}(x) < 0$$ for all $$x > x_k$$, then $$\lim_{x \to +\infty} f(x) = -\infty$$, again a contradiction. Hence there exists $$x_{k+1} > x_k$$ with $$f^{(k+1)}(x_{k+1}) = 0$$. By induction, the claim holds.

2. **Yes.** An example of a function $$f$$ satisfying all conditions and not identically zero is $$f(x) = \dfrac{x}{e^x}$$ (we have $$f(0)f'(0) = 0 \geqslant 0$$, and $$\lim_{x \to +\infty} f(x) = 0$$ by L'Hôpital's rule).

</details>

<details markdown="1">
<summary>Solution to Problem 5</summary>

1. By the Fundamental Theorem of Calculus,

$$
f_\alpha'(x) = \frac{\alpha x^{\alpha - 1}}{\ln x^\alpha} - \frac{1}{\ln x} = \frac{x^{\alpha - 1} - 1}{\ln x} \qquad \forall x > 1.
$$

Hence if $$\alpha > 1$$, then $$f_\alpha' > 0$$ and $$f_\alpha$$ is strictly increasing on $$I := (1, \infty)$$; if $$0 < \alpha < 1$$, then $$f_\alpha' < 0$$ and $$f_\alpha$$ is strictly decreasing on $$I$$. In either case, $$f_\alpha$$ is a differentiable (hence continuous) bijection from $$I$$ onto an interval $$I_\alpha \subset \mathbb{R}$$. Its inverse $$g_\alpha := f_\alpha^{-1} : I_\alpha \to I$$ is also differentiable, with $$g_\alpha'(y) = \dfrac{1}{f_\alpha'(x)}$$ for $$y = f_\alpha(x) \in I_\alpha$$, and hence continuous. Thus $$f_\alpha$$ is a homeomorphism.

2. For $$\alpha > 1$$, estimate

$$
f_\alpha(x) \geqslant (x^\alpha - x) \min\!\left\{\frac{1}{\ln t} : x \leqslant t \leqslant x^\alpha\right\} = \frac{x^\alpha - x}{\ln x^\alpha} = \frac{x}{\alpha} \cdot \frac{x^{\alpha - 1} - 1}{\ln x} \xrightarrow[(x \to +\infty)]{} +\infty \tag{1}
$$

(by L'Hôpital's rule).

Substituting $$t = e^u$$ gives $$f_\alpha(x) = \int_{\ln x}^{\alpha \ln x} e^u \dfrac{\mathrm{d}u}{u}$$. For every $$x > 1$$ and $$\ln x < u < \alpha \ln x$$, we have $$x < e^u < x^\alpha$$, so

$$
x \ln \alpha = x \int_{\ln x}^{\alpha \ln x} \frac{\mathrm{d}u}{u} < f_\alpha(x) < x^\alpha \int_{\ln x}^{\alpha \ln x} \frac{\mathrm{d}u}{u} = x^\alpha \ln \alpha \implies \lim_{x \to 1^+} f_\alpha(x) = \ln \alpha. \tag{2}
$$

From (1) and (2), we obtain $$I_\alpha = (\ln \alpha, +\infty)$$.

For $$0 < \alpha < 1$$, we have two methods:

*Method 1:* Similarly, estimate

$$
f_\alpha(x) \leqslant -(x - x^\alpha) \min\!\left\{\frac{1}{\ln t} : x^\alpha \leqslant t \leqslant x\right\} = \frac{x^\alpha - x}{\ln x} = x^\alpha \cdot \frac{1 - x^{1-\alpha}}{\ln x} \xrightarrow[(x \to +\infty)]{} -\infty \tag{3}
$$

(by L'Hôpital's rule).

With the same substitution $$t = e^u$$, for $$x > 1$$ and $$\alpha \ln x < u < \ln x$$ we have $$x^\alpha < e^u < x$$, so

$$
x \ln \alpha = -x \int_{\alpha \ln x}^{\ln x} \frac{\mathrm{d}u}{u} < f_\alpha(x) < -x^\alpha \int_{\alpha \ln x}^{\ln x} \frac{\mathrm{d}u}{u} = x^\alpha \ln \alpha \implies \lim_{x \to 1^+} f_\alpha(x) = \ln \alpha. \tag{4}
$$

From (3) and (4), we obtain $$I_\alpha = (-\infty, \ln \alpha)$$.

*Method 2:* Observe that $$f_\alpha(x) = -f_{1/\alpha}(z)$$ where $$z := x^\alpha$$. Since $$\dfrac{1}{\alpha} > 1$$, $$\lim_{x \to +\infty} z = +\infty$$, and $$z \to 1^+$$ as $$x \to 1^+$$, the previous case immediately yields

$$
\lim_{x \to +\infty} f_\alpha(x) = -\lim_{z \to +\infty} f_{1/\alpha}(z) = -\infty, \qquad \lim_{x \to 1^+} f_\alpha(x) = -\lim_{z \to 1^+} f_{1/\alpha}(z) = -\ln(1/\alpha) = \ln \alpha.
$$

Thus $$I_\alpha = (-\infty, \ln \alpha)$$.

</details>

<p class="mp-credit">Source: Proceedings of the 24th Mathematics Olympiad for University and High School Students, Quy Nhon University, Quy Nhơn, 11–17 April 2016, official exam and solutions, Analysis Division A (Problems 3.1–3.5). English translation.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

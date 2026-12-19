---
layout: page
title: "Chapter 7: Analysis III (Continuous & Differentiable Functions, Limits) — A Brief IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch07-analysis-3/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 7: Analysis III</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 7 &middot; Pages 55–64
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

We continue our treatment of real analysis by shifting our focus away from individual sequences and studying various kinds of functions instead. Many IMC problems deal with continuous functions, differentiable functions, integrals and inequalities; we lay out the most important results here before moving on to another great many exercises.

## 7.1 Continuous functions

The reader should remember the following from their first course on real analysis.

**Proposition 7.1 (Intermediate value theorem).** *Let $$f : U \subset \mathbb{R} \to \mathbb{R}$$ be a continuous function. If $$U$$ is connected, then so is $$f(U)$$.*

**Proposition 7.2 (Weierstraß's Theorem).** *Let $$f : C \to \mathbb{R}$$ be a continuous function where $$C$$ is compact. Then $$f$$ attains both a maximum and a minimum on $$C$$.*

Finally, sometimes one needs a stronger version of continuity to draw the necessary conclusions.

**Definition 7.3.** *We say that a function $$f : \mathbb{R} \to \mathbb{R}$$ is* uniformly continuous *if for all $$\epsilon > 0$$, there exists some $$\delta > 0$$ such that for all $$x, y \in \mathbb{R}$$, we have that*

$$\lvert x - y \rvert < \delta \implies \lvert f(x) - f(y) \rvert < \epsilon.$$

Sometimes, we get uniform continuity for free.

**Proposition 7.4.** *Let $$A, B \subset \mathbb{R}$$ and let $$f : A \to B$$ be a continuous function. Suppose that $$A$$ is compact. Then $$f$$ is uniformly continuous.*

Continuous functions are always integrable, which is a very useful property to keep in mind. However, not every integrable function must necessarily be continuous. We record here a useful result about swapping the order of integration for multivariate functions that is occasionally useful.

**Proposition 7.5 (Fubini).** *Given two intervals $$I, J \subset \mathbb{R}$$ and $$f : I \times J \to \mathbb{R}$$ such that*

$$\int_I \int_J \lvert f(x, y) \rvert \, dy \, dx < \infty,$$

*it is true that*

$$\int_I \int_J f(x, y) \, dy \, dx = \int_J \int_I f(x, y) \, dx \, dy.$$

## 7.2 Differentiable functions

Recall that a function $$f : \mathbb{R} \to \mathbb{R}$$ is called *differentiable* at some $$x \in \mathbb{R}$$ if the limit

$$\lim_{h \to 0} \frac{f(x + h) - f(x)}{h}$$

exists and is finite. Derivatives can be used in myriad ways to analyse real analysis problems. The following lemma should be known from high school.

**Lemma 7.6.** *Let $$f : (a, b) \to \mathbb{R}$$ be a differentiable function. Suppose that $$f$$ attains a local maximum or minimum at some $$x \in (a, b)$$. Then $$f'(x) = 0$$.*

It is very important to remember that the derivative of a continuous function need not be continuous itself. However, it still satisfies a sometimes very useful version of the intermediate value theorem.

**Proposition 7.7 (Darboux's Theorem).** *Let $$A \subset \mathbb{R}$$ be open and let $$f : A \to \mathbb{R}$$ be differentiable on $$A$$. For any interval $$[a, b] \subset A$$ and any $$y \in \mathbb{R}$$ satisfying $$f'(a) < y < f'(b)$$, there must exist some $$x \in (a, b)$$ such that $$f'(x) = y$$.*

**Proposition 7.8 (Rolle's Theorem).** *Let $$f : [a, b] \to \mathbb{R}$$ be a continuous function that is differentiable on $$(a, b)$$. Then there exists some $$c \in (a, b)$$ such that*

$$f'(c) = \frac{f(b) - f(a)}{b - a}.$$

In particular, if $$f(b) = f(a)$$, then we can find some $$c \in (a, b)$$ such that $$f'(c) = 0$$. By choosing a clever function $$f$$ to apply this result to, it can be used to prove the existence of some numbers satisfying rather spectacular equations, a few examples of which can be found in the exercises. Another theorem that can sometimes be used to the same effect is the following.

**Theorem 7.9 (Taylor's Theorem).** *Let $$k \in \mathbb{N}$$ and let $$f : \mathbb{R} \to \mathbb{R}$$ be a function that is $$k + 1$$ times differentiable. For any $$a, x \in \mathbb{R}$$, there exists some $$c$$ in between $$a$$ and $$x$$ such that*

$$f(x) = f(a) + f'(a)(x - a) + \frac{f''(a)}{2!}(x - a)^2 + \dots + \frac{f^{(k)}(a)}{k!}(x - a)^k + \frac{f^{(k+1)}(c)}{(k + 1)!}(x - a)^{k+1}.$$

A useful tool for computing limits is the following.

**Proposition 7.10 (l'Hôpital).** *Let $$f$$ and $$g$$ be differentiable functions on some subset $$S \subset \mathbb{R}$$ such that the limit*

$$L = \lim_{x \to s} \frac{f'(x)}{g'(x)}$$

*exists for some $$s \in \overline{S} \cap \{\pm\infty\}$$ (note: source writes $$s \in S \cap \{\pm\infty\}$$). Then, if either $$\lim_{x \to s} f(x) = \lim_{x \to s} g(x) = 0$$, or alternatively if $$\lim_{x \to s} \lvert g(x) \rvert = \infty$$, then also*

$$\lim_{x \to s} \frac{f(x)}{g(x)} = L.$$

## 7.3 Limits and functions

The following theorem should be familiar.

**Theorem 7.11 (Fundamental Theorem of Calculus).** *Let $$f : [a, b] \to \mathbb{R}$$ be a continuous function. Define the function $$F : [a, b] \to \mathbb{R}$$ by*

$$F(x) = \int_a^x f(t) \, dt.$$

*Then $$F$$ is continuous on $$[a, b]$$ and differentiable on $$(a, b)$$, satisfying $$F'(x) = f(x)$$.*

We note that $$F'$$ and $$f$$ need no longer agree if $$f$$ was not originally assumed to be continuous. However, even in that case, $$F$$ will still be continuous.

Some exercises concern not just limits of sequences, but limits of functions. There are various kinds of convergence that a sequence of functions can satisfy.

**Definition 7.12.** *Let $$A \subset \mathbb{R}$$ and let $$f_n : A \to \mathbb{R}$$ be a function for every $$n \in \mathbb{N}$$. We say that this sequence converges* pointwise *to a function $$f : A \to \mathbb{R}$$ if for each $$x \in A$$, we have*

$$\lim_{n \to \infty} f_n(x) = f(x).$$

*We say that $$(f_n)$$ converges* uniformly *to $$f$$ if for all $$\epsilon > 0$$, there exists some $$N \in \mathbb{N}$$ such that for all $$n \geqslant N$$ and all $$x \in A$$, it holds that $$\lvert f_n(x) - f(x) \rvert < \epsilon$$.*

The following proposition shows why the notion of uniform convergence is useful and often preferred over pointwise convergence.

**Proposition 7.13.** *Let $$(f_n)$$ be a sequence of functions $$A \to \mathbb{R}$$ for some subset $$A \subset \mathbb{R}$$. If all functions $$f_n$$ are continuous and the sequence $$(f_n)$$ converges uniformly to a function $$f : A \to \mathbb{R}$$, then $$f$$ must also be continuous.*

It is important to not think of continuous functions as prettier than they are. There are some very exotic and nasty examples of continuous functions, like the "Devil's Staircase". For more such examples, we refer to *Counterexamples in Analysis* by B. R. Gelbaum and J. M. H. Olmsted. Finally, we have the following.

**Theorem 7.14 (Dominated Convergence).** *Let functions $$f_n(x)$$ for $$n \geqslant 1$$ and $$g(x)$$ be given on $$[a, b]$$ such that $$\lvert f_n(x) \rvert \leqslant g(x)$$ for all $$n$$ and all $$x \in [a, b]$$. Suppose that*

$$\int_a^b g(x) \, dx < \infty$$

*and that the pointwise limit $$\lim_{n \to \infty} f_n(x)$$ exists for every $$x \in [a, b]$$. Then*

$$\lim_{n \to \infty} \int_a^b f_n(x) \, dx = \int_a^b \lim_{n \to \infty} f_n(x) \, dx.$$

---

## 7.4 Examples

**Example 7.15.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a continuous function with the property that $$f(f(x)) = x$$ for some $$x \in \mathbb{R}$$. Prove that $$f(y) = y$$ for some $$y \in \mathbb{R}$$.

*Solution.* Suppose the contrary, so $$f(y) \neq y$$ for all $$y \in \mathbb{R}$$. Because $$f$$ is continuous, this means that either $$f(y) > y$$ for all $$y \in \mathbb{R}$$, or $$f(y) < y$$ for all $$y \in \mathbb{R}$$. In the former case, one deduces that also $$x = f(f(x)) > f(x) > x$$; a contradiction. In the latter case, we similarly obtain a contradiction. $$\triangle$$

**Example 7.16.** Let $$f : [0, 1] \to \mathbb{R}$$ be a continuous function that is differentiable on $$(0, 1)$$, satisfying $$f(0) = 0 = f(1)$$. Prove that for any $$\alpha \in \mathbb{R}$$, there exists some $$c \in (0, 1)$$ such that

$$f'(c) + \alpha f(c) = 0.$$

*Solution.* Let $$g(x) = e^{\alpha x} f(x)$$. Then we also have $$g(0) = 0 = g(1)$$, so we may apply Rolle's theorem to $$g$$ to find that for some $$c \in (0, 1)$$, it must hold that

$$g'(c) = 0 \iff e^{\alpha c} f'(c) + \alpha e^{\alpha c} f(c) = 0 \iff f'(c) + \alpha f(c) = 0;$$

this immediately completes the proof. $$\triangle$$

---

## 7.5 Exercises

**Problem 7.1.** Prove that any continuous function $$f : [0, 1] \to \mathbb{R}$$ with at least one zero must have a smallest and a biggest zero.

**Problem 7.2.** Let $$a < b$$ be real numbers and consider a continuous function $$f : [a, b] \to [a, b]$$. Show that there exists some $$c \in [a, b]$$ such that $$f(c) = c$$.

**Problem 7.3.** Let $$a_0, \dots, a_n$$ be real numbers satisfying the equation

$$\frac{a_0}{1} + \frac{a_1}{2} + \dots + \frac{a_n}{n + 1} = 0.$$

Show that the polynomial $$p(x) = a_n x^n + \dots + a_1 x + a_0$$ must have a real root.

**Problem 7.4.** Find two non-constant continuously differentiable functions $$f, g : [-1, 1] \to \mathbb{R}$$ satisfying $$(f + g)^2 = f^2 + g^2$$. Show that two such functions also satisfy $$(f \cdot g)' = f' \cdot g'$$. Can you find functions further satisfying

$$\int_0^x f(t) \, dt \cdot \int_0^x g(t) \, dt = \int_0^x f(t)g(t) \, dt \qquad \text{for all } x \in [0, 1]?$$

**Problem 7.5.** Let $$f : [0, 1] \to \mathbb{R}$$ be a continuous function that is differentiable on $$(0, 1)$$, satisfying $$f(0) = 0 = f(1)$$. Prove that for any $$\alpha \in \mathbb{R}$$, there exists some $$c \in (0, 1)$$ such that

$$f'(c) + \alpha f(c)\tan(c) = 0.$$

**Problem 7.6.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a differentiable function. Prove that for some $$x \in \mathbb{R} \setminus \{0, 1\}$$, it holds that

$$f'(x) = \left(\frac{2}{1 - x} - \frac{2}{x}\right) f(x).$$

**Problem 7.7.** Let $$f : [0, 1] \to [0, 1]$$ be a continuous function such that $$f(f(f(x))) = x$$ for all $$x \in [0, 1]$$. Prove that $$f(x) = x$$ for all $$x \in [0, 1]$$.

**Problem 7.8.** Let $$f : [0, 1] \to [0, 1]$$ be a differentiable function such that $$\lvert f'(x) \rvert \neq 1$$ for all $$x \in [0, 1]$$. Prove that there exist unique $$\alpha, \beta \in [0, 1]$$ such that $$f(\alpha) = \alpha$$ and $$f(\beta) = 1 - \beta$$.

**Problem 7.9.** Let $$f : [0, 1] \to \mathbb{R}$$ be a continuous function with $$f(0) = f(1)$$. Show that for every $$n \in \mathbb{N}$$, there exists some $$x \in [0, 1 - 1/n]$$ such that $$f(x) = f(x + 1/n)$$.

**Problem 7.10.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a function with the properties that

$$\lim_{x \to \infty} f(x) = \lim_{x \to \infty} f'(x) = 0 \qquad \text{and} \qquad \lim_{x \to \infty} \frac{f''(x)}{f'(x)} = 2.$$

Determine $$\lim_{x \to \infty} f'(x)/f(x)$$.

**Problem 7.11.** Let $$f(x) = e^{x^2}$$. Find an interval $$(a, b)$$ and a function $$g : (a, b) \to \mathbb{R}$$ such that $$(f \cdot g)' = f' \cdot g'$$ on $$(a, b)$$.

**Problem 7.12.** Let $$f : (a, b) \to \mathbb{R}$$ be a bounded convex function, i.e. for any $$x, y \in (a, b)$$, it holds that

$$f\left(\frac{x + y}{2}\right) \leqslant \frac{f(x) + f(y)}{2}.$$

Show that $$f$$ is continuous.

**Problem 7.13.** Let $$\alpha > 0$$ and let $$f : [0, 1] \to \mathbb{R}$$ be a differentiable function with the properties that $$f(0) = 0$$ and $$f(x) > 0$$ for all $$x > 0$$. Show that for some $$c > 0$$, it holds that

$$\alpha \frac{f'(c)}{f(c)} = \frac{f'(1 - c)}{f(1 - c)}.$$

**Problem 7.14.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a three times continuously differentiable function. Prove that for some $$a \in \mathbb{R}$$,

$$f(a) \cdot f'(a) \cdot f''(a) \cdot f'''(a) \geqslant 0.$$

**Problem 7.15.** Let $$f : [-1, 1] \to \mathbb{R}$$ be a twice differentiable function with $$f(-1) = f(0) = f(1)$$. Prove that for some $$x \in (-1, 1)$$, it holds that $$f''(x) = f'(x)^2$$.

**Problem 7.16.** For which $$\alpha \in \mathbb{R}$$ can we find some continuous function $$f : \mathbb{R} \to \mathbb{R}$$ such that $$f(f(x)) = \alpha x^9$$?

**Problem 7.17.** Let $$f, g : \mathbb{R} \to \mathbb{R}$$ be non-constant differentiable functions satisfying for any $$x, y \in \mathbb{R}$$ the equations

$$f(x + y) = f(x)f(y) - g(x)g(y) \qquad \text{and} \qquad g(x + y) = f(x)g(y) + g(x)f(y).$$

If $$f'(0) = 0$$, show that $$f(x)^2 + g(x)^2 = 1$$ for all $$x \in \mathbb{R}$$.

**Problem 7.18.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a continuous function such that for any integer $$k \geqslant 1$$, it holds that

$$\int_0^k f(x)^2 \, dx = \int_0^k f(x)f(k - x) \, dx.$$

Prove that $$f(2023) = f(2024)$$.

**Problem 7.19.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a continuous function. We define $$g : \mathbb{R} \to \mathbb{R}$$ by

$$g(x) = f(x) \int_0^x f(t) \, dt.$$

Suppose that $$g$$ is non-decreasing. Prove that $$f = 0$$.

**Problem 7.20. (∗)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a twice differentiable function satisfying

$$f(x) + f''(x) = -xg(x)f'(x)$$

for some function $$g : \mathbb{R} \to \mathbb{R}$$ satisfying $$g(x) \geqslant 0$$ for all $$x \in \mathbb{R}$$. Prove that $$\lvert f(x) \rvert$$ is bounded.

**Problem 7.21. (∗)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a three-times differentiable function with at least five zeroes. Prove that $$f + 6f' + 12f'' + 8f'''$$ has at least two zeroes.

**Problem 7.22. (∗)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a three times continuously differentiable function satisfying that all of $$f, f', f''$$ and $$f'''$$ are positive on all of $$\mathbb{R}$$. Suppose further that $$f'''(x) \leqslant f(x)$$ for all $$x \in \mathbb{R}$$. Prove that $$f'(x) < 2f(x)$$ for all $$x \in \mathbb{R}$$.

---

## 7.6 IMC Problems

**Problem 7.23. (1994)** Let $$b > 0$$ and let $$f : [0, b] \to \mathbb{R}$$ be continuous. If $$g : \mathbb{R} \to \mathbb{R}$$ is a periodic function with period $$b$$, prove that

$$\lim_{n \to \infty} \int_0^b f(x)g(nx) \, dx = \frac{1}{b} \int_0^b f(x) \, dx \cdot \int_0^b g(x) \, dx.$$

**Problem 7.24. (1994)(∗)** Let $$N > 0$$ and let $$f : [0, N] \to \mathbb{R}$$ be a twice continuously differentiable function with the property that $$\lvert f'(x) \rvert < 1$$ and $$f''(x) > 0$$ for all $$x \in [0, N]$$. Suppose that $$0 \leqslant m_0 < m_1 < \dots < m_k \leqslant N$$ are integers such that $$n_i = f(m_i)$$ are also integers. Denote $$b_i = n_i - n_{i-1}$$ and $$a_i = m_i - m_{i-1}$$. Prove that

$$-1 < \frac{b_1}{a_1} < \dots < \frac{b_k}{a_k} < 1.$$

Also prove that for every $$A > 1$$, there are no more than $$N/A$$ indices $$j \in \{0, \dots, k\}$$ such that $$a_j > A$$. Conclude that $$k \leqslant 3N^{2/3}$$.

**Problem 7.25. (1994)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a smooth function and let $$a, b \in \mathbb{R}$$ be such that

$$\log\left(\frac{f(b) + f'(b) + \dots + f^{(n)}(b)}{f(a) + f'(a) + \dots + f^{(n)}(a)}\right) = b - a.$$

Show that for some $$c \in (a, b)$$, it holds that $$f^{(n+1)}(c) = f(c)$$.

**Problem 7.26. (1995)** Let $$f : (0, \infty) \to \mathbb{R}$$ be twice continuously differentiable. Suppose that $$\lim_{x \to 0} f'(x) = -\infty$$ and $$\lim_{x \to 0} f''(x) = \infty$$. Show that $$\lim_{x \to 0} f(x)/f'(x) = 0$$.

**Problem 7.27. (1995)** Let $$F : (1, \infty) \to \mathbb{R}$$ be the function defined by

$$F(x) = \int_x^{x^2} \frac{dt}{\log(t)}.$$

Show that $$F$$ is injective and determine its range.

**Problem 7.28. (1995)** Prove that every function of the form

$$f(x) = \frac{a_0}{2} + \cos(x) + \sum_{n=2}^{N} a_n \cos(nx)$$

with $$\lvert a_0 \rvert < 1$$ has positive as well as negative values in $$[0, 2\pi)$$.

**Problem 7.29. (1995)** Suppose that we are given an infinite sequence of continuous functions $$f_n : [0, 1] \to \mathbb{R}$$ for each $$n \geqslant 1$$ such that

$$\int_0^1 f_m(x)f_n(x) \, dx = \begin{cases} 1 & \text{if } m = n; \\ 0 & \text{otherwise.} \end{cases}$$

Suppose further that

$$\sup\{\lvert f_n(x) \rvert : x \in [0, 1], \, n \in \mathbb{N}\} < \infty.$$

Show that $$\lim_{k \to \infty} f_k(x)$$ does not exist for all $$x \in [0, 1]$$.

**Problem 7.30. (1996)** Let $$f : [0, 1] \to [0, 1]$$ be a continuous function. Consider any sequence given by $$x_{n+1} = f(x_n)$$. Show that $$(x_n)$$ converges if and only if $$\lim_{n \to \infty} (x_{n+1} - x_n) = 0$$.

**Problem 7.31. (1997)** Let $$f$$ be a three times continuously differentiable function with the property that $$f(0) = f'(0) = 0 < f''(0)$$. Define

$$g(x) = \frac{d}{dx}\left(\frac{\sqrt{f(x)}}{f'(x)}\right)$$

for $$x \neq 0$$ and $$g(0) = 0$$. Show that $$g$$ is bounded in a neighbourhood of $$0$$. Does this conclusion still follow if $$f$$ is only twice continuously differentiable?

**Problem 7.32. (1998)** Let $$f : [0, 1] \to \mathbb{R}$$ be given by $$f(x) = 2x(1 - x)$$. Denote $$f_n = f \circ \dots \circ f$$ for the $$n$$-fold composition of $$f$$. Determine

$$\int_0^1 f_n(x) \, dx.$$

Does this sequence converge?

**Problem 7.33. (1998)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a twice differentiable function satisfying $$f(0) = 2$$, $$f'(0) = -2$$ and $$f(1) = 1$$. Prove that there exists some $$c \in (0, 1)$$ such that

$$f(c) \cdot f'(c) + f''(c) = 0.$$

**Problem 7.34. (1998)** Let $$c \in (0, 1)$$ and define

$$f(x) = \begin{cases} x/c & \text{if } x \in [0, c]; \\ (1 - x)/(1 - c) & \text{if } x \in [c, 1]. \end{cases}$$

Show that the equation $$f^n(x) = x$$ only has finitely many solutions for every $$n \geqslant 1$$, where $$f^n$$ denotes the $$n$$-fold composition of $$f$$ with itself. Show also that for every $$n$$, there are solutions to $$f^n(x) = x$$ for which this $$n$$ is minimal.

**Problem 7.35. (1998)(∗)** Let $$f : (0, 1) \to [0, \infty)$$ be a function that is non-zero only on the distinct points $$a_1, a_2, \dots$$. Suppose that

$$\sum_{n=1}^{\infty} f(a_n) < \infty.$$

Prove that $$f$$ is differentiable at at least one $$x \in (0, 1)$$.

**Problem 7.36. (2000)** Let $$f : [0, 1] \to [0, 1]$$ be a strictly increasing function. Show that for some $$x \in [0, 1]$$, it holds that $$f(x) = x$$. What if $$f$$ is strictly decreasing?

**Problem 7.37. (2002)** Let $$f : [a, b] \to [a, b]$$ be a continuous function and let $$p \in [a, b]$$. Define the sequence $$(p_n)$$ by $$p_0 = p$$ and $$p_{n+1} = f(p_n)$$ for all $$n \geqslant 0$$. Suppose that the set $$T_p = \{p_n \mid n \in \mathbb{N}\}$$ is closed. Prove that $$T_p$$ is finite.

**Problem 7.38. (2003)(∗)** Let $$g : [0, 1] \to \mathbb{R}$$ be a function and define the sequence of functions $$f_n : (0, 1] \to \mathbb{R}$$ by setting $$f_0(x) = g(x)$$ and

$$f_{n+1}(x) = \frac{1}{x} \int_0^x f_n(t) \, dt$$

for all $$x \in (0, 1]$$ and $$n \geqslant 0$$. Determine $$\lim_{n \to \infty} f_n(x)$$ for every $$x \in (0, 1]$$.

**Problem 7.39. (2004)** Let $$f, g : [a, b] \to [0, \infty)$$ be continuous and non-decreasing functions such that for each $$x \in [a, b]$$, we have

$$\int_a^x \sqrt{f(t)} \, dt \leqslant \int_a^x \sqrt{g(t)} \, dt,$$

with equality for $$x = b$$. Prove that

$$\int_a^b \sqrt{1 + f(t)} \, dt \geqslant \int_a^b \sqrt{1 + g(t)} \, dt.$$

**Problem 7.40. (2005)** Let $$f(x) = x^2 + bx + c$$ where $$b, c \in \mathbb{R}$$. Now define the possibly empty set $$M = \{x \in \mathbb{R} : \lvert f(x) \rvert < 1\}$$. Clearly $$M$$ is the union of disjoint open intervals. Let $$\lvert M \rvert$$ denote the sum of their lengths. Prove that $$\lvert M \rvert \leqslant 2\sqrt{2}$$.

**Problem 7.41. (2005)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a three times differentiable function. Prove that for some $$c \in (-1, 1)$$, it holds that

$$f'''(c) = 3f(1) - 3f(-1) - 6f'(0).$$

**Problem 7.42. (2006)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a surjective monotonous function. Show that $$f$$ must be continuous.

**Problem 7.43. (2006)** Determine all functions $$f : \mathbb{R} \to \mathbb{R}$$ such that for any real numbers $$a < b$$, the image $$f([a, b])$$ is a closed interval of length $$b - a$$.

**Problem 7.44. (2007)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a continuous function with the property that for every $$c > 0$$, the graph of $$f$$ can be transformed into the graph of $$c \cdot f$$ by translating and rotating. Does this imply that $$f(x) = ax + b$$ for some $$a, b \in \mathbb{R}$$?

**Problem 7.45. (2007)** Let $$C \subset \mathbb{R}$$ be a compact set and let $$f : C \to C$$ be a non-decreasing continuous function. Show that for some $$p \in C$$ it holds that $$f(p) = p$$.

**Problem 7.46. (2008)** Determine all continuous functions $$f : \mathbb{R} \to \mathbb{R}$$ with the property that

$$x - y \in \mathbb{Q} \implies f(x) - f(y) \in \mathbb{Q}.$$

**Problem 7.47. (2009)** Let $$f, g : \mathbb{R} \to \mathbb{R}$$ be two functions with the property that $$f(r) \leqslant g(r)$$ for all $$r \in \mathbb{Q}$$. If $$f$$ and $$g$$ are non-decreasing, does this imply that $$f(x) \leqslant g(x)$$ for all $$x \in \mathbb{R}$$? What if $$f$$ and $$g$$ are both continuous?

**Problem 7.48. (2011)** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a continuous function. We say some $$x \in \mathbb{R}$$ is a *shadow-point* of $$f$$ if for some $$y > x$$ it holds that $$f(y) > f(x)$$. Let $$a < b$$ now be two real numbers that are not shadow-points of $$f$$, with the property that all points in $$(a, b)$$ are shadow-points of $$f$$. Show that $$f(x) \leqslant f(b)$$ for all $$x \in (a, b)$$ and that $$f(a) = f(b)$$.

**Problem 7.49. (2015)** Compute

$$\lim_{A \to \infty} \frac{1}{A} \int_1^A A^{1/x} \, dx.$$

**Problem 7.50. (2016)** Let $$f : [a, b] \to \mathbb{R}$$ be a continuous function that is differentiable on $$(a, b)$$. Suppose that $$f$$ has infinitely many zeroes, but that there is no $$x \in (a, b)$$ such that $$f(x) = f'(x) = 0$$. Prove that $$f(a)f(b) = 0$$ and give an example of such a function on $$[0, 1]$$.

**Problem 7.51. (2017)** Let $$f : [0, \infty) \to \mathbb{R}$$ be a continuous function satisfying the property that $$\lim_{x \to \infty} f(x) = L$$ exists. Prove that

$$\lim_{n \to \infty} \int_0^1 f(nx) \, dx = L.$$

**Problem 7.52. (2017)(∗)** Define the sequence $$f_1, f_2, \dots : [0, 1] \to \mathbb{R}$$ of continuously differentiable functions by

$$f_1 = 1, \qquad f'_{n+1} = f_n f_{n+1} \text{ on } (0, 1) \qquad \text{and} \qquad f_{n+1}(0) = 1.$$

Show that $$\lim_{n \to \infty} f_n(x)$$ exists for every $$x \in [0, 1)$$ and determine the limit function.

**Problem 7.53. (2019)** Let $$f, g : \mathbb{R} \to \mathbb{R}$$ be continuous functions such that $$g$$ is differentiable. Suppose that

$$\big(f(0) - g'(0)\big)\big(g'(1) - f(1)\big) > 0.$$

Show that there exists some $$c \in (0, 1)$$ such that $$f(c) = g'(c)$$.

**Problem 7.54. (2023)** Let $$V$$ be the set of all continuous functions $$f : [0, 1] \to \mathbb{R}$$, differentiable on $$(0, 1)$$, with the property that $$f(0) = 0$$ and $$f(1) = 1$$. Determine all $$\alpha \in \mathbb{R}$$ such that for every $$f \in V$$, there exists some $$\xi \in (0, 1)$$ such that $$f(\xi) + \alpha = f'(\xi)$$.

</article>

---
layout: page
title: "Chapter 10: Analysis IV — IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch10-analysis-4/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 10: Analysis IV</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 10 &middot; Pages 77–86
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

We conclude our discussions about analysis with some more advanced concepts involving functions, including clever substitutions, functional equations and inequalities.

## 10.1 Goniometric functions

Goniometric functions, those derived from $$\sin$$ and $$\cos$$, are more arithmetic than one would guess at first sight. In the previous section we already saw their definitions in terms of power series expansions. Using complex numbers, they are much more easily defined;

$$\sin(x) = \frac{e^{ix} - e^{-ix}}{2i} \quad \text{and} \quad \cos(x) = \frac{e^{ix} + e^{-ix}}{2}.$$

Sometimes, their real analogs pop up, the hyperbolic functions, which are given by

$$\sinh(x) = \frac{e^x - e^{-x}}{2} \qquad \cosh(x) = \frac{e^x + e^{-x}}{2}.$$

Most effective are applications of goniometric functions when recognising their particular formulas, of which we list a few here:

$$\begin{aligned}
\sin(x)^2 + \cos(x)^2 &= 1; \\
\sin(x \pm y) &= \sin(x)\cos(y) \pm \cos(x)\sin(y); \\
\cos(x \pm y) &= \cos(x)\cos(y) \mp \sin(x)\sin(y); \\
\tan(x \pm y) &= \frac{\tan(x) \pm \tan(y)}{1 \mp \tan(x)\tan(y)}; \\
\sin(2x) &= 2\sin(x)\cos(x); \\
\cos(2x) &= 2\cos(x)^2 - 1; \\
\tan(2x) &= \frac{2\tan(x)}{1 - \tan(x)^2}; \\
\sin(x) + \sin(y) &= 2\sin\frac{x+y}{2}\cos\frac{x-y}{2}; \\
\sin(x) - \sin(y) &= 2\cos\frac{x+y}{2}\sin\frac{x-y}{2}; \\
\cos(x) + \cos(y) &= 2\cos\frac{x+y}{2}\cos\frac{x-y}{2}; \\
\cos(x) - \cos(y) &= -2\sin\frac{x+y}{2}\sin\frac{x-y}{2}.
\end{aligned}$$

It can be difficult to spot when a clever goniometric substitution is the right way to move forward, but for example, expressions like $$2x^2 - 1$$ can hint at the involvement of a cosine. Similarly, the sudden appearance of a $$\pi$$ usually hints at some underlying goniometric structure waiting to be uncovered and exploited.

## 10.2 Functional equations

Functional equations are quite a classical topic, even for high school olympiads, asking to determine all functions satisfying a certain set of conditions. The following functional equation in particular is very famous.

**Proposition 10.1.** *(Cauchy's Equation)* *Let $$f : \mathbb{Q} \to \mathbb{R}$$ be a function satisfying the equation $$f(x + y) = f(x) + f(y)$$ for all $$x, y \in \mathbb{Q}$$. Then $$f(x) = cx$$ for some $$c \in \mathbb{R}$$.*

It is to be stressed that using the axiom of choice, one can construct very nasty and discontinuous solutions to this equation for general functions $$f : \mathbb{R} \to \mathbb{R}$$, but on $$\mathbb{Q}$$, everything works nicely. Combined with a continuity condition, the same condition follows on all of $$\mathbb{R}$$ too.

A common technique for solving functional equations is repeatedly substituting expressions into themselves. If you can spot an expression $$g(x)$$ in your functional equation involving the mystery function $$f$$ that has the property that $$g(g(\dots(g(x))\dots)) = x$$, one often deduces interesting information. Common examples are

$$g(x) = 1 - x \quad \text{with} \quad g(g(x)) = x, \quad \text{and} \quad g(x) = \frac{1}{1 - x}, \quad \text{with} \quad g(g(g(x))) = x.$$

At the IMC, contrary to on the high school olympiads, functional equations are often paired with derivatives or integrals to create some interesting differential equations. It is important to remember the solutions to some of the most basic ones you can encounter, like

$$f(x) = \alpha \cdot f'(x) \implies f(x) = c \cdot e^{\alpha x}.$$

It is also imperative to remember that

$$\frac{d}{dx} \log(f(x)) = \frac{f'(x)}{f(x)}.$$

Further tips for solving functional equations is trying to prove that $$f$$ is surjective or injective, as this sometimes allows you to cancel $$f$$'s from your expressions. If you encounter the expression $$f(f(x))$$, it might give you additional information to consider $$f(f(f(x)))$$ in two different ways. It can also sometimes be useful to determine the set of $$x$$ for which $$f(x) = x$$. Never forget to apply induction in case you have some additive condition on the argument of your function; sometimes this can be used in combination with continuity in powerful ways. If your functional equation displays some symmetry, it is often a good idea to exploit that. Finally, the single most important thing to do when faced with a functional equation is to try plugging in some explicit values of the variables in your expressions; substituting $$x = 0$$ or $$x = y$$ can often reveal some powerful equations hiding in the mess of the full condition.

## 10.3 Inequalities

One of the easiest inequalities about functions comes from analysing its derivative.

**Proposition 10.2.** *Let $$f : [a, b] \to \mathbb{R}$$ be a continuous function that is continuously differentiable on $$(a, b)$$. Suppose that $$f'(x) \geqslant 0$$ for all $$x \in (a, b)$$. Then $$f(b) \geqslant f(a)$$ with equality if and only if $$f' = 0$$.*

However, there are also more profound inequalities about functions, of which the following is quite well known.

**Theorem 10.3.** *(Jensen's Inequality)* *Let $$f : [a, b] \to \mathbb{R}$$ be a continuous function that is twice differentiable on $$(a, b)$$. Suppose that $$f''(x) \geqslant 0$$ for all $$x \in (a, b)$$. Let $$x_1, \dots, x_n \in [a, b]$$ be arbitrary and let $$\lambda_1, \dots, \lambda_n \geqslant 0$$ satisfy $$\lambda_1 + \dots + \lambda_n = 1$$. Then*

$$f(\lambda_1 x_1 + \dots + \lambda_n x_n) \leqslant \lambda_1 f(x_1) + \dots + \lambda_n f(x_n).$$

*In particular, it holds that*

$$f\!\left(\frac{x_1 + \dots + x_n}{n}\right) \leqslant \frac{f(x_1) + \dots + f(x_n)}{n}.$$

*This implies the following continuous version:*

$$\text{if } \int_C \lambda(x)\,dx = 1, \quad \text{then} \quad f\!\left(\int_C x\lambda(x)\,dx\right) \leqslant \int_C f(x)\lambda(x)\,dx.$$

There is a continuous analogon of the generalised inequality about arithmetic means.

**Theorem 10.4.** *Let $$p \geqslant q$$ and let $$f$$ be integrable on a measureable set $$C \subset \mathbb{R}$$. Then*

$$\left(\int_C \lvert f(x) \rvert^p\,dx\right)^{1/p} \geqslant \left(\int_C \lvert f(x) \rvert^q\,dx\right)^{1/q},$$

*with equality only when $$p = q$$ or $$f$$ is constant.*

The following is another restatement of the Cauchy-Schwarz inequality.

**Corollary 10.5.** *Let $$f, g$$ be integrable functions on a measureable set $$C \subset \mathbb{R}$$. Then*

$$\left(\int_C f(x)g(x)\,dx\right)^2 \leqslant \left(\int_C \lvert f(x) \rvert^2\,dx\right)\left(\int_C \lvert g(x) \rvert^2\,dx\right).$$

Finally, Hölder's inequality combines the above two.

**Theorem 10.6.** *(Hölder's inequality)* *Let $$p, q \geqslant 1$$ satisfy $$1/p + 1/q = 1$$. Then for any two integrable functions on some measureable subset $$C \subset \mathbb{R}$$, it holds that*

$$\int_C \lvert f(x)g(x) \rvert\,dx \leqslant \left(\int_C \lvert f(x) \rvert^p\,dx\right)^{1/p} \left(\int_C \lvert g(x) \rvert^q\,dx\right)^{1/q}.$$

*Equality holds only when $$\lvert f \rvert^p$$ and $$\lvert g \rvert^q$$ agree up to a fixed scalar.*

## 10.4 Examples

**Example 10.7.** *(IMC 2022)* Let $$f : [0, 1] \to (0, \infty)$$ be an integrable function with the property that $$f(x) \cdot f(1 - x) = 1$$ for all $$x \in [0, 1]$$. Prove that

$$\int_0^1 f(x)\,dx \geqslant 1.$$

**Solution:** We deduce the inequalities

$$\left(\sqrt{f(x)} - \sqrt{f(1 - x)}\right)^2 \geqslant 0 \implies f(x) + f(1 - x) \geqslant 2\sqrt{f(x)f(1 - x)} = 2.$$

By symmetry, we have that

$$\int_0^1 f(x)\,dx = \int_0^1 f(1 - x)\,dx.$$

As such, we find that

$$\int_0^1 f(x)\,dx = \int_0^1 \frac{f(x) + f(1 - x)}{2}\,dx \geqslant \int_0^1 1\,dx = 1,$$

completing the proof. $$\triangle$$

**Example 10.8.** Find all continuous functions $$f : \mathbb{R} \to \mathbb{R}$$ with

$$f(0) = 1 \quad \text{and} \quad f(2x) - f(x) = x$$

for all $$x \in \mathbb{R}$$.

**Solution:** We rewrite the given equation to $$f(x/2) = f(x) - x/2$$ for all $$x \in \mathbb{R}$$. We may then iterate this to find that

$$\begin{aligned}
f(x/4) &= f(x/2) - x/4 = f(x) - x/2 - x/4; \\
f(x/8) &= f(x) - x/2 - x/4 - x/8; \\
&\dots \\
f(x/2^n) &= f(x) - \sum_{k=1}^n \frac{x}{2^k} = f(x) - \frac{2^n - 1}{2^n}x.
\end{aligned}$$

If we now let $$n \to \infty$$, using the supposed continuity of $$f$$, we obtain that

$$1 = f(0) = f(x) - x.$$

As such, $$f(x) = x + 1$$ for all $$x \in \mathbb{R}$$. $$\triangle$$

## 10.5 Exercises

**Problem 10.1.** *Find all functions $$f : \mathbb{R} \to \mathbb{R}$$ with*

$$f(x) + xf(1 - x) = 1 + x \quad \text{for all } x \in \mathbb{R}.$$

**Problem 10.2.** *Find all functions $$f : \mathbb{R} \to \mathbb{R}$$ satisfying*

$$f(x) = 1 + \int_0^x f(t)\,dt.$$

**Problem 10.3.** *Determine all functions $$f : \mathbb{Z} \to \mathbb{Z}$$ satisfying $$f(1) = 3$$ and*

$$f(x + y) = f(x) + f(y) + 1 \quad \text{for all } x, y \in \mathbb{Z}.$$

**Problem 10.4.** *Determine all increasing and strongly multiplicative (i.e. $$f(mn) = f(m)f(n)$$ for all $$m$$ and $$n$$) functions $$f : \mathbb{N} \to \mathbb{N}$$ satisfying $$f(2) = 2$$.*

**Problem 10.5.** *A continuous function $$f : \mathbb{R} \to \mathbb{R}$$ satisfies that $$f(x) = f(x^2)$$ for all $$x \in \mathbb{R}$$. Prove that $$f$$ is constant.*

**Problem 10.6.** *Find all functions $$f : \mathbb{R} \to \mathbb{R}$$ that are continuous at $$0$$, satisfying*

$$f(x) = f\!\left(\frac{x}{1 - x}\right) \quad \text{for all } x \neq 1.$$

**Problem 10.7.** *Find all functions $$f : \mathbb{Z} \to \mathbb{Z}$$ with $$f(0) = 1$$ satisfying*

$$f(f(n)) = n \quad \text{and} \quad f(f(n + 2) + 2) = n \quad \text{for all } n \in \mathbb{Z}.$$

**Problem 10.8.** *Determine all continuous functions $$f : \mathbb{R} \setminus \{0, 1\} \to \mathbb{R}$$ such that for all $$x \in \mathbb{R} \setminus \{0, 1\}$$, it holds that*

$$f(x) + f\!\left(\frac{x - 1}{x}\right) = x + 1.$$

**Problem 10.9.** *Determine all functions $$f : \mathbb{R} \to \mathbb{R}$$ satisfying*

$$f(x)f(y) = f(x) + yf(x) \quad \text{for all } x, y \in \mathbb{R}.$$

**Problem 10.10.** *Consider a continuous function $$f : \mathbb{R} \to \mathbb{R}$$ satisfying the property that*

$$f(2x^2 - 1) = 2xf(x) \quad \text{for all } x \in [0, 1].$$

*Show that $$f = 0$$ on $$[-1, 1]$$.*

**Problem 10.11.** *Determine all continuously differentiable functions $$f : \mathbb{R} \to \mathbb{R}$$ satisfying for all $$x \in \mathbb{R}$$ the equation*

$$f(x)^2 = \int_0^x f(t)^2 + f'(t)^2\,dt + 2023.$$

**Problem 10.12.** *Determine all functions $$f : \mathbb{R} \to \mathbb{R}$$ satisfying for all $$x, y \in \mathbb{R}$$ the equation*

$$f(x^2 - y^2) = (x - y)(f(x) + f(y)).$$

**Problem 10.13.** *Consider a continuous function $$f : \mathbb{R} \to \mathbb{R}$$ satisfying*

$$f(2x - f(x)) = x \quad \text{for all } x \in \mathbb{R}.$$

*Suppose that $$f(\alpha) = \alpha$$ for some $$\alpha \in \mathbb{R}$$. Show that then $$f(x) = x$$ for all $$x \in \mathbb{R}$$. Does this conclusion still hold if such an $$\alpha$$ need not necessarily exist?*

**Problem 10.14.** *Let $$c > 0$$. Determine all continuous functions $$f : \mathbb{R} \to \mathbb{R}$$ with the property that*

$$f(x) = f(x^2 + c) \quad \text{for all } x \in \mathbb{R}.$$

**Problem 10.15.** *Determine all $$\alpha > 0$$ with the property that for all differentiable functions $$f : \mathbb{R} \to \mathbb{R}_{>0}$$ such that $$f'(x) > f(x)$$ for all $$x \in \mathbb{R}$$, there exists some $$N \in \mathbb{R}$$ such that $$f(x) > e^{\alpha x}$$ for all $$x > N$$.*

**Problem 10.16.** *Let $$a, b \in (0, 1/2)$$ and let $$g$$ be a continuous function satisfying the property that*

$$g(g(x)) = ag(x) + bx \quad \text{for all } x \in \mathbb{R}.$$

*Prove that $$g(x) = cx$$ for some $$c \in \mathbb{R}$$.*

**Problem 10.17.** *Prove that there exists no function $$f : \mathbb{R} \to \mathbb{R}$$ satisfying*

$$f(f(x) + y) = f(x) + 3x + yf(y) \quad \text{for all } x, y \in \mathbb{R}.$$

**Problem 10.18.** *Determine all differentiable functions $$f : (0, \infty) \to (0, \infty)$$ for which there exists some $$a \in \mathbb{R}$$ such that*

$$f'(a/x) = x/f(x) \quad \text{for all } x > 0.$$

**Problem 10.19.** *Determine all functions $$f : \mathbb{R} \setminus \{0\} \to \mathbb{R} \setminus \{0\}$$ satisfying*

$$xf(x^2 f(y)) = yf(x) \quad \text{for all } x, y \in \mathbb{R}.$$

**Problem 10.20.** *Determine all twice differentiable functions $$f : \mathbb{R} \to \mathbb{R}$$ with $$f'(x)f''(x) = 0$$ for all $$x \in \mathbb{R}$$.*

**Problem 10.21.** *Determine all continuous functions $$f : \mathbb{R} \to \mathbb{R}$$ satisfying*

$$f(x) + \int_0^x (x - t)f(t)\,dt = 1 \quad \text{for all } x \in \mathbb{R}.$$

**Problem 10.22.** *Let $$f : [-2, 2] \to \mathbb{R}$$ be continuously differentiable. Prove that there exists some $$x \in (-2, 2)$$ such that*

$$f'(x) - f(x)^2 < 1.$$

**Problem 10.23. (*)** *Determine all functions $$f : \mathbb{R} \to \mathbb{R}$$ satisfying*

$$\lvert x \rvert f(y) + yf(x) = f(xy) + f(x^2) + f(f(y)) \quad \text{for all } x, y \in \mathbb{R}.$$

**Problem 10.24. (*)** *Let $$a > 0$$. For which value of $$a$$ is the integral*

$$\int_a^{a^2} \frac{1}{x + \sqrt{x}}\,dx \quad \text{minimal?}$$

**Problem 10.25. (*)** *Consider the set of continuously differentiable functions $$f : [0, 1] \to \mathbb{R}$$ satisfying $$f(0) = 0$$ and $$f(1) = 1$$. Determine the minimal value of*

$$\int_0^1 \lvert f'(x) - f(x) \rvert\,dx.$$

**Problem 10.26. (*)** *Let $$f : [0, 1] \to \mathbb{R}$$ be continuous. Prove that*

$$\int_0^1 \int_0^1 \lvert f(x) + f(y) \rvert\,dx\,dy \geqslant \int_0^1 \lvert f(x) \rvert\,dx.$$

**Problem 10.27. (*)** *Let $$f(x, y) : [0, 1] \times [0, 1] \to \mathbb{R}$$ be continuous. Define*

$$A = \int_0^1 \left(\int_0^1 f(x, y)\,dx\right)^2 dy + \int_0^1 \left(\int_0^1 f(x, y)\,dy\right)^2 dx$$

*and similarly the quantity*

$$B = \left(\int_0^1 \int_0^1 f(x, y)\,dx\,dy\right)^2 + \int_0^1 \int_0^1 f(x, y)^2\,dx\,dy.$$

*Prove that $$A \leqslant B$$.*

## 10.6 IMC Problems

**Problem 10.28. (1994)** *Let $$f : (a, b) \to \mathbb{R}$$ be a continuously differentiable function with the properties that*

$$\lim_{x \to a} f(x) = \infty, \quad \lim_{x \to b} f(x) = -\infty \quad \text{and} \quad f'(x) + f(x)^2 \geqslant -1 \quad \text{for all } x \in (a, b).$$

*Show that $$b - a \geqslant \pi$$ and find all possible $$f$$ for which equality holds.*

**Problem 10.29. (1994)** *Let $$f : [a, b] \to \mathbb{R}$$ be continuously differentiable with $$f(a) = 0$$. Suppose that for some $$\lambda > 0$$, it holds that*

$$\lvert f'(x) \rvert \leqslant \lambda \lvert f(x) \rvert \quad \text{for all } x \in [a, b].$$

*Prove that $$f = 0$$.*

**Problem 10.30. (1995)** *Let $$f : [0, 1] \to \mathbb{R}$$ be a continuous function with that for every $$x \in [0, 1]$$, it holds that*

$$\int_x^1 f(t)\,dt \geqslant \frac{1 - x^2}{2}.$$

*Show that*

$$\int_0^1 f(t)^2\,dt \geqslant \frac{1}{3}.$$

**Problem 10.31. (1996)** *Let $$n \in \mathbb{N}$$. Evaluate the integral*

$$\int_{-\pi}^{\pi} \frac{\sin(nx)}{(1 + 2^x)\sin(x)}\,dx.$$

**Problem 10.32. (1998)** *Let $$f : [0, 1] \to \mathbb{R}$$ be a continuous function with the property that for any $$x, y \in [0, 1]$$, it holds that*

$$xf(y) + yf(x) \leqslant 1.$$

*Show that*

$$\int_0^1 f(x)\,dx \leqslant \frac{\pi}{4}.$$

*Can equality hold?*

**Problem 10.33. (1999)** *Let $$f : \mathbb{R} \to \mathbb{R}$$ be a function satisfying*

$$\left\lvert \sum_{k=1}^n 3^k (f(x + ky) - f(x - ky)) \right\rvert \leqslant 1,$$

*for all $$n \in \mathbb{N}$$ and all $$x, y \in \mathbb{R}$$. Prove that $$f$$ must be a constant function.*

**Problem 10.34. (1999)** *Find all strictly monotonous functions $$f : (0, \infty) \to (0, \infty)$$ satisfying*

$$f(x^2 / f(x)) = x \quad \text{for all } x > 0.$$

**Problem 10.35. (1999)** *Determine all functions $$f : (0, \infty) \to (0, \infty)$$ satisfying*

$$f(x)^2 \geqslant f(x + y)(f(x) + y) \quad \text{for all } x, y > 0.$$

**Problem 10.36. (2000)** *Find all functions $$f : \mathbb{R}_{>0} \to \mathbb{R}_{>0}$$ satisfying for all $$x, y > 0$$ the equation*

$$f(x)f(yf(x)) = f(x + y).$$

**Problem 10.37. (2001)** *Prove that there is no function $$f : \mathbb{R} \to \mathbb{R}$$ satisfying both $$f(0) > 0$$ and*

$$f(x + y) \geqslant f(x) + yf(f(x)) \quad \text{for all } x, y \in \mathbb{R}.$$

**Problem 10.38. (2001)(*)** *For each positive integer $$n$$, let $$f_n(\theta) = \sin(\theta)\sin(2\theta)\sin(4\theta) \cdots \sin(2^n\theta)$$. Show that*

$$\lvert f_n(\theta) \rvert \leqslant \frac{2}{\sqrt{3}} \lvert f_n(\pi/3) \rvert \quad \text{for all } \theta \in \mathbb{R} \text{ and } n \in \mathbb{N}.$$

**Problem 10.39. (2002)** *Does there exist a continuously differentiable function $$f : \mathbb{R} \to \mathbb{R}$$ such that for every $$x \in \mathbb{R}$$ we have both*

$$f(x) > 0 \quad \text{and} \quad f'(x) = f(f(x))?$$

**Problem 10.40. (2003)** *For any choice of $$m, n \geqslant 1$$, evaluate the limit*

$$\lim_{x \to 0} \int_x^{2x} \frac{\sin(t)^m}{t^n}\,dt.$$

**Problem 10.41. (2004)** *Prove that*

$$\int_0^1 \int_0^1 \frac{dx\,dy}{1/x + \lvert \log(y) \rvert - 1} \leqslant 1.$$

**Problem 10.42. (2005)(*)** *Let $$f : \mathbb{R} \to [0, \infty)$$ be a continuously differentiable function. Prove that*

$$\left\lvert \int_0^1 f(x)^3\,dx - f(0)^2 \int_0^1 f(x)\,dx \right\rvert \leqslant \max_{0 \leqslant x \leqslant 1} \lvert f'(x) \rvert \left(\int_0^1 f(x)\,dx\right)^2.$$

**Problem 10.43. (2005)** *Let $$f : (0, \infty) \to \mathbb{R}$$ be a twice continuously differentiable function such that*

$$\lvert f''(x) + 2xf'(x) + (x^2 + 1)f(x) \rvert \leqslant 1$$

*for all $$x > 0$$. Prove that $$\lim_{x \to \infty} f(x) = 0$$.*

**Problem 10.44. (2006)** *For any given $$x \in (0, \pi/2)$$ determine which of $$\tan(\sin(x))$$ and $$\sin(\tan(x))$$ is bigger.*

**Problem 10.45. (2009)** *Let $$f : \mathbb{R} \to \mathbb{R}$$ be a twice differentiable function satisfying $$f(0) = 1$$ and $$f'(0) = 0$$, and further*

$$f''(x) - 5f'(x) + 6f(x) \geqslant 0 \quad \text{for all } x \geqslant 0.$$

*Show that for all $$x \geqslant 0$$, it holds that*

$$f(x) \geqslant 3e^{2x} - 2e^{3x}.$$

**Problem 10.46. (2010)** *Let $$0 < a < b$$. Prove that*

$$\int_a^b (x^2 + 1)e^{-x^2}\,dx \geqslant e^{-a^2} - e^{-b^2}.$$

**Problem 10.47. (2012)** *Let $$f : \mathbb{R} \to \mathbb{R}$$ be a continuously differentiable function with the property that*

$$f'(t) > f(f(t)) \quad \text{for all } t \in \mathbb{R}.$$

*Show that*

$$f(f(f(t))) \leqslant 0 \quad \text{for all } t \geqslant 0.$$

**Problem 10.48. (2013)** *Let $$f : \mathbb{R} \to \mathbb{R}$$ be a twice differentiable function with the property that $$f(0) = 0$$. Show that there exists some $$c \in (-\pi/2, \pi/2)$$ such that*

$$f''(c) = f(c)(1 + 2\tan(c)^2).$$

**Problem 10.49. (2014)(*)** *Define $$f(x) = \sin(x)/x$$. Show that for all $$x > 0$$ and $$n \geqslant 1$$, it holds that*

$$\lvert f^{(n)}(x) \rvert < \frac{1}{n + 1},$$

*where $$f^{(n)}$$ denotes the $$n$$th derivative of $$f$$.*

**Problem 10.50. (2016)** *Consider the set of continuous functions $$f : [0, 1] \to \mathbb{R}$$ satisfying*

$$f(x) + f(y) \geqslant \lvert x - y \rvert \quad \text{for all } x, y \in [0, 1].$$

*Find the minimal value of*

$$\int_0^1 f(x)\,dx$$

*for functions in this set.*

**Problem 10.51. (2017)** *Consider a differentiable function $$f : \mathbb{R} \to (0, \infty)$$ with the property that for some constant $$L > 0$$, it holds that*

$$\lvert f'(x) - f'(y) \rvert \leqslant L \lvert x - y \rvert \quad \text{for all } x, y \in \mathbb{R}.$$

*Show that for all $$x \in \mathbb{R}$$, it holds that*

$$f'(x)^2 < 2Lf(x).$$

**Problem 10.52. (2018)** *Find all differentiable functions $$f : (0, \infty) \to \mathbb{R}$$ with the property that*

$$f(b) - f(a) = (b - a)f'(\sqrt{ab}) \quad \text{for all } a, b > 0.$$

**Problem 10.53. (2019)** *Let $$f : (-1, 1) \to \mathbb{R}$$ be a twice differentiable function such that $$2f'(x) + xf''(x) \geqslant 1$$ for all $$x \in (-1, 1)$$. Prove that*

$$\int_{-1}^1 xf(x)\,dx \geqslant \frac{1}{3}.$$

**Problem 10.54. (2020)** *Find all twice continuously differentiable functions $$f : \mathbb{R} \to (0, \infty)$$ such that*

$$f''(x)f(x) \geqslant 2f'(x)^2 \quad \text{for all } x \in \mathbb{R}.$$

**Problem 10.55. (2023)** *Find all functions $$f : \mathbb{R} \to \mathbb{R}$$ that have a continuous second derivative and for which the equality*

$$f(7x + 1) = 49f(x) \quad \text{holds for all } x \in \mathbb{R}.$$

</article>

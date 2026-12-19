---
layout: page
title: "IMC 2020, Day 2 (27 July 2020)"
lang: en
permalink: /en/de-thi/imc/imc-2020-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2020, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, 27 July 2020 &middot; 4 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 4 problems, numbered from 5 to 8. The problems and the official solutions of all 4 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 5.** Find all twice continuously differentiable functions $$f : \mathbb{R} \to (0, +\infty)$$ satisfying

$$
f''(x) f(x) \geqslant 2(f'(x))^2
$$

for all $$x \in \mathbb{R}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Find all prime numbers $$p$$ for which there exists a unique $$a \in \{1, 2, \ldots, p\}$$ such that $$a^3 - 3a + 1$$ is divisible by $$p$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Let $$G$$ be a group and $$n \geqslant 2$$ be an integer. Let $$H_1$$ and $$H_2$$ be two subgroups of $$G$$ that satisfy

$$
\begin{gathered}
[G : H_1] = [G : H_2] = n \\
\text{and} \\
[G : (H_1 \cap H_2)] = n(n - 1).
\end{gathered}
$$

Prove that $$H_1$$ and $$H_2$$ are conjugate in $$G$$.

(Here $$[G : H]$$ denotes the *index* of the subgroup $$H$$, i.e. the number of distinct left cosets $$xH$$ of $$H$$ in $$G$$. The subgroups $$H_1$$ and $$H_2$$ are *conjugate* if there exists an element $$g \in G$$ such that $$g^{-1} H_1 g = H_2$$.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Compute

$$
\begin{gathered}
\lim_{n \to \infty} \frac{1}{\log \log n} \\
\cdot \sum_{k=1}^{n} (-1)^k \binom{n}{k} \log k.
\end{gathered}
$$

(Here $$\log$$ denotes the natural logarithm.)
</div>

## Solutions

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by Karen Keryan, Yerevan State University & American University of Armenia, Yerevan.*

**Solution.** We shall show that only positive constant functions satisfy the condition.

Let $$g(x) = \dfrac{1}{f(x)}$$. Notice that

$$
\begin{gathered}
g'' = \biggl(\frac{1}{f}\biggr)'' = \biggl(\frac{-f'}{f^2}\biggr)' \\
= \biggl(\frac{2(f')^2 - f'' f}{f^3}\biggr)' \leqslant 0,
\end{gathered}
$$

so the positive function $$g(x)$$ is concave. We show that $$g$$ must be constant.

Take two arbitrary real numbers $$a < b$$. By the concavity of $$g$$, for all $$u < a$$ and $$v > b$$ we have

$$
\begin{gathered}
\frac{g(a) - g(u)}{a - u} \geqslant \frac{g(b) - g(a)}{b - a} \\
\geqslant \frac{g(v) - g(b)}{v - b}.
\end{gathered}
$$

Combining this with $$g(u), g(v) > 0$$ we get

$$
\frac{g(a)}{a - u} > \frac{g(b) - g(a)}{b - a} > \frac{-g(b)}{v - b}.
$$

Now by taking limits $$u \to -\infty$$ and $$v \to \infty$$ we obtain

$$
0 \geqslant \frac{g(b) - g(a)}{b - a} \geqslant 0,
$$

so $$g(a) = g(b)$$. This holds for any pair $$(a, b)$$, so $$g(x)$$ is constant and $$f(x) = 1/g(x)$$ also is constant.

If $$f$$ is constant then $$f' = f'' = 0$$, so the condition is satisfied.

**Remark.** Instead of the function $$1/f(x)$$, the same idea works with $$\arctan f(x)$$:

$$
\begin{gathered}
(\arctan f(x))'' \\
\quad = \frac{f''(1 + f^2) - 2(f')^2}{(1 + f^2)^2} \\
\quad = \frac{f''(1 + f^2) - 2(f')^2(1 + f^2)}{(1 + f^2)^2} \\
\quad = \frac{f'' - 2(f')^2}{1 + f^2} \geqslant 0.
\end{gathered}
$$

As can be seen, $$\arctan f(x)$$ is a bounded convex function, therefore it must be constant.
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by Géza Kós, Loránd Eötvös University, Budapest.*

**Solution 1.** We show that $$p = 3$$ the only prime that satisfies the condition.

Let $$f(x) = x^3 - 3x + 1$$. As preparation, let's compute the roots of $$f(x)$$. By Cardano's formula, it can be seen that the roots are

$$
\begin{gathered}
2\operatorname{Re} \sqrt[3]{\frac{-1}{2} + \sqrt{\biggl(\frac{-1}{2}\biggr)^2 - \biggl(\frac{-3}{3}\biggr)^3}} \\
\quad = 2\operatorname{Re} \sqrt[3]{\cos \frac{2\pi}{3} + i \sin \frac{2\pi}{3}} \\
\quad = \biggl\{2\cos \frac{2\pi}{9},\ 2\cos \frac{4\pi}{9}, \\
\qquad\quad 2\cos \frac{8\pi}{9}\biggr\}
\end{gathered}
$$

where all three values of the complex cubic root were taken.

Notice that, by the trigonometric identity $$2\cos 2t = (2\cos t)^2 - 2$$, the map $$\varphi(x) = x^2 - 2$$ cyclically permutes the three roots. We will use this map to find another root of $$f$$, when it is considered over $$\mathbb{F}_p$$.

Suppose that $$f(a) = 0$$ for some $$a \in \mathbb{F}_p$$ and consider

$$
\begin{gathered}
g(x) = \frac{f(x)}{x - a} = \frac{f(x) - f(a)}{x - a} \\
= x^2 + ax + (a^2 - 3).
\end{gathered}
$$

We claim that $$b = a^2 - 2$$ is a root of $$g(x)$$. Indeed,

$$
\begin{gathered}
g(b) = (a^2 - 2)^2 + a(a^2 - 2) \\
\quad {}+ (a^2 - 3) \\
\quad = (a + 1) \cdot f(a) = 0.
\end{gathered}
$$

By Vieta's formulas, the other root of $$g(x)$$ is $$c = -a - b = -a^2 - a + 2$$.

If $$f$$ has a single root then the three roots must coincide, so

$$
a = a^2 - 2 = -a^2 - a + 2.
$$

Here the quadratic equation $$a = a^2 - 2$$, or equivalently $$(a + 1)(a - 2) = 0$$, has two solutions, $$a = -1$$ and $$a = 2$$. By $$f(-1) = f(2) = 3$$, in both cases we have $$0 = f(a) = 3$$, so the only choice is $$p = 3$$.

Finally, for $$p = 3$$ we have $$f(1) = -1$$, $$f(2) = 3$$ and $$f(3) = 19$$, from these values only $$f(2)$$ is divisible by 3, so $$p = 3$$ satisfies the condition.

**Solution 2 (outline)** Define $$f(x)$$ and $$g(x)$$ like in Solution 1. The discriminant of $$g(x)$$ is

$$
\Delta_g = a^2 - 4(a^2 - 3) = 12 - 3a^2.
$$

We show that $$\Delta_g$$ has a square root in $$\mathbb{F}_p$$.

Take two integers $$k, m$$ (to be determined later) and consider

$$
\begin{gathered}
\Delta_g = \Delta_g + (ka + m) f(a) \\
= ka^4 + ma^3 - (3k + 1)a^2 \\
{}+ (k - 3m)a + (m + 12).
\end{gathered}
$$

Our goal is to choose $$k, m$$ in such a way that the last expression is a complete square. Either by direct calculations or guessing, we can find that $$k = m = 4$$ works:

$$
\begin{gathered}
\Delta_g = \Delta_g + (4a + 4) f(a) \\
= 4a^4 + 4a^3 - 15a^2 - 8a + 16 \\
= (2a^2 + a - 4)^2.
\end{gathered}
$$

If $$p \neq 2$$ then we can conclude that $$f(x)$$ has either no or three roots, therefore $$p$$ is suitable if and only if $$f(x)$$ is a complete cube: $$x^3 - 3x + 1 = (x - a)^3$$. From Vieta's formulas $$a^3 = 1$$, so $$a \neq 0$$ and $$3a = 0$$, which is possible if $$p = 3$$.

For $$p = 3$$ we have $$f(x) = (x + 1)^3$$, so $$p = 3$$ is suitable.

The case $$p = 2$$ must be checked separately because the quadratic formula contains a division by 2. $$f(1) = -1$$ and $$f(2) = 3$$, so $$p = 2$$ is not suitable.

**Solution 3 (outline)** Assume $$p > 3$$; the cases $$p = 2$$ and $$p = 3$$ will be checked separately.

Let $$f(x) = x^3 - 3x + 1$$ and suppose that $$a \in \mathbb{F}_p$$ is a root of $$f(x)$$, and let $$b, c \in \mathbb{F}_{p^2}$$ be the other two roots. The discriminant $$\Delta_f$$ of $$f(x)$$ can be expressed by the elementary symmetric polynomials of $$a, b, c$$; it can be calculated that

$$
\begin{gathered}
\Delta_f = (b - c)^2 (a - b)^2 (a - c)^2 \\
= 81 = 9^2,
\end{gathered}
$$

so

$$
(b - c)(a - b)(a - c) = \pm 9 \in \mathbb{F}_p.
$$

Notice that $$\Delta_f \neq 0$$, so the three roots are distinct.

Either $$b, c \in \mathbb{F}_p$$ or $$b, c$$ are conjugate elements in $$\mathbb{F}_{p^2} \setminus \mathbb{F}_p$$, we have $$(a - b)(a - c) \in \mathbb{F}_p$$, so $$b - c = \dfrac{(b - c)(a - b)(a - c)}{(a - b)(a - c)} \in \mathbb{F}_p$$. From Vieta's formulas we have $$b + c \in \mathbb{F}_p$$ as well; since $$p \neq 2$$, it follows that $$b, c \in \mathbb{F}_p$$. Now $$f(x)$$ has three distinct roots in $$\mathbb{F}_p$$, so $$p$$ cannot be suitable.

$$p = 2$$ does not satisfces the condition because both $$f(1) = -1$$ and $$f(2) = 3$$ are odd. $$p = 3$$ is suitable, because $$f(2) = 3$$ is divisible by 3 while $$f(1) = -1$$ and $$f(3) = 19$$ are not.
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by Ilya Bogdanov and Alexander Matushkin, Moscow Institute of Physics and Technology.*

**Solution 1.** Denote $$K = H_1 \cap H_2$$. Since

$$
\begin{gathered}
n(n - 1) = [G : K] \\
= [G : H_1][H_1 : K] = n[H_1 : K],
\end{gathered}
$$

we obtain that $$[H_1 : K] = n - 1$$. Thus, the subgroup $$H_1$$ is partitioned into $$n - 1$$ left cosets of $$K$$, say $$H_1 = \bigsqcup_{i=1}^{n-1} h_i K$$. Therefore, the set $$H_1 H_2 = \{ab : a \in H_1,\ b \in H_2\}$$ is partitioned as

$$
\begin{gathered}
H_1 H_2 = \Biggl(\bigsqcup_{i=1}^{n-1} h_i K\Biggr) H_2 \\
= \bigsqcup_{i=1}^{n-1} h_i K H_2 = \bigsqcup_{i=1}^{n-1} h_i H_2.
\end{gathered}
$$

The last equality holds because $$K \subseteq H_2$$, so $$KH_2 = H_2$$. The last expression is a disjoint union since

$$
\begin{gathered}
h_i H_2 \cap h_j H_2 \neq \varnothing \\
\quad \iff h_i^{-1} h_j \in H_2 \\
\quad \iff h_i^{-1} h_j \in K \\
\quad \iff h_i = h_j.
\end{gathered}
$$

Thus, $$H_1 H_2$$ is a disjoint union of $$n - 1$$ left cosets with respect to $$H_2$$; hence $$L = G \setminus (H_1 H_2)$$ is the remaining such left coset. Similarly, $$L$$ is a right coset with respect to $$H_1$$. Therefore, for each $$g \in L$$ we have $$L = gH_2 = H_1 g$$, which yields $$H_2 = g^{-1} H_1 g$$.

**Solution 2.** Put $$G/H_1 = X$$ and $$G/H_2 = Y$$, those are $$n$$-element sets acted on by $$G$$ from the left. Let $$G$$ act on $$X \times Y$$ from the left coordinate-wise, consider this product as a table, with rows being copies of $$X$$ and columns being copies of $$Y$$.

The stabilizer of a point $$(x, y)$$ in $$X \times Y$$ is $$H_1 \cap H_2$$. By the orbit-stabilizer theorem, we obtain that the orbit $$Z$$ of $$(x, y)$$ has size $$[G : H_1 \cap H_2] = n(n - 1)$$.

If $$Z$$ contains a whole column then there is a subgroup $$G_1$$ of $$G$$ that stabilizes $$x$$ and acts transitively on $$Y$$. If we conjugate $$G_1$$ to a group $$G'_1$$, then its action remains transitive on $$Y$$, so by conjugation we obtain columns of the table. Since $$G$$ acts transitively on $$X$$, we cover all the columns. It follows that $$Z = X \times Y$$, so

$$
n(n - 1) = \lvert Z \rvert = \lvert X \times Y \rvert = n^2,
$$

which is a contradiction.

Hence every column of $$X \times Y$$ has an element not from $$Z$$. The same holds for the rows of $$X \times Y$$. There are $$n$$ elements not from $$Z$$ in total and they induce a bijection between $$X$$ and $$Y$$ which allows us to identify $$X = Y$$.

After this identification, every element $$(x, x)$$ from the diagonal of $$X \times X$$ (i.e. from $$(X \times X) \setminus Z$$) is moved to a diagonal element by any $$g \in G$$, because $$gx = gx$$. In this formula the action of $$g$$ in the left hand side and the action of $$g$$ in the right hand side are the actions of $$g$$ on $$X$$ and $$Y$$ respectively.

Therefore our bijection between $$X$$ and $$Y$$ is an isomorphism of sets with a left action of $$G$$. Since $$H_1$$ and $$H_2$$ are stabilizers of the points in the same transitive action of $$G$$, we conclude that they are conjugate.

**Remark.** The situation in the problem is possible for every $$n \geqslant 2$$: let $$G = S_n$$ and let $$H_1$$ an $$H_2$$ be the stabilizer subgroups of two elements.
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by Fedor Petrov, St. Petersburg State University.*

**Solution 1.** Answer: $$1$$.

The idea is that if $$f(k) = \int g^k$$, then

$$
\sum (-1)^k \binom{n}{k} f(k) = \int (1 - g)^n.
$$

To relate this to logarithm, we may use the Frullani integrals

$$
\begin{gathered}
\int_0^{\infty} \frac{e^{-x} - e^{-kx}}{x}\, dx \\
\quad = \lim_{c \to +0} \int_c^{\infty} \frac{e^{-x}}{x}\, dx \\
\qquad {}- \int_c^{\infty} \frac{e^{-kx}}{x}\, dx \\
\quad = \lim_{c \to +0} \int_c^{\infty} \frac{e^{-x}}{x}\, dx \\
\qquad {}- \int_{kc}^{\infty} \frac{e^{-x}}{x}\, dx \\
\quad = \lim_{c \to +0} \int_c^{kc} \frac{e^{-x}}{x}\, dx \\
\quad = \log k + \lim_{c \to +0} \int_c^{kc} \frac{e^{-x} - 1}{x}\, dx \\
\quad = \log k.
\end{gathered}
$$

This gives the integral representation of our sum:

$$
\begin{gathered}
A := \sum_{k=1}^{n} (-1)^k \binom{n}{k} \log k \\
= \int_0^{\infty} \frac{-e^{-x} + 1 - (1 - e^{-x})^n}{x}\, dx.
\end{gathered}
$$

Now the problem is reduced to a rather standard integral asymptotics.

We have $$(1 - e^{-x})^n \geqslant 1 - n e^{-x}$$ by Bernoulli inequality, thus $$0 \leqslant -e^{-x} + 1 - (1 - e^{-x})^n \leqslant n e^{-x}$$, and we get

$$
\begin{gathered}
0 \leqslant \int_M^{\infty} \frac{-e^{-x} + 1 - (1 - e^{-x})^n}{x}\, dx \\
\quad \leqslant n \int_M^{\infty} \frac{e^{-x}}{x}\, dx \\
\quad \leqslant n M^{-1} \int_M^{\infty} e^{-x}\, dx \\
\quad = n M^{-1} e^{-M}.
\end{gathered}
$$

So choosing $$M$$ such that $$M e^M = n$$ (such $$M$$ exists and goes to $$\infty$$ with $$n$$) we get

$$
\begin{gathered}
A = O(1) \\
\quad {}+ \int_0^M \frac{-e^{-x} + 1 - (1 - e^{-x})^n}{x} \\
\qquad\qquad \cdot\, dx.
\end{gathered}
$$

Note that for $$0 \leqslant x \leqslant M$$ we have $$e^{-x} \geqslant e^{-M} = M/n$$, and $$(1 - e^{-x})^{n-1} \leqslant e^{-e^{-x}(n-1)} \leqslant e^{-M(n-1)/n}$$ tends to $$0$$ uniformly in $$x$$. Therefore

$$
\begin{gathered}
\int_0^M \frac{(1 - e^{-x})\bigl(1 - (1 - e^{-x})^{n-1}\bigr)}{x} \\
\qquad \cdot\, dx \\
\quad = (1 + o(1)) \int_0^M \frac{1 - e^{-x}}{x}\, dx.
\end{gathered}
$$

Finally

$$
\begin{gathered}
\int_0^M \frac{1 - e^{-x}}{x}\, dx = \int_0^1 \frac{1 - e^{-x}}{x}\, dx \\
\quad {}+ \int_1^M \frac{-e^{-x}}{x}\, dx + \int_1^M \frac{dx}{x} \\
\quad = \log M + O(1) \\
\quad = \log(M + \log M) + O(1) \\
\quad = \log \log n + O(1),
\end{gathered}
$$

and we get $$A = (1 + o(1)) \log \log n$$.

**Solution 2.** We start with a known identity (a finite difference of $$1/x$$).

Expand the rational function

$$
f(x) = \frac{m!}{x(x + 1) \ldots (x + m)}
$$

as the linear combination of simple fractions $$f(x) = \sum_{j=0}^{m} c_j/(x + j)$$. To find $$c_j$$ we use

$$
\begin{gathered}
c_j = \bigl((x + j) f(x)\bigr)\Bigr\vert_{x = -j} \\
= (-1)^j \binom{m}{j}.
\end{gathered}
$$

So we get

$$
\begin{gathered}
\sum_{k=0}^{m} (-1)^k \binom{m}{k} \frac{1}{x + k} \\
\quad = \frac{m!}{x(x + 1) \ldots (x + m)}. \qquad (1)
\end{gathered}
$$

Another known identity we use is

$$
\begin{gathered}
\sum_{k=j+1}^{n} (-1)^k \binom{n}{j} \\
\quad = \sum_{k=j+1}^{n} (-1)^k \biggl(\binom{n-1}{k} \\
\qquad\qquad {}+ \binom{n-1}{k-1}\biggr) \\
\quad = (-1)^{j+1} \binom{n-1}{j}. \qquad (2)
\end{gathered}
$$

Finally we write $$\log k = \int_1^k \frac{dx}{x} = \sum_{j=1}^{k-1} I_j$$, where $$I_j = \int_0^1 \frac{dx}{x + j}$$.

Now we have

$$
\begin{gathered}
S := \sum_{k=1}^{n} (-1)^k \binom{n}{k} \log k \\
\quad = \sum_{k=1}^{n} (-1)^k \binom{n}{k} \sum_{j=1}^{k-1} I_j \\
\quad = \sum_{j=1}^{n-1} I_j \sum_{k=j+1}^{n} (-1)^k \binom{n}{k} \\
\quad \stackrel{(2)}{=} \sum_{j=1}^{n-1} I_j (-1)^{j+1} \binom{n-1}{j} \\
\quad = \int_0^1 \sum_{j=1}^{n-1} (-1)^{j+1} \binom{n-1}{j} \\
\qquad\qquad \cdot \frac{dx}{x + j} \\
\quad = \int_0^1 \Biggl(\frac{1}{x} \\
\qquad {}- \sum_{j=0}^{n-1} (-1)^j \binom{n-1}{j} \frac{dx}{x + j} \\
\qquad\qquad \Biggr) dx \\
\quad \stackrel{(1)}{=} \int_0^1 \Biggl(\frac{1}{x} \\
\qquad {}- \frac{(n - 1)!}{x(x + 1) \ldots (x + (n - 1))} \\
\qquad\qquad \Biggr) dx \\
\quad = \int_0^1 \frac{dx}{x} \Biggl(1 \\
\qquad {}- \frac{1}{(1 + x)(1 + x/2)} \\
\qquad\qquad \cdot \frac{1}{\ldots (1 + x/(n - 1))} \\
\qquad\qquad \Biggr).
\end{gathered}
$$

So $$S$$ is again expressed as an integral, for which it is not hard to get an asymptotics.

Since $$e^t \geqslant 1 + t$$ for all real $$t$$ (by convexity or any other reason), we have $$e^{y^2 - y} \geqslant 1 + y^2 - y = \frac{1 + y^3}{1 + y} \geqslant \frac{1}{1 + y}$$ and $$\frac{1}{1 + y} \geqslant e^{-y}$$ for $$y > 0$$. Therefore

$$
e^{y^2 - y} \geqslant \frac{1}{1 + y} \geqslant e^{-y},\ y > 0.
$$

Using this double inequality we get

$$
\begin{gathered}
e^{x^2\bigl(1 + \frac{1}{2^2} + \cdots + \frac{1}{(n-1)^2}\bigr)} \\
\qquad \cdot\, e^{- x\bigl(1 + \frac{1}{2} + \cdots + \frac{1}{n-1}\bigr)} \\
\quad \geqslant \frac{1}{(1 + x)(1 + x/2)} \\
\qquad\qquad \cdot \frac{1}{\ldots (1 + x/(n - 1))} \\
\quad \geqslant e^{-x\bigl(1 + \frac{1}{2} + \cdots + \frac{1}{n-1}\bigr)}.
\end{gathered}
$$

Since $$x^2(1 + 1/2^2 + \ldots) \leqslant 2x^2 \leqslant 2x$$, we conclude that

$$
\begin{gathered}
\frac{1}{(1 + x)(1 + x/2) \ldots} \\
\qquad \cdot \frac{1}{(1 + x/(n - 1))} \\
\quad = e^{-C_n x}, \\
\text{where } -2 + \sum_{j=1}^{n-1} \frac{1}{j} \\
\qquad \leqslant C_n \leqslant \sum_{j=1}^{n-1} \frac{1}{j},
\end{gathered}
$$

i.e., $$C_n = \log n + O(1)$$. Thus

$$
\begin{gathered}
S = \int_0^1 \frac{dx}{x} \bigl(1 - e^{-C_n x}\bigr) \\
\quad = \int_0^{C_n} \frac{dt}{t}\bigl(1 - e^{-t}\bigr) \\
\quad = \int_1^{C_n} \frac{dt}{t} + \int_0^1 (1 - e^{-t}) \frac{dt}{t} \\
\qquad {}+ \int_1^{C_n} e^{-t} \frac{dt}{t} \\
\quad = \log C_n + O(1) = \log \log n + O(1).
\end{gathered}
$$
</details>

<p class="mp-credit">Source: IMC 2020 Online, Day 2, July 27, 2020, Questions and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

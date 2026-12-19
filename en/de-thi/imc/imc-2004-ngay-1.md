---
layout: page
title: "IMC 2004, Day 1 (25–26 July 2004)"
lang: en
permalink: /en/de-thi/imc/imc-2004-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2004, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      11th International Mathematical Competition for University Students (IMC) &middot; Skopje &middot; Day 1, 25–26 July 2004 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper consists of 6 problems, numbered from 1 to 6 (20 points each). The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$S$$ be an infinite set of real numbers such that $$\vert s_1 + s_2 + \cdots + s_k\vert < 1$$ for every finite subset $$\{s_1, s_2, \ldots, s_k\} \subset S$$. Show that $$S$$ is countable. *[20 points]*
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$P(x) = x^2 - 1$$. How many distinct real solutions does the following equation have:

$$
\underbrace{P(P(\ldots(P(x))\ldots))}_{2004} = 0? \qquad [20\text{ points}]
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$S_n$$ be the set of all sums $$\sum_{k=1}^n x_k$$, where $$n \ge 2$$, $$0 \le x_1, x_2, \ldots, x_n \le \frac{\pi}{2}$$ and

$$
\sum_{k=1}^n \sin x_k = 1.
$$

a) Show that $$S_n$$ is an interval. *[10 points]*

b) Let $$l_n$$ be the length of $$S_n$$. Find $$\lim_{n \to \infty} l_n$$. *[10 points]*
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Suppose $$n \ge 4$$ and let $$M$$ be a finite set of $$n$$ points in $$\mathbb{R}^3$$, no four of which lie in a plane. Assume that the points can be coloured black or white so that any sphere which intersects $$M$$ in at least four points has the property that exactly half of the points in the intersection of $$M$$ and the sphere are white. Prove that all of the points in $$M$$ lie on one sphere. *[20 points]*
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$X$$ be a set of $$\binom{2k - 4}{k - 2} + 1$$ real numbers, $$k \ge 2$$. Prove that there exists a monotone sequence $$\{x_i\}_{i=1}^k \subseteq X$$ such that

$$
\vert x_{i+1} - x_1\vert \ge 2\vert x_i - x_1\vert
$$

for all $$i = 2, \ldots, k - 1$$. *[20 points]*
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** For every complex number $$z \notin \{0, 1\}$$ define

$$
f(z) := \sum (\log z)^{-4},
$$

where the sum is over all branches of the complex logarithm.

a) Show that there are two polynomials $$P$$ and $$Q$$ such that $$f(z) = P(z)/Q(z)$$ for all $$z \in \mathbb{C} \setminus \{0, 1\}$$. *[10 points]*

b) Show that for all $$z \in \mathbb{C} \setminus \{0, 1\}$$

$$
f(z) = z \frac{z^2 + 4z + 1}{6(z - 1)^4}. \qquad [10\text{ points}]
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** Let $$S_n = S \cap \left(\frac{1}{n}, \infty\right)$$ for any integer $$n > 0$$. It follows from the inequality that $$\vert S_n\vert < n$$. Similarly, if we define $$S_{-n} = S \cap \left(-\infty, -\frac{1}{n}\right)$$, then $$\vert S_{-n}\vert < n$$. Any nonzero $$x \in S$$ is an element of some $$S_n$$ or $$S_{-n}$$, because there exists an $$n$$ such that $$x > \frac{1}{n}$$, or $$x < -\frac{1}{n}$$. Then $$S \subset \{0\} \cup \bigcup_{n \in \mathbb{N}} (S_n \cup S_{-n})$$, $$S$$ is a countable union of finite sets, and hence countable.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** Put $$P_n(x) = \underbrace{P(P(\ldots(P(x))\ldots))}_{n}$$. As $$P_1(x) \ge -1$$ for each $$x \in \mathbb{R}$$, it must be that $$P_{n+1}(x) = P_1(P_n(x)) \ge -1$$ for each $$n \in \mathbb{N}$$ and each $$x \in \mathbb{R}$$. Therefore the equation $$P_n(x) = a$$, where $$a < -1$$, has no real solutions.

Let us prove that the equation $$P_n(x) = a$$, where $$a > 0$$, has exactly two distinct real solutions. To this end we use mathematical induction on $$n$$. If $$n = 1$$ the assertion follows directly. Assuming that the assertion holds for $$n \in \mathbb{N}$$ we prove that it must also hold for $$n + 1$$. Since $$P_{n+1}(x) = a$$ is equivalent to $$P_1(P_n(x)) = a$$, we conclude that $$P_n(x) = \sqrt{a + 1}$$ or $$P_n(x) = -\sqrt{a + 1}$$. The equation $$P_n(x) = \sqrt{a + 1}$$, as $$\sqrt{a + 1} > 1$$, has exactly two distinct real solutions by the inductive hypothesis, while the equation $$P_n(x) = -\sqrt{a + 1}$$ has no real solutions (because $$-\sqrt{a + 1} < -1$$). Hence the equation $$P_{n+1}(x) = a$$ has exactly two distinct real solutions.

Let us prove now that the equation $$P_n(x) = 0$$ has exactly $$n + 1$$ distinct real solutions. Again we use mathematical induction. If $$n = 1$$ the solutions are $$x = \pm 1$$, and if $$n = 2$$ the solutions are $$x = 0$$ and $$x = \pm \sqrt{2}$$, so in both cases the number of solutions is equal to $$n + 1$$. Suppose that the assertion holds for some $$n \in \mathbb{N}$$. Note that $$P_{n+2}(x) = P_2(P_n(x)) = P_n^2(x)(P_n^2(x) - 2)$$, so the set of all real solutions of the equation $$P_{n+2}(x) = 0$$ is exactly the union of the sets of all real solutions of the equations $$P_n(x) = 0$$, $$P_n(x) = \sqrt{2}$$ and $$P_n(x) = -\sqrt{2}$$. By the inductive hypothesis the equation $$P_n(x) = 0$$ has exactly $$n + 1$$ distinct real solutions, while the equations $$P_n(x) = \sqrt{2}$$ and $$P_n(x) = -\sqrt{2}$$ have two and no distinct real solutions, respectively. Hence, the sets above being pairwise disjoint, the equation $$P_{n+2}(x) = 0$$ has exactly $$n + 3$$ distinct real solutions. Thus we have proved that, for each $$n \in \mathbb{N}$$, the equation $$P_n(x) = 0$$ has exactly $$n + 1$$ distinct real solutions, so the answer to the question posed in this problem is $$2005$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** (a) Equivalently, we consider the set

$$
Y = \{y = (y_1, y_2, \ldots, y_n) \mid 0 \le y_1, y_2, \ldots, y_n \le 1,\ y_1 + y_2 + \ldots + y_n = 1\} \subset \mathbb{R}^n
$$

and the image $$f(Y)$$ of $$Y$$ under

$$
f(y) = \arcsin y_1 + \arcsin y_2 + \ldots + \arcsin y_n.
$$

Note that $$f(Y) = S_n$$. Since $$Y$$ is a connected subspace of $$\mathbb{R}^n$$ and $$f$$ is a continuous function, the image $$f(Y)$$ is also connected, and we know that the only connected subspaces of $$\mathbb{R}$$ are intervals. Thus $$S_n$$ is an interval.

(b) We prove that

$$
n \arcsin \frac{1}{n} \le x_1 + x_2 + \ldots + x_n \le \frac{\pi}{2}.
$$

Since the graph of $$\sin x$$ is concave down for $$x \in \left[0, \frac{\pi}{2}\right]$$, the chord joining the points $$(0, 0)$$ and $$\left(\frac{\pi}{2}, 1\right)$$ lies below the graph. Hence

$$
\frac{2x}{\pi} \le \sin x \qquad \text{for all } x \in \left[0, \frac{\pi}{2}\right]
$$

and we can deduce the right-hand side of the claim:

$$
\frac{2}{\pi}(x_1 + x_2 + \ldots + x_n) \le \sin x_1 + \sin x_2 + \ldots + \sin x_n = 1.
$$

The value $$\frac{\pi}{2}$$ can be reached by choosing $$x_1 = \frac{\pi}{2}$$ and $$x_2 = \cdots = x_n = 0$$.

The left-hand side follows immediately from Jensen's inequality, since $$\sin x$$ is concave down for $$x \in \left[0, \frac{\pi}{2}\right]$$ and $$0 \le \frac{x_1 + x_2 + \ldots + x_n}{n} \le \frac{\pi}{2}$$:

$$
\frac{1}{n} = \frac{\sin x_1 + \sin x_2 + \ldots + \sin x_n}{n} \le \sin \frac{x_1 + x_2 + \ldots + x_n}{n}.
$$

Equality holds if $$x_1 = \cdots = x_n = \arcsin \frac{1}{n}$$.

Now we have computed the minimum and maximum of interval $$S_n$$; we can conclude that $$S_n = \left[n \arcsin \frac{1}{n}, \frac{\pi}{2}\right]$$. Thus $$l_n = \frac{\pi}{2} - n \arcsin \frac{1}{n}$$ and

$$
\lim_{n \to \infty} l_n = \frac{\pi}{2} - \lim_{n \to \infty} \frac{\arcsin(1/n)}{1/n} = \frac{\pi}{2} - 1.
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Define $$f : M \to \{-1, 1\}$$,

$$
f(X) = \begin{cases} -1, & \text{if } X \text{ is white}, \\ 1, & \text{if } X \text{ is black}. \end{cases}
$$

The given condition becomes $$\sum_{X \in S} f(X) = 0$$ for any sphere $$S$$ which passes through at least 4 points of $$M$$. For any 3 given points $$A, B, C$$ in $$M$$, denote by $$\mathcal{S}(A, B, C)$$ the set of all spheres which pass through $$A, B, C$$ and at least one other point of $$M$$, and by $$\vert\mathcal{S}(A, B, C)\vert$$ the number of these spheres. Also, denote by $$\Sigma$$ the sum $$\sum_{X \in M} f(X)$$.

We have

$$
0 = \sum_{S \in \mathcal{S}(A, B, C)} \sum_{X \in S} f(X) = (\vert\mathcal{S}(A, B, C)\vert - 1)(f(A) + f(B) + f(C)) + \Sigma \tag{1}
$$

since the values of $$A, B, C$$ appear $$\vert\mathcal{S}(A, B, C)\vert$$ times each and the other values appear only once.

If there are 3 points $$A, B, C$$ such that $$\vert\mathcal{S}(A, B, C)\vert = 1$$, the proof is finished.

If $$\vert\mathcal{S}(A, B, C)\vert > 1$$ for any distinct points $$A, B, C$$ in $$M$$, we will prove at first that $$\Sigma = 0$$.

Assume that $$\Sigma > 0$$. From (1) it follows that $$f(A) + f(B) + f(C) < 0$$ and summing over all $$\binom{n}{3}$$ possible choices of $$(A, B, C)$$ we obtain that $$\binom{n-1}{2} \Sigma < 0$$, which means $$\Sigma < 0$$ (contradicting the starting assumption). The same reasoning is applied when assuming $$\Sigma < 0$$.

Now, from $$\Sigma = 0$$ and (1), it follows that $$f(A) + f(B) + f(C) = 0$$ for any distinct points $$A, B, C$$ in $$M$$. Taking another point $$D \in M$$, the following equalities take place:

$$
\begin{aligned}
f(A) + f(B) + f(C) &= 0 \\
f(A) + f(B) + f(D) &= 0 \\
f(A) + f(C) + f(D) &= 0 \\
f(B) + f(C) + f(D) &= 0
\end{aligned}
$$

which easily leads to $$f(A) = f(B) = f(C) = f(D) = 0$$, contradicting the definition of $$f$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** We prove a more general statement:

**Lemma.** Let $$k, l \ge 2$$, let $$X$$ be a set of $$\binom{k + l - 4}{k - 2} + 1$$ real numbers. Then either $$X$$ contains an increasing sequence $$\{x_i\}_{i=1}^k \subseteq X$$ of length $$k$$ and

$$
\vert x_{i+1} - x_1\vert \ge 2\vert x_i - x_1\vert \qquad \forall i = 2, \ldots, k - 1,
$$

or $$X$$ contains a decreasing sequence $$\{x_i\}_{i=1}^l \subseteq X$$ of length $$l$$ and

$$
\vert x_{i+1} - x_1\vert \ge 2\vert x_i - x_1\vert \qquad \forall i = 2, \ldots, l - 1.
$$

*Proof of the lemma.* We use induction on $$k + l$$. In case $$k = 2$$ or $$l = 2$$ the lemma is obviously true.

Now let us make the induction step. Let $$m$$ be the minimal element of $$X$$, $$M$$ be its maximal element. Let

$$
X_m = \left\{x \in X : x \le \frac{m + M}{2}\right\}, \qquad X_M = \left\{x \in X : x > \frac{m + M}{2}\right\}.
$$

Since $$\binom{k + l - 4}{k - 2} = \binom{k + (l - 1) - 4}{k - 2} + \binom{(k - 1) + l - 4}{(k - 1) - 2}$$, we can see that either

$$
\vert X_m\vert \ge \binom{(k - 1) + l - 4}{(k - 1) - 2} + 1 \qquad \text{or} \qquad \vert X_M\vert \ge \binom{k + (l - 1) - 4}{k - 2} + 1.
$$

In the first case we apply the inductive assumption to $$X_m$$ and either obtain a decreasing sequence of length $$l$$ with the required properties (in this case the inductive step is made), or obtain an increasing sequence $$\{x_i\}_{i=1}^{k-1} \subseteq X_m$$ of length $$k - 1$$. Then we note that the sequence $$\{x_1, x_2, \ldots, x_{k-1}, M\} \subseteq X$$ has length $$k$$ and all the required properties.

In the case $$\vert X_M\vert \ge \binom{k + (l - 1) - 4}{k - 2} + 1$$ the inductive step is made in a similar way. Thus the lemma is proved.

The reader may check that the number $$\binom{k + l - 4}{k - 2} + 1$$ cannot be smaller in the lemma.
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution 1.** It is clear that the left-hand side is well defined and independent of the order of summation, because we have a sum of the type $$\sum n^{-4}$$, and the branches of the logarithms do not matter because all branches are taken. It is easy to check that the convergence is locally uniform on $$\mathbb{C} \setminus \{0, 1\}$$; therefore, $$f$$ is a holomorphic function on the complex plane, except possibly for isolated singularities at $$0$$ and $$1$$. (We omit the detailed estimates here.)

The function $$\log$$ has its only (simple) zero at $$z = 1$$, so $$f$$ has a quadruple pole at $$z = 1$$.

Now we investigate the behavior near infinity. We have $$\operatorname{Re}(\log(z)) = \log \vert z\vert$$, hence (with $$c := \log \vert z\vert$$)

$$
\begin{aligned}
\left\vert\sum (\log z)^{-4}\right\vert &\le \sum \vert\log z\vert^{-4} = \sum (\log \vert z\vert + 2\pi i n)^{-4} + O(1) \\
&= \int_{-\infty}^{\infty} (c + 2\pi i x)^{-4}\,dx + O(1) \\
&= c^{-4} \int_{-\infty}^{\infty} (1 + 2\pi i x / c)^{-4}\,dx + O(1) \\
&= c^{-3} \int_{-\infty}^{\infty} (1 + 2\pi i t)^{-4}\,dt + O(1) \\
&\le \alpha (\log \vert z\vert)^{-3}
\end{aligned}
$$

for a universal constant $$\alpha$$. Therefore, the infinite sum tends to $$0$$ as $$\vert z\vert \to \infty$$. In particular, the isolated singularity at $$\infty$$ is not essential, but rather has (at least a single) zero at $$\infty$$.

The remaining singularity is at $$z = 0$$. It is readily verified that $$f(1/z) = f(z)$$ (because $$\log(1/z) = -\log(z)$$); this implies that $$f$$ has a zero at $$z = 0$$.

We conclude that the infinite sum is holomorphic on $$\mathbb{C}$$ with at most one pole and without an essential singularity at $$\infty$$, so it is a rational function, i.e. we can write $$f(z) = P(z)/Q(z)$$ for some polynomials $$P$$ and $$Q$$ which we may as well assume coprime. This solves the first part.

Since $$f$$ has a quadruple pole at $$z = 1$$ and no other poles, we have $$Q(z) = (z - 1)^4$$ up to a constant factor which we can as well set equal to $$1$$, and this determines $$P$$ uniquely. Since $$f(z) \to 0$$ as $$z \to \infty$$, the degree of $$P$$ is at most $$3$$, and since $$P(0) = 0$$, it follows that $$P(z) = z(az^2 + bz + c)$$ for yet undetermined complex constants $$a, b, c$$.

There are a number of ways to compute the coefficients $$a, b, c$$, which turn out to be $$a = c = 1/6$$, $$b = 2/3$$. Since $$f(z) = f(1/z)$$, it follows easily that $$a = c$$. Moreover, the fact $$\lim_{z \to 1} (z - 1)^4 f(z) = 1$$ implies $$a + b + c = 1$$ (this fact follows from the observation that at $$z = 1$$, all summands cancel pairwise, except the principal branch which contributes a quadruple pole). Finally, we can calculate

$$
f(-1) = \pi^{-4} \sum_{n\text{ odd}} n^{-4} = 2\pi^{-4} \sum_{n \ge 1\text{ odd}} n^{-4} = 2\pi^{-4} \left(\sum_{n \ge 1} n^{-4} - \sum_{n \ge 1\text{ even}} n^{-4}\right) = \frac{1}{48}.
$$

This implies $$a - b + c = -1/3$$. These three equations easily yield $$a, b, c$$.

Moreover, the function $$f$$ satisfies $$f(z) + f(-z) = 16 f(z^2)$$: this follows because the branches of $$\log(z^2) = \log((-z)^2)$$ are the numbers $$2\log(z)$$ and $$2\log(-z)$$. This observation supplies the two equations $$b = 4a$$ and $$a = c$$, which can be used instead of some of the considerations above.

Another way is to compute $$g(z) = \sum \frac{1}{(\log z)^2}$$ first. In the same way, $$g(z) = \frac{dz}{(z - 1)^2}$$. The unknown coefficient $$d$$ can be computed from $$\lim_{z \to 1} (z - 1)^2 g(z) = 1$$; it is $$d = 1$$. Then the exponent $$2$$ in the denominator can be increased by taking derivatives (see Solution 2). Similarly, one can start with exponent $$3$$ directly.

A more straightforward, though tedious way to find the constants is computing the first four terms of the Laurent series of $$f$$ around $$z = 1$$. For that branch of the logarithm which vanishes at $$1$$, for all $$\vert w\vert < \frac{1}{2}$$ we have

$$
\log(1 + w) = w - \frac{w^2}{2} + \frac{w^3}{3} - \frac{w^4}{4} + O(\vert w\vert^5);
$$

after some computation, one can obtain

$$
\frac{1}{\log(1 + w)^4} = w^{-4} + 2w^{-3} + \frac{7}{6} w^{-2} + \frac{1}{6} w^{-1} + O(1).
$$

The remaining branches of logarithm give a bounded function. So

$$
f(1 + w) = w^{-4} + 2w^{-3} + \frac{7}{6} w^{-2} + \frac{1}{6} w^{-1}
$$

(the remainder vanishes) and

$$
f(z) = \frac{1 + 2(z - 1) + \frac{7}{6}(z - 1)^2 + \frac{1}{6}(z - 1)^3}{(z - 1)^4} = \frac{z(z^2 + 4z + 1)}{6(z - 1)^4}.
$$

**Solution 2.** From the well-known series for the cotangent function,

$$
\lim_{N \to \infty} \sum_{k=-N}^{N} \frac{1}{w + 2\pi i \cdot k} = \frac{i}{2} \cot \frac{iw}{2}
$$

and

$$
\lim_{N \to \infty} \sum_{k=-N}^{N} \frac{1}{\log z + 2\pi i \cdot k} = \frac{i}{2} \cot \frac{i \log z}{2} = \frac{i}{2} \cdot i \frac{e^{2i \cdot \frac{i \log z}{2}} + 1}{e^{2i \cdot \frac{i \log z}{2}} - 1} = \frac{1}{2} + \frac{1}{z - 1}.
$$

Taking derivatives we obtain

$$
\sum \frac{1}{(\log z)^2} = -z \cdot \left(\frac{1}{2} + \frac{1}{z - 1}\right)' = \frac{z}{(z - 1)^2},
$$

$$
\sum \frac{1}{(\log z)^3} = -\frac{z}{2} \cdot \left(\frac{z}{(z - 1)^2}\right)' = \frac{z(z + 1)}{2(z - 1)^3}
$$

and

$$
\sum \frac{1}{(\log z)^4} = -\frac{z}{3} \cdot \left(\frac{z(z + 1)}{2(z - 1)^3}\right)' = \frac{z(z^2 + 4z + 1)}{6(z - 1)^4}.
$$
</details>

<p class="mp-credit">Source: 11th IMC, Skopje, 25–26 July 2004, Day 1, Questions and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

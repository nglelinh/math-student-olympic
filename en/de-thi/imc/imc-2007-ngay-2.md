---
layout: page
title: "IMC 2007, Day 2 (6 August 2007)"
lang: en
permalink: /en/de-thi/imc/imc-2007-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2007, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, 6 August 2007, Blagoevgrad, Bulgaria &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 6 problems, numbered from 1 to 6. The problems and official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a continuous function. Suppose that for every $$c > 0$$, the graph of $$f$$ can be moved to the graph of $$cf$$ using only a translation or a rotation. Does this imply that $$f(x) = ax + b$$ for some real numbers $$a$$ and $$b$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$x, y, z$$ be integers such that $$S = x^4 + y^4 + z^4$$ is divisible by $$29$$. Prove that $$S$$ is divisible by $$29^4$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$C$$ be a nonempty closed bounded subset of $$\mathbb{R}$$, and let $$f : C \to C$$ be a continuous nondecreasing function. Prove that there exists $$p \in C$$ such that $$f(p) = p$$.

*(A set is closed if its complement is a union of open intervals. A function $$g$$ is nondecreasing if $$g(x) \leqslant g(y)$$ for all $$x \leqslant y$$.)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$n > 1$$ be an odd positive integer and let $$A = (a_{ij})_{i, j = 1, \ldots, n}$$ be the $$n \times n$$ matrix defined by

$$
a_{ij} = \begin{cases}
2 & \text{if } i = j, \\
1 & \text{if } i - j \equiv \pm 2 \pmod{n}, \\
0 & \text{otherwise.}
\end{cases}
$$

Find $$\det A$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** For each positive integer $$k$$, find the smallest integer $$n_k$$ such that there exist real $$n_k \times n_k$$ matrices $$A_1, A_2, \ldots, A_k$$ satisfying:

(1) $$A_1^2 = A_2^2 = \cdots = A_k^2 = 0$$,

(2) $$A_i A_j = A_j A_i$$ for all $$1 \leqslant i, j \leqslant k$$, and

(3) $$A_1 A_2 \cdots A_k \neq 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$f \neq 0$$ be a polynomial with real coefficients. Define the sequence $$f_0, f_1, f_2, \ldots$$ by $$f_0 = f$$ and $$f_{n+1} = f_n + f'_n$$ for all $$n \geqslant 0$$. Prove that there exists $$N$$ such that for every $$n \geqslant N$$, all roots of $$f_n$$ are real.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** **No.** The function $$f(x) = e^x$$ also satisfies this property, because $$c e^x = e^{x + \log c}$$ is obtained from the graph of $$e^x$$ by a horizontal translation.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** We claim that $$29 \mid x, y, z$$, from which $$29^4 \mid x^4 + y^4 + z^4$$ follows immediately.

Suppose to the contrary that $$29$$ does not divide all three of $$x, y, z$$. By symmetry, assume $$29 \nmid x$$. Choose $$w \in \mathbb{Z}$$ with $$xw \equiv 1 \pmod{29}$$. Multiplying by $$w^4$$ preserves divisibility by $$29$$, so we may assume $$x \equiv 1 \pmod{29}$$. Thus we must solve

$$
y^4 \equiv -1 - z^4 \pmod{29}.
$$

The fourth powers modulo $$29$$ are exactly the eight residue classes:

$$
\begin{aligned}
0 &\equiv 0^4, \\
1 &\equiv 1^4 \equiv 12^4 \equiv 17^4 \equiv 28^4 \pmod{29}, \\
7 &\equiv 8^4 \equiv 9^4 \equiv 20^4 \equiv 21^4 \pmod{29}, \\
16 &\equiv 2^4 \equiv 5^4 \equiv 24^4 \equiv 27^4 \pmod{29}, \\
20 &\equiv 6^4 \equiv 14^4 \equiv 15^4 \equiv 23^4 \pmod{29}, \\
23 &\equiv 3^4 \equiv 7^4 \equiv 22^4 \equiv 26^4 \pmod{29}, \\
24 &\equiv 4^4 \equiv 10^4 \equiv 19^4 \equiv 25^4 \pmod{29}, \\
25 &\equiv 11^4 \equiv 13^4 \equiv 16^4 \equiv 18^4 \pmod{29}.
\end{aligned}
$$

The values of $$-1 - z^4 \pmod{29}$$ are $$28, 27, 21, 12, 8, 5, 4, 3$$, none of which is a fourth power modulo $$29$$. Contradiction.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** Suppose for contradiction that $$f(x) \neq x$$ for all $$x \in C$$. Let $$a = \min C$$ and $$b = \max C$$; since $$C$$ is nonempty, closed, and bounded, we have $$a, b \in C$$. By assumption, $$f(a) > a$$ and $$f(b) < b$$.

Define $$p = \sup\{x \in C : f(x) > x\}$$. Because $$C$$ is closed, $$p \in C$$; because $$f$$ is continuous, $$f(p) \geqslant p$$, and since $$f(p) \neq p$$, we have $$f(p) > p$$. By the definition of $$p$$, every $$x \in C$$ with $$x > p$$ satisfies $$f(x) < x$$. Applying this to $$x = f(p) \in C$$ gives $$f(f(p)) < f(p)$$, contradicting the fact that $$f$$ is nondecreasing.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Observe that $$A = B^2$$, where $$B = (b_{ij})$$ is the $$n \times n$$ matrix given by

$$
b_{ij} = \begin{cases}
1 & \text{if } i - j \equiv \pm 1 \pmod{n}, \\
0 & \text{otherwise.}
\end{cases}
$$

Thus it suffices to show $$\det B = 2$$, which gives $$\det A = (\det B)^2 = 4$$.

*(For $$n = 3$$, $$\det B = \begin{vmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{vmatrix} = 2$$.)*

For general odd $$n$$, expand $$\det B$$ along the first row, and then expand both resulting determinants along their first columns:

$$
\begin{aligned}
\det B &= \begin{vmatrix}
0 & 1 & & & & 1 \\
1 & 0 & 1 & & & \\
& 1 & 0 & 1 & & \\
& & 1 & \ddots & \ddots & \\
& & & \ddots & 0 & 1 \\
& & & & 1 & 0 & 1 \\
1 & & & & & 1 & 0
\end{vmatrix}
= -\begin{vmatrix}
1 & 1 & & & & \\
& 0 & 1 & & & \\
& 1 & \ddots & \ddots & & \\
& & \ddots & 0 & 1 & \\
& & & 1 & 0 & 1 \\
1 & & & & 1 & 0
\end{vmatrix}
+ \begin{vmatrix}
1 & 0 & 1 & & & \\
& 1 & 0 & 1 & & \\
& & 1 & \ddots & \ddots & \\
& & & \ddots & 0 & 1 \\
& & & & 1 & 0 \\
1 & & & & & 1
\end{vmatrix} \\
&= -\left(
\begin{vmatrix}
0 & 1 & & & \\
1 & \ddots & \ddots & & \\
& \ddots & 0 & 1 & \\
& & 1 & 0 & 1 \\
& & & 1 & 0
\end{vmatrix}
- \begin{vmatrix}
1 & & & & \\
0 & 1 & & & \\
1 & \ddots & \ddots & & \\
& \ddots & 0 & 1 & \\
& & 1 & 0 & 1
\end{vmatrix}
\right)
+ \left(
\begin{vmatrix}
1 & 0 & 1 & & \\
& 1 & \ddots & \ddots & \\
& & \ddots & 0 & 1 \\
& & & 1 & 0 \\
& & & & 1
\end{vmatrix}
- \begin{vmatrix}
0 & 1 & & & \\
1 & 0 & 1 & & \\
& 1 & \ddots & \ddots & \\
& & \ddots & 0 & 1 \\
& & & 1 & 0
\end{vmatrix}
\right) \\
&= -(0 - 1) + (1 - 0) = 2.
\end{aligned}
$$

Here the second and third determinants are lower/upper triangular with all diagonal entries equal to $$1$$, while in the first and fourth matrices (of odd size $$n - 2$$) we have $$\text{row}_1 - \text{row}_3 + \text{row}_5 - \cdots \pm \text{row}_{n-2} = \vec{0}$$, so their determinants vanish. Hence $$\det B = 2$$ and $$\det A = 4$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** The answer is $$n_k = 2^k$$.

*Construction ($$n_k \leqslant 2^k$$):* Let $$V$$ be the $$2^k$$-dimensional real vector space with basis $$\{[S] : S \subseteq \{1, 2, \ldots, k\}\}$$. For each $$i \in \{1, \ldots, k\}$$, define $$A_i \in \operatorname{End}(V)$$ by

$$
A_i[S] = \begin{cases}
0 & \text{if } i \in S, \\
[S \cup \{i\}] & \text{if } i \notin S.
\end{cases}
$$

Then $$A_i^2 = 0$$ and $$A_i A_j = A_j A_i$$ for all $$i, j$$, while $$A_1 A_2 \cdots A_k[\varnothing] = [\{1, 2, \ldots, k\}] \neq 0$$.

*Lower bound ($$n_k \geqslant 2^k$$):* Suppose $$A_1, \ldots, A_k$$ are real $$n \times n$$ matrices satisfying (1)–(3), and choose $$v \in \mathbb{R}^n$$ such that $$A_1 A_2 \cdots A_k v \neq 0$$. Let $$\mathcal{P}$$ be the power set of $$\{1, \ldots, k\}$$. For each $$X = \{x_1, \ldots, x_r\} \in \mathcal{P}$$, put $$A_X = A_{x_1} \cdots A_{x_r}$$ (with $$A_\varnothing = I$$), $$v_X = A_X v$$, and $$\bar{X} = \{1, \ldots, k\} \setminus X$$.

We prove that $$\{v_X : X \in \mathcal{P}\}$$ is linearly independent. Suppose $$\sum_{Y \in \mathcal{P}} c_Y v_Y = 0$$ is a nontrivial linear relation, and choose $$X$$ of minimal cardinality among all $$Y$$ with $$c_Y \neq 0$$. Apply $$A_{\bar{X}}$$ to both sides:
- For any $$Y \neq X$$ with $$c_Y \neq 0$$, we have $$\lvert Y \rvert \geqslant \lvert X \rvert$$ and $$Y \neq X$$, so there exists $$y \in Y \setminus X = Y \cap \bar{X}$$. By commutativity and $$A_y^2 = 0$$, $$A_{\bar{X}} v_Y = A_{\bar{X} \setminus \{y\}} A_y^2 v_{Y \setminus \{y\}} = 0$$.
- For $$Y = X$$, $$A_{\bar{X}} v_X = A_1 A_2 \cdots A_k v \neq 0$$.

Hence $$c_X A_1 A_2 \cdots A_k v = 0$$, so $$c_X = 0$$, a contradiction. Therefore $$n \geqslant \lvert \mathcal{P} \rvert = 2^k$$.
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** We use two lemmas.

**Lemma 1.** For a polynomial $$g$$, let $$d(g)$$ be the minimum distance between any two distinct real roots of $$g$$ ($$d(g) = \infty$$ if $$g$$ has at most one real root). If $$g$$ and $$g + g'$$ both have degree $$k \geqslant 2$$ and $$k$$ distinct real roots, then $$d(g + g') \geqslant d(g)$$.

*Proof.* Let $$x_1 < x_2 < \cdots < x_k$$ be the roots of $$g$$. Suppose for contradiction that $$g + g'$$ has two roots $$a, b$$ with $$0 < b - a < d(g)$$. Then $$a, b$$ are not roots of $$g$$, and

$$
\frac{g'(a)}{g(a)} = \frac{g'(b)}{g(b)} = -1. \tag{1}
$$

Since $$\frac{g'}{g} = \sum_{i=1}^k \frac{1}{x - x_i}$$ is strictly decreasing between consecutive roots of $$g$$, there is some $$j$$ with $$a < x_j < b$$. For every $$i = 1, \ldots, k - 1$$, $$x_{i+1} - x_i \geqslant d(g) > b - a$$, so $$a - x_i > b - x_{i+1}$$. Both sides are negative for $$i < j$$ and positive for $$i \geqslant j$$; in either case $$\frac{1}{a - x_i} < \frac{1}{b - x_{i+1}}$$. Hence

$$
\frac{g'(a)}{g(a)} = \sum_{i=1}^{k-1} \frac{1}{a - x_i} + \underbrace{\frac{1}{a - x_k}}_{< 0} < \sum_{i=1}^{k-1} \frac{1}{b - x_{i+1}} + \underbrace{\frac{1}{b - x_1}}_{> 0} = \frac{g'(b)}{g(b)},
$$

contradicting (1). $$\square$$

Now let $$m = \deg f$$. We prove by induction on $$m$$ that $$f_n$$ has $$m$$ distinct real roots for all sufficiently large $$n$$. The cases $$m = 0, 1$$ are trivial, so assume $$m \geqslant 2$$ and (by scaling) that $$f$$ is monic.

Since $$(f_n)' = (f')_n$$, by the induction hypothesis we may discard finitely many initial terms and assume $$f'_n$$ has $$m - 1$$ distinct real roots for all $$n$$, ordered as

$$
x_1^{(n)} > x_2^{(n)} > \cdots > x_{m-1}^{(n)}.
$$

Thus $$f_n$$ has local minima at $$x_1^{(n)}, x_3^{(n)}, \ldots$$ and local maxima at $$x_2^{(n)}, x_4^{(n)}, \ldots$$. Applying Rolle's theorem to $$e^x f'_n(x)$$ shows that $$f'_{n+1} = f'_n + f''_n$$ has at least one root in each of the $$m - 1$$ intervals $$(x_{i+1}^{(n)}, x_i^{(n)})$$ and $$(-\infty, x_{m-1}^{(n)})$$. Since $$\deg f'_{n+1} = m - 1$$, it has *exactly one* root in each, giving the interlacing

$$
x_1^{(n)} > x_1^{(n+1)} > x_2^{(n)} > x_2^{(n+1)} > x_3^{(n)} > x_3^{(n+1)} > \cdots \tag{2}
$$

**Lemma 2.** We have $$\lim_{n \to \infty} f_n(x_j^{(n)}) = -\infty$$ for odd $$j$$, and $$\lim_{n \to \infty} f_n(x_j^{(n)}) = +\infty$$ for even $$j$$.

Lemma 2 immediately finishes the proof: for large enough $$n$$, all local maxima of $$f_n$$ are positive and all local minima are negative, so together with the behavior at $$\pm\infty$$, $$f_n$$ has $$m$$ distinct real roots.

*Proof of Lemma 2.* Let $$d = \min\{d(f'), 1\}$$; by Lemma 1, $$d(f'_n) \geqslant d$$ for all $$n$$. Set $$\varepsilon = \frac{(m - 1) d^{m-1}}{m^{m-1}} > 0$$. We show that

$$
f_{n+1}(x_j^{(n+1)}) \geqslant f_n(x_j^{(n)}) + \varepsilon \quad \text{for even } j. \tag{3}
$$

(The odd-$$j$$ case is analogous.) Write $$f = f_n$$, $$b = x_j^{(n)}$$, and pick $$a$$ with $$d \leqslant b - a \leqslant 1$$ such that $$f'$$ has no root in $$(a, b)$$. Define $$\xi \in (a, b)$$ by $$b - \xi = \frac{1}{m}(b - a)$$. Then (grouping roots $$< a$$ and $$> b$$):

$$
\frac{f''(\xi)}{f'(\xi)} = \sum_{i=1}^{m-1} \frac{1}{\xi - x_i^{(n)}} < (m - 1)\frac{1}{\xi - a} + \frac{1}{\xi - b} = 0,
$$

where the equality holds by definition of $$\xi$$. Since $$f' > 0$$ on $$(a, b)$$ and $$f''/f'$$ is strictly decreasing there, $$f'' < 0$$ on $$(\xi, b)$$, so $$f'$$ decreases on $$(\xi, b)$$. Thus

$$
f(b) - f(\xi) = \int_\xi^b f'(t)\,\mathrm{d}t \leqslant (b - \xi) f'(\xi),
$$

which gives

$$
\begin{aligned}
f(\xi) + f'(\xi) &\geqslant f(b) + \bigl(1 - (b - \xi)\bigr) f'(\xi) \\
&= f(b) + \left(1 - \frac{1}{m}(b - a)\right) f'(\xi) \\
&\geqslant f(b) + \left(1 - \frac{1}{m}\right) f'(\xi).
\end{aligned}
$$

Because $$f$$ is monic of degree $$m$$,

$$
f'(\xi) = \lvert f'(\xi) \rvert = m \prod_{i=1}^{m-1} \lvert \xi - x_i^{(n)} \rvert \geqslant m \lvert \xi - b \rvert^{m-1} \geqslant \frac{d^{m-1}}{m^{m-2}}.
$$

Combining the last two inequalities yields $$f(\xi) + f'(\xi) \geqslant f(b) + \varepsilon$$. Since $$f_{n+1} = f + f'$$ achieves its local maximum in $$(a, b)$$ at $$x_j^{(n+1)}$$, we obtain $$f_{n+1}(x_j^{(n+1)}) \geqslant f(\xi) + f'(\xi) \geqslant f(b) + \varepsilon$$, proving (3). $$\square$$
</details>

<p class="mp-credit">Source: IMC 2007, Blagoevgrad, Bulgaria, Day 2, August 6, 2007, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

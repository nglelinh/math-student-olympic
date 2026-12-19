---
layout: page
title: "IMC 2007, Day 1 (5 August 2007)"
lang: en
permalink: /en/de-thi/imc/imc-2007-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2007, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 1, 5 August 2007, Blagoevgrad, Bulgaria &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper consists of 6 problems, numbered from 1 to 6. The problems and official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$f$$ be a polynomial of degree $$2$$ with integer coefficients. Suppose that $$f(k)$$ is divisible by $$5$$ for every integer $$k$$. Prove that all coefficients of $$f$$ are divisible by $$5$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$n \geqslant 2$$ be an integer. What are the minimal and maximal possible ranks of an $$n \times n$$ matrix whose $$n^2$$ entries are precisely the integers $$1, 2, \ldots, n^2$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Call a polynomial $$P(x_1, \ldots, x_k)$$ *good* if there exist real $$2 \times 2$$ matrices $$A_1, \ldots, A_k$$ such that

$$
P(x_1, \ldots, x_k) = \det\left(\sum_{i=1}^k x_i A_i\right).
$$

Find all values of $$k$$ for which every homogeneous polynomial of degree $$2$$ in $$k$$ variables is good.

*(A polynomial is homogeneous if all its terms have the same total degree.)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$G$$ be a finite group. For subsets $$U, V, W \subset G$$, let $$N_{UVW}$$ be the number of triples $$(x, y, z) \in U \times V \times W$$ such that $$xyz$$ is the identity element.

If $$G$$ is partitioned into three pairwise disjoint subsets $$A, B, C$$, prove that $$N_{ABC} = N_{CBA}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$n$$ be a positive integer and $$a_1, \ldots, a_n$$ be arbitrary integers. Suppose $$f : \mathbb{Z} \to \mathbb{R}$$ satisfies $$\sum_{i=1}^n f(k + a_i \ell) = 0$$ for all integers $$k, \ell$$ with $$\ell \neq 0$$. Prove that $$f = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** How many nonzero coefficients can a polynomial $$P(z)$$ with integer coefficients have if $$\lvert P(z) \rvert \leqslant 2$$ for every complex number $$z$$ with $$\lvert z \rvert = 1$$?
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution 1.** Write $$f(x) = ax^2 + bx + c$$. Evaluating at $$x = 0, 1, -1$$ gives $$5 \mid c$$, $$5 \mid a + b + c$$, and $$5 \mid a - b + c$$. Hence $$5 \mid f(1) + f(-1) - 2f(0) = 2a$$ and $$5 \mid f(1) - f(-1) = 2b$$. Since $$\gcd(2, 5) = 1$$, all three coefficients $$a, b, c$$ are divisible by $$5$$.

**Solution 2.** Regard $$f$$ as a polynomial over $$\mathbb{F}_5$$. It has $$5$$ roots while its degree is at most $$2$$. Therefore $$f \equiv 0 \pmod{5}$$, so every coefficient is divisible by $$5$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** The minimal rank is $$2$$ and the maximal rank is $$n$$.

(i) *Lower bound:* Let $$A = [a_{ij}]$$ contain $$1, 2, \ldots, n^2$$. Permuting rows and columns (which preserves rank), we may assume $$1 = a_{11} < a_{21} < \cdots < a_{n1}$$ and $$a_{11} < a_{12} < \cdots < a_{1n}$$. Thus $$a_{n1} \geqslant n$$ and $$a_{1n} \geqslant n$$, with at least one inequality strict. Then

$$
\det \begin{bmatrix} a_{11} & a_{1n} \\ a_{n1} & a_{nn} \end{bmatrix} = a_{nn} - a_{1n} a_{n1} < 1 \cdot n^2 - n \cdot n = 0,
$$

so $$\operatorname{rk}(A) \geqslant 2$$.

(ii) *Rank $$2$$ is achievable:* Take

$$
T = \begin{bmatrix}
1 & 2 & \ldots & n \\
n + 1 & n + 2 & \ldots & 2n \\
\vdots & \vdots & \ddots & \vdots \\
n^2 - n + 1 & n^2 - n + 2 & \ldots & n^2
\end{bmatrix}.
$$

Its $$i$$-th row is $$(1, 2, \ldots, n) + n(i - 1)(1, 1, \ldots, 1)$$, so all rows lie in a $$2$$-dimensional subspace. Together with (i), $$\operatorname{rk}(T) = 2$$.

(iii) *Rank $$n$$ is achievable:* Place odd integers along the main diagonal (there are $$\lceil n^2/2 \rceil \geqslant n$$ of them), place only even integers strictly above the diagonal (there are $$\lfloor n^2/2 \rfloor \geqslant \binom{n}{2}$$ of them), and arrange the remaining entries arbitrarily below the diagonal. In the Leibniz expansion of $$\det A$$, every non-identity permutation picks at least one entry above the diagonal (hence even), while the identity permutation gives a product of odd entries (hence odd). Thus $$\det A$$ is odd, so $$\det A \neq 0$$ and $$\operatorname{rk}(A) = n$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** The answer is $$k = 1$$ and $$k = 2$$.

- For $$k = 1$$, $$P(x) = \alpha x^2 = \det(x A_1)$$ with $$A_1 = \begin{pmatrix} 1 & 0 \\ 0 & \alpha \end{pmatrix}$$.
- For $$k = 2$$, $$P(x, y) = \alpha x^2 + \beta y^2 + \gamma xy = \det(x A_1 + y A_2)$$ with $$A_1 = \begin{pmatrix} 1 & 0 \\ 0 & \alpha \end{pmatrix}$$ and $$A_2 = \begin{pmatrix} 0 & \beta \\ -1 & \gamma \end{pmatrix}$$.

For $$k \geqslant 3$$, consider $$P(x_1, \ldots, x_k) = \sum_{i=1}^k x_i^2$$. Suppose for contradiction that $$P(x_1, \ldots, x_k) = \det\left(\sum_{i=1}^k x_i A_i\right)$$ for some real $$2 \times 2$$ matrices $$A_1, \ldots, A_k$$. Their first columns are $$k \geqslant 3$$ vectors in $$\mathbb{R}^2$$, hence linearly dependent. Thus there exists a nonzero tuple $$(y_1, \ldots, y_k)$$ such that the first column of $$\sum_{i=1}^k y_i A_i$$ is zero. Then $$\det\left(\sum_{i=1}^k y_i A_i\right) = 0$$, contradicting $$P(y_1, \ldots, y_k) = \sum_{i=1}^k y_i^2 > 0$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Note three basic properties for subsets $$U, V, W \subset G$$:
1. For every $$(x, y) \in U \times V$$, there is a unique $$z = (xy)^{-1} \in G$$ with $$xyz = e$$, so $$N_{UVG} = \lvert U \rvert \cdot \lvert V \rvert$$.
2. Since $$xyz = e \iff yzx = e \iff zxy = e$$, we have $$N_{UVW} = N_{VWU} = N_{WUV}$$.
3. If $$W = W_1 \sqcup W_2 \sqcup W_3$$ is a disjoint union, then $$N_{UVW} = N_{UVW_1} + N_{UVW_2} + N_{UVW_3}$$.

Applying these gives

$$
N_{ABC} = N_{ABG} - N_{ABA} - N_{ABB} = \lvert A \rvert \cdot \lvert B \rvert - N_{BAA} - N_{BAB} = N_{BAG} - N_{BAA} - N_{BAB} = N_{BAC} = N_{CBA}.
$$
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** Define the subset $$\mathcal{I} \subset \mathbb{R}[X]$$ by

$$
\mathcal{I} = \left\{P(X) = \sum_{j=0}^m b_j X^j : \sum_{j=0}^m b_j f(k + j\ell) = 0 \quad \forall k, \ell \in \mathbb{Z},\ \ell \neq 0\right\}.
$$

Then $$\mathcal{I}$$ is a vector subspace of $$\mathbb{R}[X]$$, and it is closed under multiplication by $$X$$ (shifting $$k \mapsto k + \ell$$), so $$\mathcal{I}$$ is an ideal of $$\mathbb{R}[X]$$.

Put $$M = \max(0, -\min_i a_i)$$. Then $$R(X) = \sum_{i=1}^n X^{a_i + M} \in \mathbb{R}[X]$$ belongs to $$\mathcal{I}$$ (shifting $$k \mapsto k - M\ell$$) and is nonzero since $$R(1) = n \neq 0$$. Because $$\mathbb{R}[X]$$ is a PID, $$\mathcal{I} = (Q)$$ for some nonzero polynomial $$Q$$.

If $$Q$$ is a nonzero constant, then $$1 \in \mathcal{I}$$, forcing $$f = 0$$. Otherwise $$\deg Q \geqslant 1$$, so $$Q$$ has a complex root $$c$$. Moreover, $$Q(0) \neq 0$$: if $$Q(X) = X^r Q_1(X)$$ with $$r > 0$$, then $$Q_1 \in \mathcal{I}$$ (shifting $$k \mapsto k - r\ell$$), contradicting that $$Q$$ generates $$\mathcal{I}$$.

For every integer $$m \geqslant 1$$, replacing $$\ell$$ by $$m\ell \neq 0$$ shows $$Q(X^m) \in \mathcal{I}$$, so $$Q(X) \mid Q(X^m)$$. Hence $$c, c^2, c^3, \ldots$$ are all roots of $$Q$$. Since $$Q$$ has finitely many roots and $$c \neq 0$$, we must have $$c^N = 1$$ for some $$N \geqslant 1$$. Therefore $$Q(1) = 0$$, which implies $$P(1) = 0$$ for every $$P \in \mathcal{I}$$, contradicting $$R(1) = n \neq 0$$. Thus $$Q$$ is a nonzero constant and $$f = 0$$.
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** The possible numbers of nonzero coefficients are $$0, 1$$, and $$2$$, achieved by $$P_0(z) = 0$$, $$P_1(z) = 1$$, and $$P_2(z) = 1 + z$$.

Let $$P(z) = a_0 + a_1 z + \cdots + a_n z^n \in \mathbb{Z}[z]$$ satisfy $$\lvert P(z) \rvert \leqslant 2$$ on the unit circle, and assume $$P$$ has at least two nonzero coefficients. Dividing by a power of $$z$$ and negating if necessary (preserving $$\lvert P(z) \rvert$$ on $$\lvert z \rvert = 1$$), we may assume $$a_0 > 0$$ and $$a_n \neq 0$$ with $$n \geqslant 1$$.

Set $$Q(z) = a_1 z + \cdots + a_{n-1} z^{n-1}$$. Consider the $$n$$ points on the unit circle where $$a_n w_k^n = \lvert a_n \rvert$$:

$$
w_k = \begin{cases}
e^{2k\pi i/n} & \text{if } a_n > 0, \\
e^{(2k + 1)\pi i/n} & \text{if } a_n < 0
\end{cases} \qquad (k = 0, 1, \ldots, n - 1).
$$

For each $$1 \leqslant j \leqslant n - 1$$, $$\sum_{k=0}^{n-1} (e^{2j\pi i/n})^k = 0$$, so

$$
\sum_{k=0}^{n-1} Q(w_k) = \sum_{j=1}^{n-1} a_j w_0^j \sum_{k=0}^{n-1} (e^{2j\pi i/n})^k = 0.
$$

Averaging $$P$$ over $$w_0, \ldots, w_{n-1}$$ gives

$$
2 \geqslant \frac{1}{n} \sum_{k=0}^{n-1} \lvert P(w_k) \rvert \geqslant \left\lvert \frac{1}{n} \sum_{k=0}^{n-1} P(w_k) \right\rvert = a_0 + \lvert a_n \rvert \geqslant 2.
$$

Hence $$a_0 = \lvert a_n \rvert = 1$$ and $$\lvert 2 + Q(w_k) \rvert = 2$$ for all $$k$$. Every $$Q(w_k)$$ lies on the circle $$\lvert 2 + z \rvert = 2$$ (so $$\operatorname{Re} Q(w_k) \leqslant 0$$, with equality only at $$Q(w_k) = 0$$), while $$\sum_{k=0}^{n-1} Q(w_k) = 0$$. Therefore $$Q(w_k) = 0$$ for all $$n$$ distinct points $$w_k$$. Since $$\deg Q \leqslant n - 1$$, we conclude $$Q \equiv 0$$, so $$P(z) = a_0 + a_n z^n$$ has exactly two nonzero coefficients.

*Remark.* By Parseval's formula,

$$
\lvert a_0 \rvert^2 + \cdots + \lvert a_n \rvert^2 = \frac{1}{2\pi} \int_0^{2\pi} \lvert P(e^{it}) \rvert^2 \,\mathrm{d}t \leqslant 4,
$$

which immediately limits the number of nonzero coefficients to at most $$4$$ (and forces them to be $$\pm 1$$ whenever there are at least two).
</details>

<p class="mp-credit">Source: IMC 2007, Blagoevgrad, Bulgaria, Day 1, August 5, 2007, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

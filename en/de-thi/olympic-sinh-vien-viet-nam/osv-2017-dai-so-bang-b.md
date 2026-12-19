---
layout: page
title: "Vietnam Student Mathematics Olympiad 2017, Algebra Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2017-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2017, Algebra Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 25th Student and Pupil Mathematics Olympiad, Phú Yên, 2017 &middot; Official exam &middot; Algebra, Division B &middot; 4 problems &middot; 180 minutes
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Algebra Division B exam has 4 problems. Below are the problems and the solutions of all 4 problems, following the proceedings.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let the sequence $$(x_n)$$ be defined as follows: $$x_1 = 3$$, $$x_2 = 7$$, and for $$n \geqslant 3$$, $$x_n$$ is the determinant of the following $$n \times n$$ matrix

$$
x_n = \begin{vmatrix}
3 & 2 & 0 & 0 & \ldots & 0 & 0 & 0 & 0 \\
1 & 3 & 2 & 0 & \ldots & 0 & 0 & 0 & 0 \\
0 & 1 & 3 & 2 & \ldots & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 3 & \ldots & 0 & 0 & 0 & 0 \\
\ldots & \ldots & \ldots & \ldots & \ddots & \ldots & \ldots & \ldots & \ldots \\
0 & 0 & 0 & 0 & \ldots & 3 & 2 & 0 & 0 \\
0 & 0 & 0 & 0 & \ldots & 1 & 3 & 2 & 0 \\
0 & 0 & 0 & 0 & \ldots & 0 & 1 & 3 & 2 \\
0 & 0 & 0 & 0 & \ldots & 0 & 0 & 1 & 3
\end{vmatrix}.
$$

(a) (2 points) Compute $$x_5$$.

(b) (3 points) Prove that $$x_n = 3x_{n-1} - 2x_{n-2}$$ for every $$n \geqslant 3$$.

(c) (3 points) Prove that for every $$n > 0$$, $$x_n + 1$$ is a natural number and a power of 2.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** (8 points) Solve and discuss the following system in the real unknowns $$x, y, z$$, depending on the parameter $$m \in \mathbb{R}$$:

$$
\begin{cases}
x + y + (1 - m)z = 2 + m \\
(1 + m)x - y + 2z = 0 \\
2x - my + 3z = 2 + m.
\end{cases}
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Mr. V plants 30 trees along the boundary of a rectangular garden of size $$20\text{m} \times 40\text{m}$$ (see Figure 1; the longer sides are $$AD = BC = 40\text{m}$$), with neighbouring trees $$4\text{m}$$ apart. When the trees are old enough to be harvested, Mr. V wants to cut down some of them to sell. In how many ways can he choose the trees to cut if:

(a) (3 points) He wants to cut 2 trees that are not adjacent, among the 11 trees on the side $$BC$$.

(b) (4 points) He wants to cut 4 of the 30 trees so that no 3 consecutive trees are cut.

(c) (2 points) He wants to cut 5 of the 30 trees so that between any two cut trees, going in either direction around the garden, there are always at least two trees that are not cut.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2017-ds-a3-vuon-cay-en.svg' | relative_url }}" alt="Rectangular garden ABCD with 30 trees planted along its boundary, longer sides AD and BC">
  <figcaption>Figure 1: 30 trees planted along the boundary of the garden $ABCD$, whose longer sides are $AD = BC = 40\text{m}$, with neighbouring trees $4\text{m}$ apart.</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem 4.** (5 points) Find all polynomials $$P(x)$$ with real coefficients and of degree 100 such that the derivative $$P'(x)$$ divides $$P(x)$$, that is, there is a polynomial $$Q(x)$$ with real coefficients satisfying $$Q(x)P'(x) = P(x)$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**(a)** Direct computation gives $$x_3 = 15$$, $$x_4 = 31$$ and $$x_5 = 63$$.

**(b)** Expanding by the first row (Laplace expansion):

$$
x_n = 3 \begin{vmatrix}
3 & 2 & 0 & \ldots & 0 & 0 & 0 & 0 \\
1 & 3 & 2 & \ldots & 0 & 0 & 0 & 0 \\
\ldots & \ldots & \ldots & \ddots & \ldots & \ldots & \ldots & \ldots \\
0 & 0 & 0 & \ldots & 1 & 3 & 2 & 0 \\
0 & 0 & 0 & \ldots & 0 & 1 & 3 & 2 \\
0 & 0 & 0 & \ldots & 0 & 0 & 1 & 3
\end{vmatrix}
- 2 \begin{vmatrix}
1 & 2 & 0 & 0 & \ldots & 0 & 0 & 0 & 0 \\
0 & 3 & 2 & 0 & \ldots & 0 & 0 & 0 & 0 \\
0 & 1 & 3 & 2 & \ldots & 0 & 0 & 0 & 0 \\
\ldots & \ldots & \ldots & \ldots & \ddots & \ldots & \ldots & \ldots & \ldots \\
0 & 0 & 0 & 0 & \ldots & 1 & 3 & 2 & 0 \\
0 & 0 & 0 & 0 & \ldots & 0 & 1 & 3 & 2 \\
0 & 0 & 0 & 0 & \ldots & 0 & 0 & 1 & 3
\end{vmatrix}.
$$

The first determinant equals $$x_{n-1}$$. Expanding the second determinant along its first column gives a determinant of the same form of order $$n - 2$$, so it equals $$x_{n-2}$$. Hence

$$
x_n = 3x_{n-1} - 2x_{n-2}.
$$

**(c)** From $$x_n = 3x_{n-1} - 2x_{n-2}$$ we get $$x_n - x_{n-1} = 2(x_{n-1} - x_{n-2})$$. Thus

$$
x_n - x_{n-1} = 2(x_{n-1} - x_{n-2}) = 4(x_{n-2} - x_{n-3}) = \cdots = 2^{n-2}(x_2 - x_1) = 2^{n-2}(7 - 3) = 2^n.
$$

Therefore

$$
x_n - 3 = x_n - x_1 = (x_n - x_{n-1}) + \cdots + (x_2 - x_1) = 2^n + \cdots + 2^2
$$

and so $$x_n = 2^n + \cdots + 2^2 + 2 + 1 = 2^{n+1} - 1$$, that is,

$$
x_n + 1 = 2^{n+1}
$$

for every $$n$$.

</details>

<details markdown="1">
<summary>Problem 2</summary>

Keep equation (1), add equation (1) to equation (2), and add $$m$$ times equation (1) to equation (3). We obtain the equivalent system

$$
\begin{cases}
x + y + (1 - m)z = 2 + m \\
(2 + m)x + (3 - m)z = 2 + m \\
(2 + m)x + (3 + m - m^2)z = (2 + m)(m + 1).
\end{cases}
$$

Subtracting equation (2) from equation (3) gives

$$
\begin{cases}
x + y + (1 - m)z = 2 + m \\
(2 + m)x + (3 - m)z = 2 + m \\
(2m - m^2)z = (2 + m)m.
\end{cases}
$$

**Case 1:** if $$m = 0$$, the system has infinitely many solutions

$$
\begin{cases}
x = -\dfrac{3}{2}z + 1 \\[4pt]
y = \dfrac{1}{2}z + 1 \\[4pt]
z \in \mathbb{R}.
\end{cases}
$$

**Case 2:** if $$m = 2$$, the system leads to $$0 \cdot z = 8$$, so it has no solution.

**Case 3:** if $$m = -2$$, the system has infinitely many solutions

$$
\begin{cases}
x \in \mathbb{R} \\
y = -x \\
z = 0.
\end{cases}
$$

**Case 4:** if $$m \ne 0, 2, -2$$, the system has the unique solution

$$
x = \frac{1}{m - 2}, \qquad y = \frac{m + 3}{2 - m}, \qquad z = \frac{m + 2}{2 - m}.
$$

</details>

<details markdown="1">
<summary>Problem 3</summary>

**(a)** There are $$\binom{11}{2} = 55$$ ways to choose 2 trees among 11 trees. Among them, 10 choices consist of 2 adjacent trees. So there are $$55 - 10 = 45$$ ways that meet the requirement.

**(b)** There are $$\binom{30}{4}$$ ways to cut any 4 of the 30 trees. Exactly 30 of them cut 4 trees that are all consecutive. Now count the ways in which exactly 3 of the 4 cut trees are consecutive. There are 30 ways to choose 3 consecutive trees. For each such choice there are exactly 25 ways to choose the fourth tree so that it is not adjacent to those 3 trees. So there are $$30 \times 25$$ ways to cut 4 trees of which exactly 3 are consecutive. Hence the required number of ways is

$$
\binom{30}{4} - 30 - 30 \times 25 = 27405 - 30 - 750 = 26625.
$$

**(c)** Mark any 2 consecutive trees. There are 2 cases.

- **One of the two marked trees is cut.** Then none of the 2 trees next to the cut marked tree, nor the 2 trees beyond them, may be cut. So 4 trees must be cut among the remaining 25 trees, with at least 2 uncut trees between any two cut trees. Number these trees from 1 to 25. The number of ways equals the number of positive integer tuples $$1 \leqslant a < b < c < d \leqslant 25$$ with $$b - a > 2$$, $$c - b > 2$$, $$d - c > 2$$. These tuples are in one-to-one correspondence with the integer tuples $$1 \leqslant a' < b' < c' < d' \leqslant 19$$ via the maps $$(a, b, c, d) \mapsto (a, b - 2, c - 4, d - 6)$$ and $$(a', b', c', d') \mapsto (a', b' + 2, c' + 4, d' + 6)$$. There are $$\binom{19}{4}$$ such tuples $$(a', b', c', d')$$. Since there are two choices for which of the two marked trees is cut, this case gives $$2 \times \binom{19}{4}$$ ways.

- **Neither of the two marked trees is cut.** Then 5 trees must be cut among the remaining 28 trees, with at least 2 other trees between any two cut trees. As above, the number of ways equals the number of integer tuples $$1 \leqslant a < b < c < d < e \leqslant 28$$ with $$b - a > 2$$, $$c - b > 2$$, $$d - c > 2$$, $$e - d > 2$$. Set $$a' = a$$, $$b' = b - 2$$, $$c' = c - 4$$, $$d' = d - 6$$, $$e' = e - 8$$. Then $$1 \leqslant a' < b' < c' < d' < e' \leqslant 20$$, so there are $$\binom{20}{5}$$ such tuples.

Therefore the required number of ways is

$$
2 \times \binom{19}{4} + \binom{20}{5} = 7752 + 15504 = 23256.
$$

*Note:* in the solution printed in the proceedings, the condition in the first case is written $$c - a > 2$$, and the second case is concluded with $$\binom{17}{5} = 6188$$, giving the total $$13940$$. The change of variables $$(a, b - 2, c - 4, d - 6)$$ corresponds to the consecutive differences $$b - a$$, $$c - b$$, $$d - c$$, so the correct condition is $$c - b > 2$$. For 5 indices in $$\{1, \ldots, 28\}$$, the upper bound after the change of variables is $$28 - 8 = 20$$, not 17. An exhaustive count of the 5-element subsets of 30 trees arranged in a circle gives $$23256$$.

</details>

<details markdown="1">
<summary>Problem 4</summary>

**Method 1.** Suppose $$P$$ is a polynomial of degree $$n = 100$$ satisfying the condition. Comparing degrees and leading coefficients, we must have $$nP(x) = (x + a)P'(x)$$ for some $$a \in \mathbb{R}$$. Write

$$
P(x) = c(x^n + c_{n-1}x^{n-1} + \cdots + c_0),
$$

where $$c \ne 0$$ and $$c_0, c_1, \ldots, c_{n-1} \in \mathbb{R}$$. Then

$$
\begin{aligned}
(x + a)P'(x) &= c(x + a)\bigl(nx^{n-1} + c_{n-1}(n - 1)x^{n-2} + \cdots + c_1\bigr) \\
&= c\bigl[nx^n + \bigl((n - 1)c_{n-1} + an\bigr)x^{n-1} + \bigl((n - 2)c_{n-2} + a(n - 1)c_{n-1}\bigr)x^{n-2} \\
&\qquad + \cdots + (c_1 + 2ac_2)x + ac_1\bigr].
\end{aligned}
$$

Comparing the coefficients of $$x^{n-1}, x^{n-2}, \ldots, x^0$$ on both sides of $$nP(x) = (x + a)P'(x)$$ gives successively

$$
nc_{n-1} = (n - 1)c_{n-1} + an, \quad \text{that is,} \quad c_{n-1} = na;
$$

$$
(n - 2)c_{n-2} + a(n - 1)c_{n-1} = nc_{n-2}, \quad \text{that is,} \quad 2c_{n-2} = a(n - 1)c_{n-1}, \quad \text{that is,} \quad c_{n-2} = \binom{n}{2}a^2;
$$

and in general

$$
c_{n-k} = \binom{n}{k}a^k, \qquad \forall k = 1, \ldots, n.
$$

Thus

$$
P(x) = c\left(x^n + \binom{n}{1}ax^{n-1} + \cdots + \binom{n}{k}a^k x^{n-k} + \cdots + \binom{n}{n}a^n\right) = c(x + a)^n.
$$

Conversely, every polynomial $$P(x) = c(x + a)^n$$ with $$c \ne 0$$ satisfies the condition, since $$P'(x) = cn(x + a)^{n-1}$$.

**Method 2.** As above, from $$nP(x) = (x + a)P'(x)$$, the polynomial $$P(x)$$ has some real root $$b \in \mathbb{R}$$ ($$b = -a$$). Write $$P(x) = (x - b)^r R(x)$$, where $$r > 0$$, $$R(x)$$ has degree $$n - r$$ and $$b$$ is not a root of $$R(x)$$. Then

$$
P'(x) = r(x - b)^{r-1}R(x) + (x - b)^r R'(x) = (x - b)^{r-1}\bigl(rR(x) + (x - b)R'(x)\bigr).
$$

Substituting into $$nP(x) = (x - b)P'(x)$$ gives $$nR(x) = rR(x) + (x - b)R'(x)$$, that is,

$$
(n - r)R(x) = (x - b)R'(x).
$$

Since $$b$$ is not a root of $$R(x)$$, $$x - b$$ does not divide the left-hand side unless $$n - r = 0$$. Hence $$r = n$$ and $$R'(x) = 0$$, so $$R$$ is constant. Therefore

$$
P(x) = \lambda(x - b)^n
$$

for some constant $$\lambda \ne 0$$.

*Note:* the proceedings write this relation as $$\bigl(1 - \tfrac{r}{n}\bigr)R(x) = (x - b)R'(x)$$. The relation that follows from $$nP = (x - b)P'$$ is $$(n - r)R = (x - b)R'$$; the two sides of the printed relation differ by a factor of $$n$$. The conclusion $$r = n$$ is unchanged.

**Method 3.** Suppose $$P$$ has degree $$n = 100$$ and $$P' \mid P$$. Since $$\deg P' = \deg P - 1$$, comparing leading coefficients gives $$P(x) = \tfrac{1}{n}(x - \alpha_1)P'(x)$$ for some $$\alpha_1 \in \mathbb{R}$$. Hence

$$
\frac{P'(x)}{P(x)} = \frac{n}{x - \alpha_1}. \tag{$*$}
$$

If $$P(x) = c(x - \alpha_1)^{m_1} \cdots (x - \alpha_k)^{m_k}$$, where $$\alpha_1, \ldots, \alpha_k$$ are the distinct complex roots of $$P$$ with multiplicities $$m_1, \ldots, m_k$$, then

$$
\frac{P'(x)}{P(x)} = \sum_{i=1}^{k} \frac{m_i}{x - \alpha_i}. \tag{$**$}
$$

If $$k \geqslant 2$$ we get a contradiction: from $$(*)$$, $$\lim_{x \to \alpha_2}(x - \alpha_2)\dfrac{P'(x)}{P(x)} = 0$$, while from $$(**)$$ this limit equals $$m_2 \ne 0$$. Hence $$\alpha_1$$ is the only root of $$P$$, so $$P(x) = c(x - \alpha_1)^n$$. Conversely, every such polynomial satisfies the condition.

*Note:* in $$(**)$$ the proceedings print the denominator $$x - \alpha_k$$; the correct denominator is $$x - \alpha_i$$. The limit line in the proceedings also prints "$$= 0 = m_2$$"; the intended statement is that the limit equals $$m_2$$.

</details>

<p class="mp-credit">Source: Proceedings of the 25th Student and Pupil Mathematics Olympiad, Phú Yên, 2017, official exam and solutions, Algebra Division B. A few misprints in the printed solutions have been corrected and noted in place.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article figure.thtt-fig img{max-width:100%;height:auto}
.mp-article figure.thtt-fig{margin:1rem 0;text-align:center}
.mp-article .osv-tbl-wrap{overflow-x:auto;max-width:100%;margin:1rem 0}
</style>

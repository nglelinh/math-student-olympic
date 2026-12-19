---
layout: page
title: "Vietnam Student Mathematics Olympiad 2019, Algebra Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2019-dai-so-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2019, Algebra Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 27th Mathematics Olympiad for University and High School Students, Khánh Hòa, 2019 &middot; Official exam &middot; Algebra, Division A &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Algebra Division A paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$a, b$$ be real numbers with $$a + b > 2$$, and let

$$
A = \begin{pmatrix}
1 & a & 1 & b \\
a & 1 & b & 1 \\
1 & b & 1 & a \\
b & 1 & a & 1
\end{pmatrix}.
$$

Determine the rank of $$A$$ in terms of $$a$$ and $$b$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** A factory produces five kinds of products $$A$$, $$B$$, $$C$$, $$D$$, $$E$$. Each kind goes through five stages: cutting, shaping, packaging, decorating and labelling. The time needed for each stage is given in the table below:

<div class="osv-tbl-wrap" markdown="0">
<table class="osv-tbl">
<thead><tr><th></th><th>Cutting</th><th>Shaping</th><th>Packaging</th><th>Decorating</th><th>Labelling</th></tr></thead>
<tbody>
<tr><th>Product A</th><td>1 hour</td><td>1 hour</td><td>1 hour</td><td>1 hour</td><td>1 hour</td></tr>
<tr><th>Product B</th><td>4 hours</td><td>3 hours</td><td>3 hours</td><td>2 hours</td><td>1 hour</td></tr>
<tr><th>Product C</th><td>8 hours</td><td>12 hours</td><td>6 hours</td><td>3 hours</td><td>1 hour</td></tr>
<tr><th>Product D</th><td>12 hours</td><td>15 hours</td><td>10 hours</td><td>4 hours</td><td>1 hour</td></tr>
<tr><th>Product E</th><td>20 hours</td><td>24 hours</td><td>10 hours</td><td>5 hours</td><td>1 hour</td></tr>
</tbody>
</table>
</div>

The cutting, shaping, packaging, decorating and labelling departments have at most 180, 220, 120, 60 and 20 working hours per week, respectively. The original design of the factory includes a plan for the number of products of each kind to be produced in a week so that every department works at full capacity. Find the number of products of each kind produced in a week under that plan.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** In the vector space $$V$$ of polynomials with real coefficients of degree less than 7, consider the polynomials

$$
B_i = x^i (1 - x)^{6-i}, \quad i = 0, 1, \ldots, 6.
$$

Prove that

(a) the polynomials $$B_0, B_1, \ldots, B_6$$ are linearly independent in $$V$$;

(b) one polynomial $$B_i$$ can be removed so that the derivatives $$B'_0, \ldots, B'_{i-1}, B'_{i+1}, \ldots, B'_6$$ are linearly independent.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** A sequence of integers $$a_1, a_2, \ldots, a_n$$ is called *zigzag* if $$a_1 < a_2$$, $$a_2 > a_3$$, $$a_3 < a_4$$, $$\ldots$$; in other words, $$a_{2k-1} < a_{2k}$$ whenever $$0 < 2k \leqslant n$$ and $$a_{2k} > a_{2k+1}$$ whenever $$1 < 2k + 1 \leqslant n$$.

(a) How many zigzag sequences $$a_1, a_2, a_3$$ satisfy $$1 \leqslant a_i \leqslant 5$$ for all $$i = 1, 2, 3$$?

(b) How many zigzag sequences $$a_1, a_2, a_3, a_4, a_5$$ satisfy $$1 \leqslant a_i \leqslant 5$$ for all $$i = 1, \ldots, 5$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$A, B$$ be real $$n \times n$$ matrices such that $$A = A^2 B$$. Suppose that $$A$$ and $$B$$ have the same rank. Prove that

(a) the systems $$AX = 0$$ and $$BX = 0$$ have the same solution set in $$\mathbb{R}^n$$;

(b) $$AB = (AB)^2$$;

(c) $$B = B^2 A$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Method 1.** Computing the determinant of $$A$$ gives

$$
\det A = (a - b)^2 \bigl((a + b)^2 - 4\bigr).
$$

Since $$a + b > 2$$, $$\det A = 0$$ if and only if $$a = b$$.

Case 1: if $$a \ne b$$, then $$A$$ is invertible, so $$\operatorname{rank} A = 4$$.

Case 2: if $$a = b$$, adding all columns to the first column gives

$$
\operatorname{rank} A = \operatorname{rank} \begin{pmatrix}
2 + 2a & a & 1 & a \\
2 + 2a & 1 & a & 1 \\
2 + 2a & a & 1 & a \\
2 + 2a & 1 & a & 1
\end{pmatrix}
= \operatorname{rank} \begin{pmatrix}
1 & a - 1 & 0 & a - 1 \\
1 & 0 & a - 1 & 0 \\
1 & a - 1 & 0 & a - 1 \\
1 & 0 & a - 1 & 0
\end{pmatrix}
= 2.
$$

(Since $$a + b > 2$$ and $$a = b$$, we have $$a > 1$$, so $$a - 1 \ne 0$$.)

**Method 2.** Subtract $$a$$ times column 1 from column 2, column 1 from column 3, and $$b$$ times column 1 from column 4:

$$
\begin{aligned}
\operatorname{rank} A
&= \operatorname{rank} \begin{pmatrix}
1 & 0 & 0 & 0 \\
a & 1 - a^2 & b - a & 1 - ab \\
1 & b - a & 0 & a - b \\
b & 1 - ab & a - b & 1 - b^2
\end{pmatrix} \\
&= 1 + \operatorname{rank} \begin{pmatrix}
1 - a^2 & b - a & 1 - ab \\
b - a & 0 & a - b \\
1 - ab & a - b & 1 - b^2
\end{pmatrix}.
\end{aligned}
$$

Case 1: if $$a = b$$, then

$$
\operatorname{rank} A = 1 + \operatorname{rank} \bigl(1 - a^2\bigr).
$$

Since $$a + b > 2$$, we have $$a > 1$$. Hence $$\operatorname{rank} A = 2$$.

Case 2: if $$a \ne b$$, then

$$
\begin{aligned}
\operatorname{rank} A
&= 1 + \operatorname{rank} \begin{pmatrix}
1 & 1 - a^2 & 1 - ab \\
0 & 1 & -1 \\
-1 & 1 - ab & 1 - b^2
\end{pmatrix} \\
&= 1 + \operatorname{rank} \begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & -1 \\
-1 & 2 - a^2 - ab & 2 - b^2 - ab
\end{pmatrix} \\
&= 1 + \operatorname{rank} \begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
-1 & 2 - a^2 - ab & (2 - a - b)(2 + a + b)
\end{pmatrix}.
\end{aligned}
$$

Since $$a + b > 2$$, $$(2 - a - b)(2 + a + b) \ne 0$$, so $$\operatorname{rank} A = 4$$.

**Conclusion.**

$$
\operatorname{rank} A =
\begin{cases}
4 & \text{if } a \ne b, \\
2 & \text{if } a = b.
\end{cases}
$$

</details>

<details markdown="1">
<summary>Problem 2</summary>

Let $$x_1, x_2, x_3, x_4, x_5$$ be the numbers of products of kinds $$A$$, $$B$$, $$C$$, $$D$$, $$E$$, respectively. For the factory to work at full capacity,

$$
\begin{cases}
x_1 + 4x_2 + 8x_3 + 12x_4 + 20x_5 = 180, \\
x_1 + 3x_2 + 12x_3 + 15x_4 + 24x_5 = 220, \\
x_1 + 3x_2 + 6x_3 + 10x_4 + 10x_5 = 120, \\
x_1 + 2x_2 + 3x_3 + 4x_4 + 5x_5 = 60, \\
x_1 + x_2 + x_3 + x_4 + x_5 = 20.
\end{cases}
$$

Using substitution to reduce the coefficient matrix to row echelon form and solving the system, we get

$$
x_1 = x_2 = x_3 = x_4 = x_5 = 4.
$$

So under that plan, 4 products of each kind are produced in a week.

</details>

<details markdown="1">
<summary>Problem 3</summary>

**(a)** The polynomials $$B_i$$ are called Bernstein polynomials.

*Method 1.* Consider a relation

$$
b_0 B_0 + b_1 B_1 + b_2 B_2 + b_3 B_3 + b_4 B_4 + b_5 B_5 + b_6 B_6 = 0
$$

with $$b_0, \ldots, b_6 \in \mathbb{R}$$. Substituting $$x = 0$$ gives $$b_0 = 0$$. Divide both sides by $$x$$ and substitute $$x = 0$$ again to get $$b_1 = 0$$. Continuing in the same way gives $$b_2 = \cdots = b_6 = 0$$.

*Method 2.* The matrix of the polynomials $$B_0, B_1, \ldots, B_6$$ with respect to the standard basis $$1, x, \ldots, x^6$$ of $$V$$ is lower triangular with diagonal entries equal to 1:

$$
\begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 & 0 \\
-\binom{6}{1} & 1 & 0 & 0 & 0 & 0 & 0 \\
\binom{6}{2} & -\binom{5}{1} & 1 & 0 & 0 & 0 & 0 \\
-\binom{6}{3} & \binom{5}{2} & -\binom{4}{1} & 1 & 0 & 0 & 0 \\
\binom{6}{4} & -\binom{5}{3} & \binom{4}{2} & -\binom{3}{1} & 1 & 0 & 0 \\
-\binom{6}{5} & \binom{5}{4} & -\binom{4}{3} & \binom{3}{2} & -\binom{2}{1} & 1 & 0 \\
1 & -1 & 1 & -1 & 1 & -1 & 1
\end{pmatrix}.
$$

Hence this matrix has rank 7, and the polynomials are linearly independent.

**(b)** There are two ways to argue.

*Method 1.* A direct computation gives

$$
\begin{cases}
B'_0 = -6(1 - x)^5, \\
B'_1 = (1 - x)^4 (1 - 6x), \\
B'_2 = x(1 - x)^3 (2 - 6x), \\
B'_3 = x^2 (1 - x)^2 (3 - 6x), \\
B'_4 = x^3 (1 - x)(4 - 6x), \\
B'_5 = x^4 (5 - 6x), \\
B'_6 = 6x^5.
\end{cases}
$$

We show that after removing $$B'_0$$, the remaining polynomials are linearly independent. Suppose there is a linear relation

$$
\begin{gathered}
a_0 (1 - x)^4 (1 - 6x) + a_1 x(1 - x)^3 (2 - 6x) + a_2 x^2 (1 - x)^2 (3 - 6x) \\
+ a_3 x^3 (1 - x)(4 - 6x) + a_4 x^4 (5 - 6x) + 6a_5 x^5 = 0.
\end{gathered}
$$

Substituting $$x = 0$$ gives $$a_0 = 0$$. Substitute this into the relation and divide both sides by $$x$$. Substituting $$x = 0$$ again gives $$a_1 = 0$$. Continuing in the same way gives $$a_0 = a_1 = \cdots = a_5 = 0$$.

*Method 2.* We show that after removing $$B'_0$$, the remaining polynomials are linearly independent. The matrix of $$B'_1, \ldots, B'_6$$ with respect to the standard basis $$1, x, \ldots, x^5$$ is lower triangular with diagonal entries $$1, 2, 3, 4, 5, 6$$:

$$
\begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 \\
-2\binom{5}{1} & 2 & 0 & 0 & 0 & 0 \\
3\binom{5}{2} & -3\binom{4}{1} & 3 & 0 & 0 & 0 \\
-4\binom{5}{3} & 4\binom{4}{2} & -4\binom{3}{1} & 4 & 0 & 0 \\
5\binom{5}{4} & -5\binom{4}{3} & 5\binom{3}{2} & -5\binom{2}{1} & 5 & 0 \\
-6 & 6 & -6 & 6 & -6 & 6
\end{pmatrix}.
$$

Hence the system is linearly independent.

</details>

<details markdown="1">
<summary>Problem 4</summary>

**(a)** There are two presentations.

*Method 1.* For each $$a_2 = k$$ ($$1 \leqslant k \leqslant 5$$), the number of pairs $$(a_1, a_3)$$ with $$a_1 < k$$ and $$a_3 < k$$ is $$(k - 1)^2$$. Hence the number of zigzag sequences $$a_1, a_2, a_3$$ is

$$
\sum_{k=1}^{5} (k - 1)^2 = 0 + 1 + 4 + 9 + 16 = 30.
$$

*Method 2.* Let $$s_k$$ be the number of zigzag sequences $$a_1, a_2, a_3$$ with $$a_3 = k$$ and $$1 \leqslant a_1, a_2 \leqslant 5$$. Then $$a_2 = i$$ with $$i = k + 1, \ldots, 5$$, and for each $$a_2 = i$$, $$a_1$$ can be chosen from $$\{1, 2, \ldots, i - 1\}$$. Hence

$$
s_k = \sum_{i=k+1}^{5} (i - 1) = 10 - \frac{k(k - 1)}{2}.
$$

So $$s_1 = 10$$, $$s_2 = 9$$, $$s_3 = 7$$, $$s_4 = 4$$, $$s_5 = 0$$. The total number of zigzag sequences is

$$
\sum_{k=1}^{5} s_k = 10 + 9 + 7 + 4 = 30.
$$

**(b)** Each zigzag sequence $$a_1, a_2, a_3, a_4, a_5$$ can be seen as built from the zigzag sequences $$a_1, a_2, a_3$$ and $$a_3, a_4, a_5$$; in other words, it is built from two zigzag sequences $$a_1, a_2, a_3$$ and $$a'_1, a'_2, a'_3$$ with $$a_3 = a'_1$$. By symmetry, the number of zigzag sequences $$a_1, a_2, a_3$$ with $$a_3 = k$$ equals the number of zigzag sequences $$a'_1, a'_2, a'_3$$ with $$a'_1 = k$$. By the second method above, both equal $$s_k$$, where $$s_1 = 10$$, $$s_2 = 9$$, $$s_3 = 7$$, $$s_4 = 4$$, $$s_5 = 0$$. Hence the number of zigzag sequences $$a_1, a_2, a_3, a_4, a_5$$ is

$$
\sum_{k=1}^{5} s_k \cdot s_k = 10^2 + 9^2 + 7^2 + 4^2 = 246.
$$

</details>

<details markdown="1">
<summary>Problem 5</summary>

**(a)** Suppose $$X \in \mathbb{R}^n$$ is a solution of $$BX = 0$$. Then $$AX = A^2 BX = 0$$, so $$X$$ is also a solution of $$AX = 0$$. Since $$A$$ and $$B$$ have the same rank, the two solution spaces have the same dimension. Hence the two spaces are equal; denote them by $$W$$.

**(b)** There are two presentations.

*Method 1.* For every $$u \in \mathbb{R}^n$$, $$A(u - ABu) = Au - A^2 Bu = 0$$. By (a), $$B(u - ABu) = 0$$. Hence $$Bu = BABu$$ for every $$u \in \mathbb{R}^n$$. So $$B = BAB$$, and therefore $$AB = (AB)^2$$.

*Method 2.* Write $$\operatorname{Im}(A) = \{Au : u \in \mathbb{R}^n\}$$. For $$u \in \mathbb{R}^n$$, set $$v = ABu$$. Then $$Av = A^2 Bu = Au$$, so $$u - v \in W$$. Hence $$\mathbb{R}^n = \operatorname{Im}(AB) + W$$. Moreover, $$B = BAB$$ from Method 1 gives $$(AB)^2 = A(BAB) = AB$$, so $$AB$$ is a projection.

**(c)** From the argument in (b), we also have $$\mathbb{R}^n = \operatorname{Im}(AB) + W$$ (for example, from Method 2, $$u - ABu \in W$$ for every $$u \in \mathbb{R}^n$$). Hence

$$
\dim \operatorname{Im}(AB) \geqslant n - \dim W = \operatorname{rank} A = \dim \operatorname{Im}(A).
$$

Since $$\operatorname{Im}(AB) \subseteq \operatorname{Im}(A)$$, we get $$\operatorname{Im}(AB) = \operatorname{Im}(A)$$.

Next we prove $$A = ABA$$. For any $$u \in \mathbb{R}^n$$, since $$\operatorname{Im}(A) = \operatorname{Im}(AB)$$, we have $$Au = ABv$$ for some $$v \in \mathbb{R}^n$$. Then

$$
(ABA)u = (AB)(Au) = (AB)(ABv) = (AB)^2 v = (AB)v = Au,
$$

so $$ABA = A$$.

Hence $$A(I_n - BA) = 0$$, that is, $$\operatorname{Im}(I_n - BA) \subseteq W$$. This gives $$B(I_n - BA) = 0$$. Therefore $$B = B^2 A$$.

</details>

<p class="mp-credit">Source: Proceedings of the 27th Mathematics Olympiad for University and High School Students, Khánh Hòa, 2019, official exam and solutions, Algebra Division A. Some printing errors and reasoning steps in the solutions of the proceedings have been corrected or spelled out.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article table.osv-tbl{border-collapse:collapse;margin:1rem auto}
.mp-article table.osv-tbl th,.mp-article table.osv-tbl td{border:1px solid #94a3b8;padding:.3rem .8rem;text-align:center}
.mp-article .osv-tbl-wrap{overflow-x:auto;max-width:100%;margin:1rem 0}
.mp-article .osv-tbl-wrap table.osv-tbl{margin:.2rem auto}
@media (max-width:520px){.mp-article table.osv-tbl{width:100%;table-layout:fixed}.mp-article table.osv-tbl th,.mp-article table.osv-tbl td{padding:.25rem .15rem;font-size:.74em;overflow-wrap:anywhere}}
</style>

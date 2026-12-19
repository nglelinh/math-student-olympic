---
layout: page
title: "Vietnam Student Mathematics Olympiad 2019, Algebra Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2019-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2019, Algebra Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 27th Mathematics Olympiad for University and High School Students, Khánh Hòa, 2019 &middot; Official exam &middot; Algebra, Division B &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Algebra Division B paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below. Problems 2, 3 and 4 are the same as in the Algebra Division A paper.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Compute the rank of the matrix

$$
\begin{pmatrix}
3 & 5 & 7 & 9 \\
5 & 8 & 11 & 14 \\
7 & 11 & 15 & 19 \\
9 & 14 & 19 & 24
\end{pmatrix}.
$$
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
**Problem 5.** A real matrix whose entries are only 0 and 1 is called a $$0-1$$ matrix.

(a) Let $$\alpha$$ and $$\beta$$ be the smallest and largest values of the determinants of the $$3 \times 3$$ matrices that are $$0-1$$ matrices. Compute $$\alpha$$ and $$\beta$$.

(b) Let $$A$$ be a $$3 \times 3$$ matrix that is a $$0-1$$ matrix. Suppose that $$A$$ has three eigenvalues that are positive real numbers. Prove that all eigenvalues of $$A$$ are equal to 1.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Subtract column 3 from column 4, column 2 from column 3, and column 1 from column 2, in that order:

$$
\operatorname{rank} \begin{pmatrix}
3 & 5 & 7 & 9 \\
5 & 8 & 11 & 14 \\
7 & 11 & 15 & 19 \\
9 & 14 & 19 & 24
\end{pmatrix}
= \operatorname{rank} \begin{pmatrix}
3 & 2 & 2 & 2 \\
5 & 3 & 3 & 3 \\
7 & 4 & 4 & 4 \\
9 & 5 & 5 & 5
\end{pmatrix}
= \operatorname{rank} \begin{pmatrix}
3 & 2 \\
5 & 3 \\
7 & 4 \\
9 & 5
\end{pmatrix}
= 2,
$$

because the last three columns of the second matrix are equal, and the two columns of the third matrix are not proportional.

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

**(a)** There are two presentations.

*Method 1.* Let

$$
A = \begin{pmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ c_1 & c_2 & c_3 \end{pmatrix}.
$$

Then

$$
\det A = a_1 b_2 c_3 - a_1 b_3 c_2 - a_2 b_1 c_3 + a_2 b_3 c_1 + a_3 b_1 c_2 - a_3 b_2 c_1.
$$

Each product here is 0 or 1. Three products have a plus sign and three have a minus sign, so $$-3 \leqslant \det A \leqslant 3$$.

If $$\det A = 3$$, then all three products with a plus sign equal 1 and all three products with a minus sign equal 0:

$$
a_1 b_2 c_3 = a_2 b_3 c_1 = a_3 b_1 c_2 = 1,
$$

$$
a_1 b_3 c_2 = a_2 b_1 c_3 = a_3 b_2 c_1 = 0.
$$

These equalities imply that every entry of $$A$$ equals 1. But then $$\det A = 0$$, a contradiction. Hence $$\det A \leqslant 2$$. One can check that

$$
\det \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix} = 2.
$$

So $$\beta = 2$$.

Starting from any $$0-1$$ matrix $$A$$, swapping two of its columns gives a new matrix, denoted $$B$$. Then $$\det A + \det B = 0$$. Hence $$\alpha = -\beta = -2$$.

*Method 2.* Let $$\mathcal{M}$$ be the set of all $$3 \times 3$$ matrices that are $$0-1$$ matrices. Swapping two columns of a matrix in $$\mathcal{M}$$ gives another matrix in $$\mathcal{M}$$, and the two matrices have determinants of opposite signs. Hence $$\beta = -\alpha$$, and the question reduces to finding the largest determinant of a matrix in $$\mathcal{M}$$.

Consider a matrix in $$\mathcal{M}$$,

$$
A = \begin{pmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ c_1 & c_2 & c_3 \end{pmatrix}.
$$

Then $$\det A = a_1 A_1 - b_1 B_1 + c_1 C_1$$, where $$A_1, B_1, C_1$$ are the cofactors of $$a_1, b_1, c_1$$ respectively. Clearly $$-1 \leqslant A_1, B_1, C_1 \leqslant 1$$, so $$\det A \leqslant 3$$.

If $$\det A = 3$$, then $$a_1 = b_1 = c_1 = 1$$ and $$A_1 = C_1 = 1$$, $$B_1 = -1$$. The matrices corresponding to $$A_1$$ and $$C_1$$ are $$2 \times 2$$ matrices with entries 0 and 1, so such a matrix has determinant 1 if and only if its main diagonal entries are 1 and at least one of its other entries is 0. This gives $$a_2 = b_3 = 1$$, $$b_2 = c_3 = 1$$ and $$a_3 = c_2 = 0$$. But then $$B_1 = 1$$ and $$\det A = 1$$. Hence $$\det A \leqslant 2$$.

The matrix

$$
A = \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}
$$

has determinant 2. So $$\beta = 2$$ and $$\alpha = -2$$.

**(b)** Suppose the eigenvalues of $$A$$ are $$a, b, c > 0$$. Then $$\det A = abc > 0$$, so $$\det A \in \{1, 2\}$$.

On the other hand, the trace of $$A$$ satisfies $$\operatorname{tr} A = a + b + c \leqslant 3$$. By the AM-GM inequality,

$$
\operatorname{tr} A = a + b + c \geqslant 3\sqrt[3]{abc} \geqslant 3.
$$

Hence $$\operatorname{tr} A = 3$$ and $$\det A = 1$$, so $$a + b + c = 3\sqrt[3]{abc}$$.

Therefore $$a = b = c = 1$$.

</details>

<p class="mp-credit">Source: Proceedings of the 27th Mathematics Olympiad for University and High School Students, Khánh Hòa, 2019, official exam and solutions, Algebra Division B. Some printing errors and reasoning steps in the solutions of the proceedings have been corrected or spelled out.</p>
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

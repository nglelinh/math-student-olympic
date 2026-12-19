---
layout: page
title: "Vietnam Student Mathematics Olympiad 2022, Algebra Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2022-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2022, Algebra Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 28th Mathematics Olympiad for University and High School Students, 2022 &middot; Official exam &middot; Algebra, Division B &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Algebra Division B paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** (a) Let $$a, b, c$$ be real numbers. Compute the determinant of the following matrix $$A$$:

$$
A = \begin{pmatrix} a & b & 0 \\ c & 0 & b \\ 0 & c & a \end{pmatrix}.
$$

(b) Find the condition on $$a, b, c$$ for the matrix $$A$$ to have rank 3. For such $$a, b, c$$, find the inverse matrix $$A^{-1}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** A factory produces a product from three raw materials ($$A$$, $$B$$, $$C$$). Each raw material is a mixture of three components ($$N$$, $$K$$ and $$S$$) in fixed proportions by mass, given as follows:

<table class="osv-tbl">
<thead><tr><th colspan="2" rowspan="2"></th><th colspan="3">Component</th></tr>
<tr><th>N</th><th>K</th><th>S</th></tr></thead>
<tbody>
<tr><th rowspan="3">Raw material</th><th>A</th><td>0.4</td><td>0.2</td><td>0.4</td></tr>
<tr><th>B</th><td>0.2</td><td>0.3</td><td>0.5</td></tr>
<tr><th>C</th><td>0.3</td><td>0.3</td><td>0.4</td></tr>
</tbody>
</table>

Let $$x, y, z$$ be the proportions by mass of the raw materials $$A$$, $$B$$, $$C$$ respectively in one unit of the product.

(a) Express, in terms of $$x, y, z$$, the proportions by mass of the components $$N$$, $$K$$, $$S$$ in one unit of the product.

(b) Find $$x, y, z$$ if one unit of the product contains the components in the proportions 0.31 of $$N$$, 0.26 of $$K$$, and the rest $$S$$.

(c) Let $$a$$ and $$b$$ be the proportions of the components $$N$$ and $$K$$ respectively in one unit of the product. Prove that

$$
\begin{cases}
0.2 \leqslant b \leqslant 0.3; \\
0.5 \leqslant a + b \leqslant 0.6; \\
0.8 \leqslant a + 2b \leqslant 0.9.
\end{cases}
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let

$$
A = \begin{pmatrix} 8 & -1 & -5 \\ -2 & 3 & 1 \\ 4 & -1 & -1 \end{pmatrix}.
$$

(a) Is $$A$$ diagonalizable? Why?

(b) Find an invertible matrix $$Q$$ such that

$$
Q^{-1} AQ = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 4 & 1 \\ 0 & 0 & 4 \end{pmatrix}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** (a) Let $$\lambda$$ be a non-zero complex number, and let $$A$$ be the matrix

$$
A = \begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}.
$$

Prove that there exists a $$2 \times 2$$ matrix $$B$$ with complex entries such that $$B^2 = A$$.

(b) Does there exist a $$2 \times 2$$ matrix $$B$$ with complex entries such that

$$
B^2 = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}?
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** A *permutation diagonal* of an $$n \times n$$ matrix $$A$$ is a set of $$n$$ entries of $$A$$ such that no two of them lie in the same row or in the same column. An $$n \times n$$ matrix is called an *Olympic matrix* if it satisfies both of the following conditions:

(i) Every entry belongs to $$\{-1, 0, 1\}$$.

(ii) The sums of the $$n$$ entries along all permutation diagonals are equal.

For example,

$$
A = \begin{pmatrix} -1 & 0 & -1 \\ 0 & 1 & 0 \\ 0 & 1 & 0 \end{pmatrix}
$$

is an Olympic matrix.

Let $$f(n)$$ denote the number of Olympic $$n \times n$$ matrices.

(a) Prove that condition (ii) is equivalent to the following: any two rows of the matrix differ by a row vector whose coordinates are all equal.

(b) List all ways of filling the positions marked $$*$$ in the following matrix so that the result is an Olympic matrix:

$$
\begin{pmatrix} 1 & 0 & 1 & * \\ 0 & -1 & * & 0 \\ 0 & * & * & * \\ 1 & * & * & * \end{pmatrix}.
$$

Explain why.

(c) Compute $$f(2)$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**(a)** Expanding by Laplace's formula (for instance along the first row) gives that the determinant of $$A$$ is $$-2abc$$.

**(b)** A $$3 \times 3$$ matrix $$A$$ has rank 3 if and only if it is invertible, that is, $$abc \ne 0$$.

Using the formula

$$
A^{-1} = \frac{1}{\det A} \begin{pmatrix} A_{11} & A_{21} & A_{31} \\ A_{12} & A_{22} & A_{32} \\ A_{13} & A_{23} & A_{33} \end{pmatrix},
$$

we obtain, for $$abc \ne 0$$, the inverse

$$
A^{-1} = \begin{pmatrix}
\dfrac{1}{2a} & \dfrac{1}{2c} & -\dfrac{b}{2ac} \\[6pt]
\dfrac{1}{2b} & -\dfrac{a}{2bc} & \dfrac{1}{2c} \\[6pt]
-\dfrac{c}{2ab} & \dfrac{1}{2b} & \dfrac{1}{2a}
\end{pmatrix}.
$$

</details>

<details markdown="1">
<summary>Problem 2</summary>

**(a)** The proportion of $$N$$ in the product is $$0.4x + 0.2y + 0.3z$$.

The proportion of $$K$$ in the product is $$0.2x + 0.3y + 0.3z$$.

The proportion of $$S$$ in the product is $$0.4x + 0.5y + 0.4z$$.

**(b)** We have the system

$$
\begin{cases}
x + y + z = 1, \\
0.4x + 0.2y + 0.3z = 0.31, \\
0.2x + 0.3y + 0.3z = 0.26.
\end{cases}
$$

Elementary row operations on the augmented matrix give $$(x; y; z) = (0.4;\; 0.3;\; 0.3)$$.

**(c)** Let $$a$$ and $$b$$ be the proportions of $$N$$ and $$K$$ respectively in one unit of the product. We have the system

$$
\begin{cases}
x + y + z = 1, \\
0.4x + 0.2y + 0.3z = a, \\
0.2x + 0.3y + 0.3z = b.
\end{cases}
$$

Elementary row operations on the augmented matrix give

$$
(x; y; z) = (3 - 10b;\; 6 - 10a - 10b;\; 10a + 20b - 8).
$$

For a product to exist we need $$0 \leqslant x, y, z \leqslant 1$$. This gives

$$
\begin{cases}
0.2 \leqslant b \leqslant 0.3, \\
0.5 \leqslant a + b \leqslant 0.6, \\
0.8 \leqslant a + 2b \leqslant 0.9.
\end{cases}
$$

</details>

<details markdown="1">
<summary>Problem 3</summary>

**(a)** The characteristic polynomial is

$$
P_A(X) = (2 - X)(4 - X)^2.
$$

The eigenvalues are $$\lambda = 2$$ and $$\lambda = 4$$ (of multiplicity 2). The corresponding eigenspaces are

$$
V_2 = \operatorname{Span}\bigl((1, 1, 1)^T\bigr), \qquad V_4 = \operatorname{Span}\bigl((1, -1, 1)^T\bigr).
$$

The sum of these subspaces is properly contained in $$\mathbb{C}^3$$, so $$A$$ is not diagonalizable.

**(b)** Choose $$u_1 = (1, 1, 1)^T$$ and $$u_2 = (1, -1, 1)^T$$, eigenvectors for 2 and 4 respectively. We need $$u_3$$ such that $$Au_3 = u_2 + 4u_3$$, that is, $$(A - 4E)u_3 = u_2$$. So we may choose $$u_3 = \Bigl(\dfrac{4}{3},\; -\dfrac{2}{3},\; 1\Bigr)^T$$. Hence the required matrix is

$$
Q = [u_1, u_2, u_3] = \begin{pmatrix} 1 & 1 & \dfrac{4}{3} \\[4pt] 1 & -1 & -\dfrac{2}{3} \\[4pt] 1 & 1 & 1 \end{pmatrix}.
$$

</details>

<details markdown="1">
<summary>Problem 4</summary>

**(a)** Since $$\lambda \ne 0$$, we may choose, for example, the matrix

$$
B = \begin{pmatrix} \sqrt{\lambda} & \dfrac{1}{2\sqrt{\lambda}} \\[4pt] 0 & \sqrt{\lambda} \end{pmatrix},
$$

which gives

$$
B^2 = \begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}.
$$

Hence for

$$
B = \begin{pmatrix} \sqrt{\lambda} & \dfrac{1}{2\sqrt{\lambda}} \\[4pt] 0 & \sqrt{\lambda} \end{pmatrix}
$$

we have $$B^2 = A$$.

**(b)** Suppose there exists a $$2 \times 2$$ matrix

$$
B = \begin{pmatrix} a & b \\ c & d \end{pmatrix}
$$

such that

$$
B^2 = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} a & b \\ c & d \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}.
$$

Then

$$
\begin{cases}
a^2 + bc = 0, \\
(a + d)c = 0, \\
bc + d^2 = 0, \\
(a + d)b = 1.
\end{cases}
$$

The last equation gives $$a + d \ne 0$$, hence $$c = 0$$, and so

$$
\begin{cases}
a^2 = d^2 = 0, \\
(a + d)b = 1.
\end{cases}
$$

This gives $$a = d = 0$$, a contradiction. Therefore the matrix

$$
\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}
$$

has no square root.

</details>

<details markdown="1">
<summary>Problem 5</summary>

**(a)** If any two rows differ by a row vector with all coordinates equal, then the sum of the entries along each permutation diagonal equals the sum of the entries of one fixed row plus a constant. Hence all permutation diagonals have the same sum.

Conversely, suppose all permutation diagonals have the same sum. Then for fixed $$i, j$$ and arbitrary $$k, l$$,

$$
a_{ik} + a_{jl} = a_{il} + a_{jk}.
$$

Hence

$$
a_{ik} - a_{jk} = a_{il} - a_{jl} \quad \text{for all } k, l.
$$

So row $$i$$ minus row $$j$$ is a constant row vector $$(c, c, \ldots, c)$$.

**(b)** Using part (a) we get $$a_{14} = 1$$. Applying part (a) again, step by step, gives

$$
a_{23} = 0; \quad a_{32} = -1; \quad a_{33} = 0; \quad a_{34} = 0; \quad a_{42} = 0; \quad a_{43} = 1; \quad a_{44} = 1.
$$

Hence we obtain the following Olympic matrix:

$$
\begin{pmatrix} 1 & 0 & 1 & 1 \\ 0 & -1 & 0 & 0 \\ 0 & -1 & 0 & 0 \\ 1 & 0 & 1 & 1 \end{pmatrix}.
$$

**(c)** We consider cases.

*Case 1:* The first row is a constant vector: $$(-1, -1)$$, $$(0, 0)$$ or $$(1, 1)$$. Then every row is constant, with 3 possibilities for each row:

$$
(0, 0); \qquad (1, 1); \qquad (-1, -1).
$$

This gives the following 9 Olympic matrices:

$$
\begin{gathered}
\begin{pmatrix} -1 & -1 \\ -1 & -1 \end{pmatrix}, \quad
\begin{pmatrix} -1 & -1 \\ 0 & 0 \end{pmatrix}, \quad
\begin{pmatrix} -1 & -1 \\ 1 & 1 \end{pmatrix}, \\[4pt]
\begin{pmatrix} 0 & 0 \\ -1 & -1 \end{pmatrix}, \quad
\begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}, \quad
\begin{pmatrix} 0 & 0 \\ 1 & 1 \end{pmatrix}, \\[4pt]
\begin{pmatrix} 1 & 1 \\ -1 & -1 \end{pmatrix}, \quad
\begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}, \quad
\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}.
\end{gathered}
$$

*Case 2:* Both 0 and 1 (but not −1) appear in the first row. Then the first row has 2 possibilities, $$(1, 0)$$ or $$(0, 1)$$. This case gives the following 4 Olympic matrices:

$$
\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}, \quad
\begin{pmatrix} 1 & 0 \\ 1 & 0 \end{pmatrix}, \quad
\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}, \quad
\begin{pmatrix} 0 & 1 \\ 0 & 1 \end{pmatrix}.
$$

*Case 3:* Both 0 and −1 (but not 1) appear in the first row. As in Case 2, this case gives the following 4 Olympic matrices:

$$
\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}, \quad
\begin{pmatrix} -1 & 0 \\ -1 & 0 \end{pmatrix}, \quad
\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \quad
\begin{pmatrix} 0 & -1 \\ 0 & -1 \end{pmatrix}.
$$

*Case 4:* Both 1 and −1 appear in the first row (whether or not 0 appears). Then all rows are equal, and the first row has 2 possibilities, $$(-1, 1)$$ or $$(1, -1)$$. This case gives the following 2 Olympic matrices:

$$
\begin{pmatrix} -1 & 1 \\ -1 & 1 \end{pmatrix}, \quad
\begin{pmatrix} 1 & -1 \\ 1 & -1 \end{pmatrix}.
$$

Hence the number of Olympic matrices is

$$
f(2) = 9 + 4 + 4 + 2 = 19.
$$

</details>

<p class="mp-credit">Source: Proceedings of the 28th Mathematics Olympiad for University and High School Students, 2022, official exam and solutions, Algebra Division B. English translation. One step in the solutions in the proceedings has been spelled out.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article table.osv-tbl{border-collapse:collapse;margin:1rem auto}
.mp-article table.osv-tbl th,.mp-article table.osv-tbl td{border:1px solid #94a3b8;padding:.3rem .8rem;text-align:center}
</style>

---
layout: page
title: "Vietnam Student Mathematics Olympiad 2023, Algebra Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2023-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2023, Algebra Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 29th Mathematics Olympiad for University and High School Students, Huế, 2–8 April 2023 &middot; Official exam &middot; Algebra, Division B &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Algebra Division B paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.**

(a) Let $$x$$ be a real number. Compute the determinant of the following matrix in terms of $$x$$:

$$
A = \begin{pmatrix} x & 2022 & 2023 \\ 2022 & 2023 & x \\ 2023 & x & 2022 \end{pmatrix}.
$$

(b) Find the real numbers $$x$$ for which the rank of $$A$$ is less than 3. Compute the rank of $$A$$ for each such $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$f : \mathbb{R}^4 \to \mathbb{R}^3$$ be the linear map given by

$$
\begin{gathered}
(x_1, x_2, x_3, x_4) \mapsto \bigl(x_1 + \lambda x_2 - x_3 + 2x_4, \\
2x_1 - x_2 + \lambda x_3 + 5x_4,\; x_1 + 10x_2 - 6x_3 + x_4\bigr),
\end{gathered}
$$

where $$\lambda \in \mathbb{R}$$ is a parameter.

(a) For $$\lambda = 3$$, find

- (a1) a basis and the dimension of the kernel $$\operatorname{Ker}(f)$$;
- (a2) a basis and the dimension of the image $$\operatorname{Im}(f)$$.

(b) Find the dimension of the image $$\operatorname{Im}(f)$$ as a function of $$\lambda$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$P(x) = x^4 - 2x^3 - 1$$.

(a) The equation $$P(x) = 0$$ has 4 complex roots (counted with multiplicity), denoted $$\alpha, \beta, \gamma, \delta$$. Prove that these complex roots are pairwise distinct.

(b) Prove that the powers $$\alpha^3, \beta^3, \gamma^3, \delta^3$$ are also pairwise distinct.

(c) Find a polynomial of degree 4 whose roots are $$\alpha^3, \beta^3, \gamma^3, \delta^3$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** For every square matrix $$A$$ with complex entries, define

$$
e^A = \lim_{k \to \infty} \sum_{n=0}^{k} \frac{A^n}{n!}.
$$

(Here $$0! = 1$$ and $$A^0$$ is the identity matrix; the limit matrix on the right is the matrix whose entries are the limits of the corresponding entries of the partial sums $$S_k = \sum_{n=0}^{k} \frac{A^n}{n!}$$. This limit matrix always exists.)

(a) For the matrix

$$
A = \begin{pmatrix} 1 & -1 \\ 0 & 2 \end{pmatrix},
$$

find an invertible matrix $$C$$ such that $$C^{-1} AC$$ is a diagonal matrix.

(b) Find the entries of the matrix $$e^A$$ for the matrix $$A$$ in part (a).
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$P_n$$ denote the set of all invertible $$n \times n$$ matrices $$A$$ such that the entries of $$A$$ and of $$A^{-1}$$ are all equal to 0 or 1.

(a) For $$n = 3$$, find all matrices in $$P_3$$.

(b) Prove that there is a bijection between $$P_n$$ and the set $$S_n$$ of permutations of $$n$$ elements. Deduce the number of elements of $$P_n$$ for an arbitrary positive integer $$n$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**(a)** Let $$a = 2022$$ and let $$f(x)$$ be the determinant to be computed. Adding row 2 and row 3 to row 1 turns the first row into $$(x + 2a + 1,\; x + 2a + 1,\; x + 2a + 1)$$, so

$$
\begin{gathered}
f(x) = (x + 2a + 1) \det \begin{pmatrix} 1 & 1 & 1 \\ a & a + 1 & x \\ a + 1 & x & a \end{pmatrix} \\
= -(x + 2a + 1) \bigl(x^2 - (2a + 1)x + a^2 + a + 1\bigr) \\
= -(x + 4045) \bigl(x^2 - 4045x + 4090507\bigr).
\end{gathered}
$$

**(b)** The rank of the matrix is less than 3 if and only if the determinant $$f(x) = 0$$. Since the discriminant

$$
\Delta = (2a + 1)^2 - 4(a^2 + a + 1) < 0,
$$

the equation $$x^2 - (2a + 1)x + a^2 + a + 1 = 0$$ has no real root. Hence there is a unique real number $$x = -2a - 1 = -4045$$ with $$f(x) = 0$$. So the only real number for which the rank is less than 3 is $$x = -4045$$. Then the rank of the matrix equals the rank of

$$
\begin{pmatrix} 0 & 0 & 0 \\ 2022 & 2023 & -4045 \\ 2023 & -4045 & 2022 \end{pmatrix}.
$$

Hence the rank of $$A$$ is 2 in this case.

</details>

<details markdown="1">
<summary>Problem 2</summary>

With respect to the standard bases of $$\mathbb{R}^4$$ and $$\mathbb{R}^3$$, the given linear map has matrix

$$
A(\lambda) = \begin{pmatrix} 1 & \lambda & -1 & 2 \\ 2 & -1 & \lambda & 5 \\ 1 & 10 & -6 & 1 \end{pmatrix}.
$$

**(a1)** For $$\lambda = 3$$, the kernel $$\operatorname{Ker}(f)$$ is the solution space of the homogeneous equation with coefficient matrix

$$
A(3) = \begin{pmatrix} 1 & 3 & -1 & 2 \\ 2 & -1 & 3 & 5 \\ 1 & 10 & -6 & 1 \end{pmatrix}.
$$

Elementary operations give $$\dim \operatorname{Ker}(f) = 2$$, with basis

$$
(-8, 5, 7, 0); \quad (-17, 1, 0, 7).
$$

**(a2)** From (a1) and the formula $$\dim \operatorname{Im}(f) = n - \dim \operatorname{Ker}(f)$$, the dimension of the image is $$4 - 2 = 2$$.

Moreover, every vector in $$\operatorname{Im}(f)$$ is a linear combination of the columns of $$A(3)$$, so the image of $$f$$ is the subspace spanned by these columns. Transposing $$A$$ and applying elementary row operations gives a basis of $$\operatorname{Im}(f)$$: $$(1, 2, 1)$$, $$(0, 1, -1)$$.

**(b)** The dimension of the image is the rank of the matrix

$$
A(\lambda) = \begin{pmatrix} 1 & \lambda & -1 & 2 \\ 2 & -1 & \lambda & 5 \\ 1 & 10 & -6 & 1 \end{pmatrix}.
$$

Elementary row operations give

$$
\begin{gathered}
\begin{pmatrix} 1 & 10 & -6 & 1 \\ 1 & \lambda & -1 & 2 \\ 2 & -1 & \lambda & 5 \end{pmatrix}
\longrightarrow
\begin{pmatrix} 1 & 10 & -6 & 1 \\ 0 & \lambda - 10 & 5 & 1 \\ 0 & -21 & \lambda + 12 & 3 \end{pmatrix} \\[6pt]
\longrightarrow
\begin{pmatrix} 1 & 10 & -6 & 1 \\ 0 & -21 & \lambda + 12 & 3 \\ 0 & \lambda - 10 & 5 & 1 \end{pmatrix} \\[6pt]
\longrightarrow
\begin{pmatrix} 1 & 10 & -6 & 1 \\ 0 & -21 & \lambda + 12 & 3 \\ 0 & 0 & \dfrac{(\lambda + 5)(\lambda - 3)}{21} & \dfrac{\lambda - 3}{7} \end{pmatrix}.
\end{gathered}
$$

Hence $$\operatorname{rank} A = 2$$ if $$\lambda = 3$$, and $$\operatorname{rank} A = 3$$ if $$\lambda \ne 3$$. Therefore the dimension of the image $$\operatorname{Im}(f)$$ is 2 if $$\lambda = 3$$, and 3 if $$\lambda \ne 3$$.

</details>

<details markdown="1">
<summary>Problem 3</summary>

**(a)** The derivative $$P'(x) = 4x^3 - 6x^2 = x^2(4x - 6)$$ has only two roots, $$x = 0$$ (of multiplicity 2) and $$x = \dfrac{3}{2}$$ (of multiplicity 1). Neither of them is a root of the original equation $$P(x) = 0$$. Hence the roots of $$P(x) = 0$$ are distinct.

**(b)** Note that $$P(x) = 0$$ if and only if $$x^4 = 2x^3 + 1$$. So if $$\alpha^3 = \beta^3$$, then $$\alpha^4 = \beta^4$$, and therefore $$\alpha = \beta$$.

**(c)** Let $$y = x^3$$, so $$x^4 = 2y + 1$$. Raising both sides to the third power gives $$x^{12} = (2y + 1)^3$$, hence $$y^4 = (2y + 1)^3$$. Therefore

$$
y^4 - 8y^3 - 12y^2 - 6y - 1 = 0.
$$

Combined with (b), the equation $$y^4 - 8y^3 - 12y^2 - 6y - 1 = 0$$ has 4 distinct roots $$\alpha^3, \beta^3, \gamma^3, \delta^3$$.

</details>

<details markdown="1">
<summary>Problem 4</summary>

**(a)** The characteristic polynomial is $$P_A(X) = (X - 1)(X - 2)$$. The eigenvalues are 1 and 2, with corresponding eigenvectors $$(1, 0)^T$$ and $$(-1, 1)^T$$. Hence for the matrix

$$
C = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix}
$$

we have

$$
C^{-1} AC = \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}.
$$

**(b)** From part (a),

$$
A = C \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix} C^{-1}.
$$

Together with associativity of matrix multiplication, this gives

$$
e^A = C \begin{pmatrix} e & 0 \\ 0 & e^2 \end{pmatrix} C^{-1} = \begin{pmatrix} e & e - e^2 \\ 0 & e^2 \end{pmatrix}.
$$

</details>

<details markdown="1">
<summary>Problem 5</summary>

**(a)** Write $$A = \bigl(a_{ij}\bigr)_{3 \times 3}$$ and $$A^{-1} = \bigl(b_{ij}\bigr)_{3 \times 3}$$. Since $$A$$ and $$A^{-1}$$ are invertible, every row and every column of each of them contains at least one entry equal to 1. For $$1 \leqslant k \leqslant 3$$,

$$
1 = a_{k1} b_{1k} + a_{k2} b_{2k} + a_{k3} b_{3k}.
$$

Hence there is a unique $$m \in \{1, 2, 3\}$$ such that $$a_{km} = b_{mk} = 1$$. In particular, every row of $$A$$ contains exactly one entry equal to 1. If two such entries equal to 1 lay in the same column, then some column would consist entirely of zeros, which is impossible. So every row and every column of $$A$$ contains exactly one entry equal to 1, and then the inverse of $$A$$ also consists only of 0s and 1s. The set $$P_3$$ consists of the following matrices:

$$
\begin{gathered}
\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}, \quad
\begin{pmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}, \quad
\begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}, \\[4pt]
\begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}, \quad
\begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{pmatrix}, \quad
\begin{pmatrix} 0 & 0 & 1 \\ 0 & 1 & 0 \\ 1 & 0 & 0 \end{pmatrix}.
\end{gathered}
$$

**(b)** We show that there is a bijection between $$P_n$$ and the set $$S_n$$ of permutations of $$n$$ elements. Write $$A = \bigl(a_{ij}\bigr)_{n \times n}$$ and $$A^{-1} = \bigl(b_{ij}\bigr)_{n \times n}$$. Since $$A$$ and $$A^{-1}$$ are invertible, every row and every column of each of them contains at least one entry equal to 1. For $$1 \leqslant k \leqslant n$$,

$$
1 = \sum_{j=1}^{n} a_{kj} b_{jk}. \tag{1}
$$

Hence there is an $$m \in \{1, 2, \ldots, n\}$$ such that $$a_{km} = b_{mk} = 1$$. We show that such an $$m$$ is unique. Suppose some $$m' \ne m$$ satisfies $$a_{km'} = 1$$. Then (1) gives $$b_{m'k} = 0$$. Since row $$m'$$ of $$A^{-1}$$ contains at least one entry equal to 1, there is $$l \ne k$$ with $$b_{m'l} = 1$$. Hence $$\bigl(AA^{-1}\bigr)_{kl} \geqslant 1$$, which is impossible because $$k \ne l$$. So the index $$m$$ corresponding to $$k$$ is unique; denote it by $$m = \sigma(k)$$. Since every column of $$A$$ contains at least one entry equal to 1, $$\sigma$$ is a surjective map from $$\{1, 2, \ldots, n\}$$ to itself. Hence $$\sigma$$ (which depends on $$A$$) is a bijection, that is, a permutation of $$\{1, 2, \ldots, n\}$$. The correspondence sending $$A = \bigl(a_{ij}\bigr)_{n \times n}$$ to the permutation $$\sigma$$ defined by letting $$a_{k\sigma(k)}$$ be the unique entry equal to 1 in row $$k$$ is an injective map from $$P_n$$ to $$S_n$$. We show that it is surjective. Given a permutation $$\sigma \in S_n$$, let $$A = \bigl(a_{ij}\bigr)_{n \times n}$$ be the matrix whose $$k$$-th row has $$a_{k\sigma(k)} = 1$$ and all other entries 0, and let $$B = \bigl(b_{ij}\bigr)_{n \times n}$$ be the matrix whose $$k$$-th row has $$b_{k\sigma^{-1}(k)} = 1$$ and all other entries 0. Then $$B$$ is the inverse of $$A$$, so $$A \in P_n$$. Thus the correspondence between $$A$$ and $$\sigma$$ is a bijection between $$P_n$$ and $$S_n$$, and $$P_n$$ has $$n!$$ elements.

</details>

<p class="mp-credit">Source: Proceedings of the 29th Mathematics Olympiad for University and High School Students, Huế, 2–8 April 2023, official exam and solutions, Algebra Division B. English translation. A sign in the determinant computation in the solutions in the proceedings has been corrected.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

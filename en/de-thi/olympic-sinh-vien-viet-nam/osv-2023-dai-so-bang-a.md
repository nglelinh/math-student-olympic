---
layout: page
title: "Vietnam Student Mathematics Olympiad 2023, Algebra Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2023-dai-so-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2023, Algebra Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 29th Mathematics Olympiad for University and High School Students, Huế, 2–8 April 2023 &middot; Official exam &middot; Algebra, Division A &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Algebra Division A paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$\mathbb{R}[X]_{2023}$$ denote the $$\mathbb{R}$$-vector space of polynomials in one variable of degree at most 2023. Let $$f$$ be the map that sends each polynomial to its second derivative:

$$
\begin{gathered}
f : \mathbb{R}[X]_{2023} \to \mathbb{R}[X]_{2023}, \\
p(X) \mapsto p''(X).
\end{gathered}
$$

Let $$g = \underbrace{f \circ f \circ \cdots \circ f}_{870 \text{ times}}$$ be the composition of the map $$f$$ with itself 870 times.

(a) Prove that $$g$$ is a linear map from $$\mathbb{R}[X]_{2023}$$ to itself.

(b) Find the dimension and a basis of the image space $$\operatorname{Im}(g)$$ and of the kernel $$\operatorname{Ker}(g)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.**

(a) A city has two plants: a power plant (E) and a water plant (W). To produce electricity, plant (E) needs as input electricity that it produced earlier and water from plant (W). Likewise, to produce water, plant (W) needs water that it produced itself as well as electricity from plant (E). More precisely:

- To produce an amount of electricity worth 1 dong, plant (E) needs an amount of electricity worth 0.3 dong that it produced earlier and an amount of water worth 0.1 dong from plant (W);
- To produce an amount of water worth 1 dong, plant (W) needs an amount of electricity worth 0.2 dong from plant (E) and an amount of water worth 0.4 dong that it produced earlier.

The city authorities require the two plants to deliver to the population an amount of electricity worth 12 billion dong and an amount of water worth 8 billion dong. In total, how many billion dong worth of electricity and of water must each plant actually produce in order to meet the population's demand?

(b) Let $$A = \bigl(a_{ij}\bigr)_{2 \times 2}$$ be a matrix whose entries are all non-negative real numbers and such that the sum of the entries in each column of $$A$$ is less than 1. For an arbitrary column vector $$d = (d_1, d_2)^T$$, prove that there is a unique column vector $$x = (x_1, x_2)^T$$ such that $$x = Ax + d$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$\alpha, \beta, \gamma, \delta$$ be complex numbers such that the polynomial $$x^4 - 2x^3 - 1$$ equals $$(x - \alpha)(x - \beta)(x - \gamma)(x - \delta)$$.

(a) Prove that the numbers $$\alpha, \beta, \gamma, \delta$$ are pairwise distinct.

(b) Prove that the numbers $$\alpha^3, \beta^3, \gamma^3, \delta^3$$ are also pairwise distinct.

(c) Compute the value of $$\alpha^3 + \beta^3 + \gamma^3 + \delta^3$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** For every square matrix $$A$$ with complex entries, define

$$
\sin A = \lim_{k \to \infty} \sum_{n=0}^{k} \frac{(-1)^n}{(2n+1)!} A^{2n+1}.
$$

(Here the limit matrix is the matrix whose entries are the limits of the corresponding entries of the partial sums $$S_k = \sum_{n=0}^{k} \frac{(-1)^n}{(2n+1)!} A^{2n+1}$$. This limit matrix always exists.)

(a) Find the entries of the matrix $$\sin A$$ for

$$
A = \begin{pmatrix} 1 & -1 \\ 0 & 2 \end{pmatrix}.
$$

(b) Let $$x, y$$ be arbitrary real numbers. Find, in terms of $$x, y$$, the entries of the matrix $$\sin A$$ for

$$
A = \begin{pmatrix} x & y \\ 0 & x \end{pmatrix}.
$$

(c) Does there exist a $$2 \times 2$$ matrix $$A$$ with real entries such that

$$
\sin A = \begin{pmatrix} 1 & 2023 \\ 0 & 1 \end{pmatrix}?
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$P_n$$ denote the set of all invertible $$n \times n$$ matrices $$A$$ such that the entries of $$A$$ and of $$A^{-1}$$ are all equal to 0 or 1.

(a) For $$n = 3$$, find all matrices in $$P_3$$.

(b) Count the elements of $$P_n$$ for an arbitrary positive integer $$n$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**(a)** Since every map $$f$$ is linear, its composition with itself is also linear. Hence the map $$g$$ is linear.

**(b)** The image of $$g$$ is spanned by the vectors $$g(1), g(X), \ldots, g\bigl(X^{2023}\bigr)$$. Note that

$$
g\bigl(X^k\bigr) =
\begin{cases}
0 & \text{if } k < 1740, \\
k(k-1) \cdots (k-1739)\, X^{k-1740} & \text{if } k \geqslant 1740.
\end{cases}
$$

Hence a basis of $$\operatorname{Im}(g)$$ is $$\bigl(1, X, X^2, \ldots, X^{283}\bigr)$$, so $$\dim(\operatorname{Im} g) = 284$$.

Consider an arbitrary polynomial $$p(X) = a_0 + a_1 X + a_2 X^2 + \cdots + a_{2023} X^{2023}$$. Then $$g(p)$$ has the form

$$
g(p)(X) = b_0 + b_1 X + \cdots + b_{283} X^{283}.
$$

The polynomial $$p(X)$$ lies in $$\operatorname{Ker}(g)$$ if and only if $$b_0 + b_1 X + \cdots + b_{283} X^{283} = 0$$, if and only if

$$
a_{1740} = a_{1741} = \cdots = a_{2023} = 0.
$$

Hence a basis of $$\operatorname{Ker}(g)$$ is $$\bigl(1, X, X^2, \ldots, X^{1739}\bigr)$$, so $$\dim \operatorname{Ker}(g) = 1740$$.

</details>

<details markdown="1">
<summary>Problem 2</summary>

**(a)** Let $$x_1, x_2$$ be the (total) values, in billion dong, that plants (E) and (W) respectively must produce. Then we have the equations

$$
\begin{cases}
x_1 = 0.3\, x_1 + 0.2\, x_2 + 12, \\
x_2 = 0.1\, x_1 + 0.4\, x_2 + 8.
\end{cases}
$$

Indeed, when plant (E) produces electricity worth $$x_1$$ billion dong, it uses $$0.3\, x_1$$ as input for itself and supplies electricity worth $$0.2\, x_2$$ billion dong to plant (W), leaving electricity worth 12 billion for the population. This gives the first equation, and the second follows similarly. Then $$x = Ax + d$$, where

$$
A = \begin{pmatrix} 0.3 & 0.2 \\ 0.1 & 0.4 \end{pmatrix}, \quad
x = \begin{pmatrix} x_1 \\ x_2 \end{pmatrix}, \quad
d = \begin{pmatrix} 12 \\ 8 \end{pmatrix}.
$$

Hence

$$
x = (I - A)^{-1} d = \begin{pmatrix} 22 \\ 17 \end{pmatrix}.
$$

So plant (E) must produce a total worth 22 billion dong, and plant (W) a total worth 17 billion dong.

**(b)** For $$A = \bigl(a_{ij}\bigr)_{2 \times 2}$$ we have

$$
I - A = \begin{pmatrix} 1 - a_{11} & -a_{12} \\ -a_{21} & 1 - a_{22} \end{pmatrix}.
$$

We prove that $$I - A$$ is invertible. Suppose, to the contrary, that $$I - A$$ is not invertible. Then the rows of the matrix are linearly dependent, that is, there is a pair $$(a_1, a_2)$$, not both zero, such that

$$
a_1 \alpha_1 + a_2 \alpha_2 = (0, 0),
$$

where $$\alpha_i$$ is the $$i$$-th row. Hence

$$
\begin{cases}
a_1(1 - a_{11}) - a_2 a_{21} = 0, \\
-a_1 a_{12} + a_2(1 - a_{22}) = 0.
\end{cases}
$$

Without loss of generality assume $$\lvert a_1 \rvert = \max\bigl\{\lvert a_1 \rvert, \lvert a_2 \rvert\bigr\} > 0$$. The system gives

$$
a_1 = a_1 a_{11} + a_2 a_{21}.
$$

Therefore

$$
\begin{gathered}
0 < \lvert a_1 \rvert \leqslant \lvert a_1 \rvert a_{11} + \lvert a_2 \rvert a_{21} \\
\leqslant \lvert a_1 \rvert (a_{11} + a_{21}) < \lvert a_1 \rvert.
\end{gathered}
$$

This is impossible. So the assumption is false and $$I - A$$ is invertible. It follows that the equation has the unique solution $$x = (I - A)^{-1} d$$.

*(Remark: the statement remains true for an arbitrary square matrix $$A$$ of order $$n$$.)*

</details>

<details markdown="1">
<summary>Problem 3</summary>

**(a)** Let $$P(x) = x^4 - 2x^3 - 1$$. The derivative $$P'(x) = 4x^3 - 6x^2 = x^2(4x - 6)$$ has only two roots, $$x = 0$$ (of multiplicity 2) and $$x = \dfrac{3}{2}$$ (of multiplicity 1). Neither of them is a root of the original equation $$P(x) = 0$$. Hence the roots of $$P(x) = 0$$ are distinct.

**(b)** Note that $$P(x) = 0$$ if and only if $$x^4 = 2x^3 + 1$$. So if $$\alpha^3 = \beta^3$$, then $$\alpha^4 = \beta^4$$, and therefore $$\alpha = \beta$$.

**(c)** Let $$y = x^3$$, so $$x^4 = 2y + 1$$. Raising both sides to the third power gives $$x^{12} = (2y + 1)^3$$, hence $$y^4 = (2y + 1)^3$$. Therefore

$$
y^4 - 8y^3 - 12y^2 - 6y - 1 = 0.
$$

Combined with (b), the equation $$y^4 - 8y^3 - 12y^2 - 6y - 1 = 0$$ has 4 distinct roots $$\alpha^3, \beta^3, \gamma^3, \delta^3$$. By Vieta's theorem, $$\alpha^3 + \beta^3 + \gamma^3 + \delta^3 = 8$$.

</details>

<details markdown="1">
<summary>Problem 4</summary>

**(a)** Note that $$A$$ is diagonalizable:

$$
\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \cdot A \cdot \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}.
$$

Hence

$$
A = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} \cdot \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix} \cdot \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}.
$$

By associativity of matrix multiplication,

$$
\begin{gathered}
\sin(A) = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} \cdot \begin{pmatrix} \sin 1 & 0 \\ 0 & \sin 2 \end{pmatrix} \cdot \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \\
= \begin{pmatrix} \sin 1 & \sin 1 - \sin 2 \\ 0 & \sin 2 \end{pmatrix}.
\end{gathered}
$$

**(b)** By induction,

$$
A^n = \begin{pmatrix} x^n & n x^{n-1} y \\ 0 & x^n \end{pmatrix}.
$$

Hence

$$
\sin\begin{pmatrix} x & y \\ 0 & x \end{pmatrix} = \begin{pmatrix} \sin x & y \cos x \\ 0 & \sin x \end{pmatrix}.
$$

**(c)** Every $$2 \times 2$$ matrix $$A$$ with complex entries is similar, via an invertible matrix $$C$$ with complex entries, to one of the two matrices

$$
\begin{pmatrix} \lambda_1 & 0 \\ 0 & \lambda_2 \end{pmatrix}, \qquad \begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}.
$$

Indeed, if $$A$$ is not diagonalizable, then its characteristic polynomial has the form

$$
P_A(X) = (X - \lambda)^2.
$$

Choose any $$\alpha_2$$ not in $$V_\lambda = \operatorname{Ker}(A - \lambda I_2)$$ and set $$\alpha_1 = (A - \lambda I_2)(\alpha_2)$$. Then

$$
\begin{cases}
A\alpha_1 = \lambda \alpha_1, \\
A\alpha_2 = \alpha_1 + \lambda \alpha_2.
\end{cases}
$$

So if $$C$$ has columns $$\alpha_1, \alpha_2$$, then

$$
C^{-1} AC = \begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}.
$$

We consider two cases: $$A$$ is diagonalizable over the complex numbers, and $$A$$ is not.

*Case 1:* $$A$$ is diagonalizable over the complex numbers, that is, there is an invertible matrix with complex entries ($$C \in \mathrm{GL}_2(\mathbb{C})$$) such that $$C^{-1} AC$$ is diagonal. Then

$$
A = C \cdot \operatorname{diag}(\lambda_1, \lambda_2) \cdot C^{-1},
$$

where $$\operatorname{diag}(\lambda_1, \lambda_2)$$ is the diagonal matrix with diagonal entries $$\lambda_1, \lambda_2$$. By associativity of matrix multiplication,

$$
A^k = C \cdot \operatorname{diag}\bigl(\lambda_1^k, \lambda_2^k\bigr) \cdot C^{-1}
$$

for every non-negative integer $$k$$. Hence

$$
\sin(A) = C \cdot \operatorname{diag}\bigl(f(\lambda_1), f(\lambda_2)\bigr) \cdot C^{-1},
$$

where

$$
f(x) = \lim_{k \to \infty} \sum_{n=0}^{k} \frac{(-1)^n}{(2n+1)!} x^{2n+1}.
$$

So $$\sin(A)$$ is also diagonalizable. This is a contradiction, because the matrix

$$
\begin{pmatrix} 1 & 2023 \\ 0 & 1 \end{pmatrix}
$$

is not diagonalizable.

*Case 2:* $$A$$ is not diagonalizable over the complex numbers. Then the characteristic polynomial has a double root $$\lambda$$, and there is an invertible matrix $$C$$ with complex entries such that

$$
C^{-1} AC = \begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix}.
$$

Since $$A$$ has real entries, the trace of $$A$$ is real, so $$\lambda \in \mathbb{R}$$. By part (b),

$$
\sin\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix} = \begin{pmatrix} \sin \lambda & \cos \lambda \\ 0 & \sin \lambda \end{pmatrix}.
$$

On the other hand,

$$
\sin\begin{pmatrix} \lambda & 1 \\ 0 & \lambda \end{pmatrix} = C^{-1} \sin(A)\, C,
$$

so

$$
C^{-1} \sin(A)\, C = \begin{pmatrix} \sin \lambda & \cos \lambda \\ 0 & \sin \lambda \end{pmatrix}.
$$

Suppose there exists $$A$$ such that

$$
\sin A = \begin{pmatrix} 1 & 2023 \\ 0 & 1 \end{pmatrix}.
$$

Then $$\sin \lambda = 1$$, which implies $$\cos \lambda = 0$$, so $$C^{-1} \sin(A)\, C = I_2$$ and hence $$\sin(A) = I_2$$. This is impossible. Therefore no such matrix exists.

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

<p class="mp-credit">Source: Proceedings of the 29th Mathematics Olympiad for University and High School Students, Huế, 2–8 April 2023, official exam and solutions, Algebra Division A. English translation. A few misprints in the solutions in the proceedings have been corrected.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

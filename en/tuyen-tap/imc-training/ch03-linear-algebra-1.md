---
layout: page
title: "Chapter 3: Linear Algebra I — IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch03-linear-algebra-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 3: Linear Algebra I</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 3 &middot; Pages 21–28
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Even very basic notions in linear algebra can make for interesting and challenging problems. Every year at the IMC, there will be at least one problem about this seemingly completely understood field of mathematics, and often there are even more. It is therefore imperative to familiarise yourself with the following concepts and tricks, which are most often exploited at the IMC.

## 3.1 Rank and nullity

We start by setting some notation, which can be found in any first year's course on the matter. Let $$k$$ be a field and let $$V$$ and $$W$$ be finite-dimensional $$k$$-vector spaces. With very few exceptions, we will work with $$k \in \{\mathbb{R}, \mathbb{C}\}$$. Let $$A : V \to W$$ be a linear map.

**Definition 3.1.** The dimension of the image of $$A$$ is called the *rank* of $$A$$, denoted $$\operatorname{rk}(A)$$. The dimension of the kernel of $$A$$ is called the *nullity* of $$A$$, denoted $$\operatorname{nul}(A)$$.

These two quantities satisfy a few very basic properties, which we leave to the reader to convince or remind themselves of.

**Proposition 3.2.** *Let $$A : V \to W$$ and $$B : W \to U$$ be linear maps. Then:*

- *We have $$\operatorname{rk}(A) \leqslant \min(\dim_k(V), \dim_k(W))$$.*
- *We have $$\operatorname{rk}(BA) \leqslant \min(\operatorname{rk}(A), \operatorname{rk}(B))$$.*
- *If $$\operatorname{rk}(A) = \dim_k(W)$$, then $$\operatorname{rk}(BA) = \operatorname{rk}(B)$$.*
- *If $$\operatorname{rk}(B) = \dim_k(W)$$, then $$\operatorname{rk}(BA) = \operatorname{rk}(A)$$.*
- *We have $$\operatorname{rk}(A + B) \leqslant \operatorname{rk}(A) + \operatorname{rk}(B)$$.*
- *We have $$\operatorname{rk}(A) + \operatorname{nul}(A) = \dim_k(V)$$.*
- *We have $$\operatorname{rk}(A) + \operatorname{rk}(B) \leqslant \operatorname{rk}(BA) + \dim_k(W)$$. (Sylvester's Inequality)*

If we choose bases for both the source and the target of a linear map $$A$$, we may represent $$A$$ as a matrix. In this language, the rank of $$A$$ is equal to the greatest number of linearly independent columns we can find, which is the same as the greatest number of linearly independent rows that we can find. This number does not change when adding other columns some number of times to a given column, and similarly for rows. IMC problems are most often phrased in terms of matrices, but it can help to think about matrices in the language of linear operators instead, not in small part because many of the above results become much more intuitive in this context.

## 3.2 Similarity and commuting

We continue with the following cute trick that seems innocent, but at times proves to be supremely useful. Namely, matrices do not commute in general, but in rare occasions we are allowed to swap matrices around.

**Lemma 3.3.** *Let $$A$$ and $$B$$ be $$n \times n$$-matrices. Then*

$$AB = I_n \iff BA = I_n.$$

We also record the following fact about commuting matrices.

**Proposition 3.4.** *Let $$A$$ and $$B$$ be $$n \times n$$-matrices that commute; i.e. that satisfy $$AB = BA$$. Then they share a common eigenvector.*

The following theorem is the focus point of many first courses on linear algebra.

**Theorem 3.5.** *Every real symmetric matrix is diagonalisable. In fact, there exists an orthogonal basis of eigenvectors, and all eigenvalues are real.*

The concept of being diagonalisable is closely related to that of similar matrices; we say $$A$$ and $$B$$ are *similar* if for some invertible matrix $$P$$, we have $$B = PAP^{-1}$$. Similar matrices represent the same linear map, just for a different choice of basis. As such, almost all meaningful properties of similar matrices coincide, from trace and determinant to eigenvalues and rank. If $$v$$ is an eigenvector for $$A$$, then $$Pv$$ is one for $$PAP^{-1}$$. The following result is even more precise.

**Proposition 3.6.** *The following equality of characteristic polynomials is true: $$p_A = p_{PAP^{-1}}$$. In particular, we have $$p_{AB} = p_{BA}$$.*

Not every matrix is diagonalisable, but we can always get close.

**Lemma 3.7.** (Schur) *For any square matrix $$A$$, there exists some (unitary) matrix $$Q$$ such that $$QAQ^{-1}$$ is upper-triangular.*

This can be strengthened; even if a matrix $$A$$ is not diagonalisable, it can always be brought into Jordan normal form. This is a special kind of upper-triangular matrix, which consists of blocks of the form

$$\begin{pmatrix} \lambda & 1 & 0 & \ldots & 0 & 0 \\ 0 & \lambda & 1 & \ldots & 0 & 0 \\ 0 & 0 & \lambda & \ldots & 0 & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\ 0 & 0 & 0 & \ldots & \lambda & 1 \\ 0 & 0 & 0 & \ldots & 0 & \lambda \end{pmatrix}$$

placed on the diagonal, with zeroes elsewhere; here the $$\lambda$$ are the eigenvalues of $$A$$. Finally, sometimes when tasked to prove something for general matrices $$A$$, we may reduce to the case of diagonalisable matrices for free, which can make a huge difference.

Namely, if the problem asks to prove a polynomial identity about all or a certain class of matrices, then often the diagonalisable matrices are dense inside this set. If a polynomial identity holds on a dense subset, it must hold on the full space. This can yield quicker proofs of many known theorems and is sometimes useful at the IMC. This can be used to prove the non-obvious but sometimes useful fact that any matrix $$A$$ is similar to its transpose $$A^\top$$. Even though some linear algebra questions, even at the IMC, are direct applications of the material discussed in this brief introduction, most will require a thorough understanding of the interplay between linear maps and matrices, and will require one or multiple creative and key insights to solve.

## 3.3 Examples

**Example 3.8.** Let $$A$$ be a real $$n \times n$$-matrix satisfying $$A^3 = 0$$. Let $$\mathbf{1}$$ be the $$n \times n$$ matrix containing only $$1$$'s. For which $$n$$ can we conclude that $$\det(A + \mathbf{1}) = 0$$?

**Solution:** We use Sylvester's inequality to deduce that

$$2\operatorname{rk}(A) \leqslant \operatorname{rk}(A^2) + n.$$

Similarly, we may apply it again to find that

$$\operatorname{rk}(A) + \operatorname{rk}(A^2) \leqslant \operatorname{rk}(A^3) + n = n.$$

Adding these inequalities gives us

$$3\operatorname{rk}(A) + \operatorname{rk}(A^2) \leqslant \operatorname{rk}(A^2) + 2n \implies \operatorname{rk}(A) \leqslant 2n/3.$$

Now clearly $$\operatorname{rk}(\mathbf{1}) = 1$$, so we find that

$$\operatorname{rk}(A + \mathbf{1}) \leqslant \operatorname{rk}(A) + \operatorname{rk}(\mathbf{1}) \leqslant 2n/3 + 1 < n$$

as soon as $$n > 3$$. If a matrix does not have full rank, it cannot be invertible; as such, $$\det(A + \mathbf{1}) = 0$$ as soon as $$n > 3$$. To see that the claim fails for $$n \leqslant 3$$, we invite the reader to consider the matrices

$$A = (0), \quad A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \quad \text{and} \quad A = \begin{pmatrix} 0 & 1 & 1 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}$$

respectively. This solves the problem. $$\triangle$$

**Example 3.9.** *(IMC 2003)* Let $$A$$ and $$B$$ be $$n \times n$$-matrices satisfying the equation $$AB + A + B = 0$$. Prove that $$A$$ and $$B$$ commute and that $$\operatorname{rk}(A) = \operatorname{rk}(B)$$.

**Solution:** Note that

$$AB + A + B = 0 \iff AB + A + B + I = I \iff (A + I)(B + I) = I.$$

This means that $$A + I$$ and $$B + I$$ are each other's inverses, and as such, we also have that

$$(B + I)(A + I) = I \iff BA + A + B + I = I \iff BA + A + B = 0.$$

Comparing this result to the given equation yields that $$AB = BA$$, as desired. For the statement about ranks, note that

$$A(B + I) = AB + A = -B.$$

Since $$A$$ and $$B$$ now differ up to an invertible matrix, their ranks must be the same. $$\triangle$$

## 3.4 Exercises

**Problem 3.1.** Let $$n > k$$ be two positive integers and let $$A_i$$ for $$i = 1, \ldots, k$$ be an $$n \times n$$-matrix with $$\operatorname{rk}(A_i) = n - 1$$. Prove that $$A_1 \cdots A_k \neq 0$$.

**Problem 3.2.** Let $$A$$ and $$B$$ be two nilpotent matrices of the same size. Show that if $$A$$ and $$B$$ commute, then $$A + B$$ is also nilpotent. Is this still true if $$A$$ and $$B$$ do not commute?

**Problem 3.3.** Let $$A$$ be a matrix satisfying $$A^2 = I_n$$. Show that $$\operatorname{rk}(A + I) + \operatorname{rk}(A - I) = n$$. Does the converse hold?

**Problem 3.4.** Determine all invertible matrices $$A$$ with non-negative real entries such that $$A^{-1}$$ also has only non-negative real entries.

**Problem 3.5.** Determine the rank of the $$n \times n$$-matrix $$A$$ with entries $$a_{ij} = (i + j)^2$$.

**Problem 3.6.** Let $$A$$ and $$B$$ be two *distinct* matrices satisfying $$A^3 = B^3$$ and $$A^2 B = B^2 A$$. Can $$A^2 + B^2$$ be invertible?

**Problem 3.7.** Let $$P$$ and $$Q$$ be square matrices of the same size, satisfying $$P^2 + P = Q^2 + Q$$ and such that $$P + Q + I$$ is invertible. Show that $$\operatorname{rk}(P) = \operatorname{rk}(Q)$$.

**Problem 3.8.** Let $$A$$ be an $$n \times n$$-matrix with $$a_{ij} \in \{0, 1\}$$ for all $$1 \leqslant i, j \leqslant n$$. Suppose further that $$a_{ii} = 0$$ and $$a_{ij} + a_{ji} = 1$$ for all $$i \neq j$$. Prove that $$\operatorname{rk}(A) \geqslant n - 1$$.

**Problem 3.9.** Let $$A$$ be a $$3 \times 3$$-matrix with rational entries. Suppose that $$A^8 = I_3$$. Prove that even $$A^4 = I_3$$.

**Problem 3.10.** Let $$A$$ be a $$2 \times 2$$-matrix with integer coefficients. Suppose that $$A^n = I_2$$ for some $$n$$ coprime to $$6$$. Prove that $$A = I_2$$.

**Problem 3.11.** Let $$A$$ and $$B$$ be complex $$2 \times 2$$-matrices such that $$AB - BA = B^2$$. Prove that $$A$$ and $$B$$ commute.

**Problem 3.12.** Let $$A$$ and $$B$$ be complex $$2 \times 2$$-matrices such that $$A^2 + B^2 = 2AB$$. Prove that $$A$$ and $$B$$ commute and that their traces are equal.

**Problem 3.13.** Let $$A, B, C$$ be $$n \times n$$ matrices such that $$C$$ commutes with both $$A$$ and $$B$$. Suppose further that $$C^2 = I_n$$ and $$AB = 2(A + B)C$$. Show that $$A$$ and $$B$$ also commute. If further $$A + B + C = 0$$, show that $$\operatorname{rk}(A - C) + \operatorname{rk}(B - C) = n$$.

**Problem 3.14.** ($$\ast$$) Let $$A$$ be a $$3 \times 2$$-matrix and $$B$$ a $$2 \times 3$$-matrix. Suppose that

$$AB = \begin{pmatrix} 8 & 2 & -2 \\ 2 & 5 & 4 \\ -2 & 4 & 5 \end{pmatrix}.$$

Determine $$BA$$.

**Problem 3.15.** Let $$M$$ be a $$3 \times 3$$ magic square and view it as a matrix. Prove that for any odd positive integer $$n$$, the matrix $$M^n$$ is also a magic square.

**Problem 3.16.** ($$\ast$$) Let $$S$$ be the set of $$2 \times 2$$-matrices of the form

$$\begin{pmatrix} a & a + d \\ a + 2d & a + 3d \end{pmatrix}.$$

Find all $$M \in S$$ such that for some $$k > 1$$, we have that also $$M^k \in S$$.

## 3.5 IMC Problems

**Problem 3.17.** (1994) Let $$n \geqslant 2$$ be an integer and let $$A$$ be an invertible $$n \times n$$-matrix with positive real entries. Show that $$A^{-1}$$ contains at most $$n^2 - 2n$$ zeroes. How many zeroes occur in the inverse of

$$\begin{pmatrix} 1 & 1 & 1 & 1 & \ldots & 1 \\ 1 & 2 & 2 & 2 & \ldots & 2 \\ 1 & 2 & 1 & 1 & \ldots & 1 \\ 1 & 2 & 1 & 2 & \ldots & 2 \\ \vdots & \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & 2 & 1 & 2 & \ldots & \ldots \end{pmatrix}?$$

**Problem 3.18.** (1994) Let $$A$$ be a diagonal matrix and let $$d(\lambda)$$ for $$\lambda \in \mathbb{R}$$ denote the number of times $$\lambda$$ occurs on the diagonal of $$A$$. Show that the dimension of the space of matrices $$B$$ that commute with $$A$$ is given by $$\sum d(\lambda)^2$$.

**Problem 3.19.** (1995) Let $$X$$ be an invertible $$n \times n$$-matrix with columns $$X_1, X_2, \ldots, X_n$$. Let $$Y$$ be the matrix with columns $$X_2, X_3, \ldots, X_n, 0$$. Show that the matrix $$A = YX^{-1}$$ and the matrix $$B = X^{-1}Y$$ both have rank $$n - 1$$, yet are nilpotent.

**Problem 3.20.** (1995) Let $$A$$ and $$B$$ be real $$n \times n$$-matrices with the property that there exist $$n + 1$$ distinct real numbers $$t_0, \ldots, t_n$$ such that the matrices $$A + t_i B$$ are nilpotent for all $$0 \leqslant i \leqslant n$$. Show that both $$A$$ and $$B$$ are nilpotent themselves.

**Problem 3.21.** (1995) Let $$A$$ be a real $$n \times n$$-matrix with the property that any $$u \in \mathbb{R}^n$$ is orthogonal to $$Au$$. Show that $$A$$ is skew-symmetric.

**Problem 3.22.** (1996) Given a positive integer $$n$$, find the largest possible integer $$k$$ such that there exists a set of pairwise commuting $$n \times n$$-matrices $$A_1, \ldots, A_k$$ further satisfying that $$A_i^2 = I_n$$ for all $$1 \leqslant i \leqslant k$$.

**Problem 3.23.** (1997) Let $$A$$ and $$B$$ be real $$n \times n$$-matrices such that $$A^2 + B^2 = AB$$. Prove that if $$BA - AB$$ is invertible, then $$n$$ is divisible by $$3$$.

**Problem 3.24.** (1998) Let $$V = \mathbb{R}^{10}$$ and let $$U_1 \subset U_2 \subset V$$ be subspaces with $$\dim(U_1) = 3$$ and $$\dim(U_2) = 6$$. Let $$\mathcal{E}$$ be the space of linear maps $$T : V \to V$$ such that $$T(U_1) \subset U_1$$ and $$T(U_2) \subset U_2$$. Determine $$\dim(\mathcal{E})$$.

**Problem 3.25.** (1998) Let $$V$$ be a real vector space and let $$f, f_1, \ldots, f_k : V \to \mathbb{R}$$ be linear maps. Suppose that $$f(x) = 0$$ whenever $$f_1(x) = \ldots = f_k(x) = 0$$. Show that $$f$$ can be written as a linear combination of the $$f_1, \ldots, f_k$$.

**Problem 3.26.** (2002) Let $$A$$ be a complex $$n \times n$$-matrix. Show that $$A\overline{A} = I_n$$ if and only if for some invertible matrix $$S$$, we have $$A = S\overline{S}^{-1}$$.

**Problem 3.27.** (2004) Let $$A$$ be a real $$4 \times 2$$-matrix and $$B$$ a real $$2 \times 4$$ matrix such that

$$AB = \begin{pmatrix} 1 & 0 & -1 & 0 \\ 0 & 1 & 0 & -1 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 1 \end{pmatrix}.$$

Determine $$BA$$.

**Problem 3.28.** (2005) Let $$A = (a_{ij})$$ be the $$n \times n$$-matrix given by $$a_{ij} = i + j$$. Find $$\operatorname{rk}(A)$$.

**Problem 3.29.** (2006) ($$\ast$$) Let $$v_0 = 0$$ and let $$v_1, \ldots, v_{n+1} \in \mathbb{R}^n$$ be such that the norm $$\lvert v_i - v_j \rvert$$ is rational for all $$0 \leqslant i, j \leqslant n + 1$$. Prove that $$v_1, \ldots, v_{n+1}$$ are linearly dependent over $$\mathbb{Q}$$.

**Problem 3.30.** (2007) Let $$n \geqslant 2$$ be an integer. What is the smallest possible rank of an $$n \times n$$-matrix whose coefficients are precisely the numbers $$1, 2, \ldots, n^2$$? What about the greatest possible rank?

**Problem 3.31.** (2008) For each positive integer $$k$$, find the smallest positive integer $$n$$ for which there exist real $$n \times n$$-matrices $$A_1, \ldots, A_k$$ such that $$A_i^2 = 0$$ and $$A_i A_j = A_j A_i$$ for all indices $$1 \leqslant i, j \leqslant k$$, with the additional property that $$A_1 \cdots A_k \neq 0$$.

**Problem 3.32.** (2009) Let $$A, B$$ and $$C$$ be $$n \times n$$-matrices with $$A$$ invertible. Suppose that the equation $$C(A - B) = A^{-1}B$$ holds. Prove that $$(A - B)C = BA^{-1}$$.

**Problem 3.33.** (2010) ($$\ast$$) Let $$A$$ be a symmetric matrix over $$\mathbb{F}_2$$ all of whose diagonal entries are zero. Prove that for each positive integer $$n$$, each column of $$A^n$$ contains at least one zero.

**Problem 3.34.** (2012) Let $$n$$ be a positive integer. Determine the smallest possible rank of an $$n \times n$$-matrix with only zeros on its diagonal and positive entries elsewhere.

**Problem 3.35.** (2013) ($$\ast$$) Let $$v_1, \ldots, v_n$$ be unit vectors in $$\mathbb{R}^n$$. Show that there exists some unit vector $$u$$ such that $$\lvert \langle u, v_i \rangle \rvert \leqslant 1/\sqrt{n}$$ for all $$1 \leqslant i \leqslant n$$.

**Problem 3.36.** (2016) Let $$n$$ be a positive integer. We say a set of $$n \times n$$-matrices $$\{A_1, \ldots, A_k\}$$ is *interesting* if $$A_i^2 \neq 0$$ for all $$1 \leqslant i \leqslant k$$ and $$A_i A_j = 0$$ for all $$i \neq j$$. Show that the largest possible interesting set is precisely of size $$n$$.

**Problem 3.37.** (2018) Determine all rational numbers $$a$$ for which the matrix

$$\begin{pmatrix} a & -a & -1 & 0 \\ a & -a & 0 & -1 \\ 1 & 0 & a & -a \\ 0 & 1 & a & -a \end{pmatrix}$$

is the square of a matrix with all rational entries.

**Problem 3.38.** (2018) Let $$k$$ be a positive integer. Determine the smallest integer $$n$$ with the property that there exist $$k$$ non-zero vectors $$v_1, \ldots, v_k \in \mathbb{R}^n$$ such that for any two indices $$i, j$$ with $$\lvert i - j \rvert > 1$$, the vectors $$v_i$$ and $$v_j$$ must be orthogonal. How does the answer change if we require $$v_i$$ and $$v_j$$ to be orthogonal if and only if $$\lvert i - j \rvert > 1$$?

**Problem 3.39.** (2019) Determine all positive integers $$n$$ for which there exist $$n \times n$$ real invertible matrices $$A$$ and $$B$$ satisfying $$AB - BA = B^2 A$$.

**Problem 3.40.** (2021) Let $$A$$ be a real $$n \times n$$-matrix such that $$A^3 = 0$$. Determine all matrices $$X$$ such that $$X + AX + XA^2 = A$$.

**Problem 3.41.** (2021) Let $$p$$ be a prime number. Show that there is no injective group homomorphism from $$GL_2(\mathbb{Z}/p\mathbb{Z})$$ to the permutation group $$S_p$$.

**Problem 3.42.** (2022) Let $$A_1, \ldots, A_k$$ be $$n \times n$$-matrices satisfying $$A_i^2 = A_i$$ and further $$A_i A_j = -A_j A_i$$ for all $$1 \leqslant i < j \leqslant k$$. Prove that for some $$i$$, we must have $$\operatorname{rk}(A_i) \leqslant n/k$$.

**Problem 3.43.** (2022) Let $$A, B$$ and $$C$$ be $$n \times n$$ matrices with complex entries satisfying

$$A^2 = B^2 = C^2 \quad \text{and} \quad B^3 = ABC + 2I.$$

Prove that $$A^6 = I$$.

</article>

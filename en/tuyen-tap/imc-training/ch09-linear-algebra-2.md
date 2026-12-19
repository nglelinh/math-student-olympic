---
layout: page
title: "Chapter 9: Linear Algebra II — IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch09-linear-algebra-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 9: Linear Algebra II</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 9 &middot; Pages 71–76
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

It is very common at the IMC to heavily exploit the intricate and delicate logic associated with the interplay between matrices and polynomials of them. These are quite closely linked to the theory of eigenvalues of all the quantities associated with them, as we will explore in the forthcoming. Throughout we will work only over algebraically closed fields $$k$$.

## 9.1 Polynomials and eigenvalues

From now on, we will assume that $$A : V \to V$$ is a linear endomorphism of some $$k$$-vector space $$V$$ of dimension $$n \geqslant 1$$. We recall the following definitions.

**Definition 9.1.** Recall that an *eigenvector* $$v \neq 0$$ of a linear map $$A$$ is a vector such that $$Av = \lambda v$$ for some $$\lambda \in k$$. Here $$\lambda$$ is called the corresponding *eigenvalue*. The *characteristic polynomial* of $$A$$ is given by $$p_A(x) = \det(xI_n - A)$$, which is monic of degree $$n$$. By construction,

$$\lambda \text{ is an eigenvalue of } A \iff p_A(\lambda) = 0.$$

The *analytic multiplicity* $$a(\lambda)$$ of the eigenvalue $$\lambda$$ is defined as the multiplicity of the zero of $$p_A(x)$$ at $$x = \lambda$$. The *geometric multiplicity* $$g(\lambda)$$ of the eigenvalue $$\lambda$$ is defined as the dimension of the $$\lambda$$-eigenspace of $$A$$; in other words

$$g(\lambda) := \dim(E_\lambda) \quad \text{where} \quad E_\lambda = \{v \in V \mid Av = \lambda v\}.$$

The eigenvalues of an upper- or lower-triangular matrix can be read off from its diagonal. The following theorem is very famous.

**Theorem 9.2.** *(Cayley-Hamilton)* It holds that $$p_A(A) = 0$$.

The multiplicities $$a(\lambda)$$ and $$g(\lambda)$$ are related to $$A$$ being diagonalisable or not; recall that this means that we can find a basis of $$V$$ consisting of eigenvectors of $$A$$.

**Proposition 9.3.** *Let $$A : V \to V$$ be a linear map and let $$\lambda$$ be an eigenvalue of $$A$$. Then $$g(\lambda) \leqslant a(\lambda)$$. A matrix is diagonalisable if and only if $$g(\lambda) = a(\lambda)$$ for all eigenvalues $$\lambda$$.*

The following proposition is sometimes useful.

**Proposition 9.4.** *Let $$A : V \to V$$ be a linear map and let $$\lambda_1, \dots, \lambda_n$$ be the eigenvalues of $$A$$ occurring with their algebraic multiplicities. Then for any polynomial $$p \in k[X]$$, the eigenvalues of the matrix $$p(A)$$ are given by $$p(\lambda_1), \dots, p(\lambda_n)$$.*

It also admits a converse, which is given by the following and is often even more useful than the Cayley-Hamilton Theorem.

**Proposition 9.5.** *Let $$A : V \to V$$ be a linear map and let $$p \in k[X]$$ be a polynomial such that $$p(A) = 0$$. Then all eigenvalues of $$A$$ are zeroes of $$p$$.*

It is important to note here that not every zero of $$p$$ must necessarily be an eigenvalue of $$A$$ and that the multiplicities of the zeroes of $$p$$ need not necessarily match those of $$\lambda$$ as an eigenvalue of $$A$$. However, there exists a *minimal polynomial* $$\mu_A \in k[X]$$ of $$A$$ with the property that

$$p(A) = 0 \iff \mu_A \mid p.$$

Now it is true that any zero of $$\mu_A$$ must necessarily be an actual eigenvalue of $$A$$, but the multiplicities need still not match. Finally, we have the following.

**Proposition 9.6.** *A matrix $$A$$ is diagonalisable if and only if the polynomial $$\mu_A \in k[X]$$ is squarefree; i.e. if it only has simple zeroes in an algebraic closure of $$k$$.*

## 9.2 Trace and determinant

The following two concepts capture a lot of information about a matrix.

**Definition 9.7.** Let $$A = (a_{ij})_{i,j=1}^n$$ be an $$n \times n$$-matrix. Then we define

$$\operatorname{tr}(A) = \sum_{i=1}^n a_{ii} \quad \text{and} \quad \det(A) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^n a_{i\sigma(i)}.$$

These quantities enjoy the following familiar properties.

**Proposition 9.8.** *Let $$A$$ and $$B$$ be $$n \times n$$-matrices. Then the following statements hold.*

- *For any $$c \in k$$, it holds that $$\operatorname{tr}(cA) = c\operatorname{tr}(A)$$ and $$\det(cA) = c^n \det(A)$$.*
- *It holds that $$\operatorname{tr}(AB) = \operatorname{tr}(BA)$$ and $$\det(AB) = \det(A)\det(B)$$.*
- *Swapping two columns or two rows of a matrix multiplies the determinant by $$-1$$. Adding one column a number of times to another, or adding one row a number of times to another, leaves the determinant invariant.*

**Proposition 9.9.** *For any linear endomorphism $$A$$, it holds that*

$$\operatorname{tr}(A) = \sum_{\lambda\text{ e.v.}} \lambda \quad \text{and} \quad \det(A) = \prod_{\lambda\text{ e.v.}} \lambda.$$

In other words, information about the eigenvalues of $$A$$ can give you valuable information about its trace and its determinant. Recall that a matrix $$A$$ is called *nilpotent* if $$A^k = 0$$ for some $$k \geqslant 0$$. We have many different ways of identifying these matrices.

**Proposition 9.10.** *For an $$n \times n$$-matrix $$A$$, the following are equivalent:*

- *$$A$$ is nilpotent;*
- *$$A^n = 0$$;*
- *All eigenvalues of $$A$$ are equal to $$0$$;*
- *$$\operatorname{tr}(A^k) = 0$$ for all $$1 \leqslant k \leqslant n$$.*

Finally, it is sometimes useful to not forget that $$\operatorname{tr}(A^\top) = \operatorname{tr}(A)$$ and $$\det(A^\top) = \det(A)$$. We conclude by recalling that transposition is a covariant operation; in other words, it holds that $$(AB)^\top = B^\top A^\top$$ for any two square matrices $$A$$ and $$B$$.

## 9.3 Examples

**Example 9.11.** *(IMC 2011)* Find all real $$3 \times 3$$-matrices $$A$$ satisfying the conditions that $$\operatorname{tr}(A) = 0$$ and in addition $$A^2 + A^\top = I_3$$.

**Solution:** We are given the equation $$A^\top = I - A^2$$. If we transpose the original equation, we find that

$$(A^\top)^2 + A = I \implies (I - A^2)^2 + A = I \implies A^4 - 2A^2 + A = 0.$$

This means that all eigenvalues of $$A$$ must be roots of the polynomial

$$X^4 - 2X^2 + X = X(X^3 - 2X + 1) = X(X - 1)(X^2 + X - 1).$$

In other words, if $$\lambda$$ is an eigenvalue of $$A$$, then

$$\lambda \in S := \left\{0, 1, \frac{-1 \pm \sqrt{5}}{2}\right\}.$$

The same holds for the matrix $$A^\top$$, and as such, the eigenvalues of $$I - A^\top$$ must all be contained in the set

$$1 - S = \left\{1, 0, \frac{1 \pm \sqrt{5}}{2}\right\}.$$

But as $$I - A^\top = A^2$$, these are also the possible eigenvalues of $$A^2$$. However, the only eigenvalues of this matrix are the eigenvalues

$$S^2 = \left\{0, 1, \frac{3 \pm \sqrt{5}}{2}\right\}.$$

Therefore, the only possible eigenvalues for $$A$$ can be $$0$$ and $$1$$. However, then

$$2\operatorname{tr}(A) = \operatorname{tr}(A^2) + \operatorname{tr}(A^\top) = \operatorname{tr}(I) = 3;$$

this is a contradiction. Therefore, no such matrices $$A$$ exist. $$\triangle$$

**Example 9.12.** *(IMC 2009)* Let $$A$$ and $$B$$ be two square matrices of the same size that satisfy the equation $$A^2 B + B A^2 = 2ABA$$. Show that $$AB - BA$$ is nilpotent.

**Solution:** We may rewrite the given equation to

$$A(AB - BA) = (AB - BA)A;$$

in other words, we know that $$A$$ and $$AB - BA$$ commute. We then find for any positive integer $$k$$ that

$$\begin{aligned}
\operatorname{tr}\!\left((AB - BA)^{k+1}\right) &= \operatorname{tr}\!\left(AB(AB - BA)^k - BA(AB - BA)^k\right) \\
&= \operatorname{tr}\!\left(AB(AB - BA)^k\right) - \operatorname{tr}\!\left(B(AB - BA)^k A\right) \\
&= \operatorname{tr}\!\left(AB(AB - BA)^k\right) - \operatorname{tr}\!\left(AB(AB - BA)^k\right) = 0;
\end{aligned}$$

where we used cyclicity of the trace. Since $$\operatorname{tr}\!\left((AB - BA)^k\right) = 0$$ for each positive integer $$k$$, it follows that $$AB - BA$$ must be nilpotent, as desired. $$\triangle$$

## 9.4 Exercises

**Problem 9.1.** *Let $$P$$ be a square matrix with the property that the sum of the entries in each column equal $$1$$. Show that $$1$$ is an eigenvalue of $$P$$.*

**Problem 9.2.** *Show that there are no square matrices $$A$$ and $$B$$ satisfying $$AB - BA = I$$.*

**Problem 9.3.** *Let $$A$$ be a real $$n \times n$$-matrix with the property that $$A^2 + I_n = 0$$. What are all possible values of $$\det(A)$$?*

**Problem 9.4.** *Let $$A$$ be a real $$n \times n$$-matrix with $$n$$ odd. Can $$A - A^\top$$ be invertible?*

**Problem 9.5.** *A real $$3 \times 3$$-matrix $$A$$ satisfies*

$$A^2 = \begin{pmatrix} 4 & 4 & 0 \\ 0 & 4 & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$

*Determine all possible values of $$\operatorname{tr}(A)$$.*

**Problem 9.6.** *Let $$A$$ be a square matrix with the property that $$\operatorname{tr}(X) = 0 \implies \operatorname{tr}(AX) = 0$$. Show that $$A$$ is a diagonal matrix.*

**Problem 9.7.** *Let $$a, b, p_1, \dots, p_n$$ be real numbers with $$a \neq b$$. Let*

$$f(x) = (p_1 - x) \cdots (p_n - x).$$

*Prove that*

$$\det \begin{pmatrix} p_1 & a & \cdots & a & a \\ b & p_2 & \cdots & a & a \\ \vdots & \vdots & \ddots & \vdots & \vdots \\ b & b & \cdots & p_{n-1} & a \\ b & b & \cdots & b & p_n \end{pmatrix} = \frac{bf(a) - af(b)}{b - a}.$$

**Problem 9.8.** *Let $$A$$ be a real $$n \times n$$-matrix with the property that $$a_{ii} = 1$$ and $$a_{ij} + a_{ji} = 1$$ for all $$1 \leqslant i, j \leqslant n$$. Show that $$\det(A) > 0$$.*

**Problem 9.9. (*)** *To each number of $$n^2$$ digits we let $$f(m)$$ denote the determinant of the matrix obtained by writing the digits of $$m$$ in order along the rows. For example,*

$$f(8617) = \det \begin{pmatrix} 8 & 6 \\ 1 & 7 \end{pmatrix} = 50.$$

*Determine the sum of the values of $$f(m)$$ as $$m$$ ranges over all positive integers with $$n^2$$ digits.*

**Problem 9.10. (*)** *Let $$A$$ be the $$n \times n$$-matrix given by $$a_{i,i+1} = a_{i+1,i} = i + 1$$ and $$a_{ii} = i^2 + 1$$ for all $$1 \leqslant i < n$$, and finally $$a_{nn} = n^2$$, with zeroes elsewhere. Determine $$\det(A)$$.*

**Problem 9.11. (*)** *Let $$A, B$$ be real $$n \times n$$-matrices. Let $$A_k$$ denote the matrix $$A$$ in which the first column of $$A$$ was replaced by the $$k$$-th column of $$B$$, and similarly define $$B_k$$. Show that*

$$\det(AB) = \sum_{k=1}^n \det(A_k B_k).$$

## 9.5 IMC Problems

**Problem 9.12. (1994)** *Let $$\alpha \in \mathbb{R}^\times$$ and let $$A$$ and $$B$$ be real $$n \times n$$-matrices satisfying the property that $$AB - BA = \alpha A$$. Show that for all $$k \geqslant 1$$, we have that $$A^k B - B A^k = \alpha k A^k$$ and use this to prove that $$A$$ is nilpotent.*

**Problem 9.13. (1997)** *Let $$M$$ be an invertible $$2n \times 2n$$-matrix, represented in block form as*

$$M = \begin{pmatrix} A & B \\ C & D \end{pmatrix} \quad \text{and} \quad M^{-1} = \begin{pmatrix} E & F \\ G & H \end{pmatrix}.$$

*Show that $$\det(M) \cdot \det(H) = \det(A)$$.*

**Problem 9.14. (1997)** *Let $$f : \operatorname{Mat}_{n \times n}(\mathbb{R}) \to \mathbb{R}$$ be a linear map. Show that there exists a unique matrix $$C$$ such that $$f(A) = \operatorname{tr}(AC)$$ for all $$A \in \operatorname{Mat}_{n \times n}(\mathbb{R})$$. Show that if further $$f(AB) = f(BA)$$ for all $$A, B \in \operatorname{Mat}_{n \times n}(\mathbb{R})$$, then $$f(A) = \lambda \cdot \operatorname{tr}(A)$$ for all $$A \in \operatorname{Mat}_{n \times n}(\mathbb{R})$$.*

**Problem 9.15. (1999)** *Show that for any positive integer $$n$$, there exists a real $$n \times n$$-matrix $$A$$ satisfying $$A^3 = A + I_n$$. Show that any such matrix must satisfy that $$\det(A) > 0$$.*

**Problem 9.16. (2000)** *Let $$A$$ and $$B$$ be square matrices of the same size and suppose that $$\operatorname{rk}(AB - BA) = 1$$. Show that $$(AB - BA)^2 = 0$$.*

**Problem 9.17. (2002)** *Let $$A$$ be the $$n \times n$$-matrix given by $$a_{ij} = (-1)^{i+j}$$ if $$i \neq j$$, and $$a_{ii} = 2$$ for all $$1 \leqslant i, j \leqslant n$$. Determine $$\det(A)$$.*

**Problem 9.18. (2003)** *Let $$A$$ be an $$n \times n$$-matrix satisfying the equation $$3A^3 = A^2 + A + I_n$$. Show that the sequence $$A^k$$ converges to an idempotent matrix.*

**Problem 9.19. (2005)** *Given $$n \geqslant 1$$, find the largest possible dimension of a subspace $$V$$ of the space of all real $$n \times n$$-matrices with the property that $$\operatorname{tr}(AB) = 0$$ for all $$A, B \in V$$.*

**Problem 9.20. (2007)** *Do there exist real $$2 \times 2$$-matrices $$A, B, C$$ such that*

$$\det(xA + yB + zC) = x^2 + y^2 + z^2 \quad \text{for all } x, y, z \in \mathbb{R}?$$

**Problem 9.21. (2007)** *Let $$n > 1$$ be an odd positive integer and let $$A$$ be the matrix defined by $$a_{ii} = 2$$ and $$a_{ij} = 2$$ if $$i - j \equiv \pm 2 \pmod{n}$$, with zeroes elsewhere. Determine $$\det(A)$$.*

**Problem 9.22. (2008)(*)** *Let $$n$$ be a positive integer and consider the matrix $$A$$ given by $$a_{ij} = 1$$ if $$i + j$$ is prime and $$a_{ij} = 0$$ otherwise. Prove that $$\lvert \det(A) \rvert$$ is a perfect square.*

**Problem 9.23. (2013)** *Let $$A$$ and $$B$$ be real symmetric matrices all of whose eigenvalues are strictly greater than $$1$$. Let $$\lambda$$ be an eigenvalue of $$AB$$. Show that $$\lvert \lambda \rvert > 1$$.*

**Problem 9.24. (2014)** *Determine all pairs $$(a, b)$$ of real numbers for which there exists a unique real symmetric $$2 \times 2$$-matrix $$M$$ satisfying $$\operatorname{tr}(M) = a$$ and $$\det(M) = b$$.*

**Problem 9.25. (2014)** *Let $$A$$ be a real symmetric matrix with eigenvalues $$\lambda_1, \dots, \lambda_n$$. Show that*

$$\sum_{1 \leqslant i < j \leqslant n} a_{ii} a_{jj} \geqslant \sum_{1 \leqslant i < j \leqslant n} \lambda_i \lambda_j.$$

*When does equality hold?*

**Problem 9.26. (2015)** *Let $$n \geqslant 2$$ and let $$A$$ and $$B$$ be real $$n \times n$$-matrices satisfying the equation $$A^{-1} + B^{-1} = (A + B)^{-1}$$. Prove that $$\det(A) = \det(B)$$. Does the same conclusion follow if $$A$$ and $$B$$ are allowed to be complex matrices?*

**Problem 9.27. (2017)** *Which complex numbers can occur as the eigenvalue of a real square matrix $$A$$ satisfying $$A^2 = A^\top$$?*

**Problem 9.28. (2020)** *Let $$A$$ and $$B$$ be real $$n \times n$$-matrices such that $$\operatorname{rk}(AB - BA + I) = 1$$. Prove that $$\operatorname{tr}(ABAB) - \operatorname{tr}(A^2 B^2) = n(n - 1)/2$$.*

**Problem 9.29. (2021)** *Let $$A$$ be a real square matrix with the property that for every $$m \geqslant 1$$, there exists a real symmetric matrix $$B$$ such that $$2021B = A^m + B^2$$. Prove that $$\lvert \det(A) \rvert \leqslant 1$$.*

**Problem 9.30. (2022)** *Let $$n$$ be a positive integer. Find all real $$n \times n$$ matrices $$A$$ with only real eigenvalues satisfying $$A + A^k = A^\top$$ for some integer $$k \geqslant n$$.*

**Problem 9.31. (2024)** *Ivan writes the matrix $$\begin{pmatrix} 2 & 3 \\ 2 & 4 \end{pmatrix}$$ on the board. Then he performs the following operation on the matrix several times:*

- *he chooses a row or a column of the matrix, and*
- *he multiplies or divides the chosen row or column entry-wise by the other row or column, respectively.*

*Can Ivan end up with the matrix $$\begin{pmatrix} 2 & 4 \\ 2 & 3 \end{pmatrix}$$ after finitely many steps?*

</article>

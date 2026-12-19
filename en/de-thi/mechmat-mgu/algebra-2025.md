---
layout: page
title: "17th Student Algebra Olympiad at Mechmat MGU, 15 April 2025"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2025/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2025</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems, with solutions
      <br><span lang="ru">Семнадцатая студенческая олимпиада по алгебре, Мехмат МГУ, 15 апреля 2025 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The exam consists of 8 problems. The solutions file repeats the statement of each problem, gives the name of the proposer or the source of the problem, and then presents the solution.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let us call a linear subspace of the space of square matrices *non-degenerate* if all matrices contained in it, except the zero matrix, are non-degenerate. Find the maximal dimension of a non-degenerate subspace in the space of

a) complex $$n \times n$$ matrices,

b) real $$4 \times 4$$ matrices,

c) rational $$n \times n$$ matrices.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** A real non-degenerate three-by-three matrix $$A$$ is such that $$\operatorname{tr}(A^k) = 0$$ for infinitely many natural numbers $$k$$. Can one assert that $$A^n$$ is a scalar matrix for some natural number $$n$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Show that the product $$7 \cdot 77 \cdot 777 \cdot 7777 \cdot \ldots$$ ($$n \geqslant 1$$ factors) is never the square of an integer.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Show that the polynomial $$f(x) + i$$ has a simple root (that is, of multiplicity one) in $$\mathbb{C}$$ if $$f(x) \in \mathbb{R}[x]$$ and $$f$$ is not constant.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Show that if the set of all squares of elements of a field is a proper subfield, then the characteristic of the field equals two.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Show that an automorphism of order two of a non-trivial abelian group always has a non-trivial invariant cyclic subgroup.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Show that in every finite non-solvable group there is a subgroup that is not isomorphic to any normal subgroup.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Show that over the field of two elements a finite abelian group has

a) an irreducible two-dimensional representation if and only if its order is divisible by 3,

b) an irreducible four-dimensional representation if and only if its order is divisible by 5.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by Artyom Maksimovich Maksaev.*

**Solution.** a) Suppose $$U$$ is a non-degenerate space of dimension at least 2. Let $$A, B$$ be two non-proportional matrices in $$U$$. Consider $$C = AB^{-1}$$. Then there exists $$\lambda \in \mathbb{C}$$ such that $$\det(C - \lambda E) = 0$$. We obtain $$\det(A - \lambda B) = \det((C - \lambda E)B) = \det(C - \lambda E)\det B = 0$$. This contradicts $$A - \lambda B \in U$$.

A one-dimensional non-degenerate space is, for example, $$\{\lambda E \mid \lambda \in \mathbb{C}\}$$.

b) Suppose that in the space of $$n \times n$$ matrices over some field there is a subspace of dimension at least $$n + 1$$. Consider a basis $$\{A_1, \ldots, A_m\}$$ of this subspace. Since $$m > n$$, the first rows of these matrices are linearly dependent by the basic lemma on linear dependence. Consider a non-trivial linear combination of the first rows equal to zero. Then the linear combination of the matrices with the corresponding coefficients is degenerate, since its first row is zero. On the other hand, this matrix is a non-trivial linear combination of the basis matrices, and hence is non-zero. Thus this subspace is not non-degenerate.

Hence a non-degenerate subspace of real $$4 \times 4$$ matrices cannot have dimension greater than 4. An example of a non-degenerate space of dimension 4 is the following space:

$$
\left\{ \begin{pmatrix} a & -b & -c & -d \\ b & a & -d & c \\ c & d & a & -b \\ d & -c & b & a \end{pmatrix} \right\}.
$$

It is easy to see that all rows of this matrix are pairwise orthogonal and have length $$\sqrt{a^2 + b^2 + c^2 + d^2}$$. Hence, if the matrix is non-zero, it is non-degenerate.

c) By what was proved in b), the dimension of a non-degenerate subspace cannot be greater than $$n$$.

Consider a field $$K$$ that is an extension of $$\mathbb{Q}$$ of degree $$n$$. For example, the field $$\mathbb{Q}[x]/(x^n + 2)$$ is such. (The polynomial $$x^n + 2$$ is irreducible over $$\mathbb{Q}$$ by Eisenstein's criterion.) Choose a basis of $$K$$ over $$\mathbb{Q}$$. In the example considered, a basis is, for example, $$1, x, \ldots, x^{n-1}$$. Let $$h \in K$$ be a non-zero element. Consider the map $$\varphi_h : K \to K$$, $$\varphi_h(g) = hg$$. Clearly $$\varphi_h$$ is a linear operator over $$\mathbb{Q}$$. Moreover $$\varphi_{h^{-1}} = \varphi_h^{-1}$$. It is easy to see that $$\Psi : K \to \mathrm{GL}(\mathbb{Q}^n)$$, $$h \mapsto \varphi_h$$ is a homomorphism. Its image consists of non-degenerate linear operators. If $$h \in \ker \Psi$$, then $$hg = g$$ for all $$g \in K$$, which means $$h = 1$$. Thus $$\Psi$$ is an embedding. Consequently, the dimension of the image of $$\Psi$$ over $$\mathbb{Q}$$ equals the dimension of $$K$$, that is, $$n$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by Anton Aleksandrovich Klyachko.*

**Solution.** Yes, one can. Let $$a, b, c \in \mathbb{C}$$ be the eigenvalues of the matrix $$A$$. Then $$u_k = \operatorname{tr}(A^k) = a^k + b^k + c^k$$ is a linear recursive sequence, that is, the $$k$$-th term (for sufficiently large $$k$$) is linearly expressed through the $$d$$ preceding terms: $$u_k = a_1 u_{k-1} + \cdots + a_d u_{k-d}$$, where $$d$$ and $$a_i$$ do not depend on $$k$$ (in this case $$d = 3$$, and the $$a_i$$ are determined by the equality $$x^3 - a_1 x^2 - a_2 x - a_3 = (x - a)(x - b)(x - c)$$).

<div class="textbook-theorem" markdown="1">
**Theorem (Skolem–Mahler–Lech theorem).** If $$u_1, u_2, \ldots$$ is a linear recursive sequence of complex numbers, then the set of its zeros $$\{k \in \mathbb{N} \mid u_k = 0\}$$ is the union of a finite set and finitely many arithmetic progressions.
</div>

Since in this case the set of zeros is infinite, we have an arithmetic progression of zeros: $$a^{l + kj} + b^{l + kj} + c^{l + kj} = 0$$ for all $$k$$ (and for some fixed $$l$$ and $$j$$). Since the matrix is real, we may assume $$c \in \mathbb{R}$$ and $$b = \bar a$$ (obviously all three eigenvalues cannot be real). Moreover, replacing the matrix $$A$$ by $$\frac{1}{c}A$$, we reduce to the case $$c = 1$$ and obtain $$a^{l+kj} + \bar a^{l+kj} + 1 = 0$$. If $$a$$ is not a root of unity, then this equality cannot hold for all $$k$$ (exercise). Hence $$a^n = 1$$ and $$A^n = E$$.

**Remark.** We admit that this solution (and, accordingly, this problem) goes somewhat beyond the elementary level assumed at the olympiad. In fact, we counted this problem as solved for those participants who understood that the question reduces to the following:

"Do there exist real numbers $$\varphi$$ and $$\varepsilon \notin \{\pm 1, 0\}$$ such that $$2\cos k\varphi = -\varepsilon^k$$ for infinitely many integers $$k$$?"

The solution presented above essentially belongs to Jean Abou Samra.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** Consider the remainder on division by 4. For all factors except the first it equals 1, and for the first it equals 3. Hence the remainder of the whole product on division by 4 equals 3. But a square cannot have remainder 3 on division by 4.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Note that if $$g(x) = f(x) + i$$ has a root $$z$$, then $$\bar z$$ is not a root of $$g$$. Indeed, $$g(\bar z) = f(\bar z) + i = \overline{f(z)} + i = \overline{-i} + i = 2i$$. The multiple roots of $$g$$ are the common roots of $$g$$ and $$g' = f'$$. Moreover, each root of $$g'$$ has a conjugate root of the same multiplicity. Hence $$\deg \gcd(g, g') \leqslant \frac{\deg g'}{2} < \frac{\deg g}{2}$$. On the other hand, suppose that all roots of $$g$$ are multiple. Then their multiplicities in $$\gcd(g, g')$$ are smaller by 1. Hence a root of multiplicity $$m$$ in $$g$$ contributes $$m - 1 \geqslant \frac{m}{2}$$ to the degree of $$\gcd(g, g')$$. It follows that $$\deg \gcd(g, g') \geqslant \frac{\deg g}{2}$$. A contradiction.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by Anton Aleksandrovich Klyachko.*

**Solution.** Suppose that in a field $$F$$ of characteristic not 2 the squares form a subfield $$K \subsetneq F$$. Then there exists $$x \in F \setminus K$$. We have $$1 = 1^2 \in K$$, and hence $$2 = 1 + 1 \in K$$. Since the characteristic of $$F$$ is not 2, we get $$2 \neq 0$$. Moreover $$(x + 1)^2 - x^2 - 1^2 = 2x \in K$$. Since $$2x \in K$$ and $$2 \in K$$ is a non-zero element, their quotient $$\frac{2x}{2} = x \in K$$. A contradiction.
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by Anton Aleksandrovich Klyachko.*

**Solution.** Consider a non-zero element $$a$$ (the group is written additively). Let $$\varphi$$ be the automorphism from the statement. Then if $$\varphi(a) = a$$, we have $$\varphi(\langle a \rangle) = \langle a \rangle$$. Otherwise $$\varphi(a) = b \neq a$$. Then $$\varphi(b - a) = \varphi(b) - \varphi(a) = \varphi^2(a) - b = a - b$$. Hence $$\varphi(\langle a - b \rangle) = \langle a - b \rangle$$.
</details>

<details markdown="1">
<summary>Problem 7</summary>

**Solution.** Let $$G$$ be the given group and $$\lvert G\rvert  = p_1^{\alpha_1} \ldots p_k^{\alpha_k}$$ its factorization into prime factors. Let $$H_1, \ldots, H_k$$ be Sylow subgroups. If for each $$i$$ the subgroup $$H_i$$ is normal, then $$G = H_1 \times \ldots \times H_k$$ (a standard exercise). But since each $$H_i$$ is solvable, $$G$$ is also solvable. Hence there exists $$H_j$$ that is not normal. But any subgroup $$H$$ isomorphic to $$H_j$$ has $$p_j^{\alpha_j}$$ elements, so it is also a Sylow subgroup and conjugate to $$H_j$$. That is, $$H$$ is not normal.
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by Anton Aleksandrovich Klyachko.*

**Solution.** a) The group $$\mathrm{GL}_2(\mathbb{F}_2)$$ contains 6 elements and is not abelian, since

$$
\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} \neq \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}.
$$

Hence $$\mathrm{GL}_2(\mathbb{F}_2) \cong S_3$$. If the order of the group $$G$$ is not divisible by 3, then for any homomorphism $$\rho : G \to \mathrm{GL}_2(\mathbb{F}_2)$$ the image contains no element of order 3. Hence either $$\operatorname{Im}\rho = \left\{\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}\right\}$$, or $$\operatorname{Im}\rho \cong \mathbb{Z}_2$$. In either case the representation $$\rho$$ cannot be irreducible.

If $$\lvert G\rvert $$ is divisible by 3, then, since $$G$$ is abelian, there exists a homomorphism from $$G$$ onto $$\mathbb{Z}_3$$. It remains to show that there exists an irreducible two-dimensional representation of the group $$\mathbb{Z}_3$$ over $$\mathbb{F}_2$$. Consider the following representation $$\rho$$:

$$
\rho(0) = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad \rho(1) = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad \rho(2) = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}.
$$

It is easy to see that it is irreducible. (Note that this representation is obtained from the decomposition of the three-dimensional monomial representation of $$\mathbb{Z}_3$$ into irreducible ones.)

b) If $$\lvert G\rvert $$ is divisible by 5, then, since $$G$$ is abelian, there exists a homomorphism from $$G$$ onto $$\mathbb{Z}_5$$. We exhibit an irreducible four-dimensional representation of the group $$\mathbb{Z}_5$$ over $$\mathbb{F}_2$$ [the original writes $$\mathbb{Z}_3$$]. Consider the following representation $$\rho$$:

$$
\rho(0) = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}, \quad
\rho(1) = \begin{pmatrix} 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 1 \end{pmatrix}, \quad
\rho(2) = \begin{pmatrix} 0 & 0 & 1 & 1 \\ 0 & 0 & 1 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 \end{pmatrix},
$$

$$
\rho(3) = \begin{pmatrix} 0 & 1 & 1 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 1 & 0 & 0 \\ 1 & 1 & 0 & 0 \end{pmatrix}, \quad
\rho(4) = \begin{pmatrix} 1 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 1 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \end{pmatrix}.
$$

We show that this representation is irreducible. Since $$\operatorname{char} \mathbb{F}_2 = 2$$ does not divide 5, Maschke's theorem applies. Hence, if the representation is reducible, there exists a 1-dimensional or 2-dimensional invariant subspace. It is easy to see that there is no non-zero fixed vector, and hence there is no 1-dimensional invariant subspace. If there is a 2-dimensional invariant subspace but no 1-dimensional one, we obtain an irreducible 2-dimensional representation of the group $$\mathbb{Z}_5$$ over the field $$\mathbb{F}_2$$. But, as established in a), $$\mathrm{GL}_2(\mathbb{F}_2) \cong S_3$$. Consequently, every homomorphism $$\mathbb{Z}_5 \to \mathrm{GL}_2(\mathbb{F}_2)$$ is trivial.

Now we show that the condition that $$\lvert G\rvert $$ is divisible by 5 is necessary for the existence of an irreducible representation $$\rho : G \to \mathrm{GL}_4(\mathbb{F}_2)$$. We have

$$
\vert\mathrm{GL}_4(\mathbb{F}_2)\vert = (2^4 - 1)(2^4 - 2)(2^4 - 4)(2^4 - 8) = 15 \cdot 14 \cdot 12 \cdot 8 = 2^6 \cdot 3^2 \cdot 5 \cdot 7.
$$

Since $$G$$ is abelian, its image under $$\rho$$ is also abelian. Hence, if an operator $$\varphi$$ lies in the image of $$\rho$$, then the set of vectors fixed by $$\varphi$$ is an invariant subspace (with respect to the whole image of $$\rho$$). Note that

$$
\vert\mathrm{GL}_3(\mathbb{F}_2)\vert = (2^3 - 1)(2^3 - 2)(2^3 - 4) = 2^3 \cdot 3 \cdot 7.
$$

Hence $$\mathrm{GL}_3(\mathbb{F}_2)$$ has an element of order 7. Since a cyclic group of order 7 in $$\mathrm{GL}_4(\mathbb{F}_2)$$ is a Sylow subgroup, every element of order 7 of $$\mathrm{GL}_4(\mathbb{F}_2)$$ is conjugate to an element of $$\mathrm{GL}_3(\mathbb{F}_2)$$, that is, has a fixed vector. By what was said above, this contradicts the irreducibility of $$\rho$$. Hence the image of $$\rho$$ contains no element of order 7.

If the image of $$\rho$$ contains an element of order $$2^k$$, then it contains an element of order 2. Let it be $$\psi$$. Consider any non-zero vector $$u$$. Set $$v = \psi(u)$$. If $$v = u$$, then we have found a non-zero vector fixed by $$\psi$$, which contradicts the irreducibility of $$\rho$$. If $$v \neq u$$, then $$u + v$$ is a vector fixed by $$\psi$$. Thus the image of $$\rho$$ contains no elements of order $$2^k$$.

If the image of $$\rho$$ contains an element of order 5, then the order of the image of $$\rho$$ is divisible by 5, and hence the order of $$G$$ is also divisible by 5. Suppose this is not the case. Then the image of $$\rho$$ contains only elements of order $$3^k$$. But then $$\rho(G)$$ is contained in a Sylow 3-subgroup of the group $$\mathrm{GL}_4(\mathbb{F}_2)$$. However, a Sylow 3-subgroup of the group $$\mathrm{GL}_4(\mathbb{F}_2)$$ can be exhibited: it consists of matrices of the form $$\begin{pmatrix} A & 0 \\ 0 & B \end{pmatrix}$$, where $$A$$ and $$B$$ (independently) run over the set

$$
\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}.
$$

This set of matrices gives a reducible representation. Since all Sylow 3-subgroups are conjugate, the representation $$\rho$$ is reducible, a contradiction.
</details>

<p class="mp-credit">Source: «Семнадцатая студенческая олимпиада по алгебре, Мехмат МГУ», 15 April 2025, problems and solutions, page of the Department of Higher Algebra: halgebra.math.msu.ru/Olympiad/. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

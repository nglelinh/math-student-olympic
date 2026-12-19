---
layout: page
title: "15th Student Algebra Olympiad at Mechmat MGU, 8 April 2023"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2023/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2023</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems, with solutions
      <br><span lang="ru">Пятнадцатая студенческая олимпиада по алгебре на мехмате МГУ, 8 апреля 2023 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The exam consists of 8 problems; problem 4 has two parts, a) and b). The solutions file repeats the statement of each problem, gives the proposer or the source of the problem, and then presents the solution.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Show that the product of any hundred transpositions (in any order) that generate the symmetric group $$S_{101}$$ is a cycle of length 101.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Consider a sudoku, that is, a $$9 \times 9$$ matrix in which

- each row contains (rearranged in some order) the numbers $$1, 2, \ldots, 9$$ (each once);
- each column contains (rearranged in some order) the numbers $$1, 2, \ldots, 9$$ (each once);
- if this matrix is divided into 9 matrices of size $$3 \times 3$$, then each $$3 \times 3$$ matrix contains the numbers $$1, 2, \ldots, 9$$ (each once).

Prove that the determinant of this $$9 \times 9$$ matrix is divisible by 405.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Is it true that real square matrices $$A$$ and $$B$$ of the same size are equal if and only if, for every matrix $$X$$ of the same size, the equality $$\det(A + X) = 0$$ implies the equality $$\det(B + X) = 0$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** A pair of invertible

a) real

b) complex

matrices $$A$$ and $$B$$ of size $$2023 \times 2023$$ is given. Is it always possible to reduce $$A$$ and $$B$$ simultaneously to upper triangular form by elementary row and column operations over the corresponding field? (Simultaneously means that the same operations are applied to the two given matrices.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** By $$[G : H]$$ we denote the index of a subgroup $$H$$ in a group $$G$$. Let $$H_1$$ and $$H_2$$ be two subgroups of a group $$G$$. It is known that $$[G : H_1] = [G : H_2] = n$$ and $$[G : H_1 \cap H_2] = n(n - 1)$$. Prove that the subgroups $$H_1$$ and $$H_2$$ are conjugate.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Show that the kernel of every homomorphism from a finite group $$G$$ to the group of two elements contains at least half of the conjugacy classes of the group $$G$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Can an associative ring with identity contain exactly five invertible elements?
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Let polynomials $$f_1, \ldots, f_{100} \in \mathbb{C}[x]$$ be pairwise non-proportional. Does this imply that for some natural number $$n$$ the polynomials $$f_1^n, \ldots, f_{100}^n$$ are linearly independent?
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** Take a set of one hundred transpositions $$\tau_1, \ldots, \tau_{100}$$ generating $$S_{101}$$. Consider the graph with 101 vertices and edges joining $$i$$ and $$j$$ if $$\tau_k = (ij)$$. This graph must be connected. Otherwise the numbers $$\{1, 2, \ldots, 101\}$$ can be split into two non-empty disjoint subsets $$M$$ and $$N$$ such that each transposition swaps two elements of $$M$$ or two elements of $$N$$. Then every permutation must map elements of $$M$$ to elements of $$M$$, which is not true. Hence this connected graph has 101 vertices and 100 edges, that is, it is a tree. The problem then follows from the following statement.

<div class="textbook-theorem" markdown="1">
**Statement.** Let there be a tree on the vertex set $$M \subseteq \{1, 2, \ldots, n\}$$. The product, in any order, of the transpositions corresponding to the edges of this tree is a cycle on the set $$M$$.
</div>

<div class="textbook-proof" markdown="1">
**Proof.** We prove it by induction on the number of vertices. Induction base: two vertices. There is only one transposition, which is a cycle of length 2. Induction step. Suppose we have a product of transpositions, and let $$\tau$$ be the last one. The tree without the edge corresponding to $$\tau$$ is the union of 2 trees: one on the set $$M_1$$ and the other on the set $$M_2$$, where $$M_1 \cup M_2 = M$$ and $$M_1 \cap M_2 = \varnothing$$. By the induction hypothesis, the product of the transpositions in each of these trees is a cycle on the set $$M_1$$ and $$M_2$$ respectively. The order of multiplication of transpositions from different trees does not matter, since permutations that permute elements of disjoint sets commute. Next, the product of the 2 cycles on the sets $$M_1$$ and $$M_2$$ and the transposition joining one element from each of these sets is a cycle. Indeed, the elements can be numbered so that the first cycle is $$(a_1, \ldots, a_k)$$, the second is $$(b_1, \ldots, b_m)$$ and the transposition is $$(a_1, b_1)$$. We obtain

$$
(a_1, b_1) \circ (b_1, \ldots, b_m) \circ (a_1, \ldots, a_k) = (a_1, \ldots, a_k, b_1, \ldots, b_m).
$$
</div>
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by M. E. Lipatov.*

**Solution.** Add all rows to the last row. The determinant does not change. The last row now consists of the numbers 45. Factor this number out of the determinant; the last row consists of ones. Add all columns to the last column. The last column consists of the numbers 45, and its last entry is 9. Hence the determinant is divisible by 9. The original determinant is 45 times larger, that is, it is divisible by 405.
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by A. E. Guterman.*

**Solution.** Yes, it is true. Let us say that 2 matrices $$A$$ and $$B$$ are in the relation $$R$$ if they satisfy the given condition, that is, the equality $$\det(A + X) = 0$$ implies the equality $$\det(B + X) = 0$$. In this case we say $$R(A, B) = 1$$, and otherwise $$R(A, B) = 0$$. (The relation $$R$$ may be non-symmetric.) Clearly $$R(A, B) = R(A + C, B + C)$$. Take $$C = -A$$. Then $$R(A, B) = R(0, B - A)$$. Suppose that the rank of $$B - A$$ equals $$k > 0$$. Consider the basis rows of this matrix. Let them be the rows with numbers $$j_1, \ldots, j_k$$. Extend them to a basis so that these rows stand in this basis at the positions $$j_1, \ldots, j_k$$. Put the remaining basis vectors at the corresponding positions as rows of a matrix $$D$$, so that the rows of the matrix $$D$$ with numbers $$j_1, \ldots, j_k$$ consist of zeros. Then $$D$$ is a matrix of rank $$n - k$$ such that $$D + B - A$$ is a non-degenerate matrix. Here $$n$$ is the size of the matrices. Hence, if $$B - A \neq 0$$, then $$R(A, B) = R(0, B - A) = 0$$. This proves that $$R(A, B) = 1$$ if and only if $$A = B$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by A. M. Maksaev.*

**Solution.** Consider the matrix $$M = AB^{-1}$$. Under simultaneous elementary row operations we have the replacement $$A \to PA$$ and $$B \to PB$$, where $$P$$ is the matrix of the elementary operation. Under simultaneous elementary column operations we have the replacement $$A \to AQ$$ and $$B \to BQ$$, where $$Q$$ is the matrix of the elementary operation. As a result of several simultaneous row and column operations we have the replacement $$A \to CAD$$ and $$B \to CBD$$ for some non-degenerate matrices $$C$$ and $$D$$. Then $$M \to CMC^{-1}$$.

a) Suppose that initially the matrix $$M$$ had a complex eigenvalue. For example, the matrix $$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$$ has eigenvalues $$i$$ and $$-i$$. Then the matrix $$M$$ cannot be reduced to triangular form in a real basis. But if the matrices $$A' = CAD$$ and $$B' = CBD$$ are upper triangular, then the matrix $$M' = CMC^{-1} = A'B'^{-1}$$ is also upper triangular. We obtain a contradiction. Consequently, $$A$$ and $$B$$ cannot be reduced simultaneously to upper triangular form by elementary row and column operations.

b) Reduce the matrix $$M$$ to Jordan form by conjugation by a matrix $$C$$. After that, reduce the matrix $$CB$$ to triangular form by elementary column operations. The matrix $$M$$ does not change. For the new matrices $$A'$$ and $$B'$$, $$B'$$ and $$M' = A'B'^{-1}$$ are upper triangular, and hence the matrix $$A' = A'B'^{-1}B'$$ is also upper triangular.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by I. I. Bogdanov and A. D. Matushkin.*

**Solution.** Clearly $$H_1 \cap H_2$$ is a subgroup of $$H_1$$ and of $$H_2$$. Moreover,

$$
[H_1 : H_1 \cap H_2] = [H_2 : H_1 \cap H_2] = n - 1.
$$

Consider the set of pairwise products $$S = H_1H_2$$. Let $$s = h_1h_2 \in S$$. Then $$sH_2 = h_1H_2 \subseteq S$$. Let $$s' = h_1'h_2' \in S$$. Then $$s'H_2 = sH_2$$ is equivalent to $$h_1H_2 = h_1'H_2$$, that is, $$h_1'^{-1}h_1 \in H_2$$. But $$h_1'^{-1}h_1 \in H_1$$. Hence $$s'H_2 = sH_2$$ is equivalent to $$h_1'^{-1}h_1 \in H_1 \cap H_2$$, that is, $$h_1(H_1 \cap H_2) = h_1'(H_1 \cap H_2)$$. It follows that $$S$$ consists of $$n - 1$$ left cosets of $$H_2$$. But there are $$n$$ left cosets of $$H_2$$ in all. Hence $$G \setminus S = gH_2$$ for any $$g \in G \setminus S$$. Similarly, $$G \setminus S = H_1g$$. That is, $$gH_2 = H_1g$$, which means $$H_1 = gH_2g^{-1}$$.
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** Consider a homomorphism $$\varphi : G \to (\{\pm 1\}, \cdot)$$. It can be interpreted as a one-dimensional complex character of the group $$G$$. Let $$\psi$$ be the character of the representation of $$G$$ on the group algebra $$\mathbb{C}G$$ by conjugations. It is easy to see that $$\psi(g) = \lvert Z(g)\rvert $$ is the order of the centralizer. Indeed, the matrix of this representation is the matrix of the permutation of the elements of the group by conjugation by the element $$g$$, and its trace is the number of elements fixed by this permutation. We use the fact that the size of the conjugacy class $$\lvert C(g)\rvert $$ equals $$\lvert C(g)\rvert  = \frac{\lvert G\rvert }{\lvert Z(g)\rvert }$$. We obtain

$$
\sum_{g \in G} \frac{1}{\vert C(g)\vert}\,\varphi(g) = \frac{1}{\vert G\vert}\sum_{g \in G} \vert Z(g)\vert\,\varphi(g) = \frac{1}{\vert G\vert}\sum_{g \in G} \psi(g)\,\varphi(g) \geqslant 0.
$$

The last inequality holds because the right-hand side equals the multiplicity of the irreducible representation with character $$\varphi$$ in the representation with character $$\psi$$. But the sum

$$
\sum_{g \in G} \frac{1}{\vert C(g)\vert}\,\varphi(g)
$$

equals the number of conjugacy classes in the kernel minus the number of conjugacy classes not in the kernel.

*The original solution stops here; the inequality above immediately implies that the number of conjugacy classes in the kernel is at least the number of conjugacy classes outside the kernel, that is, at least half of all conjugacy classes.*
</details>

<details markdown="1">
<summary>Problem 7</summary>

**Solution.** No. Suppose it can. Then the group of invertible elements of our ring is $$\mathbb{Z}_5$$. If $$-1 \neq 1$$, then $$-1$$ is an invertible element of order 2, which contradicts the previous statement. Hence $$-1 = 1$$. Consider the subring generated by the invertible elements (or, equivalently, by one non-identity element among them). It is a commutative ring that is a quotient ring of the ring

$$
R = \mathbb{F}_2[x]/(x^5 - 1) \cong \mathbb{F}_2 \times \mathbb{F}_{16}.
$$

Since the quotient ring has 5 invertible elements, it contains $$\mathbb{F}_{16}$$. But $$\mathbb{F}_{16}$$ has 15 invertible elements.
</details>

<details markdown="1">
<summary>Problem 8</summary>

**Solution.** We prove that the answer is "yes".

<div class="textbook-theorem" markdown="1">
**Statement.** If two tuples $$a_1, \ldots, a_k$$ and $$b_1, \ldots, b_k$$ of elements of some field are such that $$\sum a_j^n = \sum b_j^n$$ for all natural numbers $$n$$, then these tuples differ only by a permutation.
</div>

<div class="textbook-proof" markdown="1">
**Proof.** It is a known fact that all symmetric polynomials in the variables $$x_1, \ldots, x_k$$ can be expressed through the polynomials $$x_1^n + \cdots + x_k^n$$. Thus all symmetric polynomials take the same values on the tuples $$a_1, \ldots, a_k$$ and $$b_1, \ldots, b_k$$. Consider the polynomial $$\prod_{i=1}^{k}(x - a_i)$$. By Vieta's theorem its coefficients are symmetric polynomials in the $$a_i$$, and hence it coincides with the polynomial $$\prod_{i=1}^{k}(x - b_i)$$. Hence the tuples of roots of these polynomials, counted with multiplicities, coincide.
</div>

Regarding polynomials as elements of the field of rational functions, we obtain a corollary.

<div class="textbook-theorem" markdown="1">
**Corollary.** If two tuples of complex polynomials $$a_1, \ldots, a_k$$ and $$b_1, \ldots, b_k$$ in the variables $$x_1, \ldots, x_m$$ are such that $$\sum a_j^n = \sum b_j^n$$ for all natural numbers $$n$$, then these tuples differ only by a permutation.
</div>

If the polynomials $$f_j^n$$ are linearly dependent for all $$n$$, then the matrices

$$
\begin{pmatrix} f_1(x_1)^n & \ldots & f_1(x_{100})^n \\ \vdots & \ddots & \vdots \\ f_{100}(x_1)^n & \ldots & f_{100}(x_{100})^n \end{pmatrix}
$$

are degenerate for all $$n \in \mathbb{N}$$ and all $$x_j \in \mathbb{C}$$. Since the determinant of such a matrix is zero for all values of $$x_1, \ldots, x_{100}$$, it is also zero as a polynomial in $$x_1, \ldots, x_{100}$$. Setting the determinants of these matrices equal to zero, we obtain

$$
\sum_{\sigma \in A_{100}} \left(\prod_{i=1}^{100} f_i(x_{\sigma(i)})\right)^n = \sum_{\sigma \in S_{100} \setminus A_{100}} \left(\prod_{i=1}^{100} f_i(x_{\sigma(i)})\right)^n.
$$

By the corollary, this means that the tuples of polynomials $$\left\{\prod_{i=1}^{100} f_i(x_{\sigma(i)}) \mid \sigma \in A_{100}\right\}$$ and $$\left\{\prod_{i=1}^{100} f_i(x_{\sigma(i)}) \mid \sigma \in S_{100} \setminus A_{100}\right\}$$ coincide. In particular, $$\prod_{i=1}^{100} f_i(x_i) = \prod_{i=1}^{100} f_i(x_{\delta(i)})$$ for some non-identity (and even odd) permutation $$\delta$$. This is an equality of polynomials in the variables $$x_1, \ldots, x_{100}$$. Let $$\delta(i) = j \neq i$$. Then the only factor on the left-hand side containing $$x_j$$ is $$f_j(x_j)$$, and on the right-hand side it is $$f_i(x_j)$$. Consequently, $$f_i(x_j) = \lambda f_j(x_j)$$, that is, the polynomials $$f_i$$ and $$f_j$$ are proportional.
</details>

<p class="mp-credit">Source: «Пятнадцатая студенческая олимпиада по алгебре на мехмате МГУ», 8 April 2023, problems and solutions, page of the Department of Higher Algebra: halgebra.math.msu.ru/Olympiad/. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

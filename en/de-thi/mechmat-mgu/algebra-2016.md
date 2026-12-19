---
layout: page
title: "11th Student Algebra Olympiad at Mechmat MGU, 7 December 2016"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2016/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2016</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems
      <br><span lang="ru">Одиннадцатая студенческая олимпиада по алгебре на мехмате МГУ, 7 декабря 2016 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The department’s official solutions file (2 pages) notes: “Some solutions belong to the authors; part of the solutions were sent by Ivan Mitrofanov, for which we thank him very much.” Complete solutions are given for **Problems 1, 2, 3, 4, 5, and 7**; for problems **6** and **8**, the original file states “Скоро появится.” (*Will appear soon.*), and Problem 8 also includes an exercise.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let us call a square matrix *totally invertible* if all of its minors are nonzero. Is it true that for every natural number $$n$$ there exists a totally invertible real $$n \times n$$ matrix?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Show that the following two subsets of the symmetric group $$S_{100}$$ are disjoint:

$$
\{\mathcal{C}\mathcal{T}\mathcal{Y}\mathcal{D}\mathcal{E}\mathcal{H}\mathcal{T} \mid \mathcal{C}, \mathcal{D}, \mathcal{E}, \mathcal{H}, \mathcal{T}, \mathcal{Y} \text{ — transpositions}\}
$$

and

$$
\{\text{ПРЕП}\Omega\Delta \mid \Delta, \text{Е}, \text{П}, \text{Р}, \Omega \text{ — transpositions}\}.
$$

Which of them has more elements?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Prove that every polynomial $$a_0 + \ldots + a_{100} x^{100}$$ of degree $$100$$ all of whose coefficients $$a_0, \ldots, a_{100}$$ are odd integers is irreducible over the field of rational numbers.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let us call the *cyclicity* (*tsiklichnost’*) of a group the sum of the orders of its cyclic subgroups. Supercomputer computations showed that all $$49\,487\,365\,422$$ groups of order $$1024$$ have the same cyclicity. Is there any rational explanation for this mystical coincidence?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Is the matrix

$$
\begin{pmatrix}
11\sin 11 & 12\sin 21 & 13\sin 31 & 14\sin 41 & 15\sin 51 \\
21\sin 12 & 22\sin 22 & 23\sin 32 & 24\sin 42 & 25\sin 52 \\
31\sin 13 & 32\sin 23 & 33\sin 33 & 34\sin 43 & 35\sin 53 \\
41\sin 14 & 42\sin 24 & 43\sin 34 & 44\sin 44 & 45\sin 54 \\
51\sin 15 & 52\sin 25 & 53\sin 35 & 54\sin 45 & 55\sin 55
\end{pmatrix}
$$

invertible?
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Show that if:

a) in some group all non-identity proper subgroups are isomorphic, then the number of these subgroups is either infinite or equal to one of the numbers: $$0, 1, 3, 4, 6, 8, 12, 14, 18, 20, 24, 30, 32, 38, 42, 44, 48, 54, 60, \ldots$$ Find the next term of this increasing sequence.

b) in some associative ring with unity all nonzero proper subrings are isomorphic, then the number of these subrings can only be zero, one, or three.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Real matrices $$A, B$$ have rank $$2017$$, size $$4034 \times 4034$$, and satisfy $$A^2 = A$$ and $$B^2 = 0$$. Show that $$AB \neq BA$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Show that for an infinite field, neither the additive nor the multiplicative group can be finitely generated.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by A. M. Mazhuga.*

**Solution.** Yes, it exists. Every minor of the matrix is a nonzero polynomial in the entries of the matrix. Consequently, the product of all minors is also a nonzero polynomial. Therefore (if the field is infinite), there exists a point at which this polynomial does not vanish.

**Exercise.** Exhibit such a matrix explicitly.

**Exercise.** Show that over any infinite field there exists a $$2017 \times 2017$$ matrix in which all minors of size less than one hundred are nonzero, while all minors of order one hundred (and larger) are zero.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by A. A. Klyachko.*

**Solution.** The first set has more elements. We will use the observation: if $$a$$ and $$b$$ are transpositions, then $$aba$$ is also a transposition; moreover, if $$a$$ is fixed and $$b$$ runs over all values, then $$aba$$ also runs over all transpositions.

We have $$\mathcal{C}\mathcal{T}\mathcal{Y}\mathcal{D}\mathcal{E}\mathcal{H}\mathcal{T} = \mathcal{C}(\mathcal{T}\mathcal{Y}\mathcal{T})(\mathcal{T}\mathcal{D}\mathcal{T})(\mathcal{T}\mathcal{E}\mathcal{T})(\mathcal{T}\mathcal{H}\mathcal{T})$$, so the first set consists of all possible products of five transpositions.

Similarly, $$\text{ПРЕП}\Omega\Delta = (\text{ПРП})(\text{ПЕП})\Omega\Delta$$, so the second set consists of all possible products of four transpositions.

Let us show that the first set has more elements. There is a map from the second set to the first: $$x \mapsto x \cdot (1\,2)$$. Clearly, this map is injective. It is also clear that it is not surjective, since the permutation $$\sigma = (3\,4)(5\,6)(7\,8)(9\,10)(11\,12)$$ does not lie in the image, because the permutation

$$
\sigma \cdot (1\,2) = (1\,2)(3\,4)(5\,6)(7\,8)(9\,10)(11\,12)
$$

does not factor into a product of four transpositions.
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by E. B. Vinberg.*

**Solution.** We use the well-known Gauss lemma (see, for example, our problem book edited by Kostrikin):

> *a polynomial with integer coefficients is irreducible over the field of rational numbers if and only if it is irreducible over the ring of integers.*

So we prove irreducibility over $$\mathbb{Z}$$. We show that the polynomial $$f(x) = 1 + x + x^2 + \ldots + x^{100} \in \mathbb{Z}_2[x]$$ is irreducible over $$\mathbb{Z}_2$$, from which everything follows. Note that $$f(x) = \frac{x^{101} - 1}{x - 1}$$. The roots of this polynomial in the algebraic closure of the field of two elements are all the 101st roots of unity except unity itself. That is, the roots of $$f$$ together with unity form a group of order $$101$$. This group is generated by any root of $$f$$, since $$101$$ is prime. Therefore, any extension of $$\mathbb{Z}_2$$ containing at least one root of $$f$$ contains all roots of $$f$$. This means that all irreducible factors of $$f$$ have the same degree $$k$$ (which divides $$100$$), the splitting field of $$f$$ has dimension $$k$$ over $$\mathbb{Z}_2$$, and $$101$$ divides $$2^k - 1$$.

We verify directly that the order of $$2$$ in $$\mathbb{Z}_{101}^*$$ is $$100$$. Therefore, $$k = 100$$, as required.
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by A. A. Klyachko.*

**Solution.** This problem was borrowed from: <a href="http://mathoverflow.net/q/240337">http://mathoverflow.net/q/240337</a>.

Let $$\lvert G \rvert = 1024$$. For each nontrivial element $$x$$ of the group $$G$$, write on the board the subgroup $$\langle x \rangle$$ that it generates. By Lagrange’s theorem, all orders are powers of two. If a cyclic subgroup has $$2^k$$ elements, then it is written on the board $$2^{k-1}$$ times (since in $$\mathbb{Z}/2^k\mathbb{Z}$$ the generators are all the odd residues). Thus the cyclicity is twice the number of nontrivial elements plus one (for the trivial subgroup), that is, $$2047$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by Ya. N. Shitov.*

**Solution.** No. Suppose the $$(p, q)$$-entry of some matrix is given by the formula $$f(p)g(q)$$, where $$f$$ and $$g$$ are some functions of one variable; then this matrix is the product of a column and a row, so its rank does not exceed one. The $$(p, q)$$-entry of the matrix from the problem statement (denote it by $$A$$) can be written as

$$
\begin{aligned}
A_{pq} &= (10p+q)\sin(10q+p) = (10p+q)\bigl(\sin(10q)\cos p + \cos(10q)\sin p\bigr), \quad \text{or} \\
A_{pq} &= 10p\cos p\sin(10q) + 10p\sin p\cos(10q) + \cos p\sin(10q)q + \sin p\cos(10q)q.
\end{aligned}
$$

Thus, the matrix $$A$$ is a sum of four matrices of rank $$1$$; therefore $$\operatorname{rank} A < 5$$ and the matrix $$A$$ is not invertible.
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Will appear soon. *(Original: «Скоро появится.»)*
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by Ya. N. Shitov.*

**Solution.** Without loss of generality, we may assume that the standard basis consists of eigenvectors of the matrix $$A$$. Then

$$
A = \begin{pmatrix} E & 0 \\ 0 & 0 \end{pmatrix}, \qquad B = \begin{pmatrix} B_1 & B_2 \\ B_3 & B_4 \end{pmatrix},
$$

where all blocks have size $$2017 \times 2017$$. Suppose the claim is false; then from $$AB = BA$$ we obtain $$B_2 = B_3 = 0$$. The condition $$B^2 = 0$$ now shows that $$B_1^2 = 0$$, $$B_4^2 = 0$$, and therefore the ranks of $$B_1$$ and $$B_4$$ do not exceed half of their size.

Thus, $$\operatorname{rank} B = \operatorname{rank} B_1 + \operatorname{rank} B_4 \leqslant [2017/2] + [2017/2] = 2016$$, which contradicts the hypothesis.
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Will appear soon. *(Original: «Скоро появится.»)*

**Exercise.** Show that a stronger fact also holds:

> *an infinite field cannot be finitely generated as a ring.*
</details>

<p class="mp-credit">Source: «Одиннадцатая студенческая олимпиада по алгебре на мехмате МГУ», 7 декабря 2016 года, problems and solutions, page of the Department of Higher Algebra: <a href="http://halgebra.math.msu.ru/Olympiad/">http://halgebra.math.msu.ru/Olympiad/</a>. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

---
layout: page
title: "14th Student Algebra Olympiad at Mechmat MGU, 7 December 2019"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2019/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2019</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems, with solutions
      <br><span lang="ru">Четырнадцатая студенческая олимпиада по алгебре на мехмате МГУ, 7 декабря 2019 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The solutions file repeats the statement of each problem, names the proposer, and then gives the solution.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let us call an entry of a square matrix *important* if the determinant of this matrix can be changed by changing only this entry.

a) Is there a real $$100 \times 100$$ matrix containing exactly two important entries?

b) How many $$6 \times 6$$ matrices over $$\mathbb{Z}_2$$ ($$= \mathbb{F}_2$$) contain exactly five important entries?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** By the *roots of a permutation* we mean all permutations whose square equals the given one.

a) For which natural numbers $$k$$ is there a permutation (in some finite symmetric group $$S_n$$) that has exactly $$k$$ distinct roots?

b) Is it true that for any permutation in $$S_n$$ the number of its roots does not exceed the number of roots of the identity permutation?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Can the set of all values of a polynomial in two variables with real coefficients be the set of all positive numbers?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** The student Dvorechkin claims that real vectors $$v_1, \ldots, v_k$$ are linearly independent if $$\sum \lambda_i v_i = 0$$ (where $$\lambda_i \in \mathbb{R}$$) implies $$\sum \lambda_i = 0$$. Can a finite set of vectors contain fewer bases than $$\mathbb{D}$$-bases (that is, subsets that are linearly independent in Dvorechkin's sense and maximal with respect to inclusion)?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Show that the number of nonisomorphic finite groups containing fewer than a million conjugacy classes is finite.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Show that in every non-identity finite group there is an element that is not conjugate to its square.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Show that a nonsingular matrix $$A$$ is similar (in $$\mathbf{GL}_n(\mathbb{R})$$) to an orthogonal matrix if and only if $$A^m = E$$ for some natural number $$m$$. Is the analogous statement true for matrices with rational entries? ($$E$$ is the identity matrix.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Is there an infinite set of real square nonsingular matrices such that the sum of any two distinct ones among them is singular?
</div>


## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by A. L. Kanunnikov and A. A. Klyachko.*

**Solution.** a) Yes (for any size, starting from two by two):

$$
\begin{pmatrix}
\boxed{0} & \boxed{0} & 0 & 0 & 0 & 0 \\
1 & 1 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 0 & 1
\end{pmatrix}.
$$

<figure class="thtt-fig">
  <img src="{{ '/public/mechmat-mgu/figures/alg2019-bai1-ma-tran-en.svg' | relative_url }}" alt="Problem 1a — a 6 × 6 matrix with exactly two important entries, the two zeros in the first row boxed">
  <figcaption>The matrix in the solution of problem 1a (redrawn from the original); the two boxed zeros are the two important entries.</figcaption>
</figure>


b) The answer is also: $$72 \cdot 31 \cdot 30 \cdot 28 \cdot 24 \cdot 16$$. To see this, we first prove the following statement.

**Proposition 1.** *Let a matrix $$A \in \mathrm{M}_n(K)$$, where $$K$$ is a field and $$n \geqslant 3$$, contain exactly $$p$$ important entries, where $$p$$ is a prime number with $$p < n$$. Then $$\operatorname{rank} A = n - 1$$, the matrix $$A$$ has a zero row or a zero column, and all the important entries lie in this row (in this column).*

**Proof.** Since $$p < n$$, the matrix $$A$$ has a row consisting of unimportant entries. This row corresponds to a row of the adjugate matrix $$\hat{A}$$ (consisting of the cofactors of the entries of the matrix $$A$$), and that row is zero, since $$\operatorname{rank} \hat{A} < n$$. Hence $$\operatorname{rank} A = n - 1$$ (if the cofactors vanish), whence $$\operatorname{rank} \hat{A} = 1$$. The number of important entries of the adjugate matrix is an odd prime, so it lies entirely in one row or in one column (otherwise there would be two rows or two columns containing no zero, and any two such rows or columns are proportional). Without loss of generality we may assume that they lie in the first row (this row must be nonzero and contain no zeros).

Deleting the first row of the matrix $$A$$ and its $$i$$-th column for $$i = 1, \ldots, n$$, we obtain all the nonzero minors of order $$n - 1$$ (since the $$i$$-th row contains an important entry). Hence there is only one row basis of the matrix $$A$$, namely all rows except the first. It follows that the first row is zero, and the proposition is proved.

Let $$K = \mathbb{Z}_2$$ and $$n = p + 1$$ under the hypotheses of Proposition 1. Let us count the number of such matrices. The positions of the important entries can be chosen in $$2(p + 1)^2$$ ways: the index of the row or of the column ($$2(p + 1)$$ ways) and the index of the unique unimportant entry in the chosen row/column ($$p + 1$$ ways). Let $$a_{11}, \ldots, a_{1p}$$ be the important entries and $$\overline{A}$$ the matrix obtained from $$A$$ by deleting the first row, and $$a_{1}, \ldots, a_{p+1}$$ the columns of the matrix $$\overline{A}$$. Then $$\operatorname{rank}\,(a_{1}, \ldots, a_{p+1}) \setminus \{a_i\} = p$$ for all $$i = 1, \ldots, p$$ and $$\operatorname{rank}\,\{a_{1}, \ldots, a_p\} = p - 1$$. This is equivalent to:

1) the columns $$a_{2}, \ldots, a_{p+1}$$ are linearly independent;

2) the column $$a_{1}$$ is expressed through $$a_{2}, \ldots, a_p$$ but is not expressed through fewer columns, that is, under condition 1, $$a_{1} \ne 0$$, so $$K = \mathbb{Z}_2$$, $$a_{1} = a_{2} + \ldots + a_p$$.

Thus the number of such singular matrices equals $$\lvert \mathbf{GL}_p(\mathbb{Z}_2)\rvert $$. The final answer:

$$
2(p + 1)^2\,\lvert \mathbf{GL}_p(\mathbb{Z}_2)\rvert  = 2(p + 1)^2 (2^p - 1)(2^p - 2) \ldots (2^p - 2^{p-1}).
$$

It remains to substitute $$p = 5$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by S. A. Gaifullin.*

**Solution.** In part a) the answer is the set $$\{1\} \cup 2\mathbb{N}$$. One is obviously the number of roots of the identity permutation in $$S_2$$. And an even number $$2k$$ is the number of roots of the product of two independent cycles of length $$k$$ in $$S_{2k}$$:

$$
(1\ 2\ \ldots\ k)(k + 1\ k + 2\ \ldots\ 2k).
$$

Indeed, all roots of this product are the following cycles of length $$2k$$:

$$
(1\ k + 1\ 2\ k + 2\ \ldots\ k\ 2k),\ (1\ k + 2\ 2\ k + 3\ \ldots\ k\ k + 1),\ (1\ k + 3\ 2\ k + 4\ \ldots\ k\ k + 2),\ \ldots,\ (1\ 2k\ 2\ k + 1\ \ldots\ k\ 2k - 1).
$$

Now let us show that

*an odd number greater than one cannot be the number of roots of any element $$g$$ of a group $$G$$.*

Indeed, if all the roots commute with $$g$$, then there is an element $$c$$ in the centre of the centralizer $$C(g)$$ of the element $$g$$. If the order of the group $$C(g)$$ is odd, then roots of any element of this group are extracted uniquely. If $$\lvert C(g)\rvert $$ is even, then by Cauchy's lemma (or by Sylow's theorem, if you like) $$C(g)$$ contains an element $$d$$ of order two.\*) This makes it possible to define the following map $$f$$ of the set $$\sqrt{g} \stackrel{\text{def}}{=} \{x \in G \mid x^2 = g\}$$ of roots of $$g$$ to itself:

$$
f(x) = \begin{cases} dxd^{-1}, & \text{if } dx \ne xd; \\ dx, & \text{if } dx = xd. \end{cases}
$$

Clearly this is an involution, that is, $$f(f(x)) = x$$ always holds, and it has no fixed points, that is, $$f(x)$$ never equals $$x$$. It follows that the number of elements of the set $$\sqrt{g}$$ is even.

In part b) the answer is **Yes**. This follows at once from the following fact.

**Fact.** *For any permutation $$\sigma \in S_n$$, the map $$f\colon (i_1\ i_2\ \ldots)(j_1\ j_2\ \ldots) \ldots \mapsto (i_1\ i_2)(j_1\ j_2) \ldots$$, where $$i_1 = \min\{i_s\}$$, $$j_1 = \min\{j_s\}$$, $$\ldots$$, is an injective map from $$\sqrt{\sigma}$$ into $$\sqrt{e}$$.*

**Proof.** If $$\alpha^2 = \sigma$$ and $$f(\alpha) = (i_1\ i_2)(j_1\ j_2) \ldots$$, then the permutation $$\alpha$$ must have the form

$$
\bigl(i_1\ i_2\ \sigma(i_1)\ \sigma(i_2)\ \sigma^2(i_1)\ \sigma^2(i_2)\ \sigma^3(i_1)\ \sigma^3(i_2)\ \ldots\bigr)\bigl(j_1\ j_2\ \sigma(j_1)\ \sigma(j_2)\ \sigma^2(j_1)\ \sigma^2(j_2)\ \sigma^3(j_1)\ \sigma^3(j_2)\ \ldots\bigr) \ldots
$$

**Another solution of part a)** (leading to an explicit count of the number of roots of a permutation). For $$\sigma \in S_n$$ we write $$\sqrt{\sigma} = \{\tau \in S_n \mid \tau^2 = \sigma\}$$. Let $$f(m, i)$$ be the number of roots of permutations consisting of $$m$$ independent cycles of length $$i$$.

1. If $$\tau$$ is a cycle of odd length $$2j - 1$$, then $$\tau^2$$ is a cycle of the same length, and $$\tau$$ is uniquely recovered from $$\tau^2$$: $$\tau = (\tau^2)^j$$. Since cycles of even length are not squares,

$$
f(1, i) = \begin{cases} 0 & \text{if } i \text{ is even} \\ 1 & \text{if } i \text{ is odd}. \end{cases} \tag{1}
$$

2. If $$\tau$$ is a cycle of even length $$2j$$, then $$\tau^2$$ is the product of two cycles of length $$j$$, and the squares of exactly $$j$$ cycles give $$\tau^2 = (p_1 \ldots p_j)(q_1 \ldots q_j)$$: $$(p_1 q_{i+1} p_2 q_{i+2} \ldots p_j q_{i+j})$$, $$i \in \mathbb{Z}_j$$. Moreover, for odd $$j$$ the square of one more permutation equals $$\tau^2$$, namely $$\tau^2\colon \sqrt{(p_1 \ldots p_j)}\sqrt{(q_1 \ldots q_j)}$$. Thus,

$$
f(2, i) = f(1, i) + i. \tag{2}
$$

3. Let $$\sigma = c_1 \ldots c_m$$, where $$c_1, \ldots, c_m$$ are independent cycles of length $$i$$, and $$\tau^2 = \sigma$$. Then either $$c_1$$ is the square of some cycle in $$\tau$$ (which is possible only for odd $$i$$), in which case $$\tau \in \sqrt{c_1}\sqrt{c_2 \ldots c_m}$$, or for some $$k = 2, \ldots, m$$ the product $$c_1 c_k$$ is the square of some cycle $$C$$ in $$\tau$$, in which case $$\tau C^{-1} \in \sqrt{c_2 \ldots \hat{c}_k \ldots c_m}$$, and $$C$$ can be chosen in $$i$$ ways by item 2. Thus,

$$
f(m, i) = f(1, i)\, f(m - 1, i) + (m - 1) i \underbrace{f(m - 2, i)}_{1 \text{ if } m = 2}. \tag{3}
$$

4. For any permutation $$\sigma$$ we denote by $$\sigma_i$$ the permutation of all independent cycles of length $$i$$ in the decomposition of $$\sigma$$, and by $$X_i$$ the set of elements of these cycles. We emphasize that $$\sigma_i$$ is understood as a permutation with domain $$X_i$$, $$\{1, \ldots, n\} = X_1 \sqcup X_2 \sqcup \ldots$$, $$\lvert X_i\rvert  = m_i i$$. Since in extracting a root of $$\sigma$$ the cycles from different $$\sigma_i$$ do not mix,

$$
\sqrt{\sigma} = \prod_i \sqrt{\sigma_i} \implies \lvert \sqrt{\sigma}\rvert  = \prod_i \lvert \sqrt{\sigma_i}\rvert  = \prod_i f(m_i, i).
$$

From (1), (2) and (3) we obtain:

$$
f(2, i) = f(1, i) + i \,\vdots\, 2 \Rightarrow f(3, i) = f(1, i) f(2, i) + 2 i f(1, i) \,\vdots\, 2 \Longrightarrow f(m, i) \,\vdots\, 2 \text{ for } m \geqslant 4.
$$

On the other hand, $$f(1, 1) = 1$$ and $$f(2, 2) = 2j$$. Hence, as $$\sigma$$ runs through all even permutations, $$\lvert \sqrt{\sigma}\rvert $$ runs through $$\{1\} \cup 2\mathbb{N}$$.

\* Those who are not familiar with Cauchy's lemma or Sylow's theorem are invited to prove the following elementary fact themselves: *if a root of a permutation $$\sigma$$ can be extracted non-uniquely, then there is a permutation $$d$$ of order two that commutes with the permutation $$\sigma$$*. A little further on one can find another solution of this problem.
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by A. L. Kanunnikov.* (This is an old problem. Some developments of this topic can be found here: https://mathoverflow.net/q/38019/24165.)

**Solution.** Yes: $$(1 - xy)^2 + x^2$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by A. A. Klyachko.*

**Solution.** No, it cannot, since

*every $$\mathbb{D}$$-basis contains at least one basis; and every basis is contained in exactly one $$\mathbb{D}$$-basis.*

Both statements follow from the fact that linear independence is preserved when a vector expressed through $$v_1, \ldots, v_k$$ is added to a set of vectors $$(v_1, \ldots, v_k)$$.

To prove the second statement, take any basis $$B$$ in the set of vectors $$X$$ and show that the set of vectors whose coordinates sum to one, $$D = \left\{ x \in X \ \mid  \ x = \sum_{b \in B} \lambda_{b,x} b,\ \sum_{b \in B} \lambda_{b,x} = 1  \right\}$$, is the unique $$\mathbb{D}$$-basis of the set $$X$$ containing $$B$$. Indeed, the set $$D$$ is $$\mathbb{D}$$-independent: if $$\sum_{d \in D} \mu_d d = 0$$, then $$\sum_{d \in D} \mu_d \lambda_{b,d} = 0$$ for every $$b \in B$$ and therefore,

$$
0 = \sum_{b \in B} \sum_{d \in D} \mu_d \lambda_{b,d} = \sum_{d \in D} \mu_d \sum_{b \in B} \lambda_{b,d} = \sum_{d \in D} \mu_d, \qquad \text{as required}.
$$

On the other hand, any $$\mathbb{D}$$-independent set of vectors from $$X$$ containing $$B$$ must be contained in $$D$$, since if $$x = \sum_{b \in B} \lambda_{b,x} b$$ and $$\sum_{b \in B} \lambda_{b,x} 
e 1$$, then the equality $$x - \sum_{b \in B} \lambda_{b,x} b = 0$$ shows that any set of vectors containing $$B \cup \{x\}$$ is $$\mathbb{D}$$-dependent.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by A. A. Klyachko.* (In fact a stronger fact has been known for a long time: https://groupprops.subwiki.org/wiki/There_are_finitely_many_finite_groups_with_bounded_number_of_conjugacy_classes.)

**Solution.** The group $$G$$ is partitioned into conjugacy classes, and the cardinality of each of these classes is the index of the centralizer of an element of this class: $$\lvert G\rvert  = \sum_{i=1}^{k} \lvert G\rvert /\lvert C(g_i)\rvert $$. Dividing by $$\lvert G\rvert $$, we obtain a decomposition of one into a sum of Egyptian fractions: $$1 = \sum_{i=1}^{k} 1/n_i$$, where $$n_i \in \mathbb{N}$$. It remains to show that for fixed $$k$$ there are only finitely many such decompositions (since $$\max\bigl(\lvert G\rvert /\lvert C(g_i)\rvert \bigr) = \lvert C(e)\rvert  = \lvert G\rvert $$, and there are finitely many groups of a given order). This school problem is easy to solve:

*for any fixed $$k \in \mathbb{N}$$, every rational number admits only finitely many decompositions into a sum of $$k$$ Egyptian fractions.*

Induction on $$k$$. If we have all possible decompositions $$q = 1/n_1 + \ldots + 1/n_k$$, then clearly $$\min\{n_i\} \leqslant k/q$$. Therefore the difference $$q - 1/\min\{n_i\}$$ takes only finitely many values, each of which can be decomposed into a sum of $$(k - 1)$$ Egyptian fractions in only finitely many ways by the induction hypothesis.
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Let $$p$$ be the smallest prime divisor of the order of the group $$G$$. By Sylow's theorem (more precisely, by Cauchy's lemma) there is an element $$g \in G$$ of order $$p$$. If it were conjugate to $$g^2$$, then the conjugating element $$h$$ would act nontrivially on the nontrivial cyclic subgroup $$\langle g \rangle_p$$, and therefore, by the homomorphism theorem applied to the map $$\langle h \rangle \to \operatorname{Aut}\,\langle g \rangle$$, $$h^k \mapsto \bigl(x \mapsto h^k x h^{-k}\bigr)$$, a nontrivial quotient group of the group $$\langle h \rangle$$ would embed into $$\operatorname{Aut} \mathbb{Z}_p$$, and $$\lvert \langle h \rangle\rvert $$ would not be coprime to $$\lvert \operatorname{Aut} \mathbb{Z}_p\rvert  = \lvert \mathbb{Z}_p^*\rvert  = p - 1 < p$$, which is impossible by Lagrange's theorem (because of the minimality of $$p$$).
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by A. A. Klyachko.*

**Solution.** A matrix in $$\mathbf{GL}_n(\mathbb{R})$$

- is similar to an orthogonal matrix if and only if it is diagonalizable over $$\mathbb{C}$$ and all its eigenvalues have modulus one;
- has finite order with respect to multiplication if and only if it is diagonalizable over $$\mathbb{C}$$ and all its eigenvalues are roots of unity.

Thus matrices of finite order are similar to orthogonal ones. The converse is not true for all matrices in $$\mathbf{GL}_n(\mathbb{Q})$$. For example, let us show that the orthogonal matrix $$A = \frac{1}{5}\begin{pmatrix} 3 & -4 \\ 4 & 3 \end{pmatrix}$$ has infinite order. Indeed, if $$A^m = E$$ for $$m \in \mathbb{N}$$, then the annihilating polynomial $$t^m - 1$$ of the matrix $$A$$ is divisible by its minimal polynomial $$t^2 - \frac{6}{5}t + 1$$, which is impossible by the following fact.

**Fact.** *Any divisor of a polynomial with integer coefficients and leading coefficient one that has rational coefficients and leading coefficient one has integer coefficients.*

(This easily follows from Gauss's theorem on the primitivity of a product of primitive polynomials.)

Let us show that nonsingular matrices $$A$$ similar to an orthogonal matrix have finite order. For all $$k \in \mathbb{N}$$ we have:

$$
\chi_{A^k}(t) = \lvert tE - A^k\rvert  = (t - \lambda_1^k) \ldots (t - \lambda_n^k) \in \mathbb{Z}[t],\ \lvert \lambda_1\rvert  = \ldots = \lvert \lambda_n\rvert  = 1.
$$

But there are only finitely many polynomials of degree $$n$$ over $$\mathbb{Z}$$ all of whose roots have modulus 1, since their coefficients are bounded in modulus by $$2^n$$, which follows from Vieta's formulas and the estimate

$$
\lvert x_1\rvert , \ldots, \lvert x_n\rvert  = 1 \Longrightarrow \left\lvert  \sum_{i_1 < \ldots < i_k} x_{i_1} \ldots x_{i_k} \right\rvert  \leqslant C_n^k \leqslant 2^n.
$$

Hence, for every $$j = 1, \ldots, n$$ the set $$\{\lambda_j^k \mid k \in \mathbb{N}\}$$ is finite, that is, $$\lambda_j$$ is a root of unity.
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by A. M. Maksaev.* (This is the main result of the paper [S. Akbari, M. Jamaali, S.A. Seyed Fakhari, The clique numbers of regular graphs of matrix algebras are finite, Linear Algebra Appl., 431 (2009), 1715–1718].)

**Solution.** No. Let $$\{A_1, A_2, \ldots\}$$ be the set of $$n \times n$$ matrices in question. Consider the real polynomials in several variables $$\lvert A_i + X\rvert $$ (of degree $$n$$ in the $$n^2$$ independent variables that are the entries of the matrix $$X$$). These polynomials are pairwise linearly independent: if $$\sum_i \lambda_i \lvert A_i + X\rvert  = 0$$ (for some polynomial), then for every $$j$$ we have $$0 = \sum_i \lambda_i \lvert A_i + A_j\rvert  = \lambda_j \lvert 2A_j\rvert $$, that is, $$\lambda_j = 0$$. This means that the number of such polynomials is finite and hence the number of matrices $$A_i$$ is finite.
</details>

<p class="mp-credit">Source: «Четырнадцатая студенческая олимпиада по алгебре на мехмате МГУ», 7 декабря 2019 года, problems and solutions, page of the Department of Higher Algebra: halgebra.math.msu.ru/Olympiad/. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

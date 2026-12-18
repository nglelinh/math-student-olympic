---
layout: page
title: "1st Student Algebra Olympiad, Mechmat MGU, 8 December 2006"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2006/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2006</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems
      <br><span lang="ru">Первая студенческая олимпиада по алгебре, мехмат МГУ, 8 декабря 2006 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The department’s solutions file (“Решения задач первой олимпиады”, 5 pages) contains both the statements and the solutions of all 8 problems, together with some exercises and remarks.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Which elements are more numerous in the group $$S_n$$: those of even order or those of odd order?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Student D. was given as homework to solve all systems of five linear equations in five unknowns over the field of five elements ($$5^{30}$$ systems in total). How many of these systems are consistent? How many are determined?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$F$$ be a field, $$\mathrm{M}_n(F)$$ the space of $$n \times n$$ matrices over $$F$$, and $$T \colon \mathrm{M}_n(F) \to \mathrm{M}_n(F)$$ a linear mapping such that $$\det(A) = \det(T(A))$$ for every $$A \in \mathrm{M}_n(F)$$. Prove that the mapping $$T$$ is invertible.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Student D. calls a square real matrix $$A$$ *practically invertible* if there is a matrix $$B$$ such that the entries of the matrix $$C = AB$$ differ from the corresponding entries of the identity matrix by at most $$10^{-10}$$:

$$
\lvert c_{ij} - \delta_{ij} \rvert \leqslant \frac{1}{10000000000} \quad \text{for all } i, j.
$$

Do there exist practically invertible matrices that are not invertible?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$f(x_1, \ldots, x_n)$$ be a homogeneous polynomial of degree $$k$$ with complex coefficients. Prove that for some natural number $$m$$ there exist linear polynomials $$L_j = \sum_{i=1}^{n} a_{ij} x_i$$, $$j = 1, \ldots, m$$, $$a_{ij} \in \mathbb{C}$$, such that

$$
f(x_1, \ldots, x_n) = L_1^k + \cdots + L_m^k.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Student D. calls a field *practically algebraically closed* if in this field every polynomial of positive degree not exceeding 10000000000 has a root. Can a practically algebraically closed field

a) be finite?

b) fail to be algebraically closed?
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Suppose a finite group $$G$$ acts transitively on a finite set $$X$$ containing more than one element. Can every element of the group $$G$$ have a fixed point in $$X$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** For which natural numbers $$n$$ does there exist a group of $$n$$ elements that has exactly four Sylow (non-identity) subgroups?
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by A. E. Guterman.*

**Solution.** For $$n = 2, 3$$ it is easy to check that the number of permutations of even order and the number of permutations of odd order are the same. Let $$n \geqslant 4$$. Note that all odd permutations have even order: indeed, an odd permutation raised to an odd power is odd, and therefore cannot equal the identity, which is an even permutation. Moreover, there exist even permutations of even order, for example $$(12)(34)$$. Since there are equally many even and odd permutations, it follows that for $$n \geqslant 4$$ there are more permutations of even order.

**Exercise.** Which permutations in $$S_n$$ are more numerous: those that are squares or those that are not squares?
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Let

- $$b_k$$ be the number of ordered tuples of $$k$$ linearly independent vectors in $$\mathbb{Z}_5^5$$;
- $$b'_k$$ be the number of ordered tuples of $$k$$ linearly independent vectors in $$\mathbb{Z}_5^k$$;
- $$p_k$$ be the number of $$k$$-dimensional subspaces in $$\mathbb{Z}_5^5$$;
- $$R_V$$ be the number of matrices in $$\mathrm{M}_5(\mathbb{Z}_5)$$ whose column span is the subspace $$V$$ in $$\mathbb{Z}_5^5$$;
- $$r_k$$ be the number of matrices of rank $$k$$ in $$\mathrm{M}_5(\mathbb{Z}_5)$$;
- $$s_k$$ be the number of consistent systems of rank $$k$$ of five linear equations in five unknowns over $$\mathbb{Z}_5$$.

Then

$$
b_k = \prod_{i=0}^{k-1} (5^5 - 5^i).
$$

(Here and below, a product over an empty set of factors is taken to be one.)

Indeed, the first vector of a linearly independent tuple can be any nonzero vector ($$5^5 - 1$$ possibilities); the second vector (with the nonzero first vector fixed) can be any vector not collinear with the first ($$5^5 - 5$$ possibilities); and so on.

Similarly,

$$
b'_k = \prod_{i=0}^{k-1} (5^k - 5^i).
$$

A $$k$$-dimensional subspace in $$\mathbb{Z}_5^5$$ is uniquely determined by its basis, and each such space has $$b'_k$$ different bases. Therefore $$p_k = \frac{b_k}{b'_k}$$. (Note the duality: $$p_k = p_{5-k}$$. Can you prove this from “general considerations”?)

It is clear that the quantity $$R_V$$ depends only on the dimension of the space $$V$$. Therefore, taking $$V$$ to be the span of the first $$k$$ vectors of the standard basis of $$\mathbb{Z}_5^5$$, we see that $$R_V$$ is the number of matrices whose first $$k = \dim V$$ rows are linearly independent and whose remaining rows are zero. That is, $$R_V = b_{\dim V}$$.

Consequently, $$r_k = p_k b_k$$.

Moreover, a system whose coefficient matrix has rank $$k$$ is consistent if and only if the column of constant terms lies in the span of the columns of the coefficient matrix, that is, there are $$5^k$$ possibilities for choosing the constant terms. Consequently, $$s_k = 5^k r_k$$.

Summing everything and substituting, we obtain the **answer**:

$$
\text{number of consistent systems} = \sum_{k=0}^{5} s_k = \sum_{k=0}^{5} \prod_{i=0}^{k-1} \frac{(5^5 - 5^i)^2}{(5^k - 5^i)},
$$

$$
\text{number of determined systems} = s_5 = 5^5 \lvert \mathbf{GL}_5(\mathbb{Z}_5) \rvert = 5^5 \prod_{i=0}^{4} (5^5 - 5^i).
$$
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by A. E. Guterman.* See also the article M. Marcus, B. Moyls, “Linear transformations on algebras of matrices”, Can. J. Math, vol. 11 (1959), 61–66.

**Solution.** Suppose there exists a matrix $$A \neq 0$$ for which $$T(A) = 0$$. Since $$\det(A) = \det(T(A)) = \det(0) = 0$$, we have: $$A$$ is a degenerate matrix. Let $$r = \operatorname{rk}(A)$$ be the rank of the matrix $$A$$. Then there exists a matrix $$B$$ such that $$A + B$$ is a non-degenerate matrix and $$\operatorname{rk}(B) = n - r < n$$. Consequently, $$\det(T(B)) = \det(B) = 0$$. From this we have

$$
0 = \det(T(B)) = \det(T(B) + T(A)) = \det(T(B + A)) = \det(B + A) \neq 0
$$

— a contradiction. Thus, the linear operator $$T$$ on a finite-dimensional space is injective, and hence invertible.

**Exercise 1.** Try to prove the following theorem of Frobenius: for any linear mapping $$T$$ from the space of square complex matrices to itself that preserves the determinant, there exist matrices $$A$$ and $$B$$ such that either $$T(X) = AXB$$ for every matrix $$X$$, or $$T(X) = AX^{\top} B$$ for every matrix $$X$$.

**Exercise 2.** Prove that if a linear mapping preserves the determinant, then it preserves the rank.

**Exercise 3.** Prove that if an invertible linear operator on the space of matrices over an algebraically closed field maps an algebraic set $$S$$ into itself (that is, a set given as the set of zeros of some system of polynomial equations), then this operator is bijective on the set $$S$$.

**Exercise 4.** Give an example of a non-invertible linear operator on the space of real matrices that maps invertible matrices to invertible matrices.
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Yes, they exist. The matrix

$$
A = E - 10^{-10} \begin{pmatrix} 1 & 1 & \ldots & 1 \\ 1 & 1 & \ldots & 1 \\ \ldots & \ldots & \ldots & \ldots \\ 1 & 1 & \ldots & 1 \end{pmatrix}
$$

of size $$10^{10} \times 10^{10}$$ is practically invertible (the identity matrix can be taken as the “practically inverse” matrix $$B$$), but it is not invertible, because it is degenerate: the sum of its rows is zero.

**Exercise.** Show that every practically invertible matrix of size less than $$10^{10}$$ is invertible.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by I. V. Arzhantsev.*

**Solution.** Consider the case $$n = 2$$. Computing the coefficients with the help of Newton’s binomial theorem and using the Vandermonde determinant, it is easy to show that the polynomials $$x_1^k, (x_1 + x_2)^k, \ldots, (x_1 + kx_2)^k$$ are linearly independent and therefore form a basis of the space of homogeneous polynomials of degree $$k$$ in the variables $$x_1$$ and $$x_2$$. This means that for an arbitrary homogeneous polynomial $$f(x_1, x_2)$$ of degree $$k$$ there exist complex numbers $$\alpha_0, \ldots, \alpha_k$$ such that

$$
f(x_1, x_2) = \alpha_0 x_1^k + \cdots + \alpha_k (x_1 + kx_2)^k = (\beta_0 x_1)^k + \cdots + \bigl(\beta_k (x_1 + kx_2)\bigr)^k,
$$

where $$\beta_i^k = \alpha_i$$.

For $$n > 2$$ we proceed by induction on $$n$$. It is enough to prove that any monomial $$x_1^{i_1} x_2^{i_2} \ldots x_n^{i_n}$$ of degree $$k$$ can be represented in the required form. We may assume $$i_1 \geqslant 1$$. By the induction hypothesis, the monomial $$x_2^{i_2} \ldots x_n^{i_n}$$ can be represented as $$S_1^{k - i_1} + \cdots + S_m^{k - i_1}$$, where the $$S_j$$ are linear polynomials in $$x_2, \ldots, x_n$$. It remains to note that, again by the induction hypothesis, the polynomial $$x_1^{i_1} S_j^{k - i_1}$$ can be represented as a sum of $$k$$-th powers of linear polynomials in $$x_1$$ and $$S_j$$.

**Exercise.** Find an upper bound on the number of summands $$m$$.

**Remark.** This problem can be regarded as an algebraic version of Waring’s problem in number theory. The latter asserts that every natural number can be represented as a sum of $$k$$ summands, each of which is an $$n$$-th power of a non-negative integer, where the number $$k$$ depends only on $$n$$. A particular case of this statement is Lagrange’s theorem on representing numbers as sums of four squares. (See, for example, the book by A. Ya. Khinchin “Three pearls of number theory”, 2nd ed., Moscow – Leningrad, 1948.)
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by A. A. Klyachko.*

**Solution.** A practically algebraically closed field $$F$$ cannot be finite. Indeed, consider the polynomial $$f(x) = x^2 - x$$. This polynomial sends two elements to one: $$f(0) = f(1)$$. Consequently, in the case of a finite field, some element $$c \in F$$ is not hit by anything: $$c \notin f(F)$$. That is, the quadratic polynomial $$f(x) - c$$ has no roots and the field is not practically algebraically closed. In fact, almost every algebra textbook proves that over every finite field there is an irreducible polynomial of any positive degree.

Now let us construct a practically algebraically closed field that is not algebraically closed. Take a prime number $$p > 10000000000$$ (give an example of such a number! — this is a joke). Consider a maximal (by inclusion) subfield $$P$$ of the field of complex numbers that contains the number $$\pi$$ and all $$p$$-th roots of unity, but does not contain $$\sqrt[p]{\pi}$$. The symbol $$\pi$$ here denotes an arbitrary transcendental number (for example, the ratio of the circumference of a circle to its diameter). The existence of such a maximal subfield seems obvious, but to prove it rigorously one needs the axiom of choice (more precisely, it follows immediately from Zorn’s lemma).

The polynomial $$f(x) = x^p - \pi$$ is irreducible over the field $$P$$. Indeed, over the field of complex numbers the polynomial $$f$$ factors as:

$$
f(x) = \bigl(x - \sqrt[p]{\pi}\bigr)\bigl(x - \varepsilon \sqrt[p]{\pi}\bigr)\bigl(x - \varepsilon^2 \sqrt[p]{\pi}\bigr) \ldots \bigl(x - \varepsilon^{p-1} \sqrt[p]{\pi}\bigr),
$$

where $$\varepsilon$$ is a primitive $$p$$-th root of unity.

Consequently, if the polynomial $$f$$ is reducible over the field $$P$$:

$$
x^p - \pi = (x^k + a_1 x^{k-1} + \ldots)(x^{p-k} + \ldots), \qquad \text{where } 0 < k < p,
$$

then (by Viète’s theorem) the sum of several, but not all, roots of the polynomial $$f$$ lies in $$P$$:

$$
\sqrt[p]{\pi} \sum_{j=1}^{k} \varepsilon^{s_j} = -a_1 \in P.
$$

That is,

$$
\text{either } \sqrt[p]{\pi} \in P, \qquad \text{or } \sum_{j=1}^{k} \varepsilon^{s_j} = 0.
$$

The first cannot be true by the definition of the field $$P$$, and the second is simply false: the sum of several, but not all, $$p$$-th roots of unity for a prime $$p$$ cannot be zero. (Prove it!) The resulting contradiction shows that the polynomial $$f$$ is irreducible over $$P$$. In other words, the numbers

$$
1, \sqrt[p]{\pi}, \sqrt[p]{\pi^2}, \ldots, \sqrt[p]{\pi^{p-1}}
$$

are linearly independent over $$P$$.

Let us prove that the field $$P$$ is practically algebraically closed. Consider the field $$P'$$ obtained from $$P$$ by adjoining a root of some irreducible polynomial of small degree (not exceeding 10000000000). The dimension of the field $$P'$$ as a vector space over $$P$$ does not exceed 10000000000. Consequently, $$\sqrt[p]{\pi} \notin P'$$ (by the linear independence of the numbers $$1, \sqrt[p]{\pi}, \sqrt[p]{\pi^2}, \ldots, \sqrt[p]{\pi^{p-1}}$$). Hence $$P' = P$$ by the maximality property of the field $$P$$. We see that the field $$P$$ is practically algebraically closed, but is not algebraically closed.

**Exercise.** Does there exist a practically algebraically closed but not algebraically closed field of positive characteristic?
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by Yu. G. Prokhorov.* See Rose, J. S. (1978), A course on group theory, Cambridge UK: Cambridge University Press.

**Solution.** Suppose it can. The order of an orbit equals the index of the stabilizer, so $$\lvert G \rvert = \lvert X \rvert \cdot \lvert \operatorname{St}(x_0) \rvert$$, where $$x_0 \in X$$ is any point.

On the other hand, by assumption $$G = \bigcup_{x \in X} \operatorname{St}(x)$$ and consequently

$$
\lvert G \rvert < \sum_{x \in X} \lvert \operatorname{St}(x) \rvert = \lvert X \rvert \cdot \lvert \operatorname{St}(x_0) \rvert
$$

(the inequality is strict, since the identity lies in all the stabilizers). We have obtained a contradiction.

**Remark.** The solution of the problem also follows from Burnside’s formula. (See, for example, the book by E. B. Vinberg “A course in algebra”, Moscow: MTsNMO, 2011.)

**Exercise.** Prove that no finite group can be decomposed into a union of proper subgroups that are conjugate to one another.
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by E. I. Bunina.*

**Solution.** Let $$n = p_1^{k_1} p_2^{k_2} \ldots p_l^{k_l}$$ be the factorization of $$n$$ into prime factors. Then $$l \leqslant 4$$, since each prime divisor corresponds to at least one Sylow subgroup.

If $$l = 1$$, then we have a $$p$$-group, which has only one Sylow subgroup.

Let $$l = 2$$. Then $$n = p_1^{k_1} p_2^{k_2}$$, and there are three Sylow $$p_1$$-subgroups and one Sylow $$p_2$$-subgroup. Hence 3 is congruent to one modulo $$p_1$$, whence $$p_1 = 2$$. Further, 3 divides $$p_2^{k_2}$$, whence $$p_2 = 3$$. It remains to note that the group

$$
S_3 \times \mathbb{Z}_{2^{k_1 - 1}} \times \mathbb{Z}_{3^{k_2 - 1}}
$$

has three Sylow 2-subgroups and one Sylow 3-subgroup.

If $$l = 3$$, then for some $$i$$ there are exactly two Sylow $$p_i$$-subgroups, but the number 2 is not congruent to one modulo $$p_i$$.

Finally, for $$l = 4$$ one can take $$G$$ to be an abelian group of order $$n$$.

**Answer.** $$n = p_1^{k_1} p_2^{k_2} p_3^{k_3} p_4^{k_4}$$ or $$n = 2^{k_1} 3^{k_2}$$, where $$p_1, p_2, p_3, p_4$$ are distinct primes and $$k_1, k_2, k_3, k_4$$ are natural numbers.

**Exercise 1.** Solve the analogous problem for the case of five Sylow subgroups.

**Exercise 2.** For which natural numbers $$n$$ does there exist a group of $$n$$ elements that has exactly four subgroups whose orders are powers of (possibly different) prime numbers?
</details>

<p class="mp-credit">Source: «Решения задач первой олимпиады», 1st Student Algebra Olympiad, 8 декабря 2006 года, problems and solutions, page of the Department of Higher Algebra: halgebra.math.msu.ru/Olympiad/. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

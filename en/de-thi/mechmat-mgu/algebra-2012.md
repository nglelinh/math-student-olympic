---
layout: page
title: "7th Student Algebra Olympiad, Mechmat MGU, 6 December 2012"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2012/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2012</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems
      <br><span lang="ru">Седьмая студенческая олимпиада по алгебре, мехмат МГУ, 6 декабря 2012 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The department’s solutions file (“Решения задач седьмой олимпиады по алгебре”, 4 pages) contains the statements and full official solutions of all 8 problems, together with exercises, remarks, and footnotes.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Show that a square matrix over a field is singular if and only if it can be factored into a product of several square matrices whose product in some other order is the zero matrix.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Several students exchanged cheat sheets. One hundred “one-for-one” swaps took place, and in the end all cheat sheets returned to their original owners. At most how many students’ hands could a single cheat sheet have passed through?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Show that for any elements $$a$$ and $$b$$ of a finite group $$G$$, the number

$$
\lvert G \rvert + \frac{\lvert G \rvert}{\lvert \langle a \rangle \rvert} + \frac{\lvert G \rvert}{\lvert \langle b \rangle \rvert} + \frac{\lvert G \rvert}{\lvert \langle ab \rangle \rvert}
$$

is even.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Show that for any nonempty subset $$X$$ of a finite group $$G$$, the set

$$
X^{\lvert G \rvert} = \{x_1 x_2 \ldots x_{\lvert G \rvert} \mid x_i \in X\}
$$

is a subgroup.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Two monic polynomials can be raised to powers to yield the same polynomial ($$f^k = g^l$$) if and only if they can be obtained from the same polynomial by raising to powers ($$f = h^i,\, g = h^j$$). For which $$n$$ does this hold for all polynomials in $$\mathbb{Z}_n[x]$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$V$$ be a linear space consisting of nilpotent $$3 \times 3$$ matrices over the field of complex numbers. Can its (complex) dimension equal a) $$3$$, b) $$4$$, c) $$8$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Let $$A$$ be an associative commutative ring with identity in which $$a + a = 0$$ and $$a^2 = a$$ for all $$a \in A$$, and let $$M$$ be an $$n \times n$$ matrix over this ring whose determinant is $$1$$. Prove that the matrix $$M$$ has finite order (i.e., $$M^k = E$$ for some natural number $$k$$).
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Show that no automorphism of a non-abelian finite group can send more than three-quarters of the group’s elements to their inverses.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by A. A. Klyachko.*

**Solution.** One direction is obvious: the determinant of a product of square matrices equals the product of their determinants and therefore does not depend on the order of the factors.

Now we prove that every singular matrix $$A$$ can be factored into such a product. By elementary row and column operations, any matrix can be brought to a diagonal matrix with zeros and ones on the diagonal. Since $$A$$ is singular, among the diagonal entries of the resulting matrix there is at least one zero, which, as is easy to see, can be placed in any diagonal position. Because elementary operations correspond to multiplication by non-singular matrices, we have the factorizations

$$
A = P_1 A_1 Q_1 = \ldots = P_n A_n Q_n,
$$

where $$P_i$$ and $$Q_i$$ are non-singular matrices, and $$A_i$$ is a diagonal matrix of zeros and ones whose $$i$$-th diagonal entry is zero. Since $$A_i^2 = A_i$$, we obtain

$$
A = P_1 A_1 Q_1 = P_1 A_1^n Q_1 = P_1 \bigl(P_1^{-1} A Q_1^{-1}\bigr)^n Q_1 = P_1 \left(\prod_{i=1}^{n} P_1^{-1} P_i A_i Q_i Q_1^{-1}\right) Q_1.
$$

After permuting the factors, this product of $$(5n + 2)$$ matrices becomes zero, since $$\prod A_i = 0$$.

**Exercise.** Show that any singular matrix can be factored into a product of several matrices whose product in the *reverse* order is the zero matrix.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by A. A. Klyachko.*

**Answer.** $$51$$ students, including the original owner (that is, $$102$$ hands :).

**Solution.** Clearly this bound is attained. Imagine that student $$A$$ swaps his cheat sheet $$a$$ for student $$B$$’s cheat sheet $$b$$ and immediately swaps back, then swaps the same cheat sheet $$a$$ for student $$C$$’s cheat sheet $$c$$ and immediately swaps back, and so on. After one hundred swaps, all cheat sheets are back with their original owners, while cheat sheet $$a$$ has visited fifty-one students.

Now let us prove that no cheat sheet can visit more than fifty-one students. It is more convenient to prove a slightly more general statement: *if $$l$$ swaps took place and all cheat sheets returned to their original owners, then no cheat sheet could have visited more than $$(l/2 + 1)$$ students.*

If there are two students who swap with each other more than once, we can merge these two students into one; then the number of swaps decreases by at least two (since swapping with oneself makes no sense), while the number of students visited by a given cheat sheet decreases by at most one. This allows us to apply the induction hypothesis.

It remains to consider the case where no two students swap more than once. Then every cheat sheet visits at least three students. However, the sum of the lengths of the paths traversed by all cheat sheets equals twice the number of swaps. Hence, if some cheat sheet visits more than $$s$$ students, then

$$
2l > s + 3(s - 1), \quad \text{since the number of cheat sheets cannot be less than } s.
$$

Whence $$s < (2l + 3)/4 = l/2 + 3/4 < l/2 + 1$$, as required.

**Exercise 1.** Show that in the symmetric group $$S_n$$, a factorization of the identity permutation into a product of $$k$$ (not necessarily distinct) transpositions generating $$S_n$$ is unique up to “non-commutative permutation of factors”, i.e., any two such factorizations can be obtained from each other by a finite number of moves of the form

$$
e = t_1 \ldots t_i t_{i+1} \ldots t_k \longrightarrow e = t_1 \ldots \underbrace{t_{i+1}}_{t'_i} \underbrace{(t_{i+1} t_i t_{i+1})}_{t'_{i+1}} \ldots t_k
$$

and their inverses.

This is the Clebsch–Hurwitz theorem. For further developments of this topic and applications in algebraic geometry, see the paper by Vic. S. Kulikov (*Factorization semigroups and irreducible components of the Hurwitz space. II*, Izv. Math., 76:2 (2012), 151–160), and also [http://arxiv.org/abs/1003.2953](http://arxiv.org/abs/1003.2953).
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by A. E. Mironov.*

**Solution.** If the order of the group is odd, there is nothing to prove.

Suppose $$\lvert G \rvert$$ is even. The embedding of $$G$$ into $$S_{\lvert G \rvert}$$ given by Cayley’s theorem maps an element $$g$$ to a product of $$\frac{\lvert G \rvert}{\lvert \langle g \rangle \rvert}$$ disjoint cycles of length $$\lvert \langle g \rangle \rvert$$. In particular, $$g$$ yields an odd permutation if and only if $$\lvert G \rvert$$ is even and $$\frac{\lvert G \rvert}{\lvert \langle g \rangle \rvert}$$ is odd.

Among the three permutations $$a, b$$, and $$ab$$, either zero or two are always odd. Thus the sum under consideration has either zero or two odd terms (when $$\lvert G \rvert$$ is even).
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Author unknown[^1].*

**Solution.** The solution below belongs to Ilya Bogdanov[^2]; we have copied it almost verbatim.

We claim that $$\lvert X^i \rvert \leqslant \lvert X^{i+1} \rvert$$ for all natural numbers $$i$$, and if $$\lvert X^i \rvert = \lvert X^{i+1} \rvert$$ then $$\lvert X^{i+1} \rvert = \lvert X^{i+2} \rvert$$. Indeed, under the map $$X^i \times X \to X^{i+1}$$, $$(b, x) \mapsto bx$$, the full preimage of any element has cardinality at most $$\lvert X \rvert$$, since the $$x$$-coordinates of the elements in this preimage must be distinct. Thus $$\lvert X^i \rvert \cdot \lvert X \rvert \leqslant \lvert X^{i+1} \rvert \cdot \lvert X \rvert$$, i.e., $$\lvert X^i \rvert \leqslant \lvert X^{i+1} \rvert$$, and $$\lvert X^{i+1} \rvert = \lvert X^i \rvert$$ if and only if the full preimage of every element has cardinality $$\lvert X \rvert$$; in other words,

$$
bxy^{-1} \in X^i \quad \text{for all } b \in X^i \text{ and } x, y \in X.
$$

From this it follows that $$cxy^{-1} \in X^{i+1}$$ for all $$c \in X^{i+1}$$ and $$x, y \in X$$, so $$\lvert X^{i+1} \rvert = \lvert X^{i+2} \rvert$$.

If $$\lvert X^n \rvert = n$$ (where $$n = \lvert G \rvert$$), then $$X^n = G$$ and there is nothing to prove. Otherwise $$\lvert X^i \rvert = \lvert X^{i+1} \rvert$$ for some $$i \leqslant n - 1$$, and consequently $$\lvert X^i \rvert = \lvert X^{i+1} \rvert = \cdots = \lvert X^n \rvert = \cdots = \lvert X^{2n} \rvert$$. Since $$X^n \subseteq X^{2n}$$ (because $$X^n \ni 1$$), we conclude that $$X^n$$ is a subgroup.

**Exercise.** (I. Bogdanov.) Show that $$X^{\lvert G \rvert}$$ is a normal subgroup of $$\langle X \rangle$$, and the quotient group is cyclic. Show also that the equality $$\lvert X^i \rvert = \lvert X^{i+1} \rvert$$ is equivalent to $$X^i$$ being a coset of $$X^{\lvert G \rvert}$$ in $$\langle X \rangle$$.

[^1]: We took this problem from Mathoverflow ([http://mathoverflow.net/questions/109590](http://mathoverflow.net/questions/109590)), where it was posted by a user with the pseudonym *katie*. However, commenters note that an analogous question appeared almost simultaneously on the same site, with neither linking to the other or anywhere else. If anyone knows the original source, please let us know.
[^2]: [http://mathoverflow.net/questions/109652](http://mathoverflow.net/questions/109652)
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by A. A. Klyachko.*

**Answer.** This is equivalent to $$n$$ not being divisible by the square of any natural number greater than one.

**Solution.** If $$n = p^k m$$, where the prime $$p$$ does not divide $$m$$ and $$k \geqslant 2$$, then $$(x + p^{k-1} m)^p = x^p \pmod n$$, since all binomial coefficients $$C_p^j$$ are divisible by $$p$$ for $$0 < j < p$$. (The original PDF has a minor typo writing $$C_p^k$$ and $$0 < k < p$$.) This proves one direction, because the linear polynomials $$x + p^{k-1} m$$ and $$x$$ obviously cannot be obtained from the same polynomial by raising to powers. Indeed, if we had $$h^i = x$$ and $$h^j = x + p^{k-1} m$$, then one of these two degree-one polynomials would divide the other, which is clearly false.

Now let us prove the converse. We are given two monic polynomials $$f$$ and $$g$$ such that $$f^k = g^l$$. We must show that there exists a polynomial $$h$$ such that $$f = h^i$$ and $$g = h^j$$ for some $$i$$ and $$j$$.

Note that for polynomials over fields this holds by unique factorization into irreducibles. Indeed, unique factorization reduces the statement to the following elementary fact: *if two integer vectors are linearly dependent over $$\mathbb{Q}$$, then they can be obtained from the same integer vector by multiplication by integers* (prove it).

A similar situation holds for polynomials over direct sums of fields, because the polynomial ring over a direct sum of fields is isomorphic to the direct sum of polynomial rings, and every polynomial all of whose coordinates (polynomials over fields) are monic factors uniquely into a product of polynomials in which one coordinate is a monic irreducible polynomial (over a field) and all other coordinates equal $$1$$ (prove it).

It remains to note that by the Chinese remainder theorem, the residue ring $$\mathbb{Z}_n$$ is isomorphic to a direct sum of fields $$\left(\mathbb{Z}_n \simeq \bigoplus_{p \mid n} \mathbb{Z}_p\right)$$ if $$n$$ is square-free.

**Exercise 1.** How does the answer change if we remove the condition that the polynomials are monic?

**Exercise 2.** Which polynomials over a direct sum of fields are irreducible?
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by A. E. Guterman and O. V. Markova.*

**Answer.** a) yes, b) no, c) no.

**Solution.** Such a subspace cannot have dimension $$8$$: that is the dimension of the strictly larger space of all matrices with trace $$0$$.

Dimension $$3$$ is attained on the space $$\mathcal{T} = \langle E_{1,2}, E_{1,3}, E_{2,3} \rangle$$.

We prove that the maximum dimension of a subspace $$V$$ of complex nilpotent $$3 \times 3$$ matrices is $$3$$.

1. If a matrix $$A$$ is nilpotent, then its trace is $$0$$.
2. $$\operatorname{tr}(AB) = \operatorname{tr}(BA)$$.
3. If the matrices $$A, B$$, and $$A + B$$ are nilpotent, then $$\operatorname{tr}(AB) = 0$$.
   Indeed, $$AB + BA = (A + B)^2 - A^2 - B^2$$, whence $$2\operatorname{tr}(AB) = \operatorname{tr}((A + B)^2) - \operatorname{tr}(A^2) - \operatorname{tr}(B^2) = 0$$ and $$\operatorname{tr}(AB) = 0$$.
4. There exists a decomposition $$V = V_1 \oplus V_2$$, where $$V_1 = V \cap \mathcal{T}$$.
5. $$\operatorname{tr}(AB)$$ is a non-degenerate symmetric bilinear form ($$\operatorname{tr}(AE_{i,j}) = a_{j,i}$$) on $$M_3(\mathbb{C})$$.
6. For any subspace $$\mathcal{L} \subseteq M_3(\mathbb{C})$$, define
   $$
   \mathcal{L}^\perp = \{A \in M_3(\mathbb{C}) : \operatorname{tr}(AB) = 0 \; \forall B \in \mathcal{L}\}.
   $$
   Then $$\dim \mathcal{L} + \dim \mathcal{L}^\perp = \dim M_3(\mathbb{C}) = 9$$.
7. A direct computation (from 5) gives $$\mathcal{T}^\perp = \langle E_{1,1}, E_{1,2}, E_{1,3}, E_{2,2}, E_{2,3}, E_{3,3} \rangle$$.
8. $$V_2 \cap \mathcal{T}^\perp = \{0\}$$.
9. For any matrices $$A \in V_1, B \in V_2, C \in \mathcal{T}^\perp$$ we have $$\operatorname{tr}(AB) = 0$$ by item 3 and $$\operatorname{tr}(AC) = 0$$ since $$V_1 \subseteq \mathcal{T}$$ (the original PDF has a minor typo writing $$V_2 \subseteq \mathcal{T}$$), whence $$B + C \in V_1^\perp$$ and by arbitrariness of their choice, $$V_2 \oplus \mathcal{T}^\perp \subseteq V_1^\perp$$.
10. Then $$\dim V_2 + 6 = \dim V_2 + \dim \mathcal{T}^\perp \leqslant \dim V_1^\perp = 9 - \dim V_1$$, whence $$\dim V = \dim V_1 + \dim V_2 \leqslant 9 - 6 = 3$$.

In the general case the dimension of $$V$$ is bounded by $$\frac{n(n-1)}{2}$$, where $$n$$ is the order of the matrices. For fields of characteristic different from $$2$$, the proof is identical, and the general case can be found in [Ben Mathes, Matjaž Omladic, Heydar Radjavi, *Linear spaces of nilpotent matrices*, Linear Algebra Appl., 1991, V. 149, P. 215–225].
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by V. A. Bragin.*

**Solution.** Let $$b_1, b_2, \ldots, b_{n^2}$$ be the entries of the matrix. Observe that the subring $$R$$ generated by them consists of all possible polynomials in these entries. However, there are only $$2^{n^2}$$ distinct monomials (each variable has exponent $$0$$ or $$1$$), and the coefficient of each monomial is either $$0$$ or $$1$$. Therefore there are only finitely many polynomials in total: $$d = \lvert R \rvert < 2^{2^{n^2}}$$.

Clearly the entries of all powers of $$M$$ lie in $$R$$, so among the powers of $$M$$ there are at most $$d^{n^2}$$ distinct matrices. Hence $$M^k = M^l$$ for some $$k > l$$. Since $$M$$ is invertible, $$M^{k-l} = E$$.

**Exercise.** Show that the commutativity hypothesis can be omitted, as it follows automatically from the remaining conditions.
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by A. A. Klyachko[^3].*

**Solution.** The proof below is due to P. R. Solis[^4].

Suppose an automorphism $$f$$ of a group $$G$$ sends more than three-quarters of its elements to their inverses. Let $$H = \{x \in G \mid f(x) = x^{-1}\}$$. Then $$\lvert H \rvert > \frac{3}{4}\lvert G \rvert$$ and hence $$\lvert H \cap hH \rvert > \frac{1}{2}\lvert G \rvert$$ for every $$h \in H$$. Now the inclusions $$h, x, hx \in H$$ mean that

$$
f(hx) = f(h)f(x) = h^{-1} x^{-1}, \qquad \text{and on the other hand, } f(hx) = (hx)^{-1} = x^{-1} h^{-1},
$$

so every element $$h \in H$$ commutes with more than half of the elements of $$G$$, and therefore with all elements of $$G$$ by Lagrange’s theorem (since the centralizer of $$h$$ is a subgroup). It remains to note that the subgroup generated by $$H$$ coincides with the whole group $$G$$, again by Lagrange’s theorem. Thus all elements of $$G$$ commute with one another, as required.

**Exercise.** Show that there are infinitely many non-abelian groups possessing an automorphism that sends exactly three-quarters of the elements to their inverses, and that all such groups are solvable.

[^3]: Encountered this question on Mathoverflow ([http://mathoverflow.net/questions/38](http://mathoverflow.net/questions/38)), though the fact has been known for a long time; see G. A. Miller’s 1929 paper [Proc. NAS 15:369–372].
[^4]: [http://mathoverflow.net/questions/48](http://mathoverflow.net/questions/48)
</details>

<p class="mp-credit">Source: «Седьмая студенческая олимпиада по алгебре, 6 декабря 2012 года» and «Решения задач седьмой олимпиады по алгебре», page of the Department of Higher Algebra: <a href="http://halgebra.math.msu.su/Olympiad/">http://halgebra.math.msu.su/Olympiad/</a>. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

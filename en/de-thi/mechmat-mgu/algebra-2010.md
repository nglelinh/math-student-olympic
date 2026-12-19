---
layout: page
title: "5th Student Algebra Olympiad, Mechmat MGU, 3 December 2010"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2010/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2010</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems
      <br><span lang="ru">Пятая студенческая олимпиада по алгебре, мехмат МГУ, 3 декабря 2010 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The department’s solutions file (“Решения задач пятой олимпиады”, 5 pages) contains the statements and full official solutions of all 8 problems (Problem 8 has two solutions), together with exercises, remarks, and footnotes.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** The centralizer of a permutation is the set of permutations that commute with it. What is the smallest number of elements that the centralizer of a permutation in the group $$\mathbf{S}_n$$ can have?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Can a subring of the field of complex numbers (not necessarily containing the identity) have more than two automorphisms preserving the modulus?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Prove that the binomial coefficients $$C_2^2, C_3^2, C_4^2, C_5^2, C_6^2, \ldots$$ give all possible remainders upon division by $$n$$ if and only if $$n$$ is a power of two.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** In the additive group of polynomials in one variable with rational coefficients of degree at most five that take integer values at integer points, there is a remarkable subgroup consisting of polynomials with integer coefficients. Find its index.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Elements of the field $$\mathbb{Z}_3$$ are placed in a $$2010 \times 2010$$ table. It is known that the difference of any two columns is a column containing equal numbers of the elements $$0, 1$$, and $$2$$. Prove that the difference of any two rows is a row containing equal numbers of the elements $$0, 1$$, and $$2$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Find all bilinear forms on the space $$\mathbb{R}^n$$ such that the characteristic polynomial of their matrix does not depend on the choice of basis of $$\mathbb{R}^n$$ in which this matrix is written.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Call an element of a group *resilient* (or *stable*) if it remains fixed under the action of all automorphisms. Describe all finite groups in which at least half of the elements are resilient.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Call an associative ring with identity an *anti-division ring* (*antitelo*) if it contains no non-identity invertible elements. Prove the following “anti-Wedderburn theorem”: every finite anti-division ring is commutative.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by I. V. Arzhantsev.*

**Answer.** $$n$$ for $$n = 1, 2$$ and $$n - 1$$ for $$n \geqslant 3$$.

**Solution.** Decompose a permutation $$\sigma$$ in $$\mathbf{S}_n$$ into a product of disjoint cycles. Let $$m$$ be the number of $$\sigma$$-fixed elements of $$\{1, \ldots, n\}$$, and let $$n_1, \ldots, n_k$$ be the lengths of the disjoint cycles $$\sigma_1, \ldots, \sigma_k$$ of length $$\geqslant 2$$. Then $$m + n_1 + \ldots + n_k = n$$ and $$\sigma$$ commutes with every permutation of the form $$\sigma_0 \sigma_1^{s_1} \ldots \sigma_k^{s_k}$$, where $$\sigma_0 \in S_m$$ is an arbitrary permutation of the $$\sigma$$-fixed elements. Hence the centralizer of $$\sigma$$ contains at least $$m! n_1 \ldots n_k$$ permutations.

*Case 1.* $$m \geqslant 2$$. Then $$m! n_1 \ldots n_k \geqslant (1 + (m - 1))(1 + (n_1 - 1)) \ldots (1 + (n_k - 1))$$. The latter product equals the sum of $$2^{k+1}$$ terms, each at least $$1$$. Hence the entire product is at least

$$
(m - 1) + (n_1 - 1) + \ldots + (n_k - 1) + 2^{k+1} - (k + 1) = n + 2^{k+1} - 2(k + 1).
$$

Note that $$2^{k+1} \geqslant 2(k + 1)$$, so the centralizer of $$\sigma$$ contains at least $$n$$ elements.

*Case 2.* $$m = 0$$. Just as in Case 1, one proves that $$n_1 \ldots n_k \geqslant n_1 + \ldots + n_k = n$$.

*Case 3.* $$m = 1$$. Here $$n_1 \ldots n_k \geqslant n_1 + \ldots + n_k = n - 1$$.

Thus the centralizer of $$\sigma$$ contains at least $$n - 1$$ elements. Let $$n \geqslant 3$$. Set $$\sigma = (12\ldots n-1)$$. If $$\tau\sigma = \sigma\tau$$, then $$\sigma(\tau(n)) = \tau(n)$$, whence $$\tau(n) = n$$. Finally, if $$\tau(1) = s$$ with $$s < n$$, then $$\tau(2) = \sigma(s)$$, and so on, whence $$\tau = \sigma^s$$ for $$0 \leqslant s \leqslant n - 1$$. This proves that the centralizer of $$\sigma$$ contains exactly $$n - 1$$ elements.

**Exercise.** Solve the analogous problem for the alternating group.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by A. A. Klyachko and A. A. Nechaev.*

**Answer.** No.

**Solution.** The problem easily reduces to the case where the ring contains the identity (and is even a field). Indeed, an automorphism $$\varphi$$ of a ring $$R \subseteq \mathbb{C}$$ naturally extends to an automorphism $$f$$ of its field of fractions $$F = \{\frac{a}{b} \mid a \in R,\, b \in R \setminus \{0\}\} \subseteq \mathbb{C}$$ by the formula $$f\!\left(\frac{a}{b}\right) = \frac{\varphi(a)}{\varphi(b)}$$. Moreover, the automorphism $$f$$ of $$F$$ also preserves the modulus.

Since the identity is mapped to the identity under any automorphism, we have the equalities $$\lvert f(x) \rvert = \lvert x \rvert$$ and $$\lvert f(x) - 1 \rvert = \lvert f(x - 1) \rvert = \lvert x - 1 \rvert$$ for every $$x \in F$$. This system of equations (in $$f(x)$$) has only two solutions: $$f(x) = x$$ and $$f(x) = \overline{x}$$.

It remains to show that if $$f(x_0) = x_0$$ for some non-real $$x_0 \in F$$, then $$f(x) = x$$ for all $$x \in F$$. Suppose the contrary: $$f(x_0) = x_0$$ and $$f(x_1) = \overline{x_1}$$ for some non-real numbers $$x_0, x_1 \in F$$. Then $$\lvert x_0 - x_1 \rvert = \lvert f(x_0 - x_1) \rvert = \lvert x_0 - \overline{x_1} \rvert$$, which is impossible for non-real numbers $$x_0$$ and $$x_1$$.

**Exercise 1.** Show that the field of complex numbers has infinitely many automorphisms[^1], but only two of them

- are continuous[^2];
- map real numbers to real numbers[^2];
- commute with complex conjugation[^2].

**Exercise 2.** Show that the field of real numbers, the field of rational numbers, and all prime fields (residue fields modulo primes) have no non-identity automorphisms.

**Exercise 3.** Show that the automorphism group of every finite field $$F$$ is cyclic and generated by the *Frobenius automorphism*: $$x \mapsto x^{\operatorname{char} F}$$.

**Exercise 4.** Can a subring of the field of complex numbers that is invariant under complex conjugation have more than two automorphisms commuting with conjugation?

[^1]: This is a hard problem; it requires the axiom of choice and familiarity with the notion of a transcendence basis.
[^2]: And this is an easy problem.
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by V. T. Markov.*

**Solution.** Suppose $$n = 2^m$$. It suffices to prove that the numbers $$\frac{i(i+1)}{2}$$ give pairwise distinct remainders modulo $$n$$ for $$0 \leqslant i \leqslant n - 1$$, or that the difference

$$
\frac{i(i+1)}{2} - \frac{j(j+1)}{2} = \frac{(i - j)(i + j + 1)}{2} \quad \text{for } 0 \leqslant j < i < n
$$

is not divisible by $$n$$. Observe that of the two numbers $$i - j$$ and $$i + j + 1$$, exactly one is even, and after dividing by $$2$$ it becomes smaller than $$n$$.

Now suppose $$n$$ is divisible by an odd prime $$p$$. If all remainders modulo $$n$$ appear in our sequence, then the same holds modulo $$p$$, so we may assume $$n = p$$. Division by $$2$$ is multiplication by an invertible element modulo $$p$$, so we may ignore it. Then nonzero remainders can only come from the terms $$1 \times 2,\, 2 \times 3,\, \ldots,\, (p - 2) \times (p - 1)$$ (after which the sequence repeats periodically), and there are only $$p - 2$$ of them.

**Exercise.** For which natural numbers $$n$$ do the binomial coefficients $$C_3^3, C_4^3, C_5^3, C_6^3, C_7^3, \ldots$$ give all possible remainders upon division by $$n$$?
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by A. A. Klyachko[^3].*

**Answer.** $$5! \cdot 4! \cdot 3! \cdot 2! = 34560$$.

**Solution.** How are polynomials that take integer values at integer points structured? Note that the denominators of the coefficients of every such polynomial divide the factorial of its degree. This follows from Lagrange’s interpolation formula. For example, for a polynomial $$f$$ of degree at most five, we have:

$$
f(x) = f(0)\frac{(x-1)(x-2)(x-3)(x-4)(x-5)}{(0-1)(0-2)(0-3)(0-4)(0-5)} + \cdots + f(5)\frac{(x-0)(x-1)(x-2)(x-3)(x-4)}{(5-0)(5-1)(5-2)(5-3)(5-4)}.
$$

On the other hand, the binomial coefficients

$$
1,\; x,\; \frac{x(x-1)}{2},\; \frac{x(x-1)(x-2)}{3!},\; \frac{x(x-1)(x-2)(x-3)}{4!},\; \frac{x(x-1)(x-2)(x-3)(x-4)}{5!}
$$

are examples of polynomials of degree $$k$$ taking integer values at integer points, with leading coefficient $$\frac{1}{k!}$$. From this it follows that

> *every polynomial of degree at most $$n$$ taking integer values at integer points is uniquely represented as an integer linear combination of the binomial coefficients $$C_x^0, C_x^1, \ldots, C_x^n$$.*

This is proved by an obvious induction on the degree. Just as obviously,

> *every polynomial of degree at most $$n$$ with integer coefficients is uniquely represented as an integer linear combination of the polynomials $$0!C_x^0, 1!C_x^1, \ldots, n!C_x^n$$.*

Thus we have found compatible bases for the free abelian group of interest and its subgroup. Hence the index is the product of factorials $$0!\cdot 1!\cdot \cdots \cdot n!$$, and the corresponding quotient group is the direct sum of cyclic groups $$\mathbb{Z}_2 \oplus \mathbb{Z}_6 \oplus \cdots \oplus \mathbb{Z}_{n!}$$.

**Exercise 1.** Solve the analogous problem for polynomials in two variables.

**Exercise 2.** Is it true that a polynomial in one variable of degree at most one hundred that takes integer values at the points $$0, 1, \ldots, 100$$ takes integer values at all integer points?

[^3]: We borrowed this problem from the book [Klyachko Aleksandr A. *Teoriya Galua: Uch. posobie*. — Kuibyshev: KGU, 1982].
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Author unknown. The problem was proposed at the Mechmat MGU Olympiad in 1980.*

**Solution.** To the matrix $$A = (a_{ij})$$ over $$\mathbb{Z}_3$$, associate the complex matrix $$B$$ with entries $$b_{ij} = \varepsilon^{a_{ij}}$$, where $$\varepsilon$$ is a primitive cube root of unity; that is, replace zeros by $$1$$, ones by $$\frac{-1 + \sqrt{3}i}{2}$$, and twos by $$\frac{-1 - \sqrt{3}i}{2}$$. In the matrix $$B$$, any two columns are orthogonal in the Hermitian sense, i.e., the matrix $$\frac{1}{\sqrt{2010}} B$$ is unitary. Consequently, any two of its rows are orthogonal as well: for any two rows $$(x_1, \ldots, x_{2010})$$ and $$(y_1, \ldots, y_{2010})$$ of $$B$$, we have $$x_1 \overline{y_1} + \cdots + x_{2010} \overline{y_{2010}} = 0$$. Since each term in this sum is one of the cube roots of unity, the sum can be zero only if each root occurs in the sum the same number of times. In other words, the difference of any two rows of $$A$$ contains equal numbers of zeros, ones, and twos, as required.

**Exercise.** For which residue rings $$\mathbb{Z}_n$$ does the analogous statement hold? For which finite fields does the analogous statement hold?
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by V. V. Batyrev.*

**Answer.** Only the zero form.

**Solution.** Let $$b(\cdot, \cdot)$$ be the given bilinear form and $$B = (b_{ij})$$ its matrix in a basis $$e_1, \ldots, e_n$$. Then the characteristic polynomial

$$
\det(B - tE) = (-1)^n t^n + a_1 t^{n-1} + \ldots + a_n
$$

in the basis $$\lambda e_1, \ldots, \lambda e_n$$, where $$\lambda \in \mathbb{R} \setminus \{0\}$$, takes the form

$$
(-1)^n t^n + \lambda^2 a_1 t^{n-1} + \ldots + \lambda^{2n} a_n.
$$

Since these polynomials coincide for all nonzero values of $$\lambda$$, we conclude that $$a_1 = \ldots = a_n = 0$$. In particular, the trace of the matrix $$B$$ is zero. Any nonzero vector $$v \in \mathbb{R}^n$$ can be extended to a basis $$v_1 = v, v_2, \ldots, v_n$$ of $$\mathbb{R}^n$$. Replacing $$v$$ by $$\lambda v$$ and setting the trace of the corresponding matrix equal to zero, we obtain

$$
\lambda^2 b(v, v) + b(v_2, v_2) + \ldots + b(v_n, v_n) = 0.
$$

Thus $$b(v, v) = 0$$ and the form $$b(\cdot, \cdot)$$ is skew-symmetric. If

$$
a = b(v_1, v_2) \neq 0,
$$

then the restriction of $$b$$ to the subspace $$U = \langle v_1, v_2 \rangle$$ is non-degenerate, so $$\mathbb{R}^n = U \oplus U^\perp$$. This decomposition gives a factorization of the characteristic polynomial of $$B$$ into $$f_1(t) f_2(t)$$, where $$f_1(t) = t^2 + a^2$$. If we replace $$v_1$$ by $$\lambda v_1$$ while keeping the other basis vectors unchanged, the first factor becomes $$t^2 + \lambda^2 a$$, whence $$a = 0$$, a contradiction. Therefore $$b(\cdot, \cdot)$$ is the zero form.

**Remark.** The above proof works over any field containing more than three elements and having characteristic different from two.

**Exercise.** Solve the analogous problem over the field of three elements.
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by A. A. Klyachko.*

**Answer.** Cyclic groups of orders one, two, and four.

**Solution.** Observe that all resilient elements are central, since they must remain fixed under conjugation by every element of the group. Hence the center of our group has index at most two. But the quotient group by the center, as is well known, cannot be cyclic, and therefore cannot have order two. Thus the center coincides with the whole group, i.e., the group is abelian.

Since in an abelian group (written additively) the map $$x \mapsto -x$$ is an automorphism, every nonzero resilient element must have order two. This means that the group has a subgroup of index at most two isomorphic to $$\mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$, so the group itself is isomorphic either to $$\mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$ or to $$\mathbb{Z}_4 \oplus \mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$. It is easy to see that in $$\mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$ (with more than one summand) there are no nonzero resilient elements (since, for example, an element with nonzero second coordinate is moved by the automorphism $$(x, y, z, t, \ldots) \mapsto (x + y, y, z, t, \ldots)$$); and in $$\mathbb{Z}_4 \oplus \mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$ there is a unique nonzero resilient element: $$(2, 0, 0, \ldots, 0)$$ (prove it!). Everything follows from this.

**Exercise.** In which groups are at least one-third of the elements resilient?
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by A. A. Klyachko.*

**Solution 1.** Observe that since $$-1$$ is always an invertible element of a ring, we have $$-1 = 1$$.

In the ring $$R$$ there are no nonzero nilpotent elements, because if $$r^n = 0$$ then $$1 + r$$ is invertible (prove this).

Consider an arbitrary element $$a \in R$$ and the multiplicative subsemigroup $$G$$ generated by it (i.e., all elements of the form $$a^k$$, $$k \in \mathbb{N}$$). Note that the map $$x \mapsto x^2$$ on $$G$$ is injective: from $$x^2 = y^2$$ it follows (given $$1 + 1 = 0$$) that $$0 = x^2 - y^2 = (x - y)(x + y) = (x - y)^2$$. Since $$R$$ has no nonzero nilpotent elements, $$x = y$$. Thus squaring is a permutation of the (finite) semigroup $$G$$. Clearly this implies the existence of a nonzero natural number $$m$$ such that $$a^{2^m} = a$$.

Denote $$a^{2^m - 1}$$ by $$e$$. Observe that $$e \in R$$ is an idempotent (i.e., $$e^2 = e$$), since

$$
e^2 = (a^{2^m - 1})^2 = a^{2^{m+1} - 2} = a^{2^m} a^{2^m - 2} = a \cdot a^{2^m - 2} = a^{2^m - 1} = e.
$$

Moreover, it is easy to see that $$ae = a$$.

Suppose $$m > 1$$. Consider the elements $$b = a + (1 - e)$$ and $$c = a^{2^m - 2} + (1 - e)$$ of $$R$$. Multiply them:

$$
bc = a^{2^m - 1} + a(1 - e) + (1 - e)a^{2^m - 2} + (1 - e)^2 = e + ae(1 - e) + (1 - e)e \cdot a^{2^m - 2} + (1 - e) = e + (1 - e) = 1.
$$

Thus $$b$$ is invertible, so $$b = 1 = e + (1 - e)$$. Hence $$a = e$$. If $$m = 1$$, then $$a = e$$ by definition. Therefore every element of the ring is an idempotent.

Now consider any two elements $$x$$ and $$y$$ of $$R$$:

$$
x + y = (x + y)^2 = x^2 + xy + yx + y^2 = x + y + xy + yx.
$$

Thus $$xy + yx = 0$$, which is equivalent to $$xy = yx$$ since $$-1 = 1$$.

**Solution 2.** Minus one is always invertible, so in an anti-division ring $$-1 = 1$$; hence every anti-division ring $$A$$ has characteristic two and is therefore an algebra over $$\mathbb{Z}_2$$.

Consider an arbitrary element $$a \in A \setminus \{0, 1\}$$. The minimal polynomial $$f \in \mathbb{Z}_2[x]$$ of this element (i.e., the nonzero polynomial over $$\mathbb{Z}_2$$ of least degree annihilating $$a$$) is divisible by $$x$$ (otherwise the equality $$0 = f(a) = 1 + a(\ldots)$$ would show that $$a$$ is invertible). For the same reason $$f$$ must be divisible by $$x + 1$$ (otherwise $$a + 1$$ would be a non-identity invertible element). Thus $$f(x) = (x^2 + x)g(x)$$. Moreover, $$g(x)$$ is not divisible by $$x$$, since otherwise the element $$1 + (a + 1)g(a)$$ would be a non-identity invertible element: $$(1 + (a + 1)g(a))^2 = 1 + ((a + 1)g(a))^2 = 1 + f(a)(\ldots) = 1$$. For the same reason $$g$$ is not divisible by $$x + 1$$.

Observe now that the polynomial $$h(x) = (x^2 + x) + g(x)$$ is coprime to $$f(x)$$, since it is divisible neither by $$x$$, nor by $$x + 1$$, nor by any divisor of $$g$$. This means that $$1 = u(x)h(x) + v(x)f(x)$$ for some polynomials $$u$$ and $$v$$. Substituting $$x = a$$ yields the invertibility of $$h(a)$$. Since $$A$$ is an anti-division ring, $$h(a) = 1$$. Therefore the degree of $$h(x) + 1 = (x^2 + x) + g(x) + 1$$ is not less than the degree of $$f(x) = (x^2 + x)g(x)$$ (by minimality of $$f$$). Consequently $$g = 1$$ and $$a^2 = a$$ for all $$a \in A$$.

In particular, for any $$a, b \in A$$ we have $$a + b = (a + b)^2 = a^2 + ab + ba + b^2 = a + ab + ba + b$$, i.e., $$ab = ba$$, as required.

**Exercise 1.** Where in this solution was the finiteness of the anti-division ring used?

**Exercise 2.** The actual *Wedderburn theorem* states that *every finite division ring* (i.e., an associative ring with identity in which every nonzero element is invertible) *is commutative*. Try to prove this much harder theorem (which is still quite accessible to second-year students), or read a proof in a book.

**Exercise 3.** Give examples of non-commutative (infinite) division rings and anti-division rings.

**Exercise 4.** Show that for a finite-dimensional algebra $$A$$ with identity over a field $$F$$, the following conditions are equivalent:

1. $$A$$ is a division ring;
2. $$A$$ has no zero divisors;
3. the minimal polynomial (over $$F$$) of every element is irreducible (over $$F$$);

and the following conditions are also equivalent:

1'. the algebra $$A$$ is isomorphic to a direct sum of division rings;
2'. $$A$$ has no nonzero nilpotent elements;
3'. the minimal polynomial (over $$F$$) of every element is square-free, i.e., not divisible by the square of any non-constant polynomial (over $$F$$).

**Exercise 5.** Prove that every finite semigroup contains an idempotent (i.e., an element equal to its own square).
</details>

<p class="mp-credit">Source: «Пятая олимпиада (3 декабря 2010 года)» and «Решения задач пятой олимпиады», 5th Student Algebra Olympiad, 3 декабря 2010 года, page of the Department of Higher Algebra: <a href="http://halgebra.math.msu.su/Olympiad/">http://halgebra.math.msu.su/Olympiad/</a>. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

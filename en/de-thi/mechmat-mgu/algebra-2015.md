---
layout: page
title: "10th Student Algebra Olympiad at Mechmat MGU, 11 December 2015"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2015/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2015</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems
      <br><span lang="ru">Десятая студенческая олимпиада по алгебре на мехмате МГУ, 11 декабря 2015 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The department’s official solutions file (2 pages) lists the proposer for all 8 problems and provides full solutions for **Problem 1** (with a remark) and **Problem 6** (with an exercise); for problems **2, 3, 4, 5, 7, and 8**, the original file only states “Решение скоро появится.” (*The solution will appear soon.*).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Find in $$S_{n+2}$$ for $$n \geqslant 2$$ a subgroup isomorphic to $$S_n$$ that has no fixed points (that is, no $$i$$ such that $$g(i) = i$$ for all $$g$$ in this subgroup).
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Find all matrices whose rank is equal to the number of nonzero minors.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Show that if all natural powers (that is, $$A, A^2, A^3, \ldots$$) of a complex matrix $$A$$ have the same trace, then this trace is an integer.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Is it true that if a permutation is both the square of some permutation and the cube of some permutation, then it is the sixth power of some permutation?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Over which finite fields can one choose in the affine plane a subset that intersects every line in exactly:

a) one point?

b) two points?
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Show that in an associative ring with unity, every idempotent (that is, an element equal to its own square) that commutes with all invertible elements commutes with all elements whatsoever.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Let us call a not necessarily associative and not necessarily commutative ring with unity a *fieldlet* (*polyushko*) if all its nonzero elements are invertible. Show that the number of elements in a finite fieldlet is necessarily a prime power, and that a fieldlet of twenty-five elements is a field.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Let us call an element of a group *prime* if it cannot be factored into a product of two non-identity commuting elements. Show that if a finite group contains prime elements, then:

a) its order is twice an odd number;

b) every element factors into a product of several prime elements.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by G. A. Pogudin.*

**Solution.** Let us construct an embedding $$\varphi \colon S_n \to S_{n+2}$$ as follows:

$$
\varphi(\sigma) = \begin{cases} \sigma, & \text{if } \sigma \text{ is an even permutation,} \\ \sigma \circ (n+1\;\;n+2), & \text{otherwise.} \end{cases}
$$

From the properties of the sign of a permutation, it follows that $$\varphi$$ is a homomorphism. Then the image $$\varphi(S_n)$$ is a subgroup isomorphic to $$S_n$$. On the first $$n$$ elements it acts as $$S_n$$, so it has no fixed points there. Moreover, since for $$n \geqslant 2$$ there is at least one odd permutation in $$S_n$$, it does not fix $$n+1$$ and $$n+2$$.

**Remark.** An interesting question is for which $$n$$ one can find in $$S_{n+1}$$ a subgroup isomorphic to $$S_n$$ with no fixed points.

In the case $$n = 5$$ this can be done thanks to the existence of an outer automorphism of $$S_6$$ (that is, an automorphism that is not a conjugation). Denote it by $$f$$, and let $$G \subset S_6$$ denote a subgroup isomorphic to $$S_5$$ acting on the subset $$\{1, \ldots, 5\}$$. If $$f(G)$$ has a fixed point $$i$$, consider $$\tau = (i\;\;6)$$. Then $$6$$ is a fixed point of the group $$\tau f(G) \tau^{-1}$$, that is, $$G = \tau f(G) \tau^{-1}$$. Thus the composition of the action of $$f$$ and conjugation by $$\tau$$ is an automorphism of $$S_5$$. Since $$S_5$$ has no outer automorphisms, it follows that under this automorphism transpositions map to transpositions, so $$f$$ also sends transpositions to transpositions, which is false for an outer automorphism. Therefore, the group $$f(G)$$ is as required. The answer for the remaining values of $$n$$ is unknown to us.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by E. B. Vinberg.*

**Solution.** The solution will appear soon. *(Original: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by A. A. Klyachko.*

**Solution.** The solution will appear soon. *(Original: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by A. A. Klyachko.*

**Solution.** The solution will appear soon. *(Original: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by A. A. Klyachko.*

**Solution.** The solution will appear soon. *(Original: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by A. S. Atkarskaya.*

**Solution.** Let $$R$$ be an associative ring with unity, and $$e = e^2$$ the idempotent from the problem statement. Then for any $$r \in R$$, the element $$1 + er(1-e)$$ is invertible. It is easy to see that the element $$1 - er(1-e)$$ is its inverse. Consequently, by hypothesis, $$e\bigl(1 + er(1-e)\bigr) = \bigl(1 + er(1-e)\bigr)e$$, whence $$er(1-e) = 0$$. Carrying out the analogous reasoning for the element $$1 + (1-e)re$$, we obtain $$(1-e)re = 0$$. For any $$r \in R$$ we have the equalities

$$
r = \bigl((1-e)+e\bigr)r\bigl((1-e)+e\bigr) = (1-e)re + er(1-e) + ere + (1-e)r(1-e).
$$

By what has been proved, it follows that $$r = ere + (1-e)r(1-e)$$. It is easy to see that for an element of this form the equality $$re = er$$ holds. Therefore, $$e$$ lies in the center of the ring $$R$$.

**Exercise.** Show that in an associative ring with unity, an idempotent that commutes with all nilpotent elements lies in the center of the ring.
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by A. A. Klyachko.*

**Solution.** The solution will appear soon. *(Original: «Решение скоро появится.»)*
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by A. A. Klyachko.*

**Solution.** The solution will appear soon. *(Original: «Решение скоро появится.»)*
</details>

<p class="mp-credit">Source: «Десятая студенческая олимпиада по алгебре на мехмате МГУ», 11 декабря 2015 года, problems and solutions file, page of the Department of Higher Algebra: <a href="http://halgebra.math.msu.ru/Olympiad/">http://halgebra.math.msu.ru/Olympiad/</a>. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

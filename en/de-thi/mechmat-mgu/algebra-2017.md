---
layout: page
title: "12th Student Algebra Olympiad at Mechmat MGU, 8 December 2017"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2017/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2017</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems, with solutions
      <br><span lang="ru">Двенадцатая студенческая олимпиада по алгебре на мехмате МГУ, 8 декабря 2017 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The solutions file repeats the statement of each problem, names the proposer, and then gives the solution.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Is it true that every complex $$100 \times 100$$ matrix can be written as a product of an upper triangular matrix and a lower triangular matrix?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Prove that if an associative ring with identity has exactly 2017 zero divisors, then the element $$2$$ (the sum of two ones) is either one of them or equal to zero. Give an example of such a ring. (Zero itself is not counted as a zero divisor.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** At the entrance to a cave with treasures there is a combination lock: 25 buttons, 5 buttons in each row (a “button matrix” $$5 \times 5$$). The buttons glow either red or green, and pressing a button changes the colour of this button and the colours of all buttons in the same column and the same row. The lock opens only when all buttons glow green.

Is it true that if the lock can be opened for a given initial combination of red and green buttons, then it can be opened with fewer than twenty-four presses? And with fewer than twenty?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Prove that the number $$1^{2017} + 2^{2017} + \ldots + 2016^{2017}$$ is divisible by $$2017^2$$. Is it divisible by $$2017^3$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** How many numbers $$n \in \mathbb{N}$$ are there such that in $$\mathbf{GL}_n(\mathbb{Q})$$ all non-identity solutions of the equation $$X^{2017} = E$$ are similar? ($$E$$ is the identity matrix.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Show that if the map $$x \mapsto x^3$$ is an automorphism of a group, then the group is abelian. Is the analogous statement true for the map $$x \mapsto x^{-3}$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Find the smallest order of a group $$G$$ such that

a) $$G' \ne \{1\}$$;

b) $$G'' \ne \{1\}$$;

c) $$G''' \ne \{1\}$$;

d) $$G''\cdots' \ne \{1\}$$ (the commutator subgroup taken 82 times).

(The symbol $$X'$$ denotes the commutator subgroup of the group $$X$$.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Show that in a finite group in which any two commuting elements of order 2017 are conjugate, all elements of order 2017 are conjugate.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/mechmat-mgu/figures/alg2017-bai3-ma-tran-nut-en.svg' | relative_url }}" alt="Problem 3 — the 5 × 5 button matrix; pressing a button changes it and the buttons in its row and column">
  <figcaption>Supplemental figure: the $5 \times 5$ button matrix; the pressed button (bold outline) and the buttons in its row and column change colour (not in the original source).</figcaption>
</figure>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by A. A. Klyachko.*

**Solution.** In the product of an upper triangular and a lower triangular matrix, the lower right entry is the product of the corresponding entries of the factors. Therefore a degenerate matrix $$A$$ with $$a_{100,100} = 0$$ cannot be written as such a product.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by A. N. Vasilyev.*

**Solution.** If $$x$$ is a zero divisor, then $$-x$$ is also a zero divisor. So the zero divisors split into pairs of opposite elements, but their number is odd, hence some zero divisor equals its own negative, that is, $$x = -x$$ for some zero divisor $$x$$. Therefore $$2x = 0$$, and two is either zero or a zero divisor.

An example of such a ring is $$\mathbb{Z}_{4034} \simeq \mathbb{Z}_2 \oplus \mathbb{Z}_{2017}$$.


*Exercise.* Is there an example in which $$2 = 0$$?
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by D. D. Kiselev.*

**Solution.** Both questions have an affirmative answer. In scientific language this is about estimating the rank of a $$25 \times 25$$ matrix over the field of two elements, consisting of the effects of pressing the $$j$$-th button on the $$i$$-th button.

But there is a childishly simple solution (told by a student). Clearly the presses commute and no button needs to be pressed twice. Let $$k$$ be the minimal required number of presses. Here is an alternative way of opening the lock:

- first press the remaining $$25 - k$$ buttons; then all buttons become red (since pressing all twenty-five buttons inverts the colours of all buttons);
- now press the five buttons of the first row. This also inverts the colours of all buttons, so the matrix becomes green.

We obtain the inequality $$k \leqslant 25 - k + 5$$. Hence $$k \leqslant 15$$.


*Exercise.* Compute the rank of this $$25 \times 25$$ matrix anyway.
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by D. D. Kiselev.*

**Solution.** It is not divisible by the cube. Let $$p = 2017$$. We compute everything in $$\mathbb{Z}_{p^3}$$:

$$
\sum_{x=1}^{p-1} x^p = \sum_{x=1}^{(p-1)/2} \left(x^p + (p - x)^p\right) = \sum_{x=1}^{(p-1)/2} p^2 x^{p-1} = \sum_{x=1}^{(p-1)/2} p^2 = p^2 (p - 1)/2.
$$

The penultimate equality follows from $$x^{p-1} \equiv 1 \pmod p$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Formally the correct answer is $$2 \cdot 2016 - 1 = 4031$$. We suggest not lowering the grade too much for the answer 2016. The point is that for $$n < 2016$$ there are no solutions, and for $$n = 2016, 2017, \ldots, 2 \cdot 2016 - 1$$ the solution is unique up to similarity.

Clearly this operator is semisimple. Its eigenvalues (over $$\mathbb{C}$$) must be $$2017$$-th roots of unity. If there is one non-identity root, then all the other roots (with the same multiplicity) are eigenvalues as well, since $$2017$$ is prime and the cyclotomic polynomial $$\frac{x^{2017} - 1}{x - 1}$$ is irreducible over $$\mathbb{Q}$$. Everything follows from this:

- for large $$n$$ it is possible to make all non-identity roots eigenvalues of large multiplicity, and there is an alternative possibility: make them simple eigenvalues and make one an eigenvalue of large multiplicity;
- for $$n = 2017, \ldots, 2 \cdot 2016 - 1$$ there is no alternative: we must make the non-identity roots simple eigenvalues, and make the remaining $$n - 2016$$ eigenvalues equal to one.


*Exercise.* Give an explicit example of two non-similar solutions of this equation (for large $$n$$).
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by A. A. Klyachko.*\*

**Solution.** Cubing is a homomorphism, hence squaring is an antihomomorphism:

$$
(xy)^3 = x^3 y^3 \Rightarrow (yx)^2 = x^2 y^2.
$$

So raising to the fourth power is an endomorphism (since $$2 \cdot 2 = 4$$). Hence cubing is an antiautomorphism: $$(xy)^4 = x^4 y^4 \Rightarrow (yx)^3 = x^3 y^3$$. Thus cubing is simultaneously an automorphism and an antiautomorphism. This means that the group is abelian.

For raising to the power $$-3$$ the analogous statement is false: take $$Q_8$$ or $$D_4$$.


*Exercise.* Prove that the analogous statement for raising to the $$n$$-th power is true if and only if $$n \in \{-1, 0, 2, 3\}$$.

\* In fact this is proved here: N. F. Trotter, Groups in which raising to a power is an automorphism, Canad. Math. Bull. 8 (1965), 825–827.
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by A. A. Klyachko.*

**Solution.** The answers are: a) 6 ($$S_3$$); b) 24 ($$S_4$$); c) 60 ($$A_5$$); d) 60 ($$A_5$$). It is solved by a simple case check, if one keeps in mind the standard facts (a group of order $$p^2$$ is abelian, and so on), and also the following:

the quotient of a non-abelian finite $$p$$-group by its commutator subgroup cannot be cyclic (prove it!).
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Every element of order 2017 lies in some Sylow 2017-subgroup. All Sylow 2017-subgroups are conjugate. Every Sylow 2017-subgroup has a nontrivial centre (if it is itself nontrivial), and therefore this centre contains an element of order 2017. Everything follows from this.
</details>

<p class="mp-credit">Source: «Двенадцатая студенческая олимпиада по алгебре на мехмате МГУ», 8 декабря 2017 года, problems and solutions, page of the Department of Higher Algebra: halgebra.math.msu.ru/Olympiad/. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

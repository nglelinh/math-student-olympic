---
layout: smo_article
title: "Linear algebra problem contest"
title_ru: "Конкурс задач по линейной алгебре"
authors: "Editorial (problems by E. B. Vinberg)"
issue: 7
year: 2003
pages: "175–176"
article_slug: "mp07-linear-algebra-contest"
lang: en
permalink: /en/tap-chi/matpros/mp07-linear-algebra-contest/
---

## About the contest

Most of these problems were originally posed by **E. B. Vinberg** to students of the Independent University of Moscow (IUM) in spring 1993. Published in *Matematicheskoe Prosveshchenie* (3rd series, issue 7, 2003, pp. 175–176), the contest was open to high school and first-year university students with a submission deadline of 1 May 2003, prioritizing the simplest and most elegant solutions. Source: [MCCME PDF](https://old.mccme.ru/free-books/matpros/articles/%D0%9C%D0%9F-7/mp-07-lin.pdf).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Prove that every five-faced convex cone in three-dimensional Euclidean space can be transformed by a linear transformation so that each edge is perpendicular to the opposite face.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Specify a finite list of triples of subspaces of $$K^n$$ with the following property: for every $$n$$-dimensional vector space $$V$$ over a field $$K$$ and every triple of subspaces $$V_1, V_2, V_3$$ of $$V$$, there exists a linear isomorphism $$V \to K^n$$ mapping $$V_1, V_2, V_3$$ onto the subspaces of one of the listed triples.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Prove that there do not exist more than $$\left\lfloor \frac{n^2}{4} \right\rfloor + 1$$ linearly independent pairwise commuting $$n \times n$$ matrices.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** A function $$f(x, y)$$ of two real variables is a polynomial in $$x$$ for every fixed $$y$$, and a polynomial in $$y$$ for every fixed $$x$$. Prove that $$f$$ is a polynomial in two variables.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$\mathbf{A}$$ be a linear operator on a Hermitian space $$V$$ such that the matrix entries of $$(\exp t\mathbf{A}^*)(\exp t\mathbf{A})$$ are polynomials in the real variable $$t$$. Prove that $$V$$ decomposes as an orthogonal direct sum of $$\mathbf{A}$$-invariant subspaces $$U$$ and $$W$$ such that $$\mathbf{A}\vert_U$$ is nilpotent and $$\mathbf{A}\vert_W$$ is skew-Hermitian.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$\alpha$$ and $$\beta$$ be isometries of $$n$$-dimensional Euclidean space satisfying $$\alpha^3 = \beta^3 = (\alpha\beta)^2 = \mathrm{id}$$. Prove that $$\alpha$$ and $$\beta$$ share a common invariant line. *(Note: the original print omits the equals sign between $$\alpha^3$$ and $$\beta^3$$.)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Call a triple $$(A, B, C)$$ of $$3 \times 3$$ matrices *totally degenerate* if every linear combination of them is singular. Prove that by a transformation of the form
$$(A, B, C) \mapsto (UAV,\, UBV,\, UCV),$$
where $$U$$ and $$V$$ are invertible matrices, any totally degenerate triple can be reduced to one satisfying one of the following conditions *(the original text writes "one of three conditions" and lists four)*:
1. the first column of all three matrices is zero;
2. the bottom-left $$2 \times 2$$ block of all three matrices is zero;
3. the last row of all three matrices is zero;
4. all three matrices are skew-symmetric.
</div>

## Hints and remarks (editorial supplement)

<details markdown="1">
<summary>Hints for Problems 1–7</summary>

1. **Problem 1:** Reformulate via optimization on $$SL_3(\mathbb{R})$$ or projective polarity on $$S^2$$ to align the edge vectors orthogonally to opposite faces.
2. **Problem 2:** Follows from the finiteness of indecomposable representations of the $$D_4$$ quiver (Gabriel's theorem) or the 28-element free modular lattice on three generators.
3. **Problem 3 (Schur's theorem, 1905):** Equality is attained by the commutative algebra spanned by $$I$$ and block matrices $$\begin{pmatrix} 0 & B \\ 0 & 0 \end{pmatrix}$$ with $$B$$ of size $$\lfloor n/2 \rfloor \times \lceil n/2 \rceil$$.
4. **Problem 4 (Carroll–Baire):** Write $$\mathbb{R} = \bigcup_{d=0}^{\infty} A_d$$ where $$A_d = \{y \in \mathbb{R} \colon \deg_x f(\cdot, y) \leq d\}$$. Some $$A_d$$ is uncountable; use Lagrange interpolation on $$d + 1$$ values of $$x$$ and bound the degree in $$y$$.
5. **Problem 5:** Polynomiality of $$\langle e^{t\mathbf{A}} v, e^{t\mathbf{A}} v \rangle$$ forces all eigenvalues of $$\mathbf{A}$$ to have zero real part; splitting off the generalized $$0$$-eigenspace yields a nilpotent part and a skew-Hermitian part.
6. **Problem 6:** The finite group $$G = \langle \alpha, \beta \rangle$$ (a quotient of $$A_4$$) fixes the barycenter of any orbit, reducing the problem to orthogonal representations of $$A_4$$.
7. **Problem 7 (Atkinson–Lloyd / Meshulam):** Cases 1–3 are compression spaces of singular $$3 \times 3$$ matrices, while case 4 is the 3-dimensional space of skew-symmetric $$3 \times 3$$ matrices.

</details>

---
layout: page
title: "6th Student Algebra Olympiad, Mechmat MGU, 2 December 2011"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2011/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2011</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems
      <br><span lang="ru">Шестая студенческая олимпиада по алгебре, мехмат МГУ, 2 декабря 2011 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The department’s solutions file (“Решения задач шестой студенческой олимпиады по алгебре”, 7 pages) contains the statements and full official solutions of all 8 problems (Problems 1 and 8 each have two solutions), together with exercises, remarks, and footnotes.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Show that if all entries of a real square matrix of order greater than two are nonzero, then they can be multiplied by positive numbers so that the matrix becomes singular.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Show that a real $$2011 \times 2011$$ matrix $$A$$ is singular if and only if it can be transformed into $$-A$$ by elementary row operations of the form *adding to one row a multiple of another row*.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Whatever real numbers Zmey Gorynych writes on the black squares of a chessboard, Ivanushka the Fool can fill in the white squares so as to obtain a matrix of rank $$r$$. For which $$r$$ is this possible?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Show that every polynomial in one variable with complex coefficients that maps all roots of unity to roots of unity is a monomial.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Show that a solvable group in which the commutator subgroup splits off as a direct factor is abelian.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$\mathbb{K}$$ be a field of characteristic zero and $$\mathbb{L}_1, \ldots, \mathbb{L}_n$$ a collection of its finite extensions. Prove that $$\mathbb{L}_1 \oplus \ldots \oplus \mathbb{L}_n$$ is generated over $$\mathbb{K}$$ by a single element (i.e., there exists an element $$h$$ of this algebra such that all other elements can be expressed as polynomials in $$h$$ with coefficients in $$\mathbb{K}$$).
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Show that a simple group cannot contain subgroups of two distinct prime indices.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Show that the product of any five complex $$3 \times 3$$ matrices can be expressed as a linear combination of products of fewer than five factors, each equal to one of these five matrices. (The product of zero factors is taken to be the identity matrix.)

Solve the analogous problem for $$2 \times 2$$ matrices. What is the smallest number that can replace five in this case?
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Mechmat Olympiad, 1980.*

**Solution 1.** Consider one column of the matrix. Suppose it contains both positive and negative numbers. Let the sum of the numbers in this column be $$S \neq 0$$. Choose an entry $$x$$ in this column opposite in sign to $$S$$. Then, by multiplying $$x$$ by a suitable positive number, we can make the sum of the numbers in this column equal to zero. Thus, if every column contains numbers of both signs, we can multiply one number in each column by a positive number so that the sum of the rows is zero, which makes the matrix singular.

Suppose $$A$$ is an $$n \times n$$ matrix satisfying the hypotheses whose entries cannot be multiplied by positive numbers to make it singular. Then $$A$$ has a column whose entries all have the same sign. Let $$k$$ be the index of one such column. Consider the matrices $$A_1, \ldots, A_n$$, where $$A_i$$ is obtained from $$A$$ by multiplying the $$i$$-th row by $$-1$$. We show that there exists $$1 \leqslant j \leqslant n$$ such that every column of $$A_j$$ contains entries of both signs. Indeed, suppose that for every $$1 \leqslant i \leqslant n$$, the matrix $$A_i$$ has a column indexed by $$\varphi(i)$$ whose entries all have the same sign. However, since $$n \geqslant 3$$, all numbers $$\varphi(1), \ldots, \varphi(n), k$$ are distinct, which is impossible.

Thus every column of $$A_j$$ contains numbers of both signs. By what was proved above, the entries of $$A_j$$ can be multiplied by positive numbers so that the resulting matrix $$B_j$$ is singular. Multiply the entries of $$A$$ by the same numbers to obtain a matrix $$B$$. Observe that $$B$$ is obtained from $$B_j$$ by multiplying the $$j$$-th row by $$-1$$. Therefore $$B$$ and $$B_j$$ have the same rank, so $$B$$ is singular.

**Solution 2.** In the expansion formula for the determinant of a matrix of order $$n \geqslant 3$$, both positive and negative terms occur (prove it!). Without loss of generality, assume that the determinant of our matrix is positive. Consider the negative term $$S$$ of largest absolute value. Multiply all entries of the matrix appearing in it by $$x$$. Then the new determinant is a polynomial in $$x$$ of degree $$n$$ whose coefficient of $$x^n$$ is precisely $$S$$. For sufficiently large $$x$$ the determinant becomes negative (prove this fact!), while at $$x = 1$$ it is positive. Since a polynomial is a continuous function, it vanishes at some positive $$x$$.

**Exercise.** Does the statement remain true if exactly one entry of the matrix is zero?
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Elementary row operations of this type preserve the determinant, so a non-singular matrix $$A$$ cannot be transformed into $$-A$$, since $$\lvert -A \rvert = (-1)^{2011} \lvert A \rvert = -\lvert A \rvert \neq \lvert A \rvert$$ when $$\lvert A \rvert \neq 0$$.

Now suppose $$A$$ is singular. Then, as is well known, it can be transformed into a matrix $$A'$$ with a zero row by means of several operations $$T_1, \ldots, T_k$$ of the stated type: $$A' = T_k \circ \ldots \circ T_1(A)$$. A matrix $$A'$$ with a zero last row is easily transformed into $$-A'$$. Indeed, for every $$i$$ from $$1$$ to $$2010$$, it suffices to perform the following operations:

- $$U_i$$: add the $$i$$-th row to the last row;
- $$V_i$$: subtract twice the last row from the $$i$$-th row;
- $$U_i$$: add the $$i$$-th row to the last row once more.

It is now clear that

$$
-A = T_1^{-1} \circ \cdots \circ T_k^{-1}(-A')
$$

$$
= T_1^{-1} \circ \cdots \circ T_k^{-1} \circ U_1 \circ V_1 \circ U_1 \circ \cdots \circ U_{2010} \circ V_{2010} \circ U_{2010}(A')
$$

$$
= T_1^{-1} \circ \cdots \circ T_k^{-1} \circ U_1 \circ V_1 \circ U_1 \circ \cdots \circ U_{2010} \circ V_{2010} \circ U_{2010} \circ T_k \circ \cdots \circ T_1(A).
$$

**Exercise.** Show that every $$2012 \times 2012$$ matrix can be transformed into its negative by operations of the stated type. Find the minimum number of operations needed to transform the identity matrix into minus the identity matrix.
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by A. A. Klyachko.*

**Answer.** $$4, 5, 6, 7$$, and $$8$$.

**Solution.** By permuting rows and columns, the chessboard is brought to the form:

<table style="border-collapse:collapse;margin:.8rem auto;" aria-label="Chessboard after permuting rows and columns">
  <tbody>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td></tr>
    <tr><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#fff;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td><td style="width:18px;height:18px;border:1px solid #555;background:#444;"></td></tr>
  </tbody>
</table>

On this simplified chessboard it is clear that Ivanushka cannot achieve rank $$0, 1, 2$$, or $$3$$ (unless Zmey helps him), since Zmey completely controls a minor of order four and can make it nonzero if he wishes.

Now let us prove that Ivanushka can achieve any rank greater than three, no matter how hard Gorynych tries to prevent him. In other words, for every $$r \in \{4, 5, 6, 7, 8\}$$ and any $$4 \times 4$$ matrices $$Z$$ and $$G$$, Ivanushka must choose $$4 \times 4$$ matrices $$I$$ and $$D$$ such that $$\operatorname{rk} \begin{pmatrix} Z & I \\ D & G \end{pmatrix} = r$$. A solution is given, for instance, by the pair $$I = E$$ and $$D = X + GZ$$, where $$X$$ is any $$4 \times 4$$ matrix of rank $$r - 4$$. Indeed,

$$
\operatorname{rk} \begin{pmatrix} Z & E \\ X + GZ & G \end{pmatrix}
= \operatorname{rk} \left( \begin{pmatrix} Z & E \\ X + GZ & G \end{pmatrix} \begin{pmatrix} E & 0 \\ -Z & E \end{pmatrix} \right)
= \operatorname{rk} \begin{pmatrix} 0 & E \\ X & G \end{pmatrix}
$$

$$
= \operatorname{rk} \left( \begin{pmatrix} E & 0 \\ -G & E \end{pmatrix} \begin{pmatrix} 0 & E \\ X & G \end{pmatrix} \right)
= \operatorname{rk} \begin{pmatrix} 0 & E \\ X & 0 \end{pmatrix}
= 4 + \operatorname{rk} X = r.
$$

We used the fact that multiplying on the left and right by non-singular matrices preserves the rank.

**Exercise.** How does the answer change if Ivanushka controls only one main diagonal of the chessboard, and Gorynych controls everything else?
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by A. A. Klyachko.*

**Solution.** If a polynomial $$f(x) = \sum a_k x^k$$ maps roots of unity to roots of unity, then $$f(a)\overline{f}(\overline{a}) = 1$$ for every root of unity $$a$$, where $$\overline{f}(x) = \sum \overline{a_k} x^k$$ is the conjugate polynomial. Since $$\overline{a} = \frac{1}{a}$$, the Laurent polynomial $$g(x) = f(x)\overline{f}\!\left(\frac{1}{x}\right) - 1$$ has infinitely many roots (all roots of unity are roots of it). Therefore $$g(x)$$ is constant, i.e.,

$$
f(x)\overline{f}\!\left(\frac{1}{x}\right) = \text{const}.
$$

This is possible only if $$f$$ is a monomial, because when multiplying Laurent polynomials the maximum degrees of their terms add and the minimum degrees of their terms also add:

$$
(b_p x^p + b_{p+1} x^{p+1} + \cdots + b_P x^P)(c_q x^q + c_{q+1} x^{q+1} + \cdots + c_Q x^Q) = b_p c_q x^{p+q} + \cdots + b_P c_Q x^{P+Q}.
$$

**Exercise 1.** Is it true that a rational function over the field of complex numbers that takes real values at all real points where it is defined equals a rational function with real coefficients?
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by V. Shmarov.*

**Solution.** The commutator subgroup of a direct product of groups is the direct product of their commutator subgroups (prove it!). Therefore, if $$G = G' \times A$$, then $$A' = \{1\}$$ and $$G' = G''$$. The first equality means that $$A$$ is abelian, and the second means that $$G' = G'' = G''' = \cdots = \{1\}$$ by solvability.

**Exercise.** Show that the center of a direct product of groups is the direct product of their centers. Prove the analogous decomposition for every conjugacy class of a direct product of groups. Is it true that every ideal of a direct sum of rings is a direct sum of some ideals of the summands?
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by A. V. Grishin.*

**Solution.** *Step 1.* We prove that every finite extension $$\mathbb{L}$$ of the field $$\mathbb{K}$$ is generated over $$\mathbb{K}$$ by one element (the primitive element theorem). Here we follow the exposition in Section 46 of the book (B. L. van der Waerden, *Algebra*, Moscow: Nauka, 1976).

Using induction, it suffices to prove the statement when $$\mathbb{L}$$ is generated by two elements, i.e., $$\mathbb{L} = \mathbb{K}(\alpha, \beta)$$. Let $$f(x)$$ and $$g(x)$$ be the minimal polynomials of $$\alpha$$ and $$\beta$$ over $$\mathbb{K}$$, and let $$\mathbb{F}$$ be a finite extension of $$\mathbb{K}$$ in which $$f(x)$$ and $$g(x)$$ split into linear factors. Let $$\alpha_1 = \alpha, \alpha_2, \ldots, \alpha_m$$ and $$\beta_1 = \beta, \beta_2, \ldots, \beta_k$$ be their roots in $$\mathbb{F}$$. From the irreducibility of $$f(x)$$ and $$g(x)$$ over $$\mathbb{K}$$ it follows that these roots are pairwise distinct in $$\mathbb{F}$$. Since $$\mathbb{K}$$ is infinite, there exists $$c \in \mathbb{K}$$ such that $$\alpha_i + c\beta_j \neq \alpha_1 + c\beta_1$$ for all $$i, j \neq 1$$. We show that $$\mathbb{L} = \mathbb{K}(\theta)$$, where $$\theta = \alpha + c\beta$$.

The element $$\beta$$ satisfies the equations $$g(x) = 0$$ and $$f(\theta - cx) = 0$$, whose coefficients lie in $$\mathbb{K}(\theta)$$. The polynomials $$g(x)$$ and $$f(\theta - cx)$$ have only one common root, since for the other roots $$\beta_j$$ of $$g(x)$$ we have $$\theta - c\beta_j \neq \alpha_i$$. Thus $$g(x)$$ and $$f(\theta - cx)$$ have only one common linear factor $$x - \beta$$. The coefficients of this factor lie in $$\mathbb{K}(\theta)$$. Hence $$\beta$$ and $$\alpha = \theta - c\beta$$ lie in $$\mathbb{K}(\theta)$$, and $$\mathbb{L} = \mathbb{K}(\theta)$$.[^1]

Next we follow the approach of Chapter 11 of the book (E. B. Vinberg, *A Course in Algebra*, Moscow: Faktorial Press, 2002).

*Step 2.* Let $$A$$ be an algebra over $$\mathbb{K}$$ and $$\mathbb{F}$$ an extension of $$\mathbb{K}$$. The vector space $$A(\mathbb{F}) := A \otimes_{\mathbb{K}} \mathbb{F}$$, equipped with the multiplication

$$
(\lambda \otimes u)(\mu \otimes v) = \lambda\mu \otimes uv,
$$

is an algebra over $$\mathbb{F}$$. Clearly if $$A = A_1 \oplus A_2$$ is a direct sum of algebras, then $$A(\mathbb{F}) = A_1(\mathbb{F}) \oplus A_2(\mathbb{F})$$. Moreover, if $$A = \mathbb{K}(\alpha)$$ is a simple extension of $$\mathbb{K}$$, viewed as an algebra over $$\mathbb{K}$$, and $$f(x)$$ is the minimal polynomial of $$\alpha$$ over $$\mathbb{K}$$, then $$A \cong \mathbb{K}[x]/(f(x))$$. If $$f(x)$$ splits into linear factors over $$\mathbb{F}$$, then

$$
A(\mathbb{F}) \cong \mathbb{F}[x]/(f(x)) \cong \mathbb{F} \oplus \ldots \oplus \mathbb{F} \quad (m \text{ copies}),
$$

where $$m$$ is the degree of $$f(x)$$.

*Step 3.* Let $$A$$ be an algebra of finite dimension $$s$$ over $$\mathbb{K}$$. We show that if for some extension $$\mathbb{F}$$ of $$\mathbb{K}$$ the algebra $$A(\mathbb{F})$$ is generated over $$\mathbb{F}$$ by one element, then $$A$$ is also generated over $$\mathbb{K}$$ by one element. If not, then for every $$a \in A$$ the elements $$1, a, \ldots, a^{s-1}$$ are linearly dependent over $$\mathbb{K}$$. This can be written as the identical vanishing of the determinant formed from the coordinates of $$1, a, \ldots, a^{s-1}$$ in some basis of $$A$$. As a function of the coordinates of $$a$$, this determinant is a polynomial with coefficients in $$\mathbb{K}$$. Since it vanishes at all values of the variables in the (infinite) field $$\mathbb{K}$$, it is the zero polynomial, and therefore vanishes at all values of the variables in the extension $$\mathbb{F}$$ of $$\mathbb{K}$$. Hence $$A(\mathbb{F})$$ is not generated over $$\mathbb{F}$$ by one element, a contradiction.

*Step 4.* Return to the algebra $$A = \mathbb{L}_1 \oplus \ldots \oplus \mathbb{L}_n$$ from the problem. By the above, there exists a finite extension $$\mathbb{F}$$ of $$\mathbb{K}$$ such that $$A(\mathbb{F}) \cong \mathbb{F} \oplus \ldots \oplus \mathbb{F}$$ ($$r$$ copies) for some natural number $$r$$. It suffices to show that this algebra is generated over $$\mathbb{F}$$ by one element. Consider the element $$c = (c_1, \ldots, c_r)$$, where all components $$c_i \in \mathbb{F}$$ are pairwise distinct. Then the determinant formed from the coordinates of $$1, c, \ldots, c^{r-1}$$ is the Vandermonde determinant of $$c_1, \ldots, c_r$$, and is therefore nonzero.

**Remark.** As an alternative to Steps 2–4, one can show that the minimal polynomials $$f_i$$ of the generators of the fields $$\mathbb{L}_i$$ may be taken to be pairwise non-proportional. Then the tuple of these generators generates a subalgebra isomorphic to $$K[x]/(f_1, \ldots, f_n)$$, which by dimension considerations coincides with the entire algebra.

[^1]: Note that the primitive element theorem does not always hold over fields of positive characteristic. For example, one can consider the finite extension $$\mathbb{Z}_p(x^p, y^p) \subset \mathbb{Z}_p(x, y)$$.
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by E. P. Vdovin.*

**Solution.** Let $$G$$ be a simple group and suppose it contains subgroups of distinct prime indices $$p$$ and $$q$$. Without loss of generality assume $$p < q$$. Let $$H$$ be a subgroup of $$G$$ of index $$p$$. Consider the action of $$G$$ on the right cosets $$\{Hx \mid x \in G\}$$ by right multiplication. This action gives a homomorphism $$\varphi$$ from $$G$$ into the symmetric group $$S_p$$ of degree $$p$$. Since $$H \neq G$$, the image of $$G$$ under this homomorphism is nontrivial. Because $$G$$ is simple, the image $$\varphi(G)$$ is isomorphic to $$G$$ (in particular, $$G$$ is finite). But on one hand $$q$$ divides $$\lvert G \rvert$$, while on the other hand $$q$$ does not divide $$\lvert S_p \rvert$$, so it does not divide $$\lvert \varphi(G) \rvert = \lvert G \rvert$$, a contradiction.

**Exercise 1.** Show that if a simple group contains a subgroup of prime index $$p$$, then $$p$$ is the largest prime divisor of the order of the group and $$p^2$$ does not divide the order of the group.
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by A. E. Guterman and O. V. Markova.*

**Solution 1.** Suppose we are given five $$3 \times 3$$ matrices: $$A, B, C, D$$, and $$F$$. Consider all finite sequences formed from these matrices, ordered by length and alphabetically for sequences of equal length:

$$
\text{empty sequence} < (A) < (B) < (C) < (D) < (F) < (A, A) < (A, B) < \ldots
$$

Call a sequence *reducible* if the product of its elements is a linear combination of the products of elements of smaller (in this sense) sequences. (The product of the empty sequence is, as always, the identity matrix.)

Suppose there exists a sequence of length five whose product cannot be expressed in terms of products of shorter sequences. The smallest (in the introduced order) such sequence is clearly irreducible. Thus, to obtain a contradiction, it suffices to prove that every sequence $$(X_1, X_2, X_3, X_4, X_5)$$ of length five is reducible.

Suppose the contrary. Note that this means no (contiguous) subsequence of our sequence is reducible.

Let us count how many distinct subsequences we have:

- **Length 0:** one subsequence (the empty one).
- **Length 1:** at least two distinct subsequences, since otherwise our sequence would be $$(X, X, X, X, X)$$, which is reducible by the Cayley–Hamilton theorem.
- **Length 2:** at least two distinct subsequences, since if $$(X_1, X_2) = (X_2, X_3)$$ then $$X_1 = X_2 = X_3$$, and $$(X, X, X)$$ is reducible by the Cayley–Hamilton theorem.
- **Length 3:** at least two distinct subsequences for the same reason: $$(X_1, X_2, X_3) = (X_2, X_3, X_4)$$ implies $$X_1 = X_2 = X_3 = X_4$$, and $$(X, X, X)$$ is reducible by the Cayley–Hamilton theorem.
- **Length 4:** at least two distinct subsequences again for the same reason: $$(X_1, X_2, X_3, X_4) = (X_2, X_3, X_4, X_5)$$ implies $$X_1 = X_2 = X_3 = X_4 = X_5$$, and $$(X, X, X)$$ is reducible by the Cayley–Hamilton theorem.

In total we have counted nine irreducible subsequences. Notice that for any collection of distinct irreducible subsequences, the products of their elements are automatically linearly independent (is it clear why?). Since the dimension of the space of matrices is nine, everything (and in particular the product $$X_1 X_2 X_3 X_4 X_5$$) is expressed in terms of these nine products of at most four factors.

The problem for $$2 \times 2$$ matrices is solved in the same way, only simpler. In that case the number $$5$$ can be replaced by $$3$$.

**Solution 2.** Let $$M_n(\mathbb{C})$$ denote the space (algebra) of all $$n \times n$$ matrices over $$\mathbb{C}$$.

Consider a product $$U = B_1 \cdots B_l \in M_n(\mathbb{C})$$. Let $$\mathcal{S} = \{A_1, \ldots, A_k\}$$, $$k \leqslant l$$, be a basis of the linear span of $$B_1, \ldots, B_l$$. In what follows we assume $$\mathcal{S}$$ is nonempty, since otherwise $$B_i = 0$$ for all $$i$$ and $$U = 0 = B_1$$.

We make several obvious observations:

1. It suffices to solve the problem only for products of $$l$$ matrices from $$\mathcal{S}$$. (Expand each $$B_r$$ in the basis $$\mathcal{S}$$, substitute into $$U$$, and expand.)
   Let $$\mathcal{L}_i(\mathcal{S})$$ denote the set of all linear combinations over $$\mathbb{C}$$ (the *linear span*) of products of at most $$i$$ factors from $$\mathcal{S}$$. In particular, $$\mathcal{L}_0(\mathcal{S}) = \{\alpha E \mid \alpha \in \mathbb{C}\}$$, $$\mathcal{L}_1(\mathcal{S}) = \{\alpha_0 E + \alpha_1 A_1 + \alpha_2 A_2 + \ldots + \alpha_k A_k \mid \alpha_0, \ldots, \alpha_k \in \mathbb{C}\}$$, etc. Denote the linear span of all possible products of matrices from $$\mathcal{S}$$ by $$\mathcal{L}(\mathcal{S})$$.
2. $$\mathcal{L}(\mathcal{S})$$ and $$\mathcal{L}_i(\mathcal{S})$$ are subspaces of $$M_n(\mathbb{C})$$, whence $$\dim \mathcal{L}(\mathcal{S}),\, \dim \mathcal{L}_i(\mathcal{S}) \leqslant \dim M_n(\mathbb{C}) = n^2$$.
3. There is a chain of inclusions $$\mathcal{L}_0(\mathcal{S}) \subseteq \mathcal{L}_1(\mathcal{S}) \subseteq \ldots \subseteq \mathcal{L}_i(\mathcal{S}) \subseteq \ldots \subseteq \mathcal{L}(\mathcal{S}) \subseteq M_n(\mathbb{C})$$.
4. If $$\mathcal{L}_{i+1}(\mathcal{S}) = \mathcal{L}_i(\mathcal{S})$$, then $$\mathcal{L}_{i+j}(\mathcal{S}) = \mathcal{L}_i(\mathcal{S}) = \mathcal{L}(\mathcal{S})$$ for all $$j \in \mathbb{N} \cup \{0\}$$.
5. If $$\mathcal{L}_{i+1}(\mathcal{S}) \neq \mathcal{L}_i(\mathcal{S})$$, then $$\dim \mathcal{L}_{i+1}(\mathcal{S}) \geqslant \dim \mathcal{L}_i(\mathcal{S}) + 1$$.

*Case $$n = 2$$:*

Since $$\dim M_2(\mathbb{C}) = 4$$, the following possibilities occur:

1. $$\dim \mathcal{L}_1(\mathcal{S}) \leqslant 2$$. Then $$\mathcal{L}_1(\mathcal{S}) = \langle E, A \rangle$$. By the Cayley–Hamilton theorem, $$A^2$$ is expressed as a polynomial in $$E$$ and $$A$$, so $$\mathcal{L}_2(\mathcal{S}) = \mathcal{L}_1(\mathcal{S})$$.
2. $$\dim \mathcal{L}_1(\mathcal{S}) = 3$$. Then either $$\mathcal{L}_2(\mathcal{S}) = \mathcal{L}_1(\mathcal{S})$$, or $$\dim \mathcal{L}_2(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 1 = 4 = \dim M_2(\mathbb{C})$$, and hence $$\mathcal{L}_3(\mathcal{S}) = \mathcal{L}_2(\mathcal{S})$$.
3. $$\dim \mathcal{L}_1(\mathcal{S}) = 4 = \dim M_2(\mathbb{C})$$. Then $$\mathcal{L}_1(\mathcal{S}) = M_2(\mathbb{C})$$, and hence $$\mathcal{L}_k(\mathcal{S}) = \mathcal{L}_1(\mathcal{S})$$ for all $$k \geqslant 2$$.

*Case $$n = 3$$:*

In our notation, the assertion takes the form: $$W = A_{i_1} A_{i_2} A_{i_3} A_{i_4} A_{i_5} \in \mathcal{L}_4(\mathcal{S})$$, where $$A_i \in \mathcal{S}$$ may repeat, and it suffices to prove that $$\mathcal{L}(\mathcal{S}) = \mathcal{L}_4(\mathcal{S})$$.

1. If $$\dim \mathcal{L}_1(\mathcal{S}) \leqslant 2$$, then $$W \in \mathcal{L}_2(\mathcal{S})$$ as in the case $$n = 2$$.
2. Thus, below we assume $$\dim \mathcal{L}(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) \geqslant 3$$.
   If $$\dim \mathcal{L}_1(\mathcal{S}) \geqslant \dim \mathcal{L}(\mathcal{S}) - 3$$ and $$\mathcal{L}_3(\mathcal{S}) \neq \mathcal{L}(\mathcal{S})$$, then
   $$
   \dim \mathcal{L}(\mathcal{S}) \geqslant \dim \mathcal{L}_4(\mathcal{S}) \geqslant \dim \mathcal{L}_3(\mathcal{S}) + 1 \geqslant \dim \mathcal{L}_2(\mathcal{S}) + 2 \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 3 \geqslant \dim \mathcal{L}(\mathcal{S}),
   $$
   whence $$\mathcal{L}(\mathcal{S}) = \mathcal{L}_4(\mathcal{S})$$.
   We have shown that if $$\dim \mathcal{L}(\mathcal{S}) \leqslant 6$$, the statement is proved.
3. Suppose now $$7 \leqslant \dim \mathcal{L}(\mathcal{S}) \leqslant 9$$ and $$\dim \mathcal{L}(\mathcal{S}) - 4 \geqslant \dim \mathcal{L}_1(\mathcal{S}) \geqslant 3$$.
   If $$A_{i_1} A_{i_2} \in \mathcal{L}_1(\mathcal{S})$$, or $$A_{i_1} A_{i_2} A_{i_3} \in \mathcal{L}_2(\mathcal{S})$$, or $$A_{i_1} A_{i_2} A_{i_3} A_{i_4} \in \mathcal{L}_3(\mathcal{S})$$, i.e., for some $$r \in \{2, 3, 4\}$$ we have $$A_{i_1} A_{i_2} \cdots A_{i_r} \in \mathcal{L}_{r-1}(\mathcal{S})$$. By construction we also have $$A_{i_{r+1}} \cdots A_{i_5} \in \mathcal{L}_{5-r}(\mathcal{S})$$. Since degrees add upon multiplication, these two inclusions yield
   $$
   W = (A_{i_1} A_{i_2} \cdots A_{i_r}) \cdot (A_{i_{r+1}} \cdots A_{i_5}) \in \mathcal{L}_{(r-1)+(5-r)}(\mathcal{S}) = \mathcal{L}_4(\mathcal{S}).
   $$
   Hence we may assume $$A_{i_1} A_{i_2} \cdots A_{i_r} \notin \mathcal{L}_{r-1}(\mathcal{S})$$ for any $$r \in \{2, 3, 4\}$$. This means $$\dim \mathcal{L}_r(\mathcal{S}) \geqslant \dim \mathcal{L}_{r-1}(\mathcal{S}) + 1$$ for all $$r \in \{2, 3, 4\}$$, whence as in item 2 we obtain
   $$
   \dim \mathcal{L}_4(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 3 \geqslant 6.
   $$
4. Suppose $$\dim \mathcal{L}_2(\mathcal{S}) = \dim \mathcal{L}_1(\mathcal{S}) + 1$$. In this case all monomials of degree 2 in $$\mathcal{L}_2(\mathcal{S})$$ are linear combinations of $$A_{i_1} A_{i_2}$$ and elements of $$\mathcal{L}_1(\mathcal{S})$$. Then $$W$$ is a linear combination of the monomial $$A_{i_1}^3 A_{i_2} A_{i_5}$$ and elements of $$\mathcal{L}_4(\mathcal{S})$$. By the Cayley–Hamilton theorem, for any $$A \in M_3(\mathbb{C})$$ we have $$A^{3+l} = \alpha_{2_l} A^2 + \alpha_{1_l} A + \alpha_{0_l} E$$, where $$l \in \mathbb{N} \cup \{0\}$$, $$\alpha_i \in \mathbb{C}$$. Substituting into $$W$$ and expanding gives $$W \in \mathcal{L}_4(\mathcal{S})$$.
5. Now suppose $$\dim \mathcal{L}_2(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 2$$. In this case $$\dim \mathcal{L}_4(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 4 \geqslant 7$$.
   - If $$\dim \mathcal{L}(\mathcal{S}) = 7$$, then $$\dim \mathcal{L}_4(\mathcal{S}) = \dim \mathcal{L}(\mathcal{S})$$, and we are done.
   - If $$\dim \mathcal{L}(\mathcal{S}) = 8$$ and $$\dim \mathcal{L}_1(\mathcal{S}) = 4$$, we get $$\dim \mathcal{L}_4(\mathcal{S}) = 8 = \dim \mathcal{L}(\mathcal{S})$$, so $$\mathcal{L}_4(\mathcal{S}) = \mathcal{L}(\mathcal{S})$$, and we are done.
   - If $$\dim \mathcal{L}(\mathcal{S}) = 9$$ and $$\dim \mathcal{L}_1(\mathcal{S}) = 5$$, we likewise get $$\dim \mathcal{L}_4(\mathcal{S}) = 9 = \dim \mathcal{L}(\mathcal{S})$$, so $$\mathcal{L}_4(\mathcal{S}) = \mathcal{L}(\mathcal{S})$$, and we are done.
6. Hence we may assume $$\dim \mathcal{L}_1(\mathcal{S}) \leqslant 4$$ when $$\dim \mathcal{L}(\mathcal{S}) = 9$$, and $$\dim \mathcal{L}_1(\mathcal{S}) = 3$$ when $$\dim \mathcal{L}(\mathcal{S}) = 8$$.
   - $$\alpha$$. Suppose all monomials of degree 3 in $$\mathcal{L}_3(\mathcal{S})$$ are linear combinations of $$A_{i_1} A_{i_2} A_{i_3}$$ and elements of $$\mathcal{L}_2(\mathcal{S})$$. Then $$W$$ is a linear combination of $$A_{i_1}^3 A_{i_2} A_{i_3} \in \mathcal{L}_4(\mathcal{S})$$ (applying the Cayley–Hamilton theorem as in item 4) and elements of $$\mathcal{L}_4(\mathcal{S})$$, i.e., $$W \in \mathcal{L}_4(\mathcal{S})$$.
   - $$\beta$$. If the previous item does not hold, then $$\dim \mathcal{L}_3(\mathcal{S}) - \dim \mathcal{L}_2(\mathcal{S}) \geqslant 2$$. In this case $$\dim \mathcal{L}_4(\mathcal{S}) \geqslant \dim \mathcal{L}_1(\mathcal{S}) + 5$$.
     - (a) In the case $$\dim \mathcal{L}_1(\mathcal{S}) = 4$$, we get $$\dim \mathcal{L}_4(\mathcal{S}) = 9 = \dim M_3(\mathbb{C})$$, $$\mathcal{L}_4(\mathcal{S}) = M_3(\mathbb{C})$$, and we are done.
     - (b) If $$\dim \mathcal{L}_1(\mathcal{S}) = 3$$ and $$\dim \mathcal{L}(\mathcal{S}) = 8$$, we get $$\dim \mathcal{L}_4(\mathcal{S}) = 8$$, $$\mathcal{L}_4(\mathcal{S}) = \mathcal{L}(\mathcal{S})$$, and we are done.
     - (c) It remains to consider $$\dim \mathcal{L}_1(\mathcal{S}) = 3$$ and $$\mathcal{L}(\mathcal{S}) = M_3(\mathbb{C})$$, which splits into two subcases: either $$i_1 = i_2$$ or they are distinct.
       - (i) If $$i_1 = i_2$$, then either all products in $$\mathcal{L}_4(\mathcal{S})$$ are linear combinations of $$A_{i_1}^2 A_{i_3} A_{i_4}$$ and matrices from $$\mathcal{L}_3(\mathcal{S})$$, or $$\dim \mathcal{L}_4(\mathcal{S}) = 9$$. In the first case $$W$$ is a linear combination of $$A_{i_1}^3 A_{i_3} A_{i_4}$$ (which lies in $$\mathcal{L}_4(\mathcal{S})$$ by the Cayley–Hamilton theorem) and matrices from $$\mathcal{L}_4(\mathcal{S})$$, i.e., $$W \in \mathcal{L}_4(\mathcal{S})$$, while in the second case everything is already proved.
       - (ii) If $$i_1 \neq i_2$$, then either $$\dim \mathcal{L}_4(\mathcal{S}) = 9$$ and $$W \in \mathcal{L}_4(\mathcal{S}) = M_3(\mathbb{C})$$, or $$W$$ is a linear combination of $$A_{i_1}^2 A_{i_2} A_{i_3} A_{i_4}$$ (which lies in $$\mathcal{L}_4(\mathcal{S})$$ by what was proved in (i)) and matrices from $$\mathcal{L}_4(\mathcal{S})$$. Consequently, $$W \in \mathcal{L}_4(\mathcal{S})$$.

**Exercise 1.** Give an example of a set of matrices $$\mathcal{S}$$ showing that in the $$2 \times 2$$ case the number $$3$$ cannot be replaced by a smaller number.

**Exercise 2.** Give an example of a set of matrices $$\mathcal{S}$$ showing that in the $$3 \times 3$$ case the number $$5$$ cannot be replaced by a smaller number. What can be said about $$\mathcal{L}(\mathcal{S})$$ in this case?

**Exercise 3.** Solve the analogous problem for $$4 \times 4$$ matrices.

**Exercise 4.** Prove that there exist two $$3 \times 3$$ matrices such that every $$3 \times 3$$ matrix can be expressed as a linear combination of products of these two matrices. Does the corresponding statement hold for $$n > 3$$?

**Exercise 5.** What is the smallest number that can replace five when all matrices in the product are

a) diagonal,

b) strictly upper triangular (upper nilpotent),

c) upper triangular,

d) pairwise commuting

in the case of $$3 \times 3$$ matrices and in the case of $$n \times n$$ matrices?
</details>

<p class="mp-credit">Source: «Шестая студенческая олимпиада по алгебре, 2 декабря 2011 года» and «Решения задач шестой студенческой олимпиады по алгебре», page of the Department of Higher Algebra: <a href="http://halgebra.math.msu.su/Olympiad/">http://halgebra.math.msu.su/Olympiad/</a>. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

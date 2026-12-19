---
layout: page
title: "3rd Student Algebra Olympiad, Mechmat MGU, 14 November 2008"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2008/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2008</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems
      <br><span lang="ru">Третья студенческая олимпиада по алгебре, мехмат МГУ, 14 ноября 2008 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The department’s solutions file (“Решения задач третьей олимпиады”, 9 pages) contains both the statements and the full official solutions of all 8 problems, together with lemmas, theorems, exercises, footnotes, and an illustration.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Convert the sum $$\frac{1}{1} + \frac{1}{2} + \cdots + \frac{1}{1200}$$ into a fraction $$\frac{m}{n}$$. Prove that $$m$$ is divisible by $$1201$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Cockroaches crawl around a room shaped like a parallelepiped. At midnight each cockroach crawls onto one of the four faces adjacent to the one it was on (for example, all cockroaches on the floor crawl onto the walls), so that the number of cockroaches on each face remains constant. This problem has 24 unknowns: the number of cockroaches crawling from each face to each of its adjacent faces. How many linearly independent solutions does this problem have? Find a fundamental system of solutions.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** A matrix is called *magic* if the sums of its entries in every row, every column, and along the main and secondary diagonals are equal. Find the dimension of the space of magic matrices.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Show that the inequality

$$
\operatorname{rk}(MEX - MAT) > \operatorname{rk}(BMK),
$$

where $$A, B, E, K, M, T, X$$ are unknown $$3 \times 3$$ matrices over the field of 101 elements, has more solutions than the opposite strict inequality.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$f_1, \ldots, f_n$$ and $$g_1, \ldots, g_n$$ be real polynomials in one variable such that $$\sum_{i=1}^{n} f_i g_i = 0$$. Prove that there exist polynomials $$h_2, \ldots, h_n$$ such that

$$
g_1 = h_2 \frac{f_2}{\gcd(f_1, f_2)} + \cdots + h_n \frac{f_n}{\gcd(f_1, f_n)}.
$$

Does the analogous statement hold for polynomials in two variables?
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Call a finite abelian group *balanced* (*уравновешенная*) if the sum of all its elements is zero. Among abelian groups of order $$\leqslant 2008$$, which are more numerous: balanced or unbalanced?
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Help associate professor N. E. Normalnyi prove the following important result:

*Theorem 3.* If a group contains exactly 3 non-normal subgroups, then its order is divisible by 3.

Can the threes here be replaced by twos? By fours?
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Show that for real matrices $$A$$ the following implication holds:

$$
A^{2008} = A^{\top} \implies A^{2010} = A.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by Yu. G. Prokhorov.*

**Solution.** It suffices to prove the statement for a reduced fraction $$\frac{m}{n}$$. Note that $$1201$$ is prime. Hence the ring $$\mathbb{Z}_{1201}$$ is a field. In this field we have $$\frac{1}{1} + \frac{1}{2} + \cdots + \frac{1}{1200} = \frac{m}{n}$$ (the denominator $$n$$ is not divisible by $$1201$$). On the left-hand side, the denominators run over all nonzero elements of the field. Thus all terms in this sum are distinct and also run over all nonzero elements of the field. Therefore this sum equals zero in $$\mathbb{Z}_{1201}$$.

**Exercise 1.** Show that $$m$$ is even divisible by $$1201^2$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by A. A. Klyachko.*

**Solution.** There are six homogeneous linear equations expressing that the number of cockroaches on each face remains constant. One of these equations follows from the others. Indeed, if the number of cockroaches on every face except the ceiling remains constant, then the number on the ceiling also remains constant because the total number of cockroaches does not change. (More precisely, the sum of all six equations is the zero equation.) This is the only dependence among the equations, i.e., any 5 of the 6 equations are independent. To prove this, it suffices to exhibit situations satisfying all equations except two (arbitrary) ones. In other words, we need examples where the number of cockroaches on every face except those two stays constant. For two adjacent faces, say the floor and a wall, consider a single cockroach initially on the floor that crawls onto that wall. For two opposite faces, say the floor and the ceiling, consider two cockroaches, one on the floor and one on a wall; at midnight the floor cockroach crawls onto the wall and the wall cockroach crawls onto the ceiling.

Thus the dimension of the solution space is nineteen ($$24 - 5$$). We now construct 19 linearly independent solutions. For each of the twelve edges $$e$$ of the parallelepiped, consider the simple solution:

- $$D_e$$: *there are two cockroaches on the two faces separated by edge $$e$$; at midnight they swap places.*

In addition, for each of the eight vertices $$v$$ of the parallelepiped, consider the slightly more complex solution:

- $$T_v$$: *there are three cockroaches on the three faces meeting at vertex $$v$$; at midnight they cycle clockwise (viewed from inside the room).*

These 20 solutions are of course linearly dependent: $$\sum_e D_e = \sum_v T_v$$. We show that this is the only dependence, i.e., if

$$
\sum_e \lambda_e D_e + \sum_v \mu_v T_v = 0 \quad \text{for some 20 numbers } \lambda_e \text{ and } \mu_v, \tag{*}
$$

then all $$\lambda_e$$ are equal, all $$\mu_v$$ are equal, and $$\lambda_e = -\mu_v$$. This clearly implies that any 19 of our 20 solutions are linearly independent and hence form a fundamental system of solutions.

Focus on some edge $$e$$. Without loss of generality assume $$e$$ separates the floor from the north wall. Denote the west endpoint of $$e$$ by $$w$$ and the east endpoint by $$u$$ (the original PDF contains Figure 1 showing edge $$e$$ between the north wall and floor with endpoints $$w, u$$, the cycles $$T_w, T_u$$, and the swap $$D_e$$). To each solution $$s$$ assign the number $$y_e(s)$$ of cockroaches crawling onto the north wall across edge $$e$$. (This is one of our original 24 unknowns.) Then $$y_e(D_e) = 1$$ and $$y_e(T_u) = 1$$, while $$y_e$$ equals zero for the remaining 18 solutions.

Applying $$y_e(\cdot)$$ to both sides of $$(*)$$, we get $$\mu_u = -\lambda_e$$. For similar reasons $$\mu_w = -\lambda_e$$ (in particular, $$\mu_u = \mu_w$$). Since $$e$$ is arbitrary and the edge graph of the parallelepiped is connected, $$\mu_v = -\lambda_e$$ for all vertices $$v$$ and all edges $$e$$, as required.

**Exercise.** Solve the analogous problem for an arbitrary convex polyhedron. What new effects appear for non-convex polyhedra?
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by A. E. Guterman.* See also Arno Van Den Essen, “Magic Squares and Linear Algebra”, *American Mathematical Monthly*, vol. 97, No. 1 (1990), 60–62.

**Answer.**
- For $$n = 1$$ and $$n = 2$$, the dimension is $$1$$.
- For $$n \geqslant 3$$, in the general case the dimension is $$n^2 - 2n$$.
- There is one exception: $$n = 4$$, $$\operatorname{char} \mathbb{F} = 2$$. Then the dimension is $$9$$, i.e., $$n^2 - 2n + 1$$.

**Solution 1.** Introduce the following notation. Let:
- $$\mathbb{F}$$ be the ground field;
- $$\mathbb{F}^n$$ be the $$n$$-dimensional vector space over $$\mathbb{F}$$;
- $$M_n(\mathbb{F})$$ be the set of $$n \times n$$ matrices with entries in $$\mathbb{F}$$;
- $$E$$ be the identity matrix;
- $$J$$ be the matrix with 1s on the secondary diagonal and 0s elsewhere;
- $$C_i$$ be the matrix whose $$i$$-th column consists of 1s and all other entries are 0;
- $$R_i$$ be the matrix whose $$i$$-th row consists of 1s and all other entries are 0;
- $$\langle A, B \rangle = \operatorname{tr}(AB^{\top})$$ for $$A, B \in M_n(\mathbb{F})$$, where $$B^{\top}$$ is the transpose;
- $$\mathcal{M}_n \subset M_n(\mathbb{F})$$ be the space of $$n \times n$$ magic matrices.

In this notation, the magic condition reads: *a matrix $$A \in M_n(\mathbb{F})$$ is magic if and only if for all $$i, j = 1, \ldots, n$$*,

$$
\langle C_i, A \rangle = \langle R_j, A \rangle = \langle E, A \rangle = \langle J, A \rangle.
$$

For any constant $$c \in \mathbb{F}$$, the condition $$\langle R_n, A \rangle = c$$ follows from

$$
\langle C_i, A \rangle = \langle R_j, A \rangle = \langle E, A \rangle = \langle J, A \rangle = c
$$

for $$i = 1, \ldots, n$$; $$j = 1, \ldots, n - 1$$. Thus $$A \in M_n(\mathbb{F})$$ is magic if and only if for all $$i = 1, \ldots, n$$ and $$j = 1, \ldots, n - 1$$,

$$
\langle C_i, A \rangle = \langle R_j, A \rangle = \langle E, A \rangle = \langle J, A \rangle. \tag{1}
$$

In Theorem 1 we reduce this system to a homogeneous one and compute the dimension of its solution space as the difference between the number of unknowns and the rank of the coefficient matrix.

**Lemma 1.** *Let $$n \geqslant 3$$. Then the vectors $$C_1, \ldots, C_n, R_1, \ldots, R_{n-1}, E, J$$ are linearly independent in $$\mathbb{F}^{n^2}$$ except in the cases:*

*A) $$n = 3$$ and $$\operatorname{char} \mathbb{F} = 3$$, or*

*B) $$n = 4$$ and $$\operatorname{char} \mathbb{F} = 2$$.*

*Proof.* Suppose there exist constants $$\alpha_1, \ldots, \alpha_n, \beta_1, \ldots, \beta_{n-1}, \gamma, \delta$$ such that

$$
\alpha_1 C_1 + \cdots + \alpha_n C_n + \beta_1 R_1 + \cdots + \beta_{n-1} R_{n-1} + \gamma E + \delta J = 0.
$$

Set $$X = (x_{i,j}) = \alpha_1 C_1 + \cdots + \alpha_n C_n + \beta_1 R_1 + \cdots + \beta_{n-1} R_{n-1} + \gamma E + \delta J = 0 \in M_n(\mathbb{F})$$.

1. Looking at $$x_{n,2}, \ldots, x_{n,n-1}$$, we get $$\alpha_2 = \cdots = \alpha_{n-1} = 0$$.
2. Then $$x_{1,2} = 0$$ gives $$\beta_1 = 0$$.
3. Then $$x_{1,1} = x_{n,1} = x_{n,n} = 0$$ gives $$\alpha_1 + \gamma = \alpha_1 + \delta = \alpha_n + \gamma$$, whence $$\alpha_1 = \alpha_n = -\gamma = -\delta$$.
   - a) If $$\alpha_1 = 0$$, then $$\alpha_n = -\gamma = -\delta = 0$$, and hence $$\beta_2 = \cdots = \beta_{n-1} = 0$$ since $$R_2, \ldots, R_{n-1}$$ are linearly independent.
   - b) If $$\alpha_1 \neq 0$$, scaling we may assume $$\alpha_1 = 1$$, whence by item 3 we have $$\alpha_n = 1$$, $$\gamma = \delta = -1$$. *(Note: original PDF prints “по п. 2”.)*
     - b.1) If $$n > 4$$, from $$x_{2,2} = 0$$ we get $$\beta_2 - 1 = 0$$ (i.e., $$\beta_2 = 1$$), and from $$x_{2,3} = 0$$ we get $$\beta_2 = 0$$, a contradiction.
     - b.2) If $$n = 4$$, from $$x_{2,1} = 0$$ we get $$\beta_1 = -1$$ and from $$x_{2,2} = 0$$ we get $$\beta_2 = 1$$, a contradiction since $$\operatorname{char} \mathbb{F} \neq 2$$.
     - b.3) If $$n = 3$$, the second row of $$X$$ is $$(\beta_2 + 1, \beta_2 - 2, \beta_2 + 1)$$. Since $$X = 0$$, this contradicts $$\operatorname{char} \mathbb{F} \neq 3$$.

Thus case b) never occurs, so the vectors are linearly independent. $$\square$$

**Lemma 2.**
1. *Let $$n = 3$$ and $$\operatorname{char} \mathbb{F} = 3$$. Then $$C_1, C_2, C_3, R_1, R_2, E$$ are linearly independent over $$\mathbb{F}$$ and $$J = C_1 + C_3 - E - R_2$$.*
2. *Let $$n = 4$$ and $$\operatorname{char} \mathbb{F} = 2$$. Then $$C_1, C_2, C_3, C_4, R_1, R_2, R_3, E$$ are linearly independent over $$\mathbb{F}$$ and $$J = C_1 + C_4 + E + R_2 + R_3$$.*

*The proof is left to the reader as an easy exercise.* $$\square$$

**Theorem 1.** *Let $$n \geqslant 3$$. Then $$\dim \mathcal{M}_n = n^2 - 2n$$ except in the case $$n = 4$$, $$\operatorname{char} \mathbb{F} = 2$$. In that case $$\dim \mathcal{M}_4 = 9$$ ($$= n^2 - 2n + 1$$).*

*Proof.* *Case 1.* Suppose $$n > 4$$, or $$n = 4$$ and $$\operatorname{char} \mathbb{F} \neq 2$$, or $$n = 3$$ and $$\operatorname{char} \mathbb{F} \neq 3$$.

Set $$B_i = C_i$$ ($$i = 1, \ldots, n$$), $$B_{n+j} = R_j$$ ($$j = 1, \ldots, n - 1$$), $$B_{2n} = E$$, $$B_{2n+1} = J$$, and $$D_k = B_k - B_{k+1}$$ ($$k = 1, \ldots, 2n$$). System $$(1)$$ is equivalent to $$\langle D_i, A \rangle = 0$$ ($$i = 1, \ldots, 2n$$). By Lemma 1, $$D_1, \ldots, D_{2n}$$ are linearly independent over $$\mathbb{F}$$, so $$\dim \mathcal{M}_n = n^2 - 2n$$.

*Case 2.* Suppose $$n = 3$$ and $$\operatorname{char} \mathbb{F} = 3$$. Substituting $$J = C_1 + C_3 - E - R_2$$ into $$(1)$$ gives $$\langle J, A \rangle = 0$$, reducing $$(1)$$ to

$$
\langle C_1, A \rangle = \langle C_2, A \rangle = \langle C_3, A \rangle = \langle R_1, A \rangle = \langle R_2, A \rangle = \langle E, A \rangle = 0.
$$

These 6 equations are linearly independent by Lemma 2.1, so $$\dim \mathcal{M}_3 = 9 - 6 = 3 = n^2 - 2n$$. *(Note: original PDF prints $$\dim \mathcal{M}_n$$.)*

*Case 3.* Suppose $$n = 4$$ and $$\operatorname{char} \mathbb{F} = 2$$. Since $$J = C_1 + C_4 + E + R_2 + R_3$$ by Lemma 2.2, direct verification shows $$\langle J, A \rangle$$ can be arbitrary in $$\mathbb{F}$$. Setting $$B_i = C_i$$ ($$i = 1, \ldots, 4$$), $$B_{4+j} = R_j$$ ($$j = 1, 2, 3$$; original prints $$C_j$$), $$B_8 = E$$, and $$D_i = B_{i+1} - B_i$$ ($$i = 1, \ldots, 7$$), Lemma 2.2 gives linear independence and hence $$\dim \mathcal{M}_4 = 16 - 7 = 9$$. $$\square$$

**Solution 2.** Call a magic matrix *$$c$$-magic* if these sums equal $$c$$.

**Lemma 3.** *Over a field $$\mathbb{F}$$, all $$n \times n$$ magic matrices are $$0$$-magic if and only if either $$n = \operatorname{char} \mathbb{F} = 2$$ or $$n = \operatorname{char} \mathbb{F} = 3$$.*

*Proof.* Here are examples of $$1$$-magic matrices:

<div style="overflow-x:auto" markdown="1">

$$
\left(\begin{array}{cccccccccccccccc}
\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0&0&0&0&0\\
0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}\\
0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0&0&0\\
0&0&0&0&0&0&0&0&0&0&0&0&0&\mathbf{1}&0&0
\end{array}\right),
$$

</div>

*(Note: the matrix above is the $$16 \times 16$$ example from the PDF for even $$n > 3$$; the PDF also gives a $$16 \times 16$$ example for odd $$n > 3$$ — refer to the original PDF for exact bold 1 positions — along with the two small examples below:)*

$$
\frac{1}{3} \begin{pmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{pmatrix}, \qquad \frac{1}{2} \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}.
$$

The first example works for any field and any even $$n > 3$$ *(original footnote: can one place checkers on a chessboard so that each row, each column, and each of the two main diagonals contains exactly one checker?)*, the second for any field and any odd $$n > 3$$, the third for $$n = 3 \neq \operatorname{char} \mathbb{F}$$, and the fourth for $$n = 2 \neq \operatorname{char} \mathbb{F}$$.

In the two remaining exceptional cases all magic matrices are $$0$$-magic by the identities (valid for any matrix $$X$$):

$$
\begin{aligned}
\text{if } n = 2, \quad &\text{then } J = R_1 + C_1 - 2x_{11}, \\
\text{if } n = 3, \quad &\text{then } 2J = R_1 + R_3 + 2C_2 + 2E - 3(x_{12} + x_{32}).
\end{aligned} \tag{2}
$$

Here and below $$R_i, C_i, E, J$$ denote the sums of entries in the $$i$$-th row, $$i$$-th column, main diagonal, and secondary diagonal respectively. $$\square$$

This lemma shows that the dimension of the space of magic matrices exceeds that of $$0$$-magic matrices by 1, except when $$n = \operatorname{char} \mathbb{F} = 2$$ or $$n = \operatorname{char} \mathbb{F} = 3$$ (where they coincide). Assume $$n > 2$$ below; the cases $$n = 1, 2$$ are trivial.

The $$0$$-magic conditions $$R_i = 0, C_i = 0, E = 0, J = 0$$ form a homogeneous system of $$2n + 2$$ equations with the obvious dependence $$\sum R_i = \sum C_i$$. To prove there are no other dependencies, it suffices to construct matrices $$\mathbf{E}$$, $$\mathbf{J}$$, and $$\mathbf{S}_{ij}$$ such that:
- $$\mathbf{E}$$ satisfies all equations except $$E = 0$$;
- $$\mathbf{J}$$ satisfies all equations except $$J = 0$$;
- $$\mathbf{S}_{ij}$$ satisfies all equations except $$R_i = 0$$ and $$C_j = 0$$.

Examples of $$\mathbf{E}$$ are: the $$n \times n$$ matrix (shown at size $$16 \times 16$$ in the PDF) with top-left $$2 \times 3$$ block $$\begin{pmatrix} 1 & 0 & -1 \\ -1 & 0 & 1 \end{pmatrix}$$ and zeros elsewhere (for any field with $$n > 4$$), together with

$$
\frac{1}{4}\begin{pmatrix} 1 & -1 & 0 & 0 \\ -1 & 1 & 0 & 0 \\ 0 & 0 & 1 & -1 \\ 0 & 0 & -1 & 1 \end{pmatrix}, \qquad \frac{1}{3}\begin{pmatrix} 1 & 0 & -1 \\ -1 & 1 & 0 \\ 0 & -1 & 1 \end{pmatrix}.
$$

The first works for $$n > 4$$, the second for $$n = 4, \operatorname{char} \mathbb{F} \neq 2$$, the third for $$n = 3 \neq \operatorname{char} \mathbb{F}$$. For $$n = 3 = \operatorname{char} F$$ this is impossible by $$(2)$$, and for $$n = 4, \operatorname{char} \mathbb{F} = 2$$ it is impossible by the identity

$$
\text{if } n = 4, \quad \text{then } E = R_2 + R_3 + C_1 + C_4 + J - 2(x_{14} + x_{21} + x_{23} + x_{24} + x_{31} + x_{32} + x_{34} + x_{41}).
$$

Matrices $$\mathbf{J}$$ are constructed analogously (rotate the book by $$\frac{\pi}{2}$$), and matrices $$\mathbf{S}_{ij}$$ are obtained for free:

$$
\mathbf{S}_{ij} = \begin{cases}
E_{ij} \text{ (matrix unit)}, & \text{if } i \neq j \neq n - i + 1; \\
E_{ij} - \mathbf{E}, & \text{if } i = j \neq n - i + 1; \\
E_{ij} - \mathbf{J}, & \text{if } i \neq j = n - i + 1; \\
E_{ij} - \mathbf{E} - \mathbf{J}, & \text{if } i = j = n - i + 1.
\end{cases}
$$

Thus in all cases except $$n = 3 = \operatorname{char} \mathbb{F}$$ and $$n = 4 = 2\operatorname{char} \mathbb{F}$$, the space of $$0$$-magic matrices has dimension $$n^2 - 2n - 1$$, and the space of all magic matrices has dimension one larger. The two exceptional cases are left to the reader.

**Exercise 1.** A matrix is called *semi-magic* if all row and column sums are equal. Find the dimension of the space of semi-magic matrices. Prove that semi-magic matrices, unlike magic matrices, form an algebra. Find a minimal generating set for this algebra.

**Exercise 2.** Show that in any square matrix $$A$$ of order greater than two over a field of characteristic zero, one can uniquely modify the last row, the last column, and the entry $$a_{11}$$ to obtain a magic matrix.
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by A. A. Klyachko.*

**Solution.** The idea is that $$EX - AT$$ is degenerate less often than $$BK$$. Here and below “matrix” means a $$3 \times 3$$ matrix over the field of 101 elements.

We use probabilistic language, requiring no knowledge of probability theory: the probability that a product of two matrices is degenerate simply means the fraction of pairs $$(A, B)$$ with $$\lvert AB \rvert = 0$$ out of all $$101^{18}$$ pairs.

**What is the probability that a random matrix is degenerate?** This probability $$a$$ is very small. The number of non-degenerate matrices is

$$
\lvert \mathbf{GL}_3(\mathbb{Z}_{101}) \rvert = (101^3 - 1)(101^3 - 101)(101^3 - 101^2),
$$

so

$$
1 - a = \frac{\lvert \mathbf{GL}_3(\mathbb{Z}_{101}) \rvert}{101^9} = \left(1 - \frac{1}{101^3}\right)\left(1 - \frac{1}{101^2}\right)\left(1 - \frac{1}{101}\right) > \left(\frac{99}{100}\right)^3 \gg \frac{5}{6}.
$$

A calculator check shows $$a < 0.01$$, though the hand bound $$a < \frac{1}{6}$$ suffices.

**What is the probability that a product of two random matrices is degenerate?** The product is non-degenerate iff both factors are, so

$$
b = 1 - (1 - a)^2 = 2a - a^2.
$$

**What is the probability that $$AB - CD$$ is degenerate?** We bound this probability $$c$$ by $$c < a + a^2$$. Write $$c = c_1 + c_2 + c_3$$, where:
- $$c_1$$ is the probability that $$\lvert AB - CD \rvert = 0$$ and $$\lvert A \rvert \neq 0$$;
- $$c_2$$ is the probability that $$\lvert AB - CD \rvert = 0$$, $$\lvert A \rvert = 0$$, and $$\lvert C \rvert \neq 0$$;
- $$c_3$$ is the probability that $$\lvert AB - CD \rvert = 0$$, $$\lvert A \rvert = 0$$, and $$\lvert C \rvert = 0$$.

Multiplying by $$A^{-1}$$, $$c_1$$ equals the probability that $$\lvert B - A^{-1}CD \rvert = 0$$ and $$\lvert A \rvert \neq 0$$, so $$c_1 = a(1 - a)$$. *(Original footnote: the bijection $$(A, B, C, D) \mapsto (A, B - A^{-1}CD, C, D)$$ maps the first set onto $$\{(A, B, C, D) : \lvert B \rvert = 0,\ \lvert A \rvert \neq 0\}$$, which has probability $$a(1 - a)$$.)*

Similarly, multiplying by $$C^{-1}$$ gives $$c_2 = a^2(1 - a)$$. For $$c_3$$, simply note $$c_3 \leqslant a^2$$. Thus

$$
c = c_1 + c_2 + c_3 \leqslant a(1 - a) + a^2(1 - a) + a^2 = a + a^2 - a^3 < a + a^2.
$$

For $$\operatorname{rk}(MEX - MAT) > \operatorname{rk}(BMK)$$ to hold, it suffices that $$M$$ and $$EX - AT$$ are non-degenerate while $$BK$$ is degenerate. Hence its probability is at least

$$
(1 - a)(1 - c)b > (1 - a)(1 - a - a^2)(2a - a^2) = a(1 - a - a^2)(1 - a)(2 - a).
$$

For the opposite strict inequality to hold, $$EX - AT$$ must be degenerate (otherwise $$\operatorname{rk}(MEX - MAT) = \operatorname{rk}(M) \geqslant \operatorname{rk}(BMK)$$), which has probability less than $$c < a + a^2 = a(1 + a)$$.

It remains to note that

$$
1 + a < (1 - a - a^2)(1 - a)(2 - a) = 2 - 5a + 2a^2 + 2a^3 - a^4,
$$

or equivalently $$1 - 6a + 2a^2 + 2a^3 - a^4 > 0$$. *(Note: the original PDF has a typo writing $$1 - 6 + 2a^2 + 2a^3 - a^4 > 0$$, dropping the $$a$$ on $$6a$$, though the next sentence correctly writes $$1 - 6a$$.)* The left-hand side exceeds $$1 - 6a$$, which is positive for $$a < \frac{1}{6}$$.

**Exercise.** Investigate the analogous problem over an arbitrary finite field. Perhaps over very small fields our friends can beat us?
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by E. S. Golod.*

**Solution 1.** First we show that $$g_1$$ is divisible by $$d = \gcd\left(\frac{f_i}{(f_1, f_i)},\ i = 2, \ldots, n\right)$$, by showing $$g_1$$ is divisible by $$p^k$$ — the highest power of an irreducible polynomial $$p$$ dividing $$d$$. If $$k = 0$$ there is nothing to prove. Assume $$k > 0$$ and let $$p$$ appear in $$f_i$$ with multiplicity $$k_i$$. Then $$k_i > k_1$$ for $$i \geqslant 2$$ and

$$
k = \min\{k_i - k_1,\ i = 2, \ldots, n\}.
$$

Then

$$
f_1 g_1 = -\sum_{i=2}^{n} f_i g_i \implies \left(\frac{f_1}{p^{k_1}}\right) g_1 = -\sum_{i=2}^{n} \left(\frac{f_i}{p^{k_1}}\right) g_i = -\sum_{i=2}^{n} \left(\frac{f_i}{p^{k_i}}\right) p^{k_i - k_1} g_i \implies p^k \mid g_1.
$$

Since $$d = \sum_{i=2}^{n} u_i \frac{f_i}{(f_1, f_i)}$$ for some polynomials $$u_i$$, $$g_1$$ has the required representation.

For polynomials in two variables this fails: take $$f_1 = x + y$$, $$f_2 = x$$, $$f_3 = y$$. Then $$f_1 - f_2 - f_3 = 0$$ and $$(f_1, f_2) = (f_1, f_3) = 1$$, yet $$1 \neq h_2 x + h_3 y$$.

**Solution 2.** We give another proof using ideal quotients in polynomial rings. Let $$F$$ be a field, $$I$$ an ideal in $$F[x]$$, and $$f$$ a polynomial. The *fractional ideal* (ideal quotient) $$I : f$$ is $$\{g \in F[x] \mid fg \in I\}$$. The problem asks to prove that $$(f_2, \ldots, f_n) : f_1 \subset \left(\frac{f_2}{(f_1, f_2)}, \ldots, \frac{f_n}{(f_1, f_n)}\right)$$.

**Exercise 1.** Prove that $$(g) : f = \left(\frac{g}{(f, g)}\right)$$.

Let $$h = \gcd(f_2, \ldots, f_n)$$. Then

$$
(f_2, \ldots, f_n) : f_1 = (h) : f_1 = \left(\frac{h}{(f_1, h)}\right) = \left(\frac{f_2}{(f_1, h)}, \ldots, \frac{f_n}{(f_1, h)}\right) \subset \left(\frac{f_2}{(f_1, f_2)}, \ldots, \frac{f_n}{(f_1, f_n)}\right),
$$

since $$(f_1, h) \mid (f_1, f_k)$$.

**Exercise 2.** Prove that the last inclusion is actually an equality.

**Exercise 3.** Suppose $$I \cap (g)$$ is generated by $$p_1, \ldots, p_s$$. Find a generating set for $$I : g$$.

**Exercise 4.** Let $$I, J$$ be ideals in $$F[x_1, \ldots, x_m]$$. The *ideal quotient* $$I : J$$ is $$\{g \in F[x_1, \ldots, x_m] \mid fg \in I\ \forall f \in J\}$$. Prove that:

$$
\left(\bigcap_{i=1}^{r} I_i\right) : J = \bigcap_{i=1}^{r} (I_i : J), \qquad I : \left(\sum_{i=1}^{r} J_i\right) = \bigcap_{i=1}^{r} (I : J_i), \qquad (I : J) : K = I : JK.
$$
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by A. A. Klyachko.*

**Solution.** For brevity we call finite abelian groups simply *groups*. There are far more balanced groups. Indeed,

$$
\sum_{g \in G} g = \sum_{g \in G} (-g) = -\sum_{g \in G} g, \qquad \text{so} \qquad 2 \sum_{g \in G} g = 0.
$$

Thus *all groups of odd order are balanced*, and groups of even order become balanced after adding a group of order two:

$$
\sum_{x \in \mathbb{Z}_2 \oplus G} x = \sum_{a \in \mathbb{Z}_2, g \in G} (a, g) = \left(\lvert G \rvert,\ 2 \sum_{g \in G} g\right) = (0, 0).
$$

Hence to each unbalanced group $$G$$ of order $$\leqslant 2008$$ we can assign a balanced group $$f(G)$$ of order $$\leqslant 2008$$ by

$$
f(G) = \begin{cases} 2G, & \text{if } \lvert 2G \rvert \text{ is odd}; \\ 2G \oplus \mathbb{Z}_2, & \text{if } \lvert 2G \rvert \text{ is even}. \end{cases} \qquad \text{Here } 2G := \{2g \mid g \in G\}.
$$

By uniqueness of decomposition into a direct sum of primary cyclic groups, an unbalanced group $$G$$ is uniquely recovered from $$2G$$: if $$2G \simeq H$$ and $$\lvert G \rvert \geqslant \lvert H \rvert$$, then $$G \simeq H \oplus \mathbb{Z}_2 \oplus \cdots \oplus \mathbb{Z}_2$$, but at most one of these groups can be unbalanced (if $$G \not\simeq H$$). Thus $$f$$ is injective and there are no more unbalanced groups than balanced ones. Finally, groups of order 2008 (which are all balanced) do not lie in the image of $$f$$, since if $$\lvert 2G \rvert = 2008$$ then $$\lvert G \rvert$$ is either 2008 (so $$G$$ is balanced) or too large.

**Exercise 1.** Formulate and prove a criterion for balancedness in terms of the primary cyclic decomposition.

**Exercise 2.** Prove that $$\mathbb{Z}_2 \times G \simeq \mathbb{Z}_2 \times H \implies G \simeq H$$ for any finite groups $$G$$ and $$H$$, not necessarily abelian. Moreover, $$\mathbb{Z}_2$$ can be replaced by any finite group (Remak–Schmidt theorem).
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Consider the action of the group on the set of all its subgroups by conjugation. The orbit of a non-normal subgroup cannot have size 1. Hence under the assumptions of Theorem 3, all three non-normal subgroups are conjugate. Thus the normalizer (stabilizer of this action) of each has index 3, so 3 divides the order of the group. The case of exactly two non-normal subgroups is completely analogous.

For four it is slightly more complicated. The set of four non-normal subgroups could split into two orbits of length two. Suppose the order of the group is not divisible by 4. The normalizer of each of the four non-normal subgroups has index 2; hence all four normalizers coincide, because the intersection of two distinct subgroups of index 2 has index 4. (Prove this!) The order of this common normalizer $$N$$ is odd (otherwise 4 would divide $$\lvert G \rvert$$). Every element $$y \notin N$$ has even order (do you see why?). Hence some power $$y^k = x \notin N$$ has order 2. Thus $$G = N \cup xN$$. But $$N$$ normalizes everything, in particular the cyclic subgroup $$\langle x \rangle$$ of order 2, meaning $$x$$ is central and therefore also normalizes everything, so $$x \in N$$. This contradiction shows that associate professor N. E. Normalnyi’s hypothetical Theorem 4 is also true.

**Exercise 1.** Do groups satisfying the hypotheses of this problem exist (i.e., groups with exactly 2, 3, or 4 non-normal subgroups)?

**Exercise 2.** What do you think about associate professor N. E. Normalnyi’s future Theorem 5?
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Suppose a real matrix $$A$$ satisfies $$A^{2008} = A^{\top}$$. Transposing gives $$(A^{\top})^{2008} = A$$, hence $$A^{2008^2} = A$$. Thus the annihilating polynomial $$x^{2008^2} - x$$ of the corresponding operator $$\mathcal{A}$$ has no repeated roots, so $$\mathcal{A}$$ is diagonalizable (over $$\mathbb{C}$$).

Multiplying $$A^{2008} = A^{\top}$$ by $$A$$ gives $$A^{2009} = A^{\top} A$$. The right-hand side is the matrix of a positive semi-definite symmetric operator. Hence the 2009th powers of the eigenvalues of $$\mathcal{A}$$ are real and non-negative. Since these eigenvalues $$\lambda_k$$ are roots of $$x^{2008^2} - x$$, we see that $$\lambda_k^{2009} \in \{0, 1\}$$. Therefore $$\lambda_k^{2010} = \lambda_k$$ and $$A^{2010} = A$$ (since $$\mathcal{A}$$ is diagonalizable).

**Exercise.** Show that the space on which $$\mathcal{A}$$ acts decomposes as a direct sum of two mutually orthogonal $$\mathcal{A}$$-invariant subspaces, on one of which $$\mathcal{A}$$ acts as an orthogonal operator and on the other as the zero operator.
</details>

<p class="mp-credit">Source: «Решения задач третьей олимпиады», 3rd Student Algebra Olympiad, 14 ноября 2008 года, problems and solutions, page of the Department of Higher Algebra: <a href="http://halgebra.math.msu.ru/Olympiad/">http://halgebra.math.msu.ru/Olympiad/</a>. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

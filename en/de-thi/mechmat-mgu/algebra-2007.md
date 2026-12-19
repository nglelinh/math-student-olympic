---
layout: page
title: "2nd Student Algebra Olympiad, Mechmat MGU, 26 November 2007"
lang: en
permalink: /en/de-thi/mechmat-mgu/algebra-2007/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/mechmat-mgu/' | relative_url }}">Mechmat MGU</a> / <strong>Algebra 2007</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Department of Higher Algebra, Faculty of Mechanics and Mathematics, Moscow State University &middot; 8 problems
      <br><span lang="ru">Вторая студенческая олимпиада по алгебре, мехмат МГУ, 26 ноября 2007 года</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The exam consists of 8 problems. The department’s solutions file (“Решения задач второй олимпиады”, 7 pages) contains both the statements and the full official solutions of all 8 problems, together with lemmas, exercises, footnotes, and references.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$P$$ be a square matrix over the field of rational numbers $$\mathbb{Q}$$. Prove that $$P$$ has the property $$P^2 = P$$ if and only if $$\operatorname{rk} P = \operatorname{tr} P$$ and $$\operatorname{rk}(E - P) = \operatorname{tr}(E - P)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Student D. decided to raise all $$17 \times 17$$ matrices over the field of seventeen elements to the hundredth power, add the results, and see what comes out. But at that moment the student’s computer broke down. Help him.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** After grading one hundred algebra tests, associate professor L. I. Neinyi discovered that it was impossible to form a non-degenerate matrix from the resulting grades. He became very upset, changed one of the 1s to a 2, formed a matrix of determinant one hundred sixty-two from the grades, calmed down, and went to bed. What grades did the students receive? (Theoretically, the possible grades are 1, 2, 3, 4, and 5.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$\mathbb{K}$$ be an arbitrary field. Show that every subalgebra of the algebra $$\mathbb{K}[x]$$ is finitely generated, that is, it is a homomorphic image of a polynomial algebra in finitely many variables. Does the analogous statement hold for every subalgebra of $$\mathbb{K}[x, y]$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$w$$ be an infinite word over the binary alphabet $$\{0, 1\}$$. The *complexity* of such a word is the function $$c_w \colon \mathbb{N} \to \mathbb{N}$$ defined by $$c_w(n) =$$ the number of distinct subwords of $$w$$ of length $$n$$. (A subword is a block of consecutive symbols in $$w$$.)

(1) Prove that the word $$w$$ is eventually periodic if and only if $$c_w(n) \leqslant n$$ for some $$n \geqslant 1$$.

(2) Construct a word for which $$c_w(n) = n + 1$$ for all $$n = 1, 2, \ldots$$, and which is not eventually periodic.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Call a commutative associative ring with identity *dozenal* (*дюжинное*) if every mapping from the ring to itself is given by a polynomial of degree 12 over the ring. Describe all dozenal rings.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Given a group $$G$$ and two coprime numbers $$m$$ and $$n$$ such that $$x^n y^n = y^n x^n$$ and $$x^m y^m = y^m x^m$$ for all $$x, y \in G$$, prove that the group $$G$$ is abelian.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** A finite group acts on a set so that every non-identity element has a unique fixed point. Show that this point is the same for all elements of the group.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by A. E. Guterman.*

**Solution 1.** *Necessity.* Let $$P = P^2$$. Then $$P$$ defines a projection onto the subspace $$\operatorname{Im} P$$ along the subspace $$\operatorname{Ker} P$$. Hence $$\operatorname{rk} P = \dim \operatorname{Im} P$$ and the restriction $$P\vert_{\operatorname{Im} P}$$ is the identity operator on $$\operatorname{Im} P$$. Therefore,

$$
\operatorname{tr} P = \operatorname{tr}(P\vert_{\operatorname{Im} P}) = \dim \operatorname{Im} P = \operatorname{rk} P.
$$

From $$P = P^2$$ it also follows that $$(E - P)^2 = E - P - P + P^2 = E - P$$, and thus, by what was already proved, the second equality holds as well.

*Sufficiency.* Let $$\operatorname{rk} P = \operatorname{tr} P$$ and $$\operatorname{rk}(E - P) = \operatorname{tr}(E - P)$$. Then

$$
\operatorname{rk}(E - P) = \operatorname{tr}(E - P) = n - \operatorname{tr} P = n - \operatorname{rk} P,
$$

where $$n$$ is the size of the matrix. Therefore,

$$
\dim \operatorname{Ker} P + \dim \operatorname{Ker}(E - P) = n.
$$

Clearly, $$\operatorname{Ker} P \cap \operatorname{Ker}(E - P) = \{0\}$$, whence

$$
\mathbb{Q}^n = \operatorname{Ker} P \oplus \operatorname{Ker}(E - P).
$$

For any vector $$x \in \operatorname{Ker}(E - P)$$ we have $$(E - P)x = 0$$, that is, $$x = Px$$, so $$P$$ acts as the identity on $$\operatorname{Ker}(E - P)$$. Hence $$P$$ is the projection operator along $$\operatorname{Ker} P$$ onto $$\operatorname{Ker}(E - P) = \operatorname{Im} P$$. Thus $$P = P^2$$.

**Solution 2.** We give a matrix proof using only first-semester material (in particular, without using direct sums or the correspondence between matrices and operators).

**Lemma 1** (*“Начала алгебры”* — A. V. Mikhalev, A. A. Mikhalev, *Начала алгебры. Часть 1*, Moscow: Internet-universitet informatsionnykh tekhnologiy, 2005, Theorem 9.16.13, p. 223). *Let $$\mathbb{K}$$ be an arbitrary field, $$A \in M_{m,n}(\mathbb{K})$$, $$\operatorname{rk} A = r > 0$$. Then there exist $$B \in M_{m,r}(\mathbb{K})$$ and $$C \in M_{r,n}(\mathbb{K})$$ with $$\operatorname{rk} B = \operatorname{rk} C = r$$ such that $$A = BC$$.*

*Proof.* Let $$\operatorname{rk} A = r$$. Denote by $$A_{i_1}, \ldots, A_{i_r}$$ a maximal linearly independent subsystem among the rows $$A_1, \ldots, A_m$$ of $$A$$. Then there exist $$\beta_{ij} \in \mathbb{K}$$ such that

$$
A_i = \beta_{i1} A_{i_1} + \cdots + \beta_{ir} A_{i_r}, \qquad 1 \leqslant i \leqslant m.
$$

Consider the matrix $$B \in M_{m,r}(\mathbb{K})$$, $$B = (\beta_{ij})$$, and the matrix $$C \in M_{r,n}(\mathbb{K})$$ whose $$j$$-th row $$C_j$$ equals $$A_{i_j}$$, $$j = 1, \ldots, r$$. Then $$A = BC$$. The condition $$\operatorname{rk} B = \operatorname{rk} C = r$$ holds because $$\operatorname{rk}(BC) \leqslant \min\{\operatorname{rk} B, \operatorname{rk} C\}$$. $$\square$$

**Lemma 2.** *Let $$\mathbb{K}$$ be an arbitrary field, $$P \in M_n(\mathbb{K})$$, $$\operatorname{rk} P = r$$. Then $$P^2 = P$$ if and only if there exist $$B \in M_{n,r}(\mathbb{K})$$, $$C \in M_{r,n}(\mathbb{K})$$ with $$\operatorname{rk} B = \operatorname{rk} C = r$$ such that $$P = BC$$ and $$CB = E_r$$ is the $$r \times r$$ identity matrix.*

*Proof.* *Sufficiency:* $$P^2 = BCBC = BE_r C = BC = P$$.

*Necessity:* $$\operatorname{rk} P = r$$. Hence, by Lemma 1, there exist $$B \in M_{n,r}(\mathbb{K})$$ and $$C \in M_{r,n}(\mathbb{K})$$ with $$\operatorname{rk} B = \operatorname{rk} C = r$$ such that $$P = BC$$. Since $$B$$ and $$C$$ have full rank, the matrices $$(B^{\top} B)^{-1}$$ and $$(CC^{\top})^{-1}$$ exist. By hypothesis $$P^2 = P$$, i.e., $$BCBC = BC$$. Multiply this equality on the left by $$(B^{\top} B)^{-1} B^{\top}$$ and on the right by $$C^{\top}(CC^{\top})^{-1}$$. We get

$$
(B^{\top} B)^{-1} B^{\top} \cdot BCBC \cdot C^{\top}(CC^{\top})^{-1} = (B^{\top} B)^{-1} B^{\top} \cdot BC \cdot C^{\top}(CC^{\top})^{-1},
$$

whence $$CB = E_r \cdot E_r = E_r$$. The lemma is proved. $$\square$$

Set $$\operatorname{rk} P = r$$. Let $$E \in M_n(\mathbb{K})$$ be the identity matrix. If $$r = 0$$, the theorem is trivial. Below we assume $$r > 0$$.

*Necessity.*
1. Show that if $$P = P^2$$, then $$\operatorname{rk} P = \operatorname{tr} P$$. Write $$P = BC$$ where $$CB = E_r$$ by Lemma 2. Then

$$
\operatorname{tr} P = \operatorname{tr}(BC) = \operatorname{tr}(CB) = \operatorname{tr} E_r = r = \operatorname{rk} P.
$$

2. Show that if $$P = P^2$$, then $$(E - P)^2 = E - P$$. Since $$P^2 = P$$, we have

$$
(E - P)^2 = E - P - P + P^2 = E - P.
$$

3. Show that if $$P = P^2$$, then $$\operatorname{rk} P = \operatorname{tr} P$$ and $$\operatorname{rk}(E - P) = \operatorname{tr}(E - P)$$. By item 2, $$(E - P)^2 = E - P$$; the rest follows from item 1.

*Sufficiency:* show that if $$\operatorname{rk} P = \operatorname{tr} P$$ and $$\operatorname{rk}(E - P) = \operatorname{tr}(E - P)$$, then $$P = P^2$$. By hypothesis,

$$
\operatorname{rk}(E - P) = \operatorname{tr}(E - P) = n - \operatorname{tr} P = n - \operatorname{rk} P.
$$

Using Lemma 1, write $$P = BC$$ and $$E - P = DG$$, where $$B \in M_{n,r}(\mathbb{K})$$, $$C \in M_{r,n}(\mathbb{K})$$, $$\operatorname{rk} B = \operatorname{rk} C = r$$, and $$D \in M_{n,s}(\mathbb{K})$$, $$G \in M_{s,n}(\mathbb{K})$$, $$\operatorname{rk} D = \operatorname{rk} G = s = n - r$$. Then

$$
E = P + (E - P) = BC + DG = RS,
$$

where $$R = (B \mid D) \in M_n(\mathbb{K})$$ and $$S = \begin{pmatrix} C \\ G \end{pmatrix} \in M_n(\mathbb{K})$$ are the concatenations of $$B, D$$ and $$C, G$$ respectively; that is, $$R$$ and $$S$$ are mutually inverse:

$$
\begin{pmatrix} C \\ G \end{pmatrix} (B \mid D) = \begin{pmatrix} E_r & 0 \\ 0 & E_s \end{pmatrix}.
$$

Consequently, $$CB = E_r$$, whence $$P^2 = P$$ by Lemma 2.

*(Note: the original PDF prints “по лемме 1”, which is a typo for Lemma 2.)*

**Solution 3.** We give a proof using the Jordan normal form.

By the Jordan normal form theorem, there exists a matrix $$S \in \mathbf{GL}_n(\mathbb{C})$$ such that $$J_P = SPS^{-1}$$, where $$J_P \in M_n(\mathbb{C})$$ is the Jordan normal form of $$P \in M_n(\mathbb{Q}) \subseteq M_n(\mathbb{C})$$.

*Necessity.* $$P = P^2$$, so $$q(x) = x(x - 1)$$ is an annihilating polynomial of $$P$$. Thus its eigenvalues belong to $$\{0, 1\}$$ and all Jordan blocks have size 1, i.e., $$J_P$$ is a diagonal matrix with 0s and 1s on the main diagonal. Hence

$$
\operatorname{rk} J_P = \operatorname{tr} J_P \quad \text{and} \quad \operatorname{rk}(E - J_P) = \operatorname{tr}(E - J_P),
$$

whence

$$
\operatorname{rk} P = \operatorname{tr} P \quad \text{and} \quad \operatorname{rk}(E - P) = \operatorname{tr}(E - P).
$$

*Sufficiency.* Suppose $$J_P$$ contains $$k_0 \geqslant 0$$ Jordan blocks corresponding to the eigenvalue $$0$$, and $$k_1 \geqslant 0$$ Jordan blocks corresponding to the eigenvalue $$1$$. Then

$$
\operatorname{rk} P = \operatorname{rk} J_P = n - k_0, \qquad \operatorname{rk}(E - P) = \operatorname{rk}(E - J_P) = n - k_1.
$$

By hypothesis this gives $$\operatorname{tr} P = n - k_0$$ and $$\operatorname{tr}(E - P) = n - k_1$$. On the other hand, $$\operatorname{tr} P + \operatorname{tr}(E - P) = \operatorname{tr} E = n$$. Therefore $$k_0 + k_1 = n$$. Thus all Jordan blocks have size 1 and $$P$$ has no eigenvalues other than 0 and 1. Up to a permutation of rows and columns,

$$
J_P = \operatorname{diag}\{\underbrace{1, \ldots, 1}_{k_1}, \underbrace{0, \ldots, 0}_{k_0}\}.
$$

Hence $$J_P^2 = J_P$$, whence $$P^2 = P$$.

**Exercise 1.** Under what conditions on the ground field does the statement remain true?

**Exercise 2.** As we have seen, the trace and rank of a projector coincide. Give examples of other linear operators for which these invariants coincide.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by A. A. Klyachko.*

**Solution 1.** Let us sum matrices that are proportional to one another separately:

$$
\sum_{A \in M_{17}(\mathbb{Z}_{17})} A^{100} = 0^{100} + \sum_{i=1}^{l} \bigl(A_i^{100} + (2A_i)^{100} + (3A_i)^{100} + \cdots + (16A_i)^{100}\bigr) = (1^{100} + 2^{100} + \cdots + 16^{100}) \sum_{i=1}^{l} A_i^{100},
$$

where $$l$$ is the number of pairwise non-proportional nonzero matrices (that is, $$l = \frac{17^{17^2} - 1}{17 - 1}$$). Recalling that the multiplicative group of a finite field is cyclic, we obtain in $$\mathbb{Z}_{17}$$:

$$
1^{100} + 2^{100} + \cdots + 16^{100} = 1 + a^{100} + a^{200} + a^{300} + \cdots + a^{1500},
$$

where $$a$$ is a generator of $$\mathbb{Z}_{17}^*$$ (for instance, one can take $$a = 3$$). Summing this geometric progression, we see that

$$
1 + a^{100} + a^{200} + a^{300} + \cdots + a^{1500} = \frac{a^{1600} - 1}{a^{100} - 1} = \frac{0}{\text{nonzero}} = 0.
$$

Thus the sum student D. is interested in is the zero matrix.

**Solution 2.** Multiply each matrix $$A \in M_{17}(\mathbb{Z}_{17})$$ by a generator $$a$$ of the group $$\mathbb{Z}_{17}^*$$. On the one hand, the sum of the hundredth powers of all matrices does not change (the summands are merely permuted); on the other hand, this sum is multiplied by $$a^{100} \neq 1$$. Therefore the matrix of interest to student D. is the zero matrix.

**Exercise.** What happens if the number 100 in this problem is replaced by 80?
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by A. A. Klyachko.*

**Solution.** First we prove a lemma.

**Lemma 1.** *From a collection of positive numbers $$a_1, \ldots, a_{n^2}$$ it is impossible to form a non-degenerate matrix if and only if some number occurs in the collection more than $$n^2 - n + 1$$ times.*

*Proof.* If a number $$a$$ appears in an $$n \times n$$ matrix more than $$n^2 - n + 1$$ times, then all entries of at least two rows equal $$a$$, so the matrix is degenerate because it has two identical rows.

Conversely, suppose no number occurs more than $$n^2 - n + 1$$ times. Arrange the entries of $$A$$ so that every row, except possibly the first, contains at least two distinct elements.

By induction on $$n$$, we may assume that the minor $$M_{n,n}$$ of $$A$$ is nonzero, so the first $$n - 1$$ rows are linearly independent. If the whole matrix is degenerate, then the last row is a linear combination of the others. We use the following well-known simple fact:

*all permutations of a row $$(x_1, \ldots, x_n)$$ span the entire vector space $$F^n$$ if $$\sum x_i \neq 0$$ and not all $$x_i$$ are equal.* (Prove it! *Original footnote:* in other words, the natural $$n$$-dimensional representation of the symmetric group $$\mathbf{S}_n$$ contains exactly two nonzero proper subrepresentations.)

Hence some permutation of the last row does not lie in the span of the first $$n - 1$$ rows, and the corresponding matrix is non-degenerate. The lemma is proved. $$\square$$

From this lemma and the problem statement, it follows that initially associate professor L. I. Neinyi gave exactly 92 grades of 1, leading to the situation: a $$10 \times 10$$ matrix $$A$$ consists of 91 ones and 9 remaining entries $$z_1, \ldots, z_9 \in \{2, 3, 4, 5\}$$ with $$\det A = 162$$. Because $$A$$ is non-degenerate, every row except one and every column except one contains exactly one entry different from 1. Permute the rows and columns so that the entries different from 1 lie on the main diagonal and the all-ones row is last (this can only change the sign of the determinant). Subtracting the last row from all other rows yields a triangular matrix with diagonal entries $$z_1 - 1, \ldots, z_9 - 1, 1$$. Thus $$162 = 3^4 \cdot 2 = \det A = \pm(z_1 - 1)\ldots(z_9 - 1)$$, meaning that among the $$z_i$$ there are four 4s, one 3, and four 2s. The remaining grades are 1s.

*(Answer: after changing one 1 to a 2, the grades are 91 ones, 4 twos, 1 three, 4 fours; originally before the change, there were 92 ones, 3 twos, 1 three, 4 fours.)*

**Exercise.** From which collections of $$n^2$$ complex numbers can one form a non-degenerate matrix? Find necessary and sufficient conditions. (The answer is not quite obvious.)
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by I. V. Arzhantsev.*

**Solution.** *Step 1.* Let $$P$$ be a nonempty subset of the non-negative integers $$\mathbb{N}_0$$ such that $$a + b \in P$$ for all $$a, b \in P$$. Show that there exist $$a_1, \ldots, a_m \in P$$ such that every element of $$P$$ can be obtained by adding (possibly repeatedly) these numbers. In other words, every subsemigroup of $$\mathbb{N}_0$$ is finitely generated.

Let $$D$$ be the set of natural numbers dividing every element of $$P$$. Clearly $$1 \in D$$, and for each $$a \in P$$ every element of $$D$$ is at most $$a$$. Let $$d$$ be the largest element of $$D$$. Then there is a finite set $$b_1, \ldots, b_n \in P$$ whose greatest common divisor is $$d$$. Hence there exist integers $$u_1, \ldots, u_n$$ with $$u_1 b_1 + \cdots + u_n b_n = d$$. Adding equalities of the form $$(-b_i)b_1 + b_1 b_i = 0$$, we obtain $$u_{11} b_1 + \cdots + u_{1n} b_n = d$$ with $$u_{11} < 0$$ and $$u_{12} > 0, \ldots, u_{1n} > 0$$. Similarly, we obtain equalities $$u_{i1} b_1 + \cdots + u_{in} b_n = d$$ in which the only negative coefficient is $$u_{ii}$$. Let $$U$$ be the maximum of $$-u_{11}, \ldots, -u_{nn}$$. Then $$Ub_1 + \cdots + Ub_n = md$$ for some natural number $$m$$. Next, $$(U + u_{11})b_1 + \cdots + (U + u_{1n})b_n = (m + 1)d$$. In this expression some coefficient (say the $$j$$-th) is greater than $$U$$. Adding $$u_{j1} b_1 + \cdots + u_{jn} b_n = d$$ yields an expression for $$(m + 2)d$$, and so on. Thus every number greater than $$md$$ and divisible by $$d$$ is a sum of $$b_1, \ldots, b_n$$. It remains to take as $$a_1, \ldots, a_m$$ all elements of $$P$$ smaller than $$md$$ (including $$b_1, \ldots, b_n$$).

*Step 2.* Let $$A$$ be a subalgebra of $$\mathbb{K}[x]$$, $$P := \{\deg f \mid f \in A\}$$, and $$a_1, \ldots, a_m \in P$$ the set constructed in Step 1. Fix elements $$f_i \in A$$ with $$\deg(f_i) = a_i$$ and show that the image of the homomorphism

$$
\mathbb{K}[T_1, \ldots, T_m] \to \mathbb{K}[x], \qquad T_i \mapsto f_i
$$

is $$A$$. It suffices to show that every element of $$A$$ is expressed in terms of $$1, f_1, \ldots, f_m$$. We prove this by induction on degree. For polynomials of degree zero this is obvious. For any $$F \in A$$, its degree $$\deg F$$ equals $$k_1 a_1 + \cdots + k_m a_m$$ for some non-negative integers $$k_1, \ldots, k_m$$. Subtracting $$f_1^{k_1} \ldots f_m^{k_m}$$ with a suitable coefficient from $$F$$ leaves a polynomial of strictly smaller degree, to which the induction hypothesis applies.

*Step 3.* Finally, consider the subalgebra $$A$$ of $$\mathbb{K}[x, y]$$ consisting of polynomials in which every term other than the constant term is divisible by $$x$$. Suppose $$A$$ is generated by

$$
f_1(x, y), \ldots, f_m(x, y).
$$

Let $$M$$ be the maximum of the ratios $$\frac{j}{i}$$ over all monomials $$\alpha x^i y^j$$ (with $$i + j > 0$$, $$0 \neq \alpha \in \mathbb{K}$$) occurring in $$f_1, \ldots, f_m$$. Then the polynomial $$xy^{M+1}$$ lies in $$A$$ and cannot be expressed in terms of $$f_1, \ldots, f_m$$. Contradiction.

**Exercise.** Let $$\mathbb{K}$$ be an arbitrary field and $$A$$ a finitely generated commutative associative $$\mathbb{K}$$-algebra with identity and without zero divisors. Prove that every subalgebra of $$A$$ is finitely generated if and only if any two elements of $$A$$ are algebraically dependent.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by M. V. Zaitsev.* For more details see Lothaire, M. (2002). *Algebraic Combinatorics on Words*. Cambridge UK: Cambridge University Press.

**Solution.**

**Part 1.** Suppose $$w$$ becomes periodic starting at position $$k$$ with period length $$m$$. Then clearly $$c_w(k + m) \leqslant k + m$$.

Conversely, suppose $$c_w(n) \leqslant n$$. If $$w$$ consists solely of 0s or solely of 1s, it is obviously periodic. Otherwise $$c_w(1) = 2$$. Note that $$c_w$$ is non-decreasing. First we prove that $$c_w(s) = c_w(s + 1)$$ for some $$s \geqslant 1$$. Indeed, if $$c_w(k - 1) < c_w(k)$$ for all $$k = \overline{1, n}$$, we get a contradiction:

$$
c_w(n) \geqslant c_w(n - 1) + 1 \geqslant \cdots \geqslant c_w(1) + n - 1 = n + 1.
$$

So let $$r = c_w(s) = c_w(s + 1)$$. Let $$u_1, \ldots, u_r$$ be all subwords of $$w$$ of length $$s$$. Then each subword of length $$s + 1$$ is obtained from one and only one word in this list by appending 0 or 1. In other words, each word $$u_i$$ can be followed by only one specific symbol. Let $$v_k$$ be the subword of $$w$$ of length $$s$$ starting at position $$k$$. Clearly $$v_k \in \{u_1, \ldots, u_r\}$$ and $$v_{k+1}$$ is uniquely determined by $$v_k$$. Therefore $$\{v_k\}$$ is eventually periodic, and hence so is $$w$$.

**Part 2.** By Part 1, it suffices to construct a word $$w$$ for which $$c_w(n) = n + 1$$ for all $$n \in \mathbb{N}$$. Such words are called *Sturmian words*.

Call a subword $$u$$ of $$w$$ *special* if both $$u0$$ and $$u1$$ are subwords of $$w$$.

**Exercise 1.** A word $$w$$ is Sturmian if and only if for every $$n \geqslant 0$$ it has exactly one special subword of length $$n$$.

We construct the so-called *Fibonacci word*, which is a Sturmian word.

Define a function $$\varphi$$ from the alphabet $$\{0, 1\}$$ to the set of all words:

$$
\varphi(x) = \begin{cases} 01, & x = 0; \\ 0, & x = 1. \end{cases}
$$

Extend $$\varphi$$ symbol by symbol to all words. Consider the sequence $$f_n = \varphi^n(0)$$, $$n \geqslant 0$$. Note that

$$
f_0 = 0, \qquad f_1 = 01, \qquad f_{n+2} = f_{n+1} f_n,
$$

so each word is a prefix of all subsequent ones. For convenience also set $$f_{-1} = 1$$. Let $$f$$ be the infinite word obtained from $$f_0, f_1, \ldots$$ “in the limit” (the $$k$$-th symbol of $$f$$ is the $$k$$-th symbol of $$f_k$$). The lengths of $$f_k$$ form the Fibonacci sequence, giving $$f$$ its name. Its initial symbols are:

$$
f = 0100101001001010010100100101001001\ldots.
$$

Since $$f = \varphi(f)$$, it decomposes into blocks $$01$$ and $$0$$. Hence $$11$$ is not a subword of $$f$$ and $$c_f(2) = 3$$. Also $$000$$ is not a subword of $$\varphi(f)$$, since otherwise it would be a prefix of some $$\varphi(x)$$ for a subword $$x$$ of $$f$$, and $$x$$ would have to start with $$11$$.

We prove that $$f$$ has exactly one special subword of each length.

*Step 1.* Show that for no word $$x$$ can both $$0x0$$ and $$1x1$$ be subwords of $$f$$. This is clear if $$x$$ has length 0 or 1. Proceed by induction on length. Suppose $$0x0$$ and $$1x1$$ are subwords of $$f$$. Then $$x$$ must start and end with 0: $$x = 0y0$$ for some word $$y$$. Since $$00y00$$ and $$10y01$$ must be subwords of $$\varphi(x)$$, there must exist a subword $$z$$ of $$f$$ such that $$\varphi(z) = 0y$$. Moreover, $$00y0 = \varphi(1z1)$$ and $$010y01 = \varphi(0z0)$$. This gives a contradiction, since for the shorter word $$z$$ both $$1z1$$ and $$0z0$$ occur in $$f$$.

*Step 2.* Show that $$f$$ has at most one special subword of each length. Suppose to the contrary that $$u$$ and $$v$$ are distinct special subwords of $$f$$ of the same length. Let $$x$$ be their longest common suffix. Then $$0x0$$, $$0x1$$, $$1x0$$, and $$1x1$$ are all subwords of $$f$$, which is impossible.

**Exercise 2.** Let $$\widetilde{u}$$ denote the reversal of the word $$u$$. Prove that $$\varphi(\widetilde{u})0 = 0\widetilde{\varphi(u)}$$.

*Step 3.* We construct special subwords of $$f$$ of the form $$\widetilde{f_n}$$. Prove by induction that for $$n \geqslant 2$$, the word $$f_{n+2}$$ can be written as

$$
f_{n+2} = g_n \widetilde{f_n} \widetilde{f_n} t_n,
$$

where $$g_2 = \varepsilon$$ is the empty word, $$g_n = f_{n-3}\ldots f_1 f_0$$ for $$n \geqslant 2$$, and

$$
t_n = \begin{cases} 01, & \text{if } n \text{ is odd}, \\ 10, & \text{if } n \text{ is even}. \end{cases}
$$

Indeed, $$f_4 = \varepsilon(010)(010)10$$ and $$f_5 = 0(10010)(10010)01$$. Next, Exercise 2 gives

$$
\varphi(\widetilde{f_n} t_n) = \varphi(\widetilde{f_n}) \varphi(t_n) = \varphi(\widetilde{f_n}) 0 t_{n+1} = 0 \widetilde{f_{n+1}} t_{n+1}.
$$

Since $$\varphi(g_n)0 = g_{n+1}$$, we obtain

$$
f_{n+3} = \varphi(f_{n+2}) = \varphi(g_n)\varphi(\widetilde{f_n})\varphi(\widetilde{f_n} t_n) = \varphi(g_n)\varphi(\widetilde{f_n}) 0 \widetilde{f_{n+1}} t_{n+1} = \varphi(g_n) 0 \widetilde{\varphi(f_n)} \widetilde{f_{n+1}} t_{n+1} = g_{n+1} \widetilde{f_{n+1}} \widetilde{f_{n+1}} t_{n+1}.
$$

Notice that the first symbol of $$\widetilde{f_n}$$ differs from the first symbol of $$t_n$$. Hence $$\widetilde{f_n}$$ is a special subword of $$f$$. Every suffix of a special subword is special, so $$f$$ has special subwords of every length.
</details>

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by A. A. Klyachko.*

**Solution.** Note right away that the zero ring can be called a ring with identity, but cannot be called dozenal for formal reasons. (Do you see why?)

Let $$R$$ be a dozenal ring. In particular, the map

$$
\delta(a) = \begin{cases} 1, & \text{if } a \neq 0, \\ 0, & \text{if } a = 0 \end{cases}
$$

is given by some polynomial $$f(x) = \sum_{i=0}^{12} c_i x^i$$ with $$c_i \in R$$. Then $$f(0) = c_0 = 0$$, and for every $$b \neq 0$$,

$$
f(b) = b \sum_{i=1}^{12} c_i b^{i-1} = 1,
$$

whence every nonzero element $$b \in R$$ is invertible, so $$R$$ is a field.

A field with more than twelve elements cannot be dozenal, because in a dozenal ring the zero function is given by a polynomial of degree twelve, while the number of roots of a nonzero polynomial over a field cannot exceed its degree.

On the other hand, every field $$F = \{a_1, \ldots, a_q\}$$ with at most twelve elements is dozenal. Indeed, by Lagrange interpolation, every map $$\varphi \colon F \to F$$ is given by a polynomial $$f(x)$$ of degree at most $$q - 1$$, and the degree-twelve polynomial

$$
g(x) = f(x) + x^{12-q}(x - a_1)(x - a_2)\ldots(x - a_q)
$$

defines the same map $$\varphi$$.

Thus the dozenal rings are precisely the fields with at most twelve elements: $$\mathbb{F}_2, \mathbb{F}_3, \mathbb{F}_4, \mathbb{F}_5, \mathbb{F}_7, \mathbb{F}_8, \mathbb{F}_9$$, and $$\mathbb{F}_{11}$$.

**Exercise.** Show that the assumption of having an identity can be dropped without changing the answer. (Funniest of all, commutativity can also be dropped without changing the answer, though that becomes a graduate-level problem!)
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by A. Yu. Olshansky.*

**Solution.** Since all $$n$$-th powers of elements of $$G$$ commute, they generate an abelian subgroup $$G^n$$, which is normal in $$G$$. Let $$G^m$$ be the abelian normal subgroup generated by all $$m$$-th powers in $$G$$. Because $$m$$ and $$n$$ are coprime, there exist integers $$u$$ and $$v$$ such that $$um + vn = 1$$. Therefore $$x = (x^u)^m (x^v)^n$$ for every $$x \in G$$, i.e., $$G = G^m G^n$$. The intersection $$Z = G^m \cap G^n$$ lies in the center of $$G$$ (commuting elementwise with both $$G^m$$ and $$G^n$$). It contains every commutator $$[g, h]$$ with $$g \in G^m$$, $$h \in G^n$$. Hence the quotient group $$G/Z$$, generated by the elementwise commuting images of the abelian subgroups $$G^m$$ and $$G^n$$, is abelian.

For any $$x, y \in G$$, rewrite $$x^n y^n$$ by “pushing” the $$y$$s to the left one at a time, replacing each $$xy$$ with $$yxz$$ (where $$z \in Z$$) and moving each $$z$$ to the right end of the product using its centrality.

After $$n^2$$ steps we obtain $$y^n x^n z^{n^2}$$. Since $$x^n y^n = y^n x^n$$, we get $$z^{n^2} = 1$$. By the exact same argument, $$z^{m^2} = 1$$. Since $$n^2$$ and $$m^2$$ are coprime, $$z = 1$$. Thus $$xy = yx$$ for all $$x, y \in G$$, as required.

**Exercise.** Show that there exists a finite non-abelian group in which all 2007th powers commute and all 99th powers commute; however, every finite group with this property is solvable.
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by A. A. Klyachko.* This problem is borrowed from a paper by M. Forester and C. Rourke (Max Forester, Colin Rourke, “The adjunction problem over torsion-free groups”, arXiv:math/0412274, Lemma 2; see also “A fixed point theorem and relative asphericity”, *Enseign. Math.* 51 (2005), 231–237, Lemma 2.2), where it serves as a technical lemma.

**Solution.** The set of non-identity elements of $$G$$ decomposes as a disjoint union of the stabilizers of points of $$X$$:

$$
G \setminus \{1\} = \coprod_{x \in X} \bigl(\operatorname{St}(x) \setminus \{1\}\bigr).
$$

The set of non-identity point stabilizers in turn partitions into conjugacy classes of subgroups. In other words, one class consists of the stabilizers of points in a single orbit. The number of stabilizers in each such class equals the size of the corresponding orbit $$Gx_i$$, i.e., the index of the stabilizer $$\operatorname{St}(x_i)$$. Hence:

$$
\lvert G \rvert - 1 = \sum_{i=1}^{n} \frac{\lvert G \rvert}{\lvert \operatorname{St}(x_i) \rvert} \bigl(\lvert \operatorname{St}(x_i) \rvert - 1\bigr) = \lvert G \rvert \sum_{i=1}^{n} \left(1 - \frac{1}{\lvert \operatorname{St}(x_i) \rvert}\right),
$$

where $$n$$ is the number of orbits. Each nonzero term in the last sum is at least $$\frac{1}{2}$$, so there can be at most one nonzero term. If all terms are zero, the group is trivial and there is nothing to prove. Therefore,

$$
\lvert G \rvert - 1 = \lvert G \rvert \left(1 - \frac{1}{\lvert \operatorname{St}(x_i) \rvert}\right) = \lvert G \rvert - \frac{\lvert G \rvert}{\lvert \operatorname{St}(x_i) \rvert},
$$

where $$i$$ is the index of the unique nonzero term, and $$G = \operatorname{St}(x_i)$$, as required.

**Exercise 1.** Show that the finiteness condition on the group cannot be omitted.

**Exercise 2.** Does there exist a finite group that decomposes as a union of pairwise trivially intersecting proper subgroups coinciding with their normalizers?
</details>

<p class="mp-credit">Source: «Решения задач второй олимпиады», 2nd Student Algebra Olympiad, 26 ноября 2007 года, problems and solutions, page of the Department of Higher Algebra: <a href="http://halgebra.math.msu.ru/Olympiad/">http://halgebra.math.msu.ru/Olympiad/</a>. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

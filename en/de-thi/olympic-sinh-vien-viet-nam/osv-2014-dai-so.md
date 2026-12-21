---
layout: page
title: "Vietnam Student Mathematics Olympiad 2014, Algebra"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2014-dai-so/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2014, Algebra</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      22nd Vietnam National Student Mathematics Olympiad, Pham Van Dong University, Quang Ngai, 7–13 April 2014 &middot; Official unified exam (pre-Division A/B split) &middot; Algebra &middot; 5 problems (choose 5a or 5b)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 2014 competition was the final edition held with a **unified paper** prior to the Division A/B split introduced in 2015. In Algebra (180 minutes), contestants solved four mandatory problems (Problems 1–4) and chose either **5a** or **5b**. Sources: [ThuVienDeThi](https://thuviendethi.com/de-thi-olympic-toan-sinh-vien-nam-2014-mon-thi-dai-so-10125/) and [MOlympiad](https://www.molympiad.net/2018/03/de-thi-olympic-toan-sinh-vien-hoc-sinh-2014-dai-so.html).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$a_1, a_2, a_3, a_4$$ be four real numbers, and consider the $$4 \times 4$$ determinant
$$D = \begin{vmatrix} 1 & a_1 & a_1(a_1 - 1) & a_1(a_1 - 1)(a_1 - 2) \\ 1 & a_2 & a_2(a_2 - 1) & a_2(a_2 - 1)(a_2 - 2) \\ 1 & a_3 & a_3(a_3 - 1) & a_3(a_3 - 1)(a_3 - 2) \\ 1 & a_4 & a_4(a_4 - 1) & a_4(a_4 - 1)(a_4 - 2) \end{vmatrix}.$$
1. Prove that $$D = \prod_{1 \leq i < j \leq 4} (a_j - a_i)$$.
2. Prove that if $$a_1, a_2, a_3, a_4$$ are integers, then $$\prod_{1 \leq i < j \leq 4} (a_j - a_i)$$ is divisible by $$12$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$a_1, a_2, a_3$$ be three distinct real numbers and $$b_1, b_2, b_3$$ be arbitrary real numbers. Prove that there exists a unique real polynomial $$P(x)$$ of degree at most $$5$$ such that
$$P(a_i) = P'(a_i) = b_i \qquad (i = 1, 2, 3).$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$\mathbb{R}[x]$$ denote the vector space of real polynomials in one variable, and $$\mathbb{R}_4[x]$$ the subspace of polynomials of degree at most $$4$$.
1. Consider the linear operator $$e \colon \mathbb{R}_4[x] \to \mathbb{R}_4[x]$$ defined by
$$e(f) = f + f' + \frac{f''}{2!} + \frac{f^{(3)}}{3!} + \frac{f^{(4)}}{4!}.$$
Prove that $$e$$ is invertible and find $$e^{-1}$$.
2. Consider the linear map $$e \colon \mathbb{R}[x] \to \mathbb{R}[x]$$ defined by
$$e(f) = \sum_{k=0}^{\infty} \frac{f^{(k)}}{k!}$$
(a finite sum for every polynomial $$f$$). Prove that $$e$$ is a linear isomorphism on $$\mathbb{R}[x]$$ and find $$e^{-1}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$E_k$$ denote the $$k \times k$$ identity matrix.
1. For real matrices $$B \in M_{m \times n}(\mathbb{R})$$ and $$C \in M_{n \times m}(\mathbb{R})$$, prove that
$$\det \begin{pmatrix} E_m & B \\ C & E_n \end{pmatrix} = \det(E_n - CB) = \det(E_m - BC).$$
2. For block matrices $$A \in M_m(\mathbb{R})$$, $$B \in M_{m \times n}(\mathbb{R})$$, $$C \in M_{n \times m}(\mathbb{R})$$, $$D \in M_n(\mathbb{R})$$ with $$A$$ invertible, prove Schur's determinant formula:
$$\det \begin{pmatrix} A & B \\ C & D \end{pmatrix} = \det(A) \det(D - C A^{-1} B).$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5a (Elective).** Let $$P(x) \in \mathbb{Q}[x]$$ be a polynomial of degree $$n \geq 1$$. Suppose $$P(x)$$ has a real root $$a$$ of multiplicity strictly greater than $$\frac{n}{2}$$. Prove that $$a$$ is rational.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5b (Elective).** A bug starts at vertex $$A$$ of a square $$ABCD$$ and at each step moves along an edge to an adjacent vertex. For each integer $$n \geq 0$$, let $$x_n$$ be the number of walks of length $$n$$ ending at $$A$$, $$y_n$$ the number ending at $$B$$ (or at $$D$$), and $$z_n$$ the number ending at $$C$$.
1. Find a recurrence relation expressing $$(x_n, y_n, z_n)$$ in terms of $$(x_{n-1}, y_{n-1}, z_{n-1})$$ for $$n \geq 1$$.
2. Find closed-form expressions for $$x_n, y_n, z_n$$ for all $$n \geq 0$$.
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1</summary>

1. Denote the columns of $$D$$ by $$C_1, C_2, C_3, C_4$$. Replacing $$C_3 \leftarrow C_3 + C_2$$ gives $$C_3' = (a_1^2, a_2^2, a_3^2, a_4^2)^T$$, and then replacing $$C_4 \leftarrow C_4 + 3C_3' - 2C_2$$ gives $$C_4' = (a_1^3, a_2^3, a_3^3, a_4^3)^T$$. Column operations of this type preserve the determinant, so $$D$$ equals the $$4 \times 4$$ Vandermonde determinant $$\prod_{1 \leq i < j \leq 4} (a_j - a_i)$$.
2. When $$a_1, a_2, a_3, a_4 \in \mathbb{Z}$$, every entry in column 3 is divisible by $$2! = 2$$ and every entry in column 4 is divisible by $$3! = 6$$. Factoring out $$2$$ from column 3 and $$6$$ from column 4 yields $$D = 12 \det\bigl(1,\, a_i,\, \binom{a_i}{2},\, \binom{a_i}{3}\bigr)_{i=1}^4$$, an integer multiple of $$12$$.

</details>

<details markdown="1">
<summary>Solution to Problem 2</summary>

Consider the linear map $$\Phi \colon \mathbb{R}_5[x] \to \mathbb{R}^6$$ given by
$$\Phi(P) = \bigl(P(a_1),\, P'(a_1),\, P(a_2),\, P'(a_2),\, P(a_3),\, P'(a_3)\bigr).$$
Since $$\dim \mathbb{R}_5[x] = 6 = \dim \mathbb{R}^6$$, $$\Phi$$ is bijective if and only if $$\ker \Phi = \{0\}$$. If $$P \in \ker \Phi$$, then each distinct $$a_i$$ is a root of multiplicity at least $$2$$, so $$(x - a_1)^2(x - a_2)^2(x - a_3)^2 \mid P(x)$$. Since $$\deg P \leq 5$$, we must have $$P \equiv 0$$. Hence $$\Phi$$ is an isomorphism and the polynomial $$P$$ exists and is unique.

</details>

<details markdown="1">
<summary>Solution to Problem 3</summary>

1. By Taylor's formula for polynomials of degree $$\leq 4$$,
   $$e(f)(x) = \sum_{k=0}^{4} \frac{f^{(k)}(x)}{k!} = f(x + 1).$$
   Its matrix in the standard basis $$\{1, x, x^2, x^3, x^4\}$$ is upper triangular with $$1$$s on the diagonal ($$\det e = 1$$), so $$e$$ is invertible with inverse $$e^{-1}(f)(x) = f(x - 1) = \sum_{k=0}^{4} \frac{(-1)^k}{k!} f^{(k)}(x)$$.
2. For any $$f \in \mathbb{R}[x]$$, Taylor's expansion terminates and gives $$e(f)(x) = f(x + 1)$$. The linear map $$T(f)(x) = f(x - 1) = \sum_{k=0}^{\infty} \frac{(-1)^k}{k!} f^{(k)}(x)$$ satisfies $$e \circ T = T \circ e = \mathrm{id}_{\mathbb{R}[x]}$$, so $$e$$ is an isomorphism with inverse $$e^{-1}(f)(x) = f(x - 1)$$.

</details>

<details markdown="1">
<summary>Solution to Problem 4</summary>

1. Using block matrix multiplication:
   $$\begin{pmatrix} E_m & 0 \\ -C & E_n \end{pmatrix} \begin{pmatrix} E_m & B \\ C & E_n \end{pmatrix} = \begin{pmatrix} E_m & B \\ 0 & E_n - CB \end{pmatrix},$$
   $$\begin{pmatrix} E_m & B \\ C & E_n \end{pmatrix} \begin{pmatrix} E_m & 0 \\ -C & E_n \end{pmatrix} = \begin{pmatrix} E_m - BC & B \\ 0 & E_n \end{pmatrix}.$$
   Taking determinants gives $$\det \begin{pmatrix} E_m & B \\ C & E_n \end{pmatrix} = \det(E_n - CB) = \det(E_m - BC)$$.
2. Multiplying on the left by the unit lower block-triangular matrix $$\begin{pmatrix} E_m & 0 \\ -C A^{-1} & E_n \end{pmatrix}$$ yields
   $$\begin{pmatrix} E_m & 0 \\ -C A^{-1} & E_n \end{pmatrix} \begin{pmatrix} A & B \\ C & D \end{pmatrix} = \begin{pmatrix} A & B \\ 0 & D - C A^{-1} B \end{pmatrix}.$$
   Taking determinants gives $$\det \begin{pmatrix} A & B \\ C & D \end{pmatrix} = \det(A) \det(D - C A^{-1} B)$$.

</details>

<details markdown="1">
<summary>Solution to Problem 5a (Elective)</summary>

Let $$Q(x) \in \mathbb{Q}[x]$$ be the minimal polynomial of $$a$$ over $$\mathbb{Q}$$. Since $$Q$$ is irreducible over $$\mathbb{Q}$$ (characteristic $$0$$), $$Q$$ is separable and has $$a$$ as a simple root. If $$a$$ has multiplicity $$k > \frac{n}{2}$$ in $$P(x)$$, then repeatedly dividing out $$Q(x)$$ shows $$Q(x)^k \mid P(x)$$ in $$\mathbb{Q}[x]$$. Comparing degrees gives $$k \deg Q \leq n < 2k$$, so $$\deg Q = 1$$, which implies $$a \in \mathbb{Q}$$.

</details>

<details markdown="1">
<summary>Solution to Problem 5b (Elective)</summary>

1. By symmetry across diagonal $$AC$$, walks ending at $$B$$ and $$D$$ have equal counts $$y_n$$. Considering the last edge gives, for $$n \geq 1$$:
   $$x_n = 2y_{n-1}, \qquad y_n = x_{n-1} + z_{n-1}, \qquad z_n = 2y_{n-1},$$
   with initial values $$x_0 = 1,\; y_0 = 0,\; z_0 = 0$$.
2. For $$n \geq 1$$, $$x_n = z_n = 2y_{n-1}$$, hence $$y_n = 4y_{n-2}$$ for $$n \geq 2$$. Since $$y_0 = 0$$ and $$y_1 = 1$$, we obtain for all $$k \geq 0$$:
   $$y_{2k} = 0, \qquad y_{2k+1} = 2^{2k},$$
   and consequently $$x_0 = 1, z_0 = 0$$; $$x_{2k} = z_{2k} = 2^{2k-1}$$ ($$k \geq 1$$); $$x_{2k+1} = z_{2k+1} = 0$$ ($$k \geq 0$$).

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>

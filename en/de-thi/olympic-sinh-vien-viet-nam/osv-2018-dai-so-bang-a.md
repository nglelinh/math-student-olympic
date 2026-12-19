---
layout: page
title: "Vietnam Student Mathematics Olympiad 2018, Algebra Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2018-dai-so-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2018, Algebra Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 26th Mathematics Olympiad for University and High School Students, Quảng Bình, 2018 &middot; Official exam &middot; Algebra, Division A &middot; 5 problems &middot; 180 minutes
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Algebra Division A paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let

$$
A = \begin{pmatrix} 2 & 4 & -3 \\ 4 & 6 & -5 \\ 8 & 12 & -10 \end{pmatrix}.
$$

(a) Compute $$A^4$$;

(b) Find the smallest positive integer $$N$$ such that $$\operatorname{rank}(A^k) = \operatorname{rank}(A^{k+1})$$ for every $$k \geqslant N$$, where $$\operatorname{rank}(M)$$ denotes the rank of a matrix $$M$$ (explain all arguments and computations clearly).
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** A model of population migration between an urban area and a rural area is studied, with the following rule: every year, $$50\%$$ of the rural population moves to the urban area and, at the same time, $$25\%$$ of the urban population moves to the rural area. Let $$x$$ and $$y$$ be the rural and urban populations at the initial time ($$x, y > 0$$).

(a) What are the rural and urban populations after $$k$$ years?

(b) Suppose that initially the rural and urban populations are equal. Can the urban population ever exceed $$80\%$$ of the total population of the two areas? Explain your answer.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** (a) Let $$X$$ and $$A$$ be square matrices with real entries such that $$X^2 = A$$. Prove that $$AX = XA$$;

(b) Find the number of square matrices $$X$$ with real entries satisfying

$$
X^2 = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 4 & 2 \\ 0 & 0 & 16 \end{pmatrix}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** A square matrix is called positive if all of its entries are positive real numbers.

(a) Prove that every positive $$2 \times 2$$ matrix has two distinct real eigenvalues, and that the eigenvalue with the largest absolute value is positive;

(b) Let $$A$$ be a positive $$2 \times 2$$ matrix, and let $$v \in \mathbb{R}^2$$ be an eigenvector for the largest eigenvalue of $$A$$. Prove that the two components of $$v$$ have the same sign;

(c) Let $$A$$ be a positive $$3 \times 3$$ matrix. Considering all eigenvalues of $$A$$ (including complex ones), prove that an eigenvalue of $$A$$ with the largest modulus is a positive real number.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Six distinct points on a circle are given.

(a) The 6 points are split into three pairs, and the two points of each pair are joined by a chord. How many such splittings are there in which no two chords cross?

(b) The points are labelled randomly by $$1, 2, \ldots, 6$$. Each chord joining two of the points is assigned the absolute value of the difference of the labels at its endpoints. Prove that one can always find three chords, pairwise without common points, such that the sum of the numbers assigned to them equals 9.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**(a)**

$$
A^2 = \begin{pmatrix} -4 & -4 & 4 \\ -8 & -8 & 8 \\ -16 & -16 & 16 \end{pmatrix}, \qquad
A^4 = \begin{pmatrix} -16 & -16 & 16 \\ -32 & -32 & 32 \\ -64 & -64 & 64 \end{pmatrix}.
$$

**(b) Method 1: direct computation.**

- Compute $$\operatorname{rank}(A) = 2$$.
- Compute

$$
A^2 = \begin{pmatrix} -4 & -4 & 4 \\ -8 & -8 & 8 \\ -16 & -16 & 16 \end{pmatrix},
$$

and hence $$\operatorname{rank}(A^2) = 1$$.
- In general, for $$k > 1$$,

$$
A^k = \begin{pmatrix} -(-2)^k & -(-2)^k & (-2)^k \\ (-2)^{k+1} & (-2)^{k+1} & -(-2)^{k+1} \\ -(-2)^{k+2} & -(-2)^{k+2} & (-2)^{k+2} \end{pmatrix} = (-2)^k \begin{pmatrix} -1 & -1 & 1 \\ -2 & -2 & 2 \\ -4 & -4 & 4 \end{pmatrix},
$$

and $$\operatorname{rank}(A^k) = 1$$.

Thus $$N = 2$$.

**(b) Method 2: Jordan normal form.**

- The Jordan normal form of $$A$$ is

$$
A \sim B = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{pmatrix}.
$$

- Hence

$$
A^k \sim B^k = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & (-2)^k \end{pmatrix}
$$

for every $$k > 1$$. In particular, $$\operatorname{rank}(A^k) = 1$$ for every $$k > 1$$.

Thus the smallest such number is $$N = 2$$.

</details>

<details markdown="1">
<summary>Problem 2</summary>

**(a) Method 1.**

- Let $$x_k$$ and $$y_k$$ be the rural and urban populations after $$k$$ years, so $$x_0 = x$$ and $$y_0 = y$$. Then $$x_{k+1} = \frac{1}{2} x_k + \frac{1}{4} y_k$$ and $$y_{k+1} = \frac{3}{4} y_k + \frac{1}{2} x_k$$. In other words,

$$
\begin{pmatrix} x_{k+1} \\ y_{k+1} \end{pmatrix} = \begin{pmatrix} \frac{1}{2} & \frac{1}{4} \\ \frac{1}{2} & \frac{3}{4} \end{pmatrix} \begin{pmatrix} x_k \\ y_k \end{pmatrix}.
$$

- Hence

$$
\begin{pmatrix} x_k \\ y_k \end{pmatrix} = A^k \begin{pmatrix} x_0 \\ y_0 \end{pmatrix}, \qquad \text{where } A = \begin{pmatrix} \frac{1}{2} & \frac{1}{4} \\ \frac{1}{2} & \frac{3}{4} \end{pmatrix}.
$$

- The characteristic polynomial of $$A$$ is $$x^2 - \frac{5}{4} x + \frac{1}{4} = (x - 1)\left(x - \frac{1}{4}\right)$$. So $$A$$ has eigenvectors $$\begin{pmatrix} 1 \\ 2 \end{pmatrix}$$ and $$\begin{pmatrix} 1 \\ -1 \end{pmatrix}$$ for the eigenvalues $$1$$ and $$1/4$$. Setting $$P = \begin{pmatrix} 1 & 1 \\ 2 & -1 \end{pmatrix}$$, we get $$P^{-1} A P = D$$, where $$D$$ is the diagonal matrix with diagonal entries $$1$$ and $$1/4$$. One easily computes

$$
P^{-1} = \begin{pmatrix} \frac{1}{3} & \frac{1}{3} \\ \frac{2}{3} & -\frac{1}{3} \end{pmatrix}.
$$

- Hence $$A = P D P^{-1}$$ and

$$
A^k = P D^k P^{-1} = \begin{pmatrix} 1 & 1 \\ 2 & -1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & \frac{1}{4^k} \end{pmatrix} \begin{pmatrix} \frac{1}{3} & \frac{1}{3} \\ \frac{2}{3} & -\frac{1}{3} \end{pmatrix} = \begin{pmatrix} \frac{1}{3} + \frac{2}{3 \cdot 4^k} & \frac{1}{3} - \frac{1}{3 \cdot 4^k} \\ \frac{2}{3} - \frac{2}{3 \cdot 4^k} & \frac{2}{3} + \frac{1}{3 \cdot 4^k} \end{pmatrix}.
$$

- Therefore

$$
\begin{aligned}
x_k &= \left( \frac{1}{3} + \frac{2}{3 \cdot 4^k} \right) x + \left( \frac{1}{3} - \frac{1}{3 \cdot 4^k} \right) y, \\
y_k &= \left( \frac{2}{3} - \frac{2}{3 \cdot 4^k} \right) x + \left( \frac{2}{3} + \frac{1}{3 \cdot 4^k} \right) y.
\end{aligned}
$$

*Note:* $$A^k$$ can also be computed by induction on $$k$$.

**(a) Method 2.** As above, $$x_{k+1} = \frac{1}{2} x_k + \frac{1}{4} y_k$$ and $$y_{k+1} = \frac{3}{4} y_k + \frac{1}{2} x_k$$. Substituting $$y_k = 4 x_{k+1} - 2 x_k$$ into the second equation gives

$$
4 x_k - 5 x_{k-1} + x_{k-2} = 0.
$$

This leads to $$x_k - x_{k-1} = \frac{1}{4^k} y - 2 \frac{1}{4^k} x$$. Hence

$$
x_k = x_0 + \sum_{i=1}^{k} \frac{1}{4^i} y - 2 \sum_{i=1}^{k} \frac{1}{4^i} x,
$$

and therefore

$$
x_k = \left( \frac{1}{3} + \frac{2}{3 \cdot 4^k} \right) x + \left( \frac{1}{3} - \frac{1}{3 \cdot 4^k} \right) y.
$$

Similarly,

$$
y_k = \left( \frac{2}{3} - \frac{2}{3 \cdot 4^k} \right) x + \left( \frac{2}{3} + \frac{1}{3 \cdot 4^k} \right) y.
$$

**(b)** The answer is no. The urban population exceeds $$80\%$$ of the total if and only if $$y_k > 4 x_k$$. If $$y_k = 4 x_k$$, substituting into the formulas of part (a) gives

$$
\left( 2 + \frac{10}{4^k} \right) x + \left( 2 - \frac{5}{4^k} \right) y = 0.
$$

Since $$x, y > 0$$, this can only happen when $$k = 0$$ and $$y = 4x$$, which contradicts the assumption $$x = y$$.

To rule out the case of exceeding $$80\%$$ as well, use the formulas of part (a). When $$x = y$$,

$$
y_k - 4 x_k = -\frac{4 \cdot 4^k + 5}{3 \cdot 4^k}\, x < 0 \qquad \forall k \geqslant 0,
$$

so $$y_k < 4 x_k$$ for every $$k$$. Thus the urban population never exceeds $$80\%$$ of the total.

</details>

<details markdown="1">
<summary>Problem 3</summary>

**(a)** We have $$XA = X^3 = AX$$.

**(b)** Call the matrix on the right-hand side $$A$$, so that $$X^2 = A$$. Two solutions follow.

**Method 1: solve the two systems $$AX = XA$$ and $$X^2 = A$$.**

- Let $$X = (x_{ij})_{3 \times 3}$$. From $$AX = XA$$ we obtain a system of equations for the $$x_{ij}$$, which simplifies to

$$
\begin{cases}
x_{21} = x_{31} = x_{32} = x_{12} = 0, \\
x_{22} + 6 x_{23} - x_{33} = 0, \\
x_{11} + 15 x_{13} - x_{33} = 0.
\end{cases}
$$

- Combined with $$X^2 = A$$, this gives $$x_{11}^2 = 1$$, $$x_{22}^2 = 4$$, $$x_{33}^2 = 16$$. From this one computes $$x_{13}$$ and $$x_{23}$$, and all the values obtained satisfy $$X^2 = A$$. Hence there are $$2^3 = 8$$ matrices satisfying the problem.

**Method 2.**

- The characteristic polynomial of $$A$$ is $$\Pi_A(x) = \det(x I_3 - A) = (x - 1)(x - 4)(x - 16)$$.
- The polynomial has 3 distinct roots, so $$A$$ is diagonalizable, with diagonal entries $$1$$, $$4$$, $$16$$. Thus we can write $$A = P^{-1} D P$$, where $$D$$ is the diagonal matrix with diagonal entries $$1$$, $$4$$, $$16$$ and $$P$$ is invertible. Hence $$P X^2 P^{-1} = D$$.
- Setting $$P X P^{-1} = Y$$, the original equation becomes

$$
Y^2 = D. \tag{*}
$$

By part (a), $$Y D = D Y$$. From this it is easy to see that $$Y$$ must be diagonal. Let $$y_1, y_2, y_3$$ be the diagonal entries of $$Y$$. Then $$(*)$$ is equivalent to $$y_1^2 = 1$$, $$y_2^2 = 4$$, $$y_3^2 = 16$$. This gives 8 solutions $$(y_1, y_2, y_3) = (\pm 1, \pm 2, \pm 4)$$. So $$(*)$$ has 8 solutions, and therefore the original equation has 8 solutions.

</details>

<details markdown="1">
<summary>Problem 4</summary>

**(a)** Let $$A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$ with $$a, b, c, d > 0$$. The characteristic polynomial of $$A$$ is $$x^2 - (a + d) x + (ad - bc)$$. Its discriminant is $$\Delta = (a - d)^2 + 4bc > 0$$. So $$A$$ has 2 distinct eigenvalues, both real.

Since the sum of the two roots is $$a + d > 0$$, the eigenvalue with the largest absolute value must be positive.

**(b)** Let $$t$$ be the largest eigenvalue and $$v = (x, y)$$ an eigenvector for $$t$$. Then

$$
(a - t) x + b y = c x + (d - t) y = 0.
$$

If $$x$$ and $$y$$ do not have the same sign, then $$a - t$$ and $$b$$ have the same sign, and $$d - t$$ and $$c$$ have the same sign. Hence $$a - t$$ and $$d - t$$ are both $$ > 0$$, so $$t < \frac{1}{2}(a + d)$$. This contradicts $$t$$ being the largest eigenvalue (since the sum of the eigenvalues is $$a + d$$).

**(c)** $$A$$ has at least one nonzero eigenvalue. Indeed, if all eigenvalues of $$A$$ were 0, then by the Cayley-Hamilton theorem $$A^3 = 0$$, which contradicts $$A$$ being positive.

Let $$t$$ be an eigenvalue of $$A$$ of largest modulus ($$t$$ may be complex). Write $$\lvert x \rvert$$ for the vector whose components are the moduli of the components of a vector $$x$$, and write $$x \geqslant y$$ if every coordinate of $$x$$ is $$\geqslant$$ the corresponding coordinate of $$y$$.

Let $$x$$ be an eigenvector of $$A$$ for $$t$$. By the triangle inequality $$\lvert a + b \rvert \leqslant \lvert a \rvert + \lvert b \rvert$$,

$$
\lvert A x \rvert \leqslant A \lvert x \rvert.
$$

Hence

$$
\lvert t \rvert \, \lvert x \rvert = \lvert t x \rvert \leqslant A \lvert x \rvert.
$$

We need to show that equality holds. Suppose not. Then $$B \lvert x \rvert - \lvert x \rvert \geqslant 0$$ and is not the zero vector, where $$B = A / \lvert t \rvert$$. Set $$y = B \lvert x \rvert - \lvert x \rvert$$. Thus $$y$$ is nonzero and has non-negative components, so all components of $$B y$$ are $$ > 0$$. Set $$z := B \lvert x \rvert$$. Then

$$
B z - z = B y.
$$

By the property of $$B y$$ just mentioned, there exists $$\lambda > 1$$ such that

$$
B z > \lambda z.
$$

As above, $$z$$ has all components positive, and all eigenvalues of $$B$$ have modulus $$\leqslant 1$$. Applying $$B$$ repeatedly to the last inequality gives a contradiction.

So equality holds: $$\lvert t \rvert \, \lvert x \rvert = A \lvert x \rvert$$, and $$\lvert x \rvert$$ is an eigenvector of $$A$$ for $$\lvert t \rvert$$. Hence $$\lvert t \rvert$$ is a real eigenvalue of $$A$$. Since $$t$$ has largest modulus, so does $$\lvert t \rvert$$, and $$\lvert t \rvert > 0$$ (because $$A$$ has at least one nonzero eigenvalue).

</details>

<details markdown="1">
<summary>Problem 5</summary>

**(a)** Label the marked points, clockwise, by $$A_1, A_2, \ldots, A_6$$. Clearly $$A_1$$ must be joined to $$A_2$$, $$A_6$$ or $$A_4$$.

- If $$A_1$$ is joined to $$A_4$$, then $$A_2$$ must be joined to $$A_3$$ and $$A_5$$ to $$A_6$$.
- If $$A_1$$ is joined to $$A_2$$, then either $$A_6$$ is joined to $$A_5$$ and $$A_3$$ to $$A_4$$, or $$A_6$$ is joined to $$A_3$$ and $$A_5$$ to $$A_4$$.
- Similarly, if $$A_1$$ is joined to $$A_6$$, then either $$A_2$$ is joined to $$A_3$$ and $$A_4$$ to $$A_5$$, or $$A_2$$ is joined to $$A_5$$ and $$A_3$$ to $$A_4$$.

Thus there are 5 ways in all.

<figure class="thtt-fig">
  <img src="{{ '/public/olympic-sinh-vien-viet-nam/figures/osv2018-ds-bai5-nam-cach-en.svg' | relative_url }}" alt="Supplemental figure: the five ways to join six points on a circle by three chords that do not cross">
  <figcaption>Supplemental figure: the five ways to split 6 points into three pairs so that the three chords do not cross.</figcaption>
</figure>

**(b)** Let $$X$$ be the set of 3 points labelled $$1, 2, 3$$ and $$Y$$ the set of the other 3 points. We show that there exist 3 chords without common points, each joining a point of $$X$$ to a point of $$Y$$. Such a joining meets the requirement, because the sum of the numbers corresponding to these 3 chords is $$4 + 5 + 6 - 1 - 2 - 3 = 9$$.

- Clearly some point of $$X$$ is adjacent to a point of $$Y$$ (two consecutive points going clockwise). Draw the chord joining these 2 points and remove these 2 marked points together with the chord. This leaves 4 marked points on the circle and corresponding subsets $$X'$$, $$Y'$$, each with 2 marked points.
- Arguing similarly, some point of $$X'$$ is adjacent to a point of $$Y'$$ on the circle with the previous 2 points removed. Draw the chord joining these 2 points, and also the chord joining the remaining 2 points. Now restore the original chord. Clearly the 3 chords drawn are pairwise without common points.

This solves the problem.

</details>

<p class="mp-credit">Source: Proceedings of the 26th Mathematics Olympiad for University and High School Students, Quảng Bình, 2018, official exam and solutions, Algebra Division A. A few misprints in the solutions of the proceedings have been corrected, and some reasoning steps have been spelled out.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article figure.thtt-fig img{max-width:100%;height:auto}
</style>

---
layout: page
title: "Vietnam Student Mathematics Olympiad 2018, Algebra Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2018-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2018, Algebra Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 26th Mathematics Olympiad for University and High School Students, Quảng Bình, 2018 &middot; Official exam &middot; Algebra, Division B &middot; 5 problems &middot; 180 minutes
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Algebra Division B paper consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below. Problems 2 and 4 are the same as in the Algebra Division A paper, and part (a) of Problem 5 is the same as in Division A.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$a$$ be a real number and $$n > 0$$ an integer. Consider the $$n \times n$$ matrix

$$
A = \begin{pmatrix}
a & 0 & \ldots & 0 & n - 1 \\
0 & a & \ldots & 0 & n - 2 \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & \ldots & a & 1 \\
n - 1 & n - 2 & \ldots & 1 & a
\end{pmatrix}.
$$

Compute the determinant of $$A$$ in the cases

(a) $$n = 4$$;

(b) $$n = 2018$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** A model of population migration between an urban area and a rural area is studied, with the following rule: every year, $$50\%$$ of the rural population moves to the urban area and, at the same time, $$25\%$$ of the urban population moves to the rural area. Let $$x$$ and $$y$$ be the rural and urban populations at the initial time ($$x, y > 0$$).

(a) What are the rural and urban populations after $$k$$ years?

(b) Suppose that initially the rural and urban populations are equal. Can the urban population ever exceed $$80\%$$ of the total population of the two areas? Explain your answer.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let

$$
A = \begin{pmatrix} 2 & 2 & 2 & -3 \\ 6 & 1 & 1 & -4 \\ 1 & 6 & 1 & -4 \\ 1 & 1 & 6 & -4 \end{pmatrix}.
$$

(a) Compute $$A^4$$;

(b) Prove that the following two systems of equations have the same solution set in $$\mathbb{R}^4$$,

$$
A x = 0, \tag{1}
$$

$$
(A + A^2 + A^3 + A^4) x = 0. \tag{2}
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

(b) The points are labelled in order by $$1, 2, \ldots, 6$$. Each chord joining two of the points is assigned the absolute value of the difference of the labels at its endpoints. Choose 3 chords, pairwise without common endpoints, and add the numbers assigned to them. What is the largest value of this sum?
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Denote the matrix whose determinant is to be computed by

$$
A_n = \begin{pmatrix}
a & 0 & \ldots & 0 & n - 1 \\
0 & a & \ldots & 0 & n - 2 \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & \ldots & a & 1 \\
n - 1 & n - 2 & \ldots & 1 & a
\end{pmatrix}.
$$

**(a)** A direct computation gives $$\lvert A_4 \rvert = a^4 - 14 a^2$$.

**(b)** Expanding along the first column gives

$$
\lvert A_n \rvert = a \lvert A_{n-1} \rvert + (-1)^{n-1} (n - 1) \lvert B \rvert,
$$

where

$$
\lvert B \rvert = \begin{vmatrix}
0 & \ldots & 0 & n - 1 \\
a & \ldots & 0 & n - 2 \\
\vdots & \ddots & \vdots & \vdots \\
0 & \ldots & a & 1
\end{vmatrix}_{(n-1) \times (n-1)} = (-1)^{n-2} (n - 1) a^{n-2}.
$$

Hence

$$
\begin{aligned}
\lvert A_n \rvert
&= a \lvert A_{n-1} \rvert - (n - 1)^2 a^{n-2}
= a^n - a^{n-2} \sum_{i=1}^{n-1} i^2 \\
&= a^n - \frac{1}{6} a^{n-2} (n - 1) n (2n - 1).
\end{aligned}
$$

Thus $$\lvert A_{2018} \rvert = a^{2018} - 1009 \cdot 1345 \cdot 2017 \, a^{2016} = a^{2018} - 2\,737\,280\,785 \, a^{2016}$$.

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

**(a)** We have

$$
A^2 = \begin{pmatrix} 15 & 15 & -10 & -10 \\ 15 & 15 & -10 & -10 \\ 35 & 10 & -15 & -15 \\ 10 & 35 & -15 & -15 \end{pmatrix}, \qquad
A^3 = \begin{pmatrix} 100 & -25 & -25 & -25 \\ 100 & -25 & -25 & -25 \\ 100 & -25 & -25 & -25 \\ 200 & -50 & -50 & -50 \end{pmatrix}.
$$

From this one computes $$A^4 = 0$$.

**(b) Method 1.**

- Clearly every solution of $$A x = 0$$ is a solution of the other system.
- Conversely, let the vector $$x$$ be a solution of system (2). Since $$A^4 = 0$$,

$$
(A + A^2 + A^3 + A^4) x = (A + A^2 + A^3) x = (E + A + A^2) A x = 0,
$$

where $$E$$ is the identity matrix.
- We show that $$E + A + A^2$$ is invertible. Since $$A^4 = 0$$,

$$
(E - A)(E + A + A^2 + A^3) = E - A^4 = E,
$$

so $$(E - A)^{-1} = E + A + A^2 + A^3$$. Also $$A + A^2$$ is nilpotent (since $$(A + A^2)^2 = A^2 + 2A^3$$ and $$(A + A^2)^4 = 0$$), so $$E + A + A^2$$ is invertible.
- Therefore $$A x = 0$$.

**(b) Method 2.**

- A direct computation gives

$$
A + A^2 + A^3 = \begin{pmatrix} 117 & -8 & -33 & -38 \\ 121 & -9 & -34 & -39 \\ 136 & -9 & -39 & -44 \\ 211 & -14 & -59 & -69 \end{pmatrix}.
$$

- Solving the system gives the solutions $$\left( \frac{1}{2} x_4,\, \frac{1}{2} x_4,\, \frac{1}{2} x_4,\, x_4 \right)$$.
- Solving $$A x = 0$$ gives the same solutions $$\left( \frac{1}{2} x_4,\, \frac{1}{2} x_4,\, \frac{1}{2} x_4,\, x_4 \right)$$.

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

**(b)** Three chords that are pairwise without common endpoints use all 6 points, so the labels at the six endpoints are $$1, 2, \ldots, 6$$. The sum of the numbers assigned to the chords is

$$
S = \lvert a - x \rvert + \lvert b - y \rvert + \lvert c - z \rvert,
$$

where $$a, b, c, x, y, z$$ are the numbers $$1, 2, \ldots, 6$$. This sum is largest when $$a, b, c$$ are largest and $$x, y, z$$ are smallest.

Conclusion: $$\max S = 9$$, attained when $$x = 1$$, $$y = 2$$, $$z = 3$$, $$a = 4$$, $$b = 5$$, $$c = 6$$, for instance with the three chords joining $$1$$ to $$6$$, $$2$$ to $$5$$ and $$3$$ to $$4$$.

</details>

<p class="mp-credit">Source: Proceedings of the 26th Mathematics Olympiad for University and High School Students, Quảng Bình, 2018, official exam and solutions, Algebra Division B. A few misprints in the solutions of the proceedings have been corrected, and some reasoning steps have been spelled out.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
.mp-article figure.thtt-fig img{max-width:100%;height:auto}
</style>

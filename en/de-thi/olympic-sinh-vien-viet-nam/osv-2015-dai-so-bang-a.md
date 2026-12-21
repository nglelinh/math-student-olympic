---
layout: page
title: "Vietnam Student Mathematics Olympiad 2015, Algebra Division A"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2015-dai-so-bang-a/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2015, Algebra Division A</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 23rd Vietnam National Student Mathematics Olympiad, University of Economics – Hue University, 13–19 April 2015 &middot; Official exam &middot; Algebra, Division A &middot; 5 problems (Problems 3–7 of the unified 7-problem sheet)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 2015 competition was the first edition to split participants into Divisions A and B. In Algebra (180 minutes), a unified 7-problem sheet was issued: **Division A** students solved Problems **3, 4, 5, 6, 7** (numbered Problems 1–5 below with original numbering noted). Source: [2015 Official Proceedings (Vietnam Mathematical Society)](https://www.vms.org.vn/storage/attachments/OTSV2015_Ky_yeu.pdf).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1 (Unified Problem 3).** Let $$\mathbb{R}[X]$$ be the vector space of real polynomials in one variable, and let $$D : \mathbb{R}[X] \to \mathbb{R}[X]$$ be the differentiation operator $$D(f) = f'$$. Prove that there does not exist an $$\mathbb{R}$$-linear map $$d : \mathbb{R}[X] \to \mathbb{R}[X]$$ such that $$d^2 = D$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2 (Unified Problem 4).** Suppose every point in the plane is colored either blue or red. Prove that there always exists a rectangle whose four vertices have the same color.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3 (Unified Problem 5).** For each natural number $$n$$, define
$$\binom{x}{n} = \frac{x(x - 1)\cdots(x - n + 1)}{n!}, \qquad \binom{x}{0} = 1.$$
1. Prove that for every polynomial $$P(x)$$ of degree $$n$$, there exist coefficients $$c_0, \dots, c_n$$ such that
$$P(x) = c_0 \binom{x}{n} + c_1 \binom{x}{n - 1} + \cdots + c_{n - 1} \binom{x}{1} + c_n.$$
2. Let $$(a_n)_{n \geq 0}$$ be a sequence of real numbers such that for all $$n \geq 0$$,
$$\sum_{i=0}^{2015} (-1)^i \binom{2015}{i} a_{n + i} = 0.$$
Prove that there exists a polynomial $$P(x)$$ such that $$P(n) = a_n$$ for all $$n \geq 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4 (Unified Problem 6).** Snow White distributes $$3$$ liters of milk into the cups of the seven dwarfs. Before dinner, they play a game: the first dwarf pours all of his milk equally into the cups of the other six dwarfs (leaving his cup empty); next, the second dwarf pours all the milk currently in his cup equally into the cups of the other six dwarfs; and so on in order. After the seventh dwarf pours all of his milk equally into the other six cups, everyone finds that his cup contains the exact amount of milk Snow White originally gave him. How much milk did each dwarf initially receive?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5 (Unified Problem 7).** A club-building course has $$n$$ students who form clubs $$C_1, \dots, C_m$$ according to three rules: every club consists only of students in the course; every club has an odd number of members; and any two distinct clubs share an even number of members. Number the students $$1, \dots, n$$ and define the $$m \times n$$ incidence matrix $$A$$ by $$a_{ij} = 1$$ if student $$j \in C_i$$ and $$0$$ otherwise.
1. Prove that $$\det(A A^t)$$ is an odd integer.
2. Prove that $$m \leq n$$ (at most $$n$$ such clubs can be formed).
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1 (Unified Problem 3)</summary>

Suppose an $$\mathbb{R}$$-linear map $$d : \mathbb{R}[X] \to \mathbb{R}[X]$$ satisfies $$d^2 = D$$. Then $$d$$ commutes with $$D$$ and $$D^2$$, so the $$2$$-dimensional subspace $$V = \ker(D^2) = \{aX + b : a, b \in \mathbb{R}\}$$ is invariant under both $$d$$ and $$D$$. Letting $$\delta, \Delta$$ be the restrictions of $$d, D$$ to $$V$$, we have $$\delta^4 = \Delta^2 = 0$$, so $$\delta$$ is nilpotent on the $$2$$-dimensional space $$V$$. By Cayley–Hamilton, $$\delta^2 = 0$$, hence $$\Delta = 0$$, contradicting $$D(X) = 1 \neq 0$$.

</details>

<details markdown="1">
<summary>Solution to Problem 2 (Unified Problem 4)</summary>

Consider a grid of $$3$$ horizontal lines and $$9$$ vertical lines. Each vertical line has $$3$$ grid points, giving $$2^3 = 8$$ possible color patterns. By the pigeonhole principle, two vertical lines share the exact same color pattern; among the $$3$$ points on one of them, at least $$2$$ share a color, forming a monochromatic rectangle with the matching pair on the other vertical line.

</details>

<details markdown="1">
<summary>Solution to Problem 3 (Unified Problem 5)</summary>

1. Since $$\deg \binom{x}{k} = k$$ for $$k = 0, \dots, n$$, the polynomials $$\left\{\binom{x}{0}, \dots, \binom{x}{n}\right\}$$ form a basis of $$\mathbb{R}_n[x]$$, so every degree-$$n$$ polynomial is a unique linear combination of them.
2. Let $$(\Delta a)_n = a_{n+1} - a_n$$. Induct on $$m \geq 1$$ to show $$(\Delta^m a)_n = 0$$ implies $$a_n = P(n)$$ for some polynomial $$P$$ of degree $$\leq m - 1$$. The base case $$m = 1$$ gives a constant sequence. For the inductive step, $$b_n = a_{n+1} - a_n$$ satisfies $$\Delta^{m-1} b = 0$$, so $$b_n = Q(n) = \sum_{k=0}^{m-2} d_k \binom{n}{k}$$ by part 1. Setting $$P(x) = a_0 + \sum_{k=0}^{m-2} d_k \binom{x}{k + 1}$$ gives $$P(x + 1) - P(x) = Q(x)$$ and $$P(0) = a_0$$, hence $$P(n) = a_n$$ for all $$n \geq 0$$.

</details>

<details markdown="1">
<summary>Solution to Problem 4 (Unified Problem 6)</summary>

Let $$x_1, \dots, x_7$$ be the initial amounts ($$\sum x_k = 3$$), and let $$y_k$$ be the milk dwarf $$k$$ receives before his turn ($$y_1 = 0$$). After dwarf $$7$$ empties his cup, he has $$0$$, so $$x_7 = 0$$. Setting $$S_k = x_k + y_k$$ (the amount dwarf $$k$$ pours out), comparing turns $$k$$ and $$k + 1$$ gives $$y_{k+1} = y_k + \frac{S_k}{6}$$ and $$x_k = x_{k+1} + \frac{S_{k+1}}{6}$$, which implies $$S_{k+1} = S_k = S$$ is constant for all $$k$$. Thus $$x_k = (7 - k)\frac{S}{6}$$, and $$\sum_{k=1}^7 x_k = 21 \cdot \frac{S}{6} = 3 \implies \frac{S}{6} = \frac{1}{7}$$. Hence the initial amounts are **$$\frac{6}{7}, \frac{5}{7}, \frac{4}{7}, \frac{3}{7}, \frac{2}{7}, \frac{1}{7}, 0$$** liters.

</details>

<details markdown="1">
<summary>Solution to Problem 5 (Unified Problem 7)</summary>

1. The entry $$(A A^t)_{ik} = \lvert C_i \cap C_k \rvert$$ is odd for $$i = k$$ and even for $$i \neq k$$, so $$A A^t \equiv I_m \pmod{2}$$. Hence $$\det(A A^t) \equiv \det(I_m) = 1 \pmod{2}$$ is odd.
2. Since $$\det(A A^t) \neq 0$$, we have $$m = \operatorname{rank}(A A^t) \leq \operatorname{rank}(A) \leq n$$.

</details>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
</style>

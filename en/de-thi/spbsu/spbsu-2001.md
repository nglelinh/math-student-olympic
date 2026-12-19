---
layout: page
title: "SPbSU / St. Petersburg Mathematical Society Student Contest 2001–2002"
lang: en
permalink: /en/de-thi/spbsu/spbsu-2001/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/spbsu/' | relative_url }}">SPbSU</a> / <strong>SPbSU 2001–2002</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      SPbSU / St. Petersburg Mathematical Society Student Contest &middot; Deadline: 20 February 2002 &middot; 10 problems
      <br><span lang="ru">Студенческий конкурс решения задач 2001–2002 гг.</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

This is a research-style take-home mathematics contest for students of St. Petersburg State University (SPbSU), held under the auspices of the St. Petersburg Mathematical Society. Only the problem statements were published; there is no official solutions booklet.

**Organization &amp; rules:**
- **Eligibility &amp; prizes:** Open to students of all years (first-year results evaluated separately). Teams of up to 3 students are permitted. The St. Petersburg Mathematical Society forms the jury and awards monetary prizes to the winners. Solutions to any subset of problems (even a single problem or individual parts of multi-part problems) are accepted.
- **Deadline:** 20 February 2002 (submissions to K. P. Kokhas, Dept. of Analysis; M. A. Vsemirnov; A. I. Generalov, Dept. of Algebra; or left at the POMI RAS chancellery, Fontanka Embankment 27, addressed to M. A. Vsemirnov).

**Official winners (from the Society archive):**
- **1st prize:** Ekaterina Sopkina.
- **2nd prize:** Fedor Petrov.
- **Special freshman prize:** Vladimir Viro.
- **Special acknowledgment:** The organizing committee expresses gratitude to 1st-year PhD student M. A. Langovoy, who participated out of competition.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** *Periodic rational map.*

The rational map of the plane to itself given by $$f(x, y) = \bigl(1/y,\ x(1 + y)\bigr)$$ has period $$5$$, i.e., its fifth iterate is the identity map. Does there exist a (non-identity) rational transformation of the plane with integer coefficients that has period $$7$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** *Roots of a complex polynomial and its derivative.*

Let $$P$$ be a polynomial of degree $$n$$ with complex coefficients, and let $$A = (a_1, \ldots, a_n)^\mathsf{T}$$ be the column vector of its roots (in arbitrary order). Form a new vector $$B = (b_1, \ldots, b_{n-1}, \beta)^\mathsf{T}$$, where $$b_1, \ldots, b_{n-1}$$ are the roots of the derivative $$P'$$ and $$\beta = \sum a_i / n = \sum b_j / (n - 1)$$. It is known that for any polynomial, the roots of its derivative lie in the convex hull of the roots of the polynomial itself. Hence there exists a stochastic matrix $$M$$ (i.e., a matrix of nonnegative real numbers with all row sums equal to $$1$$) whose last row is $$(1/n, 1/n, \ldots, 1/n)$$ such that $$B = MA$$. Prove that $$M$$ can be chosen to be doubly stochastic, i.e., with all column sums also equal to $$1$$:

(A) for $$n = 3$$;

(B) for $$n = 4$$;

(C) for arbitrary $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** *Planar projection of a collection of skew lines.*

Given an $$m \times n$$ matrix $$P$$ consisting of zeros and ones, find necessary and/or sufficient conditions for the existence of a collection of lines $$a_1, \ldots, a_m$$, $$b_1, \ldots, b_n$$ in $$\mathbb{R}^3$$ whose projections onto the $$xy$$-plane are the lines $$x = 1, \ldots, x = m$$ and $$y = 1, \ldots, y = n$$, respectively, such that above the point $$(i, j)$$ the line $$a_i$$ passes above $$b_j$$ if $$P_{ij} = 1$$, and below $$b_j$$ if $$P_{ij} = 0$$.

*(The original PDF includes a geometric crossing diagram illustrating the matrix below:)*

$$
\begin{pmatrix}
0 & 1 & 0 \\
1 & 0 & 1 \\
0 & 1 & 0
\end{pmatrix}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** *Decomposable skew-symmetric functions.*

A function of three variables $$F : \mathbb{R}^3 \to \mathbb{R}$$ is called *skew-symmetric* if it satisfies $$F(x, y, z) = -F(y, x, z) = -F(x, z, y)$$. The alternation operator

$$
\operatorname{Alt}(F)(x, y, z) = F(x, y, z) + F(y, z, x) + F(z, x, y) - F(y, x, z) - F(z, y, x) - F(x, z, y)
$$

turns any function into a skew-symmetric one.

A skew-symmetric function is called *completely decomposable* if it is obtained by alternating a function of the form $$f(x)g(y)h(z)$$ for some single-variable functions $$f, g, h$$.

A skew-symmetric function is called *partially decomposable* if it is obtained by alternating a function of the form $$f(x, y)g(z)$$ for some two-variable function $$f$$ and single-variable function $$g$$.

(A) Prove that an analytic function $$F$$ is completely decomposable if and only if it satisfies the identity

$$
F(x_1, x_2, x_5) F(x_3, x_4, x_5) - F(x_1, x_3, x_5) F(x_2, x_4, x_5) + F(x_1, x_4, x_5) F(x_2, x_3, x_5) = 0.
$$

(B) Give an example of a non-analytic function that satisfies this identity but is not completely decomposable.

(C) Formulate and prove an analogous criterion for *partial decomposability* of skew-symmetric functions.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** *Completely unimodal pseudo-Boolean functions.*

A pseudo-Boolean function (PBF) of $$n$$ variables is a labeling of the vertices of the $$n$$-dimensional cube, i.e., a bijection $$\{0, 1\}^n \to \{1, 2, \ldots, 2^n\}$$. Call a PBF *completely unimodal* if it has a unique local minimum on every two-dimensional face of the cube. (For example, a function taking values $$1234$$ on consecutive vertices of a square has this property, whereas $$1324$$ does not: both $$1$$ and $$2$$ are local minima.)

*(The original PDF includes a diagram of a completely unimodal PBF of dimension $$3$$ with cube vertices labeled $$1$$–$$8$$: bottom face $$1, 2, 3, 8$$ in cyclic order; top vertices directly above them are $$6$$ above $$1$$, $$5$$ above $$2$$, $$4$$ above $$3$$, and $$7$$ above $$8$$.)*

(A) Find the number $$b_n$$ of completely unimodal pseudo-Boolean functions for small dimensions (say, $$n = 3, 4, 5$$).

(B) Find the asymptotics (or some upper/lower asymptotic bounds) for $$b_n$$ as $$n \to \infty$$.

In both parts, you may count up to symmetries of the cube or without factoring out symmetries; if symmetries are factored out, explicitly specify the group used.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** *A loop in the space of knots.*

The original PDF includes a diagram showing a continuous deformation of the figure-eight knot $$K$$ into its mirror image $$K'$$, i.e., a continuous map $$f : [0, 1] \times S^1 \to \mathbb{R}^3$$ whose values at the endpoints $$0$$ and $$1$$ of the first argument are the knots $$K$$ and $$K'$$, respectively.

Taking mirror images of all knots in this deformation yields a map $$\bar{f} : [0, 1] \times S^1 \to \mathbb{R}^3$$ deforming $$K'$$ back to $$K$$. Combining $$f$$ and $$\bar{f}$$ gives a closed loop in the space of knots $$g : S^1 \times S^1 \to \mathbb{R}^3$$. *(Note: the original PDF misprints $$\bar{f}$$ as $$f'$$ here.)* Can this loop be contracted to a point: does there exist a continuous map $$G : D^2 \times S^1 \to \mathbb{R}^3$$ whose restriction to the boundary $$S^1$$ of the disk $$D^2$$ coincides with $$g$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** *Polynomials over finite fields.*

(A) Factor the polynomial

$$
\sum_{k=0}^{(p-1)/2} \binom{2k}{k} x^k
$$

over $$\mathbb{Z}/p\mathbb{Z}$$ (where $$p$$ is an odd prime).

(B) Let $$p$$ be a prime with $$p \equiv 1 \pmod{6}$$. Prove that the polynomial

$$
G(x) = \sum_{k=0}^{(p-1)/3} \frac{(3k)!}{(k!)^3} x^k
$$

has no roots in $$\mathbb{Z}/p\mathbb{Z}$$.

(C) Is it true that $$G(x)$$ factors into quadratic factors over $$\mathbb{Z}/p\mathbb{Z}$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** *A ratio of gamma functions.*

Consider the function

$$
I(p) = \frac{\Gamma(2 - p)\Gamma(3p)}{(p\Gamma(p))^2}, \qquad 0 < p < 1.
$$

(A) Prove that $$I(p)$$ is a convex function.

(B) Is it true that the minimum of $$I(p)$$ is attained at $$p = 1/2$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 9.** *Primitive matrices.*

Recall that $$GL(2, \mathbb{Z})$$ is the group of $$2 \times 2$$ integer matrices with determinant $$\pm 1$$. A matrix $$M \in GL(2, \mathbb{Z})$$ is called *primitive* if there do not exist an integer $$n \geqslant 2$$ and a matrix $$K \in GL(2, \mathbb{Z})$$ such that $$M = K^n$$.

(A) Determine whether the following matrices are primitive:

$$
\begin{pmatrix} 5 & 3 \\ 2 & 1 \end{pmatrix}, \qquad
\begin{pmatrix} 33 & 10 \\ 10 & 3 \end{pmatrix}, \qquad
\begin{pmatrix} 27 & 5 \\ 11 & 2 \end{pmatrix}.
$$

(B) Find some sufficient and/or necessary conditions for primitivity.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10.** *Minimization of a functional.*

For each $$b \geqslant 1$$, let $$C_b$$ denote the set of all functions $$f \in C[0, 1]$$ such that $$1 \leqslant f(x) \leqslant b$$ for all $$x \in [0, 1]$$. Set

$$
G(b) = \inf_{f \in C_b} \int_0^1 \frac{\int_0^x f(t)\,dt}{f(x)}\,dx.
$$

(A) For each $$b \geqslant 1$$, find upper and/or lower bounds for $$G(b)$$.

(B) Find the exact value of $$G(b)$$.
</div>

<p class="mp-credit">Source: “Студенческий конкурс решения задач 2001–2002 гг.” — St. Petersburg Mathematical Society, POMI RAS, Mathematics and Mechanics Faculty of SPbSU, 2001. Official archive: <a href="https://mathsoc.spb.ru/konkurs/">https://mathsoc.spb.ru/konkurs/</a> (file <code>konk01.pdf</code>). No official solutions booklet was published. English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

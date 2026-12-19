---
layout: page
title: "IMC 2016, Day 2 (28 July 2016)"
lang: en
permalink: /en/de-thi/imc/imc-2016-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2016, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, 28 July 2016 &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 5 problems, numbered from 1 to 5. The problems and the official solutions of all 5 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$(x_1, x_2, \ldots)$$ be a sequence of positive real numbers satisfying $$\sum_{n=1}^{\infty} \frac{x_n}{2n - 1} = 1$$. Prove that

$$
\sum_{k=1}^{\infty} \sum_{n=1}^{k} \frac{x_n}{k^2} \le 2.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Today, Ivan the Confessor prefers continuous functions $$f : [0, 1] \to \mathbb{R}$$ satisfying $$f(x) + f(y) \ge \lvert x - y \rvert$$ for all pairs $$x, y \in [0, 1]$$. Find the minimum of $$\int_0^1 f$$ over all preferred functions.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$n$$ be a positive integer, and denote by $$\mathbb{Z}_n$$ the ring of integers modulo $$n$$. Suppose that there exists a function $$f : \mathbb{Z}_n \to \mathbb{Z}_n$$ satisfying the following three properties:

(i) $$f(x) \neq x$$,

(ii) $$f(f(x)) = x$$,

(iii) $$f(f(f(x + 1) + 1) + 1) = x$$ for all $$x \in \mathbb{Z}_n$$.

Prove that $$n \equiv 2 \pmod 4$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$k$$ be a positive integer. For each nonnegative integer $$n$$, let $$f(n)$$ be the number of solutions $$(x_1, \ldots, x_k) \in \mathbb{Z}^k$$ of the inequality $$\lvert x_1 \rvert + \cdots + \lvert x_k \rvert \le n$$. Prove that for every $$n \ge 1$$, we have $$f(n - 1)f(n + 1) \le f(n)^2$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$A$$ be a $$n \times n$$ complex matrix whose eigenvalues have absolute value at most $$1$$. Prove that

$$
\lVert A^n \rVert \le \frac{n}{\ln 2} \lVert A \rVert^{n-1}.
$$

(Here $$\lVert B \rVert = \sup_{\lVert x \rVert \le 1} \lVert Bx \rVert$$ for every $$n \times n$$ matrix $$B$$ and $$\lVert x \rVert = \sqrt{\sum_{i=1}^{n} \lvert x_i \rvert^2}$$ for every complex vector $$x \in \mathbb{C}^n$$.)
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by Gerhard J. Woeginger, The Netherlands.*

**Solution.** By interchanging the sums,

$$
\sum_{k=1}^{\infty} \sum_{n=1}^{k} \frac{x_n}{k^2} = \sum_{1 \le n \le k} \frac{x_n}{k^2} = \sum_{n=1}^{\infty} \left( x_n \sum_{k=n}^{\infty} \frac{1}{k^2} \right).
$$

Then we use the upper bound

$$
\sum_{k=n}^{\infty} \frac{1}{k^2} \le \sum_{k=n}^{\infty} \frac{1}{k^2 - \frac{1}{4}} = \sum_{k=n}^{\infty} \left(\frac{1}{k - \frac{1}{2}} - \frac{1}{k + \frac{1}{2}}\right) = \frac{1}{n - \frac{1}{2}}
$$

and get

$$
\sum_{k=1}^{\infty} \sum_{n=1}^{k} \frac{x_n}{k^2} = \sum_{n=1}^{\infty} \left( x_n \sum_{k=n}^{\infty} \frac{1}{k^2} \right) < \sum_{n=1}^{\infty} \left( x_n \cdot \frac{1}{n - \frac{1}{2}} \right) = 2 \sum_{n=1}^{\infty} \frac{x_n}{2n - 1} = 2.
$$
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by Fedor Petrov, St. Petersburg State University.*

**Solution.** The minimum of $$\int_0^1 f$$ is $$\frac{1}{4}$$.

Applying the condition with $$0 \le x \le \frac{1}{2}$$, $$y = x + \frac{1}{2}$$ we get

$$
f(x) + f\!\left(x + \tfrac{1}{2}\right) \ge \tfrac{1}{2}.
$$

By integrating,

$$
\int_0^1 f(x)\,\mathrm{d}x = \int_0^{1/2} \left(f(x) + f\!\left(x + \tfrac{1}{2}\right)\right)\mathrm{d}x \ge \int_0^{1/2} \tfrac{1}{2}\,\mathrm{d}x = \tfrac{1}{4}.
$$

On the other hand, the function $$f(x) = \left\lvert x - \tfrac{1}{2} \right\rvert$$ satisfies the conditions because

$$
\lvert x - y \rvert = \left\lvert \left(x - \tfrac{1}{2}\right) + \left(\tfrac{1}{2} - y\right) \right\rvert \le \left\lvert x - \tfrac{1}{2} \right\rvert + \left\lvert \tfrac{1}{2} - y \right\rvert = f(x) + f(y),
$$

and establishes

$$
\int_0^1 f(x)\,\mathrm{d}x = \int_0^{1/2} \left(\tfrac{1}{2} - x\right)\mathrm{d}x + \int_{1/2}^1 \left(x - \tfrac{1}{2}\right)\mathrm{d}x = \frac{1}{8} + \frac{1}{8} = \frac{1}{4}.
$$
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by Ander Lamaison Vidarte, Berlin Mathematical School, Germany.*

**Solution.** From property (ii) we can see that $$f$$ is surjective, so $$f$$ is a permutation of the elements in $$\mathbb{Z}_n$$, and its order is at most $$2$$. Therefore, the permutation $$f$$ is the product of disjoint transpositions of the form $$(x, f(x))$$. Property (i) yields that this permutation has no fixed point, so $$n$$ is even, and the number of transpositions is precisely $$n/2$$.

Consider the permutation $$g(x) = f(x + 1)$$. If $$g$$ was odd then $$g \circ g \circ g$$ also would be odd. But property (iii) ensures that $$g \circ g \circ g$$ is the identity which is even. So $$g$$ cannot be odd; $$g$$ must be even. The cyclic permutation $$h(x) = x - 1$$ has order $$n$$, an even number, so $$h$$ is odd. Then $$f(x) = (g \circ h)(x)$$ is odd. Since $$f$$ is the product of $$n/2$$ transpositions, this shows that $$n/2$$ must be odd, so $$n \equiv 2 \pmod 4$$.

*Remark.* There exists a function with properties (i)–(iii) for every $$n \equiv 2 \pmod 4$$. For $$n = 2$$ take $$f(1) = 2, f(2) = 1$$. Here we outline a possible construction for $$n \ge 6$$.

Let $$n = 4k + 2$$, take a regular polygon with $$k + 2$$ sides, and divide it into $$k$$ triangles with $$k - 1$$ diagonals. Draw a circle that intersects each side and each diagonal twice; altogether we have $$4k + 2$$ intersections. Label the intersection points clockwise around the circle. On every side and diagonal we have two intersections; let $$f$$ send them to each other.

This function $$f$$ obviously satisfies properties (i) and (ii). For every $$x$$ we either have $$f(x + 1) = x$$ or the effect of adding $$1$$ and taking $$f$$ three times is going around the three sides of a triangle, so this function satisfies property (iii).
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by Esteban Arreaga, Renan Finder and José Madrid, IMPA, Rio de Janeiro.*

**Solution 1.** We prove by induction on $$k$$. If $$k = 1$$ then we have $$f(n) = 2n + 1$$ and the statement immediately follows from the AM–GM inequality.

Assume that $$k \ge 2$$ and the statement is true for $$k - 1$$. Let $$g(m)$$ be the number of integer solutions of $$\lvert x_1 \rvert + \cdots + \lvert x_{k-1} \rvert \le m$$; by the induction hypothesis $$g(m - 1)g(m + 1) \le g(m)^2$$ holds; this can be transformed to

$$
\frac{g(0)}{g(1)} \le \frac{g(1)}{g(2)} \le \frac{g(2)}{g(3)} \le \cdots.
$$

For any integer constant $$c$$, the inequality $$\lvert x_1 \rvert + \cdots + \lvert x_{k-1} \rvert + \lvert c \rvert \le n$$ has $$g(n - \lvert c \rvert)$$ integer solutions. Therefore, we have the recurrence relation

$$
f(n) = \sum_{c=-n}^{n} g(n - \lvert c \rvert) = g(n) + 2g(n - 1) + \cdots + 2g(0).
$$

It follows that

$$
\begin{aligned}
\frac{f(n - 1)}{f(n)}
&= \frac{g(n - 1) + 2g(n - 2) + \cdots + 2g(0)}{g(n) + 2g(n - 1) + \cdots + 2g(1) + 2g(0)} \\
&\le \frac{g(n) + g(n - 1) + \bigl(g(n - 1) + \cdots + 2g(0) + 2 \cdot 0\bigr)}{g(n + 1) + g(n) + \bigl(g(n) + \cdots + 2g(1) + 2g(0)\bigr)} = \frac{f(n)}{f(n + 1)}
\end{aligned}
$$

as required.

**Solution 2.** We first compute the generating function for $$f(n)$$:

$$
\sum_{n=0}^{\infty} f(n) q^n = \sum_{(x_1, x_2, \ldots, x_k) \in \mathbb{Z}^k} \sum_{c=0}^{\infty} q^{\lvert x_1 \rvert + \lvert x_2 \rvert + \cdots + \lvert x_k \rvert + c} = \left(\sum_{x \in \mathbb{Z}} q^{\lvert x \rvert}\right)^k \frac{1}{1 - q} = \frac{(1 + q)^k}{(1 - q)^{k+1}}.
$$

For each $$a = 0, 1, \ldots$$ denote by $$g_a(n)$$ ($$n = 0, 1, 2, \ldots$$) the coefficients in the following expansion:

$$
\frac{(1 + q)^a}{(1 - q)^{k+1}} = \sum_{n=0}^{\infty} g_a(n) q^n.
$$

So it is clear that $$g_{a+1}(n) = g_a(n) + g_a(n - 1)$$ ($$n \ge 1$$), $$g_a(0) = 1$$. Call a sequence of positive numbers $$g(0), g(1), g(2), \ldots$$ *good* if $$\frac{g(n-1)}{g(n)}$$ ($$n = 1, 2, \ldots$$) is an increasing sequence. It is straightforward to check that $$g_0$$ is good:

$$
g_0(n) = \binom{k + n}{k}, \qquad \frac{g_0(n - 1)}{g_0(n)} = \frac{n}{k + n}.
$$

If $$g$$ is a good sequence then a new sequence $$g'$$ defined by $$g'(0) = g(0)$$, $$g'(n) = g(n) + g(n - 1)$$ ($$n \ge 1$$) is also good:

$$
\frac{g'(n - 1)}{g'(n)} = \frac{g(n - 1) + g(n - 2)}{g(n) + g(n - 1)} = \frac{1 + \frac{g(n-2)}{g(n-1)}}{1 + \frac{g(n)}{g(n-1)}},
$$

where we define $$g(-1) = 0$$. Thus we see that each of the sequences $$g_1, g_2, \ldots, g_k = f$$ are good. So the desired inequality holds.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by Ian Morris and Fedor Petrov, St. Petersburg State University.*

**Solution 1.** Let $$r = \lVert A \rVert$$. We have to prove $$\lVert A^n \rVert \le \frac{n}{\ln 2} r^{n-1}$$.

As is well-known, the matrix norm satisfies $$\lVert XY \rVert \le \lVert X \rVert \cdot \lVert Y \rVert$$ for any matrices $$X, Y$$, and as a simple consequence, $$\lVert A^k \rVert \le \lVert A \rVert^k = r^k$$ for every positive integer $$k$$.

Let $$\chi(t) = (t - \lambda_1)(t - \lambda_2) \cdots (t - \lambda_n) = t^n + c_1 t^{n-1} + \cdots + c_n$$ be the characteristic polynomial of $$A$$. From Vieta's formulas we get

$$
\lvert c_k \rvert = \left\lvert \sum_{1 \le i_1 < \cdots < i_k \le n} \lambda_{i_1} \cdots \lambda_{i_k} \right\rvert \le \sum_{1 \le i_1 < \cdots < i_k \le n} \lvert \lambda_{i_1} \cdots \lambda_{i_k} \rvert \le \binom{n}{k} \qquad (k = 1, 2, \ldots, n).
$$

By the Cayley–Hamilton theorem we have $$\chi(A) = 0$$, so

$$
\lVert A^n \rVert = \lVert c_1 A^{n-1} + \cdots + c_n I \rVert \le \sum_{k=1}^{n} \binom{n}{k} \lVert A^{n-k} \rVert \le \sum_{k=1}^{n} \binom{n}{k} r^{n-k} = (1 + r)^n - r^n.
$$

Combining this with the trivial estimate $$\lVert A^n \rVert \le r^n$$, we have

$$
\lVert A^n \rVert \le \min\bigl(r^n, (1 + r)^n - r^n\bigr).
$$

Let $$r_0 = \frac{1}{\sqrt[n]{2} - 1}$$; it is easy to check that the two bounds are equal if $$r = r_0$$, moreover

$$
r_0 = \frac{1}{e^{\ln 2 / n} - 1} < \frac{n}{\ln 2}.
$$

For $$r \le r_0$$ apply the trivial bound:

$$
\lVert A^n \rVert \le r^n \le r_0 \cdot r^{n-1} < \frac{n}{\ln 2} r^{n-1}.
$$

For $$r > r_0$$ we have

$$
\lVert A^n \rVert \le (1 + r)^n - r^n = r^{n-1} \cdot \frac{(1 + r)^n - r^n}{r^{n-1}}.
$$

Notice that the function $$f(r) = \frac{(1 + r)^n - r^n}{r^{n-1}}$$ is decreasing because the numerator has degree $$n - 1$$ and all coefficients are positive, so

$$
\frac{(1 + r)^n - r^n}{r^{n-1}} < \frac{(1 + r_0)^n - r_0^n}{r_0^{n-1}} = r_0 \bigl((1 + 1/r_0)^n - 1\bigr) = r_0 < \frac{n}{\ln 2},
$$

so $$\lVert A^n \rVert < \frac{n}{\ln 2} r^{n-1}$$.

**Solution 2.** We will use the following facts which are easy to prove:

- For any square matrix $$A$$ there exists a unitary matrix $$U$$ such that $$UAU^{-1}$$ is upper-triangular.
- For any matrices $$A, B$$ we have $$\lVert A \rVert \le \lVert (A \mid B) \rVert$$ and $$\lVert B \rVert \le \lVert (A \mid B) \rVert$$ where $$(A \mid B)$$ is the matrix whose columns are the columns of $$A$$ and the columns of $$B$$.
- For any matrices $$A, B$$ we have $$\lVert A \rVert \le \left\lVert \binom{A}{B} \right\rVert$$ and $$\lVert B \rVert \le \left\lVert \binom{A}{B} \right\rVert$$ where $$\binom{A}{B}$$ is the matrix whose rows are the rows of $$A$$ and the rows of $$B$$.
- Adding a zero row or a zero column to a matrix does not change its norm.

We will prove a stronger inequality

$$
\lVert A^n \rVert \le n \lVert A \rVert^{n-1}
$$

for any $$n \times n$$ matrix $$A$$ whose eigenvalues have absolute value at most $$1$$. We proceed by induction on $$n$$. The case $$n = 1$$ is trivial. Without loss of generality we can assume that the matrix $$A$$ is upper-triangular. So we have

$$
A = \begin{pmatrix}
a_{11} & a_{12} & \cdots & a_{1n} \\
0 & a_{22} & \cdots & a_{2n} \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & a_{nn}
\end{pmatrix}.
$$

Note that the eigenvalues of $$A$$ are precisely the diagonal entries. We split $$A$$ as the sum of $$3$$ matrices, $$A = X + Y + Z$$ as follows:

$$
X = \begin{pmatrix}
a_{11} & 0 & \cdots & 0 \\
0 & 0 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & 0
\end{pmatrix}, \quad
Y = \begin{pmatrix}
0 & a_{12} & \cdots & a_{1n} \\
0 & 0 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & 0
\end{pmatrix}, \quad
Z = \begin{pmatrix}
0 & 0 & \cdots & 0 \\
0 & a_{22} & \cdots & a_{2n} \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & a_{nn}
\end{pmatrix}.
$$

Denote by $$A'$$ the matrix obtained from $$A$$ by removing the first row and the first column:

$$
A' = \begin{pmatrix}
a_{22} & \cdots & a_{2n} \\
\vdots & \ddots & \vdots \\
0 & \cdots & a_{nn}
\end{pmatrix}.
$$

We have $$\lVert X \rVert \le 1$$ because $$\lvert a_{11} \rvert \le 1$$. We also have

$$
\lVert A' \rVert = \lVert Z \rVert \le \lVert Y + Z \rVert \le \lVert A \rVert.
$$

Now we decompose $$A^n$$ as follows:

$$
A^n = X A^{n-1} + (Y + Z) A^{n-1}.
$$

We substitute $$A = X + Y + Z$$ in the second term and expand the parentheses. Because of the following identities:

$$
Y^2 = 0, \qquad YX = 0, \qquad ZY = 0, \qquad ZX = 0
$$

only the terms $$YZ^{n-1}$$ and $$Z^n$$ survive. So we have

$$
A^n = X A^{n-1} + (Y + Z) Z^{n-1}.
$$

By the induction hypothesis we have $$\lVert A'^{n-1} \rVert \le (n - 1) \lVert A' \rVert^{n-2}$$, hence $$\lVert Z^{n-1} \rVert \le (n - 1) \lVert Z \rVert^{n-2} \le (n - 1) \lVert A \rVert^{n-2}$$. Therefore

$$
\lVert A^n \rVert \le \lVert X A^{n-1} \rVert + \lVert (Y + Z) Z^{n-1} \rVert \le \lVert A \rVert^{n-1} + (n - 1) \lVert Y + Z \rVert \lVert A \rVert^{n-2} \le n \lVert A \rVert^{n-1}.
$$
</details>

<p class="mp-credit">Source: IMC 2016, Blagoevgrad, Bulgaria, Day 2, July 28, 2016, official problems and solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

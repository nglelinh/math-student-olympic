---
layout: page
title: "IMC 1994, Day 2 (30 July 1994)"
lang: en
permalink: /en/de-thi/imc/imc-1994-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1994, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      1st International Mathematics Competition for University Students (IMC) &middot; Plovdiv, Bulgaria &middot; Day 2, 30 July 1994 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper of the very first IMC (Plovdiv, Bulgaria, 30 July 1994) consists of 6 problems, numbered from 1 to 6. The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** *(14 points)* Let $$f \in C^1[a, b]$$, $$f(a) = 0$$ and suppose that $$\lambda \in \mathbb{R}$$, $$\lambda > 0$$, is such that

$$
\lvert f'(x) \rvert \leqslant \lambda \lvert f(x) \rvert
$$

for all $$x \in [a, b]$$. Is it true that $$f(x) = 0$$ for all $$x \in [a, b]$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** *(14 points)* Let $$f : \mathbb{R}^2 \to \mathbb{R}$$ be given by $$f(x, y) = (x^2 - y^2)e^{-x^2 - y^2}$$.

a) Prove that $$f$$ attains its minimum and its maximum.

b) Determine all points $$(x, y)$$ such that $$\frac{\partial f}{\partial x}(x, y) = \frac{\partial f}{\partial y}(x, y) = 0$$ and determine for which of them $$f$$ has global or local minimum or maximum.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** *(14 points)* Let $$f$$ be a real-valued function with $$n + 1$$ derivatives at each point of $$\mathbb{R}$$. Show that for each pair of real numbers $$a, b$$, $$a < b$$, such that

$$
\ln\!\left(\frac{f(b) + f'(b) + \cdots + f^{(n)}(b)}{f(a) + f'(a) + \cdots + f^{(n)}(a)}\right) = b - a
$$

there is a number $$c$$ in the open interval $$(a, b)$$ for which

$$
f^{(n+1)}(c) = f(c).
$$

Note that $$\ln$$ denotes the natural logarithm.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** *(18 points)* Let $$A$$ be an $$n \times n$$ diagonal matrix with characteristic polynomial

$$
(x - c_1)^{d_1}(x - c_2)^{d_2}\cdots(x - c_k)^{d_k},
$$

where $$c_1, c_2, \ldots, c_k$$ are distinct (which means that $$c_1$$ appears $$d_1$$ times on the diagonal, $$c_2$$ appears $$d_2$$ times on the diagonal, etc. and $$d_1 + d_2 + \cdots + d_k = n$$). Let $$V$$ be the space of all $$n \times n$$ matrices $$B$$ such that $$AB = BA$$. Prove that the dimension of $$V$$ is

$$
d_1^2 + d_2^2 + \cdots + d_k^2.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** *(18 points)* Let $$x_1, x_2, \ldots, x_k$$ be vectors of $$m$$-dimensional Euclidean space, such that $$x_1 + x_2 + \cdots + x_k = 0$$. Show that there exists a permutation $$\pi$$ of the integers $$\{1, 2, \ldots, k\}$$ such that

$$
\left\lVert \sum_{i=1}^n x_{\pi(i)} \right\rVert \leqslant \left(\sum_{i=1}^k \lVert x_i \rVert^2\right)^{1/2} \quad \text{for each } n = 1, 2, \ldots, k.
$$

Note that $$\lVert \cdot \rVert$$ denotes the Euclidean norm.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** *(22 points)* Find

$$
\lim_{N \to \infty} \frac{\ln^2 N}{N} \sum_{k=2}^{N-2} \frac{1}{\ln k \cdot \ln(N - k)}.
$$

Note that $$\ln$$ denotes the natural logarithm.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

Yes. Assume that there is $$y \in (a, b]$$ such that $$f(y) \neq 0$$. Without loss of generality we have $$f(y) > 0$$. In view of the continuity of $$f$$ there exists $$c \in [a, y)$$ such that $$f(c) = 0$$ and $$f(x) > 0$$ for $$x \in (c, y]$$. For $$x \in (c, y]$$ we have $$\lvert f'(x) \rvert \leqslant \lambda f(x)$$. This implies that the function $$g(x) = \ln f(x) - \lambda x$$ is not increasing in $$(c, y]$$ because of

$$
g'(x) = \frac{f'(x)}{f(x)} - \lambda \leqslant 0.
$$

Thus $$\ln f(x) - \lambda x \geqslant \ln f(y) - \lambda y$$ and $$f(x) \geqslant e^{\lambda x - \lambda y} f(y)$$ for $$x \in (c, y]$$. Thus

$$
0 = f(c) = f(c + 0) \geqslant e^{\lambda c - \lambda y} f(y) > 0
$$

— a contradiction. Hence one has $$f(x) = 0$$ for all $$x \in [a, b]$$.

</details>

<details markdown="1">
<summary>Problem 2</summary>

We have $$f(1, 0) = e^{-1}$$, $$f(0, 1) = -e^{-1}$$ and $$te^{-t} \leqslant 2e^{-2}$$ for $$t \geqslant 2$$. Therefore

$$
\lvert f(x, y) \rvert \leqslant (x^2 + y^2)e^{-x^2 - y^2} \leqslant 2e^{-2} < e^{-1}
$$

for $$(x, y) \notin M = \{(u, v) : u^2 + v^2 \leqslant 2\}$$ and $$f$$ cannot attain its minimum and its maximum outside $$M$$. Part a) follows from the compactness of $$M$$ and the continuity of $$f$$.

Let $$(x, y)$$ be a point from part b). From $$\frac{\partial f}{\partial x}(x, y) = 2x(1 - x^2 + y^2)e^{-x^2 - y^2}$$ we get

$$
x(1 - x^2 + y^2) = 0. \tag{1}
$$

Similarly

$$
y(1 + x^2 - y^2) = 0. \tag{2}
$$

All solutions $$(x, y)$$ of the system (1), (2) are $$(0, 0)$$, $$(0, 1)$$, $$(0, -1)$$, $$(1, 0)$$ and $$(-1, 0)$$. One has $$f(1, 0) = f(-1, 0) = e^{-1}$$ and $$f$$ has global maximum at the points $$(1, 0)$$ and $$(-1, 0)$$. One has $$f(0, 1) = f(0, -1) = -e^{-1}$$ and $$f$$ has global minimum at the points $$(0, 1)$$ and $$(0, -1)$$. The point $$(0, 0)$$ is not an extrema point because of $$f(x, 0) = x^2 e^{-x^2} > 0$$ if $$x \neq 0$$ and $$f(0, y) = -y^2 e^{-y^2} < 0$$ if $$y \neq 0$$.

</details>

<details markdown="1">
<summary>Problem 3</summary>

Set $$g(x) = \bigl(f(x) + f'(x) + \cdots + f^{(n)}(x)\bigr)e^{-x}$$. From the assumption one gets $$g(a) = g(b)$$. Then there exists $$c \in (a, b)$$ such that $$g'(c) = 0$$. Replacing in the last equality $$g'(x) = \bigl(f^{(n+1)}(x) - f(x)\bigr)e^{-x}$$ we finish the proof.

</details>

<details markdown="1">
<summary>Problem 4</summary>

Set $$A = (a_{ij})_{i,j=1}^n$$, $$B = (b_{ij})_{i,j=1}^n$$, $$AB = (x_{ij})_{i,j=1}^n$$ and $$BA = (y_{ij})_{i,j=1}^n$$. Then $$x_{ij} = a_{ii} b_{ij}$$ and $$y_{ij} = a_{jj} b_{ij}$$. Thus $$AB = BA$$ is equivalent to $$(a_{ii} - a_{jj})b_{ij} = 0$$ for $$i, j = 1, 2, \ldots, n$$. Therefore $$b_{ij} = 0$$ if $$a_{ii} \neq a_{jj}$$ and $$b_{ij}$$ may be arbitrary if $$a_{ii} = a_{jj}$$. The number of indices $$(i, j)$$ for which $$a_{ii} = a_{jj} = c_m$$ for some $$m = 1, 2, \ldots, k$$ is $$d_m^2$$. This gives the desired result.

</details>

<details markdown="1">
<summary>Problem 5</summary>

We define $$\pi$$ inductively. Set $$\pi(1) = 1$$. Assume $$\pi$$ is defined for $$i = 1, 2, \ldots, n$$ and also

$$
\left\lVert \sum_{i=1}^n x_{\pi(i)} \right\rVert^2 \leqslant \sum_{i=1}^n \lVert x_{\pi(i)} \rVert^2. \tag{1}
$$

Note (1) is true for $$n = 1$$. We choose $$\pi(n + 1)$$ in a way that (1) is fulfilled with $$n + 1$$ instead of $$n$$. Set $$y = \sum_{i=1}^n x_{\pi(i)}$$ and $$A = \{1, 2, \ldots, k\} \setminus \{\pi(i) : i = 1, 2, \ldots, n\}$$. Assume that $$(y, x_r) > 0$$ for all $$r \in A$$. Then $$\left(y, \sum_{r \in A} x_r\right) > 0$$ and in view of $$y + \sum_{r \in A} x_r = 0$$ one gets $$-(y, y) > 0$$, which is impossible. Therefore there is $$r \in A$$ such that

$$
(y, x_r) \leqslant 0. \tag{2}
$$

Put $$\pi(n + 1) = r$$. Then using (2) and (1) we have

$$
\begin{aligned}
\left\lVert \sum_{i=1}^{n+1} x_{\pi(i)} \right\rVert^2 &= \lVert y + x_r \rVert^2 = \lVert y \rVert^2 + 2(y, x_r) + \lVert x_r \rVert^2 \leqslant \lVert y \rVert^2 + \lVert x_r \rVert^2 \\
&\leqslant \sum_{i=1}^n \lVert x_{\pi(i)} \rVert^2 + \lVert x_r \rVert^2 = \sum_{i=1}^{n+1} \lVert x_{\pi(i)} \rVert^2,
\end{aligned}
$$

which verifies (1) for $$n + 1$$. Thus we define $$\pi$$ for every $$n = 1, 2, \ldots, k$$. Finally from (1) we get

$$
\left\lVert \sum_{i=1}^n x_{\pi(i)} \right\rVert^2 \leqslant \sum_{i=1}^n \lVert x_{\pi(i)} \rVert^2 \leqslant \sum_{i=1}^k \lVert x_i \rVert^2.
$$

</details>

<details markdown="1">
<summary>Problem 6</summary>

Obviously

$$
A_N = \frac{\ln^2 N}{N} \sum_{k=2}^{N-2} \frac{1}{\ln k \cdot \ln(N - k)} \geqslant \frac{\ln^2 N}{N} \cdot \frac{N - 3}{\ln^2 N} = 1 - \frac{3}{N}. \tag{1}
$$

Take $$M$$, $$2 \leqslant M < N/2$$. Then using that $$\frac{1}{\ln k \cdot \ln(N - k)}$$ is decreasing in $$[2, N/2]$$ and the symmetry with respect to $$N/2$$ one gets

$$
\begin{aligned}
A_N &= \frac{\ln^2 N}{N} \left\{\sum_{k=2}^M + \sum_{k=M+1}^{N-M-1} + \sum_{k=N-M}^{N-2}\right\} \frac{1}{\ln k \cdot \ln(N - k)} \\
&\leqslant \frac{\ln^2 N}{N} \left\{2\,\frac{M - 1}{\ln 2 \cdot \ln(N - 2)} + \frac{N - 2M - 1}{\ln M \cdot \ln(N - M)}\right\} \\
&\leqslant \frac{2}{\ln 2} \cdot \frac{M \ln N}{N} + \left(1 - \frac{2M}{N}\right) \frac{\ln N}{\ln M} + O\!\left(\frac{1}{\ln N}\right).
\end{aligned}
$$

Choose $$M = \left\lfloor \frac{N}{\ln^2 N} \right\rfloor + 1$$ to get

$$
A_N \leqslant \left(1 - \frac{2}{\ln^2 N}\right) \frac{\ln N}{\ln N - 2\ln\ln N} + O\!\left(\frac{1}{\ln N}\right) \leqslant 1 + O\!\left(\frac{\ln\ln N}{\ln N}\right). \tag{2}
$$

Estimates (1) and (2) give

$$
\lim_{N \to \infty} \frac{\ln^2 N}{N} \sum_{k=2}^{N-2} \frac{1}{\ln k \cdot \ln(N - k)} = 1.
$$

</details>
</article>

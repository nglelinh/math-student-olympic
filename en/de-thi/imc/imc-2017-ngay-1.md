---
layout: page
title: "IMC 2017, Day 1 (2 August 2017)"
lang: en
permalink: /en/de-thi/imc/imc-2017-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2017, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 1, 2 August 2017 &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper consists of 5 problems, numbered from 1 to 5. The problems and the official solutions of all 5 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Determine all complex numbers $$\lambda$$ for which there exist a positive integer $$n$$ and a real $$n \times n$$ matrix $$A$$ such that $$A^2 = A^T$$ and $$\lambda$$ is an eigenvalue of $$A$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$f : \mathbb{R} \to (0, \infty)$$ be a differentiable function, and suppose that there exists a constant $$L > 0$$ such that

$$
\vert f'(x) - f'(y)\vert \leqslant L\vert x - y\vert
$$

for all $$x, y$$. Prove that

$$
\bigl(f'(x)\bigr)^2 < 2Lf(x)
$$

holds for all $$x$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** For any positive integer $$m$$, denote by $$P(m)$$ the product of positive divisors of $$m$$ (e.g. $$P(6) = 36$$). For every positive integer $$n$$ define the sequence

$$
a_1(n) = n, \qquad a_{k+1}(n) = P(a_k(n)) \quad (k = 1, 2, \ldots, 2016).
$$

Determine whether for every set $$S \subseteq \{1, 2, \ldots, 2017\}$$, there exists a positive integer $$n$$ such that the following condition is satisfied:

> For every $$k$$ with $$1 \leqslant k \leqslant 2017$$, the number $$a_k(n)$$ is a perfect square if and only if $$k \in S$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** There are $$n$$ people in a city, and each of them has exactly $$1000$$ friends (friendship is always symmetric). Prove that it is possible to select a group $$S$$ of people such that at least $$n/2017$$ persons in $$S$$ have exactly two friends in $$S$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$k$$ and $$n$$ be positive integers with $$n \geqslant k^2 - 3k + 4$$, and let

$$
f(z) = z^{n-1} + c_{n-2} z^{n-2} + \cdots + c_0
$$

be a polynomial with complex coefficients such that

$$
c_0 c_{n-2} = c_1 c_{n-3} = \cdots = c_{n-2} c_0 = 0.
$$

Prove that $$f(z)$$ and $$z^n - 1$$ have at most $$n - k$$ common roots.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by Alexandr Bolbot, Novosibirsk State University.*

**Solution.** By taking squares,

$$
A^4 = (A^2)^2 = (A^T)^2 = (A^2)^T = (A^T)^T = A,
$$

so

$$
A^4 - A = 0;
$$

it follows that all eigenvalues of $$A$$ are roots of the polynomial $$X^4 - X$$.

The roots of $$X^4 - X = X(X^3 - 1)$$ are $$0$$, $$1$$ and $$\dfrac{-1 \pm \sqrt{3} i}{2}$$. In order to verify that these values are possible, consider the matrices

$$
A_0 = (0), \qquad A_1 = (1), \qquad
A_2 = \begin{pmatrix} -\frac{1}{2} & \frac{\sqrt{3}}{2} \\ -\frac{\sqrt{3}}{2} & -\frac{1}{2} \end{pmatrix}, \qquad
A_4 = \begin{pmatrix}
0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & -\frac{1}{2} & \frac{\sqrt{3}}{2} \\
0 & 0 & -\frac{\sqrt{3}}{2} & -\frac{1}{2}
\end{pmatrix}.
$$

The numbers $$0$$ and $$1$$ are the eigenvalues of the $$1 \times 1$$ matrices $$A_0$$ and $$A_1$$, respectively. The numbers $$\dfrac{-1 \pm \sqrt{3} i}{2}$$ are the eigenvalues of $$A_2$$; it is easy to check that

$$
A_2^2 = \begin{pmatrix} -\frac{1}{2} & -\frac{\sqrt{3}}{2} \\ \frac{\sqrt{3}}{2} & -\frac{1}{2} \end{pmatrix} = A_2^T.
$$

The matrix $$A_4$$ establishes all the four possible eigenvalues in a single matrix.

*Remark.* The matrix $$A_2$$ represents a rotation by $$2\pi/3$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by Jan Šustek, University of Ostrava.*

**Solution.** Notice that $$f'$$ satisfies the Lipschitz property, so $$f'$$ is continuous and therefore locally integrable.

Consider an arbitrary $$x \in \mathbb{R}$$ and let $$d = f'(x)$$. We need to prove $$f(x) > \dfrac{d^2}{2L}$$.

If $$d = 0$$ then the statement is trivial.

If $$d > 0$$ then the condition provides $$f'(x - t) \geqslant d - Lt$$; this estimate is positive for $$0 \leqslant t < \frac{d}{L}$$. By integrating over that interval,

$$
f(x) > f(x) - f\bigl(x - \tfrac{d}{L}\bigr) = \int_0^{d/L} f'(x - t)\,dt \geqslant \int_0^{d/L} (d - Lt)\,dt = \frac{d^2}{2L}.
$$

If $$d < 0$$ then apply $$f'(x + t) \leqslant d + Lt = -\vert d\vert + Lt$$ and repeat the same argument as

$$
f(x) > f(x) - f\bigl(x + \tfrac{\vert d\vert}{L}\bigr) = \int_0^{\vert d\vert/L} \bigl(-f'(x + t)\bigr)\,dt \geqslant \int_0^{\vert d\vert/L} (\vert d\vert - Lt)\,dt = \frac{d^2}{2L}.
$$
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by Matko Ljulj, University of Zagreb.*

**Solution.** We prove that the answer is **yes**; for every $$S \subseteq \{1, 2, \ldots, 2017\}$$ there exists a suitable $$n$$. Specifically, $$n$$ can be a power of $$2$$: $$n = 2^{w_1}$$ with some nonnegative integer $$w_1$$. Write $$a_k(n) = 2^{w_k}$$; then

$$
2^{w_{k+1}} = a_{k+1}(n) = P(a_k(n)) = P(2^{w_k}) = 1 \cdot 2 \cdot 4 \cdots 2^{w_k} = 2^{\frac{w_k(w_k + 1)}{2}},
$$

so

$$
w_{k+1} = \frac{w_k(w_k + 1)}{2}.
$$

The proof will be completed if we prove that for each choice of $$S$$ there exists an initial value $$w_1$$ such that $$w_k$$ is even if and only if $$k \in S$$.

**Lemma.** Suppose that the sequences $$(b_1, b_2, \ldots)$$ and $$(c_1, c_2, \ldots)$$ satisfy $$b_{k+1} = \dfrac{b_k(b_k + 1)}{2}$$ and $$c_{k+1} = \dfrac{c_k(c_k + 1)}{2}$$ for $$k \geqslant 1$$, and $$c_1 = b_1 + 2^m$$. Then for each $$k = 1, \ldots, m$$ we have

$$
c_k \equiv b_k + 2^{m - k + 1} \pmod{2^{m - k + 2}}.
$$

As an immediate corollary, we have $$b_k \equiv c_k \pmod{2}$$ for $$1 \leqslant k \leqslant m$$ and $$b_{m+1} \equiv c_{m+1} + 1 \pmod{2}$$.

*Proof.* We prove this by induction. For $$k = 1$$ we have $$c_1 = b_1 + 2^m$$, so the statement holds.

Suppose the statement is true for some $$k < m$$, then for $$k + 1$$ we have

$$
\begin{aligned}
c_{k+1} &= \frac{c_k(c_k + 1)}{2} \equiv \frac{(b_k + 2^{m-k+1})(b_k + 2^{m-k+1} + 1)}{2} \\
&= \frac{b_k^2 + 2^{m-k+2} b_k + 2^{2m-2k+2} + b_k + 2^{m-k+1}}{2} \\
&= \frac{b_k(b_k + 1)}{2} + 2^{m-k} + 2^{m-k+1} b_k + 2^{2m-2k+1} \\
&\equiv \frac{b_k(b_k + 1)}{2} + 2^{m-k} \pmod{2^{m-k+1}},
\end{aligned}
$$

therefore $$c_{k+1} \equiv b_{k+1} + 2^{m-(k+1)+1} \pmod{2^{m-(k+1)+2}}$$.

Going back to the solution of the problem, for every $$1 \leqslant m \leqslant 2017$$ we construct inductively a sequence $$(v_1, v_2, \ldots)$$ such that $$v_{k+1} = \dfrac{v_k(v_k + 1)}{2}$$, and for every $$1 \leqslant k \leqslant m$$, $$v_k$$ is even if and only if $$k \in S$$.

For $$m = 1$$ we can choose $$v_1 = 0$$ if $$1 \in S$$ or $$v_1 = 1$$ if $$1 \notin S$$. If we already have such a sequence $$(v_1, v_2, \ldots)$$ for a positive integer $$m$$, we can choose either the same sequence or choose $$v'_1 = v_1 + 2^m$$ and apply the same recurrence $$v'_{k+1} = \dfrac{v'_k(v'_k + 1)}{2}$$. By the Lemma, we have $$v_k \equiv v'_k \pmod{2}$$ for $$k \leqslant m$$, while $$v_{m+1}$$ and $$v'_{m+1}$$ have opposite parities; hence, either the sequence $$(v_k)$$ or the sequence $$(v'_k)$$ satisfies the condition for $$m + 1$$.

Repeating this process for $$m = 1, 2, \ldots, 2017$$, we obtain a suitable sequence $$(w_k)$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by Rooholah Majdodin and Fedor Petrov, St. Petersburg State University.*

**Solution.** Let $$d = 1000$$ and let $$0 < p < 1$$. Choose the set $$S$$ randomly such that each person is selected with probability $$p$$, independently from the others.

The probability that a certain person is selected for $$S$$ and knows exactly two members of $$S$$ is

$$
q = \binom{d}{2} p^3 (1 - p)^{d-2}.
$$

Choose $$p = 3/(d + 1)$$ (this is the value of $$p$$ for which $$q$$ is maximal); then

$$
q = \binom{d}{2} \left(\frac{3}{d + 1}\right)^3 \left(\frac{d - 2}{d + 1}\right)^{d-2} = \frac{27d(d - 1)}{2(d + 1)^3} \left(1 + \frac{3}{d - 2}\right)^{-(d-2)} > \frac{27d(d - 1)}{2(d + 1)^3} \cdot e^{-3} > \frac{1}{2017}.
$$

Hence, the expected number of persons in $$S$$ with exactly two friends in $$S$$ is $$nq > \dfrac{n}{2017}$$, so there exists a choice for $$S$$ with more than $$\dfrac{n}{2017}$$ such persons *(note: the official PDF briefly writes $$E\vert S\vert = nq$$ as a shorthand for the expectation of the count of good persons in $$S$$)*.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by Vsevolod Lev and Fedor Petrov, St. Petersburg State University.*

**Solution.** Let $$M = \{z : z^n = 1\}$$, $$A = \{z \in M : f(z) \neq 0\}$$ and $$A^{-1} = \{z^{-1} : z \in A\}$$. We have to prove $$\vert A\vert \geqslant k$$.

**Claim.** $$A \cdot A^{-1} = M$$. That is, for any $$\eta \in M$$, there exist some elements $$a, b \in A$$ such that $$ab^{-1} = \eta$$.

*Proof.* As is well-known, for every integer $$m$$,

$$
\sum_{z \in M} z^m = \begin{cases} n & \text{if } n \mid m, \\ 0 & \text{otherwise.} \end{cases}
$$

Define $$c_{n-1} = 1$$ and consider

$$
\begin{aligned}
\sum_{z \in M} z^2 f(z) f(\eta z) &= \sum_{z \in M} z^2 \left(\sum_{j=0}^{n-1} c_j z^j\right) \left(\sum_{\ell=0}^{n-1} c_\ell (\eta z)^\ell\right) = \sum_{j=0}^{n-1} \sum_{\ell=0}^{n-1} c_j c_\ell \eta^\ell \sum_{z \in M} z^{j+\ell+2} \\
&= \sum_{j=0}^{n-1} \sum_{\ell=0}^{n-1} c_j c_\ell \eta^\ell \begin{cases} n & \text{if } n \mid j + \ell + 2 \\ 0 & \text{otherwise} \end{cases} = c_{n-1}^2 n + \sum_{j=0}^{n-2} c_j c_{n-2-j} \eta^{n-2-j} n = n \neq 0.
\end{aligned}
$$

Therefore there exists some $$b \in M$$ such that $$f(b) \neq 0$$ and $$f(\eta b) \neq 0$$, i.e. $$b \in A$$, and $$a = \eta b \in A$$, satisfying $$ab^{-1} = \eta$$.

By double-counting the elements of $$M \setminus \{1\}$$, from the Claim we conclude

$$
\vert A\vert(\vert A\vert - 1) \geqslant \vert M \setminus \{1\}\vert = n - 1 \geqslant k^2 - 3k + 3 > (k - 1)(k - 2),
$$

which shows $$\vert A\vert > k - 1$$, hence $$\vert A\vert \geqslant k$$.
</details>

<p class="mp-credit">Source: IMC 2017, Blagoevgrad, Bulgaria, Day 1, August 2, 2017, Questions and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

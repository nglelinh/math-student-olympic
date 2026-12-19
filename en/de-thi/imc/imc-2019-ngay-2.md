---
layout: page
title: "IMC 2019, Day 2 (31 July 2019)"
lang: en
permalink: /en/de-thi/imc/imc-2019-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2019, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, 31 July 2019 &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 5 problems, numbered from 6 to 10. The problems and the official solutions of all 5 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$f, g : \mathbb{R} \longrightarrow \mathbb{R}$$ be continuous functions such that $$g$$ is differentiable. Assume that $$\bigl(f(0) - g'(0)\bigr)\bigl(g'(1) - f(1)\bigr) > 0$$. Show that there exists a point $$c \in (0, 1)$$ such that $$f(c) = g'(c)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Let $$C = \{4, 6, 8, 9, 10, \ldots\}$$ be the set of composite positive integers. For each $$n \in C$$ let $$a_n$$ be the smallest positive integer $$k$$ such that $$k!$$ is divisible by $$n$$. Determine whether the following series converges:

$$
\sum_{n \in C} \left(\frac{a_n}{n}\right)^n. \tag{1}
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Let $$x_1, \ldots, x_n$$ be real numbers. For any set $$I \subset \{1, 2, \ldots, n\}$$ let $$s(I) = \sum_{i \in I} x_i$$. Assume that the function $$I \mapsto s(I)$$ takes on at least $$1.8^n$$ values where $$I$$ runs over all $$2^n$$ subsets of $$\{1, 2, \ldots, n\}$$. Prove that the number of sets $$I \subset \{1, 2, \ldots, n\}$$ for which $$s(I) = 2019$$ does not exceed $$1.7^n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 9.** Determine all positive integers $$n$$ for which there exist $$n \times n$$ real invertible matrices $$A$$ and $$B$$ that satisfy $$AB - BA = B^2 A$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10.** 2019 points are chosen at random, independently, and distributed uniformly in the unit disc $$\{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \leqslant 1\}$$. Let $$C$$ be the convex hull of the chosen points. Which probability is larger: that $$C$$ is a polygon with three vertices, or a polygon with four vertices?
</div>

## Solutions

<details markdown="1">
<summary>Problem 6</summary>

*Proposed by Fereshteh Malek, K. N. Toosi University of Technology.*

**Solution.** Define $$F(x) = \int_0^x f(t)\,dt$$ and let $$h(x) = F(x) - g(x)$$. By the continuity of $$f$$ we have $$F' = f$$, so $$h' = f - g'$$.

The assumption can be re-written as $$h'(0)\bigl(-h'(1)\bigr) > 0$$, so $$h'(0)$$ and $$h'(1)$$ have opposite signs. Then, by the Mean Value Theorem for Derivatives (Darboux property of derivatives) it follows that there is a point $$c$$ between $$0$$ and $$1$$ where $$h'(c) = 0$$, so $$f(c) = g'(c)$$.
</details>

<details markdown="1">
<summary>Problem 7</summary>

*Proposed by Orif Ibrogimov, ETH Zurich and National University of Uzbekistan.*

**Solution.** The series (1) converges. We will show that $$\dfrac{a_n}{n} \leqslant \dfrac{2}{3}$$ for $$n > 4$$; then the geometric series $$\sum \bigl(\frac{2}{3}\bigr)^n$$ majorizes (1).

**Case 1:** $$n$$ has at least two distinct prime divisors. Then $$n$$ can be factored as $$n = qr$$ with some coprime positive integers $$q, r \geqslant 2$$; without loss of generality we can assume $$q > r$$. Notice that $$q \mid q!$$ and $$r \mid r! \mid q!$$, so $$n = qr \mid q!$$; this shows $$a_n \leqslant q$$ and therefore

$$
\frac{a_n}{n} \leqslant \frac{q}{n} = \frac{1}{r} \leqslant \frac{1}{2}.
$$

**Case 2:** $$n$$ is the square of a prime, $$n = p^2$$ with some prime $$p \geqslant 3$$. From $$p^2 \mid p \cdot 2p \mid (2p)!$$ we obtain $$a_n = 2p$$, so

$$
\frac{a_n}{n} = \frac{2p}{p^2} = \frac{2}{p} \leqslant \frac{2}{3}.
$$

**Case 3:** $$n$$ is a prime power, $$n = p^k$$ with some prime $$p$$ and $$k \geqslant 3$$. Notice that $$n = p^k \mid p \cdot p^2 \cdots p^{k-1}$$, so $$a_n \leqslant p^{k-1}$$ and therefore

$$
\frac{a_n}{n} \leqslant \frac{p^{k-1}}{p^k} = \frac{1}{p} \leqslant \frac{1}{2}.
$$
</details>

<details markdown="1">
<summary>Problem 8</summary>

*Proposed by Fedor Part and Fedor Petrov, St. Petersburg State University.*

**Solution.** Choose distinct sets $$I_1, \ldots, I_A \subset \{1, 2, \ldots, n\}$$ where $$A \geqslant 1.8^n$$ (with pairwise distinct values of $$s(I_a)$$), and let $$J_1, \ldots, J_B \subset \{1, 2, \ldots, n\}$$ be all sets so that $$s(J_i) = 2019$$; for the sake of contradiction, assume that $$B \geqslant 1.7^n$$.

Every set $$I \subset \{1, 2, \ldots, n\}$$ can be identified with a $$0$$–$$1$$ vector of length $$n$$: the $$k$$th coordinate in the vector is $$1$$ if $$k \in I$$. Then $$s(I) = \langle I, X \rangle$$, where $$X = (x_1, \ldots, x_n)$$ and $$\langle \cdot, \cdot \rangle$$ stands for the usual scalar product.

For all ordered pairs $$(a, b) \in \{1, \ldots, A\} \times \{1, \ldots, B\}$$ consider the vector $$I_a - J_b \in \{-1, 0, 1\}^n$$. By the pigeonhole principle, since $$AB \geqslant (1.8 \cdot 1.7)^n = 3.06^n > 3^n$$, there are two distinct pairs $$(a, b)$$ and $$(c, d)$$ such that $$I_a - J_b = I_c - J_d$$. Multiplying this by $$X$$ we get $$s(I_a) - 2019 = s(I_c) - 2019$$; that implies $$a = c$$. But then $$J_b = J_d$$, that is, $$b = d$$, and our pairs coincide. Contradiction.
</details>

<details markdown="1">
<summary>Problem 9</summary>

*Proposed by Karen Keryan, Yerevan State University & American University of Armenia, Yerevan.*

**Solution.** We prove that there exist such matrices $$A$$ and $$B$$ if and only if $$n$$ is even.

**I.** Assume that $$n$$ is odd and some invertible $$n \times n$$ matrices $$A, B$$ satisfy $$AB - BA = B^2 A$$. Hence $$B = A^{-1}(B^2 + B)A$$, so the matrices $$B$$ and $$B^2 + B$$ are similar and therefore have the same eigenvalues. Since $$n$$ is odd, the matrix $$B$$ has a real eigenvalue; denote it by $$\lambda_1$$. Therefore $$\lambda_2 := \lambda_1^2 + \lambda_1$$ is an eigenvalue of $$B^2 + B$$, hence an eigenvalue of $$B$$. Similarly, $$\lambda_3 := \lambda_2^2 + \lambda_2$$ is an eigenvalue of $$B^2 + B$$, hence an eigenvalue of $$B$$. Repeating this process and taking into account that the number of eigenvalues of $$B$$ is finite, there exist numbers $$k \leqslant l$$ so that $$\lambda_{l+1} = \lambda_k$$. Hence

$$
\begin{aligned}
\lambda_{k+1} &= \lambda_k^2 + \lambda_k \\
\lambda_{k+2} &= \lambda_{k+1}^2 + \lambda_{k+1} \\
&\;\;\vdots \\
\lambda_l &= \lambda_{l-1}^2 + \lambda_{l-1} \\
\lambda_k &= \lambda_l^2 + \lambda_l.
\end{aligned}
$$

Adding these equations we get $$\lambda_k^2 + \lambda_{k+1}^2 + \cdots + \lambda_l^2 = 0$$. Taking into account that all $$\lambda_i$$ are real (as $$\lambda_1$$ is real), we have $$\lambda_k = \cdots = \lambda_l = 0$$, which implies that $$B$$ is not invertible, contradiction.

**II.** Now we construct such matrices $$A, B$$ for even $$n$$. Let

$$
A_2 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \quad \text{and} \quad B_2 = \begin{pmatrix} -1 & 1 \\ -1 & -1 \end{pmatrix}.
$$

It is easy to check that the matrices $$A_2, B_2$$ are invertible and satisfy the condition. For $$n = 2k$$ the $$n \times n$$ block matrices

$$
A = \begin{pmatrix}
A_2 & 0 & \cdots & 0 \\
0 & A_2 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & A_2
\end{pmatrix}, \qquad
B = \begin{pmatrix}
B_2 & 0 & \cdots & 0 \\
0 & B_2 & \cdots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \cdots & B_2
\end{pmatrix}
$$

are also invertible and satisfy the condition.
</details>

<details markdown="1">
<summary>Problem 10</summary>

*Proposed by Fedor Petrov, St. Petersburg State University.*

**Solution.** We will show that the quadrilateral has larger probability.

Let $$\mathcal{D} = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \leqslant 1\}$$. Denote the random points by $$X_1, \ldots, X_{2019}$$ and let

$$
\begin{aligned}
p &= P(C \text{ is a triangle with vertices } X_1, X_2, X_3), \\
q &= P(C \text{ is a convex quadrilateral with vertices } X_1, X_2, X_3, X_4).
\end{aligned}
$$

By symmetry we have $$P(C \text{ is a triangle}) = \binom{2019}{3} p$$, $$P(C \text{ is a quadrilateral}) = \binom{2019}{4} q$$, and we need to prove that $$\binom{2019}{4} q > \binom{2019}{3} p$$, or equivalently $$p < \frac{2016}{4} q = 504q$$.

Note that $$p$$ is the average over $$X_1, X_2, X_3$$ of the following expression:

$$
u(X_1, X_2, X_3) = P(X_4 \in \triangle X_1 X_2 X_3) \cdot P(X_5, X_6, \ldots, X_{2019} \in \triangle X_1 X_2 X_3),
$$

and $$q$$ is not less than the average over $$X_1, X_2, X_3$$ of

$$
v(X_1, X_2, X_3) = P(X_1, X_2, X_3, X_4 \text{ form a convex quad.}) \cdot P(X_5, X_6, \ldots, X_{2019} \in \triangle X_1 X_2 X_3).
$$

Thus it suffices to prove that $$u(X_1, X_2, X_3) \leqslant 500v(X_1, X_2, X_3)$$ for all $$X_1, X_2, X_3$$. This reads as $$\operatorname{area}(\triangle X_1 X_2 X_3) \leqslant 500\operatorname{area}(\Omega)$$, where $$\Omega = \{Y \in \mathcal{D} : X_1, X_2, X_3, Y \text{ form a convex quadrilateral}\}$$.

Assume the contrary, i.e., $$\operatorname{area}(\triangle X_1 X_2 X_3) > 500\operatorname{area}(\Omega)$$.

Let the lines $$X_1 X_2, X_1 X_3, X_2 X_3$$ meet the boundary of $$\mathcal{D}$$ at $$A_1, A_2, A_3, B_1, B_2, B_3$$; these lines divide $$\mathcal{D}$$ into 7 regions: the central triangle $$\mathcal{D}_0 = \triangle X_1 X_2 X_3$$, three corner regions $$\mathcal{D}_1, \mathcal{D}_2, \mathcal{D}_3$$ opposite the vertices $$X_1, X_2, X_3$$ respectively, and three side regions $$\mathcal{D}_4, \mathcal{D}_5, \mathcal{D}_6$$ adjacent to the sides $$X_2 X_3, X_1 X_2, X_1 X_3$$ respectively, so that $$\Omega = \mathcal{D}_4 \cup \mathcal{D}_5 \cup \mathcal{D}_6$$. *(The official PDF includes a diagram on page 3 showing this partition of the unit disc $$\mathcal{D}$$ with boundary intersections $$A_1, B_1, A_2, B_2, A_3, B_3$$.)*

By our indirect assumption,

$$
\operatorname{area}(\mathcal{D}_4) + \operatorname{area}(\mathcal{D}_5) + \operatorname{area}(\mathcal{D}_6) = \operatorname{area}(\Omega) < \frac{1}{500}\operatorname{area}(\mathcal{D}_0) < \frac{1}{500}\operatorname{area}(\mathcal{D}) = \frac{\pi}{500}.
$$

From $$\triangle X_1 X_3 B_3 \subset \Omega$$ we get $$X_3 B_3 / X_3 X_2 = \operatorname{area}(\triangle X_1 X_3 B_3) / \operatorname{area}(\triangle X_1 X_2 X_3) < 1/500$$, so $$X_3 B_3 < \frac{1}{500} X_2 X_3 < \frac{1}{250}$$. Similarly, the lengths of the segments $$A_1 X_1, B_1 X_1, A_2 X_2, B_2 X_2, A_3 X_3$$ are less than $$\frac{1}{250}$$ *(note: the official PDF writes $$A_3 X_2$$ as a minor typo for $$A_3 X_3$$)*.

The regions $$\mathcal{D}_1, \mathcal{D}_2, \mathcal{D}_3$$ can be covered by disks with radius $$\frac{1}{250}$$, so

$$
\operatorname{area}(\mathcal{D}_1) + \operatorname{area}(\mathcal{D}_2) + \operatorname{area}(\mathcal{D}_3) < 3 \cdot \frac{\pi}{250^2}.
$$

Finally, it is well-known that the area of any triangle inside the unit disk is at most $$\frac{3\sqrt{3}}{4}$$, so

$$
\operatorname{area}(\mathcal{D}_0) \leqslant \frac{3\sqrt{3}}{4}.
$$

But then

$$
\sum_{i=0}^{6} \operatorname{area}(\mathcal{D}_i) < \frac{3\sqrt{3}}{4} + 3 \cdot \frac{\pi}{250^2} + \frac{\pi}{500} < \operatorname{area}(\mathcal{D}),
$$

contradiction.
</details>

<p class="mp-credit">Source: IMC 2019, Blagoevgrad, Bulgaria, Day 2, July 31, 2019, Questions and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

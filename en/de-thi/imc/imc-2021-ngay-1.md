---
layout: page
title: "IMC 2021, Day 1 (3 August 2021)"
lang: en
permalink: /en/de-thi/imc/imc-2021-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2021, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 1, 3 August 2021 &middot; 4 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper consists of 4 problems, numbered from 1 to 4. The problems and the official solutions of all 4 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$A$$ be a real $$n \times n$$ matrix such that $$A^3 = 0$$.

(a) Prove that there is a unique real $$n \times n$$ matrix $$X$$ that satisfies the equation

$$
X + AX + XA^2 = A.
$$

(b) Express $$X$$ in terms of $$A$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$n$$ and $$k$$ be fixed positive integers, and let $$a$$ be an arbitrary non-negative integer. Choose a random $$k$$-element subset $$X$$ of $$\{1, 2, \ldots, k + a\}$$ uniformly (i.e., all $$k$$-element subsets are chosen with the same probability) and, independently of $$X$$, choose a random $$n$$-element subset $$Y$$ of $$\{1, \ldots, k + n + a\}$$ uniformly.

Prove that the probability

$$
\mathsf{P}\bigl(\min(Y) > \max(X)\bigr)
$$

does not depend on $$a$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** We say that a positive real number $$d$$ is *good* if there exists an infinite sequence $$a_1, a_2, a_3, \ldots \in (0, d)$$ such that for each $$n$$, the points $$a_1, \ldots, a_n$$ partition the interval $$[0, d]$$ into segments of length at most $$1/n$$ each. Find

$$
\sup \bigl\{d \mid d \text{ is good}\bigr\}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a function. Suppose that for every $$\varepsilon > 0$$, there exists a function $$g : \mathbb{R} \to (0, \infty)$$ such that for every pair $$(x, y)$$ of real numbers,

$$
\begin{gathered}
\text{if } \lvert x - y \rvert < \min \bigl\{g(x), g(y)\bigr\}, \\
\text{then } \lvert f(x) - f(y) \rvert < \varepsilon.
\end{gathered}
$$

Prove that $$f$$ is the pointwise limit of a sequence of continuous $$\mathbb{R} \to \mathbb{R}$$ functions, i.e., there is a sequence $$h_1, h_2, \ldots$$ of continuous $$\mathbb{R} \to \mathbb{R}$$ functions such that $$\lim_{n \to \infty} h_n(x) = f(x)$$ for every $$x \in \mathbb{R}$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by Bekhzod Kurbonboev, Institute of Mathematics, Tashkent.*

**Hint:** (a) Multiply the equation by some power of $$A$$ from left and another power of $$A$$ from right.
(b) Substitute repeatedly $$X = A - AX - XA^2$$.

**Solution 1.** First suppose that some matrix $$X$$ satisfies the equation. We can obtain new equations if we multiply the given equation by some power of $$A$$ from left and another power of $$A$$ from right. For example,

$$
\begin{gathered}
A^2(X + AX + XA^2)A^2 \\
= A^2 XA^2 + A^3 \cdot XA^2 \\
{}+ A^2 XA \cdot A^3 \\
= A^2 XA^2.
\end{gathered}
$$

The right-hand side is $$A^2 \cdot A \cdot A^2 = A^3 \cdot A^2 = 0$$, so

$$
\begin{gathered}
A^2 XA^2 = A^2(X + AX + XA^2)A^2 \\
= A^5 = 0. \\
\qquad \text{Similarly,} \\
A^2 X = A^2(X + AX + XA^2) \\
= A^3 = 0 \\
AXA = A(X + AX + XA^2)A \\
= A^3 = 0 \\
XA^2 = (X + AX + XA^2)A^2 \\
= A^3 = 0 \\
AX = A(X + AX + XA^2) \\
= A^2. \\
\qquad \text{Finally} \\
X = A - AX - XA^2 = A - A^2.
\end{gathered}
$$

Hence, no matrix other than $$A - A^2$$ can satisfy the equation.

Note that the argument above does not prove that the matrix $$X = A - A^2$$ satisfies the equation, because the steps cannot be done in reverse order. That must be verified separately. Indeed,

$$
\begin{gathered}
X + AX + XA^2 \\
= (A - A^2) + A(A - A^2) \\
{}+ (A - A^2)A^2 \\
= A - A^4 = A.
\end{gathered}
$$

Hence, $$X = A - A^2$$ is the unique solution of the equation.

**Remark.** By multiplying the equation by $$A^n$$ from left and by $$A^k$$ from right we can get 9 different equations:

$$
\begin{gathered}
\begin{aligned}
&X + AX + XA^2 = A \\
&AX + A^2 X + AXA^2 = A^2 \\
&A^2 X + A^2 XA^2 = 0
\end{aligned} \\
\begin{aligned}
&XA + AXA = A^2 \\
&AXA + A^2 XA = 0 \\
&A^2 XA = 0
\end{aligned} \\
\begin{aligned}
&XA^2 + AXA^2 = 0 \\
&AXA^2 + A^2 XA^2 = 0 \\
&A^2 XA^2 = 0
\end{aligned}
\end{gathered}
$$

These formulas provide a system of linear equations for the nine matrices $$X$$, $$AX$$, $$A^2 X$$, $$XA$$, $$AXA$$, $$A^2 XA$$, $$XA^2$$, $$AXA^2$$ and $$A^2 XA^2$$.

**Solution 2.** We use a different approach to express $$X$$ in terms of $$A$$. If some matrix $$X$$ satisfies the equation then

$$
X = A - AX - XA^2.
$$

Let us substitute this identity in the right-hand side repeatedly until $$X$$ cancels out everywhere. Notice that by the condition $$A^3 = 0$$ we have 

$$
\begin{gathered} A^3 = A^4 = A^5 = A^3 X \\
= XA^4 = AXA^4 = A^3 XA^2 = 0 \end{gathered}
$$ , so

$$
\begin{gathered}
X = A - AX - XA^2 \\
= A - A(A - AX - XA^2) \\
\qquad{} - (A - AX - XA^2)A^2 \\
= A - (A^2 - A^2 X - AXA^2) \\
\qquad{} - (A^3 - AXA^2 - XA^4) \\
= A - A^2 + A^2 X + 2AXA^2 \\
= A - A^2 + A^2(A - AX - XA^2) \\
\qquad{} + 2A(A - AX - XA^2)A^2 \\
= A - A^2 + (A^3 - A^3 X - A^2 XA^2) \\
\qquad + 2(A^4 - A^2 XA^2 - AXA^4) \\
= A - A^2 - 3A^2 XA^2 \\
= A - A^2 \\
\qquad{} - 3A^2(A - AX - XA^2)A^2 \\
= A - A^2 \\
\qquad{} - 3(A^5 - A^3 XA^2 - A^2 XA^4) \\
= A - A^2.
\end{gathered}
$$

To complete the solution, we have to verify that $$X = A - A^2$$ is indeed a solution. This step is the same as in Solution 1.

**Solution 3.** Let $$B = I - A + A^2$$ so that $$B$$ is the inverse of $$I + A$$. Multiplying by $$B$$ from the left, the equation is equivalent to

$$
X + BXA^2 = BA. \tag{1}
$$

Now assume $$X$$ satisfies the equation. Multiplying by $$A^2$$ from the right and using $$A^3 = 0$$ we get $$XA^2 = 0$$. Hence the equation simplifies to $$X = BA = A - A^2$$.

On the other hand, $$X = BA$$ obviously satisfies (1).
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by Fedor Petrov, St. Petersburg State University.*

**Hint:** The sets $$X$$ and $$Y$$ with $$\min(Y) > \max(X)$$ are uniquely determined by $$X \cup Y$$.

**Solution 1.** The number of choices for $$(X, Y)$$ is $$\binom{k + a}{k} \cdot \binom{n + k + a}{n}$$.

The number of such choices with $$\min(Y) > \max(X)$$ is equal to $$\binom{n + k + a}{n + k}$$ since this is the number of choices for the $$n + k$$-element set $$X \cup Y$$ and this union together with the condition $$\min(Y) > \max(X)$$ determines $$X$$ and $$Y$$ uniquely (note in particular that no elements of $$X$$ will be larger than $$k + a$$). Hence the probability is

$$
\begin{gathered}
\frac{\binom{n + k + a}{n + k}}{\binom{k + a}{k} \cdot \binom{n + k + a}{n}} \\
= \frac{1}{\binom{n + k}{k}}
\end{gathered}
$$

where the identity can be seen by expanding the binomial coefficients on both sides into factorials and canceling.

Since the right hand side is independent of $$a$$, the claim follows.

**Solution 2.** Let $$f$$ be the increasing bijection from $$\{1, 2, \ldots, k + a\}$$ to $$\{1, \ldots, k + a + n\} \setminus Y$$. Note that $$\min(Y) > \max(X)$$ if and only if $$\min(Y) > \max(f(X))$$.

Note that

$$
\begin{gathered}
\bigl\{Z_n := Y,\ Z_k := f(X), \\
Z_a := f\bigl(\{1, 2, \ldots, k + a\} \setminus X\bigr)\bigr\}
\end{gathered}
$$

is a random partition of

$$
\{1, \ldots, n + k + a\} = Z_n \sqcup Z_k \sqcup Z_a
$$

into an $$n$$-subset, $$k$$-subset, and $$a$$-subset.

If an $$a$$-subset $$Z_a$$ is fixed, the conditional probability that $$\min(Z_k) > \max(Z_n)$$ always equals $$1/\binom{n + k}{k}$$. Therefore the total probability also equals $$1/\binom{n + k}{k}$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by Josef Tkadlec.*

**Hint:** To get an upper bound, use that some of the gaps after $$n$$ steps are still intact some steps later.

**Solution.** Let $$d^\star = \sup\{d \mid d \text{ is good}\}$$. We will show that $$d^\star = \ln(2) \doteq 0.693$$.

1. $$d^\star \leqslant \ln 2$$:

   Assume that some $$d$$ is good and let $$a_1, a_2, \ldots$$ be the witness sequence.

   Fix an integer $$n$$. By assumption, the prefix $$a_1, \ldots, a_n$$ of the sequence splits the interval $$[0, d]$$ into $$n + 1$$ parts, each of length at most $$1/n$$.

   Let $$0 \leqslant \ell_1 \leqslant \ell_2 \leqslant \cdots \leqslant \ell_{n+1}$$ be the lengths of these parts. Now for each $$k = 1, \ldots, n$$ after placing the next $$k$$ terms $$a_{n+1}, \ldots, a_{n+k}$$, at least $$n + 1 - k$$ of these initial parts remain intact. Hence $$\ell_{n+1-k} \leqslant \frac{1}{n + k}$$. Hence

   $$
   \begin{gathered}
   d = \ell_1 + \cdots + \ell_{n+1} \\
   \leqslant \frac{1}{n} + \frac{1}{n + 1} \\
   {}+ \cdots + \frac{1}{2n}.
   \end{gathered}
   \tag{2}
   $$

   As $$n \to \infty$$, the RHS tends to $$\ln(2)$$ showing that $$d \leqslant \ln(2)$$.

   Hence $$d^\star \leqslant \ln 2$$ as desired.

2. $$d^\star \geqslant \ln 2$$:

   Observe that

   $$
   \begin{gathered}
   \ln 2 = \ln 2n - \ln n \\
   = \sum_{i=1}^{n} \ln(n + i) - \ln(n + i - 1) \\
   = \sum_{i=1}^{n} \ln\biggl(1 + \frac{1}{n + i - 1}\biggr).
   \end{gathered}
   $$

   Interpreting the summands as lengths, we think of the sum as the lengths of a partition of the segment $$[0, \ln 2]$$ in $$n$$ parts. Moreover, the maximal length of the parts is $$\ln(1 + 1/n) < 1/n$$.

   Changing $$n$$ to $$n + 1$$ in the sum keeps the values of the sum, removes the summand $$\ln(1 + 1/n)$$, and adds two summands

   $$
   \begin{gathered}
   \ln\biggl(1 + \frac{1}{2n}\biggr) \\
{}+ \ln\biggl(1 + \frac{1}{2n + 1}\biggr) \\
   = \ln\biggl(1 + \frac{1}{n}\biggr).
   \end{gathered}
   $$

   This transformation may be realized by adding one partition point in the segment of length $$\ln(1 + 1/n)$$.

   In total, we obtain a scheme to add partition points one by one, all the time keeping the assumption that once we have $$n - 1$$ partition points and $$n$$ partition segments, all the partition segments are smaller than $$1/n$$.

   The first terms of the constructed sequence will be $$a_1 = \ln \frac{3}{2}$$, $$a_2 = \ln \frac{5}{4}$$, $$a_3 = \ln \frac{7}{4}$$, $$a_4 = \ln \frac{9}{8}$$, $$\ldots$$.

**Remark.** This remark describes in fact the same solution from a different view and some ideas behind it. It could be erased after marking is finished. Estimate (2) is quite natural. To prove that RHS tends to $$\ln 2$$ we use some integral estimates by

$$
\int_n^{2n+1} \frac{1}{x}\, dx = \ln(2n + 1) - \ln n.
$$

Here we can observe that

$$
\int_n^{2n} \frac{1}{x}\, dx = \ln 2
$$

is independent of $$n$$. This can help us with the construction since the above equality means

$$
\begin{gathered}
I_1 = \int_n^{n+1} \frac{1}{x}\, dx = \int_{2n}^{2n+1} \frac{1}{x}\, dx \\
{}+ \int_{2n+1}^{2n+2} \frac{1}{x}\, dx = I_2 + I_3,
\end{gathered}
$$

so, interval of length $$I_1$$ can be splitted into two intervals of lengths $$I_2$$ and $$I_3$$. In fact, after placing the point $$a_n$$ in the construction for $$d = \ln 2$$, the lengths of the $$n + 1$$ intervals are

$$
\begin{gathered}
\int_{n+1}^{n+2} \frac{1}{x}\, dx,\ \int_{n+2}^{n+3} \frac{1}{x}\, dx, \\
\ldots,\ \int_{2n+1}^{2n+2} \frac{1}{x}\, dx
\end{gathered}
$$

with total length

$$
d = \int_{n+1}^{2n+2} \frac{1}{x}\, dx = \ln 2.
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by Camille Mau, Nanyang Technological University, Singapore.*

**Hint:** Start from a segment in place of $$\mathbb{R}$$ and use its compactness. Or recall the cool things called “the Lebesgue characterization theorem” and “the Baire characterization theorem”.

**Solution 1.** Since $$g$$ depends also on $$\varepsilon$$, let us use the notation $$g(x, \varepsilon)$$. Considering only $$\varepsilon = 1/n$$ for positive integer $$n$$ will suffice to reach our conclusions, hence we may use $$\min\{g(x, 1/m) \mid m \leqslant n\}$$ in place of $$g(x, 1/n)$$ and thus assume $$g(x, \varepsilon)$$ decreasing in $$\varepsilon$$.

For any $$x \in \mathbb{R}$$, choose $$\delta_n(x) = \min\{1/n, g(x, 1/n)\}$$. Of the $$\delta_n(x)$$-neighborhoods of all $$x$$ select (using local compactness of the reals) an inclusion-minimal locally finite covering $$\{U_i\}$$. From its inclusion-minimality it follows that we may enumerate $$U_i$$ with $$i \in \mathbb{Z}$$ so that $$U_i \cap U_j \neq \varnothing$$ only when $$\lvert i - j \rvert \leqslant 1$$ and the enumeration goes from left to right on the real line. For an assumed $$n$$, let $$x_i$$ be the center of $$U_i$$ and $$\delta_i = \delta_n(x_i)$$, so that $$U_i = (x_i - \delta_i, x_i + \delta_i)$$ and $$\delta_i < 1/n$$ for all $$i$$.

Now define a continuous $$f_n : \mathbb{R} \to \mathbb{R}$$ so that it equals $$f(x_i)$$ in $$U_i \setminus (U_{i-1} \cup U_{i+1})$$, and so that $$f_n$$ changes continuously between $$f(x_{i-1})$$ and $$f(x_i)$$ in the intersection $$U_{i-1} \cap U_i$$.

Now we show that $$f_n \to f$$ pointwise. Fix a point $$x$$ and $$\varepsilon = 1/m > 0$$, and choose

$$
n > \max \bigl\{1/g(x, \varepsilon),\, m\bigr\}.
$$

Examine the construction of $$f_n$$ for any such $$n$$. Observe that $$g(x, \varepsilon) > 1/n > \delta_i$$ and $$1/n < 1/m$$. There are two cases:

- $$x$$ belongs to the unique $$U_i$$. Then using the monotonicity of $$g(x, \varepsilon)$$ in $$\varepsilon$$ we have

  $$
  \begin{gathered}
  \lvert x_i - x \rvert < \delta_i \\
\leqslant \min\biggl\{g\biggl(x_i, \frac{1}{n}\biggr), g(x, \varepsilon)\biggr\} \\
  \leqslant \min \bigl\{g(x_i, \varepsilon), g(x, \varepsilon)\bigr\}.
  \end{gathered}
  $$

  Hence

  $$
  \begin{gathered}
\lvert f(x) - f_n(x) \rvert \\
= \lvert f(x) - f(x_i) \rvert < \varepsilon.
\end{gathered}
  $$

- $$x$$ belongs to $$U_{i-1} \cap U_i$$. Similar to the previous case,

  $$
  \begin{gathered}
\lvert f(x) - f(x_{i-1}) \rvert, \\
\lvert f(x) - f(x_i) \rvert < \varepsilon.
\end{gathered}
  $$

  Since $$f_n(x)$$ is between $$f_n(x_{i-1}) = f(x_{i-1})$$ and $$f_n(x_i) = f(x_i)$$ by construction, we have

  $$
  \lvert f(x) - f_n(x) \rvert < \varepsilon.
  $$

We have that $$\lvert f(x) - f_n(x) \rvert < \varepsilon$$ holds for sufficiently large $$n$$, which proves the pointwise convergence.

**Solution 2.** This solution uses the Baire characterization theorem: *A function $$f : \mathbb{R} \to \mathbb{R}$$ is a pointwise limit of continuous functions if and only if its restriction to every non-empty closed subset of $$\mathbb{R}$$ has a point of continuity.*

Assume the contrary in view of the above theorem: $$A \subseteq \mathbb{R}$$ is a non-empty closed set and $$f$$ has no point of continuity in $$A$$. Let’s think that $$f$$ is defined only on $$A$$.

Then for all $$x \in A$$ there exist rationals $$p < q$$ for which $$\limsup_x f > q$$, $$\liminf_x f < p$$. Apply the Baire category theorem: *If a complete metric space $$A$$ is a countable union of sets then some of the sets is dense in a positive radius metric ball of $$A$$.* It follows that there exist $$p$$ and $$q$$, which serve for a subset $$B \subset A$$ which is dense on a certain ball (in the induced metric of the real line) $$A_1 \subset A$$. It yields that both sets $$Q = f^{-1}(q, \infty)$$ and $$P = f^{-1}(-\infty, p)$$ are dense in $$A_1$$.

Choose $$\varepsilon = (q - p)/10$$ and find $$k$$ for which the set $$S = \{x : g(x) > 1/k\}$$ is also dense on a certain ball $$A_2 \subset A_1$$. Partition $$S$$ into subsets where $$f(x) > (p + q)/2$$ and $$f(x) \leqslant (p + q)/2$$, one of them is again dense somewhere in $$A_3$$, say the latter.

Now take any point $$y \in A_3 \cap Q$$ and a very close (within distance $$\min(1/k, g(y))$$) to $$y$$ point $$x$$ with $$g(x) > 1/k$$ but $$f(x) \leqslant (p + q)/2$$. This pair $$x, y$$ contradicts the property of $$f$$ from the problem statement.

**Solution 3.** This solution uses the Lebesgue characterization theorem: *If $$f : \mathbb{R} \to \mathbb{R}$$ is a function and, for all real $$c$$, the sublevel and superlevel sets $$\{x \mid f(x) \geqslant c\}$$, $$\{x \mid f(x) \leqslant c\}$$ are countable intersections of open sets then $$f$$ is a pointwise limit of continuous functions.*

Now the solution follows from the formula with a countable intersection of the unions of intervals:

$$
\begin{gathered}
\{x \mid f(x) \geqslant c\} \\
= \bigcap_{n,k=1}^{\infty}\ \bigcup_{\substack{y \in \mathbb{R} \\ f(y) \geqslant c}} \\
\qquad \biggl(y - \min\biggl\{\frac{1}{k}, g\biggl(y, \frac{1}{n}\biggr)\biggr\}, \\
\qquad y + \min\biggl\{\frac{1}{k}, g\biggl(y, \frac{1}{n}\biggr)\}\biggr)
\end{gathered}
\tag{∗}
$$

and the similar formula for $$\{x : f(x) \leqslant c\}$$. It remains to prove (∗).

The left hand side is obviously contained in the right hand side, just put $$y = x$$.

To prove the opposite inclusion assume the contrary, that $$f(x) < c$$, but $$x$$ is contained in the right hand side. Choose a positive integer $$n$$ such that $$f(x) < c - 1/n$$ and $$k$$ such that $$g(x, 1/n) > 1/k$$. Then, since $$x$$ belongs to the right hand side, we see that there exists $$y$$ such that $$f(y) \geqslant c$$ and

$$
\begin{gathered}
\lvert x - y \rvert < \min\biggl\{g\biggl(y, \frac{1}{n}\biggr), \frac{1}{k}\biggr\} \\
\leqslant \min\biggl\{g\biggl(y, \frac{1}{n}\biggr), g\biggl(x, \frac{1}{n}\biggr)\biggr\},
\end{gathered}
$$

which yields $$f(x) \geqslant f(y) - 1/n \geqslant c - 1/n$$, a contradiction.
</details>

<p class="mp-credit">Source: IMC 2021 Online, First Day, August 3, 2021, Questions and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

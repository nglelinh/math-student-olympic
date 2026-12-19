---
layout: page
title: "IMC 1995, Day 2 (Plovdiv)"
lang: en
permalink: /en/de-thi/imc/imc-1995-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1995, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      2nd International Mathematics Competition for University Students (IMC) &middot; Plovdiv, Bulgaria, 1995 &middot; Day 2 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper (2nd IMC, Plovdiv, Bulgaria, 1995) consists of 6 problems, numbered from 1 to 6. The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** *(10 points)* Let $$A$$ be a $$3 \times 3$$ real matrix such that the vectors $$Au$$ and $$u$$ are orthogonal for each column vector $$u \in \mathbb{R}^3$$. Prove that:

a) $$A^\top = -A$$, where $$A^\top$$ denotes the transpose of the matrix $$A$$;

b) there exists a vector $$v \in \mathbb{R}^3$$ such that $$Au = v \times u$$ for every $$u \in \mathbb{R}^3$$, where $$v \times u$$ denotes the vector product in $$\mathbb{R}^3$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** *(15 points)* Let $$\{b_n\}_{n=0}^\infty$$ be a sequence of positive real numbers such that $$b_0 = 1$$ and

$$
b_n = 2 + \sqrt{b_{n-1}} - 2\sqrt{1 + \sqrt{b_{n-1}}}.
$$

Calculate

$$
\sum_{n=1}^\infty b_n 2^n.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** *(15 points)* Let all roots of an $$n$$-th degree polynomial $$P(z)$$ with complex coefficients lie on the unit circle in the complex plane. Prove that all roots of the polynomial

$$
2zP'(z) - nP(z)
$$

lie on the same circle.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** *(15 points)*

a) Prove that for every $$\varepsilon > 0$$ there is a positive integer $$n$$ and real numbers $$\lambda_1, \ldots, \lambda_n$$ such that

$$
\max_{x \in [-1, 1]} \left\lvert x - \sum_{k=1}^n \lambda_k x^{2k+1} \right\rvert < \varepsilon.
$$

b) Prove that for every odd continuous function $$f$$ on $$[-1, 1]$$ and for every $$\varepsilon > 0$$ there is a positive integer $$n$$ and real numbers $$\mu_1, \ldots, \mu_n$$ such that

$$
\max_{x \in [-1, 1]} \left\lvert f(x) - \sum_{k=1}^n \mu_k x^{2k+1} \right\rvert < \varepsilon.
$$

Recall that $$f$$ is odd means that $$f(x) = -f(-x)$$ for all $$x \in [-1, 1]$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** *(10 + 15 points)*

a) Prove that every function of the form

$$
f(x) = \frac{a_0}{2} + \cos x + \sum_{n=2}^N a_n \cos(nx)
$$

with $$\lvert a_0 \rvert < 1$$, has positive as well as negative values in the period $$[0, 2\pi)$$.

b) Prove that the function

$$
F(x) = \sum_{n=1}^{100} \cos\bigl(n^{3/2} x\bigr)
$$

has at least $$40$$ zeros in the interval $$(0, 1000)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** *(20 points)* Suppose that $$\{f_n\}_{n=1}^\infty$$ is a sequence of continuous functions on the interval $$[0, 1]$$ such that

$$
\int_0^1 f_m(x) f_n(x)\,dx = \begin{cases} 1 & \text{if } n = m, \\ 0 & \text{if } n \neq m, \end{cases}
$$

and

$$
\sup\{\lvert f_n(x) \rvert : x \in [0, 1] \text{ and } n = 1, 2, \ldots\} < +\infty.
$$

Show that there exists no subsequence $$\{f_{n_k}\}$$ of $$\{f_n\}$$ such that $$\lim_{k \to \infty} f_{n_k}(x)$$ exists for all $$x \in [0, 1]$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

a) Set $$A = (a_{ij})$$, $$u = (u_1, u_2, u_3)^\top$$. If we use the orthogonality condition

$$
(Au, u) = 0 \tag{1}
$$

with $$u_i = \delta_{ik}$$ we get $$a_{kk} = 0$$. If we use (1) with $$u_i = \delta_{ik} + \delta_{im}$$ we get

$$
a_{kk} + a_{km} + a_{mk} + a_{mm} = 0
$$

and hence $$a_{km} = -a_{mk}$$.

b) Set $$v_1 = -a_{23}$$, $$v_2 = a_{13}$$, $$v_3 = -a_{12}$$. Then

$$
Au = (v_2 u_3 - v_3 u_2,\ v_3 u_1 - v_1 u_3,\ v_1 u_2 - v_2 u_1)^\top = v \times u.
$$

</details>

<details markdown="1">
<summary>Problem 2</summary>

Put $$a_n = 1 + \sqrt{b_n}$$ for $$n \geqslant 0$$. Then $$a_n > 1$$, $$a_0 = 2$$ and

$$
a_n = 1 + \sqrt{1 + a_{n-1} - 2\sqrt{a_{n-1}}} = \sqrt{a_{n-1}},
$$

so $$a_n = 2^{2^{-n}}$$. Then

$$
\begin{aligned}
\sum_{n=1}^N b_n 2^n &= \sum_{n=1}^N (a_n - 1)^2 2^n = \sum_{n=1}^N \bigl[a_n^2 2^n - a_n 2^{n+1} + 2^n\bigr] \\
&= \sum_{n=1}^N \bigl[(a_{n-1} - 1) 2^n - (a_n - 1) 2^{n+1}\bigr] \\
&= (a_0 - 1) 2^1 - (a_N - 1) 2^{N+1} = 2 - 2\,\frac{2^{2^{-N}} - 1}{2^{-N}}.
\end{aligned}
$$

Put $$x = 2^{-N}$$. Then $$x \to 0$$ as $$N \to \infty$$ and so

$$
\sum_{n=1}^\infty b_n 2^n = \lim_{N \to \infty} \left(2 - 2\,\frac{2^{2^{-N}} - 1}{2^{-N}}\right) = \lim_{x \to 0} \left(2 - 2\,\frac{2^x - 1}{x}\right) = 2 - 2\ln 2.
$$

</details>

<details markdown="1">
<summary>Problem 3</summary>

It is enough to consider only polynomials with leading coefficient $$1$$. Let $$P(z) = (z - \alpha_1)(z - \alpha_2) \cdots (z - \alpha_n)$$ with $$\lvert \alpha_j \rvert = 1$$, where the complex numbers $$\alpha_1, \alpha_2, \ldots, \alpha_n$$ may coincide.

We have

$$
\begin{aligned}
\widetilde{P}(z) &\equiv 2zP'(z) - nP(z) = (z + \alpha_1)(z - \alpha_2) \cdots (z - \alpha_n) \\
&\quad + (z - \alpha_1)(z + \alpha_2) \cdots (z - \alpha_n) + \cdots + (z - \alpha_1)(z - \alpha_2) \cdots (z + \alpha_n).
\end{aligned}
$$

Hence,

$$
\frac{\widetilde{P}(z)}{P(z)} = \sum_{k=1}^n \frac{z + \alpha_k}{z - \alpha_k}.
$$

Since $$\operatorname{Re}\frac{z + \alpha}{z - \alpha} = \frac{\lvert z \rvert^2 - \lvert \alpha \rvert^2}{\lvert z - \alpha \rvert^2}$$ for all complex $$z, \alpha$$ with $$z \neq \alpha$$, we deduce that in our case

$$
\operatorname{Re}\frac{\widetilde{P}(z)}{P(z)} = \sum_{k=1}^n \frac{\lvert z \rvert^2 - 1}{\lvert z - \alpha_k \rvert^2}.
$$

From $$\lvert z \rvert \neq 1$$ it follows that $$\operatorname{Re}\frac{\widetilde{P}(z)}{P(z)} \neq 0$$. Hence $$\widetilde{P}(z) = 0$$ implies $$\lvert z \rvert = 1$$.

</details>

<details markdown="1">
<summary>Problem 4</summary>

a) Let $$n$$ be such that $$(1 - \varepsilon^2)^n \leqslant \varepsilon$$. Then $$\lvert x(1 - x^2)^n \rvert < \varepsilon$$ for every $$x \in [-1, 1]$$. Thus one can set $$\lambda_k = (-1)^{k+1} \binom{n}{k}$$ because then

$$
x - \sum_{k=1}^n \lambda_k x^{2k+1} = \sum_{k=0}^n (-1)^k \binom{n}{k} x^{2k+1} = x(1 - x^2)^n.
$$

b) From the Weierstrass theorem there is a polynomial, say $$p \in \Pi_m$$, such that

$$
\max_{x \in [-1, 1]} \lvert f(x) - p(x) \rvert < \frac{\varepsilon}{2}.
$$

Set $$q(x) = \frac{1}{2}\{p(x) - p(-x)\}$$. Then

$$
f(x) - q(x) = \frac{1}{2}\{f(x) - p(x)\} - \frac{1}{2}\{f(-x) - p(-x)\}
$$

and

$$
\max_{\lvert x \rvert \leqslant 1} \lvert f(x) - q(x) \rvert \leqslant \frac{1}{2}\max_{\lvert x \rvert \leqslant 1} \lvert f(x) - p(x) \rvert + \frac{1}{2}\max_{\lvert x \rvert \leqslant 1} \lvert f(-x) - p(-x) \rvert < \frac{\varepsilon}{2}. \tag{1}
$$

But $$q$$ is an odd polynomial in $$\Pi_m$$ and it can be written as

$$
q(x) = \sum_{k=0}^m b_k x^{2k+1} = b_0 x + \sum_{k=1}^m b_k x^{2k+1}.
$$

If $$b_0 = 0$$ then (1) proves b). If $$b_0 \neq 0$$ then one applies a) with $$\frac{\varepsilon}{2\lvert b_0 \rvert}$$ instead of $$\varepsilon$$ to get

$$
\max_{\lvert x \rvert \leqslant 1} \left\lvert b_0 x - \sum_{k=1}^n b_0 \lambda_k x^{2k+1} \right\rvert < \frac{\varepsilon}{2} \tag{2}
$$

for appropriate $$n$$ and $$\lambda_1, \lambda_2, \ldots, \lambda_n$$. Now b) follows from (1) and (2) with $$\max\{n, m\}$$ instead of $$n$$.

</details>

<details markdown="1">
<summary>Problem 5</summary>

a) Let us consider the integral

$$
\int_0^{2\pi} f(x)(1 \pm \cos x)\,dx = \pi(a_0 \pm 1).
$$

The assumption that $$f(x) \geqslant 0$$ implies $$a_0 \geqslant 1$$. Similarly, if $$f(x) \leqslant 0$$ then $$a_0 \leqslant -1$$. In both cases we have a contradiction with the hypothesis of the problem.

b) We shall prove that for each integer $$N$$ and for each real number $$h \geqslant 24$$ and each real number $$y$$ the function

$$
F_N(x) = \sum_{n=1}^N \cos\bigl(xn^{3/2}\bigr)
$$

changes sign in the interval $$(y, y + h)$$. The assertion will follow immediately from here.

Consider the integrals

$$
I_1 = \int_y^{y+h} F_N(x)\,dx, \qquad I_2 = \int_y^{y+h} F_N(x)\cos x\,dx.
$$

If $$F_N(x)$$ does not change sign in $$(y, y + h)$$ then we have

$$
\lvert I_2 \rvert \leqslant \int_y^{y+h} \lvert F_N(x) \rvert\,dx = \left\lvert \int_y^{y+h} F_N(x)\,dx \right\rvert = \lvert I_1 \rvert.
$$

Hence, it is enough to prove that $$\lvert I_2 \rvert > \lvert I_1 \rvert$$.

Obviously, for each $$\alpha \neq 0$$ we have

$$
\left\lvert \int_y^{y+h} \cos(\alpha x)\,dx \right\rvert \leqslant \frac{2}{\lvert \alpha \rvert}.
$$

Hence

$$
\lvert I_1 \rvert = \left\lvert \sum_{n=1}^N \int_y^{y+h} \cos\bigl(xn^{3/2}\bigr)\,dx \right\rvert \leqslant 2 \sum_{n=1}^N \frac{1}{n^{3/2}} < 2\left(1 + \int_1^\infty \frac{dt}{t^{3/2}}\right) = 6. \tag{1}
$$

On the other hand we have

$$
\begin{aligned}
I_2 &= \sum_{n=1}^N \int_y^{y+h} \cos x \cos\bigl(xn^{3/2}\bigr)\,dx \\
&= \frac{1}{2} \int_y^{y+h} (1 + \cos(2x))\,dx + \frac{1}{2} \sum_{n=2}^N \int_y^{y+h} \Bigl(\cos\bigl(x(n^{3/2} - 1)\bigr) + \cos\bigl(x(n^{3/2} + 1)\bigr)\Bigr)\,dx \\
&= \frac{1}{2}h + \Delta,
\end{aligned}
$$

where

$$
\lvert \Delta \rvert \leqslant \frac{1}{2}\left(1 + 2\sum_{n=2}^N \left(\frac{1}{n^{3/2} - 1} + \frac{1}{n^{3/2} + 1}\right)\right) \leqslant \frac{1}{2} + 2\sum_{n=2}^N \frac{1}{n^{3/2} - 1}.
$$

We use that $$n^{3/2} - 1 \geqslant \frac{2}{3} n^{3/2}$$ for $$n \geqslant 3$$ and we get

$$
\lvert \Delta \rvert \leqslant \frac{1}{2} + \frac{2}{2^{3/2} - 1} + 3\sum_{n=3}^N \frac{1}{n^{3/2}} < \frac{1}{2} + \frac{2}{2\sqrt{2} - 1} + 3\int_2^\infty \frac{dt}{t^{3/2}} < 6.
$$

Hence

$$
\lvert I_2 \rvert > \frac{1}{2}h - 6. \tag{2}
$$

We use that $$h \geqslant 24$$ and inequalities (1), (2) and we obtain $$\lvert I_2 \rvert > \lvert I_1 \rvert$$. The proof is completed.

</details>

<details markdown="1">
<summary>Problem 6</summary>

It is clear that one can add some functions, say $$\{g_m\}$$, which satisfy the hypothesis of the problem and the closure of the finite linear combinations of $$\{f_n\} \cup \{g_m\}$$ is $$L^2[0, 1]$$. Therefore without loss of generality we assume that $$\{f_n\}$$ generates $$L^2[0, 1]$$.

Let us suppose that there is a subsequence $$\{n_k\}$$ and a function $$f$$ such that

$$
f_{n_k}(x) \xrightarrow[k \to \infty]{} f(x) \quad \text{for every } x \in [0, 1].
$$

Fix $$m \in \mathbb{N}$$. From Lebesgue's theorem we have

$$
0 = \int_0^1 f_m(x) f_{n_k}(x)\,dx \xrightarrow[k \to \infty]{} \int_0^1 f_m(x) f(x)\,dx.
$$

Hence $$\int_0^1 f_m(x) f(x)\,dx = 0$$ for every $$m \in \mathbb{N}$$, which implies $$f(x) = 0$$ almost everywhere. Using once more Lebesgue's theorem we get

$$
1 = \int_0^1 f_{n_k}^2(x)\,dx \xrightarrow[k \to \infty]{} \int_0^1 f^2(x)\,dx = 0.
$$

The contradiction proves the statement.

</details>
</article>

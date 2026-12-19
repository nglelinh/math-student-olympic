---
layout: page
title: "IMC 2010, Day 1 (26 July 2010)"
lang: en
permalink: /en/de-thi/imc/imc-2010-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2010, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 1, 26 July 2010 &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper consists of 5 problems, numbered from 1 to 5. The problems and the official solutions of all 5 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$0 < a < b$$. Prove that

$$
\int_a^b (x^2 + 1) e^{-x^2}\, dx \ge e^{-a^2} - e^{-b^2}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Compute the sum of the series

$$
\sum_{k=0}^{\infty} \frac{1}{(4k + 1)(4k + 2)(4k + 3)(4k + 4)} = \frac{1}{1 \cdot 2 \cdot 3 \cdot 4} + \frac{1}{5 \cdot 6 \cdot 7 \cdot 8} + \cdots.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Define the sequence $$x_1, x_2, \ldots$$ inductively by $$x_1 = \sqrt{5}$$ and $$x_{n+1} = x_n^2 - 2$$ for each $$n \ge 1$$. Compute

$$
\lim_{n \to \infty} \frac{x_1 \cdot x_2 \cdot x_3 \cdots x_n}{x_{n+1}}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$a, b$$ be two integers and suppose that $$n$$ is a positive integer for which the set

$$
\mathbb{Z} \setminus \{a x^n + b y^n \mid x, y \in \mathbb{Z}\}
$$

is finite. Prove that $$n = 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Suppose that $$a, b, c$$ are real numbers in the interval $$[-1, 1]$$ such that

$$
1 + 2abc \ge a^2 + b^2 + c^2.
$$

Prove that

$$
1 + 2(abc)^n \ge a^{2n} + b^{2n} + c^{2n}
$$

for all positive integers $$n$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposer not listed in the official paper.*

**Solution 1.** Let $$f(x) = \int_0^x (t^2 + 1)e^{-t^2}\, dt$$ and let $$g(x) = -e^{-x^2}$$; both functions are increasing.

By Cauchy's Mean Value Theorem, there exists a real number $$x \in (a, b)$$ such that

$$
\frac{f(b) - f(a)}{g(b) - g(a)} = \frac{f'(x)}{g'(x)} = \frac{(x^2 + 1)e^{-x^2}}{2x e^{-x^2}} = \frac{1}{2}\left(x + \frac{1}{x}\right) \ge \sqrt{x \cdot \frac{1}{x}} = 1.
$$

Then

$$
\int_a^b (x^2 + 1)e^{-x^2}\, dx = f(b) - f(a) \ge g(b) - g(a) = e^{-a^2} - e^{-b^2}.
$$

**Solution 2.**

$$
\int_a^b (x^2 + 1)e^{-x^2}\, dx \ge \int_a^b 2x e^{-x^2}\, dx = \bigl[-e^{-x^2}\bigr]_a^b = e^{-a^2} - e^{-b^2}.
$$
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposer not listed in the official paper.*

**Solution 1.** Let

$$
F(x) = \sum_{k=0}^{\infty} \frac{x^{4k+4}}{(4k + 1)(4k + 2)(4k + 3)(4k + 4)}.
$$

This power series converges for $$\lvert x \rvert \le 1$$ and our goal is to compute $$F(1)$$. Differentiating $$4$$ times, we get

$$
F^{(IV)}(x) = \sum_{k=0}^{\infty} x^{4k} = \frac{1}{1 - x^4}.
$$

Since $$F(0) = F'(0) = F''(0) = F'''(0) = 0$$ and $$F$$ is continuous at $$1 - 0$$ by Abel's continuity theorem, integrating $$4$$ times we get

$$
F'''(y) = \int_0^y \frac{dx}{1 - x^4} = \frac{1}{2}\arctan y + \frac{1}{4}\ln(1 + y) - \frac{1}{4}\ln(1 - y),
$$

$$
F''(z) = \int_0^z F'''(y)\, dy = \frac{1}{2}z\arctan z - \frac{1}{4}\ln(1 + z^2) + \frac{1}{4}(1 + z)\ln(1 + z) + \frac{1}{4}(1 - z)\ln(1 - z),
$$

$$
F'(t) = \int_0^t F''(z)\, dz = \frac{1}{4}(-1 + t^2)\arctan t - \frac{1}{4}t\ln(1 + t^2) + \frac{1}{8}(1 + t)^2 \ln(1 + t) - \frac{1}{8}(1 - t)^2 \ln(1 - t),
$$

$$
\begin{aligned}
F(1) &= \int_0^1 F'(t)\, dt \\
&= \left[\frac{-3t + t^3}{12}\arctan t + \frac{1 - 3t^2}{24}\ln(1 + t^2) + \frac{(1 + t)^3}{24}\ln(1 + t) + \frac{(1 - t)^3}{24}\ln(1 - t)\right]_0^1 \\
&= \frac{\ln 2}{4} - \frac{\pi}{24}.
\end{aligned}
$$

**Remark.** The computation can be shorter if we change the order of integrations:

$$
\begin{aligned}
F(1) &= \int_0^1 \int_0^t \int_0^z \int_0^y \frac{1}{1 - x^4}\, dx\, dy\, dz\, dt = \int_0^1 \frac{1}{1 - x^4} \left(\int_x^1 \int_y^1 \int_z^1 dt\, dz\, dy\right) dx \\
&= \int_0^1 \frac{1}{1 - x^4} \cdot \frac{(1 - x)^3}{6}\, dx = \left[-\frac{1}{6}\arctan x - \frac{1}{12}\ln(1 + x^2) + \frac{1}{3}\ln(1 + x)\right]_0^1 = \frac{\ln 2}{4} - \frac{\pi}{24}.
\end{aligned}
$$

**Solution 2.** Let

$$
A_m = \sum_{k=0}^m \frac{1}{(4k + 1)(4k + 2)(4k + 3)(4k + 4)} = \sum_{k=0}^m \left(\frac{1}{6}\cdot\frac{1}{4k+1} - \frac{1}{2}\cdot\frac{1}{4k+2} + \frac{1}{2}\cdot\frac{1}{4k+3} - \frac{1}{6}\cdot\frac{1}{4k+4}\right),
$$

$$
B_m = \sum_{k=0}^m \left(\frac{1}{4k+1} - \frac{1}{4k+3}\right), \quad C_m = \sum_{k=0}^m \left(\frac{1}{4k+1} - \frac{1}{4k+2} + \frac{1}{4k+3} - \frac{1}{4k+4}\right), \quad D_m = \sum_{k=0}^m \left(\frac{1}{4k+2} - \frac{1}{4k+4}\right).
$$

It is easy to check that $$A_m = \frac{1}{3}C_m - \frac{1}{6}B_m - \frac{1}{6}D_m$$. Therefore,

$$
\lim_{m \to \infty} A_m = \lim_{m \to \infty} \frac{2C_m - B_m - D_m}{6} = \frac{2\ln 2 - \frac{\pi}{4} - \frac{1}{2}\ln 2}{6} = \frac{1}{4}\ln 2 - \frac{\pi}{24}.
$$
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposer not listed in the official paper.*

**Solution.** Let $$y_n = x_n^2$$. Then $$y_{n+1} = (y_n - 2)^2$$ and $$y_{n+1} - 4 = y_n(y_n - 4)$$. Since $$y_2 = 9 > 5$$, we have $$y_3 = (y_2 - 2)^2 > 5$$ and inductively $$y_n > 5$$, $$n \ge 2$$. Hence, $$y_{n+1} - y_n = y_n^2 - 5y_n + 4 > 4$$ for all $$n \ge 2$$, so $$y_n \to \infty$$.

By $$y_{n+1} - 4 = y_n(y_n - 4)$$,

$$
\begin{aligned}
\left(\frac{x_1 \cdot x_2 \cdot x_3 \cdots x_n}{x_{n+1}}\right)^2 &= \frac{y_1 \cdot y_2 \cdot y_3 \cdots y_n}{y_{n+1}} \\
&= \frac{y_{n+1} - 4}{y_{n+1}} \cdot \frac{y_1 \cdot y_2 \cdot y_3 \cdots y_n}{y_{n+1} - 4} = \frac{y_{n+1} - 4}{y_{n+1}} \cdot \frac{y_1 \cdot y_2 \cdot y_3 \cdots y_{n-1}}{y_n - 4} = \cdots \\
&= \frac{y_{n+1} - 4}{y_{n+1}} \cdot \frac{1}{y_1 - 4} = \frac{y_{n+1} - 4}{y_{n+1}} \to 1.
\end{aligned}
$$

Therefore,

$$
\lim_{n \to \infty} \frac{x_1 \cdot x_2 \cdot x_3 \cdots x_n}{x_{n+1}} = 1.
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposer not listed in the official paper.*

**Solution.** Assume that $$n > 1$$. Notice that $$n$$ may be replaced by any prime divisor $$p$$ of $$n$$. Moreover, $$a$$ and $$b$$ should be coprime, otherwise the numbers not divisible by the greatest common divisor of $$a, b$$ cannot be represented as $$a x^n + b y^n$$.

If $$p = 2$$, then the numbers of the form $$a x^2 + b y^2$$ do not take all possible remainders modulo $$8$$. If, say, $$b$$ is even, then $$a x^2$$ takes at most three different remainders modulo $$8$$, $$b y^2$$ takes at most two, hence $$a x^2 + b y^2$$ takes at most $$3 \times 2 = 6$$ different remainders. If both $$a$$ and $$b$$ are odd, then $$a x^2 + b y^2 \equiv x^2 \pm y^2 \pmod{4}$$; the expression $$x^2 + y^2$$ does not take the remainder $$3$$ modulo $$4$$ and $$x^2 - y^2$$ does not take the remainder $$2$$ modulo $$4$$.

Consider the case when $$p \ge 3$$. The $$p$$th powers take exactly $$p$$ different remainders modulo $$p^2$$. Indeed, $$(x + kp)^p$$ and $$x^p$$ have the same remainder modulo $$p^2$$, and all numbers $$0^p, 1^p, \ldots, (p - 1)^p$$ are different even modulo $$p$$. So $$a x^p + b y^p$$ takes at most $$p^2$$ different remainders modulo $$p^2$$. If it takes strictly less than $$p^2$$ different remainders modulo $$p^2$$, we get infinitely many non-representable numbers. If it takes exactly $$p^2$$ remainders, then $$a x^p + b y^p$$ is divisible by $$p^2$$ only if both $$x$$ and $$y$$ are divisible by $$p$$. Hence if $$a x^p + b y^p$$ is divisible by $$p^2$$, it is also divisible by $$p^p$$. Again we get infinitely many non-representable numbers, for example the numbers congruent to $$p^2$$ modulo $$p^3$$ are non-representable.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposer not listed in the official paper.*

**Solution 1.** Consider the symmetric matrix

$$
A = \begin{pmatrix} 1 & a & b \\ a & 1 & c \\ b & c & 1 \end{pmatrix}.
$$

By the constraint we have $$\det A \ge 0$$ and $$\det \begin{pmatrix} 1 & a \\ a & 1 \end{pmatrix}, \det \begin{pmatrix} 1 & b \\ b & 1 \end{pmatrix}, \det \begin{pmatrix} 1 & c \\ c & 1 \end{pmatrix} \ge 0$$. Hence $$A$$ is positive semidefinite, and $$A = B^2$$ for some symmetric real matrix $$B$$.

Let the rows of $$B$$ be $$x, y, z$$. Then $$\lvert x \rvert = \lvert y \rvert = \lvert z \rvert = 1$$, $$a = x \cdot y$$, $$b = y \cdot z$$ and $$c = z \cdot x$$, where $$\lvert x \rvert$$ and $$x \cdot y$$ denote the Euclidean norm and scalar product. Denote by $$X = x^{\otimes n}$$, $$Y = y^{\otimes n}$$, $$Z = z^{\otimes n}$$ the $$n$$th tensor powers, which belong to $$\mathbb{R}^{3^n}$$. Then $$\lvert X \rvert = \lvert Y \rvert = \lvert Z \rvert = 1$$, $$X \cdot Y = a^n$$, $$Y \cdot Z = b^n$$ and $$Z \cdot X = c^n$$.

So, the matrix

$$
\begin{pmatrix} 1 & a^n & b^n \\ a^n & 1 & c^n \\ b^n & c^n & 1 \end{pmatrix},
$$

being the Gram matrix of three vectors in $$\mathbb{R}^{3^n}$$, is positive semidefinite, and its determinant $$1 + 2(abc)^n - a^{2n} - b^{2n} - c^{2n}$$ is non-negative.

**Solution 2.** The constraint can be written as

$$
(a - bc)^2 \le (1 - b^2)(1 - c^2). \tag{1}
$$

By the Cauchy–Schwarz inequality,

$$
\begin{aligned}
\bigl(a^{n-1} + a^{n-2} bc + \cdots + b^{n-1} c^{n-1}\bigr)^2 &\le \bigl(\lvert a \rvert^{n-1} + \lvert a \rvert^{n-2} \lvert bc \rvert + \cdots + \lvert bc \rvert^{n-1}\bigr)^2 \\
&\le \bigl(1 + \lvert bc \rvert + \cdots + \lvert bc \rvert^{n-1}\bigr)^2 \\
&\le \bigl(1 + \lvert b \rvert^2 + \cdots + \lvert b \rvert^{2(n-1)}\bigr)\bigl(1 + \lvert c \rvert^2 + \cdots + \lvert c \rvert^{2(n-1)}\bigr).
\end{aligned}
$$

Multiplying by (1), we get

$$
\begin{aligned}
(a - bc)^2\bigl(a^{n-1} + a^{n-2} bc + \cdots + b^{n-1} c^{n-1}\bigr)^2 &\le \bigl((1 - b^2)(1 + \lvert b \rvert^2 + \cdots + \lvert b \rvert^{2(n-1)})\bigr)\bigl((1 - c^2)(1 + \lvert c \rvert^2 + \cdots + \lvert c \rvert^{2(n-1)})\bigr), \\
(a^n - b^n c^n)^2 &\le (1 - b^{2n})(1 - c^{2n}), \\
1 + 2(abc)^n &\ge a^{2n} + b^{2n} + c^{2n}.
\end{aligned}
$$
</details>

<p class="mp-credit">Source: IMC 2010, Blagoevgrad, Bulgaria, Day 1, July 26, 2010, imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

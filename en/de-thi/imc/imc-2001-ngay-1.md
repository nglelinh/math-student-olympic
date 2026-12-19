---
layout: page
title: "IMC 2001, Day 1 (Prague, July 19–25, 2001)"
lang: en
permalink: /en/de-thi/imc/imc-2001-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2001, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 1, July 19&ndash;25, 2001 (Prague) &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper consists of 6 problems, numbered from 1 to 6. The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$n$$ be a positive integer. Consider an $$n \times n$$ matrix with entries $$1, 2, \ldots, n^2$$ written in order starting top left and moving along each row in turn left-to-right. We choose $$n$$ entries of the matrix such that exactly one entry is chosen in each row and each column. What are the possible values of the sum of the selected entries?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$r, s, t$$ be positive integers which are pairwise relatively prime. If $$a$$ and $$b$$ are elements of a commutative multiplicative group with unity element $$e$$, and $$a^r = b^s = (ab)^t = e$$, prove that $$a = b = e$$.

Does the same conclusion hold if $$a$$ and $$b$$ are elements of an arbitrary non-commutative group?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Find

$$
\lim_{t \nearrow 1} (1 - t) \sum_{n=1}^\infty \frac{t^n}{1 + t^n},
$$

where $$t \nearrow 1$$ means that $$t$$ approaches $$1$$ from below.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$k$$ be a positive integer. Let $$p(x)$$ be a polynomial of degree $$n$$ each of whose coefficients is $$-1$$, $$1$$ or $$0$$, and which is divisible by $$(x - 1)^k$$. Let $$q$$ be a prime such that $$\frac{q}{\ln q} < \frac{k}{\ln(n+1)}$$. Prove that the complex $$q$$th roots of unity are roots of the polynomial $$p(x)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$A$$ be an $$n \times n$$ complex matrix such that $$A \neq \lambda I$$ for all $$\lambda \in \mathbb{C}$$. Prove that $$A$$ is similar to a matrix having at most one non-zero entry on the main diagonal.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Suppose that the differentiable functions $$a, b, f, g : \mathbb{R} \to \mathbb{R}$$ satisfy

$$
f(x) \ge 0,\; f'(x) \ge 0,\; g(x) > 0,\; g'(x) > 0 \quad \text{for all } x \in \mathbb{R},
$$

$$
\lim_{x \to \infty} a(x) = A > 0, \qquad \lim_{x \to \infty} b(x) = B > 0, \qquad \lim_{x \to \infty} f(x) = \lim_{x \to \infty} g(x) = \infty,
$$

and

$$
\frac{f'(x)}{g'(x)} + a(x)\frac{f(x)}{g(x)} = b(x).
$$

Prove that

$$
\lim_{x \to \infty} \frac{f(x)}{g(x)} = \frac{B}{A + 1}.
$$
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** Since there are exactly $$n$$ rows and $$n$$ columns, the choice is of the form

$$
\{(j, \sigma(j)) : j = 1, \ldots, n\}
$$

where $$\sigma \in S_n$$ is a permutation. Thus the corresponding sum is equal to

$$
\begin{aligned}
\sum_{j=1}^n \bigl(n(j - 1) + \sigma(j)\bigr)
&= \sum_{j=1}^n nj - \sum_{j=1}^n n + \sum_{j=1}^n \sigma(j) \\
&= n \sum_{j=1}^n j - \sum_{j=1}^n n + \sum_{j=1}^n j \\
&= (n + 1)\frac{n(n + 1)}{2} - n^2 = \frac{n(n^2 + 1)}{2},
\end{aligned}
$$

which shows that the sum is independent of $$\sigma$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** 1. There exist integers $$u$$ and $$v$$ such that $$us + vt = 1$$. Since $$ab = ba$$, we obtain

$$
ab = (ab)^{us+vt} = (ab)^{us}\bigl((ab)^t\bigr)^v = (ab)^{us} e = (ab)^{us} = a^{us}(b^s)^u = a^{us} e = a^{us}.
$$

Therefore, $$b^r = e b^r = a^r b^r = (ab)^r = a^{usr} = (a^r)^{us} = e$$. Since $$xr + ys = 1$$ for suitable integers $$x$$ and $$y$$,

$$
b = b^{xr+ys} = (b^r)^x (b^s)^y = e.
$$

It follows similarly that $$a = e$$ as well.

2. This is not true. Let $$a = (123)$$ and $$b = (34567)$$ be cycles of the permutation group $$S_7$$. Then $$ab = (1234567)$$ and $$a^3 = b^5 = (ab)^7 = e$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.**

$$
\begin{aligned}
\lim_{t \to 1-0} (1 - t) \sum_{n=1}^\infty \frac{t^n}{1 + t^n}
&= \lim_{t \to 1-0} \frac{1 - t}{-\ln t} \cdot (-\ln t) \sum_{n=1}^\infty \frac{t^n}{1 + t^n} \\
&= \lim_{t \to 1-0} (-\ln t) \sum_{n=1}^\infty \frac{1}{1 + e^{-n\ln t}} \\
&= \lim_{h \to +0} h \sum_{n=1}^\infty \frac{1}{1 + e^{nh}} = \int_0^\infty \frac{dx}{1 + e^x} = \ln 2.
\end{aligned}
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Let $$p(x) = (x - 1)^k \cdot r(x)$$ and $$\varepsilon_j = e^{2\pi i \cdot j/q}$$ ($$j = 1, 2, \ldots, q - 1$$). As is well-known, the polynomial $$x^{q-1} + x^{q-2} + \cdots + x + 1 = (x - \varepsilon_1)\cdots(x - \varepsilon_{q-1})$$ is irreducible, thus either all of $$\varepsilon_1, \ldots, \varepsilon_{q-1}$$ are roots of $$r(x)$$, or none of them.

Suppose that none of $$\varepsilon_1, \ldots, \varepsilon_{q-1}$$ is a root of $$r(x)$$. Then $$\prod_{j=1}^{q-1} r(\varepsilon_j)$$ is a rational integer, which is not $$0$$, and

$$
\begin{aligned}
(n + 1)^{q-1} &\ge \prod_{j=1}^{q-1} \lvert p(\varepsilon_j) \rvert = \left\lvert \prod_{j=1}^{q-1} (1 - \varepsilon_j)^k \right\rvert \cdot \left\lvert \prod_{j=1}^{q-1} r(\varepsilon_j) \right\rvert \\
&\ge \left\lvert \prod_{j=1}^{q-1} (1 - \varepsilon_j) \right\rvert^k = (1^{q-1} + 1^{q-2} + \cdots + 1^1 + 1)^k = q^k.
\end{aligned}
$$

This contradicts the condition $$\frac{q}{\ln q} < \frac{k}{\ln(n+1)}$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** The statement will be proved by induction on $$n$$. For $$n = 1$$, there is nothing to do. In the case $$n = 2$$, write $$A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$$. If $$b \neq 0$$, or $$c \neq 0$$, then $$A$$ is similar to

$$
\begin{bmatrix} 1 & 0 \\ a/b & 1 \end{bmatrix} \begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} 1 & 0 \\ -a/b & 1 \end{bmatrix} = \begin{bmatrix} 0 & b \\ c - ad/b & a + d \end{bmatrix}
$$

or

$$
\begin{bmatrix} 1 & -a/c \\ 0 & 1 \end{bmatrix} \begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} 1 & a/c \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & b - ad/c \\ c & a + d \end{bmatrix},
$$

respectively. If $$b = c = 0$$ and $$a \neq d$$, then $$A$$ is similar to

$$
\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} a & 0 \\ 0 & d \end{bmatrix} \begin{bmatrix} 1 & -1 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} a & d - a \\ 0 & d \end{bmatrix},
$$

and we can perform the step seen in the case $$b \neq 0$$ again.

Assume now that $$n \ge 3$$ *(printed as $$n > 3$$ by typo in the original PDF)* and the problem has been solved for all $$n' < n$$. Let $$A = \begin{bmatrix} A' & * \\ * & \beta \end{bmatrix}_n$$, where $$A'$$ is an $$(n - 1) \times (n - 1)$$ matrix. Clearly we may assume that $$A' \neq \lambda' I$$, so the induction provides a $$P$$ with, say, $$P^{-1} A' P = \begin{bmatrix} 0 & * \\ * & \alpha \end{bmatrix}_{n-1}$$. But then the matrix

$$
B = \begin{bmatrix} P^{-1} & 0 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} A' & * \\ * & \beta \end{bmatrix} \begin{bmatrix} P & 0 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} P^{-1} A' P & * \\ * & \beta \end{bmatrix}
$$

is similar to $$A$$ and its diagonal is $$(0, 0, \ldots, 0, \alpha, \beta)$$. On the other hand, we may also view $$B$$ as $$\begin{bmatrix} 0 & * \\ * & C \end{bmatrix}_n$$, where $$C$$ is an $$(n - 1) \times (n - 1)$$ matrix with diagonal $$(0, \ldots, 0, \alpha, \beta)$$. If the inductive hypothesis is applicable to $$C$$, we would have $$Q^{-1} C Q = D$$, with $$D = \begin{bmatrix} 0 & * \\ * & \gamma \end{bmatrix}_{n-1}$$ so that finally the matrix

$$
E = \begin{bmatrix} 1 & 0 \\ 0 & Q^{-1} \end{bmatrix} \cdot B \cdot \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & Q^{-1} \end{bmatrix} \begin{bmatrix} 0 & * \\ * & C \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix} = \begin{bmatrix} 0 & * \\ * & D \end{bmatrix}
$$

is similar to $$A$$ and its diagonal is $$(0, 0, \ldots, 0, \gamma)$$, as required.

The inductive argument can fail only when $$n - 1 = 2$$ and the resulting matrix after applying $$P$$ has the form

$$
P^{-1} A P = \begin{bmatrix} 0 & a & b \\ c & d & 0 \\ e & 0 & d \end{bmatrix}
$$

where $$d \neq 0$$. The numbers $$a, b, c, e$$ cannot be $$0$$ at the same time. If, say, $$b \neq 0$$, $$A$$ is similar to

$$
\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & 0 & 1 \end{bmatrix} \begin{bmatrix} 0 & a & b \\ c & d & 0 \\ e & 0 & d \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ -1 & 0 & 1 \end{bmatrix} = \begin{bmatrix} -b & a & b \\ c & d & 0 \\ e - b - d & a & b + d \end{bmatrix}.
$$

Performing half of the induction step again, the diagonal of the resulting matrix will be $$(0, d - b, d + b)$$ (the trace is the same) and the induction step can be finished. The cases $$a \neq 0$$, $$c \neq 0$$ and $$e \neq 0$$ are similar.
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** Let $$0 < \varepsilon < A$$ be an arbitrary real number. If $$x$$ is sufficiently large then $$f(x) > 0$$, $$g(x) > 0$$, $$\lvert a(x) - A \rvert < \varepsilon$$, $$\lvert b(x) - B \rvert < \varepsilon$$ and

$$
\begin{aligned}
B - \varepsilon < b(x) &= \frac{f'(x)}{g'(x)} + a(x)\frac{f(x)}{g(x)} < \frac{f'(x)}{g'(x)} + (A + \varepsilon)\frac{f(x)}{g(x)} \\
&< \frac{(A + \varepsilon)(A + 1)}{A} \cdot \frac{f'(x)\bigl(g(x)\bigr)^A + A \cdot f(x) \cdot \bigl(g(x)\bigr)^{A-1} \cdot g'(x)}{(A + 1) \cdot \bigl(g(x)\bigr)^A \cdot g'(x)} \\
&= \frac{(A + \varepsilon)(A + 1)}{A} \cdot \frac{\bigl(f(x) \cdot (g(x))^A\bigr)'}{\bigl((g(x))^{A+1}\bigr)'}, \tag{1}
\end{aligned}
$$

thus

$$
\frac{\bigl(f(x) \cdot (g(x))^A\bigr)'}{\bigl((g(x))^{A+1}\bigr)'} > \frac{A(B - \varepsilon)}{(A + \varepsilon)(A + 1)}. \tag{2}
$$

It can be similarly obtained that, for sufficiently large $$x$$,

$$
\frac{\bigl(f(x) \cdot (g(x))^A\bigr)'}{\bigl((g(x))^{A+1}\bigr)'} < \frac{A(B + \varepsilon)}{(A - \varepsilon)(A + 1)}. \tag{3}
$$

From $$\varepsilon \to 0$$, we have

$$
\lim_{x \to \infty} \frac{\bigl(f(x) \cdot (g(x))^A\bigr)'}{\bigl((g(x))^{A+1}\bigr)'} = \frac{B}{A + 1}.
$$

By l'Hôpital's rule this implies

$$
\lim_{x \to \infty} \frac{f(x)}{g(x)} = \lim_{x \to \infty} \frac{f(x) \cdot (g(x))^A}{(g(x))^{A+1}} = \frac{B}{A + 1}.
$$
</details>

<p class="mp-credit">Source: 8th IMC 2001, Prague, Czech Republic, July 19&ndash;25, 2001, First Day, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

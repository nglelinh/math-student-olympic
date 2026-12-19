---
layout: page
title: "SPbSU / St. Petersburg Mathematical Society Student Contest 1998"
lang: en
permalink: /en/de-thi/spbsu/spbsu-1998/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/spbsu/' | relative_url }}">SPbSU</a> / <strong>SPbSU 1998</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      SPbSU Student Mathematics Contest &middot; St. Petersburg Mathematical Society &middot; 1998 &middot; 21 problems
      <br><span lang="ru">Студенческий конкурс решения задач 1998 года &middot; С.-Петербургское математическое общество, Мат-мех СПбГУ</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

This is a take-home problem-solving contest for students of all years at the Faculty of Mathematics and Mechanics (Mat-Mekh), Faculty of Physics, and Faculty of Applied Mathematics and Control Processes (PM-PU) of St. Petersburg State University (SPbSU), held under the auspices of the St. Petersburg Mathematical Society. Unlike standard olympiads, the contest emphasizes research-style problems requiring sustained, unhurried thought; participants could submit solutions to any subset of problems (even a single problem or part of a multi-part problem).

- **Submission deadline:** 25 April 1998 (to I. E. Bondarchuk, K. P. Kokhas, or A. I. Generalov).
- **Awards:** Results for first-year students were evaluated separately; no winners list is published on the Society's archive page.
- **Solutions:** The original booklet contains 21 problems and no official solutions booklet.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$A$$ and $$B$$ be square matrices such that $$AB = BA$$. Suppose $$A$$ is nilpotent (that is, there exists a positive integer $$k$$ such that $$A^k = 0$$). Prove that $$\det(A + B) = \det B$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.**
a) It is known that if matrices $$A, B \in M_n(\mathbb{C})$$ commute, then $$e^{A+B} = e^A e^B$$. Give an example of a pair of matrices $$A, B \in M_2(\mathbb{C})$$ showing that the converse is false in general.

b) Consider the set

$$
X = \bigl\{(A, B) \in M_2(\mathbb{C}) \times M_2(\mathbb{C}) \mid AB \ne BA,\ e^{A+B} = e^A e^B\bigr\}.
$$

For $$(A, B) \in X$$, define $$\mu(A, B) = \|A\| + \|B\|$$, where $$\|\cdot\|$$ denotes the Hermitian (operator) norm of a matrix, i.e., $$\|C\|^2 = \sup\{\lambda \in \operatorname{Sp}(CC^*)\}$$. Find upper and lower bounds (as sharp as possible) for

$$
M = \inf\{\mu(A, B) \mid (A, B) \in X\}.
$$

c) Consider part b) with $$X$$ replaced by

$$
X = \bigl\{(A, B) \in M_2(\mathbb{R}) \times M_2(\mathbb{R}) \mid AB \ne BA,\ e^{A+B} = e^A e^B\bigr\}.
$$

d) Generalize the results obtained to matrices of arbitrary order.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Recall that $$GL(2, \mathbb{Z})$$ is the group of $$2 \times 2$$ integer matrices with determinant $$\pm 1$$. A matrix $$M \in GL(2, \mathbb{Z})$$ is called *primitive* if there do not exist an integer $$n \geqslant 2$$ and a matrix $$K \in GL(2, \mathbb{Z})$$ such that $$M = K^n$$. Find some general sufficient condition for primitivity and check whether the following matrices are primitive:

$$
\begin{pmatrix} 5 & 3 \\ 2 & 1 \end{pmatrix}, \quad \begin{pmatrix} 33 & 10 \\ 10 & 3 \end{pmatrix}, \quad \begin{pmatrix} 27 & 5 \\ 11 & 2 \end{pmatrix}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$\{a_n\}_{n \in \mathbb{N}}$$ be a sequence of positive integers and let $$P$$ be a polynomial of degree $$n$$ with integer coefficients satisfying the property: for every integer $$x$$, there exists an index $$j$$ such that $$a_j$$ divides $$P(x)$$. Prove that if $$a_k > k^{n+\varepsilon}$$, then there exists $$j$$ such that $$a_j$$ divides $$P(x)$$ for all $$x \in \mathbb{Z}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.**
a) Factor the polynomial

$$
\sum_{k=0}^{(p-1)/2} \binom{2k}{k} x^k
$$

over $$\mathbb{Z}/p\mathbb{Z}$$ (where $$p$$ is an odd prime).

b) Let $$p$$ be a prime with $$p \equiv 1 \pmod 6$$. Prove that the polynomial

$$
G(x) = \sum_{k=0}^{(p-1)/3} \frac{(3k)!}{(k!)^3} x^k
$$

has no roots in $$\mathbb{Z}/p\mathbb{Z}$$.

c) Is it true that $$G(x)$$ factors into quadratic factors over $$\mathbb{Z}/p\mathbb{Z}$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$P_n(x)$$ be the Legendre polynomials ($$\frac{1}{\sqrt{1 - 2xz + z^2}} = \sum_{n=0}^{+\infty} P_n(x) z^n$$). Prove the identity:

$$
\begin{vmatrix}
P_n & P_{n+1} & \dots & P_{n+k} \\
P_{n+1} & P_{n+2} & \dots & P_{n+k+1} \\
\vdots & \vdots & \ddots & \vdots \\
P_{n+k} & \dots & \dots & P_{n+2k}
\end{vmatrix}
= f(x)
\begin{vmatrix}
P_n^{(k)} & P_{n+1}^{(k)} & \dots & P_{n+k}^{(k)} \\
P_{n+1}^{(k)} & P_{n+2}^{(k)} & \dots & P_{n+k+1}^{(k)} \\
\vdots & \vdots & \ddots & \vdots \\
P_{n+k}^{(k)} & \dots & \dots & P_{n+2k}^{(k)}
\end{vmatrix},
$$

where $$f(x) = \operatorname{const}(k, n)\,(1 - x^2)^{\frac{k(k+1)}{2}}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** Let $$d, q$$ be positive integers with $$2 \leqslant d < q$$. For each positive integer $$n$$, the number

$$
f_{d,q}(n) = \#\Bigl\{(\varepsilon_0, \varepsilon_1, \dots) : n = \sum_{k \geqslant 0} \varepsilon_k d^k,\ 0 \leqslant \varepsilon_k \leqslant q - 1\Bigr\}
$$

equals the number of representations of $$n$$ in the redundant base-$$d$$ numeral system with “digits” from $$0$$ to $$q - 1$$.

a) Find a recurrence relation allowing one to compute $$f_{2,3}$$, and prove that

$$
\min\{\delta > 0 : f_{2,3}(n) = O(n^\delta)\} = \log_2 \frac{\sqrt{5} + 1}{2}.
$$

b) Give an explicit formula for $$f_{2,4}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** Let $$n$$ be a positive integer and $$n = \sum_{j=0}^{k} \varepsilon_j 2^j$$ its binary expansion. Set $$s(n) = \sum_{j=0}^{k} \varepsilon_j$$ and $$S(N) = \sum_{n=1}^{N-1} s(n)$$. Find the asymptotics of $$S(N)$$ in the form $$S(N) = G(N) + R(N)$$, where $$G(N)$$ is the main term and $$R(N)$$ is the remainder. Prove that $$R(N)$$ is $$O(N)$$ and not $$o(N)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 9.** As is known (see Pólya and Szegő's problem book), an absolutely convergent series $$\sum_{n=1}^{+\infty} c_n$$ vanishes identically if for every positive integer $$k$$, $$\sum_{n=1}^{+\infty} c_{nk} = 0$$. Give an example of a conditionally convergent series $$\sum_{n=1}^{+\infty} c_n$$, $$c_n \not\equiv 0$$, such that $$\sum_{n=1}^{+\infty} c_{nk} = 0$$ for every positive integer $$k$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10.** Let $$a_n$$ be a sequence of real numbers such that the infinite product $$P(t) = \prod_{n=1}^{+\infty} (1 + t a_n)$$ converges for two nonzero values of $$t$$. Prove that $$\sum a_n$$ and $$\sum a_n^2$$ converge. Does the same hold for a complex sequence $$a_n$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 11.** For each $$b \geqslant 1$$, consider all functions $$f \in C[0, 1]$$ such that $$1 \leqslant f(x) \leqslant b$$ for all $$x \in [0, 1]$$. Set $$F(x) = \int_0^x f$$. Find $$\min_f \int_0^1 \frac{F}{f}$$ (as a function of $$b$$).
</div>

<div class="textbook-statement" markdown="1">
**Problem 12.** Evaluate the integral

$$
I_n = \int_D \frac{\prod_{i<j}(a_i - a_j)^2 \prod_{i<j}(b_i - b_j)^2}{\prod_{i,j}(a_i + b_j)^2}\, d\lambda_{2n-1},
$$

where

$$
D = \left\{(a_1, \dots, a_n, b_1, \dots, b_n)\ \middle\vert\ \begin{array}{c} a_1 \geqslant a_2 \geqslant \dots \geqslant a_n \geqslant 0, \\ b_1 \geqslant b_2 \geqslant \dots \geqslant b_n \geqslant 0, \\ \sum a_i + \sum b_i = 1 \end{array}\right\}
$$

($$\lambda_{2n-1}$$ is Lebesgue measure on the hyperplane).
</div>

<div class="textbook-statement" markdown="1">
**Problem 13.** Find the asymptotics as $$n \to +\infty$$ of the integral

$$
I_n = \int_{[0, 1]^n} \left(\frac{t_1 + t_2 + \dots + t_n}{n}\right)^n dt.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 14.** Consider the function

$$
I(p) = \frac{\Gamma(2 - p)\Gamma(3p)}{(p\Gamma(p))^2}, \qquad 0 < p < 1.
$$

a) Prove that $$I(p)$$ is convex.

b) Is it true that the minimum of $$I(p)$$ is attained at $$p = 1/2$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 15.** Let

$$
I(x) = \int_{-\infty}^{+\infty} \frac{e^{i(xt + \sqrt{\vert t\vert})}}{t + i}\, dt.
$$

Prove that:

a) $$I$$ is differentiable on $$\mathbb{R} \setminus \{0\}$$.

b) $$I(x) = \operatorname{const} + \sqrt{\pi x}\, e^{\frac{i}{4}\left(\frac{1}{x} - \pi\right)} + O(x)$$, as $$x \to +0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 16.** Let $$j_1, j_2, \dots, j_n$$ be a permutation of $$1, 2, \dots, n$$. Verify that

$$
\int_{-\pi}^{\pi} \left\vert\sum_{k=1}^{n} j_k e^{ikt}\right\vert dt \leqslant \operatorname{const}\, n^{3/2}.
$$

Can this bound be improved in order of magnitude as $$n \to +\infty$$?

*(Note: the original PDF prints the summation index as $$j=1$$ instead of $$k=1$$.)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 17.** Let $$I(a, b) = \int_0^1 e^{i(ax^2 + bx)}\, dx$$ ($$a, b \in \mathbb{R}$$). Describe the rate of convergence of this integral to zero as $$\vert a\vert + \vert b\vert \to +\infty$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 18.** Let $$N$$ be a positive real number and let $$\Omega$$ be one of the following domains:

1) the upper half-plane $$H = \{z \in \mathbb{C} : \operatorname{Im} z > 0\}$$ with a slit along the segment $$I = [0, iN]$$;

2) $$H \setminus K$$, where $$K$$ is the rectangle with vertices $$-1, 1, -1 + Ni, 1 + Ni$$;

3) the half-plane $$H$$ with slits along the segments $$J_1 = [-1, -1 + Ni]$$ and $$J_2 = [1, 1 + Ni]$$;

4) the upper half-plane $$H$$ with slits $$I, J_1, J_2$$.

Consider a conformal map $$f$$ from $$\Omega$$ onto $$H$$ satisfying $$f(iy) \sim iy$$ as $$y \to +\infty$$. Let $$\ell_I$$ denote the length of the image of $$I$$ under $$f$$ (for items 1 and 4), and let $$\ell_J$$ denote the length of the image of $$J_1$$ (for items 2, 3, 4). Prove that:

a) $$\ell_I \asymp N$$, $$N \to +\infty$$ for the domain in item 1;

b) $$\ell_J \asymp N$$, $$N \to +\infty$$ for the domains in items 2, 3;

c) $$\ell_J \asymp N$$, $$\ell_I \asymp \sqrt{N}$$, $$N \to +\infty$$ for the domain in item 4;

d) $$\ell_J \sim N$$, $$N \to +\infty$$ for the domains in items 3, 4;

e) Find the asymptotics of $$\ell_I$$ as $$N \to +\infty$$ for the domain in item 4.
</div>

<div class="textbook-statement" markdown="1">
**Problem 19.**
a) For which values of $$\lambda$$ does every solution $$x(t)$$ of the differential equation $$t^2 x'' + \lambda x = 0$$ have infinitely many zeros?

b) Consider the differential equation $$t^2 x'' + g(x) = 0$$, where $$\operatorname{sign} x\, g(x) \geqslant 0$$. For which functions $$a(x)$$ does the condition $$g(x)/x \geqslant a(x)$$ imply:

1) Every solution has infinitely many zeros;

2) There exists a solution with infinitely many zeros.
</div>

<div class="textbook-statement" markdown="1">
**Problem 20.** Two cats and a mouse run on the plane. All three have the same maximum speed. At every instant, the mouse's velocity is directed directly away from the nearest cat (and if both cats are equidistant from the mouse, directly away from either of them). The cats may run however they choose. In what case can they catch the mouse?
</div>

<div class="textbook-statement" markdown="1">
**Problem 21.** A chip stands on the rightmost cell of a $$1 \times 40$$ board. Two players take turns moving this chip (left or right) by any number of cells that has not been used in any previous move. The winner is the player who cannot make a move *(exact original Russian: «Выигрывает тот, кто не может сделать ход»)*. Who wins with optimal play: the first player or the opponent? A computer calculation (with necessary explanations) may be submitted as a solution.
</div>

<p class="mp-credit">Source: «Студенческий конкурс решения задач, 1998 год» (SPbSU / St. Petersburg Mathematical Society Student Contest, 1998), archived at <a href="https://mathsoc.spb.ru/konkurs/">mathsoc.spb.ru/konkurs/</a> (<code>konk98.pdf</code>). English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

---
layout: page
title: "IMC 1997, Day 1 (1 August 1997, Plovdiv)"
lang: en
permalink: /en/de-thi/imc/imc-1997-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1997, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Plovdiv, Bulgaria &middot; Day 1, 1 August 1997 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Fourth International Competition for University Students in Mathematics took place from July 30 to August 4, 1997 in Plovdiv, Bulgaria. The Day 1 paper consists of 6 problems, numbered from 1 to 6. The problems and official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$\{\varepsilon_n\}_{n=1}^{\infty}$$ be a sequence of positive real numbers, such that $$\lim_{n \to \infty} \varepsilon_n = 0$$. Find

$$
\lim_{n \to \infty} \frac{1}{n} \sum_{k=1}^{n} \ln \left(\frac{k}{n} + \varepsilon_n\right),
$$

where $$\ln$$ denotes the natural logarithm.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Suppose $$\sum_{n=1}^{\infty} a_n$$ converges. Do the following sums have to converge as well?

a) $$a_1 + a_2 + a_4 + a_3 + a_8 + a_7 + a_6 + a_5 + a_{16} + a_{15} + \cdots + a_9 + a_{32} + \cdots$$

b) $$a_1 + a_2 + a_3 + a_4 + a_5 + a_7 + a_6 + a_8 + a_9 + a_{11} + a_{13} + a_{15} + a_{10} + a_{12} + a_{14} + a_{16} + a_{17} + a_{19} + \cdots$$

Justify your answers.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$A$$ and $$B$$ be real $$n \times n$$ matrices such that $$A^2 + B^2 = AB$$. Prove that if $$BA - AB$$ is an invertible matrix then $$n$$ is divisible by $$3$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$\alpha$$ be a real number, $$1 < \alpha < 2$$.

a) Show that $$\alpha$$ has a unique representation as an infinite product

$$
\alpha = \left(1 + \frac{1}{n_1}\right)\left(1 + \frac{1}{n_2}\right)\cdots
$$

where each $$n_i$$ is a positive integer satisfying

$$
n_i^2 \leqslant n_{i+1}.
$$

b) Show that $$\alpha$$ is rational if and only if its infinite product has the following property:

For some $$m$$ and all $$k \geqslant m$$,

$$
n_{k+1} = n_k^2.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** For a natural $$n$$ consider the hyperplane

$$
R_0^n = \left\{x = (x_1, x_2, \ldots, x_n) \in \mathbb{R}^n : \sum_{i=1}^{n} x_i = 0\right\}
$$

and the lattice $$Z_0^n = \{y \in R_0^n : \text{all } y_i \text{ are integers}\}$$. Define the (quasi-)norm in $$\mathbb{R}^n$$ by $$\|x\|_p = \left(\sum_{i=1}^{n} \vert x_i\vert^p\right)^{1/p}$$ if $$0 < p < \infty$$, and $$\|x\|_\infty = \max_i \vert x_i\vert$$.

a) Let $$x \in R_0^n$$ be such that

$$
\max_i x_i - \min_i x_i \leqslant 1.
$$

For every $$p \in [1, \infty]$$ and for every $$y \in Z_0^n$$ prove that

$$
\|x\|_p \leqslant \|x + y\|_p.
$$

b) For every $$p \in (0, 1)$$, show that there is an $$n$$ and an $$x \in R_0^n$$ with $$\max_i x_i - \min_i x_i \leqslant 1$$ and an $$y \in Z_0^n$$ such that

$$
\|x\|_p > \|x + y\|_p.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Suppose that $$F$$ is a family of finite subsets of $$\mathbb{N}$$ and for any two sets $$A, B \in F$$ we have $$A \cap B \neq \varnothing$$.

a) Is it true that there is a finite subset $$Y$$ of $$\mathbb{N}$$ such that for any $$A, B \in F$$ we have $$A \cap B \cap Y \neq \varnothing$$?

b) Is the statement a) true if we suppose in addition that all of the members of $$F$$ have the same size?

Justify your answers.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

It is well known that

$$
-1 = \int_0^1 \ln x \, dx = \lim_{n \to \infty} \frac{1}{n} \sum_{k=1}^{n} \ln\left(\frac{k}{n}\right)
$$

(Riemann's sums). Then

$$
\frac{1}{n} \sum_{k=1}^{n} \ln\left(\frac{k}{n} + \varepsilon_n\right) \geqslant \frac{1}{n} \sum_{k=1}^{n} \ln\left(\frac{k}{n}\right) \xrightarrow[n \to \infty]{} -1.
$$

Given $$\varepsilon > 0$$ there exists $$n_0$$ such that $$0 < \varepsilon_n \leqslant \varepsilon$$ for all $$n \geqslant n_0$$. Then

$$
\frac{1}{n} \sum_{k=1}^{n} \ln\left(\frac{k}{n} + \varepsilon_n\right) \leqslant \frac{1}{n} \sum_{k=1}^{n} \ln\left(\frac{k}{n} + \varepsilon\right).
$$

Since

$$
\lim_{n \to \infty} \frac{1}{n} \sum_{k=1}^{n} \ln\left(\frac{k}{n} + \varepsilon\right) = \int_0^1 \ln(x + \varepsilon) \, dx = \int_{\varepsilon}^{1+\varepsilon} \ln x \, dx,
$$

we obtain the result when $$\varepsilon$$ goes to $$0$$ and so

$$
\lim_{n \to \infty} \frac{1}{n} \sum_{k=1}^{n} \ln\left(\frac{k}{n} + \varepsilon_n\right) = -1.
$$
</details>

<details markdown="1">
<summary>Problem 2</summary>

a) Yes. Let $$S = \sum_{n=1}^{\infty} a_n$$, $$S_n = \sum_{k=1}^{n} a_k$$. Fix $$\varepsilon > 0$$ and a number $$n_0$$ such that $$\vert S_n - S\vert < \varepsilon$$ for $$n > n_0$$. The partial sums of the permuted series have the form $$L_{2^{n-1}+k} = S_{2^{n-1}} + S_{2^n} - S_{2^n - k}$$, $$0 \leqslant k < 2^{n-1}$$ and for $$2^{n-1} > n_0$$ we have $$\vert L_{2^{n-1}+k} - S\vert < 3\varepsilon$$, i.e. the permuted series converges.

b) No. Take $$a_n = \frac{(-1)^{n+1}}{\sqrt{n}}$$. Then

$$
L_{3 \cdot 2^{n-2}} = S_{2^{n-1}} + \sum_{k=2^{n-2}}^{2^{n-1}-1} \frac{1}{\sqrt{2k+1}}
$$

and

$$
L_{3 \cdot 2^{n-2}} - S_{2^{n-1}} \geqslant 2^{n-2} \frac{1}{\sqrt{2^n}} \xrightarrow[n \to \infty]{} \infty,
$$

so $$L_{3 \cdot 2^{n-2}} \xrightarrow[n \to \infty]{} \infty$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

Set $$S = A + \omega B$$, where $$\omega = -\frac{1}{2} + i\frac{\sqrt{3}}{2}$$. We have

$$
\begin{aligned}
S\overline{S} &= (A + \omega B)(A + \overline{\omega} B) = A^2 + \omega BA + \overline{\omega} AB + B^2 \\
&= AB + \omega BA + \overline{\omega} AB = \omega(BA - AB),
\end{aligned}
$$

because $$\overline{\omega} + 1 = -\omega$$. Since $$\det(S\overline{S}) = \det S \cdot \det \overline{S}$$ is a real number and $$\det \omega(BA - AB) = \omega^n \det(BA - AB)$$ and $$\det(BA - AB) \neq 0$$, then $$\omega^n$$ is a real number. This is possible only when $$n$$ is divisible by $$3$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

a) We construct inductively the sequence $$\{n_i\}$$ and the ratios

$$
\theta_k = \frac{\alpha}{\prod_{i=1}^{k} \left(1 + \frac{1}{n_i}\right)}
$$

so that $$\theta_k > 1$$ for all $$k$$. Choose $$n_k$$ to be the least $$n$$ for which

$$
1 + \frac{1}{n} < \theta_{k-1}
$$

($$\theta_0 = \alpha$$) so that for each $$k$$,

$$
1 + \frac{1}{n_k} < \theta_{k-1} \leqslant 1 + \frac{1}{n_k - 1}. \tag{1}
$$

Since $$\theta_{k-1} \leqslant 1 + \frac{1}{n_k - 1}$$, we have

$$
1 + \frac{1}{n_{k+1}} < \theta_k = \frac{\theta_{k-1}}{1 + \frac{1}{n_k}} \leqslant \frac{1 + \frac{1}{n_k - 1}}{1 + \frac{1}{n_k}} = 1 + \frac{1}{n_k^2 - 1}.
$$

Hence, for each $$k$$, $$n_{k+1} \geqslant n_k^2$$.

Since $$n_1 \geqslant 2$$, $$n_k \to \infty$$ so that $$\theta_k \to 1$$. Hence

$$
\alpha = \prod_{k=1}^{\infty} \left(1 + \frac{1}{n_k}\right).
$$

The uniqueness of the infinite product will follow from the fact that on every step $$n_k$$ has to be determined by (1).

Indeed, if for some $$k$$ we have $$1 + \frac{1}{n_k} \geqslant \theta_{k-1}$$, then $$\theta_k \leqslant 1$$, $$\theta_{k+1} < 1$$ and hence $$\{\theta_k\}$$ does not converge to $$1$$.

Now observe that for $$M > 1$$,

$$
\left(1 + \frac{1}{M}\right)\left(1 + \frac{1}{M^2}\right)\left(1 + \frac{1}{M^4}\right)\cdots = 1 + \frac{1}{M} + \frac{1}{M^2} + \frac{1}{M^3} + \cdots = 1 + \frac{1}{M - 1}. \tag{2}
$$

Assume that for some $$k$$ we have $$1 + \frac{1}{n_k - 1} < \theta_{k-1}$$. Then we get

$$
\frac{\alpha}{\left(1 + \frac{1}{n_1}\right)\left(1 + \frac{1}{n_2}\right)\cdots} = \frac{\theta_{k-1}}{\left(1 + \frac{1}{n_k}\right)\left(1 + \frac{1}{n_{k+1}}\right)\cdots} \geqslant \frac{\theta_{k-1}}{\left(1 + \frac{1}{n_k}\right)\left(1 + \frac{1}{n_k^2}\right)\cdots} = \frac{\theta_{k-1}}{1 + \frac{1}{n_k - 1}} > 1
$$

– a contradiction.

b) From (2) $$\alpha$$ is rational if its product ends in the stated way.

Conversely, suppose $$\alpha$$ is the rational number $$\frac{p}{q}$$. Our aim is to show that for some $$m$$,

$$
\theta_{m-1} = \frac{n_m}{n_m - 1}.
$$

Suppose this is not the case, so that for every $$m$$,

$$
\theta_{m-1} < \frac{n_m}{n_m - 1}. \tag{3}
$$

For each $$k$$ we write

$$
\theta_k = \frac{p_k}{q_k}
$$

as a fraction (not necessarily in lowest terms) where $$p_0 = p$$, $$q_0 = q$$ and in general

$$
p_k = p_{k-1} n_k, \qquad q_k = q_{k-1}(n_k + 1).
$$

The numbers $$p_k - q_k$$ are positive integers: to obtain a contradiction it suffices to show that this sequence is strictly decreasing. Now,

$$
p_k - q_k - (p_{k-1} - q_{k-1}) = n_k p_{k-1} - (n_k + 1)q_{k-1} - p_{k-1} + q_{k-1} = (n_k - 1)p_{k-1} - n_k q_{k-1}
$$

and this is negative because

$$
\frac{p_{k-1}}{q_{k-1}} = \theta_{k-1} < \frac{n_k}{n_k - 1}
$$

by inequality (3).
</details>

<details markdown="1">
<summary>Problem 5</summary>

a) For $$x = 0$$ the statement is trivial. Let $$x \neq 0$$. Then $$\max_i x_i > 0$$ and $$\min_i x_i < 0$$. Hence $$\|x\|_\infty < 1$$. From the hypothesis on $$x$$ it follows that:

i) If $$x_j \leqslant 0$$ then $$\max_i x_i \leqslant x_j + 1$$.

ii) If $$x_j \geqslant 0$$ then $$\min_i x_i \geqslant x_j - 1$$.

Consider $$y \in Z_0^n$$, $$y \neq 0$$. We split the indices $$\{1, 2, \ldots, n\}$$ into five sets:

$$
I(0) = \{i : y_i = 0\},
$$

$$
I(+, +) = \{i : y_i > 0, x_i \geqslant 0\}, \qquad I(+, -) = \{i : y_i > 0, x_i < 0\},
$$

$$
I(-, +) = \{i : y_i < 0, x_i > 0\}, \qquad I(-, -) = \{i : y_i < 0, x_i \leqslant 0\}.
$$

At least one of the last four index sets is not empty. If $$I(+, +) \neq \varnothing$$ or $$I(-, -) \neq \varnothing$$ then $$\|x + y\|_\infty \geqslant 1 > \|x\|_\infty$$. If $$I(+, +) = I(-, -) = \varnothing$$ then $$\sum y_i = 0$$ implies $$I(+, -) \neq \varnothing$$ and $$I(-, +) \neq \varnothing$$. Therefore i) and ii) give $$\|x + y\|_\infty \geqslant \|x\|_\infty$$ which completes the case $$p = \infty$$.

Now let $$1 \leqslant p < \infty$$. Then using i) for every $$j \in I(+, -)$$ we get $$\vert x_j + y_j\vert = y_j - 1 + x_j + 1 \geqslant \vert y_j\vert - 1 + \max_i x_i$$. Hence

$$
\vert x_j + y_j\vert^p \geqslant \vert y_j\vert - 1 + \vert x_k\vert^p \qquad \text{for every } k \in I(-, +) \text{ and } j \in I(+, -).
$$

Similarly

$$
\vert x_j + y_j\vert^p \geqslant \vert y_j\vert - 1 + \vert x_k\vert^p \qquad \text{for every } k \in I(+, -) \text{ and } j \in I(-, +);
$$

$$
\vert x_j + y_j\vert^p \geqslant \vert y_j\vert + \vert x_j\vert^p \qquad \text{for every } j \in I(+, +) \cup I(-, -).
$$

Assume that $$\sum_{j \in I(+, -)} 1 \geqslant \sum_{j \in I(-, +)} 1$$. Then

$$
\begin{aligned}
\|x + y\|_p^p - \|x\|_p^p &= \sum_{j \in I(+,+) \cup I(-,-)} (\vert x_j + y_j\vert^p - \vert x_j\vert^p) + \left(\sum_{j \in I(+,-)} \vert x_j + y_j\vert^p - \sum_{k \in I(-,+)} \vert x_k\vert^p\right) \\
&\quad + \left(\sum_{j \in I(-,+)} \vert x_j + y_j\vert^p - \sum_{k \in I(+,-)} \vert x_k\vert^p\right) \\
&\geqslant \sum_{j \in I(+,+) \cup I(-,-)} \vert y_j\vert + \sum_{j \in I(+,-)} (\vert y_j\vert - 1) \\
&\quad + \left(\sum_{j \in I(-,+)} (\vert y_j\vert - 1) - \sum_{j \in I(+,-)} 1 + \sum_{j \in I(-,+)} 1\right) \\
&= \sum_{i=1}^{n} \vert y_i\vert - 2 \sum_{j \in I(+,-)} 1 = 2 \sum_{j \in I(+,-)} (y_j - 1) + 2 \sum_{j \in I(+,+)} y_j \geqslant 0.
\end{aligned}
$$

The case $$\sum_{j \in I(+, -)} 1 \leqslant \sum_{j \in I(-, +)} 1$$ is similar. This proves the statement.

b) Fix $$p \in (0, 1)$$ and a rational $$t \in \left(\frac{1}{2}, 1\right)$$. Choose a pair of positive integers $$m$$ and $$l$$ such that $$mt = l(1 - t)$$ and set $$n = m + l$$. Let

$$
x_i = t, \quad i = 1, 2, \ldots, m; \qquad x_i = t - 1, \quad i = m + 1, m + 2, \ldots, n;
$$

$$
y_i = -1, \quad i = 1, 2, \ldots, m; \qquad y_{m+1} = m; \qquad y_i = 0, \quad i = m + 2, \ldots, n.
$$

Then $$x \in R_0^n$$, $$\max_i x_i - \min_i x_i = 1$$, $$y \in Z_0^n$$ and

$$
\|x\|_p^p - \|x + y\|_p^p = m\bigl(t^p - (1 - t)^p\bigr) + (1 - t)^p - (m - 1 + t)^p,
$$

which is positive for $$m$$ big enough.
</details>

<details markdown="1">
<summary>Problem 6</summary>

a) No. Consider $$F = \{A_1, B_1, \ldots, A_n, B_n, \ldots\}$$, where $$A_n = \{1, 3, 5, \ldots, 2n - 1, 2n\}$$, $$B_n = \{2, 4, 6, \ldots, 2n, 2n + 1\}$$.

b) Yes. We will prove inductively a stronger statement:

*Suppose $$F, G$$ are two families of finite subsets of $$\mathbb{N}$$ such that:*

1) *For every $$A \in F$$ and $$B \in G$$ we have $$A \cap B \neq \varnothing$$;*

2) *All the elements of $$F$$ have the same size $$r$$, and elements of $$G$$ – size $$s$$ (we shall write $$\#(F) = r$$, $$\#(G) = s$$).*

*Then there is a finite set $$Y$$ such that $$A \cap B \cap Y \neq \varnothing$$ for every $$A \in F$$ and $$B \in G$$.*

The problem b) follows if we take $$F = G$$.

**Proof of the statement:** The statement is obvious for $$r = s = 1$$. Fix the numbers $$r, s$$ and suppose the statement is proved for all pairs $$F', G'$$ with $$\#(F') < r$$, $$\#(G') < s$$. Fix $$A_0 \in F$$, $$B_0 \in G$$. For any subset $$C \subset A_0 \cup B_0$$, denote

$$
F(C) = \{A \in F : A \cap (A_0 \cup B_0) = C\}.
$$

Then $$F = \bigcup_{\varnothing \neq C \subset A_0 \cup B_0} F(C)$$. It is enough to prove that for any pair of non-empty sets $$C, D \subset A_0 \cup B_0$$ the families $$F(C)$$ and $$G(D)$$ satisfy the statement.

Indeed, if we denote by $$Y_{C,D}$$ the corresponding finite set, then the finite set $$\bigcup_{C, D \subset A_0 \cup B_0} Y_{C,D}$$ will satisfy the statement for $$F$$ and $$G$$.

If $$C \cap D \neq \varnothing$$, it is trivial.

If $$C \cap D = \varnothing$$, then any two sets $$A \in F(C)$$, $$B \in G(D)$$ must meet outside $$A_0 \cup B_0$$. Then if we denote $$\tilde{F}(C) = \{A \setminus C : A \in F(C)\}$$, $$\tilde{G}(D) = \{B \setminus D : B \in G(D)\}$$, then $$\tilde{F}(C)$$ and $$\tilde{G}(D)$$ satisfy the conditions 1) and 2) above, with $$\#(\tilde{F}(C)) = \#(F) - \#C < r$$, $$\#(\tilde{G}(D)) = \#(G) - \#D < s$$, and the inductive assumption works.
</details>

<p class="mp-credit">Source: Fourth International Competition for University Students in Mathematics (IMC 1997), Plovdiv, Bulgaria, First day — August 1, 1997, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

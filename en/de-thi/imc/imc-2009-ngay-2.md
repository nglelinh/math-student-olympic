---
layout: page
title: "IMC 2009, Day 2 (25–30 July 2009, Budapest)"
lang: en
permalink: /en/de-thi/imc/imc-2009-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2009, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, 25–30 July 2009, Budapest, Hungary &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 5 problems, numbered from 1 to 5. The problems and official solutions of all 5 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** In $$\mathbb{R}^3$$, let $$\ell$$ be a line and $$P$$ a point at distance $$d > 0$$ from $$\ell$$. Let $$S$$ be the set of all points $$X \in \mathbb{R}^3$$ whose distance from $$\ell$$ is at least twice the distance $$XP$$. Compute the volume of $$S$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$f : \mathbb{R} \to \mathbb{R}$$ be a twice differentiable function with $$f(0) = 1$$, $$f'(0) = 0$$, and

$$
f''(x) - 5f'(x) + 6f(x) \geqslant 0 \quad \text{for all } x \in [0, \infty).
$$

Prove that $$f(x) \geqslant 3e^{2x} - 2e^{3x}$$ for all $$x \in [0, \infty)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$A, B \in M_n(\mathbb{C})$$ be $$n \times n$$ complex matrices satisfying

$$
A^2 B + BA^2 = 2ABA.
$$

Prove that there exists a positive integer $$k$$ such that $$(AB - BA)^k = 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$p$$ be a prime and $$\mathbb{F}_p$$ the field of residues modulo $$p$$. Let $$W$$ be the smallest set of polynomials over $$\mathbb{F}_p$$ that contains $$x + 1$$ and $$x^{p-2} + x^{p-3} + \cdots + x^2 + 2x + 1$$, and is closed under taking the remainder of $$h_1(h_2(x))$$ modulo $$x^p - x$$ for all $$h_1, h_2 \in W$$.

How many polynomials belong to $$W$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$\mathbb{M}$$ denote the vector space of real $$m \times p$$ matrices. For any subspace $$S \subseteq \mathbb{M}$$, let $$\delta(S)$$ be the dimension of the subspace spanned by all columns of all matrices in $$S$$.

A subspace $$T \subseteq \mathbb{M}$$ is called a *covering matrix space* if

$$
\bigcup_{A \in T,\, A \neq 0} \ker A = \mathbb{R}^p.
$$

It is called *minimal* if no proper subspace $$S \subset T$$ is also a covering matrix space.

(a) *(8 points)* For a minimal covering matrix space $$T$$ of dimension $$n = \dim T$$, prove that

$$
\delta(T) \leqslant \binom{n}{2}.
$$

(b) *(2 points)* Show that for every positive integer $$n$$, there exist $$m, p$$ and a minimal covering matrix space $$T$$ with $$\dim T = n$$ and $$\delta(T) = \binom{n}{2}$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** Choose Cartesian coordinates so that $$\ell$$ is the $$z$$-axis and $$P = (d, 0, 0)$$. For $$X = (x, y, z)$$, the squared distance from $$X$$ to $$\ell$$ is $$x^2 + y^2$$, and $$\lvert PX \rvert^2 = (x - d)^2 + y^2 + z^2$$. Thus $$X \in S$$ if and only if

$$
\begin{aligned}
x^2 + y^2 &\geqslant 4\bigl((x - d)^2 + y^2 + z^2\bigr) \\
3x^2 - 8dx + 4d^2 + 3y^2 + 4z^2 &\leqslant 0 \\
3\left(x - \frac{4}{3}d\right)^2 + 3y^2 + 4z^2 &\leqslant \left(\frac{16}{3} - 4\right)d^2 = \frac{4}{3}d^2.
\end{aligned}
$$

Setting $$x_1 = x - \frac{4}{3}d$$ (a volume-preserving translation), we obtain the standard solid ellipsoid

$$
\left(\frac{3x_1}{2d}\right)^2 + \left(\frac{3y}{2d}\right)^2 + \left(\frac{\sqrt{3}z}{d}\right)^2 \leqslant 1.
$$

Its semi-axes are $$\frac{2d}{3}$$, $$\frac{2d}{3}$$, and $$\frac{d}{\sqrt{3}}$$. Hence its volume is

$$
\frac{4}{3}\pi \cdot \frac{2d}{3} \cdot \frac{2d}{3} \cdot \frac{d}{\sqrt{3}} = \frac{16\pi d^3}{27\sqrt{3}}.
$$
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** Rewrite the hypothesis as

$$
\bigl(f''(x) - 2f'(x)\bigr) - 3\bigl(f'(x) - 2f(x)\bigr) \geqslant 0, \quad x \geqslant 0.
$$

Define $$g(x) = f'(x) - 2f(x)$$. Then $$g'(x) - 3g(x) \geqslant 0$$, which is equivalent to $$(g(x)e^{-3x})' \geqslant 0$$ on $$[0, \infty)$$. Thus $$g(x)e^{-3x}$$ is non-decreasing on $$[0, \infty)$$, giving

$$
g(x)e^{-3x} \geqslant g(0) = f'(0) - 2f(0) = -2,
$$

so

$$
f'(x) - 2f(x) \geqslant -2e^{3x}, \quad x \geqslant 0.
$$

Multiplying both sides by $$e^{-2x} > 0$$ yields

$$
(f(x)e^{-2x})' \geqslant -2e^x \iff (f(x)e^{-2x} + 2e^x)' \geqslant 0.
$$

Therefore $$f(x)e^{-2x} + 2e^x$$ is non-decreasing on $$[0, \infty)$$, so

$$
f(x)e^{-2x} + 2e^x \geqslant f(0) + 2 = 3 \iff f(x) \geqslant 3e^{2x} - 2e^{3x}, \quad x \in [0, \infty).
$$
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution 1.** Fix $$A \in M_n(\mathbb{C})$$ and define the linear operator $$\Delta X := AX - XA$$ on $$M_n(\mathbb{C})$$. We need to prove that $$\Delta B$$ is nilpotent.

The condition $$A^2 B + BA^2 = 2ABA$$ is equivalent to

$$
\Delta^2 B = \Delta(\Delta B) = 0. \tag{1}
$$

Moreover, $$\Delta$$ is a derivation (it satisfies the Leibniz rule):

$$
\Delta(XY) = (\Delta X)Y + X(\Delta Y), \quad \forall X, Y \in M_n(\mathbb{C}).
$$

By induction, for any $$k$$ matrices $$X_1, \ldots, X_k \in M_n(\mathbb{C})$$,

$$
\Delta(X_1 \cdots X_k) = (\Delta X_1) X_2 \cdots X_k + \cdots + X_1 \cdots X_{j-1}(\Delta X_j) X_{j+1} \cdots X_k + X_1 \cdots X_{k-1}(\Delta X_k). \tag{2}
$$

Combining (1) and (2) gives

$$
\Delta^k(B^k) = k!(\Delta B)^k, \quad \forall k \in \mathbb{N}. \tag{3}
$$

So it suffices to prove $$\Delta^n(B^n) = 0$$. From (3) and $$\Delta^2 B = 0$$, we get $$\Delta^{k+1}(B^k) = 0$$ for all $$k \in \mathbb{N}$$, and hence

$$
\Delta^k(B^j) = 0, \quad \forall k, j \in \mathbb{N},\ j < k. \tag{4}
$$

By the Cayley–Hamilton theorem, there exist scalars $$\alpha_0, \ldots, \alpha_{n-1} \in \mathbb{C}$$ such that

$$
B^n = \alpha_0 I + \alpha_1 B + \cdots + \alpha_{n-1} B^{n-1}.
$$

Applying $$\Delta^n$$ and using (4) gives $$\Delta^n(B^n) = 0$$, so $$(\Delta B)^n = 0$$.

**Solution 2.** Let $$X = AB - BA$$. Then $$X$$ commutes with $$A$$:

$$
AX - XA = (A^2 B - ABA) - (ABA - BA^2) = A^2 B + BA^2 - 2ABA = 0.
$$

Thus, for every integer $$m \geqslant 0$$,

$$
X^{m+1} = X^m(AB - BA) = AX^m B - X^m BA.
$$

Taking traces and using $$\operatorname{tr}(UV) = \operatorname{tr}(VU)$$, we obtain

$$
\operatorname{tr}(X^{m+1}) = \operatorname{tr}\bigl(A(X^m B)\bigr) - \operatorname{tr}\bigl((X^m B)A\bigr) = 0.
$$

Since $$\operatorname{tr}(X^1), \ldots, \operatorname{tr}(X^n)$$ are the first $$n$$ power sums of the eigenvalues of $$X$$ and they all vanish, all eigenvalues of $$X$$ must be $$0$$. Hence $$X$$ is nilpotent.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Both generating polynomials induce bijections on $$\mathbb{F}_p$$: $$f_1(x) = x + 1$$ is the $$p$$-cycle $$0 \to 1 \to \cdots \to (p - 1) \to 0$$, and $$f_2(x) = x^{p-2} + \cdots + x^2 + 2x + 1 = \frac{x^{p-1} - 1}{x - 1} + x$$ is the transposition $$0 \leftrightarrow 1$$ by Fermat's little theorem ($$f_2(0) = 1$$, $$f_2(1) \equiv 0$$, and $$f_2(x) = x$$ for $$x \notin \{0, 1\}$$).

Composing bijections yields bijections, and reducing modulo $$x^p - x$$ does not change the induced function on $$\mathbb{F}_p$$. Moreover, $$f_1^k \circ f_2 \circ f_1^{p-k}$$ is the adjacent transposition $$k \leftrightarrow k + 1$$ (mod $$p$$), and adjacent transpositions generate the symmetric group $$S_p$$. Therefore every permutation of $$\mathbb{F}_p$$ is represented by some polynomial in $$W$$.

On the other hand, $$W$$ contains only polynomials of degree at most $$p - 1$$, and no two distinct polynomials of degree $$\leqslant p - 1$$ define the same function on $$\mathbb{F}_p$$. Hence $$\lvert W \rvert = p!$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution 1.** (a) We build a direct-sum decomposition $$T = Z_0 \oplus Z_1 \oplus \cdots$$ with a matching decomposition of the column span $$W_0 \oplus W_1 \oplus \cdots$$ such that $$\dim W_k \leqslant n - 1 - k$$.

First, we prove a key claim: *every covering matrix space $$S$$ contains a matrix $$A \in S$$ with $$\operatorname{rk} A \leqslant \dim S - 1$$.*

Choose a minimal covering subspace $$S_0 \subseteq S$$ of dimension $$s = \dim S_0$$, and pick a subspace $$S' \subset S_0$$ of dimension $$s - 1$$. Because $$S_0$$ is minimal, $$S'$$ is not covering, so there exists $$u \in \mathbb{R}^p$$ such that $$Bu \neq 0$$ for all nonzero $$B \in S'$$. Let $$V = S'(u)$$; by rank-nullity, $$\dim V = s - 1$$. Since $$S_0$$ is covering, there is some $$A \in S_0 \setminus S'$$ with $$Au = 0$$. We claim $$\operatorname{Im} A \subseteq V$$.

Suppose otherwise that $$Av \notin V$$ for some $$v \in \mathbb{R}^p$$. For $$\alpha \in \mathbb{R}$$, define $$f_\alpha : S_0 \to \mathbb{R}^m$$ by

$$
f_\alpha(\tau + \beta A) = \tau(u + \alpha v) + \beta Av \quad (\tau \in S',\ \beta \in \mathbb{R}).
$$

Then $$\operatorname{rk} f_0 = s$$, so some $$s \times s$$ minor of $$f_0$$ is nonzero. The corresponding minor of $$f_\alpha$$ is a nonzero polynomial in $$\alpha$$, hence $$\operatorname{rk} f_\alpha = s$$ (i.e., $$\ker f_\alpha = \{0\}$$) for all but finitely many $$\alpha$$. Choosing such an $$\alpha \neq 0$$, we get

$$
0 \neq \tau(u + \alpha v) + \beta Av = (\tau + \alpha^{-1}\beta A)(u + \alpha v)
$$

for all $$(\tau, \beta) \neq (0, 0)$$, contradicting the assumption that $$S_0$$ is covering. Thus $$\operatorname{Im} A \subseteq V$$ and $$\operatorname{rk} A \leqslant s - 1 \leqslant \dim S - 1$$.

Now let $$T$$ be a minimal covering matrix space of dimension $$n$$. Pick $$A \in T$$ such that $$W_0 = \operatorname{Im} A$$ has $$w_0 = \dim W_0 \leqslant n - 1$$. Set $$Z_0 = \{B \in T : \operatorname{Im} B \subseteq W_0\}$$ and $$t_0 = \dim Z_0 \geqslant 1$$. If $$T = Z_0$$, then $$\delta(T) \leqslant w_0 \leqslant n - 1$$ and we are done. Otherwise write $$T = Z_0 \oplus T_1$$ and $$\mathbb{R}^m = W_0 \oplus V_1$$, and let $$\pi_1 : \mathbb{R}^m \to \mathbb{R}^m$$ be the projection onto $$V_1$$. Define

$$
T_1^\sharp = \{\pi_1 \tau_1 : \tau_1 \in T_1\}.
$$

Then $$\pi_1^\sharp : T_1 \to T_1^\sharp$$ is an isomorphism (so $$\dim T_1^\sharp = n - t_0$$) and $$\delta(T) = w_0 + \delta(T_1^\sharp)$$.

We verify that $$T_1^\sharp$$ is also a covering matrix space. Suppose not; then there exists $$v_1 \in \mathbb{R}^p$$ with $$\pi_1 \tau_1(v_1) \neq 0$$ for all nonzero $$\tau_1 \in T_1$$. By minimality of $$T$$, $$Z_0$$ is not covering, so there exists $$u_1 \in \mathbb{R}^p$$ with $$\tau_0(u_1) \neq 0$$ for all nonzero $$\tau_0 \in Z_0$$. Consider $$g_\alpha : Z_0 \to W_0$$, $$\tau_0 \mapsto \tau_0(u_1 + \alpha v_1)$$, and $$h_\beta : T_1 \to V_1$$, $$\tau_1 \mapsto \pi_1(\tau_1(v_1 + \beta u_1))$$. Since $$\operatorname{rk} g_0 = t_0$$ and $$\operatorname{rk} h_0 = n - t_0$$, the same minor argument shows that both $$g_\alpha$$ and $$h_{\alpha^{-1}}$$ are injective for all but finitely many $$\alpha \neq 0$$. For such an $$\alpha$$, if $$(\tau_0 + \tau_1)(u_1 + \alpha v_1) = 0$$, applying $$\pi_1$$ forces $$\tau_1 = 0$$, and then $$g_\alpha(\tau_0) = 0$$ forces $$\tau_0 = 0$$, contradicting that $$T$$ is covering.

Repeating this reduction on $$T_1^\sharp, T_2^\sharp, \ldots$$ produces $$w_0 \leqslant n - 1$$, $$w_1 \leqslant n - t_0 - 1 \leqslant n - 2$$, etc., giving

$$
\delta(T) = w_0 + \delta(T_1^\sharp) = w_0 + w_1 + \delta(T_2^\sharp) = \cdots \leqslant (n - 1) + (n - 2) + \cdots + 1 = \binom{n}{2}.
$$

(b) For any $$n \geqslant 1$$, consider $$\binom{n}{2} \times n$$ matrices whose rows are indexed by pairs $$(i, j)$$ with $$1 \leqslant i < j \leqslant n$$. For each $$u = (u_1, \ldots, u_n) \in \mathbb{R}^n$$, define $$A(u)$$ by

$$
(A(u))_{(i,j), k} = \begin{cases}
u_i, & k = j, \\
-u_j, & k = i, \\
0, & \text{otherwise.}
\end{cases}
$$

Clearly $$\ker A(u) = \mathbb{R} \cdot u$$ for every $$u \neq 0$$, so $$S = \{A(u) : u \in \mathbb{R}^n\}$$ is a minimal covering matrix space of dimension $$n$$. Moreover, for each $$1 \leqslant i < j \leqslant n$$, the $$j$$-th column of $$A(e_i)$$ is the $$(i, j)$$-th standard basis vector of $$\mathbb{R}^{\binom{n}{2}}$$. Thus $$\delta(S) = \binom{n}{2}$$.

**Solution 2.** (for part a)

Put $$X = \mathbb{R}^p$$ and $$Y = \mathbb{R}^m$$. For each $$x \in X$$, let $$\mu_x : T \to Y$$ be the evaluation map $$\tau \mapsto \tau(x)$$. Since $$T$$ is covering, $$\dim \ker \mu_x > 0$$ for all $$x \in X$$. Set $$U = \{x \in X : \dim \ker \mu_x = 1\}$$.

Let $$T_1 = \operatorname{span}\{\ker \mu_x : x \in U\}$$. We claim $$T_1 = T$$: otherwise choose a subspace $$T' \subset T$$ of dimension $$n - 1$$ containing $$T_1$$. For $$x \in U$$, $$(\ker \mu_x) \cap T' = \ker \mu_x \neq \{0\}$$; for $$x \notin U$$, $$\dim \ker \mu_x \geqslant 2$$ so $$(\ker \mu_x) \cap T' \neq \{0\}$$ by dimension counting. Thus $$T'$$ would be a covering subspace, contradicting minimality of $$T$$.

Choose $$x_1, \ldots, x_n \in U$$ and $$\tau_1, \ldots, \tau_n \in T$$ such that $$\ker \mu_{x_i} = \mathbb{R}\tau_i$$ and $$\{\tau_1, \ldots, \tau_n\}$$ is a basis of $$T$$. Extend $$x_1, \ldots, x_n$$ to a spanning set $$x_1, \ldots, x_d$$ of $$X$$, and put $$y_{ij} = \tau_i(x_j)$$. The vectors $$y_{ij}$$ span the column space of $$T$$, and $$y_{ii} = 0$$. It suffices to show that every $$y_{ij}$$ with $$i < j$$ lies in $$\operatorname{span}\{y_{ki} : 1 \leqslant k \leqslant n\}$$, because then $$\{y_{ij} : i > j\}$$ spans the column space, yielding $$\delta(T) \leqslant \binom{n}{2}$$.

*Lemma.* For any $$x_0 \in U$$, nonzero $$\tau_0 \in \ker \mu_{x_0}$$, and $$x \in X$$, there exists $$\tau \in T$$ such that $$\tau_0(x) = \tau(x_0)$$.

*Proof.* Since $$\operatorname{rk} \mu_{x_0} = n - 1$$, we also have $$\operatorname{rk} \mu_{x_0 + \varepsilon x} = n - 1$$ for all sufficiently small $$\varepsilon$$. Hence there exists a rational map $$\tau(\varepsilon) \in T$$ with $$\tau(0) = \tau_0$$ satisfying $$\mu_{x_0 + \varepsilon x}(\tau(\varepsilon)) = 0$$. Differentiating at $$\varepsilon = 0$$ yields $$\mu_{x_0}(\tau'(0)) + \mu_x(\tau_0) = 0$$, so $$\tau = -\tau'(0)$$ works.
</details>

<p class="mp-credit">Source: IMC 2009, Budapest, Hungary, Day 2, July 25–30, 2009, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

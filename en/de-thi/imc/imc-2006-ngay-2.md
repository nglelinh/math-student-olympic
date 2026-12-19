---
layout: page
title: "IMC 2006, Day 2 (20–26 July 2006)"
lang: en
permalink: /en/de-thi/imc/imc-2006-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2006, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      13th International Mathematics Competition for University Students (IMC) &middot; Odessa &middot; Second Day, 20–26 July 2006 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Second Day paper consists of 6 problems, numbered from 1 to 6 (20 points each). The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$V$$ be a convex polygon with $$n$$ vertices.

(a) Prove that if $$n$$ is divisible by $$3$$ then $$V$$ can be triangulated (i.e. dissected into non-overlapping triangles whose vertices are vertices of $$V$$) so that each vertex of $$V$$ is the vertex of an odd number of triangles.

(b) Prove that if $$n$$ is not divisible by $$3$$ then $$V$$ can be triangulated so that there are exactly two vertices that are the vertices of an even number of the triangles.

*(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Find all functions $$f : \mathbb{R} \to \mathbb{R}$$ such that for any real numbers $$a < b$$, the image $$f([a, b])$$ is a closed interval of length $$b - a$$.

*(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Compare $$\tan(\sin x)$$ and $$\sin(\tan x)$$ for all $$x \in \left(0, \frac{\pi}{2}\right)$$.

*(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$v_0$$ be the zero vector in $$\mathbb{R}^n$$ and let $$v_1, v_2, \ldots, v_{n+1} \in \mathbb{R}^n$$ be such that the Euclidean norm $$\vert v_i - v_j\vert$$ is rational for every $$0 \le i, j \le n + 1$$. Prove that $$v_1, \ldots, v_{n+1}$$ are linearly dependent over the rationals.

*(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Prove that there exists an infinite number of relatively prime pairs $$(m, n)$$ of positive integers such that the equation

$$
(x + m)^3 = nx
$$

has three distinct integer roots.

*(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$A_i, B_i, S_i$$ ($$i = 1, 2, 3$$) be invertible real $$2 \times 2$$ matrices such that

(1) not all $$A_i$$ have a common real eigenvector;

(2) $$A_i = S_i^{-1} B_i S_i$$ for all $$i = 1, 2, 3$$;

(3) $$A_1 A_2 A_3 = B_1 B_2 B_3 = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$$.

Prove that there is an invertible real $$2 \times 2$$ matrix $$S$$ such that $$A_i = S^{-1} B_i S$$ for all $$i = 1, 2, 3$$.

*(20 points)*
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** Apply induction on $$n$$. For the initial cases $$n = 3, 4, 5$$, choose the triangulations as follows:

- $$n = 3$$: the triangle itself (all 3 vertices have degree 1, odd);
- $$n = 4$$: draw one diagonal (the two endpoints of the diagonal have degree 2, even; the other two vertices have degree 1, odd);
- $$n = 5$$: draw both diagonals from a single vertex (that vertex has degree 3, odd; its two neighbors have degree 1, odd; the remaining two opposite vertices have degree 2, even).

Now assume that the statement is true for some $$n = k$$ and consider the case $$n = k + 3$$. Denote the vertices of $$V$$ by $$P_1, \ldots, P_{k+3}$$. Apply the induction hypothesis on the polygon $$P_1 P_2 \ldots P_k$$; in this triangulation each of vertices $$P_1, \ldots, P_k$$ belongs to an odd number of triangles, except two vertices if $$k$$ is not divisible by $$3$$. Now add triangles $$P_1 P_k P_{k+2}$$, $$P_k P_{k+1} P_{k+2}$$ and $$P_1 P_{k+2} P_{k+3}$$. This way we introduce two new triangles at vertices $$P_1$$ and $$P_k$$ so parity is preserved. The vertices $$P_{k+1}$$, $$P_{k+2}$$ and $$P_{k+3}$$ belong to $$1$$, $$3$$ and $$1$$ new triangles respectively (all odd). Therefore, the number of vertices shared by an even number of triangles remains the same as in polygon $$P_1 P_2 \ldots P_k$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** The functions $$f(x) = x + c$$ and $$f(x) = -x + c$$ with some constant $$c$$ obviously satisfy the condition of the problem. We will prove now that these are the only functions with the desired property.

Let $$f$$ be such a function. Then $$f$$ clearly satisfies $$\vert f(x) - f(y)\vert \le \vert x - y\vert$$ for all $$x, y$$; therefore, $$f$$ is continuous. Given $$x, y$$ with $$x < y$$, let $$a, b \in [x, y]$$ be such that $$f(a)$$ is the maximum and $$f(b)$$ is the minimum of $$f$$ on $$[x, y]$$. Then $$f([x, y]) = [f(b), f(a)]$$; hence

$$
y - x = f(a) - f(b) \le \vert a - b\vert \le y - x.
$$

This implies $$\{a, b\} = \{x, y\}$$, and therefore $$f$$ is a monotone function. Suppose $$f$$ is increasing. Then $$f(x) - f(y) = x - y$$ implies $$f(x) - x = f(y) - y$$, which says that $$f(x) = x + c$$ for some constant $$c$$. Similarly, the case of a decreasing function $$f$$ leads to $$f(x) = -x + c$$ for some constant $$c$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** Let $$f(x) = \tan(\sin x) - \sin(\tan x)$$. Then

$$
f'(x) = \frac{\cos x}{\cos^2(\sin x)} - \frac{\cos(\tan x)}{\cos^2 x} = \frac{\cos^3 x - \cos(\tan x) \cdot \cos^2(\sin x)}{\cos^2 x \cdot \cos^2(\sin x)}.
$$

Let $$0 < x < \arctan \frac{\pi}{2}$$. It follows from the AM-GM inequality and the concavity of cosine on $$\left(0, \frac{\pi}{2}\right)$$ that

$$
\sqrt[3]{\cos(\tan x) \cdot \cos^2(\sin x)} < \frac{1}{3}[\cos(\tan x) + 2\cos(\sin x)] \le \cos\left[\frac{\tan x + 2\sin x}{3}\right] < \cos x,
$$

where the last inequality follows from

$$
\left[\frac{\tan x + 2\sin x}{3}\right]' = \frac{1}{3}\left[\frac{1}{\cos^2 x} + 2\cos x\right] \ge \sqrt[3]{\frac{1}{\cos^2 x} \cdot \cos x \cdot \cos x} = 1.
$$

This proves that $$\cos^3 x - \cos(\tan x) \cdot \cos^2(\sin x) > 0$$, so $$f'(x) > 0$$, and hence $$f$$ increases on the interval $$\left[0, \arctan \frac{\pi}{2}\right]$$. To end the proof it is enough to notice that (recall that $$4 + \pi^2 < 16$$)

$$
\tan\left[\sin\left(\arctan \frac{\pi}{2}\right)\right] = \tan\frac{\pi/2}{\sqrt{1 + \pi^2/4}} > \tan\frac{\pi}{4} = 1.
$$

This implies that if $$x \in \left[\arctan \frac{\pi}{2}, \frac{\pi}{2}\right)$$ then $$\tan(\sin x) > 1$$ and therefore $$f(x) > 0$$.

Hence $$\tan(\sin x) > \sin(\tan x)$$ for all $$x \in \left(0, \frac{\pi}{2}\right)$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** By passing to a subspace we can assume that $$v_1, \ldots, v_n$$ are linearly independent over the reals. Then there exist $$\lambda_1, \ldots, \lambda_n \in \mathbb{R}$$ satisfying

$$
v_{n+1} = \sum_{j=1}^n \lambda_j v_j.
$$

We shall prove that $$\lambda_j$$ is rational for all $$j$$. From

$$
-2 \langle v_i, v_j \rangle = \vert v_i - v_j\vert^2 - \vert v_i\vert^2 - \vert v_j\vert^2
$$

we get that $$\langle v_i, v_j \rangle$$ is rational for all $$i, j$$. Define $$A$$ to be the rational $$n \times n$$-matrix $$A_{ij} = \langle v_i, v_j \rangle$$, $$w \in \mathbb{Q}^n$$ to be the vector $$w_i = \langle v_i, v_{n+1} \rangle$$, and $$\lambda \in \mathbb{R}^n$$ to be the vector $$(\lambda_i)_i$$. Then,

$$
\langle v_i, v_{n+1} \rangle = \sum_{j=1}^n \lambda_j \langle v_i, v_j \rangle
$$

gives $$A\lambda = w$$. Since $$v_1, \ldots, v_n$$ are linearly independent, $$A$$ is invertible. The entries of $$A^{-1}$$ are rationals, therefore $$\lambda = A^{-1} w \in \mathbb{Q}^n$$, and we are done.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** Substituting $$y = x + m$$, we can replace the equation by

$$
y^3 - ny + mn = 0.
$$

Let two roots be $$u$$ and $$v$$; the third one must be $$w = -(u + v)$$ since the sum is $$0$$. The roots must also satisfy

$$
uv + uw + vw = -(u^2 + uv + v^2) = -n, \qquad \text{i.e. } u^2 + uv + v^2 = n
$$

and

$$
uvw = -uv(u + v) = mn.
$$

So we need some integer pairs $$(u, v)$$ such that $$uv(u + v)$$ is divisible by $$u^2 + uv + v^2$$. Look for such pairs in the form $$u = kp$$, $$v = kq$$. Then

$$
u^2 + uv + v^2 = k^2(p^2 + pq + q^2),
$$

and

$$
uv(u + v) = k^3 pq(p + q).
$$

Choosing $$p, q$$ such that they are coprime, then setting $$k = p^2 + pq + q^2$$, we have $$\frac{uv(u + v)}{u^2 + uv + v^2} = pq(p + q)$$.

Substituting back to the original quantities, we obtain the family of cases

$$
n = (p^2 + pq + q^2)^3, \qquad m = p^2 q + pq^2,
$$

and the three roots are $$x_1 = p^3$$, $$x_2 = q^3$$, $$x_3 = -(p + q)^3$$ (as printed in the official solution PDF).
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** We note that the problem is trivial if $$A_j = \lambda I$$ for some $$j$$, so suppose this is not the case. Consider then first the situation where *some* $$A_j$$, say $$A_3$$, has two distinct real eigenvalues. We may assume that $$A_3 = B_3 = \begin{pmatrix} \lambda & 0 \\ 0 & \mu \end{pmatrix}$$ by conjugating both sides. Let $$A_2 = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$$ and $$B_2 = \begin{pmatrix} a' & b' \\ c' & d' \end{pmatrix}$$. Then

$$
\begin{aligned}
a + d &= \operatorname{Tr} A_2 = \operatorname{Tr} B_2 = a' + d' \\
a\lambda + d\mu &= \operatorname{Tr}(A_2 A_3) = \operatorname{Tr} A_1^{-1} = \operatorname{Tr} B_1^{-1} = \operatorname{Tr}(B_2 B_3) = a'\lambda + d'\mu.
\end{aligned}
$$

Hence $$a = a'$$ and $$d = d'$$ and so also $$bc = b' c'$$. Now we cannot have $$c = 0$$ or $$b = 0$$, for then $$(1, 0)^\top$$ or $$(0, 1)^\top$$ would be a common eigenvector of all $$A_j$$. The matrix $$S = \begin{pmatrix} c' & 0 \\ 0 & c \end{pmatrix}$$ conjugates $$A_2 = S^{-1} B_2 S$$, and as $$S$$ commutes with $$A_3 = B_3$$, it follows that $$A_j = S^{-1} B_j S$$ for all $$j$$.

If the distinct eigenvalues of $$A_3 = B_3$$ are not real, we know from above that $$A_j = S^{-1} B_j S$$ for some $$S \in \mathrm{GL}_2(\mathbb{C})$$ unless all $$A_j$$ have a common eigenvector over $$\mathbb{C}$$. Even if they do, say $$A_j v = \lambda_j v$$, by taking the conjugate square root it follows that $$A_j$$'s can be simultaneously diagonalized. If $$A_2 = \begin{pmatrix} a & 0 \\ 0 & d \end{pmatrix}$$ and $$B_2 = \begin{pmatrix} a' & b' \\ c' & d' \end{pmatrix}$$, it follows as above that $$a = a'$$, $$d = d'$$ and so $$b' c' = 0$$. Now $$B_2$$ and $$B_3$$ (and hence $$B_1$$ too) have a common eigenvector over $$\mathbb{C}$$ so they too can be simultaneously diagonalized. And so $$S A_j = B_j S$$ for some $$S \in \mathrm{GL}_2(\mathbb{C})$$ in either case. Let $$S_0 = \operatorname{Re} S$$ and $$S_1 = \operatorname{Im} S$$. By separating the real and imaginary components, we are done if either $$S_0$$ or $$S_1$$ is invertible. If not, $$S_0$$ may be conjugated to some $$T^{-1} S_0 T = \begin{pmatrix} x & 0 \\ y & 0 \end{pmatrix}$$, with $$(x, y)^\top \neq (0, 0)^\top$$, and it follows that all $$A_j$$ have a common eigenvector $$T(0, 1)^\top$$, a contradiction.

We are left with the case when *no* $$A_j$$ has distinct eigenvalues; then these eigenvalues by necessity are real. By conjugation and division by scalars we may assume that $$A_3 = \begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$$ and $$b \neq 0$$. By further conjugation by upper-triangular matrices (which preserves the shape of $$A_3$$ up to the value of $$b$$) we can also assume that $$A_2 = \begin{pmatrix} 0 & u \\ 1 & v \end{pmatrix}$$. Here $$v^2 = \operatorname{Tr}^2 A_2 = 4 \det A_2 = -4u$$. Now $$A_1 = A_3^{-1} A_2^{-1} = \begin{pmatrix} -(b+v)/u & 1 \\ 1/u & 0 \end{pmatrix}$$, and hence $$(b + v)^2 / u^2 = \operatorname{Tr}^2 A_1 = 4 \det A_1 = -4/u$$. Comparing these two it follows that $$b = -2v$$. What we have done is simultaneously reduced all $$A_j$$ to matrices whose entries depend on $$u$$ and $$v$$ ($$= -\det A_2$$ and $$\operatorname{Tr} A_2$$, respectively) only, but these themselves are invariant under similarity. So $$B_j$$'s can be simultaneously reduced to the very same matrices.
</details>

<p class="mp-credit">Source: 13th IMC, Odessa, July 20–26, 2006, Second Day, Questions and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

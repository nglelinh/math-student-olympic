---
layout: page
title: "IMC 2008, Day 1 (27 July 2008)"
lang: en
permalink: /en/de-thi/imc/imc-2008-ngay-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2008, Day 1</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 1, 27 July 2008, Blagoevgrad, Bulgaria &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 1 paper consists of 6 problems, numbered from 1 to 6. The problems and official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Find all continuous functions $$f : \mathbb{R} \to \mathbb{R}$$ such that $$f(x) - f(y)$$ is rational for all real numbers $$x$$ and $$y$$ whose difference $$x - y$$ is rational.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$V$$ be the real vector space of all real polynomials in one variable, and let $$P : V \to \mathbb{R}$$ be a linear functional. Assume that whenever $$f, g \in V$$ satisfy $$P(fg) = 0$$, we have $$P(f) = 0$$ or $$P(g) = 0$$. Prove that there exist real numbers $$x_0, c$$ such that $$P(f) = c f(x_0)$$ for all $$f \in V$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Let $$p$$ be a polynomial with integer coefficients and let $$a_1 < a_2 < \cdots < a_k$$ be integers.

a) Prove that there exists $$a \in \mathbb{Z}$$ such that $$p(a_i)$$ divides $$p(a)$$ for every $$i = 1, 2, \ldots, k$$.

b) Does there always exist $$a \in \mathbb{Z}$$ such that the product $$p(a_1) \cdot p(a_2) \cdots p(a_k)$$ divides $$p(a)$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** A triple $$(a_1, a_2, a_3)$$ of nonnegative real numbers is called *better* than $$(b_1, b_2, b_3)$$ if **two out of the three** inequalities $$a_1 > b_1$$, $$a_2 > b_2$$, $$a_3 > b_3$$ hold. A triple $$(x, y, z)$$ is called *special* if $$x, y, z \geqslant 0$$ and $$x + y + z = 1$$. Determine all natural numbers $$n$$ for which there exists a set $$S$$ of $$n$$ special triples such that for every special triple, at least one triple in $$S$$ is *better* than it.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Does there exist a finite group $$G$$ with a normal subgroup $$H$$ such that $$\lvert \operatorname{Aut} H \rvert > \lvert \operatorname{Aut} G \rvert$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** For a permutation $$\sigma = (i_1, i_2, \ldots, i_n)$$ of $$(1, 2, \ldots, n)$$, define $$D(\sigma) = \sum_{k=1}^n \lvert i_k - k \rvert$$. Let $$Q(n, d)$$ denote the number of permutations $$\sigma$$ of $$(1, 2, \ldots, n)$$ with $$D(\sigma) = d$$. Prove that $$Q(n, d)$$ is even for all $$d \geqslant 2n$$.
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** The solutions are precisely $$f(x) = ax + b$$ with $$a \in \mathbb{Q}$$ and $$b \in \mathbb{R}$$, which clearly satisfy the requirement.

Conversely, assume $$f$$ has the given property. For any fixed $$q \in \mathbb{Q}$$, the function $$g_q(x) = f(x + q) - f(x)$$ is continuous and takes only rational values, so $$g_q$$ must be constant.

Set $$a = f(1) - f(0) \in \mathbb{Q}$$ and $$b = f(0) \in \mathbb{R}$$. For any positive integer $$n$$, let $$r = f(1/n) - f(0)$$. Since $$f(x + 1/n) - f(x) = r$$ for all $$x$$, telescoping gives

$$
f(k/n) - f(0) = \sum_{j=1}^k \bigl(f(j/n) - f((j - 1)/n)\bigr) = kr
$$

and

$$
f(-k/n) - f(0) = -\sum_{j=1}^k \bigl(f(-(j - 1)/n) - f(-j/n)\bigr) = -kr
$$

for all integers $$k \geqslant 1$$. Taking $$k = n$$ yields $$a = f(1) - f(0) = nr$$, so $$r = a/n$$. Thus $$f(k/n) = a(k/n) + b$$ for all integers $$k$$ and $$n > 0$$, i.e., $$f(x) = ax + b$$ on $$\mathbb{Q}$$. By continuity of $$f$$ and density of $$\mathbb{Q}$$ in $$\mathbb{R}$$, we conclude $$f(x) = ax + b$$ for all $$x \in \mathbb{R}$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution.** If $$P = 0$$, take $$c = 0$$. So assume $$P \neq 0$$.

Pick $$f \in V$$ with $$P(f) \neq 0$$. Then $$P(f^2) \neq 0$$, so $$P(f^2) = a P(f)$$ for some nonzero $$a \in \mathbb{R}$$. From $$0 = P(f^2 - af) = P(f(f - a))$$, we deduce $$P(f - a) = 0$$, hence $$P(a) = P(f) \neq 0$$, and thus $$P(1) \neq 0$$. Rescaling $$P$$ by $$1/P(1)$$, we may assume $$P(1) = 1$$.

Let $$b = -P(X)$$, so $$P(X + b) = 0$$. Replacing $$P$$ by the shifted linear functional $$\hat{P}(f(X)) = P(f(X + b))$$, we may further assume $$P(X) = 0$$.

We prove by induction that $$P(X^k) = 0$$ for all $$k \geqslant 1$$. Suppose this holds for all $$1 \leqslant k < n$$. Put $$e = -P(X^n)$$, so $$P(X^n + e) = 0$$. By the induction hypothesis, all intermediate terms $$X^j$$ ($$1 \leqslant j < n$$) vanish under $$P$$, so

$$
P\bigl((X + e)(X + 1)^{n-1}\bigr) = P(X^n + e) = 0.
$$

Since $$P(X + 1) = P(X) + P(1) = 1 \neq 0$$, the hypothesis forces $$P(X + e) = 0$$, so $$e = 0$$ and $$P(X^n) = 0$$.

Since $$P(1) = 1$$ and $$P(X^k) = 0$$ for every $$k \geqslant 1$$, we have $$P(f) = f(0)$$ for all $$f \in V$$. Undoing the shift and rescaling gives $$P(f) = c f(x_0)$$ with $$c = P(1)$$ and $$x_0 = -P(X)/P(1)$$.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** a) If $$p(a_i) = 0$$ for some $$i$$, take $$a = a_i$$. Otherwise all $$p(a_i)$$ are nonzero.

For $$p(a_1)$$ and $$p(a_2)$$, we can factor $$\operatorname{lcm}(p(a_1), p(a_2)) = st$$ with $$\gcd(s, t) = 1$$, $$s \mid p(a_1)$$, and $$t \mid p(a_2)$$. Since $$\gcd(s, t) = 1$$, there exist integers $$m, n$$ such that

$$
a_1 + sn = a_2 + tm =: b_2.
$$

Since $$p \in \mathbb{Z}[x]$$, we have $$s \mid p(a_1 + sn) - p(a_1)$$ and $$t \mid p(a_2 + tm) - p(a_2)$$, so $$s \mid p(b_2)$$ and $$t \mid p(b_2)$$. Thus $$st \mid p(b_2)$$, meaning both $$p(a_1)$$ and $$p(a_2)$$ divide $$p(b_2)$$.

Repeating inductively, we find $$b_3$$ such that $$p(a_3) \mid p(b_3)$$ and $$p(b_2) \mid p(b_3)$$, and so on, eventually yielding $$a = b_k$$ divisible by every $$p(a_i)$$.

b) **No.** Consider $$p(x) = 2x^2 + 2$$ with $$a_1 = 0, a_2 = 1$$. We have $$p(0) = 2$$ and $$p(1) = 4$$, so $$p(0)p(1) = 8$$. However, $$p(a) = 2(a^2 + 1)$$ is never divisible by $$8$$ for any integer $$a$$, since $$a^2 + 1 \not\equiv 0 \pmod{4}$$.

*Remark.* Even if we require $$p(a)$$ in part (a) to be a *nonzero* multiple of every $$p(a_i)$$, the statement still holds: adding a multiple $$n p(a_1)\cdots p(a_k)$$ to $$a$$ preserves divisibility by every $$p(a_i)$$, and a nonzero polynomial takes a nonzero value for some $$n$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** The answer is $$n \geqslant 4$$.

For $$n = 4$$, consider the set of four special triples:

$$
\left(0, \frac{8}{15}, \frac{7}{15}\right), \quad \left(\frac{2}{5}, 0, \frac{3}{5}\right), \quad \left(\frac{3}{5}, \frac{2}{5}, 0\right), \quad \left(\frac{2}{15}, \frac{11}{15}, \frac{2}{15}\right).
$$

Suppose a special triple $$(x, y, z)$$ is *not* worse than the first three triples. Then:
- from $$\left(0, \frac{8}{15}, \frac{7}{15}\right)$$: $$y \geqslant \frac{8}{15}$$ or $$z \geqslant \frac{7}{15}$$;
- from $$\left(\frac{2}{5}, 0, \frac{3}{5}\right)$$: $$x \geqslant \frac{2}{5}$$ or $$z \geqslant \frac{3}{5}$$;
- from $$\left(\frac{3}{5}, \frac{2}{5}, 0\right)$$: $$x \geqslant \frac{3}{5}$$ or $$y \geqslant \frac{2}{5}$$.

Using $$x + y + z = 1$$ and $$x, y, z \geqslant 0$$:
- If $$x < \frac{2}{5}$$, then $$y \geqslant \frac{2}{5}$$ and $$z \geqslant \frac{3}{5}$$, forcing $$(x, y, z) = \left(0, \frac{2}{5}, \frac{3}{5}\right)$$, which is beaten by $$\left(\frac{2}{15}, \frac{11}{15}, \frac{2}{15}\right)$$.
- If $$y < \frac{2}{5}$$, then $$x \geqslant \frac{3}{5}$$ and $$z \geqslant \frac{7}{15}$$, contradicting $$x + y + z = 1$$.
- If $$z < \frac{7}{15}$$, then $$x \geqslant \frac{2}{5}$$ and $$y \geqslant \frac{8}{15}$$, so $$z \leqslant \frac{1}{15}$$ and $$y \leqslant \frac{3}{5}$$, which is beaten by $$\left(\frac{2}{15}, \frac{11}{15}, \frac{2}{15}\right)$$.

Thus every special triple is beaten by at least one of these four triples (and for $$n > 4$$, add arbitrary extra special triples).

Now let $$S = \{(x_1, y_1, z_1), (x_2, y_2, z_2), (x_3, y_3, z_3)\}$$ be any set of 3 special triples. Set $$a = \min x_i$$, $$b = \min y_i$$, $$c = \min z_i$$. If $$a + b + c = 1$$, all three triples equal $$(a, b, c)$$ and the claim is trivial. Otherwise $$1 - a - b - c > 0$$, and shifting/rescaling via

$$
(x_i', y_i', z_i') = \left(\frac{x_i - a}{1 - a - b - c},\, \frac{y_i - b}{1 - a - b - c},\, \frac{z_i - c}{1 - a - b - c}\right)
$$

reduces the problem to the case $$a = b = c = 0$$ (any winning triple $$(x, y, z)$$ for $$S_1$$ maps back to $$((1 - a - b - c)x + a, (1 - a - b - c)y + b, (1 - a - b - c)z + c)$$ for $$S$$).

If some triple in $$S$$ has two zeroes, no special triple can be worse than it; taking either of the other two triples that is not worse than the remaining one gives a triple not worse than any element of $$S$$.

Otherwise each triple has at most one zero. Permuting triples and coordinates simultaneously, we may assume $$x_1 = y_2 = z_3 = 0$$ and $$x_2 \geqslant x_3$$.
- If $$z_2 \geqslant z_1$$, then $$(x_2, 0, z_2)$$ is not worse than any triple in $$S$$.
- If $$z_1 \geqslant z_2$$ and $$y_1 \geqslant y_3$$, then $$(0, y_1, z_1)$$ is not worse than any triple in $$S$$.
- Otherwise $$z_1 \geqslant z_2$$, $$y_3 \geqslant y_1$$, and $$x_2 \geqslant x_3$$. The sum of the three pairs $$(x_2, y_1)$$, $$(z_1, x_3)$$, $$(y_3, z_2)$$ is $$3$$, so at least one pair sums to at most $$1$$:
  - if $$x_2 + y_1 \leqslant 1$$, take $$(x_2, 1 - x_2, 0)$$;
  - if $$z_1 + x_3 \leqslant 1$$, take $$(1 - z_1, 0, z_1)$$;
  - if $$y_3 + z_2 \leqslant 1$$, take $$(0, y_3, 1 - y_3)$$.

In all cases we obtain a special triple not worse than any triple in $$S$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** **Yes.** Let $$H = \mathbb{F}_2^3$$ be the elementary abelian group of order $$8$$. Then $$\operatorname{Aut} H \cong \mathrm{GL}_3(\mathbb{F}_2)$$, which has order

$$
(8 - 1)(8 - 2)(8 - 4) = 7 \cdot 6 \cdot 4 = 168.
$$

Let $$\phi : (x_1, x_2, x_3) \mapsto (x_2, x_3, x_1)$$ be the cyclic coordinate shift of order $$3$$, and let $$T = \{a^0, a^1, a^2\} \cong \mathbb{Z}/3\mathbb{Z}$$ act on $$H$$ via $$\tau(a) = \phi$$. Form the semidirect product $$G = H \rtimes_\tau T$$ of order $$24$$:

$$
G = \{b a^i : b \in H,\ i \in \mathbb{Z}/3\mathbb{Z}\}, \quad ab = \phi(b)a.
$$

The identity $$e$$ has order $$1$$, and the $$7$$ non-identity elements of $$H$$ have order $$2$$. For any $$b \in H$$, setting $$g = ba$$ gives $$g^2 = b\phi(b)a^2 \neq e$$ and

$$
g^3 = b\phi(b)\phi^2(b)a^3 = \psi(b),
$$

where $$\psi(x_1, x_2, x_3) = (x_1 + x_2 + x_3)(1, 1, 1)$$. Thus $$g$$ has order $$3$$ for the $$4$$ elements $$b \in \ker \psi$$, and order $$6$$ for the $$4$$ elements $$b \notin \ker \psi$$. The same holds for $$ba^2$$. In total, $$G$$ has:
- $$1$$ element of order $$1$$,
- $$7$$ elements of order $$2$$,
- $$8$$ elements of order $$3$$,
- $$8$$ elements of order $$6$$.

Pick any $$b_0 \in H \setminus \ker \psi$$. Then $$G$$ is generated by $$b_0$$ (order $$2$$) and $$a$$ (order $$3$$). Since any automorphism of $$G$$ is uniquely determined by the images of $$b_0$$ and $$a$$ (which must preserve element orders), we obtain

$$
\lvert \operatorname{Aut} G \rvert \leqslant 7 \cdot 8 = 56 < 168 = \lvert \operatorname{Aut} H \rvert.
$$

*Remark.* Equivalently, $$H = \langle (12), (34), (56) \rangle$$ and $$G = \langle (135)(246), (12) \rangle$$ as subgroups of $$S_6$$.
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** Consider the $$n \times n$$ determinant

$$
\Delta(x) = \begin{vmatrix}
1 & x & \ldots & x^{n-1} \\
x & 1 & \ldots & x^{n-2} \\
\vdots & \vdots & \ddots & \vdots \\
x^{n-1} & x^{n-2} & \ldots & 1
\end{vmatrix},
$$

whose $$(i, j)$$-entry is $$x^{\lvert i - j \rvert}$$. Expanding by definition gives

$$
\Delta(x) = \sum_{(i_1, \ldots, i_n) \in S_n} (-1)^{\operatorname{inv}(i_1, \ldots, i_n)} x^{D(i_1, \ldots, i_n)},
$$

so $$Q(n, d)$$ has the same parity as the coefficient of $$x^d$$ in $$\Delta(x)$$.

To evaluate $$\Delta(x)$$, eliminate all entries below the main diagonal by successively subtracting $$x$$ times row $$(n - 1)$$ from row $$n$$, $$x$$ times row $$(n - 2)$$ from row $$(n - 1)$$, ..., and finally $$x$$ times row $$1$$ from row $$2$$:

$$
\Delta(x) = \begin{vmatrix}
1 & x & \ldots & x^{n-2} & x^{n-1} \\
0 & 1 - x^2 & \ldots & x^{n-3} - x^{n-1} & x^{n-2} - x^n \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & \ldots & 1 - x^2 & x - x^3 \\
0 & 0 & \ldots & 0 & 1 - x^2
\end{vmatrix} = (1 - x^2)^{n-1}.
$$

Since $$\deg\bigl((1 - x^2)^{n-1}\bigr) = 2n - 2$$, for every $$d \geqslant 2n$$ the coefficient of $$x^d$$ in $$\Delta(x)$$ is $$0$$. Hence $$Q(n, d)$$ is even.
</details>

<p class="mp-credit">Source: IMC 2008, Blagoevgrad, Bulgaria, Day 1, July 27, 2008, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

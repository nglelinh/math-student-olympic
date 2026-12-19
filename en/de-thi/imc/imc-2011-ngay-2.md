---
layout: page
title: "IMC 2011, Day 2 (31 July 2011)"
lang: en
permalink: /en/de-thi/imc/imc-2011-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 2011, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, 31 July 2011 &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 5 problems, numbered from 1 to 5. The problems and the official solutions of all 5 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Let $$(a_n)_{n=0}^{\infty}$$ be a sequence with $$\frac{1}{2} < a_n < 1$$ for all $$n \ge 0$$. Define the sequence $$(x_n)_{n=0}^{\infty}$$ by

$$
x_0 = a_0, \qquad x_{n+1} = \frac{a_{n+1} + x_n}{1 + a_{n+1} x_n} \quad (n \ge 0).
$$

What are the possible values of $$\lim_{n \to \infty} x_n$$? Can such a sequence diverge?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** An alien race has three genders: male, female, and emale. A *married triple* consists of three persons, one from each gender, who all like each other. Any person is allowed to belong to at most one married triple. A special feature of this race is that feelings are always mutual — if $$x$$ likes $$y$$, then $$y$$ likes $$x$$.

The race is sending an expedition to colonize a planet. The expedition has $$n$$ males, $$n$$ females, and $$n$$ emales. It is known that every expedition member likes at least $$k$$ persons of each of the two other genders. The problem is to create as many married triples as possible to produce healthy offspring so the colony could grow and prosper.

(a) Show that if $$n$$ is even and $$k = \frac{n}{2}$$, then it might be impossible to create even one married triple.

(b) Show that if $$k \ge \frac{3n}{4}$$, then it is always possible to create $$n$$ disjoint married triples, thus marrying all of the expedition members.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Determine the value of

$$
\sum_{n=1}^{\infty} \ln\left(1 + \frac{1}{n}\right) \cdot \ln\left(1 + \frac{1}{2n}\right) \cdot \ln\left(1 + \frac{1}{2n + 1}\right).
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Let $$f(x)$$ be a polynomial with real coefficients of degree $$n$$. Suppose that $$\frac{f(k) - f(m)}{k - m}$$ is an integer for all integers $$0 \le k < m \le n$$. Prove that $$a - b$$ divides $$f(a) - f(b)$$ for all pairs of distinct integers $$a$$ and $$b$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$F = A_0 A_1 \ldots A_n$$ be a convex polygon in the plane. Define for all $$1 \le k \le n - 1$$ the operation $$f_k$$ which replaces $$F$$ with a new polygon

$$
f_k(F) = A_0 \ldots A_{k-1} A'_k A_{k+1} \ldots A_n,
$$

where $$A'_k$$ is the point symmetric to $$A_k$$ with respect to the perpendicular bisector of $$A_{k-1} A_{k+1}$$. Prove that $$(f_1 \circ f_2 \circ \cdots \circ f_{n-1})^n(F) = F$$. We suppose that all operations are well-defined on the polygons to which they are applied, i.e., the results are convex polygons again. ($$A_0, A_1, \ldots, A_n$$ are the vertices of $$F$$ in consecutive order.)
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

*Proposed by Johnson Olaleru, Lagos.*

**Solution 1.** We prove by induction that

$$
0 < 1 - x_n < \frac{1}{2^{n+1}}.
$$

Then we will have $$(1 - x_n) \to 0$$ and therefore $$x_n \to 1$$.

The case $$n = 0$$ is true since $$\frac{1}{2} < x_0 = a_0 < 1$$.

Supposing that the induction hypothesis holds for $$n$$, from the recurrence relation we get

$$
1 - x_{n+1} = 1 - \frac{a_{n+1} + x_n}{1 + a_{n+1} x_n} = \frac{1 - a_{n+1}}{1 + a_{n+1} x_n}(1 - x_n).
$$

By

$$
0 < \frac{1 - a_{n+1}}{1 + a_{n+1} x_n} < \frac{1 - \frac{1}{2}}{1 + 0} = \frac{1}{2},
$$

we obtain

$$
0 < 1 - x_{n+1} < \frac{1}{2}(1 - x_n) < \frac{1}{2} \cdot \frac{1}{2^{n+1}} = \frac{1}{2^{n+2}}.
$$

Hence, the sequence converges in all cases and $$x_n \to 1$$.

**Solution 2.** As is well-known,

$$
\tanh(u + v) = \frac{\tanh u + \tanh v}{1 + \tanh u \tanh v}
$$

for all real numbers $$u$$ and $$v$$. Setting $$u_n = \operatorname{artanh} a_n$$ we have $$x_n = \tanh(u_0 + u_1 + \cdots + u_n)$$. Then $$u_0 + u_1 + \cdots + u_n > (n + 1)\operatorname{artanh} \frac{1}{2}$$ and $$\lim_{n \to \infty} x_n = \lim_{u \to \infty} \tanh u = 1$$.

**Remark.** If the condition $$a_n \in (\frac{1}{2}, 1)$$ is replaced by $$a_n \in (0, 1)$$ then the sequence remains increasing and bounded, but the limit can be less than $$1$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

*Proposed by Fedor Duzhin and Nick Gravin, Singapore.*

**Solution.** (a) Let $$M$$ be the set of males, $$F$$ the set of females, and $$E$$ the set of emales. Consider the (tripartite) graph $$G$$ with vertices $$M \cup F \cup E$$ and edges for likes. A $$3$$-cycle is then a possible family. We'll call $$G$$ the *graph of likes*.

First, let $$k = \frac{n}{2}$$. Then $$n$$ has to be even and we need to construct a graph of likes with no $$3$$-cycles. Divide each of the sets $$M, F, E$$ into two equal parts $$M_1, M_2$$; $$F_1, F_2$$; $$E_1, E_2$$ (each of size $$\frac{n}{2}$$). Arrange the six parts in a cycle in the order $$M_1 - F_1 - E_1 - M_2 - F_2 - E_2 - M_1$$, and draw all edges between each pair of adjacent parts in this cycle (a 6-cycle of complete bipartite graphs $$K_{n/2, n/2}$$). Every vertex has degree $$\frac{n}{2}$$ to each of the other two genders, and clearly there is no $$3$$-cycle.

(b) First divide the expedition into male–emale–female triples arbitrarily. Let the *unhappiness* of such a subdivision be the number of pairs of aliens that belong to the same triple but don't like each other. We shall show that if unhappiness is positive, then the unhappiness can be decreased by a simple operation. It will follow that after several steps the unhappiness will be reduced to zero, which will lead to the happy marriage of everybody.

Assume that we have an emale which doesn't like at least one member of its triple (the other cases are similar). We perform the following operation: we swap this emale with another emale, so that each of these two emales will like the members of their new triples. Thus the unhappiness related to these emales will decrease, and the other pairs that contribute to the unhappiness remain unchanged, therefore the unhappiness will be decreased.

So, it remains to prove that such an operation is always possible. Enumerate the triples with $$1, 2, \ldots, n$$ and denote by $$E_i, F_i, M_i$$ the emale, female, and male members of the $$i$$th triple, respectively. Without loss of generality we may assume that $$E_1$$ doesn't like either $$F_1$$ or $$M_1$$ or both. We have to find an index $$i > 1$$ such that $$E_i$$ likes the couple $$F_1, M_1$$ and $$E_1$$ likes the couple $$F_i, M_i$$; then we can swap $$E_1$$ and $$E_i$$.

There are at most $$n/4$$ indices $$i$$ for which $$E_1$$ dislikes $$F_i$$ and at most $$n/4$$ indices for which $$E_1$$ dislikes $$M_i$$, so there are no more than $$n/2$$ indices $$i$$ for which $$E_1$$ dislikes someone from the couple $$M_i, F_i$$, and the set of these undesirable indices includes $$1$$. Similarly, there are no more than $$n/2$$ indices such that either $$M_1$$ or $$F_1$$ dislikes $$E_i$$. Since both undesirable sets of indices have at most $$n/2$$ elements and both contain $$1$$, their union doesn't cover all indices, so we have some $$i$$ which satisfies all conditions. Therefore we can always perform the operation that decreases unhappiness.

**Solution 2 (for part b).** Suppose that $$k \ge \frac{3n}{4}$$ and let's show that it's possible to marry all of the colonists. First, we'll prove that there exists a perfect matching between $$M$$ and $$F$$. We need to check the condition of Hall's marriage theorem. In other words, for $$A \subset M$$, let $$B \subset F$$ be the set of all vertices of $$F$$ adjacent to at least one vertex of $$A$$. Then we need to show that $$\lvert A \rvert \le \lvert B \rvert$$. Let us assume the contrary, that is $$\lvert A \rvert > \lvert B \rvert$$. Clearly, $$\lvert B \rvert \ge k$$ if $$A$$ is not empty. Let's consider any $$f \in F \setminus B$$. Then $$f$$ is not adjacent to any vertex in $$A$$, therefore $$f$$ has degree in $$M$$ not more than $$n - \lvert A \rvert < n - \lvert B \rvert \le n - k \le \frac{n}{4}$$, a contradiction.

Let's now construct a new bipartite graph, say $$H$$. The set of its vertices is $$P \cup E$$, where $$P$$ is the set of male–female pairs from the perfect matching we just found. We will have an edge from $$(m, f) = p \in P$$ to $$e \in E$$ for each $$3$$-cycle $$(m, f, e)$$ of the graph $$G$$, where $$(m, f) \in P$$ and $$e \in E$$. Notice that the degree of each vertex of $$P$$ in $$H$$ is then at least $$2k - n$$.

What remains is to show that $$H$$ satisfies the condition of Hall's marriage theorem and hence has a perfect matching. Assume, on the contrary, that there exist $$A \subset P$$ and $$B \subset E$$ such that $$\lvert A \rvert = l$$, $$\lvert B \rvert < l$$, and $$B$$ is the set of all vertices of $$E$$ adjacent to at least one vertex of $$A$$. Since the degree of each vertex of $$P$$ is at least $$2k - n$$, we have $$2k - n \le \lvert B \rvert < l$$. On the other hand, let $$e \in E \setminus B$$. Then for each pair $$(m, f) = p \in A$$, at most one of the pairs $$(e, m)$$ and $$(e, f)$$ is joined by an edge and hence the degree of $$e$$ in $$G$$ is at most $$2(n - l) + l = 2n - l$$. But the degree of any vertex of $$G$$ is at least $$2k$$ and thus we get $$2k \le 2n - l$$, that is, $$l \le 2n - 2k$$.

Finally, $$2k - n < l \le 2n - 2k$$ implies that $$k < \frac{3n}{4}$$. This contradiction concludes the solution.
</details>

<details markdown="1">
<summary>Problem 3</summary>

*Proposed by Gerhard Woeginger, Utrecht.*

**Solution.** Define $$f(n) = \ln\bigl(\frac{n+1}{n}\bigr)$$ for $$n \ge 1$$, and observe that $$f(2n) + f(2n + 1) = f(n)$$. The well-known inequality $$\ln(1 + x) \le x$$ implies $$f(n) \le \frac{1}{n}$$. Furthermore introduce

$$
g(n) = \sum_{k=n}^{2n-1} f^3(k) < n f^3(n) \le \frac{1}{n^2}.
$$

Then

$$
\begin{aligned}
g(n) - g(n + 1) &= f^3(n) - f^3(2n) - f^3(2n + 1) \\
&= \bigl(f(2n) + f(2n + 1)\bigr)^3 - f^3(2n) - f^3(2n + 1) \\
&= 3\bigl(f(2n) + f(2n + 1)\bigr) f(2n) f(2n + 1) \\
&= 3 f(n) f(2n) f(2n + 1),
\end{aligned}
$$

therefore

$$
\sum_{n=1}^N f(n) f(2n) f(2n + 1) = \frac{1}{3} \sum_{n=1}^N \bigl(g(n) - g(n + 1)\bigr) = \frac{1}{3}\bigl(g(1) - g(N + 1)\bigr).
$$

Since $$g(N + 1) \to 0$$ as $$N \to \infty$$, the value of the considered sum is

$$
\sum_{n=1}^{\infty} f(n) f(2n) f(2n + 1) = \frac{1}{3} g(1) = \frac{1}{3} \ln^3(2).
$$
</details>

<details markdown="1">
<summary>Problem 4</summary>

*Proposed by Fedor Petrov, St. Petersburg.*

**Solution 1.** We need the following lemma.

**Lemma.** Denote the least common multiple of $$1, 2, \ldots, k$$ by $$L(k)$$, and define

$$
h_k(x) = L(k) \cdot \binom{x}{k} \qquad (k = 1, 2, \ldots).
$$

Then the polynomial $$h_k(x)$$ satisfies the condition, i.e., $$a - b$$ divides $$h_k(a) - h_k(b)$$ for all pairs of distinct integers $$a, b$$.

*Proof.* It is known that

$$
\binom{a}{k} = \sum_{j=0}^k \binom{a - b}{j} \binom{b}{k - j}.
$$

(This formula can be proved by comparing the coefficient of $$x^k$$ in $$(1 + x)^a$$ and $$(1 + x)^{a-b}(1 + x)^b$$.) From here we get

$$
h_k(a) - h_k(b) = L(k)\left(\binom{a}{k} - \binom{b}{k}\right) = L(k) \sum_{j=1}^k \binom{a - b}{j} \binom{b}{k - j} = (a - b) \sum_{j=1}^k \frac{L(k)}{j} \binom{a - b - 1}{j - 1} \binom{b}{k - j}.
$$

On the right-hand side all fractions $$\frac{L(k)}{j}$$ are integers, so the right-hand side is a multiple of $$a - b$$. The lemma is proved.

Expand the polynomial $$f$$ in the basis $$1, \binom{x}{1}, \binom{x}{2}, \ldots$$ as

$$
f(x) = A_0 + A_1 \binom{x}{1} + A_2 \binom{x}{2} + \cdots + A_n \binom{x}{n}. \tag{1}
$$

We prove by induction on $$j$$ that $$A_j$$ is a multiple of $$L(j)$$ for $$1 \le j \le n$$. (In particular, $$A_j$$ is an integer for $$j \ge 1$$.) Assume that $$L(j)$$ divides $$A_j$$ for $$1 \le j \le m - 1$$. Substituting $$m$$ and some $$k \in \{0, 1, \ldots, m - 1\}$$ in (1),

$$
\frac{f(m) - f(k)}{m - k} = \sum_{j=1}^{m-1} \frac{A_j}{L(j)} \cdot \frac{h_j(m) - h_j(k)}{m - k} + \frac{A_m}{m - k}.
$$

Since all other terms are integers, the last term $$\frac{A_m}{m - k}$$ is also an integer. This holds for all $$0 \le k < m$$, so $$A_m$$ is an integer that is divisible by $$L(m)$$.

Hence, $$A_j$$ is a multiple of $$L(j)$$ for every $$1 \le j \le n$$. By the lemma this implies the problem statement.

**Solution 2.** The statement of the problem follows immediately from the following claim, applied to the polynomial $$g(x, y) = \frac{f(x) - f(y)}{x - y}$$.

**Claim.** Let $$g(x, y)$$ be a real polynomial of two variables with total degree less than $$n$$. Suppose that $$g(k, m)$$ is an integer whenever $$0 \le k < m \le n$$ are integers. Then $$g(k, m)$$ is an integer for every pair $$k, m$$ of integers.

*Proof.* Apply induction on $$n$$. If $$n = 1$$ then $$g$$ is a constant. This constant can be read from $$g(0, 1)$$ which is an integer, so the claim is true.

Now suppose that $$n \ge 2$$ and the claim holds for $$n - 1$$. Consider the polynomials

$$
g_1(x, y) = g(x + 1, y + 1) - g(x, y + 1) \qquad \text{and} \qquad g_2(x, y) = g(x, y + 1) - g(x, y). \tag{1}
$$

For every pair $$0 \le k < m \le n - 1$$ of integers, the numbers $$g(k, m)$$, $$g(k, m + 1)$$ and $$g(k + 1, m + 1)$$ are all integers, so $$g_1(k, m)$$ and $$g_2(k, m)$$ are integers, too. Moreover, in (1) the maximal degree terms of $$g$$ cancel out, so $$\deg g_1, \deg g_2 < \deg g$$. Hence, we can apply the induction hypothesis to the polynomials $$g_1$$ and $$g_2$$ and we thus have $$g_1(k, m), g_2(k, m) \in \mathbb{Z}$$ for all $$k, m \in \mathbb{Z}$$.

In view of (1), for all $$k, m \in \mathbb{Z}$$, we have that:

(a) $$g(0, 1) \in \mathbb{Z}$$;

(b) $$g(k, m) \in \mathbb{Z}$$ if and only if $$g(k + 1, m + 1) \in \mathbb{Z}$$;

(c) $$g(k, m) \in \mathbb{Z}$$ if and only if $$g(k, m + 1) \in \mathbb{Z}$$.

For arbitrary integers $$k, m$$, apply (b) $$\lvert k \rvert$$ times then apply (c) $$\lvert m - k - 1 \rvert$$ times as

$$
g(k, m) \in \mathbb{Z} \iff \cdots \iff g(0, m - k) \in \mathbb{Z} \iff \cdots \iff g(0, 1) \in \mathbb{Z}.
$$

Hence, $$g(k, m) \in \mathbb{Z}$$. The claim has been proved.
</details>

<details markdown="1">
<summary>Problem 5</summary>

*Proposed by Mikhail Khristoforov, St. Petersburg.*

**Solution.** The operations $$f_i$$ are rational maps on the $$2(n - 1)$$-dimensional phase space of coordinates of the vertices $$A_1, \ldots, A_{n-1}$$. To show that $$(f_1 \circ f_2 \circ \cdots \circ f_{n-1})^n$$ is the identity, it is sufficient to verify this on some open set. For example, we can choose a neighborhood of the regular polygon, then all intermediate polygons in the proof will be convex.

Consider the operations $$f_i$$. Notice that (i) $$f_i \circ f_i = \mathrm{id}$$ and (ii) $$f_i \circ f_j = f_j \circ f_i$$ for $$\lvert i - j \rvert \ge 2$$. We also show that (iii) $$(f_i \circ f_{i+1})^3 = \mathrm{id}$$ for $$1 \le i \le n - 2$$.

The operations $$f_i$$ and $$f_{i+1}$$ change the order of side lengths by interchanging two consecutive sides; after performing $$(f_i \circ f_{i+1})^3$$, the side lengths are in the original order. Moreover, the sums of opposite angles in the convex quadrilateral $$A_{i-1} A_i A_{i+1} A_{i+2}$$ are preserved in all operations. These quantities uniquely determine the quadrilateral, because with fixed sides, both angles $$\angle A_{i-1} A_i A_{i+1}$$ and $$\angle A_{i-1} A_{i+2} A_{i+1}$$ decrease when $$A_{i-1} A_{i+1}$$ increases. Hence, property (iii) is proved.

In the symmetric group $$S_n$$, the transpositions $$\sigma_i = (i, i + 1)$$, which form a generating system, satisfy the same properties (i)–(iii). It is well-known that $$S_n$$ is the maximal group with $$n - 1$$ generators satisfying (i)–(iii). In $$S_n$$ we have $$(\sigma_1 \circ \sigma_2 \circ \cdots \circ \sigma_{n-1})^n = (1, 2, 3, \ldots, n)^n = \mathrm{id}$$, so this implies $$(f_1 \circ f_2 \circ \cdots \circ f_{n-1})^n = \mathrm{id}$$.
</details>

<p class="mp-credit">Source: IMC 2011, Blagoevgrad, Bulgaria, Day 2, July 31, 2011, imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

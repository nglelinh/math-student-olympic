---
layout: page
title: "IMC 1999, Day 2 (Keszthely, July 29–August 2, 1999)"
lang: en
permalink: /en/de-thi/imc/imc-1999-ngay-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/imc/' | relative_url }}">IMC</a> / <strong>IMC 1999, Day 2</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      International Mathematics Competition for University Students (IMC) &middot; Day 2, Keszthely, July 29–August 2, 1999 &middot; 6 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Day 2 paper consists of 6 problems, numbered from 1 to 6. The problems and the official solutions of all 6 problems are given below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Suppose that in a not necessarily commutative ring $$R$$ the square of every element is $$0$$. Prove that $$abc + abc = 0$$ for any three elements $$a, b, c \in R$$. *(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** We throw a fair die (which selects one of $$1, 2, \ldots, 6$$ with equal probability) $$n$$ times. What is the probability that the sum of the values is divisible by $$5$$? *(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Assume that $$x_1, \ldots, x_n \ge -1$$ and $$\sum_{i=1}^{n} x_i^3 = 0$$. Prove that $$\sum_{i=1}^{n} x_i \le \frac{n}{3}$$. *(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Prove that there exists no function $$f : (0, +\infty) \to (0, +\infty)$$ such that $$f^2(x) \ge f(x + y)(f(x) + y)$$ for all $$x, y > 0$$. *(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Let $$S$$ be the set of all words over the letters $$x, y, z$$, and consider an equivalence relation $$\sim$$ on $$S$$ satisfying the following for all words $$u, v, w \in S$$:

(i) $$uu \sim u$$;

(ii) if $$v \sim w$$, then $$uv \sim uw$$ and $$vu \sim wu$$.

Show that every word in $$S$$ is equivalent to a word of length at most $$8$$. *(20 points)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** Let $$A$$ be a subset of $$\mathbb{Z}_n = \mathbb{Z}/n\mathbb{Z}$$ containing at most $$\frac{1}{100}\ln n$$ elements. Define the $$r$$th Fourier coefficient of $$A$$ for $$r \in \mathbb{Z}_n$$ by

$$
f(r) = \sum_{s \in A} \exp\left(\frac{2\pi i}{n} sr\right).
$$

Prove that there exists an $$r \ne 0$$ such that $$\vert f(r)\vert \ge \frac{\vert A\vert}{2}$$. *(20 points)*
</div>

## Solutions

<details markdown="1">
<summary>Problem 1</summary>

**Solution.** From $$0 = (a + b)^2 = a^2 + b^2 + ab + ba = ab + ba$$, we have $$ab = -(ba)$$ for all $$a, b \in R$$. Hence

$$
abc = a(bc) = -((bc)a) = -(b(ca)) = (ca)b = c(ab) = -((ab)c) = -abc,
$$

so $$abc + abc = 0$$.
</details>

<details markdown="1">
<summary>Problem 2</summary>

**Solution 1.** For every nonnegative integer $$n$$ and residue class $$r$$ modulo $$5$$, denote by $$p_n^{(r)}$$ the probability that after $$n$$ throws the sum of values is congruent to $$r$$ modulo $$5$$. Clearly $$p_0^{(0)} = 1$$ and $$p_0^{(1)} = p_0^{(2)} = p_0^{(3)} = p_0^{(4)} = 0$$.

For every $$n > 0$$ we have the recurrence

$$
p_n^{(r)} = \sum_{i=1}^{6} \frac{1}{6} p_{n-1}^{(r-i)}. \tag{1}
$$

Computing small values suggests $$p_n^{(r)} = \frac{1}{5} + \frac{4}{5 \cdot 6^n}$$ if $$n \equiv r \pmod{5}$$, and $$p_n^{(r)} = \frac{1}{5} - \frac{1}{5 \cdot 6^n}$$ otherwise. This follows immediately by induction from (1). Setting $$r = 0$$ gives the answer.

**Solution 2.** Let $$S$$ be the set of all length-$$n$$ sequences of digits from $$\{1, \ldots, 6\}$$. Group sequences of the form

$$
\underbrace{66\ldots 6}_{k} X Y_1 \ldots Y_{n-k-1},
$$

where $$X \in \{1, 2, 3, 4, 5\}$$ and $$k, Y_1, \ldots, Y_{n-k-1}$$ are fixed. Each group contains $$5$$ sequences whose digit sums form a complete residue system modulo $$5$$.

Every sequence except $$66\ldots 6$$ belongs to a unique group. Therefore the number of sequences with digit sum divisible by $$5$$ is $$\frac{1}{5}(6^n - 1) + 1$$ if $$5 \mid n$$, and $$\frac{1}{5}(6^n - 1)$$ otherwise.

Thus the probability is $$\frac{1}{5} + \frac{4}{5 \cdot 6^n}$$ if $$n$$ is divisible by $$5$$, and $$\frac{1}{5} - \frac{1}{5 \cdot 6^n}$$ otherwise.

**Solution 3.** For each positive integer $$k$$ let $$p_k$$ be the probability that the sum is $$k$$. Consider the generating function

$$
f(x) = \sum_{k=1}^{\infty} p_k x^k = \left(\frac{x + x^2 + x^3 + x^4 + x^5 + x^6}{6}\right)^n.
$$

We want $$\sum_{k=1}^{\infty} p_{5k}$$. Let $$\varepsilon = \cos\frac{2\pi}{5} + i\sin\frac{2\pi}{5}$$. By roots-of-unity filtering,

$$
\sum_{k=1}^{\infty} p_{5k} = \frac{f(1) + f(\varepsilon) + f(\varepsilon^2) + f(\varepsilon^3) + f(\varepsilon^4)}{5}.
$$

We have $$f(1) = 1$$ and $$f(\varepsilon^j) = \frac{\varepsilon^{jn}}{6^n}$$ for $$j = 1, 2, 3, 4$$. Hence $$f(\varepsilon) + f(\varepsilon^2) + f(\varepsilon^3) + f(\varepsilon^4)$$ equals $$\frac{4}{6^n}$$ if $$5 \mid n$$ and $$\frac{-1}{6^n}$$ otherwise, giving $$\frac{1}{5} + \frac{4}{5 \cdot 6^n}$$ if $$5 \mid n$$ and $$\frac{1}{5} - \frac{1}{5 \cdot 6^n}$$ otherwise.
</details>

<details markdown="1">
<summary>Problem 3</summary>

**Solution.** For every $$x \ge -1$$,

$$
0 \le x^3 - \frac{3}{4} x + \frac{1}{4} = (x + 1)\left(x - \frac{1}{2}\right)^2.
$$

Substituting $$x_1, \ldots, x_n$$ and summing gives

$$
0 \le \sum_{i=1}^{n} \left(x_i^3 - \frac{3}{4} x_i + \frac{1}{4}\right) = \sum_{i=1}^{n} x_i^3 - \frac{3}{4} \sum_{i=1}^{n} x_i + \frac{n}{4} = -\frac{3}{4} \sum_{i=1}^{n} x_i + \frac{n}{4},
$$

so $$\sum_{i=1}^{n} x_i \le \frac{n}{3}$$.

*Remark.* Equality holds only when $$n = 9k$$, with $$k$$ of the variables equal to $$-1$$ and $$8k$$ equal to $$\frac{1}{2}$$.
</details>

<details markdown="1">
<summary>Problem 4</summary>

**Solution.** Assume such a function exists. Rewriting the inequality gives

$$
f(x) - f(x + y) \ge f(x) - \frac{f^2(x)}{f(x) + y} = \frac{f(x)y}{f(x) + y}.
$$

In particular, $$f$$ is decreasing. Fix $$x > 0$$ and pick $$n \in \mathbb{N}$$ so that $$nf(x + 1) \ge 1$$. For $$k = 0, 1, \ldots, n - 1$$,

$$
f\left(x + \frac{k}{n}\right) - f\left(x + \frac{k + 1}{n}\right) \ge \frac{f\left(x + \frac{k}{n}\right)}{nf\left(x + \frac{k}{n}\right) + 1} \ge \frac{1}{2n}.
$$

Adding these inequalities yields $$f(x + 1) \le f(x) - \frac{1}{2}$$. Thus $$f(x + 2m) \le f(x) - m$$ for all $$m \in \mathbb{N}$$. Choosing $$m \ge f(x)$$ contradicts $$f(x) > 0$$.
</details>

<details markdown="1">
<summary>Problem 5</summary>

**Solution.** First we prove a lemma: *If $$u \in S$$ contains at least one occurrence of each letter $$x, y, z$$ and $$v \in S$$ is any word, then there exists $$w \in S$$ such that $$uvw \sim u$$.*

If $$v$$ is a single letter, say $$x$$, write $$u = u_1 x u_2$$ and take $$w = u_2$$. Then

$$
uvw = (u_1 x u_2) x u_2 = u_1 ((x u_2)(x u_2)) \sim u_1 (x u_2) = u.
$$

In general, let the letters of $$v$$ be $$a_1, \ldots, a_k$$. Choose words $$w_1, \ldots, w_k$$ such that $$(u a_1) w_1 \sim u$$, $$(u a_1 a_2) w_2 \sim u a_1$$, ..., $$(u a_1 \ldots a_k) w_k \sim u a_1 \ldots a_{k-1}$$. Then $$u \sim u a_1 w_1 \sim u a_1 a_2 w_2 w_1 \sim \cdots \sim u a_1 \ldots a_k w_k \ldots w_1 = uv(w_k \ldots w_1)$$, so $$w = w_k \ldots w_1$$ works.

Now let $$a$$ be any word of length greater than $$8$$. If $$a$$ can be written as $$uvvw$$, it shortens immediately via $$uvvw \sim uvw$$. Otherwise, write $$a = bcd$$ where $$b$$ and $$d$$ are the first four and last four letters of $$a$$, respectively. Both $$b$$ and $$d$$ must contain all three letters $$x, y, z$$ (else one could be shortened). By the lemma there exist words $$e$$ and $$f$$ such that $$b(cd)e \sim b$$ and $$def \sim d$$. Then

$$
a = bcd \sim bc(def) \sim bc(dedef) = (bcde)(def) \sim bd.
$$

*Remark.* It suffices to reduce every word of length $$9$$. Assuming the first two letters are $$x, y$$, there are $$18$$ words of length $$9$$ not of the form $$uvvw$$. Five have a $$2$$-step reduction, for instance:

$$
xyxzyzx\underline{zy} \sim xy\underline{xzyz\,xzyz}y \sim xyx\underline{zy\,zy} \sim xyxzy.
$$

For the remaining $$13$$ words more steps are needed; for example, $$a = xyzyxzxyz$$ can be reduced (Nayden Kambouchev, Sofia University) by

$$
xyzyxzx\underline{yz} \sim xyzyxz\underline{xyzy}z \sim xyzyxzxy\underline{zyx}yzyz \sim \underline{xyzyxzxyzyxz}yx\underline{yz\,yz} \sim xy\underline{zyx\,zyx}yz \sim xyzyxyz.
$$
</details>

<details markdown="1">
<summary>Problem 6</summary>

**Solution.** Write $$A = \{a_1, \ldots, a_k\}$$. Consider the $$n$$ tuples

$$
\left(\exp\frac{2\pi i a_1 t}{n}, \ldots, \exp\frac{2\pi i a_k t}{n}\right) \in \mathbb{C}^k, \qquad t = 0, 1, \ldots, n - 1.
$$

Each coordinate lies on the unit circle $$\vert z\vert = 1$$. Dividing the circle into $$6$$ equal arcs partitions these $$k$$-tuples into $$6^k$$ classes. Since $$k \le \frac{1}{100}\ln n$$ implies $$n > 6^k$$, the pigeonhole principle yields $$t_1 < t_2$$ whose tuples lie in the same class.

Set $$r = t_2 - t_1 \ne 0$$. Then for every $$j = 1, \ldots, k$$,

$$
\operatorname{Re}\exp\frac{2\pi i a_j r}{n} = \cos\left(\frac{2\pi a_j t_2}{n} - \frac{2\pi a_j t_1}{n}\right) \ge \cos\frac{\pi}{3} = \frac{1}{2}.
$$

Therefore

$$
\vert f(r)\vert \ge \operatorname{Re} f(r) \ge \frac{k}{2} = \frac{\vert A\vert}{2}.
$$
</details>

<p class="mp-credit">Source: IMC 1999 (6th IMC), Keszthely, Hungary, Day 2, July 29–August 2, 1999, Problems and Solutions, IMC archive: imc-math.org.uk.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

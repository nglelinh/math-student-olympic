---
layout: page
title: "The 65th Putnam Competition (2004) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2004/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2004</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 65th Edition (4 Dec 2004) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 65th Putnam Competition (Saturday, December 4, 2004) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** A basketball player's free-throw percentage $$S(N)/N$$ starts below $$80\%$$ early in the season and ends above $$80\%$$. Must there have been a moment in between when it was exactly $$80\%$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Triangles $$T_1, T_2$$ have side lengths $$(a_1, b_1, c_1)$$, $$(a_2, b_2, c_2)$$ and areas $$A_1, A_2$$. If $$a_1 \leq a_2, b_1 \leq b_2, c_1 \leq c_2$$ and $$T_2$$ is acute, must $$A_1 \leq A_2$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Define $$u_0 = u_1 = u_2 = 1$$ and $$u_n u_{n+3} - u_{n+1} u_{n+2} = n!$$ for all $$n \geq 0$$. Show that $$u_n$$ is an integer for all $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Show that for any $$n \geq 1$$, there exist $$N$$, rationals $$c_i$$, and $$a_{ij} \in \{-1, 0, 1\}$$ such that $$x_1 \cdots x_n = \sum_{i=1}^N c_i (a_{i1} x_1 + \cdots + a_{in} x_n)^n$$ identically.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Each square of an $$m \times n$$ checkerboard is independently colored red or black with probability $$1/2$$. Show that the expected number of edge-connected monochromatic regions exceeds $$mn / 8$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** For continuous $$f: [0, 1]^2 \to \mathbb{R}$$, show that
$$\int_0^1 \left(\int_0^1 f\,dx\right)^2 dy + \int_0^1 \left(\int_0^1 f\,dy\right)^2 dx \leq \left(\int_0^1 \int_0^1 f\,dx\,dy\right)^2 + \int_0^1 \int_0^1 f^2\,dx\,dy.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Let $$P(x) = \sum_{k=0}^n c_k x^k \in \mathbb{Z}[x]$$ have a rational root $$r$$. Show that $$c_n r,\; c_n r^2 + c_{n-1} r,\; \dots,\; c_n r^n + \cdots + c_1 r$$ are all integers.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** For positive integers $$m, n$$, show that $$\frac{(m + n)!}{(m + n)^{m + n}} < \frac{m!}{m^m}\frac{n!}{n^n}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Determine all $$a > 0$$ for which there exists a continuous nonnegative $$f$$ on $$[0, a]$$ whose region under the graph has equal perimeter and area.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$n \geq 2$$, $$\theta = 2\pi/n$$, and $$R_k$$ be counterclockwise rotation by $$\theta$$ about $$(k, 0)$$ for $$k = 1, \dots, n$$. Simplify $$R(x, y)$$ where $$R = R_n \circ \cdots \circ R_1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Evaluate $$\lim_{x \to 1^-} \prod_{n=0}^\infty \left(\frac{1 + x^{n+1}}{1 + x^n}\right)^{x^n}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Let $$\mathcal{A} \subset \mathbb{Z}_{>0}$$ be nonempty with counting function $$N(x)$$, and let $$b_1 < b_2 < \cdots$$ be the positive differences $$a - a'$$ ($$a, a' \in \mathcal{A}$$). Show that if $$b_{i+1} - b_i$$ is unbounded, then $$\lim_{x \to \infty} N(x)/x = 0$$.
</div>

## Solutions & Sketches

### Problem A1

**Answer:** Yes.

The integer $$d(N) = 5S(N) - 4N$$ starts negative and ends positive, changing by $$+1$$ on a make and $$-4$$ on a miss, so it must hit $$0$$ at some step.

### Problem A2

**Answer:** Yes.

In Heron's formula $$16A^2 = 2(a^2 b^2 + b^2 c^2 + c^2 a^2) - (a^4 + b^4 + c^4)$$, $$\partial(16A^2)/\partial(a^2) = 2(b^2 + c^2 - a^2) > 0$$ when the angle opposite $$a$$ is acute; increasing the sides step-by-step from $$T_1$$ to acute $$T_2$$ gives $$A_1 \leq A_2$$.

### Problem A3

Induction proves $$u_n = (n - 1)!!$$ for all $$n \geq 2$$, since $$(n - 1)!!(n + 2)!! - n!!(n + 1)!! = (n - 1)!!\, n!! = n!$$.

### Problem A4

The polarization identity $$x_1 \cdots x_n = \frac{1}{2^n n!} \sum_{\varepsilon \in \{-1, 1\}^n} \varepsilon_1 \cdots \varepsilon_n (\varepsilon_1 x_1 + \cdots + \varepsilon_n x_n)^n$$ holds identically because every term with an even exponent cancels.

### Problem A5

Counting vertices minus same-color edges plus small cycles/components via linearity of expectation establishes that the expected number of monochromatic components strictly exceeds $$mn/8$$.

### Problem A6

Expanding $$\iint \bigl(f(x, y) - \bar{f}_x(y) - \bar{f}_y(x) + \bar{f}\bigr)^2 dx\,dy \geq 0$$ immediately gives the desired inequality.

### Problem B1

Writing $$r = p/q$$ in lowest terms, $$s_k = \sum_{j=0}^{k-1} c_{n-j} r^{k-j} = -\sum_{j=k}^n c_{n-j} r^{k-j}$$ has denominator dividing both a power of $$q$$ and a power of $$p$$, so $$s_k \in \mathbb{Z}$$.

### Problem B2

Rewriting as $$\binom{m + n}{m} m^m n^n < (m + n)^{m + n}$$, the LHS is a single term in the positive binomial expansion of $$(m + n)^{m + n}$$.

### Problem B3

**Answer:** $$a > 2$$.

For $$a > 2$$, $$f(x) = \frac{2a}{a - 2}$$ works. For $$a \leq 2$$, letting $$M = \max f$$, the area is at most $$aM \leq 2M$$ while the perimeter is at least $$2a + 2M > 2M$$.

### Problem B4

**Answer:** $$R(x, y) = (x + n, y)$$.

In $$\mathbb{C}$$ with $$\omega = e^{2\pi i/n}$$, $$R_k(z) = \omega z + k(1 - \omega)$$, so $$R(z) = \omega^n z + (1 - \omega)\sum_{k=1}^n k\omega^{n-k} = z + n$$.

### Problem B5

**Answer:** $$\frac{2}{e}$$.

Summing logs by parts yields $$-\ln(1 + x) + \sum_{n=1}^\infty (x^{n-1} - x^n)\ln(1 + x^n) \to -\ln 2 + \int_0^1 \ln(1 + t)\,dt = \ln 2 - 1$$, giving $$2/e$$.

### Problem B6

Arbitrarily large gaps in $$\mathcal{B}$$ yield arbitrarily many pairwise disjoint forbidden shifts of $$\mathcal{A}$$ inside $$[1, x]$$, forcing $$\limsup N(x)/x \leq 1/m$$ for every $$m \geq 1$$, hence $$\lim N(x)/x = 0$$.

</article>

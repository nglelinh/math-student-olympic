---
layout: page
title: "Vietnam Student Mathematics Olympiad 2025, Algebra Division B"
lang: en
permalink: /en/de-thi/olympic-sinh-vien-viet-nam/osv-2025-dai-so-bang-b/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/olympic-sinh-vien-viet-nam/' | relative_url }}">Vietnam Student Mathematics Olympiad</a> / <strong>2025, Algebra Division B</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      Proceedings of the 31st Mathematics Olympiad for University and High School Students, Saigon University, Ho Chi Minh City, 31 March–5 April 2025 &middot; Official exam &middot; Algebra, Division B &middot; 5 problems
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">
The Algebra Division B paper (duration: 180 minutes) consists of 5 problems. The problems and the solutions of all 5 problems, as given in the proceedings, are below.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Four clean-water plants are responsible for supplying domestic water to a city. Under normal operation, the total daily output of the four plants equals the city's daily demand. If on some day one plant undergoes scheduled maintenance, its daily output drops to $$50\%$$, and if the remaining three plants are ordered from highest to lowest daily output, those three plants must increase their outputs by $$20\%$$, $$15\%$$, and $$10\%$$, respectively. On such days, if there is a shortfall in total output, the shortfall (in $$1000\,\text{m}^3$$) is 28 or 112; if there is a surplus in total output, the surplus (in $$1000\,\text{m}^3$$) is 24 or 72. Determine the daily output of each plant and the city's daily domestic water demand.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Let $$a$$ be a real number, and let $$M(a)$$ be the matrix depending on $$a$$:

$$
M(a) = \begin{pmatrix}
a & 2023 & 2024 & 2025 \\
2025 & 2024 & 2023 & a \\
2024 & 2025 & a & 2023 \\
2023 & a & 2025 & 2024
\end{pmatrix}.
$$

(a) Compute the rank of the matrix $$M(a)$$ when $$a = 2022$$.

(b) Compute the determinant of the matrix $$M(a)$$ in terms of $$a$$.

(c) Consider the linear system $$M(a) \cdot X = 0$$, where $$X = (x_1, x_2, x_3, x_4)^T$$ is a column vector with real coordinates $$x_1, x_2, x_3, x_4$$.

(c1) Find the dimension of the solution space of the linear system $$M(a) \cdot X = 0$$ when $$a = 2022$$.

(c2) When does the system $$M(a) \cdot X = 0$$ have only finitely many solutions? Why?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Suppose that initially, high school students in District 1 buy bread only from Company $$A$$. Later, Company $$B$$ also enters this market to supply bread. Research shows that after each quarter (3 months), $$30\%$$ of Company $$A$$'s customers switch to Company $$B$$'s product, while the rest stay with Company $$A$$. At the same time, $$40\%$$ of Company $$B$$'s customers switch to Company $$A$$, while the rest stay with Company $$B$$.

(a) After 18 months since Company $$B$$ entered the market, what proportion of customers (out of all high school students in District 1) buy bread from each company?

(b) The director of Company $$A$$ decides to stop selling bread if their share of customers (out of the total) drops below $$50\%$$. With the data above, will Company $$A$$ ever need to decide to discontinue this product? Why?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Fill the numbers $$1, 2, 3, \ldots, 9$$ into the unit cells of a $$3 \times 3$$ grid, with a different number in each cell. Consider the 6 three-digit numbers formed by the rows (read from left to right) and the columns (read from top to bottom).

(a) Is it possible to fill the grid so that all 6 resulting numbers are divisible by 9? Why?

(b) Let $$M$$ be the largest of the 6 numbers obtained from a given filling. Find the minimum value of $$M$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.**

(a) Consider the polynomial $$Q(x) = x^2 - 1$$. Prove that there are infinitely many monic polynomials $$P(x)$$ of degree 2 such that $$P(Q(x))$$ has 4 distinct real roots forming an arithmetic progression.

(b) Consider the polynomial $$T(x) = x^3 - 3x$$. Prove that there does not exist a polynomial $$S(x)$$ of degree 3 such that $$S(T(x))$$ has 9 distinct real roots forming an arithmetic progression.
</div>

## Solutions

<details markdown="1">
<summary>Solution to Problem 1</summary>

Let the daily outputs of the four plants be $$x_1 \geqslant x_2 \geqslant x_3 \geqslant x_4$$ (in $$1000\,\text{m}^3$$), and let $$x_5$$ be the city's daily water demand. We obtain the linear system

$$
\begin{cases}
x_1 + x_2 + x_3 + x_4 - x_5 = 0, \\
0.5x_1 + 1.2x_2 + 1.15x_3 + 1.1x_4 - x_5 = -112, \\
1.2x_1 + 0.5x_2 + 1.15x_3 + 1.1x_4 - x_5 = -28, \\
1.2x_1 + 1.15x_2 + 0.5x_3 + 1.1x_4 - x_5 = 24, \\
1.2x_1 + 1.15x_2 + 1.1x_3 + 0.5x_4 - x_5 = 72.
\end{cases}
$$

Applying Gaussian elimination yields

$$
(x_1, x_2, x_3, x_4, x_5) = (600, 480, 400, 320, 1800).
$$

Therefore, the daily outputs of the four plants are $$600{,}000\,\text{m}^3$$, $$480{,}000\,\text{m}^3$$, $$400{,}000\,\text{m}^3$$, and $$320{,}000\,\text{m}^3$$, respectively, and the city's daily domestic water demand is $$1.8$$ million $$\text{m}^3$$.

</details>

<details markdown="1">
<summary>Solution to Problem 2</summary>

**(a)** For $$a = 2022$$, applying elementary row operations reduces the matrix to

$$
\begin{pmatrix}
-1 & 1 & -1 & 1 \\
0 & -1 & 1 & 0 \\
0 & 0 & 8091 & 4047 \\
0 & 0 & 0 & 0
\end{pmatrix}.
$$

Hence the rank of the matrix is 3.

**(b)** Let $$C_j$$ denote the $$j$$-th column of $$M(a)$$. Observe that:

- For $$a = 2022$$, we have $$C_1 + C_4 = C_2 + C_3$$.
- For $$a = 2024$$, we have $$C_1 + C_3 = C_2 + C_4$$.
- For $$a = 2026$$, we have $$C_1 + C_2 = C_3 + C_4$$.
- For $$a = -(2023 + 2024 + 2025) = -6072$$, we have $$C_1 + C_2 + C_3 + C_4 = 0$$.

Therefore $$\det M(a) = 0$$ for each of these four values of $$a$$. On the other hand, $$\det M(a)$$ is a polynomial of degree 4 in $$a$$ with leading coefficient $$-1$$, so

$$
\det M(a) = -(a - 2022)(a - 2024)(a - 2026)(a + 6072).
$$

**(c)** **(c1)** When $$a = 2022$$, by part (a) the rank of $$M(a)$$ is 3. Hence the dimension of the solution space of $$M(a) \cdot X = 0$$ is $$4 - 3 = 1$$.

**(c2)** The system has only finitely many solutions if and only if the dimension of the solution space is 0, which holds if and only if the rank of $$M(a)$$ is 4, i.e., $$\det M(a) \ne 0$$. Thus the required values are $$a \notin \{2022, 2024, 2026, -6072\}$$.

</details>

<details markdown="1">
<summary>Solution to Problem 3</summary>

**(a)** Let $$a_n, b_n$$ be the proportions of customers (out of the total) in period $$n$$. Then $$a_0 = 1$$, $$b_0 = 0$$, and

$$
\begin{cases}
a_{n+1} = 0.7 a_n + 0.4 b_n, \\
b_{n+1} = 0.3 a_n + 0.6 b_n.
\end{cases} \tag{5}
$$

Thus

$$
\begin{pmatrix} a_{n+1} \\ b_{n+1} \end{pmatrix} = X \begin{pmatrix} a_n \\ b_n \end{pmatrix},
$$

where

$$
X = \begin{pmatrix} 0.7 & 0.4 \\ 0.3 & 0.6 \end{pmatrix}.
$$

Diagonalizing this matrix gives

$$
X = \begin{pmatrix} \frac{4}{3} & -1 \\ 1 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & \frac{3}{10} \end{pmatrix} \begin{pmatrix} \frac{4}{3} & -1 \\ 1 & 1 \end{pmatrix}^{-1}.
$$

Therefore

$$
\begin{aligned}
\begin{pmatrix} a_n \\ b_n \end{pmatrix}
&= X^n \begin{pmatrix} 1 \\ 0 \end{pmatrix}
= \begin{pmatrix} \frac{4}{3} & -1 \\ 1 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & \left(\frac{3}{10}\right)^n \end{pmatrix} \begin{pmatrix} \frac{4}{3} & -1 \\ 1 & 1 \end{pmatrix}^{-1} \begin{pmatrix} 1 \\ 0 \end{pmatrix} \\
&= \begin{pmatrix} \frac{4}{7} + \frac{3}{7} \cdot \left(\frac{3}{10}\right)^n \\ \frac{3}{7} - \frac{3}{7} \cdot \left(\frac{3}{10}\right)^n \end{pmatrix}.
\end{aligned} \tag{6}
$$

Eighteen months equals 6 quarters. Hence the proportions of customers buying from Company $$A$$ and Company $$B$$ are respectively

$$
\begin{pmatrix} a_6 \\ b_6 \end{pmatrix}
= \begin{pmatrix} \frac{4}{7} + \frac{3}{7} \cdot \left(\frac{3}{10}\right)^6 \\ \frac{3}{7} - \frac{3}{7} \cdot \left(\frac{3}{10}\right)^6 \end{pmatrix}
= \begin{pmatrix} \frac{4002187}{7000000} \\ \frac{2997813}{7000000} \end{pmatrix}.
$$

So Company $$A$$'s customer share is approximately $$57.17\%$$ and Company $$B$$'s is approximately $$42.83\%$$ (printed as $$42.82\%$$ in the proceedings).

**(b)** From formula (6), $$a_n$$ is decreasing, $$b_n$$ is increasing, and

$$
\begin{pmatrix} a_n \\ b_n \end{pmatrix}
= \begin{pmatrix} \frac{4}{7} + \frac{3}{7} \cdot \left(\frac{3}{10}\right)^n \\ \frac{3}{7} - \frac{3}{7} \cdot \left(\frac{3}{10}\right)^n \end{pmatrix}
\to \begin{pmatrix} \frac{4}{7} \\ \frac{3}{7} \end{pmatrix}.
$$

Hence Company $$A$$'s customer share is always strictly greater than $$\frac{4}{7}$$. Since $$\frac{4}{7} > \frac{50}{100}$$, Company $$A$$ never needs to discontinue this product.

*Remark.* One can also see that $$a_n > \frac{4}{7}$$ for all $$n$$ directly: from (5), $$a_n + b_n = 1$$ for all $$n$$, so $$a_{n+1} = 0.4 + 0.3 a_n$$. Thus if $$a_n > \frac{4}{7}$$, then

$$
a_{n+1} > 0.4 + 0.3 \cdot \frac{4}{7} = \frac{4}{7},
$$

and the conclusion follows by induction.

</details>

<details markdown="1">
<summary>Solution to Problem 4</summary>

**(a)** Yes, it is possible. For example:

| 3 | 5 | 1 |
|---|---|---|
| 4 | 6 | 8 |
| 2 | 7 | 9 |

(The rows are 351, 468, 279 and the columns are 342, 567, 189; all 6 numbers are divisible by 9.)

**(b)** Answer: $$\min M = 523$$.

Consider a filling:

| $$a$$ | $$b$$ | $$c$$ |
|---|---|---|
| $$d$$ | $$e$$ | $$f$$ |
| $$g$$ | $$h$$ | $$i$$ |

We obtain 6 numbers $$\overline{abc}, \overline{def}, \overline{ghi}, \overline{adg}, \overline{beh}, \overline{cfi}$$. Since $$a, d, g, b, c$$ are distinct digits, the largest among them is at least $$5$$. Moreover, equality holds if and only if $$\{a, b, c, d, g\} = \{1, 2, 3, 4, 5\}$$ and $$\{e, f, h, i\} = \{6, 7, 8, 9\}$$, i.e., the bottom-right $$2 \times 2$$ subgrid is filled with the digits $$6, 7, 8, 9$$ in some order.

If the digit 5 is placed in the same row or the same column as two cells of that $$2 \times 2$$ subgrid, then $$M \geqslant 567$$.

If 5 is placed in the top-left corner, i.e., $$a = 5$$, then the largest of the 6 numbers is either $$\overline{5bc}$$ or $$\overline{5dg}$$. If $$b \geqslant 3$$ or $$d \geqslant 3$$, then $$M \geqslant 531$$. Otherwise $$\{b, d\} = \{1, 2\}$$, so $$\{c, g\} = \{3, 4\}$$. We easily check that $$M \geqslant 523$$, with equality when $$b = 2, c = 3, d = 1, g = 4$$ or $$b = 1, c = 4, d = 2, g = 3$$. For example:

| 5 | 2 | 3 |
|---|---|---|
| 1 | 6 | 7 |
| 4 | 8 | 9 |

*Remark.* There are $$2 \times 4! = 48$$ fillings achieving $$M = 523$$.

</details>

<details markdown="1">
<summary>Solution to Problem 5</summary>

**(a)** Consider a monic quadratic polynomial $$P(x)$$ such that $$P(Q(x))$$ has degree 4 and its roots $$x_1 < x_2 < x_3 < x_4$$ form an arithmetic progression. Then $$Q(x_i) = \alpha$$ or $$Q(x_i) = \beta$$, where $$\alpha \leqslant \beta$$ are the roots of $$P$$. Each equation has at most 2 roots, so each must have exactly 2 roots and $$\alpha < \beta$$. Clearly $$\beta > \alpha > -1$$ and

$$
x_1 = -\sqrt{\beta + 1}, \quad x_2 = -\sqrt{\alpha + 1}, \quad x_3 = \sqrt{\alpha + 1}, \quad x_4 = \sqrt{\beta + 1}.
$$

A necessary and sufficient condition for these to form an arithmetic progression is

$$
\sqrt{\beta + 1} - \sqrt{\alpha + 1} = 2\sqrt{\alpha + 1},
$$

or equivalently $$\beta = 9\alpha + 8$$. Thus the desired polynomials are $$P(x) = (x - r)(x - 9r - 8)$$ for $$r > -1$$. In particular, there are infinitely many such polynomials.

**(b)** Suppose $$S(x)$$ is a cubic polynomial with the required property. Without loss of generality, assume $$S$$ is monic. As above, the roots of $$S(T(x)) = 0$$ are the roots of $$T(x) = \alpha$$, $$T(x) = \beta$$, and $$T(x) = \gamma$$, where $$\alpha < \beta < \gamma$$ are the 3 roots of $$S(x)$$.

Note that $$T'(x) = 3x^2 - 3$$ has roots $$-1$$ and $$1$$. Hence $$T(x)$$ is increasing on $$(-\infty, -1)$$, decreasing on $$(-1, 1)$$, and increasing on $$(1, +\infty)$$.

Therefore, for the equation $$T(x) = \delta$$ to have 3 distinct real roots, $$\delta$$ must lie in $$(T(1), T(-1)) = (-2, 2)$$, in which case $$T(x) = \delta$$ has one root in each of $$(-\infty, -1)$$, $$(-1, 1)$$, and $$(1, +\infty)$$. Since $$\alpha < \beta < \gamma$$, if $$x_1 < x_2 < \ldots < x_9$$ are the roots of $$S(T(x))$$, then

- $$x_1, x_6, x_7$$ are the roots of $$T(x) = \alpha$$;
- $$x_2, x_5, x_8$$ are the roots of $$T(x) = \beta$$;
- $$x_3, x_4, x_9$$ are the roots of $$T(x) = \gamma$$.

Hence $$T(x_7) - T(x_1) = T(x_8) - T(x_2) = T(x_9) - T(x_3) = 0$$. Setting $$d = x_7 - x_1 = x_8 - x_2 = x_9 - x_3$$ (the common difference times 6), the equation $$T(x + d) - T(x) = 0$$ has 3 distinct roots $$x_1, x_2, x_3$$. However,

$$
T(x + d) - T(x) = (x + d)^3 - 3(x + d) - (x^3 - 3x) = 3dx^2 + 3d^2x + d^3 - 3d
$$

is a quadratic polynomial (since $$d > 0$$) and cannot have 3 distinct roots, a contradiction. Thus no such polynomial $$S(x)$$ exists.

</details>

<p class="mp-credit">Source: Proceedings of the 31st Mathematics Olympiad for University and High School Students, Saigon University, Ho Chi Minh City, 31 March–5 April 2025, official exam and solutions, Algebra Division B. English translation. A few misprints in the solutions in the proceedings have been corrected.</p>
</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

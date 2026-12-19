---
layout: page
title: "LGU (SPbSU) / Leningrad Mathematical Society Student Contest 1987–1988"
lang: en
permalink: /en/de-thi/spbsu/spbsu-1987/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/spbsu/' | relative_url }}">SPbSU</a> / <strong>SPbSU 1987–1988</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      LGU (now SPbSU) Student Mathematics Contest &middot; Leningrad Mathematical Society &middot; 1987–1988 &middot; 34 problems
      <br><span lang="ru">Студенческий математический конкурс в Ленинградском государственном университете, 1987–1988 гг. (А. М. Вершик, А. А. Лодкин)</span>
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

*“Problem solving is the most characteristic and specific variety of free thought.” — W. James*

The 1987–1988 problem-solving contest was held at the Faculty of Mathematics and Mechanics (Mat-Mekh) of Leningrad State University (LGU, now SPbSU) with prize funding from the Leningrad Mathematical Society. Unlike standard olympiads, the contest aimed to introduce students to small independent research investigations rather than single clever tricks; many problems were split into introductory and research parts, and programming problems were included as a special feature. The contest ran over the academic year, with solutions submitted in writing.

- **Jury:** A. M. Vershik (chair), A. A. Lodkin (secretary), S. S. Vallander, S. A. Vinogradov, S. V. Vostokov, V. F. Lazutkin, A. S. Merkur'ev, A. V. Osipov, G. S. Tseitin (LGU faculty), N. V. Ivanov (LOMI), A. I. Barvinok (LGU graduate student).
- **Winners (announced Spring 1988):** 3rd-year students *I. Aseev* and *A. Shul'man*.
- **Notation:** Names in parentheses credit the authors of original problems. Harder problems are marked with one asterisk (`*`), and open problems with two asterisks (`**`). Problem 8\*\* (whose solution was unknown to the author) was solved by 3rd-year student *A. Teplyaev*, and his solution is printed at the end of the original article (see [Printed solution to Problem 8\*\*](#printed-solution) below).
- **Solutions:** The original booklet contains 34 problems and no full official solutions booklet (only A. Teplyaev's printed solution to Problem 8\*\*).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** *(V. F. Lev).* Let

$$
a_n = \frac{1}{n^2} \sum_{i=1}^{n} \sum_{j=1}^{n} \gcd(i, j), \qquad
g_n = \left(\prod_{i=1}^{n} \prod_{j=1}^{n} \gcd(i, j)\right)^{1/n^2}.
$$

Find the asymptotics of $$a_n$$ and $$g_n$$ as $$n \to \infty$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** *(A. S. Merkur'ev).* Given $$n$$ integers:

1) For which $$n$$ does the unordered multiset of their $$C_n^2$$ pairwise sums uniquely determine these integers?

2)\* What can be said if pairwise sums are replaced by sums of triples?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** *(S. V. Vostokov).* Let $$p$$ be a prime, and let $$f(x) = x + c_2 x^2 + \dots$$ be a power series with rational coefficients such that $$f(x) - \frac{f(x^p)}{p}$$ has $$p$$-integral coefficients (i.e., with no factor of $$p$$ in the denominator). Prove that the series $$F(x) = f^{-1}(a f(x))$$, where $$a$$ is an integer (here $$f^{-1}$$ is the compositional inverse of $$f$$), also has $$p$$-integral coefficients.

Prove the analogous statement for $$F$$ if $$f$$ satisfies the condition that the series

$$
f(x) + \frac{s_1}{p} f(x^p) + \dots + \frac{s_m}{p} f(x^{p^m}), \qquad s_1, s_2, \dots, s_m \in \mathbb{Z},
$$

has $$p$$-integral coefficients.

*(Note: the first line of the scan prints `=` instead of `-` between $$f(x)$$ and $$\frac{f(x^p)}{p}$$; by standard context it is $$f(x) - \frac{f(x^p)}{p}$$.)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** *(S. V. Vostokov).* Let $$\mathbb{Z}_p[[x]]$$ denote the set of power series with $$p$$-adic coefficients (see: Z. I. Borevich, I. R. Shafarevich, *Number Theory*, M.: Nauka, 1972).

1) Prove that

$$
\lim_n \frac{(1 + x)^{p^n} - 1}{p^n}
$$

exists, and find it (the limit is understood coefficientwise).

2) Prove that for the polynomial $$f(x) = px + x^p$$, the limit

$$
\lim_n \frac{f^{(n)}(x)}{p^n}
$$

exists, where $$f^{(n)}$$ is the $$n$$-th iterate of $$f$$, i.e., $$f^{(2)}(x) = f(f(x)), \dots, f^{(n)}(x) = f(f^{(n-1)}(x))$$.

3) Prove that for a series $$f(x) = p g(x) + h(x^p)$$, where $$g(x) = x + \dots$$, $$h(x) = x + \dots \in \mathbb{Z}_p[[x]]$$, the limit $$\lim_n \frac{f^{(n)}(x)}{p^n}$$ exists.

4) Find the form of an arbitrary series $$f(x) \in \mathbb{Z}_p[[x]]$$ for which $$\lim_n \frac{f^{(n)}(x)}{p^n}$$ exists.

5)\* Prove that there exists a series $$f(x)$$ of type 3) such that

$$
\lim_n \frac{f^{(n)}(x)}{p^n} = x + \frac{x^p}{p} + \frac{x^{p^2}}{p^2} + \dots,
$$

and find this series.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** *(G. I. Natanson).* Prove that for $$p \in \left[0, \frac{1}{2}\right]$$, the inequality

$$
\sum_{k=0}^{[np]} C_n^k p^k (1 - p)^{n-k} (k - np)^2 \le \frac{1}{2} np(1 - p)
$$

holds.
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** *(A. L. Volberg).* Let $$\overline{D} = \{z : \vert z\vert \le 1\}$$, and let $$(p_1, p_2)$$ and $$(q_1, q_2)$$ be two pairs of polynomials such that the polynomials in each pair have no common zeros in $$\overline{D}$$.

1) Prove that there exist polynomials $$x_1, x_2$$ such that $$p_1 x_1 + p_2 x_2$$ and $$q_1 x_1 + q_2 x_2$$ have no zeros in $$\overline{D}$$.

2) Prove that for three pairs of polynomials the statement is false in general.
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** *(D. Yu. Grigoriev).* *Definition.* An $$E$$-function of $$n$$ variables $$x_1, \dots, x_n$$ is defined inductively:

- a) the constants $$1, -1$$ are $$E$$-functions;
- b) $$x_1, \dots, x_n$$ are $$E$$-functions;
- c) if $$p, q$$ are $$E$$-functions, then so are $$p + q$$, $$pq$$, $$p/q$$, $$\exp(p)$$.

I. Let $$n = 1$$.

1) Prove that a nontrivial $$E$$-function has finitely many real roots.

2) Bound the number of these roots in terms of the number of operations $$C$$ used to construct the $$E$$-function.

3) Bound the moduli of these roots in terms of $$C$$.

II\*. Let $$n$$ be arbitrary.

1) Prove that the real zero set of an $$E$$-function has finitely many connected components.

2) Bound the number of these components from above in terms of the number of operations $$C$$, as for $$n = 1$$.

3) For each unbounded component of the zero set, bound from above the radius of a ball centered at $$O$$ that intersects it.

4) For each bounded component, bound from above the radius of a ball centered at $$O$$ that contains it.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8\*\*.** *(B. M. Makarov).* Let $$X$$ be a measure space with measure $$\mu$$, and let $$A_k \subset X$$ be measurable sets, $$k \in \mathbb{N}$$. Prove that:

1) if $$\mu A_k > \frac{1}{2}$$, $$k \in \mathbb{N}$$, and $$\mu(A_k \cap A_l) \le \frac{1}{4}$$ for $$k \ne l$$, then $$\mu\left(\bigcup_{k=1}^{\infty} A_k\right) > 1$$;

2) if $$\mu A_k > \frac{1}{2} + \varepsilon$$ ($$\varepsilon > 0$$), and $$\mu(A_k \cap A_l) \le \frac{1}{4}$$ ($$k \ne l$$), then there exists $$\delta = \delta(\varepsilon)$$ such that $$\mu\left(\bigcup_{k=1}^{N} A_k\right) > 1 + \delta$$ for all sufficiently large $$N$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 9.** *(A. L. Volberg).* Prove that:

1) for every compact set $$K \subset \mathbb{R}$$, there exists a probability measure $$\mu$$ on $$K$$ such that for all $$x \in K$$ and $$r > 0$$,

$$
\mu B(x, 2r) \le A \mu B(x, r),
$$

where $$A$$ is an absolute constant (independent of $$K$$), and $$B(x, r)$$ is the ball centered at $$x$$ of radius $$r$$;

2) the statement of part 1) is equivalent to the following: for any collection of intervals (not necessarily distinct) $$\{I_j\}_{j=1}^N$$ in $$\mathbb{R}$$ centered at $$x_j$$ and intervals $$(\tilde{I}_j)_{j=1}^N$$ with the same centers and twice the lengths, let $$m_i$$ (respectively $$\tilde{m}_i$$) denote for each $$i = 1, \dots, N$$ the number of intervals $$I_j$$ (respectively $$\tilde{I}_j$$) containing $$x_i$$. Then there exists $$i_0$$ such that

$$
\frac{\tilde{m}_{i_0}}{m_{i_0}} \le A,
$$

where $$A$$ is an absolute constant.
</div>

<div class="textbook-statement" markdown="1">
**Problem 10.** *(E. D. Gluskin).* Let a spherically invariant measure be given on $$\mathbb{R}^n$$. Among all parallelepipeds centered at the origin with given heights, find the parallelepiped of minimal measure. Consider the cases where the measure is: 1) Lebesgue measure; 2) Gaussian measure (i.e., with density $$(2\pi)^{-n/2} e^{-\|x\|^2/2}$$); 3)\* the general case.
</div>

<div class="textbook-statement" markdown="1">
**Problem 11.** *(B. M. Makarov).* Let $$\{a_k\}_{k=1}^N$$ be an arbitrary sequence of positive numbers, and set

$$
J(a_1, \dots, a_N) = \frac{1}{\sqrt{N}} \int_0^\infty \left(\sum_{k=1}^{N} a_k e^{-a_k t^2}\right)^{1/2} dt.
$$

Prove that:

1) $$\sqrt{\frac{\pi}{2}} \le J(a_1, \dots, a_N) \le \sqrt{\frac{\pi N}{2}}$$;

2) $$J(1, 2, \dots, N) \le C_1$$;

3) $$J(1, 2, \dots, 2^{N-1}) \ge C_2 \sqrt{N}$$;

4) $$J(a_1, \dots, a_N) \le C_3 \sqrt{\ln(M + 1)}$$, where $$M = \frac{\max a_k}{\min a_k}$$;

5) if $$1 \le M \le e^N$$, then

$$
\max_{1 \le a_1 \le \dots \le a_N \le M a_1} J(a_1, \dots, a_N) \ge C_4 \sqrt{\ln(M + 1)}
$$

($$C_1, C_2, C_3, C_4$$ are absolute positive constants).
</div>

<div class="textbook-statement" markdown="1">
**Problem 12.** *(A. M. Vershik).* Let $$\Phi$$ be the function defined on $$(0, +\infty)$$ by:

$$
\Phi(x) = 1 \text{ for } x > 1; \qquad \Phi(x) = \int_0^x \Phi\!\left(\frac{t}{1 - t}\right) \frac{dt}{t} \text{ for } x \le 1.
$$

1) Is this function infinitely differentiable, and if not, at which points?

2) Find the asymptotics of $$\Phi(x)$$ as $$x \to 0$$.

3)\* Let $$S_n$$ be the symmetric group and $$n_1(g)$$ the length of the longest cycle of a permutation $$g \in S_n$$. Prove that

$$
\Phi(\alpha) = \lim_n \frac{1}{n!} \#\{g \in S_n : n_1(g) \le \alpha n\}
$$

(where $$\#$$ denotes cardinality).
</div>

<div class="textbook-statement" markdown="1">
**Problem 13.** *(Edited by A. M. Vershik).* Let $$n$$ be an $$n$$-element set, and let $$\Lambda = \{\lambda : 2^n \to \mathbb{R}_+\}$$ be the cone of all nonnegative functions on the family of all its subsets. Define the convex subset $$\Lambda_0 \subset \Lambda$$ by

$$
\Lambda_0 = \Bigl\{\lambda \in \Lambda : \forall i \in n \sum_{S \ni i} \lambda(S) = 1,\ \lambda(\varnothing) = 0\Bigr\}.
$$

1) Prove that $$\Lambda_0$$ is a convex polytope with at most $$C_{2^n}^n$$ vertices.

2) Find the best order-of-magnitude bound for the number of vertices.

3)\*\* Give a lower bound on the smallest nonzero value that a vertex $$\lambda$$ can take (as a function on subsets of $$n$$).
</div>

<div class="textbook-statement" markdown="1">
**Problem 14.** *(A. Connes, U. Haagerup, E. Størmer).* *(Original footnote: See Lecture Notes in Mathematics, 1985, Vol. 1132, pp. 93, 94.)* Let $$0 < a < b$$, and let $$K_{a,b}$$ be the set of nonnegative nonincreasing functions on $$[a, b]$$ such that $$\int_a^b f = 1$$ and $$a f(a) = b f(b)$$. Prove that

$$
\sup_{f, g \in K_{a,b}} \int_a^b f \vee g = 2 \frac{\sqrt{b}}{\sqrt{a} + \sqrt{b}},
$$

where $$(f \vee g)(x) = \max(f(x), g(x))$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 15.** *(A. V. Osipov).* Let $$\Gamma_1$$ be the two-segment polygonal line joining $$(0, 1)$$ and $$(1, 0)$$ with vertex at $$\left(\frac{1}{4}, \frac{1}{4}\right)$$.

Set $$\delta_1 = \frac{1}{4}$$. Define $$\Gamma_2$$ as the three-segment polygonal line with the same endpoints and vertices lying on the segments of $$\Gamma_1$$ at distance equal to $$\delta_1$$ times the length of each segment of $$\Gamma_1$$ from the vertex of $$\Gamma_1$$. Once $$\Gamma_{n-1}$$ (with $$k$$ segments) is defined, set $$\delta_{n-1} = (\delta_{n-2})^2$$, and define $$\Gamma_n$$ as the $$(2k - 1)$$-segment polygonal line with vertices on the segments of $$\Gamma_{n-1}$$ at distance equal to $$\delta_{n-1}$$ times their lengths from their vertices. Let $$\Gamma_n$$ be the graph of $$f_n$$. Prove that:

1) the sequence $$(f_n)_1^\infty$$ converges uniformly (denote its limit by $$f$$);

2) $$f$$ maps rational points to rational points and irrational points to irrational points.
</div>

<div class="textbook-statement" markdown="1">
**Problem 16.** *(A. V. Osipov).* Let $$u \in C^2([0, 1])$$ satisfy $$u(0) = u(1) = 0$$. Then

$$
\int_0^1 \left\vert\frac{u''(t)}{u(t)}\right\vert dt > 4
$$

(if the integral diverges, the inequality is considered satisfied). Show that this bound is sharp, i.e., the right-hand side cannot be replaced by $$4 + \varepsilon$$.

*Hints.* Use the formula

$$
u(t) = (1 - t) \int_0^t s p(s) u(s)\, ds + t \int_t^1 (1 - s) p(s) u(s)\, ds,
$$

where $$p(s) = -\frac{u''(s)}{u(s)}$$. Consider the function $$f(t) = t(1 - t)$$. After compressing it to $$f(kt)/k$$ for large $$k$$, “paste” it into the “corner” (Fig. 1 in the original: a tent graph on $$[0, 1]$$ peaking at $$\bigl(\frac{1}{2}, \frac{1}{2}\bigr)$$ smoothed at the apex).
</div>

<div class="textbook-statement" markdown="1">
**Problem 17.** *(A. V. Osipov).* Consider the equation

$$
y' = y^2 + x.
$$

1) Prove that there exists a unique solution $$y = y_1(x)$$ defined for all $$x < 0$$ such that $$y_1(x) < 0$$ for all $$x < 0$$.

2) Let $$y_0(x)$$ be the solution with initial condition $$y_0(0) = 0$$. Let $$[0, \alpha)$$ be the maximal right interval of existence of $$y_0(x)$$. Prove that $$\alpha < +\infty$$, and estimate $$\alpha$$ to within $$0.1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 18.** *(V. E. Chernyshev).* Consider the system

$$
\dot{x} = \lambda x + f(x, y), \qquad \dot{y} = -\mu y + g(x, y),
$$

where $$f, g \in C^\infty(\mathbb{R}^2)$$, $$f, g = O(x^2 + y^2)$$ as $$x^2 + y^2 \to 0$$ *(note: the original prints `-\mu x` instead of `-\mu y`)*. It is known that the system has two pairs of trajectories approaching the origin tangent to the coordinate axes (see: I. G. Petrovsky, *Lectures on the Theory of Ordinary Differential Equations*, M.: Nauka, 1970, Ch. VII; P. Hartman, *Ordinary Differential Equations*, M.: Mir, 1970, Ch. VII).

1) Prove that if the $$n$$-jets of $$f, g$$ vanish, then the contact has order $$n - 1$$;

2) if $$f, g$$ are flat functions (i.e., every jet vanishes), then the order of contact is infinite.
</div>

<div class="textbook-statement" markdown="1">
**Problem 19.** *(O. I. Ivanov).* Consider the system of differential equations

$$
\dot{x} = u(x, y), \qquad \dot{y} = v(x, y),
$$

where $$u$$ and $$v$$ are the real and imaginary parts of a function $$f$$ holomorphic in a neighborhood of zero. Suppose $$f(0) = 0$$ and $$f'(0)$$ is purely imaginary (nonzero). Prove that all trajectories of the system in some neighborhood of zero are closed.
</div>

<div class="textbook-statement" markdown="1">
**Problem 20.** *(V. F. Lazutkin).* There is a cave of finite volume with smooth walls and an opening to the outside. Prove that almost every ray entering the cave from outside, after a series of reflections from the walls according to the law of geometric optics, will exit to the outside.

*Literature:* G. D. Birkhoff, *Dynamical Systems*, M.–L.: Gostekhizdat, 1941, 320 pp.
</div>

<div class="textbook-statement" markdown="1">
**Problem 21.** *(B. S. Pavlov).* Let $$G$$ be a bounded domain in $$\mathbb{R}^2$$ with smooth boundary $$\Gamma$$. Define the averaging operator $$A$$ on $$C(G)$$ by

$$
Au(x) = \frac{1}{2\pi r} \int_{\|y - x\| = r} u(y)\, d\sigma(y),
$$

where $$r = r(x) = \frac{1}{2} \operatorname{dist}(x, \Gamma)$$, $$\sigma$$ is Lebesgue measure on the circle, and $$\operatorname{dist}$$ is distance.

1) Using the contraction mapping method, prove that if $$G$$ is convex, then for $$u \in \operatorname{Lip}_\alpha(\overline{G})$$, $$0 < \alpha < 1$$, we also have $$Au \in \operatorname{Lip}_\alpha(\overline{G})$$, and the sequence $$A^n u$$ converges on this domain at a geometric rate.

2) Check whether $$A^n u$$ converges if convexity of $$G$$ is dropped. If not, try to achieve convergence by redefining the averaging (for example, by varying $$r(x)$$).

3)\* Give a direct verification that when $$f = \tilde{u}\vert_\Gamma$$ is fixed ($$\tilde{u} \in \operatorname{Lip}_\alpha(\overline{G})$$, $$0 < \alpha < 1$$), the unique stable fixed point $$u$$ of $$A$$ is the solution of the Dirichlet problem.

*Literature:* V. I. Smirnov, *A Course of Higher Mathematics*, Vol. 2, M.: Nauka.
</div>

<div class="textbook-statement" markdown="1">
**Problem 22.** *(A. M. Vershik).*

1) There are $$n$$ points in the unit square. Prove that they can be renumbered so that

$$
\|x_1 - x_2\|^2 + \|x_2 - x_3\|^2 + \dots + \|x_{n-1} - x_n\|^2 + \|x_n - x_1\|^2 \le 4
$$

($$\|\cdot\|$$ is the Euclidean norm). First derive a bound uniform in $$n$$.

2) Find a multidimensional generalization of this problem.
</div>

<div class="textbook-statement" markdown="1">
**Problem 23.** *(V. A. Zalgaller).* In space, two non-intersecting lines and two points are given. Find the length of the shortest path connecting the two points and passing through both lines.
</div>

<div class="textbook-statement" markdown="1">
**Problem 24.** *(N. Yu. Netsvetaev).*

1) Two disjoint squares of side lengths $$a, b$$ are placed inside a unit square. Prove that $$a + b \le 1$$.

2) Prove the same statement for cubes.

3)\* Prove the same statement for $$n$$-dimensional space.
</div>

<div class="textbook-statement" markdown="1">
**Problem 25.** *(N. Yu. Netsvetaev).* Fix a rectangle in the plane. Consider all finite collections of Euclidean disks lying inside this rectangle with pairwise disjoint interiors. Call a collection *tight* (dense) if every connected component of the complement of the disks in the rectangle is a curvilinear triangle (bounded by circular arcs or sides of the rectangle). The parameters of a collection are the coordinates of the disk centers and their radii.

1) Prove that by an arbitrarily small perturbation of the parameters of a given collection, one can obtain a collection that can be turned into a tight one by adding finitely many disks.

2) Consider the analogous statement for domains other than rectangles.

3)\* *(printed as `в)*` in the original)* Consider the analogous statement for three-dimensional space.
</div>

<div class="textbook-statement" markdown="1">
**Problem 26.** *(A. M. Vershik).* Which angles $$\alpha \in \left[0, \frac{\pi}{2}\right]$$ can satisfy one of the following conditions?

1) for a given $$n$$, in Euclidean space there exists a system of $$n$$ lines $$l_1, \dots, l_n$$ such that:

- a) $$l_i, l_j$$ are orthogonal whenever $$\vert i - j\vert \ge 2$$;
- b) the angle between $$l_i$$ and $$l_{i+1}$$ equals $$\alpha$$, $$i = 1, \dots, n - 1$$;

2) for every positive integer $$n$$, there exists a system of lines satisfying a) and b);

3)\* for every positive integer $$n$$, there exists a system of subspaces $$L_1, \dots, L_n$$ of a given dimension (for example, two) such that the orthogonal projections $$P_1, \dots, P_n$$ ($$P_i$$ projecting onto $$L_i$$) satisfy:

- a) $$P_i P_j = P_j P_i$$, $$\vert i - j\vert \ge 2$$, $$P_i \ne P_j$$, $$i \ne j$$;
- b) $$P_i P_{i+1} P_i - P_{i+1} P_i P_{i+1} = \cos^2 \alpha\,(P_i - P_{i+1})$$.

*Remark.* Problem 3) reduces to Problem 2) when $$\dim L_i = 1$$, $$i = 1, \dots, n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 27.** *(B. S. Tsirelson).* Consider the set $$C$$ of all $$2 \times 2$$ matrices $$c$$ representable in the form

$$
c = \begin{pmatrix} c_{11} & c_{12} \\ c_{21} & c_{22} \end{pmatrix} = \begin{pmatrix} \langle x_1, y_1 \rangle & \langle x_2, y_2 \rangle \\ \langle x_2, y_1 \rangle & \langle x_2, y_2 \rangle \end{pmatrix},
$$

*(note: the top-right entry in the original scan is misprinted as $$\langle x_2, y_2 \rangle$$ instead of $$\langle x_1, y_2 \rangle$$)*, where $$x_1, x_2, y_1, y_2$$ are vectors in the plane of length at most $$1$$, otherwise arbitrary; $$\langle x, y \rangle$$ denotes the inner product.

1) Prove that $$C$$ is convex.

2) Describe $$C$$ by a system of algebraic inequalities of degrees four and six in the four variables $$c_{11}, c_{12}, c_{21}, c_{22}$$.

3)\* Investigate the boundary of $$C$$. How many smooth three-dimensional, two-dimensional, and one-dimensional pieces and vertices does it contain? How do they intersect? What characterizes the corresponding quadruples of vectors $$x_1, x_2, y_1, y_2$$?

4)\*\* Consider the analogous questions for matrices of arbitrary size $$m \times n$$ (without restricting to planar vectors).
</div>

<div class="textbook-statement" markdown="1">
**Problem 28.** *(N. V. Ivanov).* Let $$\lambda_1, \lambda_2, \lambda_3$$ be real numbers linearly independent over $$\mathbb{Z}$$. Let $$T^3 = S^1 \times S^1 \times S^1 = \{(e^{i\theta_1}, e^{i\theta_2}, e^{i\theta_3}) : \theta_j \in \mathbb{R}\}$$ and let $$l : \mathbb{R} \to T^3$$ be the map $$t \mapsto (e^{i\lambda_1 t}, e^{i\lambda_2 t}, e^{i\lambda_3 t})$$. As is known, $$l$$ is injective and $$l(\mathbb{R})$$ is dense in $$T^3$$. Clearly, $$l(\mathbb{R})$$ intersects $$T^2 = S^1 \times S^1 \times 1 \subset T^3$$.

1) Prove that for every map $$f : T^2 \to T^3$$ homotopic to the inclusion $$i : T^2 \hookrightarrow T^3$$, the image $$f(T^2)$$ intersects $$l(\mathbb{R})$$.

4)\* *(numbered `4)*` in the original, skipping 2) and 3))* Consider the analogous question in higher dimensions.
</div>

<div class="textbook-statement" markdown="1">
**Problem 29.** *(Yu. V. Matiyasevich).* Consider a triangulation of the sphere into $$2n$$ triangles. Label its edges $$0, 1, \dots, 3n - 1$$ so that the edges of the $$k$$-th triangle are labeled $$r_k, s_k, t_k$$ in clockwise order: $$k = 1, \dots, 2n$$.

A proper edge-coloring of the triangulation is a map from the set of edges to a fixed three-element set such that distinct edges of any triangle receive distinct colors. Let $$C$$ denote the number of proper colorings (for example, if $$n = 1$$, then $$C = 6$$). It is known [1] that the four-color conjecture (theorem [2]) is equivalent to $$C > 0$$.

Consider the formal polynomial

$$
\prod_{k=1}^{2n} \bigl(x_{r_k}^2 x_{s_k} + x_{s_k}^2 x_{t_k} + x_{t_k}^2 x_{r_k} - x_{r_k} x_{s_k}^2 - x_{s_k} x_{t_k}^2 - x_{t_k} x_{r_k}^2\bigr).
$$

Expanding gives an algebraic sum of $$6^{2n}$$ monomials. Call two monomials equivalent if they have the same sign and for every $$i$$ the exponents of $$x_i$$ in the two monomials are congruent modulo $$3$$. Let $$\alpha_j$$ (respectively $$\beta_j$$) be the number of monomials equivalent to

$$
\sigma x_0^{j_0} x_1^{j_1} \dots x_{3n-1}^{j_{3n-1}},
$$

where $$0 \le j_i \le 2$$, $$j = \sum_{i=0}^{3n-1} j_i 3^i$$, with $$\sigma = 1$$ in the definition of $$\alpha_j$$ *(misprinted as `r = 1` in the scan)* and $$\sigma = -1$$ in the definition of $$\beta_j$$.

Prove that:

1) $$C = \alpha_0 - \beta_0$$;

2) $$C = \max_i (\alpha_i - \beta_i)$$;

3) $$C = 2 \max_j (\beta_j - \alpha_j)$$;

4) $$C = 3^{-3n} \sum_{j=0}^{3^{3n}-1} (\alpha_j - \beta_j)^2$$;

5) $$C = 3^{-2n} \sum_{j=0}^{3^{3n}-1} (\alpha_j^2 - \beta_j^2)$$;

6) $$\alpha_j \equiv \beta_j \pmod 3$$;

7) for every prime $$p \ne 3$$, there exists $$j$$ such that $$\alpha_j \not\equiv \beta_j \pmod p$$ (assuming $$C > 0$$);

8)\* if $$n \equiv 1 \pmod 2$$, then $$\alpha_j \equiv 0 \pmod 2$$; if $$n \equiv 0 \pmod 2$$, then $$\beta_j \equiv 0 \pmod 2$$.

The last property means that on the set of $$6^{2n}$$ monomials one can define a symmetric conjugation relation such that: a) each monomial has a unique conjugate; b) conjugate monomials are equivalent; c) *(printed as `в)`)* if $$n \equiv 1 \pmod 2$$, there are no self-conjugate monomials with sign $$+$$, and among the monomials equivalent to a given negative monomial there is at most one self-conjugate monomial; analogously for $$n \equiv 0 \pmod 2$$ with $$+$$ and $$-$$ swapped.

*Remark.* Even for small $$n$$, the polynomial has very many terms, so using a computer to construct examples may be advisable.

*Literature:* 1. F. Harary, *Graph Theory*, M.: Mir, 1973, 300 pp. 2. K. Appel, W. Haken, *Every planar map is four colorable*, Ill. J. Math., 1977, 21, No. 1, pp. 429–567.
</div>

<div class="textbook-statement" markdown="1">
**Problem 30.**

1) The Morse sequence $$\omega = (\omega_k) = (0, 1, 1, 0, 1, 0, 0, 1, 1, 0, 0, 1, 0, 1, 1, 0, \dots)$$ is defined by $$\omega_1 = 0$$, $$\omega_2 = 1$$, $$\omega_j = 1 - \omega_{j - 2^n}$$ for $$2^n < j \le 2^{n+1}$$, $$n \in \mathbb{N}$$. Prove that:

- a) every word $$B = (\omega_k, \omega_{k+1}, \dots, \omega_{k+p})$$ occurs in it infinitely many times (recurrence);
- b) no word $$B$$ occurs in $$\omega$$ three times in a row (i.e., $$\omega$$ contains no factor $$BBB$$).

2)\*\* *(A. N. Livshits).* A sequence $$(x_n)_1^\infty$$ of $$1$$s and $$2$$s is constructed as follows: it starts with $$22$$, no digit occurs three times in a row, and the length of the $$n$$-th run of equal digits ($$1$$ or $$2$$) equals $$x_n$$:

$$
\underbrace{22}_{2}\, \underbrace{11}_{2}\, \underbrace{2}_{1}\, \underbrace{1}_{1}\, \underbrace{22}_{2}\, \dots
$$

Are the following statements true:

- a) the sequence is recurrent;
- b) along with every word in the sequence, the word obtained by inverting all its digits ($$a \mapsto 3 - a$$) also occurs in it?
</div>

<div class="textbook-statement" markdown="1">
**Problem 31.** *(N. K. Kosovsky).* Write in predicate calculus a condition that is true if and only if $$x = 2^y$$. You may use the equality predicate and the operations of addition and multiplication, but not exponentiation or numerical constants.
</div>

<div class="textbook-statement" markdown="1">
**Problem 32.** *(G. S. Tseitin).* Suppose there are files containing two versions of a text that differ by changes whose size is small compared to the size of the text. A program is needed that produces, in a sufficiently short and readable form, a complete list of differences between the two texts, allowing either version to be reconstructed automatically from the other.

1) Give a precise formulation of the problem and a reasonable algorithm for solving it.

*Remark.* A correct and fairly convenient solution is implemented in UNIX, but it does not recognize swapping two large blocks of text as a single change.

2) Generalize the problem to more than two compared files.

3) Give a precise formulation and algorithm when the texts are programs in an algorithmic language with recursively defined syntax, and changes are described in terms of the parse tree (ignoring changes involving only line breaks).
</div>

<div class="textbook-statement" markdown="1">
**Problem 33.** *(Edited by S. V. Fomin).* Given a sequence (file) of numbers $$a_1, \dots, a_N$$, you have a device that in unit time sorts $$n$$ ($$n \ll N$$) consecutive elements of the file in ascending order starting at any index $$m$$ (if $$m > N - n + 1$$, it sorts $$a_m, \dots, a_N$$).

1) Construct an algorithm (write a program) using this device that achieves the smallest (or as small as possible) worst-case sorting time for the entire file, uniformly over all files of length $$N$$.

2) Find the asymptotics of the running time in terms of $$n, N$$ (first for fixed small $$n$$).

3) Do the same when the device can sort two disjoint blocks of $$n$$ consecutive elements in unit time.

*Literature:* 1. D. Knuth, *The Art of Computer Programming*, Vol. 3, M.: Mir, 1978, Ch. 1, 2. 2. A. Aho, J. Hopcroft, J. Ullman, *The Design and Analysis of Computer Algorithms*, M.: Mir, 1979.
</div>

<div class="textbook-statement" markdown="1">
**Problem 34.** Person $$K$$ thinks of two positive integers not exceeding $$N$$, tells their sum to $$S$$ *(Russian `C`)*, and tells their product to $$P$$ *(Russian `П`)*. Then the following dialogue takes place between $$S$$ and $$P$$:

- $$P$$: I cannot guess these numbers.
- $$S$$: Neither can I. But I knew you couldn't.
- $$P$$: Then I can.
- $$S$$: Then now I can too.

Which numbers did $$K$$ choose? For which $$N$$ does the problem have a unique solution? *(See «Kvant», 1977, No. 3.)*

Suppose the dialogue between $$S$$ and $$P$$ is different — for example, the phrases “I knew it” and “I still cannot guess” repeat several times. Design a formal language and write a program to solve such problems. Input is $$N$$ and a dialogue of arbitrary length; output is the list of possible pairs of numbers or an indication that no solution exists.

Generalize the problem more abstractly (replacing positive integers, sum, and product by an arbitrary set and two partitions of it).
</div>

## Printed solution {#printed-solution}

<details markdown="1">
<summary>Solution to Problem 8** (by 3rd-year student A. Teplyaev)</summary>

**Solution.** We prove the statement:

2') if $$\mu A_0 = \frac{1}{2} + \varepsilon$$, $$\varepsilon < \frac{1}{2}$$, $$\mu A_1 = \mu A_2 = \dots = \mu A_N = \frac{1}{2}$$, and $$\mu(A_k \cap A_l) \le \frac{1}{4}$$ for $$k \ne l$$, then $$\mu\left(\bigcup_{k=0}^{N} A_k\right) > 1 + \varepsilon^2$$ for $$N > \frac{1}{\varepsilon^2}$$. Clearly 2') implies 1) and 2).

For $$i = 1, \dots, N$$, set $$B_i = \{x \mid x \text{ belongs to exactly } i \text{ of } A_1, \dots, A_N\}$$, $$b_i = \mu B_i$$. Set $$C_i = A_0 \cap B_i$$ ($$i = 1, 2, \dots, N$$), $$C_0 = A_0 \setminus \bigcup_{i=1}^{N} B_i$$, $$c_i = \mu C_i$$, $$c_0 = b_0 = \mu C_0$$. Then $$b_i \le \frac{1}{2}$$ for $$i \ge 1$$, $$c_i \le b_i$$, and:

$$
\mu\left(\bigcup_{i=0}^{N} A_i\right) = \sum_{i=0}^{N} b_i, \tag{1}
$$

$$
\sum_{i=1}^{N} \mu A_i = \sum_{i=1}^{N} i \mu B_i = \sum_{i=1}^{N} i b_i = \frac{N}{2}, \tag{2}
$$

$$
\sum_{1 \le i < j \le N} \mu(A_i \cap A_j) = \int_X \sum_{1 \le i < j \le N} \chi_{A_i} \chi_{A_j}\, d\mu = \sum_{k=1}^{N} \int_{B_k} \sum_{1 \le i < j \le N} \chi_{A_i} \chi_{A_j}\, d\mu = \sum_{k=2}^{N} \frac{k(k-1)}{2} b_k
$$

($$\chi_A$$ is the indicator function of $$A$$), hence

$$
\sum_{k=2}^{N} \frac{k(k-1)}{2} b_k \le \frac{N(N-1)}{2} \cdot \frac{1}{4}, \tag{3}
$$

$$
\mu A_0 = \frac{1}{2} + \varepsilon = b_0 + \sum_{i=1}^{N} c_i, \tag{4}
$$

$$
\sum_{i=1}^{N} \mu(A_0 \cap A_i) = \sum_{i=1}^{N} i c_i \le \frac{N}{4}. \tag{5}
$$

Define discrete measures $$\nu_1$$ with masses $$c_i$$ and $$\nu_2$$ with masses $$b_i - c_i$$ at $$i = 0, 1, 2, \dots, N$$ on $$\mathbb{R}$$. Set $$P = \nu_1(\mathbb{R})$$, $$Q = \nu_2(\mathbb{R})$$, noting $$Q > 0$$ (otherwise all $$B_i$$ and hence all $$A_i$$, $$i = 1, \dots, N$$, would lie in $$A_0$$). Relations (1)–(5) become:

$$
\mu\left(\bigcup_{i=0}^{N} A_i\right) = P + Q, \tag{1'}
$$

$$
\int_{\mathbb{R}} x\, d(\nu_1 + \nu_2) = \frac{N}{2}, \tag{2'}
$$

$$
\int_{\mathbb{R}} x(x-1)\, d(\nu_1 + \nu_2) \le \frac{N(N-1)}{4}, \tag{3'}
$$

$$
\int_{\mathbb{R}} d\nu_1 = \frac{1}{2} + \varepsilon, \tag{4'}
$$

$$
\int_{\mathbb{R}} x\, d\nu_1 \le \frac{N}{4}. \tag{5'}
$$

Set $$y = \frac{1}{P} \int_{\mathbb{R}} x\, d\nu_1$$, $$z = \frac{1}{Q} \int_{\mathbb{R}} x\, d\nu_2$$. By Hölder's inequality,

$$
y^2 P \le \int_{\mathbb{R}} x^2\, d\nu_1, \qquad z^2 Q \le \int_{\mathbb{R}} x^2\, d\nu_2.
$$

Since

$$
\int_{\mathbb{R}} x^2\, d(\nu_1 + \nu_2) \le \frac{N(N-1)}{4} + \int_{\mathbb{R}} x\, d(\nu_1 + \nu_2) = \frac{N(N+1)}{4}, \tag{6}
$$

(2')–(5') and (6) can be written as:

$$
Py + Qz = \frac{N}{2}, \tag{a}
$$

$$
Py^2 + Qz^2 \le \frac{N(N+1)}{4}, \tag{b}
$$

$$
P = \frac{1}{2} + \varepsilon, \tag{c}
$$

$$
yP \le \frac{N}{4}. \tag{d}
$$

Let $$\varphi(N) = \inf_{y, z}(P + Q) = \frac{1}{2} + \varepsilon + \inf Q$$. Eliminating $$z$$ from (a) and (b) and using (d), we obtain

$$
\omega(y) = \frac{\left(\frac{N}{2} - yP\right)^2}{\frac{N(N+1)}{4} - y^2 P} \le Q, \qquad 0 \le y \le \frac{N}{4P}.
$$

Since the derivative

$$
\omega'(y) = \frac{\left(\frac{N}{2} - yP\right) P N}{[\dots]^2} \left(y - \frac{N+1}{2}\right)
$$

is negative for $$0 \le y \le \frac{N}{4P} < \frac{N}{2}$$, we have

$$
\inf Q \ge \min \omega(y) = \omega\!\left(\frac{N}{4P}\right) = \frac{N(1 + 2\varepsilon)}{2\bigl(N + 2 + 4\varepsilon(N+1)\bigr)}.
$$

Finally,

$$
\varphi(N) - (1 + \varepsilon^2) \ge \frac{1}{2} + \varepsilon + \omega\!\left(\frac{N}{4P}\right) - (1 + \varepsilon^2) = \frac{3\varepsilon^2 N - 4\varepsilon^3 N - 1 + 2\varepsilon^2 - 4\varepsilon^3}{N(1 + 4\varepsilon) + 2 + 4\varepsilon} = \frac{\varepsilon^2 N - 1 + 2\varepsilon^2(N+1)(1 - 2\varepsilon)}{N(1 + 4\varepsilon) + 2 + 4\varepsilon} > 0
$$

for $$N > \frac{1}{\varepsilon^2}$$.

*(Note: the last line of the original scan omits $$-(1 + \varepsilon^2)$$ in the middle expression, though the numerator already reflects it.)*
</details>

<p class="mp-credit">Source: А. М. Вершик, А. А. Лодкин, «Студенческий математический конкурс в Ленинградском государственном университете» (LGU / Leningrad Mathematical Society Student Contest, 1987–1988, pp. 126–142), archived at <a href="https://mathsoc.spb.ru/konkurs/">mathsoc.spb.ru/konkurs/</a> (<code>konk87.pdf</code>). English translation.</p>

</article>

<style>
.mp-article details{border:1px solid #d0d7de;border-radius:6px;padding:.5rem .9rem;margin:.8rem 0}
.mp-article details[open]{background:rgba(127,127,127,.04)}
.mp-article details>summary{cursor:pointer;font-weight:600}
.mp-article .mp-credit{margin-top:2rem;padding-top:.8rem;border-top:1px solid #d0d7de;font-size:.92em;color:#555}
[data-theme="dark"] .mp-article .mp-credit{color:#b8c2cc}
</style>

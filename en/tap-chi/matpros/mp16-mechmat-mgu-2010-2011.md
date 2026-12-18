---
layout: smo_article
title: "Student olympiads of the Faculty of Mechanics and Mathematics, MGU, 2010–2011"
title_ru: "Студенческие олимпиады мехмата МГУ 2010–2011 гг."
authors: "I. V. Arzhantsev, V. I. Bogachev, A. I. Garber, A. A. Zaslavsky, V. Yu. Protasov, A. B. Skopenkov"
issue: 16
year: 2012
pages: "214–227"
article_slug: "mp16-mechmat-mgu-2010-2011"
lang: en
permalink: /en/tap-chi/matpros/mp16-mechmat-mgu-2010-2011/
---

We present the problems of the finals of the olympiads of the Faculty of Mechanics and Mathematics of MGU in 2010 and 2011, as well as the mathematical battle (matboy) between a team of lecturers and a team of first-year students of the Faculty of Mechanics and Mathematics of MGU (with hints, solutions and remarks).[^1] The 2011 final was held jointly with the 2011 student competition, so students of the Higher School of Economics (HSE), MIPT and Saint Petersburg State University took part. The introduction and the problems of earlier competitions are presented in [1, 2]. The names of the prize-winners are given at the end of the article.

We thank the Faculty of Mechanics and Mathematics of MGU, the board of trustees of the Faculty of Mechanics and Mathematics of MGU and the company "Aton" for awarding prizes to the prize-winners of the 2011 faculty-wide olympiad and for financial support in sending the faculty team to the international olympiad IMC. Providing scientific and methodological support for student competitions — the faculty-wide olympiads — still needs financial support.

## Faculty-wide student olympiad of 2010

<div class="textbook-statement" markdown="1">
**Problem 2010-1.** Let $$f \colon [0, 1] \to [0, 1]$$ and $$g \colon [0, 1] \to [0, 1]$$ be continuous functions satisfying $$f(g(x)) = g(f(x))$$ for all $$x \in [0, 1]$$. Suppose that $$g$$ is continuously differentiable on $$(0, 1)$$ and $$g'(x) \leqslant 1$$ for $$x \in (0, 1)$$. Prove that there exists a point $$t \in [0, 1]$$ such that $$f(t) = g(t) = t$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2010-2.** Let $$v_1, \ldots, v_n \in \mathbb{R}^k$$ be vectors. Denote by $$(v_1, \ldots, v_n)$$ the $$k \times n$$ matrix formed from their coordinates. Prove that there exist $$m$$ and $$w_1, \ldots, w_n \in \mathbb{R}^m$$ satisfying the following two conditions:

(i) $$(w_1, \ldots, w_n)(v_1, \ldots, v_n)^T = 0 \in \mathbb{R}^{mk}$$;

(ii) for every $$l$$ and all elements $$u_1, \ldots, u_n \in \mathbb{R}^l$$ such that

$$
(u_1, \ldots, u_n)(v_1, \ldots, v_n)^T = 0 \in \mathbb{R}^{lk},
$$

there exists a linear map $$T \colon \mathbb{R}^m \to \mathbb{R}^l$$ such that $$T(w_i) = u_i$$ for all $$i = 1, \ldots, n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2010-3.** Let $$A = (a_{ij})$$ be an $$n \times n$$ square matrix with real entries. Suppose that for every subset $$I \subseteq \{1, \ldots, n\}$$ the matrix $$A_I := (a_{ks})_{k, s \in I}$$ satisfies $$A_I^n = 0$$. Prove that the matrix $$A$$ can be turned into an upper triangular matrix with zeros on the main diagonal by finitely many transformations of the following kind: first swap two rows of the matrix, then swap the two columns with the same indices.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2010-4.** Let $$SABC$$ be a pyramid. Consider the spheres $$X$$ inscribed in the trihedral angle with apex $$S$$. Find the locus of the intersection point of the three planes tangent to $$X$$ that pass through the lines $$AB$$, $$BC$$ and $$CA$$ respectively and do not contain the faces of the pyramid. ($$S, A, B, C$$ are fixed, while $$X$$ varies.)
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-2010-4-chop-en.svg' | relative_url }}" alt="Problem 2010-4 — the pyramid SABC and a sphere inscribed in the trihedral angle">
  <figcaption>Supplemental figure: the pyramid $SABC$ and a sphere inscribed in the trihedral angle with apex $S$ (not in the original article).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem 2010-5.** For which values of

(a) odd $$n$$ &nbsp;&nbsp; (b) even $$n$$

can the vertices of the $$n$$-dimensional cube be coloured with $$n$$ colours so that for every vertex, the $$n$$ vertices adjacent to it have different colours?
</div>

## Faculty-wide student olympiad of 2011

<div class="textbook-statement" markdown="1">
**Problem 2011-1.** A function $$f \colon (0, 1) \to (0, +\infty)$$ has the following property:

$$
\frac{f(x)}{f(y)} \leqslant 1 + \frac{x}{y} \qquad \text{for all } x, y \in (0, 1).
$$

Prove that the finite limit $$\displaystyle\lim_{x \to 0} f(x)$$ exists.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2011-2.** Let $$G$$ be a connected (undirected) graph with $$n$$ vertices $$1, 2, \ldots, n$$, $$n \geqslant 3$$. For each pair of edges $$ij$$, $$jk$$ (sharing a vertex), take the cycles $$(ijk)$$ and $$(ikj)$$. Prove that the cycles taken generate the whole subgroup of even permutations.

(Recall that the cycle $$(abc)$$ is the permutation of the set $$\{1, 2, \ldots, n\}$$ that sends $$a$$ to $$b$$, $$b$$ to $$c$$, $$c$$ to $$a$$ and leaves every other element fixed.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 2011-3.** A continuous function $$h \colon [1, +\infty) \to [1, +\infty)$$ is strictly increasing and surjective. Prove that

$$
\int_1^{+\infty} \frac{h(t)}{t^2}\, dt = 1 + \int_1^{+\infty} \frac{1}{h^{-1}(s)}\, ds,
$$

if at least one of the two integrals is finite.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2011-4.** Let $$M, N$$ and $$A$$ be distinct interior points of a ball in three-dimensional space bounded by the sphere $$\Sigma$$. The lines $$AM$$ and $$AN$$ are perpendicular to the diameter of the sphere $$\Sigma$$ passing through $$A$$. Two different spheres $$\Sigma_1$$ and $$\Sigma_2$$ are tangent to the sphere $$\Sigma$$ and pass through $$M, N, A$$. Prove that the radius of the sphere $$\Sigma$$ equals the sum of the radii of the spheres $$\Sigma_1$$ and $$\Sigma_2$$.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-2011-4-mat-cau-en.svg' | relative_url }}" alt="Problem 2011-4 — a sphere and spheres passing through three points">
  <figcaption>Supplemental figure: the section by the plane containing the three points $A$, $M$, $N$; the great circle of the sphere $\Sigma$ and the circles of the two spheres passing through $A$, $M$, $N$ (not in the original article).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem 2011-5.** Let $$A$$ be an $$n \times n$$ matrix with real entries. The matrix $$H = (A + A^T)/2$$ is positive definite. Prove that $$\det H \leqslant \det A$$.
</div>

## Problems of the mathematical battle

<div class="textbook-statement" markdown="1">
**Problem MB-1.** For which $$N > 1$$ and $$K > 1$$ do the cycles $$(1, 2, \ldots, N)$$ and $$(N, N + 1, \ldots, N + K - 1)$$ generate the whole group of permutations of a set of $$N + K - 1$$ elements?
</div>

<div class="textbook-statement" markdown="1">
**Problem MB-2.** Does there exist a non-constant function $$f \colon [0, 1] \to \mathbb{R}$$ that has a finite derivative at every point, and whose derivative vanishes on some dense set?
</div>

<div class="textbook-statement" markdown="1">
**Problem MB-3.** An ellipse with foci $$F_1$$ and $$F_2$$ is tangent internally at two points to the circle with centre $$O$$ and radius $$r$$. Prove that the eccentricity of the ellipse equals $$OF_1/r$$.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-mb3-elip-en.svg' | relative_url }}" alt="Problem MB-3 — an ellipse tangent internally to a circle">
  <figcaption>Supplemental figure: an ellipse with foci $F_1$, $F_2$ tangent internally to the circle with centre $O$ (not in the original article).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem MB-4.** Let $$x_i, y_i$$ be real numbers, with $$i \in \mathbb{Z}/(2r+1)\mathbb{Z}$$, $$r \geqslant 1$$. Suppose

$$
\sum_{i=1}^{2r+1} x_i = \sum_{i=1}^{2r+1} y_i = 0 \quad \text{and} \quad \Delta_{i,j} := x_i y_j - x_j y_i \geqslant 0 \ \text{ for } j \in \{i+1, \ldots, i+r\}.
$$

Then

$$
3 \sum_{\substack{1 \leqslant i \leqslant r, \\ r+1 \leqslant j \leqslant 2r, \\ j \in \{i+1, \ldots, i+r\}}} \Delta_{i,j} \leqslant \sum_{\substack{1 \leqslant i \leqslant 2r+1, \\ j \in \{i+1, \ldots, i+r\}}} \Delta_{i,j}.
$$

(At the mathematical battle this problem was given with $$r = 8$$.)
</div>

<div class="textbook-statement" markdown="1">
**Problem MB-5.** Does there exist a polynomial $$P$$ with integer coefficients such that $$\lvert P(x) - 10^{-1} \rvert < 10^{-4}$$ for all $$x \in [2/25;\, 3/25]$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem MB-6.** A bounded convex polygon and a triangle are given in the plane. Each line containing a side of the triangle bisects the area of the polygon. Prove that the area of the triangle does not exceed one quarter of the area of the polygon.
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-mb6-da-giac-tam-giac-en.svg' | relative_url }}" alt="Problem MB-6 — a convex polygon and a triangle">
  <figcaption>Supplemental figure: a convex polygon and a triangle whose sides, extended, bisect the area of the polygon (not in the original article).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem MB-7.** Prove that if $$n$$ is coprime to $$\varphi(n)$$, then every group with $$n$$ elements is cyclic. Here $$\varphi(n)$$ is the number of integers from 1 to $$n$$ that are coprime to $$n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem MB-8.** On the sphere, a finite family $$A$$ of pairwise disjoint circles and a family $$B$$ of the same number of pairwise disjoint circles are given. Do there necessarily exist two polyhedra $$f, g \subset \mathbb{R}^3$$, homeomorphic to the sphere, such that $$f \cap g$$ is a union of closed non-self-intersecting polygonal curves forming the family $$A$$ on $$f$$ and the family $$B$$ on $$g$$?

*Note.* The circles in the families are not numbered. Here a polyhedron is understood as its surface, not its interior. The polyhedra $$f$$ and $$g$$ are non-self-intersecting and not necessarily convex. A polyhedron is called homeomorphic to the sphere if every closed polygonal curve lying on its surface divides the polyhedron into two parts. The intersection $$f \cap g$$ is understood in the set-theoretic sense, with no transversality condition. The union $$f \cap g$$ of closed non-self-intersecting polygonal curves forms the family $$A$$ on $$f$$ if there exists a bijection between the connected components of the complement $$f - (f \cap g) = f - g$$ and the connected components of the complement $$S^2 - A$$ such that two components in $$f - g$$ are adjacent to a circle in $$f \cap g$$ if and only if the corresponding components in $$S^2 - A$$ are adjacent to a circle in $$A$$.
</div>

## Solutions and remarks for the 2010 faculty-wide olympiad

<details markdown="1">
<summary>Problem 2010-1</summary>

If $$g(a) = a$$ and $$g(b) = b$$, $$a \leqslant b$$, then $$g(s) = s$$ for all $$s \in [a, b]$$, because if $$g(s) < s$$ then $$g(b) < b$$ for $$b > s$$, since $$g' \leqslant 1$$. Since $$f(g) = g(f)$$, we have $$f([a, b]) \subset [a, b]$$, so there exists $$t \in [a, b]$$ with $$f(t) = t$$.
</details>

<details markdown="1">
<summary>Problem 2010-2</summary>

The condition $$x(v_1, \ldots, v_n)^T = 0 \in \mathbb{R}^k$$ for a row vector $$x \in \mathbb{R}^n$$ is a system of linear equations with matrix $$(v_1, \ldots, v_n)^T$$. Take column vectors $$w_1, \ldots, w_n \in \mathbb{R}^m$$ such that the rows of the matrix $$(w_1, \ldots, w_n)$$ span the solution space of this system. Then conditions (i) and (ii) are obviously satisfied. (To prove property (ii), note that the condition "$$T(w_i) = u_i$$ for all $$i = 1, 2, \ldots, n$$" is equivalent to the condition "$$(u_1, \ldots, u_n) = T'(w_1, \ldots, w_n)$$" for the $$l \times m$$ matrix $$T'$$ of the linear map $$T$$.)

*Remark.* The passage from the matrix of a system to the matrix of a fundamental system of solutions of it (that is, from the collection $$v_1, \ldots, v_n$$ to the collection $$w_1, \ldots, w_n$$) is called the linear Gale transform; see, for example, [6].

*The author's formulation.* Let $$v_1, \ldots, v_n$$ be elements of a vector space $$V$$. Prove that there exist a vector space $$W$$ and elements $$w_1, \ldots, w_n \in W$$ such that

(i) $$v_1 \otimes w_1 + \cdots + v_n \otimes w_n = 0$$ in $$V \otimes W$$;

(ii) for every vector space $$U$$ and all elements $$u_1, \ldots, u_n \in U$$ such that $$v_1 \otimes u_1 + \cdots + v_n \otimes u_n = 0$$ in $$V \otimes U$$, there exists a linear map $$\varphi \colon W \to U$$ such that $$\varphi(w_i) = u_i$$, $$i = 1, \ldots, n$$.

*The author's solution.* We may assume $$V = \langle v_1, \ldots, v_n \rangle$$. Consider the linear space $$W_1$$ with basis $$e_1, \ldots, e_n$$, and embed the dual space $$V^*$$ into it:

$$
\imath \colon V^* \to W_1, \qquad l \mapsto l(v_1) e_1 + \cdots + l(v_n) e_n.
$$

Consider the quotient space $$W := W_1 / \imath(V^*)$$ and the projection $$p \colon W_1 \to W$$. Set $$w_i := p(e_i)$$. To check property (i), it suffices to note that the condition $$v_1 \otimes w_1 + \cdots + v_n \otimes w_n = 0$$ in $$V \otimes W$$ is equivalent to $$l(v_1) w_1 + \cdots + l(v_n) w_n = 0$$ in $$W$$ for every functional $$l \in V^*$$. To check property (ii), define a linear map $$\psi \colon W_1 \to U$$ by the conditions $$\psi(e_i) = u_i$$. To check that the map $$\psi$$ induces a map $$\varphi \colon W \to U$$, it suffices to show $$\psi(\imath(V^*)) = 0$$. This follows from $$v_1 \otimes u_1 + \cdots + v_n \otimes u_n = 0$$ in $$V \otimes U$$.
</details>

<details markdown="1">
<summary>Problem 2010-3</summary>

From the matrix $$A$$ construct a directed graph on $$n$$ vertices, in which an arrow from vertex $$i$$ to vertex $$j$$ is drawn if and only if $$a_{ij} \neq 0$$. It suffices to show that this graph has no directed cycle. Use induction on $$n$$. Suppose there is a directed cycle. Then, by the induction hypothesis, it has length $$n$$. The presence of an arrow outside this cycle leads to a directed cycle of smaller length. Thus our graph is a simple directed cycle, and then the determinant of the matrix $$A$$ is non-zero, a contradiction.
</details>

<details markdown="1">
<summary>Problem 2010-4</summary>

**Answer.** A hyperbola lying in the plane perpendicular to $$ABC$$ and passing through the line of points equidistant from the faces of the trihedral angle $$SABC$$. The foci of the hyperbola are the intersection points of the tangents to the sphere in this plane with $$ABC$$.

*Solution.* First consider the analogous problem in the plane. Suppose that from the points $$P$$, $$Q$$ tangents, other than the sides of the angle, are drawn to the circle inscribed in the angle $$POQ$$. Then, if $$R$$ is the intersection point of these tangents, it is easy to see that $$\lvert PR - QR \rvert = \lvert PO - QO \rvert$$. Therefore, as the radius of the circle changes, the point $$R$$ moves along a hyperbola with foci $$P$$, $$Q$$ passing through $$O$$.

Returning to the original problem, note that the pole of the plane $$ABC$$ with respect to the inscribed sphere, the apex of the trihedral angle and the intersection point of the second tangent planes lie on one line, and the intersection point of this line with the plane $$ABC$$ is the fourth harmonic point of these three points. Thus if the set of poles is a conic, then so is the set of intersection points. But all poles lie in the plane passing through the line of centres of the spheres and perpendicular to $$ABC$$. Thus the problem is reduced to the analogous problem in the plane, and we obtain the answer stated above. Note also that this argument generalizes to any dimension.
</details>

<details markdown="1">
<summary>Problem 2010-5</summary>

**(a) Answer.** No such values.

*Solution.* Take all vertices whose coordinates consist of two ones and $$n - 2$$ zeros, together with the vertex whose coordinates are all zero. In total we take $$\binom{n}{2} + 1$$ vertices. Among any $$\lfloor n/2 \rfloor + 1$$ vertices there are always two joined by an edge. Thus the number of colours needed for such a colouring is at least $$\left\lceil \dfrac{\binom{n}{2} + 1}{\lfloor n/2 \rfloor} \right\rceil = n + 1$$.

**(b) Answer.** For $$n = 2^k$$.

*Proof of necessity.* From each vertex of the first or second colour there is exactly one edge joining a vertex of the first colour to a vertex of the second colour. The number of such edges equals both the number of vertices of the first colour and the number of vertices of the second colour. Therefore all colours occur equally often. Then $$2^n$$ is divisible by $$n$$. Thus $$n = 2^k$$.

*Construction of a colouring for $$n = 2^k$$.* Number the colours by ordered tuples of zeros and ones of length $$k$$. Colour the vertex

$$
(a_1, a_2, \ldots, a_n), \quad \text{where } a_s \in \{0, 1\}, \text{ with the colour } a_1 \overline{1} \oplus a_2 \overline{2} \oplus \ldots \oplus a_n \overline{n},
$$

where $$\overline{s}$$ is the tuple corresponding to the binary representation of the number $$s$$, and $$\oplus$$ is addition modulo 2 (in effect, adding the tuples $$\overline{s}$$ for which $$a_s = 1$$).

Let us prove that this colouring satisfies the condition of the problem. Consider the vertex $$(a_1, a_2, \ldots, a_n)$$. Suppose that its adjacent vertices $$(a_1, a_2, \ldots, a_i \oplus 1, \ldots, a_n)$$ and $$(a_1, a_2, \ldots, a_j \oplus 1, \ldots, a_n)$$ have the same colour. Then

$$
a_1 \overline{1} \oplus a_2 \overline{2} \oplus \ldots \oplus a_n \overline{n} \oplus \overline{i} = a_1 \overline{1} \oplus a_2 \overline{2} \oplus \ldots \oplus a_n \overline{n} \oplus \overline{j}.
$$

Therefore $$\overline{i} = \overline{j}$$. Thus $$i = j$$. Hence the indicated colouring satisfies the condition of the problem.
</details>

## Solutions and remarks for the 2011 faculty-wide olympiad

<details markdown="1">
<summary>Problem 2011-1</summary>

Fix an arbitrary $$y \in (0, 1)$$. For every $$x \in (0, y)$$ we have $$f(x) \leqslant \left(1 + \dfrac{x}{y}\right) f(y) \leqslant 2f(y)$$. Therefore the function $$f(x)$$ is bounded on the interval $$(0, y)$$. If it has no limit as $$x \to 0$$, then there are sequences $$\{a_k\}$$ and $$\{b_k\}$$ tending to zero such that the limits $$a := \lim_{k \to \infty} f(a_k) \neq \lim_{k \to \infty} f(b_k) =: b$$ exist. Fix an arbitrary $$n$$. For every $$k$$ we have $$f(a_k) \leqslant \left(1 + \dfrac{a_k}{b_n}\right) f(b_n)$$. Passing to the limit as $$k \to \infty$$ we obtain $$a \leqslant f(b_n)$$, and then passing to the limit as $$n \to \infty$$ we obtain $$a \leqslant b$$. Similarly $$b \leqslant a$$, so $$a = b$$, which contradicts the assumption.
</details>

<details markdown="1">
<summary>Problem 2011-2</summary>

It suffices to prove the statement for trees. For trees the statement is proved by induction, removing a pendant vertex. Another solution is presented in [5].
</details>

<details markdown="1">
<summary>Problem 2011-3</summary>

**First solution.** If the function $$h$$ is continuously differentiable on $$[1, R]$$ and strictly increasing, then the substitution $$t = h^{-1}(s)$$ and integration by parts give

$$
\int_1^R \frac{1}{h^{-1}(s)}\, ds = \int_1^{h^{-1}(R)} \frac{h'(t)}{t}\, dt = \int_1^{h^{-1}(R)} \frac{h(t)}{t^2}\, dt - 1 + \frac{R}{h^{-1}(R)}. \tag{1}
$$

This equality remains true without the assumption of continuous differentiability, since one can take the smooth increasing functions

$$
h_n(t) = \int_0^1 h\Bigl(t + \frac{s}{n}\Bigr) \varrho(s)\, ds,
$$

where $$\varrho$$ is a smooth function with support in $$[0, 1]$$ and integral equal to 1, and for $$t > T$$ we set $$h(t) = h(T)$$. These functions converge uniformly to $$h$$ on $$[1, R]$$, are strictly increasing, and $$h_n^{-1}(s) \to h^{-1}(s)$$ for $$s \in (0, T]$$ (for fixed $$s \in (0, T]$$, the values $$h_n^{-1}(s)$$ are defined for $$n$$ sufficiently large). Indeed, if $$h_{n_k}^{-1}(s) \to y$$, then $$s = h_{n_k}\bigl(h_{n_k}^{-1}(s)\bigr) \to h(y)$$, that is, $$y = h^{-1}(s)$$. Thus (1) holds under our conditions.

If the integral of the function $$h(t)/t^2$$ is finite, then there is a sequence $$t_n \to \infty$$ such that $$h(t_n)/t_n \to 0$$. Thus $$R_n = h(t_n) \to \infty$$, $$R_n / h^{-1}(R_n) \to 0$$, which implies what is to be proved. This is also true if the integral of the function $$1/h^{-1}(s)$$ is finite.

**Second solution.** Suppose the integral of the function $$f(s) = 1/h^{-1}(s)$$ is finite. Then the integral of $$f$$ over $$[1, +\infty)$$ equals the area under the graph of $$f$$. By Fubini's theorem, this area equals the integral over $$t \in (0, 1)$$ of the length of the set

$$
P_t = \{u \geqslant 1 : f(u) \leqslant t\} = [1, h(t^{-1})],
$$

since $$f(1) = 1$$ and $$f(u) \to 0$$ as $$u \to \infty$$. The length of the set $$P_t$$ equals $$h(t^{-1}) - 1$$. Finally, the substitution $$u = t^{-1}$$ gives

$$
\int_0^1 h(t^{-1})\, dt = \int_1^{\infty} h(u) u^{-2}\, du.
$$

The case where the integral of the function $$h(t) t^{-2}$$ is finite is treated similarly.
</details>

<details markdown="1">
<summary>Problem 2011-4</summary>

Let $$O$$ be the centre of the outer sphere, $$O_1, O_2$$ the centres of the inner spheres, and $$M_1, M_2$$ the points of tangency ($$M_i$$ lies on the sphere with centre $$O_i$$, $$i = 1, 2$$). The assumption implies that the segment $$OA$$ is perpendicular to the plane containing the common points of the two inner spheres, and therefore parallel to the line $$O_1O_2$$. Cut by the plane passing through the points $$O, O_1, O_2$$. This plane contains the points of tangency $$M_1, M_2$$ and the point $$A$$. We obtain two circles with centres $$O_1, O_2$$ intersecting at the point $$A$$ and tangent internally at the points $$M_1, M_2$$ to the circle with centre $$O$$. We need to prove that the radius $$R$$ of the outer circle equals the sum $$R_1 + R_2$$ of the radii of the inner circles.

Denote $$f(X) := XO_1 - XO_2$$. Let $$B$$ be the second intersection point of the inner circles. Take on the line $$OA$$ a point $$C$$ such that $$O_1O_2AC$$ is an isosceles trapezoid. Then $$O_1BO_2C$$ is a parallelogram, so $$CO_1 = R_2$$, $$CO_2 = R_1$$, and therefore $$f(C) = CO_1 - CO_2 = R_2 - R_1$$. From the tangency of the circles we conclude $$OO_1 + R_1 = OO_2 + R_2 = R$$, so $$f(O) = OO_1 - OO_2 = R_2 - R_1$$. Since the function $$f(X)$$ is strictly monotone on the line $$OA$$, the equation $$f(C) = R_2 - R_1$$ has at most one solution $$C \in OA$$. Therefore $$C = O$$, so $$OO_1 = R_2$$, and hence $$R_2 + R_1 = R$$.

*Note.* The centre of the large circle in the section is the "two-cyclists point" of the two small circles [7]. This point has many interesting properties (in the international olympiad for school students alone, problems involving this point have appeared in one form or another at least three times).
</details>

<details markdown="1">
<summary>Problem 2011-5</summary>

**First solution.** Since $$H$$ is positive definite, $$H = D^2$$ for some positive definite matrix $$D$$. Denote $$W := (A - A^T)/2$$. Then $$A = H + W = D(I + D^{-1} W D^{-1})D$$. Since $$W$$ is skew-symmetric, $$C := D^{-1} W D^{-1}$$ is also skew-symmetric. Therefore the statement of the problem follows from the following lemma.

<div class="textbook-lemma" markdown="1">
**Lemma.** If a real matrix $$C$$ is skew-symmetric, then $$\det(E + C) \geqslant 1$$, where $$E$$ is the identity matrix.

*Proof.* The eigenvalues of the matrix $$C$$ split into pairs $$(it, -it)$$ with $$t$$ real. For each such $$t$$ we have $$(1 + it)(1 - it) \geqslant 1$$. Multiplying over all $$t$$ (including multiplicities), we obtain what is to be proved. ∎
</div>

**Second solution.** We regard the matrices $$A$$ and $$H$$ as the matrices of the quadratic forms $$A$$ and $$H$$ respectively. Since the matrix $$H$$ is positive definite, there exists a basis in which the form $$H$$ has the identity matrix $$E$$, that is, $$E = C^T H C$$ for some non-singular matrix $$C$$. The matrix of the form $$A$$ in this basis has the form $$B = C^T A C$$. Since $$\det H = (\det C)^{-2}$$ and $$\det A = \det B \, (\det C)^{-2}$$, it suffices to prove $$\det B \geqslant 1$$.

Since $$H = \dfrac{A + A^T}{2}$$, we have $$E = \dfrac{B + B^T}{2}$$. Therefore the matrix $$B$$ can be represented in the form $$B = E + B'$$, where $$B'$$ is a skew-symmetric matrix. The eigenvalues of the matrix $$B'$$ are purely imaginary. Thus the eigenvalues of the matrix $$B$$ have the form $$1 + ti$$, and the complex eigenvalues split into conjugate pairs $$1 \pm ti$$ whose product equals $$1 + t^2 > 1$$. The determinant of the matrix $$B$$ equals the product of its eigenvalues, which are equal to 1 or split into pairs with product greater than 1. That is, $$\det B \geqslant 1$$.

**Sketch of the third solution** (this solution appeared in the papers of many students). Diagonalize $$H$$. Then $$A$$ is represented as the sum of $$H$$ and a skew-symmetric matrix. Next write the determinant of $$A$$ as a sum over permutations (generalized diagonals). Group the permutations into groups with the same fixed elements. Then the product of the corresponding diagonal entries of the matrix $$H$$ will be multiplied by a minor of the skew-symmetric matrix, which is non-negative. And for the identity permutation one obtains exactly $$\det H$$.

**Sketch of the fourth solution.** Prove by induction for a positive semidefinite matrix $$H$$. Diagonalize $$H$$. Then $$\det A$$ and $$\det H$$ depend linearly on the diagonal entry $$a_{11}$$, and the coefficient in $$\det A$$ is not smaller by the induction hypothesis. Thus it suffices to prove the statement for $$a_{11} = 0$$. Similarly, it suffices to consider the case where all diagonal entries of the matrix $$A$$ are zero. Since $$H$$ is a diagonal matrix, in this case $$H = 0$$ and $$A$$ is skew-symmetric. And the determinant of a skew-symmetric matrix is non-negative, which is easily seen from its canonical form.
</details>

## Solutions and remarks for the mathematical battle

<details markdown="1">
<summary>Problem MB-1</summary>

**Answer:** when $$NK$$ is even. For the proof see [4, 5].
</details>

<details markdown="1">
<summary>Problem MB-2</summary>

**Answer:** yes, such a function exists.

Define a function $$g \colon [0, 1] \to \mathbb{R}$$ by the formula $$g(x) = \displaystyle\sum_{n=0}^{\infty} 2^{-n} (x - r_n)^{1/3}$$, where $$\{r_n\}$$ are all rational numbers in $$[0, 1]$$. This function is continuous and strictly increasing. The required function $$f$$ is its inverse (up to a transformation of the domain). For the proof, it is simplest first to check that $$g$$ has a finite derivative at every point where the formal series of the derivatives of the terms converges, and has an infinite derivative at the remaining points, in particular at every $$r_n$$. Then check that $$f$$ is differentiable (with a finite derivative) and $$f'(g(r_n)) = 0$$ for every $$n$$.
</details>

<details markdown="1">
<summary>Problem MB-3</summary>

Let $$P$$ be one of the points of tangency. The main idea of the solution: the quadrilateral $$OF_1PF_2$$ is cyclic. After that the required relation can be obtained in several ways from the similarity of triangles.

Let us prove that the quadrilateral is cyclic. The line $$PO$$ is the bisector of the angle $$F_1PF_2$$. From this, since $$OF_1 = OF_2$$ and the points $$F_1, F_2$$ are not symmetric to each other with respect to $$PO$$, it follows that the quadrilateral $$OF_1PF_2$$ is cyclic, that is, $$\angle OF_1F_2 = \angle OPF_2 = \angle F_1PO$$.

Therefore the triangle $$OF_1P$$ is similar to the triangle $$OKF_1$$, where $$K$$ is the intersection point of $$OP$$ with $$F_1F_2$$. Similarly, the triangles $$OF_2P$$ and $$OKF_2$$ are similar. Therefore

$$
\frac{OF_1}{r} = \frac{OF_1}{OP} = \frac{F_1K}{F_1P} = \frac{F_2K}{F_2P} = \frac{F_1F_2}{F_1P + F_2P}.
$$
</details>

<details markdown="1">
<summary>Problem MB-4</summary>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp16-hinh1-en.svg' | relative_url }}" alt="Figure 1 — geometric illustration of the problem">
  <figcaption>Figure 1: geometric illustration of Problem MB-4.</figcaption>
</figure>

Rewrite the condition of the problem in vector form. The coordinate system is Cartesian, and we regard all vectors as drawn from the origin. Set $$a_p := (x_p, y_p)$$; then $$\Delta_{p,q} = x_p y_q - x_q y_p$$ is the oriented area of the parallelogram built on the vectors $$a_p$$ and $$a_q$$. It is known that $$\displaystyle\sum_{i=1}^{2r+1} a_i = 0$$ and that the directions of the vectors go counterclockwise; moreover, if a line is drawn through a non-zero vector $$a_i$$, then the vectors $$a_{i+1}, \ldots, a_{i+r}$$ lie on one side of it, and the vectors $$a_{i-1}, \ldots, a_{i-r}$$ lie on the other side (this is precisely the condition that $$\Delta_{i,j}$$ is non-negative for $$j = i + 1, \ldots, i + r$$). Note that each side of the given inequality is a sum of some non-negative areas $$\Delta_{p,q}$$, and that the oriented area function $$S(u, v)$$ of a pair of vectors is bilinear and skew-symmetric.

Now we solve the problem by induction on $$r$$. The base of the induction is $$r = 1$$; then there are three vectors and the statement is checked directly. Let $$r > 1$$. There are three cases:

**(1) Among the given vectors there is a zero vector $$a_{i_0} = 0$$ with $$i_0 \neq 2r + 1$$.** Then remove this vector, and replace the vectors $$a_{i_0 + r}$$ and $$a_{i_0 - r}$$ by their sum. The resulting collection of $$2r - 1$$ vectors satisfies the condition of the problem. Then the left-hand side of the inequality does not change, since the pair of vectors $$a_{i_0 + r}$$ and $$a_{i_0 - r}$$ is not separated by any line with direction $$a_i$$ for $$i \neq i_0$$. The right-hand side of the inequality does not increase, since it loses a term of the form $$\Delta_{i_0 + r,\, i_0 + r + 1}$$, while all other terms containing the vectors $$a_{i_0 + r}$$ or $$a_{i_0 - r}$$ are grouped in pairs by the bilinearity of the oriented area.

**(2) There is $$i_0 \neq r + 1,\, 2r + 1$$ such that the vectors $$a_{i_0}$$ and $$a_{i_0 + r}$$ are oppositely directed.** Then replace one of these two vectors by their sum and the other by the zero vector; again there are $$2r - 1$$ vectors and all conditions of the problem are satisfied. Then the left-hand side of the inequality decreases by $$3\lvert S(x, a_{i_0} + a_{i_0+1} + \ldots + a_{i_0+r}) \rvert$$, and the right-hand side decreases by $$4\lvert S(x, a_{i_0} + a_{i_0+1} + \ldots + a_{i_0+r}) \rvert$$, that is, the difference between the right-hand and left-hand sides does not increase, and we reduce to case (1).

**(3) Any two vectors $$a_i$$ and $$a_j$$ with $$i, j \neq 2r + 1$$ are linearly independent.** Start moving the endpoint of the vector $$a_{2r}$$ along the vector $$a_r$$ and simultaneously decrease the vector $$a_r$$, keeping the sum of all vectors equal to zero, as long as the condition of pairwise linear independence is preserved. This condition is violated either when the vector $$a_r$$ becomes the zero vector (case (1)), or when the vector $$a_{2r}$$ becomes oppositely directed to the vector $$a_{r-1}$$ (case (2)). Therefore it remains to show that under such a move the difference between the right-hand and left-hand sides does not increase. Suppose we change each of these two vectors by an amount $$y$$; then the left-hand side decreases by $$3\lvert S(y, a_r + a_{r+1} + \ldots + a_{2r}) \rvert$$, and the right-hand side decreases by $$4\lvert S(y, a_r + a_{r+1} + \ldots + a_{2r}) \rvert$$, that is, the difference under consideration does not increase.

Thus the induction statement is proved.

*Note.* The ratio of these sums is not only at least 3 but also at most 4. The constant 3 is optimal, while 4 is not. This problem arose from a question about exceptional collections in the derived categories of toric Fano stacks.
</details>

<details markdown="1">
<summary>Problem MB-5</summary>

**Answer:** yes, such a polynomial exists. One can take $$P(x) = \bigl((10x - 1)^5 + 1\bigr)/10$$. It is easy to check that this polynomial satisfies the condition.

*Note.* The solution can be found as follows. Look for $$P$$ in the form $$Q/10$$, where $$Q$$ satisfies the condition $$\lvert Q(x) - 1 \rvert < 0{,}001$$ and the coefficients of the polynomial $$Q$$ are divisible by 10. Look for the polynomial $$Q$$ in the form $$Q(x) = (10x - 1)^n$$ with $$n$$ odd. Write the condition on $$x$$ in the form $$\lvert 10x - 1 \rvert < 0{,}2$$. Therefore it suffices to take $$n$$ such that $$(0{,}2)^n < 0{,}001$$.
</details>

<details markdown="1">
<summary>Problem MB-6</summary>

Let $$M$$ be the given polygon of area $$S_M$$ and $$A_1A_2A_3$$ the given triangle of area $$S$$. The condition implies that every vertex of the triangle lies in $$M$$.

(Indeed, suppose on the contrary that some vertex $$A_1$$ lies outside the polygon. Then, since the polygon is convex, the lines $$A_1A_2$$ and $$A_1A_3$$ divide it into three parts. By the condition, the areas of the two "outer" parts among these equal half the area of the polygon. Therefore the area of the "middle" part equals zero. A contradiction.)

For $$i = 1, 2, 3$$, denote by $$S_i$$ the area of the intersection of the polygon with the angle vertically opposite to the angle $$A_i$$ of the triangle, and by $$q_i$$ the area of the intersection of $$M$$ with the unbounded figure bounded by the side of the triangle opposite the vertex $$A_i$$ and the extensions of the other two sides. Since both $$A_1A_2$$ and $$A_1A_3$$ bisect the area of the polygon $$M$$, we have $$S_i = S + q_i \geqslant S$$. Therefore $$S_M \geqslant S + S_1 + S_2 + S_3 \geqslant 4S$$.

*Note.* The estimate $$1/4$$ is not optimal. The analogous statement of the problem is not true for non-convex figures. Convexity is needed in the solution so that the triangle lies inside the figure. For a non-convex figure, the triangle may not intersect the figure at all. The following counterexample to the analogue of Problem 6 for non-convex figures, found by V. Yu. Protasov, is based on this.

Take a regular heptagon $$A_1 \ldots A_7$$. Removing the side $$A_1A_7$$, we obtain a six-segment polygonal chain. Each of the lines $$A_1A_4$$, $$A_2A_5$$ and $$A_4A_7$$ bisects the length of this polygonal chain. Replace each segment of the given polygonal chain by a narrow rectangular strip of width $$h > 0$$. We obtain a non-convex 14-gon $$M$$ (this is a six-segment "polygonal chain" in which "each segment has thickness"). As $$h \to 0$$, the area of the 14-gon $$M$$ tends to zero, while the ratios in which each of the lines $$A_1A_4$$, $$A_2A_5$$ and $$A_4A_7$$ divides the area of the 14-gon $$M$$ tend to $$1/2$$. Therefore the images of these lines under a small parallel translation bisect the area of the 14-gon $$M$$. Under this translation, the area $$S$$ of the triangle formed by these lines changes little. Therefore, for small $$h$$, this area will be greater than the area of the 14-gon $$M$$.
</details>

<details markdown="1">
<summary>Problem MB-7</summary>

See [3].
</details>

<details markdown="1">
<summary>Problem MB-8</summary>

The authors do not know a solution to this problem. See also [8].
</details>

## Information about the prize-winners

Prize-winners of the finals: A. Antropov (2011), N. Ardinartsev (2011), A. Balitsky (2011), I. Bazhov (2010 and 2011), A. Berdnikov (2011), V. Bragin (2010), E. Gorinov (2010 and 2011), S. Grigoriev (2010 and 2011), R. Devyatov (2010), F. Ivlev (2011), G. Kalachev (2011), M. Karpukhin (2010), V. Karpushin (2010), I. Klimovitsky (2011), E. Klochkov (2011), P. Mishchenko (2011), V. Mokin (2011), V. Naumov (2010), V. Nemiro (2011), A. Oblakova (2010), V. Omelyanenko (2011), A. Ploskonosov (2011), D. Rudenko (2011), A. Savchik (2010), K. Tyshchuk (2011), O. Tsarkov (2011), V. Shmarov (2010 and 2011).

Composition of the team for the international olympiad:

- 2010: V. Arutyunov (third prize), I. Bazhov (first prize), V. Bragin (did not take part because he had no passport yet), E. Gorinov (first prize), R. Devyatov (first prize), V. Shmarov (first prize).
- 2011: A. Berdnikov (first prize), E. Gorinov (first prize), F. Ivlev (second prize), V. Mokin (second prize), A. Oblakova (third prize), V. Omelyanenko (first prize), O. Tsarkov (third prize), V. Shmarov (first prize). Did not take part for technical reasons (no passport yet or contact not established in time): S. Grigoriev, A. Antropov, G. Kalachev, V. Bragin.

In the unofficial team standings, the team took place II in 2010 and place VI in 2011. Team leaders: M. P. Zapletin, K. V. Semenov and N. A. Tolmachev.

The mathematical battle took place on Pythagoras Day, 30.11.2010. The battle was organized by the student council headed by A. Popov. The first-year team consisted of A. Berdnikov, F. Ivlev, N. Medved, A. Menshchikov, V. Mokin and V. Omelyanenko, and the lecturers' team consisted of A. Gaifullin, S. Gaifullin, A. Garber, V. Galatenko and O. German. Jury: A. Skopenkov and N. Tolmachev. The first-year team won.

## Footnote

[^1]: Those who proposed the problems and the solutions presented (the proposer is not necessarily the author): I. Arzhantsev (2010-2, 3), V. Bogachev (2010-1, 2011-3, 5, MB-2, MB-5), V. Bragin (2010-5), S. Gaifullin (2010-3), A. Garber (MB-4, 2011-5), I. Grigoriev (2011-2, MB-1), A. Efimov (MB-4), A. Zaslavsky (2010-4, MB-3), F. Ivlev (MB-6), A. Klyachko (MB-7), S. Lando (MB-8), N. Nazarenko (MB-6), F. Petrov (2011-5), A. Peshnin (2010-3), V. Protasov (2011-1, 4, MB-6), A. Raigorodsky (2010-5), A. Skopenkov (MB-1, MB-7, MB-8). Problems 2011-4 and 2011-5 were taken from a book. All the problem sets were compiled by V. I. Bogachev.

## References

1. I. V. Arzhantsev, V. I. Bogachev, A. A. Zaslavsky, V. Yu. Protasov, A. M. Raigorodsky, A. B. Skopenkov. «Студенческие олимпиады мехмата МГУ» // *Математическое просвещение*, series 3, issue 14, 2010, pp. 225–234.
2. V. I. Bogachev, A. M. Raigorodsky, A. B. Skopenkov, N. A. Tolmachev. «Студенческие олимпиады и межкафедральный семинар на мехмате Московского государственного университета» // *Математическое просвещение*, series 3, issue 12, 2008, pp. 205–222.
3. V. Bragin, A. Klyachko, A. Skopenkov. *Когда любая группа из $$n$$ элементов циклическая?* 2011. arXiv:1108.5406v2.
4. I. Grigoriev. *Порождение перестановок транспозициями «длинных циклов»*.
5. I. Grigoriev. *Порождение перестановок циклами длины 3*. Unpublished manuscript.
6. T. Oda, H. S. Park. *Linear Gale transforms and Gel'fand-Kapranov-Zelevinskij decompositions* // Tohoku Math. J. (2) 43 (1991), pp. 375–399.
7. V. Yu. Protasov. «О двух велосипедистах и вишнёвой косточке» // *Квант*, 2008, no. 3, pp. 41–45.
8. A. Rukhovich. *On intersection of two embedded spheres in 3-space*. 2010. arXiv:1012.0925v5.

<p class="mp-credit">Source: I. V. Arzhantsev, V. I. Bogachev, A. I. Garber, A. A. Zaslavsky, V. Yu. Protasov, A. B. Skopenkov, «Студенческие олимпиады мехмата МГУ 2010–2011 гг.», <em>Математическое просвещение</em> (Mathematical Enlightenment), series 3, issue 16, 2012, pp. 214–227. MCCME. English translation.</p>

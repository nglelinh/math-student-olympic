---
layout: smo_article
title: "Student olympiads in geometry and topology"
title_ru: "Студенческие олимпиады по геометрии и топологии"
authors: "A. A. Oshemkov, A. B. Skopenkov"
issue: 11
year: 2007
pages: "131–140"
article_slug: "mp11-geometry-topology"
lang: en
permalink: /en/tap-chi/matpros/mp11-geometry-topology/
---

The great Russian scientist A. N. Kolmogorov once said that by the age of thirty a mathematician can only solve problems that are posed to him in a concrete form. Therefore the ability to solve difficult problems is one of the most important things for a young mathematician. To maintain the prestige of solving difficult problems, the Faculty of Mechanics and Mathematics of Lomonosov Moscow State University holds student olympiads. Some departments of the faculty hold olympiads in probability theory, differential equations, mechanics, geometry and topology (for first- and second-year students; these olympiads help students choose a department), as well as in probability theory (for third- to fifth-year students) and partial differential equations (for third-year students). In addition, there are general mathematics olympiads: the Pythagoras olympiad and the olympiad that selects the team for the international olympiad.

The problems of the olympiad in geometry and topology belong to the oral tradition of mathematics, but few people know them. Most of these problems are either special cases of recent new results or of unsolved problems, or they open up for students a new view of familiar material (see the remarks accompanying the solutions). The olympiad problems are the result of joint work by the members of the Department of Differential Geometry and Applications of the Faculty of Mechanics and Mathematics (the final versions were prepared by A. B. Skopenkov in 2005 and by A. A. Oshemkov in 2006).

The winners of the olympiad in geometry and topology are given mathematical prizes, are exempted from the examination in classical differential geometry and are invited to the selection round for the team for the international olympiad (see www.imc-math.org). The winners of the 2005 olympiad (who solved 4 problems) were second-year students Roman Avdeev, Vadim Gorin, Nikolai Erokhovets, Anton Izosimov, Karina Kuyumzhiyan and Evgeny Porshnev, and tenth-grade pupil Rostislav Devyatov. The winners of the 2006 olympiad (who solved 3 problems) were second-year students Anton Aizenberg, Gleb Dilman, Yury Meshin and Igor Shchurnikov.

Below are the problems of the olympiad in geometry and topology, together with answers, hints and references to complete solutions. At the olympiads it is allowed to use, without definition and proof, the notions and theorems from the first- and second-year curriculum of the Faculty of Mechanics and Mathematics. All other definitions used must be stated explicitly, and the theorems used must be formulated.

## Olympiad of 6 April 2005 (16:15–19:45)

<div class="textbook-statement" markdown="1">
**Problem 2005-1.** Points $$O, A_1, \ldots, A_s$$ and numbers $$m_1, \ldots, m_s$$ are fixed in the plane. The *moment of inertia with respect to the line $$l$$* of the system $$A_1, \ldots, A_s$$, $$m_1, \ldots, m_s$$ is the number

$$
I(l) = m_1 \vert A_1 l\vert^2 + \cdots + m_s \vert A_s l\vert^2,
$$

where $$\vert A_i l\vert $$ is the distance from the point $$A_i$$ to the line $$l$$. We consider the lines $$l$$ in the plane passing through the point $$O$$. Let $$I_+$$ and $$I_-$$ be the largest and smallest values of the moment of inertia $$I(l)$$ respectively (possibly $$I_+ = I_-$$). Take a line $$l_+$$ such that $$I(l_+) = I_+$$. Prove that

$$
I(l) = I_+ \cos^2 \varphi + I_- \sin^2 \varphi,
$$

where $$\varphi = \angle(ll_+)$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2005-2.** Cut the Klein bottle so as to obtain (one) Möbius strip. The Klein bottle is the surface obtained from the square $$ABCD$$ by gluing the opposite sides $$AB$$ to $$CD$$ and $$BC$$ to $$AD$$ (taking the orientations into account).
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp11-2005-2-chai-klein-en.svg' | relative_url }}" alt="Problem 2005-2 — a square with sides glued to form the Klein bottle">
  <figcaption>Supplemental figure: gluing the sides of the square $ABCD$ to obtain the Klein bottle; sides of the same colour with arrows are glued to each other in the direction of the arrows (not in the original article).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem 2005-3.** Which regular polyhedra can be obtained by cutting the four-dimensional cube by a three-dimensional hyperplane?
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp11-2005-3-tu-dien-en.svg' | relative_url }}" alt="Problem 2005-3 — a regular tetrahedron inscribed in a cube">
  <figcaption>Supplemental figure: a regular tetrahedron whose vertices are four vertices of the three-dimensional cube (not in the original article).</figcaption>
</figure>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp11-2005-3-bat-dien-en.svg' | relative_url }}" alt="Problem 2005-3 — a regular octahedron in a cube">
  <figcaption>Supplemental figure: a regular octahedron whose vertices are the centres of the six faces of the cube (not in the original article).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem 2005-4.** Prove that the composition of the axial symmetries of space in two perpendicular skew lines is a *screw motion*, that is, the composition of a rotation through some angle about some oriented axis and a translation by a vector parallel to that axis. Find the oriented axis, the angle of rotation and the translation vector.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2005-5.** Let $$N$$ be the graph of a continuous function $$f \colon \mathbb{R} \to \mathbb{R}$$. It is known that for any numbers $$s, t \in \mathbb{R}$$ there exists a diffeomorphism $$M \colon \mathbb{R}^2 \to \mathbb{R}^2$$ such that $$M(N) = N$$ and $$M(s, f(s)) = (t, f(t))$$. Is the function $$f$$ differentiable?

Note: a function with an infinite derivative at a point is considered differentiable at that point; a map $$M = (M_1, M_2) \colon \mathbb{R}^2 \to \mathbb{R}^2$$ is called a *diffeomorphism* if it is bijective and $$M_1$$, $$M_2$$ have partial derivatives of all orders, and

$$
\frac{\partial M_1}{\partial x}\frac{\partial M_2}{\partial y} - \frac{\partial M_2}{\partial x}\frac{\partial M_1}{\partial y} \ne 0
$$

at every point of the plane.
</div>

## Olympiad of 13 April 2006 (16:30–20:00)

<div class="textbook-statement" markdown="1">
**Problem 2006-1.** Let $$AB$$ be the longest side of the triangle $$ABC$$. Prove that for every point $$M$$ of the plane the inequality

$$
AM + BM + CM \geqslant \frac{\sqrt{3}}{2}(BC + CA)
$$

holds.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2006-2.** Find the largest integer $$n$$ such that there exists a second-order curve in the plane passing through the point $$(0, 1)$$ and having contact of order $$n$$ with the graph of the function $$y = \cos x$$.

Recall [9, §22, 23] that if $$P$$ is a common point of two parametrized curves $$r_1(t)$$ and $$r_2(t)$$, then, by definition, they have *contact of order $$n$$* at this point if the first, second, ..., $$n$$-th derivatives of the radius vectors $$r_1(t)$$ and $$r_2(t)$$ at the point $$P$$ coincide.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2006-3.** Let $$K$$ be a (two-dimensional) polygon in the plane and $$a$$ a vector such that the image $$K + a$$ of the polygon $$K$$ under translation by the vector $$a$$ does not intersect $$K$$, that is, $$K \cap (K + a) = \varnothing$$. Prove that two drivers (that is, two discs of diameter $$\vert a\vert $$) cannot exchange places by moving their centres continuously in $$K$$ without the cars colliding.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2006-4.** (a) Let $$\gamma(t)$$ be an infinitely differentiable plane curve and $$\alpha(t)$$ the line tangent to it at the point $$P = \gamma(0) = \alpha(0)$$. Suppose that the lengths of the velocity vectors of the curve $$\gamma(t)$$ and of the line $$\alpha(t)$$ equal 1 at every moment (that is, the curve $$\gamma(t)$$ and the line $$\alpha(t)$$ travel a distance $$\tau$$ in any time interval of length $$\tau$$). Prove that the magnitude $$\vert \gamma''(0)\vert $$ of the acceleration of the curve $$\gamma(t)$$ at the point $$P$$ equals

$$
\left.\frac{d^2}{dt^2}\right\vert_{t=0} \rho(\gamma(t), \alpha(t)),
$$

where $$\rho$$ is the distance.

(b) Consider the upper half-plane model of Lobachevsky geometry [1, I.10.1], [7, §3], [6, §3]. Let $$\gamma(t)$$ be the curve given by the equation $$y = 1$$ (a horizontal Euclidean line) and $$\alpha(t)$$ the line tangent to $$\gamma(t)$$ (in the sense of Lobachevsky geometry) at the point $$\gamma(0) = \alpha(0) = (0, 1)$$. Suppose that both the curve $$\gamma(t)$$ and the line $$\alpha(t)$$ travel a distance $$\tau$$ (in the sense of Lobachevsky geometry) in any time interval of length $$\tau$$. Compute the quantity

$$
\left.\frac{d^2}{dt^2}\right\vert_{t=0} \rho(\gamma(t), \alpha(t)),
$$

where $$\rho$$ is the distance in the Lobachevsky plane.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2006-5.** For each pair of integers $$n$$ and $$k$$, determine how many collections (up to isometries and homotheties) of $$k$$ non-zero vectors in $$n$$-dimensional Euclidean space have sum zero and all pairwise angles between them equal.
</div>

## Answers, hints and references to complete solutions

<details markdown="1">
<summary>Problem 2005-1</summary>

The statement of the problem follows from the fact that the moment of inertia is a sum of functions of the form $$f(\varphi) = A\cos^2\varphi + 2B\cos\varphi\sin\varphi + C\sin^2\varphi$$, and therefore is itself a function of this form.

**Remark.** In a similar way one obtains an elementary proof of *Euler's formula for the curvature of a normal section of a surface*; see the statement and a non-elementary proof in [9, §55], [1, I.8.3].
</details>

<details markdown="1">
<summary>Problem 2005-2</summary>

One has to cut along $$BC = AD$$.
</details>

<details markdown="1">
<summary>Problem 2005-3</summary>

Answer: the tetrahedron, the cube and the octahedron. Since the four-dimensional cube has eight three-dimensional faces, its section by a three-dimensional hyperplane cannot have more than eight two-dimensional faces. The cube, the regular tetrahedron and the regular octahedron are, respectively, the sections of the cube $$-1 \leqslant x_i \leqslant 1$$, $$i = 1, 2, 3, 4$$, by the three-dimensional hyperplanes $$x_1 = 0$$, $$x_1 + x_2 + x_3 + x_4 = 3$$ and $$x_1 + x_2 + x_3 + x_4 = 0$$.
</details>

<details markdown="1">
<summary>Problem 2005-4</summary>

Answer: the axis is the line $$l$$ containing the common perpendicular, the angle of rotation equals $$\pi$$, and the length of the translation vector equals twice the length of that common perpendicular. To prove this, one can consider the projections onto the line $$l$$ and onto the plane perpendicular to it.
</details>

### Solution and discussion of Problem 2005-5

Answer: yes. We prove this.

Take a point $$a \in \mathbb{R}^2 \setminus N$$. The distance from $$a$$ to $$N$$ is non-zero. This means that there exists a point $$y \in N$$ such that $$\vert a - y\vert $$ equals this distance. Then the open disc $$D$$ with centre $$a$$ and radius $$\vert a - y\vert $$ does not intersect $$N$$.

For every $$x \in N$$ there exists a diffeomorphism $$M \colon \mathbb{R}^2 \to \mathbb{R}^2$$ that maps $$y$$ to $$x$$ and $$N$$ to $$N$$. Denote by $$R^\varphi$$ the rotation of the plane through an angle $$\varphi$$ about the origin. Denote by $$B_l$$ the (open, two-dimensional) isosceles triangle with vertex at the origin, vertex angle $$2\pi/l$$ and altitude of length $$1/l$$, parallel to the axis $$Oy$$. Since $$M$$ is a diffeomorphism, $$M(D) \supset x + R^\varphi B_l$$ for some $$l$$ and $$\varphi$$. Therefore

<div class="textbook-theorem" markdown="1">
*For every $$x \in N$$ there exist $$l$$ and $$\varphi$$ such that*

$$
(x + R^\varphi B_l) \cap N = \varnothing. \qquad (*)
$$
</div>

Take an arbitrary sequence $$\{\varphi_l\}$$ that is dense in $$[0, 2\pi]$$. Set

$$
N_l := \{x \in N \mid (x + R^{\varphi_l} B_l) \cap N = \varnothing\}.
$$

By condition $$(*)$$, we have $$N = \bigcup_{l=1}^{\infty} N_l$$. It is easy to check that $$N_l$$ is closed in $$N$$ (prove this, or see the details in [15, Lemma 3.1]). Hence, by Baire's category theorem [2, 4], some set $$N_l$$ contains a non-empty subset that is open in $$N$$.

Therefore there exist a point $$x \in N$$ and a closed square $$I^2$$ with side less than $$1/l$$ and centre at $$x$$ such that $$N' := N \cap I^2 \subset N_l$$ (Figure 1).

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp11-hinh1-en.svg' | relative_url }}" alt="Figure 1">
  <figcaption>Figure 1.</figcaption>
</figure>

Then

$$
\big[(y + R^{\varphi_l} B_l) \cup (y - R^{\varphi_l} B_l)\big] \cap N' = \varnothing \quad \text{for all} \quad y \in N'. \qquad (**)
$$

Indeed, if $$z \in (y - R^{\varphi_l} B_l) \cap N'$$, then $$y \in (z + R^{\varphi_l} B_l) \cap N' \subset N_l$$, which is impossible.

We may assume that the angle between some side $$L$$ of the square $$I^2$$ and the axis $$Ox$$ equals $$\varphi_l$$. We may also assume that $$N'$$ is connected and homeomorphic to a segment (otherwise replace $$N'$$ by a small neighbourhood of a point $$a \in N'$$ homeomorphic to a segment, since $$N$$ is the graph of a function). Then the orthogonal projection of the set $$N'$$ onto $$L$$ contains a segment of non-zero length. We may assume that this segment coincides with $$L$$ (otherwise shrink $$L$$).

Recall that a map $$q \colon L \to [0, 1]$$ is called *Lipschitz* if there exists $$s$$ such that $$\vert q(x) - q(y)\vert  \leqslant s\vert x - y\vert $$ for any two distinct points $$x, y \in L$$. From $$(**)$$ it follows that $$N'$$ is the graph of some Lipschitz function $$q \colon L \to [0, 1]$$ (with the natural representation $$I^2 = L \times [0, 1]$$). The function $$q$$ has a point of differentiability [2, 4]. Hence the original function $$f$$ also has a point of differentiability. Then, from the existence of the diffeomorphisms $$M = M_{s,t}$$, it follows that $$f$$ is differentiable at every point.

**Remark.** What shape must a scabbard have so that a sword can be drawn from it? A mathematical formulation of this question leads to the following notion. A subset $$N$$ of three-dimensional (or $$m$$-dimensional) Euclidean space is called *Riemann-homogeneous* if for any two points $$x, y \in N$$ there exists a motion (that is, an isometry) $$h \colon \mathbb{R}^3 \to \mathbb{R}^3$$ that maps $$x$$ to $$y$$ and $$N$$ to $$N$$. It is well known that *the connected Riemann-homogeneous subsets of three-dimensional space can only be lines, circles and helices*.

And what shape must an electric cable have so that the wire can be pulled out of its sheath (the wire may be bent but cannot be stretched)? A mathematical formulation of this question leads to the following notion. A subset $$N$$ of the space $$\mathbb{R}^m$$ is called *differentiably homogeneous* if for any two points $$x, y \in N$$ there exists a diffeomorphism $$h \colon \mathbb{R}^m \to \mathbb{R}^m$$ that maps $$x$$ to $$y$$ and $$N$$ to $$N$$. Continuity of the derivative of the diffeomorphism $$h$$ is not assumed.

It is easy to check that every differentiable submanifold is differentiably homogeneous. Remarkably, the converse is also true.

<div class="textbook-theorem" markdown="1">
**Theorem.** *If $$N \subset \mathbb{R}^m$$ is closed and differentiably homogeneous, then $$N$$ is a differentiable submanifold* [14, 15].
</div>

Besides Problem 2005-5, this theorem has the following elementary (non-trivial) consequence: *the Cantor set cannot be placed in the plane in a differentiably homogeneous way*. Other interesting consequences are presented in [16].

The proof of the theorem is similar to the solution of Problem 2005-5 presented above. See [16], where the proof is simpler than the proof proposed in [14, 15].

<details markdown="1">
<summary>Problem 2006-1</summary>

Let $$M'$$ and $$B'$$ be the images of the points $$M$$ and $$B$$ under rotation through an angle $$\pi/3$$ about the point $$C$$. Then

$$
MA + MB + MC = AM + MM' + M'B' \geqslant AB' \geqslant \frac{\sqrt{3}}{2}(CA + CB).
$$

Here the last inequality follows from the law of cosines, since $$\angle ACB' = \angle ACB + \pi/3 \geqslant 2\pi/3$$.

**Remark.** This problem is the simplest case (for a set of three points) of the well-known Gilbert–Pollack conjecture (1960): *the ratio of the length of the shortest tree joining a given finite set of points in the plane to the length of the shortest spanning tree without additional vertices is at least $$\sqrt{3}/2$$*. See [3] for details.
</details>

<details markdown="1">
<summary>Problem 2006-2</summary>

Answer: 5. Let the graph of the function $$y = \cos x$$ be given in parametric form $$x(t) = t$$, $$y(t) = \cos t$$, and let the second-order curve be given by the equation $$F(x, y) = ax^2 + bxy + cy^2 + px + qy + r = 0$$, where $$F(0, 1) = 0$$. To find the order of contact of these curves at the point $$(0, 1)$$, consider the function $$\varphi(t) = F(x(t), y(t))$$ and its derivatives at the point $$t = 0$$. If $$\varphi'(0) = \varphi''(0) = \cdots = \varphi^{(n)}(0) = 0$$, then the curves under consideration have contact of order $$n$$ [9, p. 110]. Computing the derivatives of the function $$\varphi(t) = at^2 + bt\cos t + c\cos^2 t + pt + q\cos t + r$$ at the point $$t = 0$$ and setting them equal to zero (taking into account the condition $$\varphi(0) = 0$$), we obtain a system of (homogeneous) linear equations in the coefficients $$a, b, c, p, q, r$$. If the derivatives up to order 5 are set equal to zero, the system has a non-zero solution, while adding the condition $$\varphi^{(6)}(0) = 0$$ gives no non-zero solution. Therefore the largest possible order of contact is 5. This order is attained for the hyperbola $$\left(y - 4\right)^2 - 3x^2 = 9$$.

**Remark.** The example under consideration is a special case of a general problem, which can be stated as follows: for a given curve $$\gamma(t)$$, find a curve in some family of curves (depending on parameters) that has the best contact with $$\gamma(t)$$. This problem can be solved by a similar method. For instance, one of the definitions of the curvature of a curve is based on considering the family of circles tangent to the curve at a given point [9].
</details>

<details markdown="1">
<summary>Problem 2006-3</summary>

[13, §2], [11, Chapter I].
</details>

### Solution and discussion of Problem 2006-4

Let us prove the statement of part (a). The line $$\alpha(t)$$ is given by the equation $$\alpha(t) = \alpha(0) + t\alpha'(0)$$. For the curve $$\gamma(t)$$ we have

$$
\gamma(t) = \gamma(0) + t\gamma'(0) + \frac{t^2}{2}\gamma''(0) + o(t^2) \quad \text{as } t \to 0.
$$

Noting that $$\alpha(0) = \gamma(0)$$ and $$\alpha'(0) = \gamma'(0)$$, we obtain

$$
\rho(\gamma(t), \alpha(t)) = \vert\gamma(t) - \alpha(t)\vert = \left\vert\frac{t^2}{2}\gamma''(0) + o(t^2)\right\vert = \frac{t^2}{2}\vert\gamma''(0)\vert + o(t^2).
$$

This implies the required equality

$$
\left.\frac{d^2}{dt^2}\right\vert_{t=0} \rho(\gamma(t), \alpha(t)) = \vert\gamma''(0)\vert.
$$

The answer to part (b): 1.

To give the solution, we first recall the standard facts of Lobachevsky geometry (in the Poincaré model on the upper half-plane with coordinates $$(x, y)$$, where $$y > 0$$) that we will use. They belong to the curriculum of the course "Classical differential geometry" for second-year students of the Faculty of Mechanics and Mathematics [1, I.10.1]; [7, §3]; [6, §3]. The length of a curve $$r(t) = (x(t), y(t))$$, $$t \in [a, b]$$, in the Lobachevsky plane in the Poincaré model ($$y(t) > 0$$) equals

$$
\int_a^b \frac{\sqrt{x'(t)^2 + y'(t)^2}}{y(t)}\, dt.
$$

The lines of the Lobachevsky plane in the model under consideration are the Euclidean semicircles perpendicular to the $$x$$-axis and the vertical half-lines $$y > 0$$. The distance between points of the Lobachevsky plane is defined as the length of the segment joining the two points (where the words "length" and "line" are understood in the sense described above, that is, in the sense of Lobachevsky geometry).

If the points of the Lobachevsky plane are regarded as complex numbers with positive imaginary part, then the formula for the distance between the points $$z_1$$ and $$z_2$$ can be written in the following form [6, Problem 3.31]:

$$
\rho(z_1, z_2) = \ln \frac{\vert z_2 - \bar z_1\vert + \vert z_2 - z_1\vert}{\vert z_2 - \bar z_1\vert - \vert z_2 - z_1\vert}.
$$

Now we turn to the solution of part (b). In the coordinates $$(x, y)$$, the curve $$\gamma(t)$$ has the form $$\gamma(t) = (t, 1)$$. Indeed, the image of this parametrized curve is as required, and its parameter equals the arc length. The tangent line (in the Lobachevsky sense) $$\alpha(t)$$ (to the curve $$\gamma(t)$$) in the model under consideration is the semicircle $$x^2 + y^2 = 1$$, $$y > 0$$. Computing the arc length of this semicircle in the Lobachevsky metric, we find its parametrization:

$$
\alpha(t) = \left(\frac{e^{2t} - 1}{e^{2t} + 1},\, \frac{2e^t}{e^{2t} + 1}\right).
$$

Using the formula for the distance between points given above, one can write $$\rho(\gamma(t), \alpha(t))$$ explicitly in terms of $$t$$. Since we do not need the function itself but only its second derivative at zero, the computation can be simplified by expanding $$\alpha(t)$$ in a series in $$t$$ and discarding terms of order higher than 2. We obtain $$\alpha(t) = \left(t, 1 - \dfrac{t^2}{2}\right) + o(t^2)$$. Hence

$$
\rho(\gamma(t), \alpha(t)) = \left\vert\ln\left(1 - \frac{t^2}{2}\right)\right\vert + o(t^2) = \frac{t^2}{2} + o(t^2).
$$

Finally we obtain the answer:

$$
\left.\frac{d^2}{dt^2}\right\vert_{t=0} \rho(\gamma(t), \alpha(t)) = 1.
$$

**Remark.** The curvature of a curve in Euclidean space is usually defined as the magnitude of the acceleration vector when moving along this curve with a velocity of magnitude 1. So how can one define the curvature of a curve in a "non-Euclidean" space (that is, a space with a non-Euclidean Riemannian metric)? Here too one can define it as the length of the acceleration vector of a point moving along this curve with a velocity of magnitude 1. But to do this, one has to redefine differentiation itself in this space. It turns out that the acceleration vector cannot be defined as the vector whose coordinates are the second derivatives of the coordinates of the point with respect to time. For the definition of the "right", "covariant" differentiation, see [10], [1, I, §§ 28, 29], [12].

Problem 2006-4 proposes another (less common) definition of the curvature of a curve. Part (a) only shows that in the usual situation this definition is equivalent to the usual one. Part (b) asks one to compute, according to this definition, the curvature of a curved line for a concrete example (without using the formulas of covariant differentiation). Note that the curvature of a curve can also be defined in this way in any space with a Riemannian metric.

<details markdown="1">
<summary>Problem 2006-5</summary>

[5]. Answer: one collection for $$n \geqslant k - 1$$ (this is the system of vectors joining the centre of a regular $$(k-1)$$-dimensional simplex to its vertices), and no collections for $$n < k - 1$$.
</details>

## References

1. B. A. Dubrovin, S. P. Novikov, A. T. Fomenko. *Современная геометрия: методы и приложения*. М.: Наука, 1979.
2. V. A. Zorich. *Математический анализ*. Том I. М.: МЦНМО, 2001. Том II. М.: МЦНМО, 1998.
3. A. O. Ivanov, A. A. Tuzhilin. *Теория экстремальных сетей*. М., Ижевск: Институт компьютерных исследований, 2003.
4. A. N. Kolmogorov, S. V. Fomin. *Функциональный анализ*. М.: Наука, 1976.
5. V. A. Mirzoyan. «Структурные теоремы для Ric-полусимметрических подмногообразий и геометрическое описание одного класса минимальных полуэйлеровых подмногообразий» // Матем. сб. Т. 197, №7, 2006. С. 47–76.
6. A. S. Mishchenko, Yu. P. Solovyov, A. T. Fomenko. *Сборник задач по дифференциальной геометрии и топологии*. М.: Физматлит, 2004.
7. V. V. Prasolov. *Геометрия Лобачевского*. М.: МЦНМО, 1995, 2000, 2004.
8. V. V. Prasolov. *Элементы комбинаторной и дифференциальной топологии*. М.: МЦНМО, 2004.
9. P. K. Rashevsky. *Курс дифференциальной геометрии*. М.: УРСС, 2003.
10. P. K. Rashevsky. *Риманова геометрия и тензорный анализ*. М.: УРСС, 2004.
11. A. B. Skopenkov. *Алгебраическая топология с элементарной точки зрения*.
12. A. B. Skopenkov. *Основы дифференциальной геометрии в интересных задачах*.
13. A. Cavicchioli, D. Repovš, A. B. Skopenkov. *Open problems on graphs arising from geometric topology* // Topol. Appl. Vol. 84, 1998. P. 207–226.
14. D. Repovš, A. B. Skopenkov, E. V. Ščepin. *A characterization of $$C^1$$-homogeneous subsets of the plane* // Boll. Unione Mat. Ital. Vol. 7-A, 1993. P. 437–444.
15. D. Repovš, A. B. Skopenkov, E. V. Ščepin. *$$C^1$$-homogeneous compacta in $$\mathbb{R}^n$$ are $$C^1$$-submanifolds of $$\mathbb{R}^n$$* // Proc. Amer. Math. Soc. Vol. 124, no 4, 1996. P. 1219–1226.
16. A. Skopenkov. *A characterization of submanifolds by a homogeneity condition*. Eprint, 2006. arXiv:math.GT/0606470.

<p class="mp-credit">Source: A. A. Oshemkov, A. B. Skopenkov, «Студенческие олимпиады по геометрии и топологии», <em>Математическое просвещение</em> (Mathematical Enlightenment), series 3, issue 11, 2007, pp. 131–140. MCCME. English translation.</p>

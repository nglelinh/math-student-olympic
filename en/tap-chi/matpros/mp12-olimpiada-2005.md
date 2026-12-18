---
layout: smo_article
title: "Student mathematics olympiad of December 2005 at the Faculty of Mechanics and Mathematics, Moscow State University"
title_ru: "Студенческая олимпиада по математике"
authors: "R. Avdeev, A. Moskvin"
issue: 12
year: 2008
pages: "223–227"
article_slug: "mp12-olimpiada-2005"
lang: en
permalink: /en/tap-chi/matpros/mp12-olimpiada-2005/
---

In December 2005 the Faculty of Mechanics and Mathematics of Moscow State University (MGU) held a mathematics olympiad for first- and second-year students. The contestants had five hours to solve the six problems. To do well on all the problems of the competition, it was enough to master the material of the first semester.

Before 1989 faculty-wide olympiads were held regularly, and in 2004 this tradition was revived on the initiative of students. The ability to solve non-routine problems is important for those who are beginning to study mathematics. To develop this ability, attending classes and doing homework may not be enough. Olympiads help to make up for this gap.

Organizing and running the competition was the result of joint work by lecturers and senior students of the faculty. The content of the competition covered many different areas of mathematics: members of many different departments took part in composing the problems and then in marking the papers.

Here are the best results among the contestants. First-year student Aleksandr Efimov and second-year students Aleksey Lazarev and Kirill Popkov solved 5 problems. First-year students Vasily Astakhov, Aleksey Golovko, Aleksandr Perepechko and Andrey Trepalin and second-year student Dmitry Permyakov solved 4 problems.

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** Prove that the angle between two concentric rectangular hyperbolas equals twice the angle between their asymptotes. *(A. Akopyan)*
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp12-2005-bai1-hyperbol-en.svg' | relative_url }}" alt="Problem 1 — two concentric rectangular hyperbolas">
  <figcaption>Supplemental figure: two concentric rectangular hyperbolas and their asymptotes (not in the original article).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem 2.** Prove that there is no polynomial $$f(x_1, x_2, x_3, x_4) \in \mathbb{C}[x_1, x_2, x_3, x_4]$$ such that the solution set of the system

$$
\begin{cases} x_1 x_2 = x_3 x_4, \\ f(x_1, x_2, x_3, x_4) = 0 \end{cases}
$$

is exactly the set $$\bigl\{(x_1, x_2, x_3, x_4) \in \mathbb{C}^4 \ \big\vert \ x_1 = 0,\ x_3 = 0\bigr\}$$. *(R. Avdeev)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** Consider the set $$\Gamma$$ of graphs without loops and multiple edges, including the empty graph. Let $$G \in \Gamma$$ be a graph and $$x$$ any vertex of it. Denote by $$G_x$$ the subgraph obtained from $$G$$ by deleting the vertex $$x$$, and by $$\overline{G}_x$$ the subgraph obtained from $$G$$ by deleting the vertex $$x$$ and all vertices not joined to $$x$$ by an edge (the deleted vertices are removed together with all edges incident to them).

Prove that there exists (at least one) function $$f \colon \Gamma \to \mathbb{Z}$$ satisfying the following three conditions:

1) $$f(\varnothing) = 1$$ ($$\varnothing$$ is the empty graph);

2) $$f(\cdot) = 0$$ ($$\cdot$$ is the graph with one vertex);

3) $$f(G) = f(G_x) - f(\overline{G}_x)$$, where $$G$$ is an arbitrary graph with $$n \geqslant 2$$ vertices and $$x$$ is an arbitrary vertex of $$G$$ (the graph $$\overline{G}_x$$ may be empty).

*(R. Avdeev)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Does there exist a function $$f(x) \in C^1(-\varepsilon, \varepsilon)$$ with the following properties:

a) $$f(0) = 0$$;

b) $$f'(x) \neq 0$$ for $$x \neq 0$$;

c) $$\displaystyle\lim_{x \to 0} \frac{f(x)}{f'(x)} = \infty$$.

*(I. Kh. Sabitov)*
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** Two planes in space intersect at an angle $$\dfrac{3\pi}{4}$$. Let $$O$$ be a point on the line of intersection. The segment $$OA$$ rotates uniformly in the first plane about the point $$O$$. Find all angles $$\alpha \in \left(0, \dfrac{\pi}{2}\right)$$ for which there exists a continuous (but not necessarily uniform) rotation of the segment $$OC$$ in the second plane about the point $$O$$ such that $$\angle AOC = \alpha$$ at every moment. *(A. T. Fomenko)*
</div>

<figure class="thtt-fig">
  <img src="{{ '/public/matpros/figures/mp12-2005-bai5-hai-mat-phang-en.svg' | relative_url }}" alt="Problem 5 — two intersecting planes and the segments OA, OC">
  <figcaption>Supplemental figure: two planes intersecting along a line, the segment $OA$ rotating in the first plane and the segment $OC$ rotating in the second plane (not in the original article).</figcaption>
</figure>

<div class="textbook-statement" markdown="1">
**Problem 6.** a) Prove that for every set $$A$$ of $$n$$ distinct real numbers there is a number $$u$$ such that the number of numbers representable in the form $$a_1 + u a_2$$, $$a_1, a_2 \in A$$, is greater than $$n^2 - n$$ but strictly less than $$n^2$$.

b) Prove that the number of numbers of the form $$a_1(a_3 - a_4) + a_2(a_5 - a_6)$$, $$a_1, \ldots, a_6 \in A$$, is greater than $$n^2 - n$$.

*(S. V. Konyagin)*
</div>

## Solutions

<details markdown="1">
<summary>Solution of Problem 1</summary>

Introduce in the plane a coordinate system in which the equation of the first hyperbola has the form

$$
xy = 1.
$$

Then the second hyperbola is obtained from the first by a linear transformation that maps the asymptotes to the asymptotes, that is,

$$
\begin{cases} \tilde{x} = \lambda(x\cos\varphi + y\sin\varphi), \\ \tilde{y} = \lambda(-x\sin\varphi + y\cos\varphi), \end{cases}
$$

where $$\varphi \in \left(-\dfrac{\pi}{2}, \dfrac{\pi}{2}\right]$$ is the angle between the axes of the two hyperbolas (which is also one of the angles between the asymptotes). In the new coordinate system the equation of the second hyperbola has the form $$\tilde{x}\tilde{y} = 1$$, and in the old coordinate system it is

$$
(x\cos\varphi + y\sin\varphi)(-x\sin\varphi + y\cos\varphi) = \lambda^{-2}.
$$

A direction vector of the tangent to the second-order curve $$\{F(x, y) = 0\}$$ at the point $$(x_0, y_0)$$ has the form $$(-F'_y(x_0, y_0),\ F'_x(x_0, y_0))$$. Let $$(x_0, y_0)$$ be an intersection point of the two hyperbolas. Then a direction vector of the tangent to the first hyperbola at this point is $$\vec{\xi} = (-x_0, y_0)$$, and to the second one $$\vec{\eta} = (-x_0\cos 2\varphi - y_0\sin 2\varphi,\ -x_0\sin 2\varphi + y_0\cos 2\varphi)$$. We have

$$
\cos(\vec{\xi}, \vec{\eta}) = \frac{(\vec{\xi}, \vec{\eta})}{\vert \vec{\xi}\vert  \cdot \vert \vec{\eta}\vert } = \cos 2\varphi,
$$

which implies the statement of the problem.
</details>

<details markdown="1">
<summary>Solution of Problem 2</summary>

Suppose such a polynomial $$f(x_1, x_2, x_3, x_4)$$ exists. We show that then the set $$A = \bigl\{(x_1, x_2, x_3, x_4) \in \mathbb{C}^4 \ \big\vert \ x_2 = 0,\ x_4 = 0\bigr\}$$ contains, besides the origin, at least one more point satisfying the system.

Indeed, every point of the set $$A$$ satisfies the first equation of the system. Set $$g(x_1, x_3) = f(x_1, 0, x_3, 0)$$. It remains to show that this polynomial has at least two zeros in $$\mathbb{C}(x_1, x_3)$$. By assumption, one zero is the origin $$(0, 0)$$. Therefore the constant term of this polynomial is zero. If $$g(x_1, x_3) \equiv 0$$, then any point other than the origin can be taken as a zero. Suppose $$g(x_1, x_3) \not\equiv 0$$. Write the polynomial $$g(x_1, x_3)$$ in the form

$$
g(x_1, x_3) = h_n(x_3) x_1^n + \ldots + h_1(x_3) x_1 + h_0(x_3),
$$

where $$h_k(x_3)$$ are polynomials depending only on $$x_3$$, and $$h_n(x_3)$$ is the non-zero polynomial in front of the highest power of $$x_1$$ in the polynomial $$g(x_1, x_3)$$.

If this highest degree is non-zero, then there exists a value $$x_3 = c \neq 0$$ such that $$h_n(c) \neq 0$$. Thus the polynomial $$g(x_1, c)$$ is not constant and has at least one root $$x_1 = d$$. We obtain $$g(d, c) = 0$$.

Now suppose $$g(x_1, x_3) = h_0(x_3)$$. The polynomial $$h_0(x_3)$$ has zero constant term, so $$x_3 = 0$$ is a root of it. Thus we may set $$x_1 = 1$$ and obtain $$g(1, 0) = 0$$.
</details>

<details markdown="1">
<summary>Solution of Problem 3</summary>

The only function satisfying the conditions of the problem has the form

$$
f(G) = \sum_{k=0}^{n} (-1)^k H_k,
$$

where $$n$$ is the number of vertices of the graph $$G$$ and $$H_k$$ is the number of complete subgraphs of $$G$$ with $$k$$ vertices. In particular, $$H_0 = 1$$, $$H_1 = n$$. A complete graph is a graph in which any two vertices are joined by an edge. A complete subgraph is determined by its set of vertices (the order of the vertices does not matter). It remains to show that the indicated function indeed satisfies the recurrence relation. This can be done by expressing the numbers $$H_k$$ of the graph $$G$$ in terms of the same numbers for the graphs $$G_x$$ and $$\overline{G}_x$$:

$$
H_k(G) = H_k(G_x) + H_{k-1}(\overline{G}_x),
$$

which gives

$$
f(G) = \sum_{k=0}^{n} (-1)^k H_k(G) = \sum_{k=0}^{n} (-1)^k \bigl(H_k(G_x) + H_{k-1}(\overline{G}_x)\bigr) =
$$

$$
= \sum_{k=0}^{n} (-1)^k H_k(G_x) - \sum_{k=0}^{n-1} (-1)^k H_k(\overline{G}_x) = f(G_x) - f(\overline{G}_x).
$$
</details>

<details markdown="1">
<summary>Solution of Problem 4</summary>

The conditions imply $$f'(0) = 0$$. Without loss of generality, assume $$f'(x) > 0$$ for $$x > 0$$. Then the function $$f(x)$$ is strictly increasing on $$(0, \varepsilon)$$. By the definition of the limit, there exists $$\delta > 0$$ such that for all $$x \in (0, \delta)$$ the inequality $$f(x) > f'(x)$$ holds. We may assume $$\delta < 1$$. Take an arbitrary point $$y \in (0, \delta)$$. By Lagrange's theorem, there exists a point $$\xi \in (0, y)$$ such that $$f(y) = f'(\xi) y$$. But $$f'(\xi) < f(\xi) < f(y)$$, so $$f(y) < f(\xi) y < f(y) y$$. Since $$f(y) > 0$$, we obtain $$y > 1$$. A contradiction. Hence no such function exists.

**Answer:** no such function exists.
</details>

<details markdown="1">
<summary>Solution of Problem 5</summary>

Place our two planes in space as follows: $$\Pi_1 = \{y = z\}$$, $$\Pi_2 = \{z = 0\}$$. The unit vector $$\overrightarrow{OA}$$, rotating smoothly in the first plane, is given by $$\left(\sin\varphi,\ \dfrac{1}{\sqrt{2}}\cos\varphi,\ \dfrac{1}{\sqrt{2}}\cos\varphi\right)$$, and the unit vector $$\overrightarrow{OC}$$ in the second plane by $$(\sin\psi,\ \cos\psi,\ 0)$$. Then the condition on the angle $$\alpha$$ between the vectors $$\overrightarrow{OA}$$ and $$\overrightarrow{OC}$$ is written as $$\cos(\overrightarrow{OA}, \overrightarrow{OC}) = \sin\varphi\sin\psi + \dfrac{1}{\sqrt{2}}\cos\varphi\cos\psi = \cos\alpha$$, or

$$
\frac{\sin\varphi}{\sqrt{\dfrac{1}{2} + \dfrac{\sin^2\varphi}{2}}} \sin\psi + \frac{\cos\varphi}{\sqrt{1 + \sin^2\varphi}} \cos\psi = \frac{\cos\alpha}{\sqrt{\dfrac{1}{2} + \dfrac{\sin^2\varphi}{2}}}.
$$

Introduce the notation $$f(\varphi) = \dfrac{\cos\alpha}{\sqrt{\dfrac{1}{2} + \dfrac{\sin^2\varphi}{2}}}$$. It is not hard to show that there exists a smooth strictly increasing function $$\theta(\varphi)$$ satisfying the conditions

$$
\sin\theta(\varphi) = \frac{\sin\varphi}{\sqrt{\dfrac{1}{2} + \dfrac{\sin^2\varphi}{2}}}, \qquad \cos\theta(\varphi) = \frac{\cos\varphi}{\sqrt{1 + \sin^2\varphi}},
$$

and $$\theta(\varphi + 2\pi) = \theta(\varphi) + 2\pi$$. Therefore the following equality makes sense:

$$
\cos\bigl(\psi - \theta(\varphi)\bigr) = f(\varphi). \tag{1}
$$

We want to construct a continuous function $$\psi = \psi(\varphi)$$ such that equality (1) holds and the condition $$\psi(\varphi + 2\pi) = \psi(\varphi) + 2\pi$$ is satisfied. The restriction on $$\alpha$$ is as follows: $$\lvert f(\varphi) \rvert \leqslant 1$$ for all $$\varphi \in \mathbb{R}$$. Hence $$\cos\alpha \leqslant \dfrac{1}{\sqrt{2}}$$, and this is already sufficient to construct the function $$\psi = \psi(\varphi)$$:

$$
\psi(\varphi) = \theta(\varphi) + \arccos\bigl(f(\varphi)\bigr).
$$

**Answer:** $$\alpha \in \left(0, \dfrac{\pi}{4}\right]$$.
</details>

<details markdown="1">
<summary>Solution of Problem 6</summary>

a) Let $$A = \{b_1 < b_2 < \cdots < b_n\}$$. Choose $$m$$ so that $$b_m - b_{m-1}$$ is minimal. Then $$u = \dfrac{b_n - b_1}{b_m - b_{m-1}}$$ satisfies the condition of the problem. Indeed, for two different pairs of indices $$i, j$$ and $$k, l$$, where we may assume $$i > k$$, the equality $$b_i + u b_j = b_k + u b_l$$ is equivalent to the relation $$(b_i - b_k)(b_m - b_{m-1}) = (b_n - b_1)(b_l - b_j)$$. This necessarily implies $$i = n$$, $$k = 1$$. Thus the equality $$b_m - b_{m-1} = b_l - b_j$$ must hold. Since $$b_m - b_{m-1}$$ is minimal, this equality is satisfied by at most $$n - 1$$ pairs $$l, j$$. At the same time there is one such pair: $$l = m$$, $$j = m - 1$$. Hence, for the chosen $$u$$, the number of distinct numbers of the form $$a_1 + u a_2$$ with $$a_1, a_2 \in A$$ is at least $$n^2 - n + 1$$ and at most $$n^2 - 1$$.

b) Again let $$A = \{b_1 < b_2 < \ldots < b_n\}$$. Choose $$m$$ so that $$b_m - b_{m-1}$$ is minimal. Set $$u = \dfrac{b_n - b_1}{b_m - b_{m-1}}$$. Then part a) implies that the number of distinct numbers of the form $$b_k + u b_l$$ is greater than $$n^2 - n$$. Hence the number of numbers of the form $$(b_m - b_{m-1})(b_k + u b_l) = b_k(b_m - b_{m-1}) + b_l(b_n - b_1)$$ is greater than $$n^2 - n$$. This is what was to be proved.
</details>

<p class="mp-credit">Source: R. Avdeev, A. Moskvin, «Студенческая олимпиада по математике», <em>Математическое просвещение</em> (Mathematical Enlightenment), series 3, issue 12, 2008, pp. 223–227. MCCME. English translation.</p>

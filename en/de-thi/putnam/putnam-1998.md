---
layout: page
title: "The 59th Putnam Competition (1998) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-1998/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 1998</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 59th Edition (5 Dec 1998) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 59th Putnam Competition (Saturday, December 5, 1998) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** A right circular cone has base of radius $$1$$ and height $$3$$. A cube is inscribed in the cone so that one face of the cube is contained in the base of the cone. What is the side-length of the cube?
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** Let $$s$$ be any arc of the unit circle lying entirely in the first quadrant. Let $$A$$ be the area of the region lying below $$s$$ and above the $$x$$-axis and let $$B$$ be the area of the region lying to the right of the $$y$$-axis and to the left of $$s$$. Prove that $$A + B$$ depends only on the arc length, and not on the position, of $$s$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** Let $$f$$ be a real function on the real line with continuous third derivative. Prove that there exists a point $$a$$ such that
$$f(a) \cdot f'(a) \cdot f''(a) \cdot f'''(a) \geq 0.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$A_1 = 0$$ and $$A_2 = 1$$. For $$n > 2$$, the number $$A_n$$ is defined by concatenating the decimal expansions of $$A_{n-1}$$ and $$A_{n-2}$$ from left to right (e.g., $$A_3 = 10, A_4 = 101, A_5 = 10110, \dots$$). Determine all $$n$$ such that $$11$$ divides $$A_n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** Let $$\mathcal{F}$$ be a finite collection of open discs in $$\mathbb{R}^2$$ whose union contains a set $$E \subseteq \mathbb{R}^2$$. Show that there is a pairwise disjoint subcollection $$D_1, \dots, D_n$$ in $$\mathcal{F}$$ such that
$$E \subseteq \bigcup_{j=1}^n 3D_j,$$
where $$3D$$ is the disc concentric with $$D$$ of triple its radius.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$A, B, C$$ denote distinct points with integer coordinates in $$\mathbb{R}^2$$. Prove that if
$$(\lvert AB \rvert + \lvert BC \rvert)^2 < 8 \cdot [ABC] + 1$$
then $$A, B, C$$ are three vertices of a square.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** Find the minimum value of
$$\frac{(x + 1/x)^6 - (x^6 + 1/x^6) - 2}{(x + 1/x)^3 + (x^3 + 1/x^3)}$$
for $$x > 0$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** Given a point $$(a, b)$$ with $$0 < b < a$$, determine the minimum perimeter of a triangle with one vertex at $$(a, b)$$, one on the $$x$$-axis, and one on the line $$y = x$$. You may assume that a triangle of minimum perimeter exists.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$H$$ be the unit hemisphere $$\{(x, y, z) : x^2 + y^2 + z^2 = 1,\, z \geq 0\}$$, $$C$$ the unit circle $$\{(x, y, 0) : x^2 + y^2 = 1\}$$, and $$P$$ the regular pentagon inscribed in $$C$$. Determine the surface area of that portion of $$H$$ lying over the planar region inside $$P$$, and write your answer in the form $$A \sin \alpha + B \cos \beta$$, where $$A, B, \alpha, \beta$$ are real numbers.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Find necessary and sufficient conditions on positive integers $$m$$ and $$n$$ so that
$$\sum_{i=0}^{mn - 1} (-1)^{\lfloor i/m \rfloor + \lfloor i/n \rfloor} = 0.$$
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$N$$ be the positive integer with $$1998$$ decimal digits, all of them $$1$$. Find the thousandth digit after the decimal point of $$\sqrt{N}$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** Prove that, for any integers $$a, b, c$$, there exists a positive integer $$n$$ such that $$\sqrt{n^3 + an^2 + bn + c}$$ is not an integer.
</div>

## Concise Solutions & Sketches

<div class="textbook-solution" markdown="1">
**A1.** A cross section through the cone's axis and a diagonal of the cube's base gives an $$s \times s\sqrt{2}$$ rectangle inscribed in an isosceles triangle of base $$2$$ and height $$3$$. Similar triangles yield $$\frac{s}{3} = 1 - \frac{s\sqrt{2}}{2}$$, so $$s = \frac{9\sqrt{2} - 6}{7}$$.
</div>

<div class="textbook-solution" markdown="1">
**A2.** Let $$s = DE$$, with projections $$F, G$$ onto the $$x$$-axis and $$H, I$$ onto the $$y$$-axis, and let $$C$$ be the area of sector $$ODE$$. Then $$A = C + [OEG] - [ODF]$$ and $$B = C + [ODH] - [OEI]$$. Since $$[OEG] = [OEI]$$ and $$[ODF] = [ODH]$$, we get $$A + B = 2C$$, which equals the arc length of $$s$$.
</div>

<div class="textbook-solution" markdown="1">
**A3.** If any of $$f, f', f'', f'''$$ vanishes somewhere, we are done. Otherwise replace $$f(x)$$ by $$-f(x)$$ and/or $$f(-x)$$ (preserving the sign of the product) so that $$f'' > 0$$ and $$f''' > 0$$ everywhere. Then $$f'$$ is strictly convex, so $$f'(x + t) > f'(x) + t f''(x)$$; letting $$t \to +\infty$$ forces $$f' > 0$$ everywhere, and similarly $$f > 0$$ everywhere.
</div>

<div class="textbook-solution" markdown="1">
**A4.** The digit count of $$A_n$$ is the Fibonacci number $$F_n$$ ($$F_1 = F_2 = 1$$). Modulo $$11$$, $$A_n \equiv (-1)^{F_{n-2}} A_{n-1} + A_{n-2} \pmod{11}$$. Direct computation shows $$A_7 \equiv 0, A_8 \equiv 1 \pmod{11}$$ and $$F_7 \equiv F_8 \equiv 1 \pmod{2}$$, so the residues repeat with period $$6$$, vanishing only at $$n \equiv 1 \pmod{6}$$.
</div>

<div class="textbook-solution" markdown="1">
**A5.** Greedily pick $$D_1 \in \mathcal{F}$$ of largest radius, then $$D_2$$ of largest radius disjoint from $$D_1$$, and so on. Any $$x \in E$$ lies in some $$D \in \mathcal{F}$$, which must meet some chosen $$D_j$$ with radius $$r_j \geq r(D)$$. By the triangle inequality, $$x$$ lies within distance $$r_j + 2r(D) \leq 3r_j$$ of the center of $$D_j$$, so $$x \in 3D_j$$.
</div>

<div class="textbook-solution" markdown="1">
**A6.** By AM-GM and the area formula, $$8[ABC] \leq \lvert AB \rvert^2 + \lvert BC \rvert^2 + 4[ABC] \leq (\lvert AB \rvert + \lvert BC \rvert)^2 < 8[ABC] + 1$$. Because $$A, B, C$$ are lattice points, $$\lvert AB \rvert^2, \lvert BC \rvert^2$$, and $$2[ABC]$$ are integers, forcing $$4[ABC] = \lvert AB \rvert^2 + \lvert BC \rvert^2$$. Equality holds iff $$\lvert AB \rvert = \lvert BC \rvert$$ and $$\angle ABC = 90^\circ$$.
</div>

<div class="textbook-solution" markdown="1">
**B1.** Factoring the numerator as $$(x + 1/x)^6 - (x^3 + 1/x^3)^2$$ simplifies the expression to $$(x + 1/x)^3 - (x^3 + 1/x^3) = 3(x + 1/x)$$. By AM-GM, the minimum value is $$6$$, attained at $$x = 1$$.
</div>

<div class="textbook-solution" markdown="1">
**B2.** Reflect $$A = (a, b)$$ across the $$x$$-axis to $$D = (a, -b)$$ and across $$y = x$$ to $$E = (b, a)$$. For $$B$$ on the $$x$$-axis and $$C$$ on $$y = x$$, the perimeter is $$DB + BC + CE \geq DE = \sqrt{(a - b)^2 + (a + b)^2} = \sqrt{2a^2 + 2b^2}$$. Since $$0 < b < a$$, segment $$DE$$ crosses both lines properly, so the minimum is $$\sqrt{2a^2 + 2b^2}$$.
</div>

<div class="textbook-solution" markdown="1">
**B3.** A spherical cap at height $$z \geq z_0$$ has area $$2\pi(1 - z_0)$$. Removing five half-caps corresponding to the pentagon's inradius $$z_0 = \cos(\pi/5)$$ from the hemisphere of area $$2\pi$$ gives $$2\pi - \frac{5}{2} \cdot 2\pi\left(1 - \cos\frac{\pi}{5}\right) = (-3\pi)\sin\frac{\pi}{2} + 5\pi\cos\frac{\pi}{5}$$.
</div>

<div class="textbook-solution" markdown="1">
**B4.** Let $$S(m, n)$$ be the sum. If $$m, n$$ are both odd, $$mn$$ is odd so $$S(m, n) \neq 0$$. If $$m, n$$ have opposite parity, pairing $$i$$ with $$mn - 1 - i$$ flips the sign so $$S(m, n) = 0$$. If $$m = 2k, n = 2l$$ are both even, grouping $$(2j, 2j+1)$$ gives $$S(2k, 2l) = S(k, l)(1 + (-1)^{k+l})$$. Thus $$S(m, n) = 0$$ iff the highest powers of $$2$$ dividing $$m$$ and $$n$$ are different ($$v_2(m) \neq v_2(n)$$).
</div>

<div class="textbook-solution" markdown="1">
**B5.** Writing $$N = (10^{1998} - 1)/9$$ gives $$\sqrt{N} = \frac{10^{999}}{3}\left(1 - \frac{1}{2}10^{-1998} + r\right)$$ with $$\lvert r \rvert < 10^{-2000}$$. Subtracting $$\frac{1}{6}10^{-999} = 0.0\dots01666\dots$$ from $$\frac{10^{999}}{3}$$ (which has fractional part $$.3333\dots$$) gives $$.333\dots 331$$ for the first $$1000$$ decimal digits, so the thousandth digit is $$1$$.
</div>

<div class="textbook-solution" markdown="1">
**B6.** Let $$p(n) = n^3 + an^2 + bn + c$$. Since $$p(n + 2) \equiv p(n) \pmod{2}$$, if both were squares they would be congruent modulo $$4$$. However $$p(n + 2) - p(n) \equiv 2n^2 + 2b \pmod{4}$$, which is $$2 \pmod{4}$$ whenever $$n$$ and $$b$$ have opposite parity. Thus some positive integer $$n$$ yields a nonsquare.
</div>

</article>

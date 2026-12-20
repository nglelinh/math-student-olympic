---
layout: page
title: "The 80th Putnam Competition (2019) — A1 to B6"
lang: en
permalink: /en/de-thi/putnam/putnam-2019/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/de-thi/' | relative_url }}">Exams</a> / <a href="{{ '/en/de-thi/putnam/' | relative_url }}">Putnam</a> / <strong>Putnam 2019</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      William Lowell Putnam Mathematical Competition &middot; 80th Edition (7 Dec 2019) &middot; 12 problems (A1–B6)
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

The 80th Putnam Competition (Saturday, December 7, 2019) consists of 12 problems in two sessions: A1–A6 and B1–B6. Problem statements are credited to the Mathematical Association of America (MAA); for full unofficial reference solutions, see [Kiran Kedlaya's Putnam Archive](https://kskedlaya.org/putnam-archive/).

## Problems

<div class="textbook-statement" markdown="1">
**Problem A1.** Determine all possible values of $$A^3 + B^3 + C^3 - 3ABC$$ where $$A, B, C$$ are nonnegative integers.
</div>

<div class="textbook-statement" markdown="1">
**Problem A2.** In $$\triangle ABC$$ with centroid $$G$$, incenter $$I$$, and angles $$\alpha = \angle A$$, $$\beta = \angle B$$, suppose $$IG \parallel AB$$ and $$\beta = 2\arctan(1/3)$$. Find $$\alpha$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A3.** For $$1 \leq b_0 < b_1 < \cdots < b_{2019} \leq 2019$$, let $$z_1, \dots, z_{2019}$$ be the complex roots of $$P(z) = \sum_{k=0}^{2019} b_k z^k$$ and $$\mu = (\sum_{k=1}^{2019} \lvert z_k \rvert)/2019$$. Find the largest constant $$M$$ such that $$\mu \geq M$$ always holds.
</div>

<div class="textbook-statement" markdown="1">
**Problem A4.** Let $$f\colon \mathbb{R}^3 \to \mathbb{R}$$ be continuous. If the surface integral of $$f$$ over every sphere of radius $$1$$ equals $$0$$, must $$f \equiv 0$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem A5.** For an odd prime $$p$$, let $$q(x) = \sum_{k=1}^{p-1} a_k x^k \in \mathbb{F}_p[x]$$ with $$a_k = k^{(p-1)/2} \bmod p$$. Find the greatest $$n \geq 0$$ such that $$(x - 1)^n \mid q(x)$$ in $$\mathbb{F}_p[x]$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem A6.** Let $$g$$ be continuous on $$[0, 1]$$ and twice differentiable on $$(0, 1)$$. If $$\lim_{x \to 0^+} g(x)/x^r = 0$$ for some $$r > 1$$, prove that either $$\lim_{x \to 0^+} g'(x) = 0$$ or $$\limsup_{x \to 0^+} x^r \lvert g''(x) \rvert = \infty$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B1.** For $$n \geq 0$$, let $$P_n \subset \mathbb{Z}^2$$ consist of $$(0, 0)$$ and all lattice points with $$x^2 + y^2 = 2^k$$ for some integer $$k \leq n$$. Count the $$4$$-element subsets of $$P_n$$ forming squares.
</div>

<div class="textbook-statement" markdown="1">
**Problem B2.** For $$n \geq 1$$, let
$$a_n = \sum_{k=1}^{n-1} \frac{\sin\left(\frac{(2k-1)\pi}{2n}\right)}{\cos^2\left(\frac{(k-1)\pi}{2n}\right)\cos^2\left(\frac{k\pi}{2n}\right)}.$$
Find $$\lim_{n \to \infty} a_n / n^3$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B3.** Let $$Q$$ be an $$n \times n$$ real orthogonal matrix and $$u \in \mathbb{R}^n$$ a unit vector. Set $$P = I - 2uu^T$$. Show that if $$1$$ is not an eigenvalue of $$Q$$, then $$1$$ is an eigenvalue of $$PQ$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B4.** Let $$\mathcal{F}$$ be the set of $$C^2$$ functions on $$x, y \geq 1$$ satisfying $$xf_x + yf_y = xy\ln(xy)$$ and $$x^2 f_{xx} + y^2 f_{yy} = xy$$. Find $$m(f) = \min_{s \geq 1}\bigl(f(s+1,s+1) - f(s+1,s) - f(s,s+1) + f(s,s)\bigr)$$ and show it is independent of $$f$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B5.** Let $$p(x)$$ be the degree-$$1008$$ polynomial with $$p(2n+1) = F_{2n+1}$$ for $$n = 0, \dots, 1008$$. Find integers $$j, k$$ such that $$p(2019) = F_j - F_k$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem B6.** For which $$n \geq 1$$ does there exist $$S \subset \mathbb{Z}^n$$ such that no two points in $$S$$ are lattice neighbors, and every point outside $$S$$ has exactly one neighbor in $$S$$?
</div>

## Solutions and Proof Sketches

### Problem A1

**Answer:** All nonnegative integers not congruent to $$3$$ or $$6 \pmod 9$$.

Setting $$B = A+b, C = A+c$$ factors the expression as $$(b^2 - bc + c^2)(3A + b + c)$$, which omits only $$3, 6 \pmod 9$$ and attains all other nonnegative integers.

### Problem A2

**Answer:** $$\alpha = \frac{\pi}{2}$$.

Since $$IG \parallel AB$$, the altitude from $$C$$ has length $$3r$$. With $$\tan(\beta/2) = 1/3$$ we have $$\tan\beta = 3/4$$, forcing the altitude foot $$D$$ to be tangent to the incircle and hence $$D = A$$.

### Problem A3

**Answer:** $$M = 2019^{-1/2019}$$.

By AM–GM and Vieta's formulas, $$\mu \geq \lvert b_0 / b_{2019} \rvert^{1/2019} \geq 2019^{-1/2019}$$, with equality when $$b_k = 2019^{k/2019}$$.

### Problem A4

**Answer:** No.

Take $$f(x, y, z) = \sin(\pi z)$$; every unit sphere has surface integral $$0$$ since the slice area element is $$2\pi\,dz$$.

### Problem A5

**Answer:** $$n = \frac{p - 1}{2}$$.

Using $$D = x\frac{d}{dx}$$ in $$\mathbb{F}_p[x]$$, $$D^m q(1) = \sum_{k=1}^{p-1} k^{(p-1)/2 + m}$$ vanishes for $$0 \leq m < \frac{p-1}{2}$$ and equals $$-1$$ at $$m = \frac{p-1}{2}$$.

### Problem A6

Assuming $$\limsup_{x\to 0^+} x^r \lvert g''(x) \rvert < \infty$$, second-order bounds on dyadic intervals $$[x/2, x]$$ combined with $$g(x) = o(x^r)$$ force $$g'(x) \to 0$$.

### Problem B1

**Answer:** $$5n + 1$$.

Partition the nonzero points of $$P_n$$ into axis points and diagonal points and count the resulting squares directly to get $$5n + 1$$.

### Problem B2

**Answer:** $$\frac{8}{\pi^3}$$.

A telescoping sum gives $$a_n = \frac{1}{\sin(\pi/(2n))}\bigl(\frac{1}{\sin^2(\pi/(2n))} - 1\bigr)$$, so $$a_n/n^3 \to 8/\pi^3$$.

### Problem B3

Since $$P$$ is a reflection with $$\det(P) = -1$$ and $$Q$$ is orthogonal without eigenvalue $$1$$, analyze $$\det(PQ - I)$$ using orthogonality to conclude $$1$$ is an eigenvalue of $$PQ$$.

### Problem B4

**Answer:** $$m(f) = 2\ln 2 - \frac{1}{2}$$.

Combining the PDEs determines $$f_{xy}$$ uniquely; integrating $$f_{xy}$$ over $$[s, s+1]^2$$ is minimized at $$s = 1$$ with value $$2\ln 2 - \frac{1}{2}$$.

### Problem B5

**Answer:** $$(j, k) = (2019, 1010)$$.

In general, the degree-$$N$$ interpolant of $$F_{2n+1}$$ at $$n = 0, \dots, N$$ satisfies $$p(2N+3) = F_{2N+3} - F_{N+2}$$, giving $$F_{2019} - F_{1010}$$ for $$N = 1008$$.

### Problem B6

**Answer:** All positive integers $$n \geq 1$$.

Take $$S = \{(x_1, \dots, x_n) \in \mathbb{Z}^n\colon \sum_{k=1}^n k x_k \equiv 0 \pmod{2n+1}\}$$. The $$2n$$ neighbor offsets shift the sum by $$\pm 1, \dots, \pm n$$, hitting every nonzero residue exactly once.

</article>

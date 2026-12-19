---
layout: smo_article
title: "Research problems at the olympiads of Leningrad physics and mathematics schools. II"
title_ru: "Исследовательские задачи на олимпиадах ленинградских физматшкол. II"
authors: "D. V. Fomin"
issue: 37
year: 2026
pages: "119–148"
article_slug: "mp37-fomin-leningrad-2"
lang: en
permalink: /en/tap-chi/matpros/mp37-fomin-leningrad-2/
---

*Continued. For the beginning, see issue 36, pp. 143–153.*

## Solutions to Problems 1–6

## Problem 1 [1978] ("Polynomials and Compositions")

<div class="textbook-statement" markdown="1">
**Problem 1. [1978] ("Polynomials and Compositions").** Given a function $$f \colon \mathbb{R} \to \mathbb{R}$$, we denote by $$f^{(n)}$$ the function $$f(f(f(\ldots f(x) \ldots)))$$ ($$n$$ pairs of parentheses[^1]). If

$$
P(t) = a_n t^n + a_{n-1} t^{n-1} + \ldots + a_1 t + a_0
$$

is a polynomial with real coefficients, then by $$P(f)$$ we denote the function

$$
a_n f^{(n)}(x) + a_{n-1} f^{(n-1)}(x) + \ldots + a_1 f^{(1)}(x) + a_0 x.
$$

(a) Let $$P(t) = t^2 - t + 1$$, $$P(f) = 0$$. Prove that $$f^{(7)} = f$$.

(b) Let $$P, Q, R$$ be polynomials, $$Q = P \cdot R$$, $$P(f) = 0$$. Prove that $$Q(f) = 0$$.

(c) Prove that for the polynomial $$P$$ in part (a) there exists a function $$f$$ such that $$P(f) = 0$$.

(d)\*\* Is this true for every (non-constant) polynomial?[^2]

(e)\*\* Let $$Q, P$$ be polynomials such that $$\{f : P(f) = 0\} \subset \{f : Q(f) = 0\}$$. Prove that for some polynomial $$R$$ we have $$Q = P \cdot R$$. In particular, try to prove this when $$Q(t) = t^n - 1$$.

*(Jury of the Olympiad of PMS No. 45)*
</div>

### Solution to Problem 1

**(a)** More simply, we are given that the function $$f$$ satisfies the equation

$$
f(f(x)) - f(x) + x = 0.
$$

This can also be written as $$f(f(x)) = f(x) - x$$ or $$f(f(x)) - f(x) = -x$$. For an arbitrary value $$x$$, set $$y = f(x)$$, and then we obtain $$f(y) - y = -x$$. On the other hand, $$f(y) - y = f(f(y))$$, i.e. $$f(f(y)) = -x$$ or $$f^{(3)}(x) = -x$$. Applying this identity twice, we get $$f^{(6)}(x) = x$$, and applying the function $$f$$ once more, we have $$f^{(7)}(x) = f(x)$$, as required. *(D. V. Fomin)*

**(b)** It suffices to prove this fact for the case of a monomial, i.e. $$R(t) = t^k$$. The desired identity then follows by adding several identities for monomials.

So let $$Q = P \cdot R$$. Then

$$
Q(f) = \sum_{i=0}^{n} a_i f^{(i+k)},
$$

and the identity $$Q(f) = 0$$ follows immediately from the equality

$$
P(f) = \sum_{i=0}^{n} a_i f^{(i)}(t) = 0
$$

for the value $$t = f^{(k)}(x)$$. *(D. V. Fomin)*

**(c)** We start by partitioning the positive half of the real line into disjoint half-open intervals of the form $$[5^k;\, 5^{k+1})$$ for all integers $$k$$, and for each number $$x \in [5^k;\, 2 \cdot 5^k)$$ we consider the numbers $$y = x + 5^k$$ and $$z = x + y = 2x + 5^k$$. We obtain triples $$(x, y, z = x + y)$$ that completely fill the half-open interval $$[5^k;\, 5^{k+1})$$. Thus we have constructed a partition of the entire positive half-line into such triples.

Now we define the function $$f \colon \mathbb{R} \to \mathbb{R}$$ as follows. Set $$f(0) = 0$$. Next, for each triple of the above form on the positive half-line, we define the values of $$f$$ at the members of this triple, as well as at the numbers symmetric to them with respect to zero, by the following simple formulas:

$$
\begin{aligned}
f(x) &= z, & f(z) &= y, & f(y) &= -x, \\
f(-x) &= -z, & f(-z) &= -y, & f(-y) &= x.
\end{aligned}
$$

This can also be illustrated by the following simple diagram showing how the six numbers $$\pm x, \pm y$$ and $$\pm z$$ are mapped into one another in a cycle (see Fig. 1).

<figure class="thtt-fig">
  <svg viewBox="0 0 280 220" width="280" height="220" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Fig. 1: Six-number mapping cycle">
    <defs>
      <marker id="arr1en" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
      </marker>
    </defs>
    <g font-family="serif" font-style="italic" font-size="16" text-anchor="middle" dominant-baseline="middle" fill="currentColor">
      <text x="228" y="110">x</text>
      <text x="184" y="34">z</text>
      <text x="96" y="34">y</text>
      <text x="52" y="110">−x</text>
      <text x="96" y="186">−z</text>
      <text x="184" y="186">−y</text>
    </g>
    <g fill="none" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr1en)">
      <line x1="216" y1="92" x2="195" y2="52"/>
      <line x1="166" y1="34" x2="115" y2="34"/>
      <line x1="85" y1="52" x2="64" y2="92"/>
      <line x1="64" y1="128" x2="85" y2="168"/>
      <line x1="115" y1="186" x2="166" y2="186"/>
      <line x1="195" y1="168" x2="216" y2="128"/>
    </g>
  </svg>
  <figcaption>Fig. 1: The mapping cycle of the six numbers $$\pm x, \pm y, \pm z$$ under $$f$$.</figcaption>
</figure>

It is easy to see that each number in this chain equals the difference between the previous number (its clockwise neighbor) and the one preceding that, i.e. for any number $$a$$ in this six-tuple we have $$f(f(a)) = f(a) - a$$. Thus we have defined the values of $$f$$ for all real numbers so that $$f(f(a)) = f(a) - a$$ for every real $$a$$, as required. *(D. V. Fomin)*

**(d)** *Answer:* yes, this is true for every non-constant polynomial.

One possible approach is as follows: as is well known, any non-constant polynomial with real coefficients can be represented as a product of linear and quadratic polynomials with real coefficients (this follows from the fundamental theorem of algebra and the fact that if a polynomial $$P$$ with real coefficients has a complex root $$z$$, then its complex conjugate $$\bar{z}$$ is also a root of $$P$$). Therefore, by part (b), it suffices to prove the desired fact for an arbitrary quadratic trinomial $$P(t) = a_2 t^2 + a_1 t + a_0$$ with no real roots.

Unfortunately, a direct construction of the required function cannot be found even for such a "simple" case. Therefore we will use other ideas, which are themselves quite non-elementary, yet work for a polynomial of any degree. They also have the advantage that part (e) will follow almost immediately from the proof of part (d).

*Solution No. 1.* We will consider a polynomial

$$
P(t) = \sum_{i=0}^{n} a_i t^i
$$

of degree $$n$$ such that $$a_n \neq 0$$ and $$a_0 \neq 0$$. If the coefficient $$a_0$$ is zero, then a functional root of $$P$$ is the function $$f(x) \equiv 0$$. We will, however, take a different path and look for a functional root of the polynomial $$P(t)/t^m$$ (where $$a_0 = a_1 = \ldots = a_{m-1} = 0$$, $$a_m \neq 0$$).

For an arbitrary tuple of $$n$$ distinct real numbers $$\{x_1, x_2, \ldots, x_n\}$$, we build a sequence $$(x_k)$$ starting with these $$n$$ numbers, with each subsequent term determined by the formula

$$
x_k = -\frac{1}{a_n}(a_{n-1} x_{k-1} + a_{n-2} x_{k-2} + \ldots + a_0 x_{k-n}).
$$

After rearranging we obtain

$$
a_n x_k + a_{n-1} x_{k-1} + a_{n-2} x_{k-2} + \ldots + a_0 x_{k-n} = 0. \qquad \langle * \rangle
$$

We call such a sequence the *orbit* of the tuple $$\{x_1, x_2, \ldots, x_n\}$$, as well as the orbit of any number belonging to it. An orbit may be finite or infinite, depending on the coefficients $$(a_k)$$ and on the initial terms $$x_1, x_2, \ldots, x_n$$.

It is easy to see that the problem reduces to proving that the real line $$\mathbb{R}$$ can be represented as a union of pairwise disjoint orbits. Then the function $$f$$ — a root of the equation $$P(f) = 0$$ — can be defined as follows. For an arbitrary number $$x \in \mathbb{R}$$, take the unique orbit $$(x_k)$$ containing it, in which some term with index $$m$$ equals $$x$$, i.e. $$x = x_m$$. Now set $$f(x) = x_{m+1}$$. It is easy to see that applying $$f$$ shifts each orbit "within itself" by one position. Then from equality $$\langle * \rangle$$ it follows that $$P(f) = 0$$.

The proof of the existence of such a partition of $$\mathbb{R}$$ into orbits will be *non-constructive* — i.e. we will prove only the existence of such a partition without exhibiting a concrete example. Moreover, we will use a non-elementary logical construction (well beyond the scope not only of the school curriculum but also of an ordinary olympiad circle) — *transfinite induction*. To understand the remainder of the proof, the reader will need some knowledge of set theory and mathematical logic (see, for example, [1]).

First of all, we use the fact that any set $$A$$ can be well-ordered, i.e. endowed with an order relation $$\prec$$ such that for every $$x \in A$$ the initial "interval" with right endpoint $$x$$, i.e. the set $$\{y \in A : y \prec x\}$$, has cardinality strictly smaller than that of $$A$$ itself. Both this fact and the validity of transfinite induction are direct consequences of the *axiom of choice*.

Consider an arbitrary well-ordering of $$\mathbb{R}$$ whose minimal element is $$0$$. We will also need a well-ordering of $$\mathbb{R}^n$$, which can, for instance, be built from the existing well-ordering of $$\mathbb{R}$$ (though this is not necessary).

Now we prove the following lemma.

**Lemma.** *There exists a map $$\mathscr{C}$$ assigning to each number $$x \in \mathbb{R}$$ an orbit $$T_x$$ such that:*
*(1) the orbit $$T_x$$ contains the point $$x$$;*
*(2) for any $$x, y \in \mathbb{R}$$, the orbits $$T_x$$ and $$T_y$$ either coincide or are disjoint.*

*Proof.* We start by considering the smallest element in $$\mathbb{R}$$ under the well-ordering (zero), together with the set of all $$n$$-element sequences of pairwise distinct real numbers beginning with zero. Choose the minimal element in this non-empty subset of $$\mathbb{R}^n$$ and use it to construct the orbit $$T_0$$.

Now consider the existence of a map $$\mathscr{C}^{(x)}$$ with properties (1) and (2) on the closed initial segment $$\mathscr{R}_x = \{t \in \mathbb{R} : t \preceq x\}$$. We add one more requirement — namely, that this map has the property:

*(3) for every $$y \in \mathscr{R}_x$$, the orbit $$T_y$$ either is one of the preceding orbits (i.e. coincides with $$T_z$$ for some $$z \prec y$$), or is generated by a sequence of $$n$$ numbers $$y_1 = y, y_2, \ldots, y_n$$ corresponding to the minimal point among all $$(y_1, \ldots, y_n) \in \mathbb{R}^n$$ that define an orbit with properties (1) and (2) on $$\mathscr{R}_y$$ (we call the corresponding orbit the minimal orbit of the point $$y$$).*

The existence of the maps $$\mathscr{C}^{(x)}$$ for all real $$x$$ will be proved by transfinite induction. The base case $$x = 0$$ is obvious (see the construction of $$T_0$$ above).

Suppose now that for some $$x \in \mathbb{R}$$ the map $$\mathscr{C}^{(x)}$$ does not exist, and consider the minimal number $$z$$ for which this holds. By the minimality of $$z$$, the map $$\mathscr{C}^{(y)}$$ exists for every $$y \prec z$$; the set of such $$y$$ is non-empty since $$0 \prec z$$.

For any pair of numbers $$x, y$$ such that $$x \prec y \prec z$$, the corresponding maps $$\mathscr{C}^{(x)}$$ and $$\mathscr{C}^{(y)}$$ coincide on $$\mathscr{R}_x \subset \mathscr{R}_y$$. Indeed, consider the minimal $$t \preceq x$$ for which

$$
\mathscr{C}^{(x)}(t) \neq \mathscr{C}^{(y)}(t).
$$

It is not equal to zero, and for all preceding numbers the two maps agree and therefore give the same collection of preceding orbits. If the point $$t$$ is covered by one of these orbits $$\sigma$$, then both orbits $$\mathscr{C}^{(x)}(t)$$ and $$\mathscr{C}^{(y)}(t)$$ must coincide with $$\sigma$$, so they are equal. If the point $$t$$ is not covered by any preceding orbit, then by property (3) the values of both $$\mathscr{C}^{(x)}(t)$$ and $$\mathscr{C}^{(y)}(t)$$ are uniquely determined by the collection of all preceding orbits, and hence must also coincide.

This means that by taking the union of all maps $$\mathscr{C}^{(y)}(t)$$ for $$y \prec z$$, we can well-define the map $$\mathscr{C}^{(z)}$$ for all points of the half-open interval $$\{y \prec z\}$$. It remains only to define the orbit $$T_z$$ so that all three properties (1), (2) and (3) continue to hold.

<figure class="thtt-fig">
  <svg viewBox="0 0 320 220" width="320" height="220" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Fig. 2: Illustration of disjoint orbits">
    <g transform="translate(160,110) rotate(-25)" fill="none" stroke="currentColor">
      <ellipse cx="0" cy="0" rx="135" ry="62" stroke-width="1.2"/>
      <ellipse cx="0" cy="0" rx="115" ry="52" stroke-width="1.1"/>
      <ellipse cx="0" cy="0" rx="95" ry="42" stroke-width="1.1"/>
      <ellipse cx="0" cy="0" rx="75" ry="33" stroke-width="1.1"/>
      <ellipse cx="0" cy="0" rx="56" ry="24" stroke-width="1.0"/>
      <circle cx="0" cy="0" r="38" fill="#1f2937" stroke="currentColor" stroke-width="1.5"/>
      <path d="M -36 -10 Q 0 -22 36 -10" stroke="#fff" stroke-width="3" fill="none"/>
      <path d="M -37 6 Q 0 -6 37 6" stroke="#fff" stroke-width="2.5" fill="none"/>
      <path d="M -32 20 Q 0 12 32 20" stroke="#fff" stroke-width="2" fill="none"/>
      <circle cx="-62" cy="18" r="3.5" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="88" cy="-16" r="3" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="28" cy="-39" r="3" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="-98" cy="24" r="2.8" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="110" cy="16" r="2.8" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
      <circle cx="-38" cy="48" r="3" fill="#fff" stroke="currentColor" stroke-width="1.2"/>
    </g>
    <text x="115" y="160" font-family="serif" font-style="italic" font-size="14" fill="currentColor">z</text>
  </svg>
  <figcaption>Fig. 2: Illustration of disjoint orbits and a point $$z$$ lying on an orbit (a ringed planet drawing in the original).</figcaption>
</figure>

If the point $$z$$ is already covered by one of the preceding orbits $$T_y$$, then of course we set $$T_z = T_y$$, obtaining the required map $$\mathscr{C}^{(z)}$$ and arriving at a contradiction.

Consider the set $$T^*$$ whose elements are all preceding orbits, i.e. $$T^* = \bigcup_{y \prec z} \{T_y\}$$.

Suppose the point $$z$$ is not covered by any of these orbits. It suffices to find at least one orbit containing it that is disjoint from every orbit in $$T^*$$. Then there exists a minimal orbit $$\sigma$$ of the point $$z$$ having the same properties, and setting $$T_z = \sigma$$ we construct the map $$\mathscr{C}^{(z)}$$, contradicting our assumption above.

Thus we have a collection of orbits $$T^*$$ whose cardinality does not exceed the cardinality of the segment $$\mathscr{R}_z$$ in the given ordering; consequently, it is strictly less than the cardinality of the continuum $$\mathfrak{c}$$. Since each orbit is finite or countable, the set $$\Omega$$ of all points on the real line covered by orbits from $$T^*$$ also has cardinality strictly less than $$\mathfrak{c}$$. Our assumption says that $$z \notin \Omega$$. Consider the set $$\mathscr{X}$$ of all $$(n-1)$$-element sequences $$x_1, x_2, \ldots, x_{n-1}$$ such that all these numbers are distinct from one another and from $$z$$. Each such sequence determines an orbit $$\sigma$$ containing $$x_0 = z$$. Note that $$\mathscr{X}$$ is the whole space $$\mathbb{R}^{n-1}$$ with finitely many hyperplanes removed.

Suppose the $$k$$-th term of the orbit $$\sigma$$ equals $$y$$, where $$y \in \Omega$$. The formula expressing the $$k$$-th term of the orbit in terms of its first $$n$$ terms (for $$k > n$$) is a linear combination of $$x_i$$ ($$i = 0, \ldots, n-1$$) with coefficients depending only on the index $$k$$, the number $$n$$, and the numbers $$(a_i)$$. More precisely, the sequence of these coefficients is simply the last row of the matrix $$A^{k-n}$$, where $$A$$ is the matrix transforming the vector $$(x_0, x_1, \ldots, x_{n-1})$$ into $$(x_1, x_2, \ldots, x_n)$$ with

$$
x_n = -\frac{1}{a_n}(a_{n-1} x_{n-1} + a_{n-2} x_{n-2} + \ldots + a_0 x_0).
$$

Thus,

$$
A = \begin{Vmatrix}
0 & 1 & 0 & \ldots & 0 \\
0 & 0 & 1 & \ldots & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \ldots & 1 \\
-\dfrac{a_0}{a_n} & -\dfrac{a_1}{a_n} & -\dfrac{a_2}{a_n} & \ldots & -\dfrac{a_{n-1}}{a_n}
\end{Vmatrix}.
$$

The determinant of $$A$$ equals $$(-1)^n a_0 / a_n$$, and is therefore non-zero. Let the last row of $$A^{k-n}$$ consist of the numbers $$\alpha_0, \ldots, \alpha_{n-1}$$. Then

$$
x_k = \alpha_0 x_0 + \alpha_1 x_1 + \ldots + \alpha_{n-1} x_{n-1} = \alpha_0 z + \alpha_1 x_1 + \ldots + \alpha_{n-1} x_{n-1}. \qquad \langle ** \rangle
$$

Since the numbers $$\alpha_i$$ cannot all be zero (otherwise the determinant of $$A^{k-n}$$ would be zero), the map $$\varphi_k \colon \mathbb{R}^{n-1} \to \mathbb{R}$$ defined by formula $$\langle ** \rangle$$ is a non-trivial linear function, and hence the preimage $$\varphi_k^{-1}(y)$$ is a hyperplane of dimension $$n - 2$$. Furthermore, the preimage $$\varphi_k^{-1}(\Omega)$$ is a union of fewer than $$\mathfrak{c}$$ hyperplanes. Clearly, a countable union of such sets — for $$k = n, n+1, n+2, \ldots$$ — cannot completely cover $$\mathscr{X}$$. Indeed, if such a cover existed, we could add a few more hyperplanes to it and obtain an extended family of hyperplanes covering all of $$\mathbb{R}^{n-1}$$ (see the description of $$\mathscr{X}$$ above). We leave it to the reader as a not-very-difficult exercise that $$\mathbb{R}^{n-1}$$ cannot be covered by fewer than $$\mathfrak{c}$$ hyperplanes of dimension $$n - 2$$. *Hint:* consider a hyperplane not parallel to any of the hyperplanes in the given collection.

Therefore, there exists a sequence $$x_1, x_2, \ldots, x_{n-1}$$ such that the orbit of $$x_0 = z$$ determined by it does not intersect $$\Omega$$, as required.

Thus the map $$\mathscr{C}^{(x)}$$ with properties (1), (2) and (3) exists for every segment $$\mathscr{R}_x$$. Moreover, as proved above, for any pair $$x \prec y$$ the corresponding maps $$\mathscr{C}^{(x)}$$ and $$\mathscr{C}^{(y)}$$ agree on $$\mathscr{R}_x \subset \mathscr{R}_y$$. Combining all these maps together, we obtain the desired map $$\mathscr{C}$$.

From the lemma it follows immediately that the collection of orbits $$T_x$$ is a partition of $$\mathbb{R}$$ into pairwise disjoint orbits, as required.

**(e)** Suppose this is false, and divide $$Q$$ by $$P$$ with remainder: $$Q(t) = P(t)R(t) + S(t)$$, where the degree of the remainder (a non-zero polynomial $$S$$) is strictly less than the degree of $$P$$. From part (b) it follows that the condition of this part — that the set of all functional roots of $$Q$$ contains the set of all functional roots of $$P$$ — also holds for $$S$$. In other words, if a function $$f$$ is a root of $$P$$, then it must also be a root of $$S$$. It remains to prove that this is impossible.

Indeed, let the degree of $$P$$ be $$n$$, and let

$$
S(x) = b_m x^m + \ldots + b_1 x + b_0.
$$

Since $$m < n$$, it is easy to choose a tuple of pairwise distinct numbers $$x_0 = 0, x_1, x_2, \ldots, x_{n-1}$$ such that

$$
b_m x_m + \ldots + b_1 x_1 + b_0 x_0 \neq 0. \qquad \langle *** \rangle
$$

Indeed, $$b_m \neq 0$$, so we can take completely arbitrary distinct numbers $$x_i$$ ($$i \neq m$$) and then choose $$x_m$$ (distinct from all the other $$x_i$$) so that expression $$\langle *** \rangle$$ is non-zero.

Now consider a well-ordering of $$\mathbb{R}^n$$ in which the point $$(x_0, \ldots, x_{n-1})$$ is the minimal element, and following the construction from part (d), build the corresponding function $$f$$ which is a root of $$P$$. Substituting zero into the function $$Q(f)$$ (more precisely, $$S(f)$$), we obtain

$$
b_m f^{(m)}(x_0) + \ldots + b_1 f(x_0) + b_0 x_0 \neq 0.
$$

Thus there exists a function $$f$$ that is a root of $$P$$ but not a root of $$S$$, as required.

There is a small additional subtlety here: the constant term of $$P$$ may vanish (i.e. $$P(t) \vdots t^k$$ for some $$k \geqslant 1$$), so the result of part (d) can be applied directly only to $$P(t)/t^k$$ rather than to $$P$$. To overcome this obstacle, prove that in this case the polynomial $$Q(t)$$ is also divisible by $$t^k$$. *(D. V. Fomin)*

*Solution No. 2.* This solution is shorter than the first, though no more elementary — it also uses the axiom of choice in addition to a rather "non-school" set of ideas from abstract algebra.

Consider any non-real root[^3] $$\zeta = a + bi$$ of the polynomial $$P(t)$$ and the $$2 \times 2$$ matrix $$M$$

$$
M = \begin{pmatrix} a & b \\ -b & a \end{pmatrix}.
$$

This matrix, viewed as a linear operator $$\varphi \colon \mathbb{R}^2 \to \mathbb{R}^2$$, is simply multiplication by the complex number $$\zeta$$ expressed in real coordinates. Therefore it satisfies the matrix equation

$$
a_n M^n + a_{n-1} M^{n-1} + \ldots + a_1 M + a_0 I = 0 \qquad \langle \# \rangle
$$

(where $$I$$ is the $$2 \times 2$$ identity matrix), which is equivalent to the equality

$$
a_n \varphi^{(n)}(z) + a_{n-1} \varphi^{(n-1)}(z) + \ldots + a_1 \varphi(z) + a_0 z = 0 \qquad \langle \#\# \rangle
$$

for every $$z \in \mathbb{R}^2$$.

Let $$\mathbb{F} = \mathbb{Q}(a_0, a_1, \ldots, a_n)$$ be the extension of the field of rational numbers $$\mathbb{Q}$$ generated by the real numbers $$(a_k)$$, i.e. the set of all real numbers representable in the form

$$
\frac{F(a_0, a_1, \ldots, a_n)}{G(a_0, a_1, \ldots, a_n)},
$$

where $$F, G$$ are arbitrary polynomials in $$n + 1$$ variables with rational coefficients ($$G \not\equiv 0$$). Note that the field $$\mathbb{F}$$ is countable.

Then $$\mathbb{R}^2$$, viewed as a vector space over $$\mathbb{F}$$, is isomorphic to the vector space $$\mathbb{R}$$ over the same field $$\mathbb{F}$$. This follows immediately from a fairly standard argument using a *Hamel basis* of a vector space (whose existence relies on the axiom of choice). If the cardinality of a Hamel basis of $$\mathbb{R}$$ over $$\mathbb{F}$$ is the cardinal $$\aleph$$, then the cardinality of a Hamel basis of $$\mathbb{R}^2$$ over $$\mathbb{F}$$ is $$2\aleph = \aleph$$ (since a Hamel basis of this vector space is, of course, infinite). Consequently, there exists a bijection between the two bases, yielding an isomorphism $$h \colon \mathbb{R}^2 \to \mathbb{R}$$ of these vector spaces over $$\mathbb{F}$$.

It remains only to transport the map $$\varphi$$ to $$\mathbb{R}$$, i.e. to consider $$f = h \circ \varphi \circ h^{-1} \colon \mathbb{R} \to \mathbb{R}$$. Since all three bijections on the right-hand side are linear over $$\mathbb{F}$$ ($$\varphi$$ is even linear over all of $$\mathbb{R}$$), the functional equation $$\langle \#\# \rangle$$ for $$\varphi$$ with coefficients in $$\mathbb{F}$$ "maps over" into the corresponding equation for $$f$$, i.e.

$$
a_n f^{(n)}(x) + a_{n-1} f^{(n-1)}(x) + \ldots + a_1 f(x) + a_0 x = 0,
$$

as required.

It is worth recalling here that $$f$$ is linear only over $$\mathbb{F}$$, not over the entire field $$\mathbb{R}$$. It is easy to see that this map is in fact non-linear over $$\mathbb{R}$$, and of course discontinuous.

To prove part (e) now, we use the notation of the first solution. Define $$\mathbb{F}$$ as the extension of $$\mathbb{Q}$$ generated by the numbers $$a_0, \ldots, a_n, b_0, \ldots, b_m$$. We now use the generalization of the construction in part (d) to $$\mathbb{R}^n$$ (instead of $$\mathbb{R}^2$$). It is almost identical to the above — for instance, $$\mathbb{R}^n$$ and $$\mathbb{R}$$ are likewise isomorphic as vector spaces over $$\mathbb{F}$$. Consider the matrix $$A$$ from the first solution. It is easy to see that it satisfies the matrix equation $$\langle \# \rangle$$, and it is quite obvious that if $$\vec{v}$$ is the first coordinate vector, then the set of $$n$$ vectors

$$
\vec{v}, A\vec{v}, A^2\vec{v}, \ldots, A^{n-1}\vec{v} \qquad \langle \#\#\# \rangle
$$

is linearly independent over $$\mathbb{R}$$.

The matrix $$A$$ gives a linear operator $$\varphi \colon \mathbb{R}^n \to \mathbb{R}^n$$ satisfying the functional equation $$\langle \#\# \rangle$$. Using the isomorphism $$h \colon \mathbb{R}^n \to \mathbb{R}$$ (over $$\mathbb{F}$$) mentioned above and transporting $$\varphi$$, we obtain a function $$f = h \circ \varphi \circ h^{-1} \colon \mathbb{R} \to \mathbb{R}$$ which is a linear operator over $$\mathbb{F}$$. It is also a functional root of $$P(t)$$, but cannot be a functional root of $$S(t)$$ of degree $$m < n$$, because the first $$m + 1 \leqslant n$$ vectors in the tuple $$\langle \#\#\# \rangle$$ are linearly independent over $$\mathbb{F}$$. *(I. Zakharevich)*

*Remark.* Undoubtedly the question arises: did the olympiad jury really expect the use of the axiom of choice and similarly non-trivial methods such as the well-ordering theorem and transfinite induction, or vector spaces over extensions of the rationals? Or did they have a simpler (and, more importantly, more elementary) solution to this problem? We have no answer to this question, just as we have no such "more elementary" solution, whose existence is open to well-founded doubt.

---

## Problem 2 [1987] ("Catch the Thief!")

<div class="textbook-statement" markdown="1">
**Problem 2. [1987] ("Catch the Thief!").** Guards are trying to catch the Thief of Baghdad who has broken into the Sultan's palace. To catch the thief, a guard must be in the same room with him. The palace consists of 1000 rooms connected by doors. The layout of the palace is such that one cannot go from a room to an adjacent room except through the (always unique) door connecting them.

(a) Prove that for any layout of the palace, 10 guards can devise a plan of action that guarantees catching the thief.

(b) Prove that 5 guards may fail to do so.

(c)\* Prove that 6 guards are certainly enough to catch the thief.

*(N. Yu. Netsvetaev)*
</div>

### Solution to Problem 2

**(a)** It is easy to see that in the palace there is always a room, henceforth called a *key room*, such that closing it divides the palace into isolated parts, each containing at most half of all the rooms. Place one guard in the key room and let the others search the resulting compartments, since the thief cannot run from one compartment to another. By induction, it is easy to prove that $$n$$ guards can always catch the thief in a palace of at most $$2^n$$ rooms.

**(b)** Consider the sequence $$(a_n)$$ defined by $$a_1 = 4$$, $$a_{n+1} = 3a_n + 1$$. We construct by induction a palace of $$a_n$$ rooms in which $$n$$ guards cannot catch the thief. For $$n = 1$$, a four-room palace in which one guard cannot catch the thief is shown in Fig. 3. Once a palace of $$a_n$$ rooms has been constructed, place three such palaces $$A, B, C$$ side by side and build a central room connecting to each of them. We prove that in such a palace of $$3a_n + 1$$ rooms, $$n + 1$$ guards cannot catch the thief. We may assume that initially the guards are in the central room and intend to follow some plan known to the thief. By assumption, the guards can catch the thief only by ending up together with him in one of the old palaces, say $$A$$. We may assume that the thief is initially not in $$A$$. Then at the first stage of the plan the guards fail to catch the thief. Next, the thief checks the plan and learns in which of the old palaces the guards intend to gather next. Suppose it is palace $$B$$. Then, before the guards leave palace $$A$$, the thief crosses over to palace $$C$$. After the guards gather in palace $$B$$, the thief again checks their plan to see which old palace they intend to search next, and again moves if necessary to a safe old palace for that stage of the search. And so on.

<figure class="thtt-fig">
  <svg viewBox="0 0 220 180" width="220" height="180" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Fig. 3: Four-room palace for n = 1">
    <g fill="none" stroke="currentColor" stroke-width="1.3">
      <circle cx="110" cy="40" r="24"/>
      <circle cx="62" cy="128" r="24"/>
      <circle cx="158" cy="128" r="24"/>
      <circle cx="110" cy="94" r="30" fill="#fff"/>
    </g>
    <g stroke="#fff" stroke-width="4.5" fill="none">
      <line x1="100" y1="64" x2="120" y2="64"/>
      <line x1="78" y1="108" x2="90" y2="122"/>
      <line x1="130" y1="122" x2="142" y2="108"/>
    </g>
    <g font-family="serif" font-style="italic" font-size="16" text-anchor="middle" dominant-baseline="middle" fill="currentColor">
      <text x="110" y="40">C</text>
      <text x="62" y="128">A</text>
      <text x="158" y="128">B</text>
    </g>
  </svg>
  <figcaption>Fig. 3: The four-room palace for $$n = 1$$ (central room connected to $$A, B, C$$).</figcaption>
</figure>

Thus, already in a palace of $$a_5 = 364$$ rooms, five guards cannot always catch the thief.

**(c)** We call a chain of adjacent rooms in the palace an *enfilade*. We prove that the palace contains an enfilade, henceforth called a *key enfilade*, which divides the palace into compartments each containing strictly fewer than one third of all rooms.

If the palace has a room $$X$$ such that among its corresponding compartments there are two containing at least one third of all rooms of the palace, we start with room $$X$$, declaring it our initial one-room enfilade. If no such room exists, we start with an arbitrary one-room enfilade.

Now consider the compartments corresponding to the initial enfilade. If one of them contains at least one third of all rooms (clearly there are at most two such compartments), we attach to the current enfilade the room adjacent to it from that compartment. The compartments of the new enfilade will be strictly smaller. Continuing to extend the enfilade in this way, we eventually turn it into a key enfilade $$R_1\text{–}R_2\text{–}\ldots\text{–}R_k$$ (see Fig. 4).

<figure class="thtt-fig">
  <svg viewBox="0 0 460 210" width="460" height="210" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Fig. 4: Key enfilade">
    <g fill="none" stroke="currentColor" stroke-width="1.1">
      <ellipse cx="115" cy="52" rx="52" ry="32"/>
      <ellipse cx="48" cy="112" rx="28" ry="20"/>
      <ellipse cx="95" cy="172" rx="40" ry="24"/>
      <ellipse cx="192" cy="172" rx="40" ry="24"/>
      <ellipse cx="215" cy="68" rx="30" ry="28"/>
    </g>
    <g stroke="currentColor" stroke-width="1">
      <line x1="108" y1="118" x2="112" y2="84"/>
      <line x1="108" y1="118" x2="76" y2="114"/>
      <line x1="108" y1="118" x2="100" y2="148"/>
      <line x1="196" y1="124" x2="210" y2="96"/>
      <line x1="196" y1="124" x2="194" y2="148"/>
      <line x1="274" y1="158" x2="262" y2="114"/>
      <line x1="274" y1="158" x2="305" y2="164"/>
      <line x1="274" y1="158" x2="255" y2="190"/>
      <line x1="274" y1="158" x2="294" y2="192"/>
      <line x1="312" y1="48" x2="286" y2="18"/>
      <line x1="312" y1="48" x2="275" y2="56"/>
      <line x1="312" y1="48" x2="320" y2="92"/>
      <line x1="382" y1="126" x2="344" y2="128"/>
      <line x1="382" y1="126" x2="376" y2="88"/>
      <line x1="382" y1="126" x2="360" y2="162"/>
      <line x1="406" y1="168" x2="432" y2="152"/>
      <line x1="406" y1="168" x2="380" y2="188"/>
      <line x1="406" y1="168" x2="418" y2="202"/>
    </g>
    <g stroke="currentColor" stroke-width="2.2" fill="none">
      <line x1="108" y1="118" x2="196" y2="124"/>
      <line x1="196" y1="124" x2="274" y2="158"/>
      <line x1="274" y1="158" x2="312" y2="48"/>
      <line x1="382" y1="126" x2="406" y2="168"/>
    </g>
    <line x1="312" y1="48" x2="382" y2="126" stroke="currentColor" stroke-width="1.6" stroke-dasharray="5,4"/>
    <g fill="currentColor">
      <circle cx="108" cy="118" r="2.6"/>
      <circle cx="196" cy="124" r="2.6"/>
      <circle cx="274" cy="158" r="2.6"/>
      <circle cx="312" cy="48" r="2.6"/>
      <circle cx="382" cy="126" r="2.6"/>
      <circle cx="406" cy="168" r="2.6"/>
    </g>
    <g font-family="serif" font-size="12.5" fill="currentColor">
      <text x="115" y="56" text-anchor="middle">Sector #1</text>
      <text x="48" y="116" text-anchor="middle">#2</text>
      <text x="95" y="176" text-anchor="middle">#3</text>
      <text x="192" y="176" text-anchor="middle">#4</text>
      <text x="215" y="72" text-anchor="middle">#5</text>
      <text x="95" y="133" font-style="italic">R₁</text>
      <text x="180" y="139" font-style="italic">R₂</text>
      <text x="255" y="172" font-style="italic">R₃</text>
      <text x="319" y="45" font-style="italic">R₄</text>
      <text x="390" y="122" font-style="italic">Rₖ₋₁</text>
      <text x="415" y="174" font-style="italic">Rₖ</text>
    </g>
  </svg>
  <figcaption>Fig. 4: The key enfilade $$R_1\text{–}R_2\text{–}\ldots\text{–}R_k$$ and its adjacent compartments.</figcaption>
</figure>

To catch the thief, place the first guard in the end room of the key enfilade while the others search the compartments corresponding to this enfilade that are adjacent to that room. Then the first guard moves to the next room of the key enfilade and the procedure repeats.

Therefore, if $$n$$ guards can find the thief in a palace of at most $$a_n$$ rooms, then $$n + 1$$ guards can find the thief in a palace of at most $$a_{n+1} = 3(a_n + 1)$$ rooms. One guard always finds the thief in a three-room palace, so $$a_1 = 3$$. It remains only to note that $$a_6 = 1092 > 1000$$. *(N. Yu. Netsvetaev)*

---

## Problem 3 [1987] ("Random Sequences")

<div class="textbook-statement" markdown="1">
**Problem 3. [1987][^4] ("Random Sequences").** We are given a collection $$U$$ of strictly increasing functions mapping $$\mathbb{N}$$ into $$\mathbb{N}$$. A sequence $$(a_n)$$ of zeros and ones is called *$$U$$-random* if for every function $$f \in U$$ the density of ones in the subsequence $$(a_{f(n)})$$ exists and equals $$1/2$$.

The density of ones in a sequence $$(x_n)$$ of zeros and ones is defined as the limit

$$
\lim_{n \to \infty} \frac{x_1 + x_2 + \ldots + x_n}{n}.
$$

(a) Prove that if $$U$$ is a finite set of functions, then there exists at least one $$U$$-random sequence.

(b) Construct a $$U$$-random sequence if $$U$$ is the set of all linear functions $$y = ax + b$$, where $$a$$ and $$b$$ are positive integers.

(c)\*\* Construct a $$U$$-random sequence if $$U$$ is the set of all polynomials with positive integer coefficients.

(d)\*\* Prove that if $$U$$ is a countable set of functions, then there exists at least one $$U$$-random sequence.

*(D. V. Fomin)*
</div>

### Solution to Problem 3

**(a)** Let us be given a finite collection of functions $$f_k \colon \mathbb{N} \to \mathbb{N}$$, $$k = 1, \ldots, m$$. Instead of each function $$f_k$$ we can consider the set $$U_k$$ of all its values on positive integers. Indeed, given an infinite subset $$A \subset \mathbb{N}$$, it corresponds uniquely to the strictly increasing function $$f \colon \mathbb{N} \to \mathbb{N}$$ whose image is $$A$$, defined by setting $$f(n)$$ equal to the $$n$$-th element of $$A$$ in increasing order. Similarly, a sequence $$(a_n)$$ of zeros and ones can be viewed as representing a subset of $$\mathbb{N}$$ — namely, the set of indices $$n$$ for which $$a_n = 1$$.

In this terminology, a subset $$A \subset \mathbb{N}$$ is $$U$$-random with respect to a collection $$U$$ of subsets of $$\mathbb{N}$$ if and only if

$$
\lim_{n \to \infty} \frac{|U_\alpha \cap A \cap \mathbb{N}_n|}{|U_\alpha \cap \mathbb{N}_n|} = \frac{1}{2}
$$

for every set $$U_\alpha \in U$$ (here $$\mathbb{N}_n$$ denotes the segment of positive integers from $$1$$ to $$n$$).

Now define $$2^m - 1$$ sets — namely, for every non-zero sequence of $$m$$ zeros and ones $$(\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m)$$, set

$$
\mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m} = U_1^{\varepsilon_1} \cap U_2^{\varepsilon_2} \cap \ldots \cap U_m^{\varepsilon_m},
$$

where $$X^\varepsilon$$ denotes $$X$$ itself when $$\varepsilon = 1$$, or its complement $$\overline{X}$$ when $$\varepsilon = 0$$.

Clearly, no two of the sets $$\mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m}$$ intersect, and their union coincides with the union of the sets $$U_k$$. Now define $$A \subset U_1 \cup U_2 \cup \ldots \cup U_m$$ as follows: if $$n \in \mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m}$$, then $$n$$ is included in $$A$$ if and only if $$n$$ has an odd index in $$\mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m}$$ (under the standard increasing ordering).

This means that in each of the $$2^m - 1$$ sets $$\mathscr{U}_{\varepsilon_1, \varepsilon_2, \ldots, \varepsilon_m}$$, our set $$A$$ covers "exactly" half of the elements. It follows immediately that $$A$$ satisfies the $$U$$-randomness property. *(D. V. Fomin)*

**(b)** In our "language" treating all these functions and sequences as subsets of $$\mathbb{N}$$, this means that $$U$$ is the collection of all non-constant arithmetic progressions of positive integers.

Define the sequence $$(a_n)$$ as follows. The first twelve terms of $$(a_n)$$ are $$0, 1, 0, 1, \ldots, 0, 1$$. Next, the segment of $$(a_n)$$ consisting of terms with indices from $$13 = 2 \cdot 3! + 1$$ to $$48 = 2 \cdot 4!$$ is defined as nine pairs of alternating blocks of two zeros and two ones, i.e. $$0, 0, 1, 1, 0, 0, 1, 1, \ldots$$ Then from $$49 = 2 \cdot 4! + 1$$ to $$240 = 2 \cdot 5!$$ come sixteen pairs of alternating blocks of six zeros and six ones ($$6 = 3!$$), and so on. In other words, the $$k$$-th segment of $$(a_n)$$ consists of the terms with indices from $$2 \cdot k! + 1$$ to $$2 \cdot (k+1)!$$ and consists of $$k^2$$ pairs of alternating blocks of $$(k-1)!$$ zeros and $$(k-1)!$$ ones.

Checking that the sequence $$(a_n)$$ defined this way is $$U$$-random — i.e. for every non-constant arithmetic progression of positive integers $$(d_k)$$, the density of ones in $$a_{d_k}$$ equals $$1/2$$ — is left to persistent readers.

*Hint.* First, we may assume that the arithmetic progression $$D = (d_k)$$ with common difference $$s$$ starts right from the beginning, i.e. its first term does not exceed $$s$$. This does not affect the existence or value of the corresponding limit. Second, for every $$k$$ starting from $$s + 1$$, consider the $$k$$-th segment of $$(a_n)$$ defined above and denote it by $$J_k$$. Clearly, the number of zeros among the terms of $$J_k$$ with indices in $$D$$ coincides with the number of ones among the terms of $$J_k$$ with indices in $$D$$, since both numbers equal $$\frac{\vert J_k\vert}{2s}$$ (the original prints $$\vert J_k\vert/s$$ — *Translator's note*).

*Exercise.* Define $$(a_n)$$ as the increasing sequence consisting of all positive integers with odd binary weight (the binary weight of a positive integer is the number of non-zero digits in its binary representation). Is it $$U$$-random? *(D. V. Fomin)*

**(c)** Consider the sequence $$d_k = \left[e^{\sqrt{k}}\right]$$. It possesses the following two properties:

$$
\lim_{k \to \infty} \frac{d_k}{d_1 + d_2 + \ldots + d_k} = 0 \qquad \text{and} \qquad \lim_{k \to \infty} \frac{P(k)}{d_k} = 0 \qquad (*)
$$

for every polynomial $$P$$ with real coefficients.

Now define a sequence $$(a_n)$$ of zeros and ones by the following rule: first come $$d_1$$ ones, then $$d_2$$ zeros, then $$d_3$$ ones, $$d_4$$ zeros, and so on.

Fix a non-constant polynomial $$P(x)$$ with positive integer coefficients (it suffices that $$P$$ has a positive leading coefficient). We prove that the density of ones in $$(a_{P(n)})$$ equals $$1/2$$.

Let $$m_k$$ be the number of values of $$P$$ (at positive integers) lying in the interval $$(s_{k-1};\, s_k]$$, where $$s_k = d_1 + d_2 + \ldots + d_k$$ (with $$s_0 = 0$$).

**Lemma.** *The sequence of non-negative numbers $$(m_k)$$ possesses both properties $$(*)$$, and is also "almost non-decreasing" in the sense that the sequence $$m_{k+1} - m_k$$ is bounded below by some constant $$\sigma$$ depending only on the polynomial $$P$$.*

*Proof.* A careful proof of this technical lemma is left to diligent readers.

It is easy to see that it now suffices to prove that both averages

$$
\alpha_k = \frac{m_1 + m_3 + m_5 + \ldots + m_{2k-1}}{m_1 + m_2 + m_3 + \ldots + m_{2k-1}} \qquad \text{and} \qquad \beta_k = \frac{m_1 + m_3 + m_5 + \ldots + m_{2k-1}}{m_1 + m_2 + m_3 + \ldots + m_{2k}}
$$

tend to $$1/2$$ as $$k \to \infty$$. Since $$(m_i)$$ is almost non-decreasing, we obtain

$$
2(m_1 + m_3 + m_5 + \ldots + m_{2k-1}) \geqslant m_1 + m_2 + \ldots + m_{2k} - k\sigma.
$$

Dividing this inequality by $$m_1 + m_2 + m_3 + \ldots + m_{2k-1}$$, we obtain that $$(\alpha_k)$$ has limit inferior at least $$1/2$$. Similarly, one can show that $$(\beta_k)$$ has limit superior at most $$1/2$$. It remains only to prove that the difference of these two averages tends to zero. Since the difference of their reciprocals equals $$m_{2k} / (m_1 + m_3 + \ldots + m_{2k-1})$$, properties $$(*)$$ and the fact that $$(m_k)$$ is almost non-decreasing immediately imply that this difference tends to zero. All numbers $$\alpha_k$$ and $$\beta_k$$ are at most $$1$$, so the same holds for the difference of the expressions themselves. *(M. P. Ivanov)*

**(d)** We start with a pair of useful definitions.

Define the density of a finite set $$B \subset \mathbb{N}$$ in a finite set $$A \subset \mathbb{N}$$ as the quotient $$\vert B \cap A\vert / \vert A\vert$$.

Now define the *asymptotic density* of $$B \subset \mathbb{N}$$ in $$A \subset \mathbb{N}$$ as the limit of the density of $$B \cap \mathbb{N}_n$$ in $$A \cap \mathbb{N}_n$$:

$$
\lim_{n \to \infty} \frac{|B \cap A \cap \mathbb{N}_n|}{|A \cap \mathbb{N}_n|},
$$

if it exists. Clearly, for finite sets the asymptotic density coincides with the "ordinary" density.

This allows us to reformulate our problem as follows (perhaps it should have been stated this way from the very beginning).

*Given a countable collection $$\{A_k\}$$ of infinite subsets of $$\mathbb{N}$$, prove that there exists a subset $$B \subset \mathbb{N}$$ whose asymptotic density in each $$A_k$$ is defined and equals $$1/2$$.*

Now use induction on $$n$$ to prove that there exists a sequence of infinite sets $$B_n \subset \mathbb{N}$$ and a strictly increasing sequence of numbers $$M_n$$ satisfying the following condition:

$$\langle * \rangle$$ *The density of $$B_n \cap \mathbb{N}_m$$ in all the sets $$A_1 \cap \mathbb{N}_m, A_2 \cap \mathbb{N}_m, \ldots, A_n \cap \mathbb{N}_m$$ lies in the interval $$\mathscr{E}_n$$ for all $$m \geqslant M_n$$. Here $$\mathscr{E}_n$$ denotes the $$1/n$$-neighborhood of $$1/2$$, i.e. the interval $$(1/2 - 1/n;\, 1/2 + 1/n)$$.*

*Base case.* Define $$B_1$$ as $$A_1$$, and set $$M_1 = 1$$.

Suppose property $$\langle * \rangle$$ holds for some $$n$$. Define $$B_{n+1}$$ such that:

(a) inside the interval $$I_{M_n}$$, the set $$B_{n+1}$$ coincides with $$B_n$$;

(b) the asymptotic density of $$B_{n+1}$$ in $$A_1, A_2, \ldots, A_{n+1}$$ equals $$1/2$$.

The existence of such a set is a direct consequence of (a), given that the asymptotic density of an infinite set $$B$$ in an infinite set $$A$$ does not change under modification of either set by any finite subset of $$\mathbb{N}$$[^5].

By the definition of asymptotic density, we can choose $$M_{n+1}$$ large enough so that $$B_{n+1} \cap \mathbb{N}_m$$ has density in $$\mathscr{E}_{n+1}$$ in all the sets $$A_1 \cap \mathbb{N}_m, A_2 \cap \mathbb{N}_m, \ldots, A_{n+1} \cap \mathbb{N}_m$$ for all $$m \geqslant M_{n+1}$$.

Thus property $$\langle * \rangle$$ is verified for $$n + 1$$, completing the inductive step.

Finally, define $$B$$ by the formula

$$
B = \bigcup_{n=1}^{\infty} B_n \cap (\mathbb{N}_{M_{n+1}} \setminus \mathbb{N}_{M_n}),
$$

from which it follows in particular that on the interval of positive integers from $$M_n + 1$$ to $$M_{n+1}$$, the set $$B$$ coincides with $$B_n$$.

It is now straightforward to verify (requiring careful yet completely standard technique) that the constructed set $$B$$ has asymptotic density $$1/2$$ in each of the sets $$A_n$$. *(E. V. Abakumov)*

---

## Problem 4 [1987] ("Reconstructing a Set of Numbers")

<div class="textbook-statement" markdown="1">
**Problem 4. [1987] ("Reconstructing a Set of Numbers").** Someone chose $$n$$ numbers, wrote all their pairwise sums on $$n(n-1)/2$$ cards, and shuffled the resulting deck. Can the original set of numbers be uniquely reconstructed from this deck of cards?

(a) $$n = 3, 4$$.

(b) Prove that in general this is impossible if $$n$$ is a power of two.

(c)\* Prove that this can always be done if $$n$$ is not a power of two.

(d)\*\* Can the original set[^6] be reconstructed from the set of all $$n(n-1)(n-2)/6$$ sums of three distinct numbers?

(e)$$\oplus$$ Can the original set be reconstructed from the set of all $$\binom{n}{k}$$ sums of $$k$$ distinct numbers?

*(L. Moser, D. V. Fomin)*
</div>

### Solution to Problem 4

**(a)** The answer is affirmative for $$n = 3$$ and negative for $$n = 4$$.

Indeed, if we add all pairwise sums in a set of three numbers, we obtain twice the sum of all three numbers of the set. Dividing the result by two and subtracting each pairwise sum yields the original set of numbers.

As for four numbers, the counterexample is quite simple. First consider two sets $$A$$ and $$B$$ of two numbers with equal sums. For instance, $$A = \{1, 2\}$$, $$B = \{0, 3\}$$. Now consider the sets $$C = A \cup (B + 4)$$ and $$D = (A + 4) \cup B$$, i.e.[^7]

$$
C = \{1, 2, 4, 7\} \qquad \text{and} \qquad D = \{0, 3, 5, 6\}.
$$

It is easy to verify that the sets of pairwise sums for $$C$$ and $$D$$ coincide. *(L. Moser, J. Selfridge, E. Straus)*

**(b)** From the counterexample construction in part (a), it is immediately clear how to construct a counterexample by induction for an arbitrary $$n = 2^k$$. By the inductive hypothesis, there exist two distinct sets $$A$$ and $$B$$, each of $$2^k$$ numbers, whose sets of pairwise sums coincide. Now take a sufficiently large number $$s$$ and build the sets $$C = A \cup (B + s)$$ and $$D = (A + s) \cup B$$. Each consists of $$2^{k+1}$$ numbers, and it is easy to see that the sets of pairwise sums for $$C$$ and $$D$$ also coincide. *(L. Moser, J. Selfridge, E. Straus)*

**(c)** This part is not so simple, and its solution is not very elementary. The main idea is to use **symmetric polynomials** (the reader can read about them in [2]).

To prove that two sets of numbers $$A = \{a_i\}$$ and $$B = \{b_i\}$$ ($$i = 1, 2, \ldots, n$$) coincide (up to permutation of their elements), it is necessary and sufficient to prove that the polynomials coincide:

$$
P_A(x) = \prod_{i=1}^{n} (x - a_i) \qquad \text{and} \qquad P_B(x) = \prod_{i=1}^{n} (x - b_i).
$$

It is well known that the coefficients of the polynomial

$$
P(x) = \prod_{i=1}^{n} (x - a_i)
$$

are the *elementary symmetric polynomials* in its roots $$a_i$$; specifically, the coefficient of $$x^{n-k}$$ equals

$$
\sigma_k(a_1, a_2, \ldots, a_n) = \sum_{1 \leqslant i_1 < i_2 < \ldots < i_k \leqslant n} a_{i_1} a_{i_2} \cdots a_{i_k}
$$

taken with the sign $$(-1)^k$$.

If we prove that the values of the polynomials $$\sigma_k$$ for the set $$A = \{a_i\}$$ are uniquely determined by the values of the analogous symmetric polynomials evaluated on the set of all pairwise sums $$A^{(2)} = \{a_i + a_j\}$$, then the desired result follows. The problem, however, is that computing $$\sigma_k(a_1 + a_2, \ldots, a_i + a_j, \ldots, a_{n-1} + a_n)$$ is not so easy.

Another idea comes to our rescue here. There are not-too-complicated formulas (*Newton's identities*) that express the power-sum symmetric polynomials

$$
p_k(x_1, x_2, \ldots, x_n) = \sum_{i=1}^{n} x_i^k
$$

in terms of the elementary symmetric polynomials; there are analogous formulas for the inverse transformation as well. Therefore, instead of computing $$\sigma_k$$, we will compute power sums. Our task now is to prove that when $$n$$ is not a power of two, for any set $$A = \{a_i\}$$ of $$n$$ numbers, the values $$p_k(A)$$ are uniquely determined by the values $$p_k(A^{(2)})$$ for $$1 \leqslant k \leqslant n$$.

We proceed by induction on $$k$$. For $$k = 1$$, it is clear that

$$
p_1(A^{(2)}) = (n - 1) p_1(A),
$$

and therefore

$$
p_1(A) = \frac{p_1(A^{(2)})}{n - 1}.
$$

For the inductive step, observe that

$$
\begin{aligned}
p_k(A^{(2)}) &= \sum_{i < j} (a_i + a_j)^k = \frac{1}{2} \sum_{i \neq j} (a_i + a_j)^k = \frac{1}{2} \sum_{i \neq j} \sum_{r=0}^{k} \binom{k}{r} a_i^r a_j^{k-r} = \\
&= \frac{1}{2} \sum_{r=0}^{k} \binom{k}{r} \sum_{i \neq j} a_i^r a_j^{k-r} = \frac{1}{2} \sum_{r=0}^{k} \binom{k}{r} \bigl[p_r(A) p_{k-r}(A) - p_k(A)\bigr] = \\
&= \left[\frac{1}{2} \sum_{r=1}^{k-1} \binom{k}{r} p_r(A) p_{k-r}(A)\right] + (n - 2^{k-1}) p_k(A)
\end{aligned}
$$

(using $$p_0(A) = n$$; note that the original prints $$p_k(A) p_{k-r}(A)$$ instead of $$p_r(A) p_{k-r}(A)$$ in the last line — *Translator's note*). By the inductive hypothesis, the values $$p_r(A)$$ for $$r < k$$ are already uniquely determined by the values $$p_r(A^{(2)})$$. Since $$n$$ is not a power of two, the coefficient $$(n - 2^{k-1})$$ of $$p_k(A)$$ in the formula for $$p_k(A^{(2)})$$ is non-zero. Therefore $$p_k(A)$$ is also uniquely determined by the values $$p_r(A^{(2)})$$ for $$r \leqslant k$$, completing the inductive step. *(L. Moser, J. Selfridge, E. Straus)*

**(d)** First, it is obvious that for $$n = 3$$ there is only a single triple sum, and of course the entire set cannot be determined from it. From now on assume $$n > 3$$.

We use the same approach with symmetric polynomials as in part (c). As a result of long (and, honestly speaking, not very interesting) computations, we obtain that a set of $$n$$ numbers can always be reconstructed from its triple sums provided that for no positive integer $$k \leqslant n$$ does the equality

$$
n^2 - (2^k + 1)n + 2 \cdot 3^{k-1} = 0
$$

hold. Further, one can prove that the polynomials

$$
f_k(x) = x^2 - (2^k + 1)x + 2 \cdot 3^{k-1}
$$

have positive integer roots strictly greater than both $$3$$ and $$k$$ only for $$k = 3, 5$$ and $$9$$. The values of these roots are $$6, 27$$ and $$486$$, respectively, and therefore for all other values of $$n$$ the answer is affirmative. A counterexample for $$n = 6$$ is easy, and we leave it as a useful exercise for the reader. Finding counterexamples for $$n = 27$$ and $$n = 486$$ without a computer is very hard, yet still possible. For $$n = 27$$ one should take the set[^8] $$C = \{0^1, 1^{16}, 2^{10}\}$$ and the set symmetric to it (with respect to its center of mass $$a = 36/27$$), $$D = 2a - C$$. And for $$n = 486$$ the set[^9] $$C = \{0^{22}, 1^{176}, 2^{231}, 3^{56}, 4^1\}$$ and its symmetric counterpart $$D = 2a - C$$ with $$a = 5/3$$ work. *(D. V. Fomin)*

**(e)** This part remains an unsolved (and apparently extraordinarily difficult) problem. A brief survey of its history together with a list of the results obtained so far can be read in [3].

---

## Problem 5 [1987] ("Red and Black")

<div class="textbook-statement" markdown="1">
**Problem 5. [1987][^10] ("Red and Black").** Given $$a$$ points in general position in the plane, $$a = 3n + 1$$, prove that they can be colored grey and black so that upon removing any $$n - 1$$ points of the set, the convex hulls of the remaining grey points and the remaining black points still intersect.

(a) Prove this statement for $$n = 1, 2$$.

(b) Prove that for $$n = 2$$ the number $$a$$ in the statement cannot be replaced by $$3n$$.

(c)\*\* Prove the statement of the problem for arbitrary $$n$$.

(d)\*\* Is it true that for every $$n$$ the number $$a$$ in the statement cannot be replaced by $$3n$$? Try to give some lower bound for $$a$$.

*(G. Ya. Perelman)*
</div>

### Solution to Problem 5[^11]

**(a)** For $$n = 1$$ this statement is completely simple, and we leave it to the reader as a useful exercise.

For $$n = 2$$ we have 7 points — we must color them grey and black so that when any single point is removed, the convex hulls of the remaining grey and black points have a non-empty intersection.

Here one must patiently check several cases according to the number of vertices $$m$$ of the convex hull of the given set. The simplest cases are $$m \geqslant 6$$ and $$m = 3$$. If the set contains six points at the vertices of a convex hexagon, color them alternately grey and black. If the convex hull is a triangle, color all three of its vertices grey. If the four interior points form a convex quadrilateral, color its vertices alternately grey and black; if instead they form another triangle with the seventh point inside it, color the three vertices of that triangle black and the interior point (No. 7) grey.

The cases $$m = 4$$ and $$m = 5$$ are somewhat less trivial, but again come down to a direct case check of the positions of the remaining points relative to the vertices of the convex hull. We leave this case check to our fearless readers.

**(b)** Prove that the set consisting of the vertices of a regular pentagon and its center cannot be colored in two colors in the required way.

**(c)** We reformulate our fact as follows.

*For any positive integer $$n$$ and any set $$X$$ of $$3n + 1$$ points in general position in the plane, there exists a coloring of these points in grey and black such that one must remove at least $$n$$ points from $$X$$ in order to make the convex hull of the grey points disjoint from the convex hull of the black points (we call such a removal procedure a reduction of the set $$X$$).*

We prove this by induction on $$n$$. The base cases ($$n = 1$$ and $$n = 2$$) have already been proved. It remains to perform the inductive step, whose proof follows roughly the same ideas as part (a).

Let $$m$$ be the number of vertices of the convex hull $$P$$ of our given set $$X$$ of $$3n + 1$$ points.

*Case 1.* Let $$m \geqslant 6$$.

Then our set contains six points lying at the vertices of a convex hexagon $$P$$. By the inductive hypothesis, the remaining $$3n - 5$$ points can be colored so that their reduction requires at least $$n - 2$$ points. As for the six vertices of $$P$$, we color them alternately in the two colors (see Fig. 5). Clearly, at least two of these six vertices must be removed. In total, one must remove at least $$(n - 2) + 2 = n$$ points.

<figure class="thtt-fig">
  <svg viewBox="0 0 220 190" width="220" height="190" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Fig. 5: Convex hexagon with alternating coloring">
    <g fill="none" stroke="currentColor" stroke-width="1.1" stroke-dasharray="4,3">
      <polygon points="82,22 188,118 92,160"/>
      <polygon points="172,28 156,162 46,98"/>
    </g>
    <g fill="currentColor">
      <circle cx="82" cy="22" r="3.6"/>
      <circle cx="188" cy="118" r="3.6"/>
      <circle cx="92" cy="160" r="3.6"/>
    </g>
    <g fill="#fff" stroke="currentColor" stroke-width="1.3">
      <circle cx="172" cy="28" r="3.6"/>
      <circle cx="156" cy="162" r="3.6"/>
      <circle cx="46" cy="98" r="3.6"/>
    </g>
  </svg>
  <figcaption>Fig. 5: Six vertices of a convex hexagon colored alternately black and grey.</figcaption>
</figure>

*Case 2.* Let $$m = 3$$.

Thus we have a triangle $$P$$ inside which lie all the remaining $$3n - 2$$ points of $$X$$. By the inductive hypothesis, these points can be colored in two colors so that any reduction requires removing at least $$n - 1$$ of them. Some color, say grey, appears on at least $$(3n - 2)/2$$ of these points — and then we color all three vertices of triangle $$P$$ black. If none of these three vertices is removed, then obviously we must remove all grey points, of which there are at least

$$
\frac{3n - 2}{2} = \frac{3n}{2} - 1 \geqslant n \qquad \text{for } n \geqslant 2.
$$

It remains to consider the case when at least one vertex of $$P$$ is removed. Recall that by the inductive hypothesis we must remove at least $$n - 1$$ points from the remaining $$3n - 2$$ points. Thus again we must remove at least $$n$$ points.

*Case 3.* Let $$m = 4$$.

Let $$P = ABCD$$. The diagonals $$AC$$ and $$BD$$, intersecting at $$O$$, divide the quadrilateral $$P$$ into four triangles. Suppose there are two points $$R$$ and $$S$$ from $$X$$ lying in diagonally opposite triangles (see Fig. 6).

<figure class="thtt-fig">
  <svg viewBox="0 0 420 200" width="420" height="200" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Fig. 6: Quadrilateral ABCD in Case 3">
    <g transform="translate(0,0)">
      <g fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3">
        <polygon points="50,175 130,165 170,30 40,70"/>
        <line x1="50" y1="175" x2="170" y2="30"/>
        <line x1="40" y1="70" x2="130" y2="165"/>
      </g>
      <g fill="#fff" stroke="currentColor" stroke-width="1.2">
        <circle cx="50" cy="175" r="3.2"/>
        <circle cx="130" cy="165" r="3.2"/>
        <circle cx="170" cy="30" r="3.2"/>
        <circle cx="40" cy="70" r="3.2"/>
      </g>
      <g fill="currentColor">
        <circle cx="88" cy="158" r="3"/>
        <circle cx="110" cy="80" r="3"/>
      </g>
      <g font-family="serif" font-style="italic" font-size="14" fill="currentColor">
        <text x="38" y="185">A</text>
        <text x="135" y="176">B</text>
        <text x="174" y="26">C</text>
        <text x="24" y="72">D</text>
        <text x="94" y="156">R</text>
        <text x="116" y="78">S</text>
      </g>
    </g>
    <g transform="translate(215,0)">
      <g fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3">
        <polygon points="50,175 130,165 170,30 40,70"/>
        <line x1="50" y1="175" x2="170" y2="30"/>
        <line x1="40" y1="70" x2="130" y2="165"/>
      </g>
      <path d="M 48 64 C 72 42, 128 48, 146 95 C 162 136, 152 178, 126 184 C 98 188, 60 156, 46 122 C 36 96, 36 74, 48 64 Z" fill="none" stroke="currentColor" stroke-width="1.1"/>
      <g fill="currentColor">
        <circle cx="50" cy="175" r="3.2"/>
        <circle cx="170" cy="30" r="3.2"/>
        <circle cx="40" cy="70" r="3.2"/>
      </g>
      <g fill="#ccc" stroke="currentColor" stroke-width="1">
        <circle cx="130" cy="165" r="3.2"/>
        <circle cx="64" cy="82" r="2.8"/>
        <circle cx="88" cy="76" r="2.8"/>
        <circle cx="106" cy="76" r="2.8"/>
        <circle cx="92" cy="112" r="2.8"/>
        <circle cx="72" cy="134" r="2.8"/>
      </g>
      <g font-family="serif" font-style="italic" font-size="14" fill="currentColor">
        <text x="38" y="185">A</text>
        <text x="135" y="159">B</text>
        <text x="174" y="26">C</text>
        <text x="24" y="72">D</text>
        <text x="160" y="140">Y</text>
      </g>
    </g>
  </svg>
  <figcaption>Fig. 6: Two situations in Case 3 ($$m = 4$$): left — $$R, S$$ in opposite triangles; right — no points inside $$\triangle ABC$$.</figcaption>
</figure>

This gives six points, which we color as follows: $$A, B, C$$ and $$D$$ grey, and $$R, S$$ black. The remaining $$3n - 5$$ points can, by the inductive hypothesis, be colored in two colors so that any reduction removes at least $$n - 2$$ points. Clearly, at least two points must be removed from $$\{A, B, C, D, R, S\}$$. In total we get $$(n - 2) + 2 = n$$ removed points, as required.

Consequently, we may assume that in each pair of triangles $$(\triangle OAB, \triangle OCD)$$ and $$(\triangle OBC, \triangle ODA)$$, one triangle does not intersect $$X$$. Hence one of the diagonals $$AC$$ or $$BD$$ cuts off from $$P$$ a triangle containing no points of $$X$$ — without loss of generality, assume there are none inside $$\triangle ABC$$.

Then all the remaining points ($$3n - 3$$ in number) lie inside triangle $$ACD$$. Now consider the set of $$3n - 2$$ points $$Y = X \setminus \{A, C, D\}$$. By the inductive hypothesis, it can be colored in two colors so that any reduction of $$Y$$ must remove at least $$n - 1$$ points. Consider the majority color among the points of $$Y \setminus \{B\}$$ (say, black) and color all three points $$A, C$$ and $$D$$ the other color (respectively, grey). If we remove at least one of these three points, we must remove at least $$n$$ points in total. If we remove none of them, then we are certainly forced to remove all black points inside triangle $$ACD$$, whose number is at least

$$
\frac{3n - 3}{2} \geqslant n \qquad \text{for } n \geqslant 3.
$$

This completes the proof of Case 3.

*Case 4.* Let $$m = 5$$.

Let $$P = ABCDE$$. If for some quadrilateral with vertices among these five points the situation described in the first paragraph of Case 3 occurs, then the inductive step is proved exactly as above. Hence every such quadrilateral has a diagonal that cuts off a triangle containing no points of $$X$$ in its interior (see Fig. 7).

<figure class="thtt-fig">
  <svg viewBox="0 0 240 200" width="240" height="200" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Fig. 7: Convex pentagon ABCDE in Case 4">
    <g fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3">
      <polygon points="60,174 152,168 186,90 168,26 44,82"/>
      <line x1="60" y1="174" x2="168" y2="26"/>
      <line x1="152" y1="168" x2="168" y2="26"/>
    </g>
    <path d="M 32 76 C 48 44, 118 46, 174 60 C 216 70, 222 104, 198 118 C 166 134, 118 168, 86 164 C 54 160, 20 104, 32 76 Z" fill="none" stroke="currentColor" stroke-width="1.1"/>
    <g fill="currentColor">
      <circle cx="60" cy="174" r="3.2"/>
      <circle cx="152" cy="168" r="3.2"/>
      <circle cx="168" cy="26" r="3.2"/>
    </g>
    <g fill="#ccc" stroke="currentColor" stroke-width="1">
      <circle cx="44" cy="82" r="3.2"/>
      <circle cx="186" cy="90" r="3.2"/>
      <circle cx="138" cy="76" r="2.7"/>
      <circle cx="144" cy="100" r="2.7"/>
      <circle cx="132" cy="126" r="2.7"/>
      <circle cx="104" cy="150" r="2.7"/>
      <circle cx="92" cy="150" r="2.7"/>
    </g>
    <g font-family="serif" font-style="italic" font-size="14" fill="currentColor">
      <text x="48" y="188">A</text>
      <text x="156" y="180">B</text>
      <text x="193" y="92">C</text>
      <text x="171" y="20">D</text>
      <text x="29" y="79">E</text>
      <text x="92" y="47">Z</text>
    </g>
  </svg>
  <figcaption>Fig. 7: Convex pentagon $$ABCDE$$ and the set $$Z = X \setminus \{A, B, D\}$$ in Case 4.</figcaption>
</figure>

Checking a few cases, it is easy to verify that this is possible only if all points of $$Y = X \setminus \{A, B, C, D, E\}$$ lie inside a single triangle with vertices among the vertices of $$P$$. Without loss of generality, assume this is triangle $$ABD$$. Now consider the set $$Z = X \setminus \{A, B, D\}$$, which has $$3n - 2$$ points, and by the inductive hypothesis color it in two colors so that any reduction of $$Z$$ requires removing at least $$n - 1$$ points. Suppose in this coloring the majority of points of $$Y$$ are grey. Then we color $$A, B$$ and $$D$$ black. Again, it suffices to check the case where some reduction removes none of $$A, B, D$$ (otherwise we certainly get at least $$(n - 1) + 1 = n$$ removed points). Then all grey points in $$Y$$ must be removed, which means removing at least $$(3n - 4)/2$$ points. It remains only to observe that for $$n \geqslant 3$$ we have

$$
\left\lceil \frac{3n - 4}{2} \right\rceil \geqslant n,
$$

as required.

**(d)** No, it is not true — for sufficiently large $$n$$ the coefficient $$3$$ can be reduced. An important role here is played by the

**Erdős–Szekeres Theorem.** *For any positive integer $$n$$, there exists a positive integer $$F_n$$ such that among any $$F_n$$ points in general position in the plane, there are $$n$$ points lying at the vertices of a convex $$n$$-gon.*

The proof of this famous theorem (also called the generalized *Happy Ending problem*) rests on two facts. One is the combinatorial Ramsey's theorem already mentioned, and the other is a simple lemma of convex geometry stating that if every four points in a set of $$n$$ points in general position form a convex quadrilateral, then those $$n$$ points form a convex $$n$$-gon.

*Remark.* There is also Erdős's still unproved conjecture that the minimal value of $$F_n$$ equals $$2^{n-2} + 1$$. It has been proved for $$n \leqslant 6$$. The inequality $$F_n \geqslant 2^{n-2} + 1$$ has also been proved.

Now fix some positive integer $$k > 1$$. Then the following lemma holds.

**Lemma.** *Any planar set of $$N \geqslant \frac{2k}{k-1} n + F_{2k} + 3$$ points in general position in the plane can be colored grey and black so that upon removing any $$n$$ points, the convex hulls of the remaining grey points and the remaining black points intersect.*

*Proof.* We prove this by induction on $$n$$. Indeed, for all $$n \leqslant F_{2k}$$, the fact follows from part (c), since

$$
N \geqslant 2n + 1 + F_{2k} + 3 \geqslant 3n + 4.
$$

This establishes the required base case. If instead $$n > F_{2k}$$, then by the Erdős–Szekeres theorem our set certainly contains $$2k$$ points lying at the vertices of a convex $$2k$$-gon $$P$$. Color these points alternately grey and black. It is easy to see that at least $$k - 1$$ vertices of $$P$$ must be removed for the convex hulls of the remaining grey and remaining black vertices of $$P$$ to be disjoint. It remains to apply the inductive hypothesis to the set of all points that are not vertices of $$P$$, completing the inductive step.

Since for sufficiently large $$k$$ the coefficient $$2k/(k - 1)$$ can be made arbitrarily close to $$2$$, this yields the following:

**Reduction Theorem.** *For any $$\varepsilon > 0$$, there exists a positive integer $$N_\varepsilon$$ such that for every positive integer $$n$$, any set of $$(2 + \varepsilon)n + N_\varepsilon$$ points in general position in the plane can be colored grey and black so that upon removing any $$n$$ points, the convex hulls of the remaining grey points and the remaining black points intersect.*

Thus, the coefficient of $$n$$ in the linear bound on the number of points can be arbitrarily close to $$2$$.

Clearly, it cannot be smaller than $$2$$, but the following non-trivial question remains: can this coefficient be equal to $$2$$? In other words, does the reduction theorem hold for $$\varepsilon = 0$$?

*Remark.* Readers familiar with combinatorial geometry have surely noted that this problem is a certain variation (and generalization) of Radon's theorem for the plane. An analogous question can, of course, also be posed in space. *(G. Ya. Perelman, D. V. Fomin)*

---

## Problem 6 [1987] ("Computing a Power")

<div class="textbook-statement" markdown="1">
**Problem 6. [1987] ("Computing a Power").** There is a machine that takes two cards with numbers $$x$$ and $$y$$, outputs a card with the number $$xy$$, and returns the input cards. Another machine takes a card with a number $$x$$, outputs a card with $$x^2$$, and also returns the original card.

Initially there is a single card with the number $$a$$. Denote by $$P(n)$$ the smallest number of machine operations required to obtain a card with the number $$a^n$$.

(a) Compute $$P(n)$$ for $$n = 1, 2, 3, \ldots, 16$$.

(b) Prove the inequalities $$\log_2 n \leqslant P(n) \leqslant 2\log_2 n$$.

(c) Prove that $$P(n) \leqslant \frac{3}{2}\log_2 n + c$$ for some constant $$c$$.

(d)\* Prove that $$P(n) = \log_2 n + o(\log_2 n)$$.

*(F. L. Nazarov)*
</div>

### Solution to Problem 6

**(a)** First, it is obvious that $$P(1) = 0$$ and $$P(2) = 1$$. Next, $$P(3) = P(4) = 2$$.

Instead of the numbers $$a^n$$, we consider their base-$$a$$ logarithms, and instead of multiplication we consider addition of logarithms. Since nothing other than powers of $$a$$ can be obtained, the problem is equivalent to one about a machine that can add the numbers on any two cards and double the number on a single card. We are given a card with the number $$1$$, and the task is to obtain a card with the number $$n$$. Suppose in the shortest algorithm for obtaining $$n$$, the last operation is the addition $$x + y = n$$ (where $$x$$ and $$y$$ may be equal). Since cards with numbers $$x$$ and $$y$$ must have been obtained beforehand, we get $$P(n) \geqslant \max(P(x), P(y)) + 1$$ (we must not forget that while obtaining card $$x$$ we might also have produced card $$y$$ along the way — or vice versa). Since both $$x$$ and $$y$$ are smaller than $$n$$, yet at least one of them is at least $$n/2$$, we obtain the inequality

$$
P(n) \geqslant 1 + \min_{n/2 \leqslant x \leqslant n-1} P(x). \qquad \langle * \rangle
$$

This immediately implies $$P(5) = P(6) \geqslant 3$$. The equality $$P(5) = P(6) = 3$$ follows from the fact that after the two operations $$1 \to 2$$, $$(1, 2) \to 3$$ we have both cards $$2$$ and $$3$$.

Similarly, $$P(7), P(8) \geqslant 3$$. Since the first two operations can give us only the set $$\{1, 2, 3\}$$ or the set $$\{1, 2, 4\}$$ (we indignantly reject the idea of regenerating card $$2$$!), it is easy to see that $$P(7) > 3$$ while $$P(8) = 3$$. Obviously $$P(7) = 4$$, so we obtain the table:

| $$n$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$P(n)$$ | 0 | 1 | 2 | 2 | 3 | 3 | 4 | 3 |

Hence $$P(n) \geqslant 4$$ for the numbers from $$9$$ to $$16$$. Since in three operations one can obtain only the sets $$\{1, 2, 3, 4\}$$, $$\{1, 2, 3, 5\}$$, $$\{1, 2, 3, 6\}$$, $$\{1, 2, 4, 5\}$$, $$\{1, 2, 4, 6\}$$ and $$\{1, 2, 4, 8\}$$, in four operations within this interval one can obtain only $$9, 10, 12$$ and $$16$$. Thus $$11, 13, 14$$ and $$15$$ require at least five operations, and it is easy to verify that five operations indeed suffice for each of them. So we obtain the table:

| $$n$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$P(n)$$ | 0 | 1 | 2 | 2 | 3 | 3 | 4 | 3 | 4 | 4 | 5 | 4 | 5 | 5 | 5 | 4 |

**(b)** The first inequality follows immediately from $$\langle * \rangle$$. We prove the second inequality by induction on $$\log_2(n)$$. The base case follows instantly from the table in part (a). Suppose any positive integer not exceeding $$2^k$$ can be obtained in $$2k$$ operations. We prove that any number $$n$$ in the interval from $$2^k$$ to $$2^{k+1}$$ can be obtained in $$2k + 2$$ operations. Indeed, if $$n$$ is even and equals $$2m$$, then $$m$$ can be obtained in $$2k$$ operations, after which we need just one operation $$m + m$$ to obtain $$n$$. If $$n$$ is odd and equals $$2m + 1$$, then in $$2k + 1$$ operations we obtain $$2m$$, and adding $$1$$ gives $$n$$.

Another proof of the second inequality consists in giving an explicit construction. Any number from $$1$$ to $$2^k - 1$$ can be written as a sum of at most $$k$$ powers of two from $$1$$ to $$2^{k-1}$$. Obtaining the cards with these powers of two takes $$k - 1$$ operations. Adding all these powers of two together also takes at most $$k - 1$$ operations. Hence $$2k - 2$$ operations suffice to obtain any number not exceeding $$2^k - 1$$, from which our inequality follows.

**(c)** We prove this inequality for $$c = 3$$. Begin by spending two operations to print cards $$2$$ and $$3$$. Now we prove that given cards $$1, 2$$ and $$3$$, card $$n$$ can be printed using at most $$\frac{3}{2}\log_2 n + 1$$ operations. We use induction on $$n$$, whose base case (for all $$n \leqslant 4$$) follows immediately from the table in part (a).

Now consider an arbitrary $$n \geqslant 4$$ and write it as $$n = 4m + d$$, where $$m > 0$$ and $$d$$ is the remainder of $$n$$ upon division by $$4$$, i.e. $$d = 0, 1, 2$$ or $$3$$. Note that all values of $$d$$ (except zero) are already on printed cards. Given card $$m$$, we can obtain card $$n$$ using at most three operations, namely:

$$
m \to 2m \to 4m \to 4m + d = n.
$$

Consequently, since our inequality holds for $$m$$ (as $$m < n$$), we obtain

$$
\begin{aligned}
P(n) \leqslant P(m) + 3 &\leqslant \left[\frac{3}{2}\log_2\left(\frac{n - d}{4}\right) + 1\right] + 3 \leqslant \\
&\leqslant \frac{3}{2}(\log_2 n - 2) + 4 = \frac{3}{2}\log_2 n + 1,
\end{aligned}
$$

as required.

**(d)** This proof uses a generalization of the previous construction. Consider an arbitrary positive integer $$p$$. Spend $$2^p - 2$$ operations to obtain all cards with numbers from $$1$$ to $$2^p - 1$$.

We now prove by induction the inequality

$$
P^*(n) \leqslant \frac{p + 1}{p}\log_2 n,
$$

where $$P^*(n)$$ denotes the minimum number of machine operations needed to print $$n$$ when cards with numbers from $$1$$ to $$2^p - 1$$ are already available. The base case — the inequality for numbers not exceeding $$2^p$$ — requires no proof.

For the inductive step, consider an arbitrary $$n > 2^p$$. Write it as $$n = 2^p m + d$$, where $$m \geqslant 1$$ and $$d$$ is the remainder of $$n$$ upon division by $$2^p$$. Recall that all possible values of $$d$$ (except zero) are already on printed cards. Given card $$m$$, we can obtain card $$n$$ using at most $$p + 1$$ operations, namely:

$$
m \to 2m \to 4m \to \ldots \to 2^p m + d = n.
$$

Consequently, since our inequality holds for $$m$$ (as $$m < n$$), we obtain

$$
\begin{aligned}
P^*(n) \leqslant P^*(m) + p + 1 &\leqslant \left[\frac{p + 1}{p}\log_2\left(\frac{n - d}{2^p}\right)\right] + (p + 1) \leqslant \\
&\leqslant \frac{p + 1}{p}(\log_2 n - p) + (p + 1) = \frac{p + 1}{p}\log_2 n,
\end{aligned}
$$

as required.

Thus, for any positive integer $$p$$ we have the inequality

$$
P(n) < P^*(n) + 2^p \leqslant \frac{p + 1}{p}\log_2 n + 2^p = \log_2 n + \frac{1}{p}\log_2 n + 2^p.
$$

It remains to choose $$p$$ equal to, for example, $$\left[\frac{1}{2}\log_2\log_2 n\right]$$ and verify that the right-hand side of the inequality just proved has the form

$$
\log_2 n + o(\log_2 n).
$$

*Remark.* Another idea can be borrowed from the second proof of part (b). From it follows $$P(n) \leqslant \log_2 n + w(n)$$, where $$w(n)$$ is the binary weight of $$n$$, i.e. the number of ones in its binary representation (sometimes also called the *Hamming weight*). Try to find a proof of the required inequalities based on this approach. *(D. V. Fomin)*

## Footnotes

[^1]: In other words, $$f^{(n)}$$ is the $$n$$-fold composition of the function $$f$$.
[^2]: That is, is it true that every polynomial of non-zero degree has at least one "functional" root?
[^3]: We hope the reader still remembers what to do in the case when our polynomial has a real root.
[^4]: Published as Problem 35.8 in *Математическое просвещение*, issue 35, p. 242.
[^5]: By modifying a set $$X$$ with a finite set $$F$$ we mean passing from $$X$$ to either $$X \cup F$$ or $$X \setminus F$$.
[^6]: By a set of numbers here we of course mean a multiset, i.e. repeated occurrences of the same number are allowed.
[^7]: Here $$A + s$$ denotes the set $$A$$ shifted to the right by $$s$$.
[^8]: Here we use the abbreviated, so-called multiplicative, notation for a set (multiset) of numbers. An entry $$x^k$$ means that the number $$x$$ appears in the set $$k$$ times.
[^9]: Our skeptical reader will probably doubt that these sets can be found without a computer. Nevertheless, the compiler personally witnessed how in 1991 his friend and colleague, the remarkable Leningrad mathematician Oleg Izhboldin (1963–2000), armed only with pen and paper, discovered both of these counterexamples in a few hours of intense work.
[^10]: Published as Problem 35.9 in *Математическое просвещение*, issue 35, pp. 242–243.
[^11]: In the solution, the color red has been replaced by grey. — *Editor's note.*

## References

1. N. K. Vereshchagin, A. Kh. Shen. *Начала теории множеств*. M.: MTsNMO, 2002.
2. V. V. Prasolov. *Многочлены*. M.: MTsNMO, 2001.
3. D. V. Fomin. «Определение набора чисел по набору его кратных сумм» // *Математическое просвещение*. Series 3. M.: MTsNMO, 2018. Issue 22, pp. 179–206.

*Dmitry Vladimirovich Fomin — fomin@hotmail.com*

<p class="mp-credit">Source: D. V. Fomin, «Исследовательские задачи на олимпиадах ленинградских физматшкол. II», <em>Математическое просвещение</em> (Mathematical Enlightenment), series 3, issue 37, 2026, pp. 119–148. MCCME. English translation.</p>

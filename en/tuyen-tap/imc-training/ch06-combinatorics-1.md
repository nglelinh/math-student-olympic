---
layout: page
title: "Chapter 6: Combinatorics I (Counting) — A Brief IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch06-combinatorics-1/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/en/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/en/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/en/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 6: Combinatorics I</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 6 &middot; Pages 47–54
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

Combinatorics is one of the most represented topics on competitions like the IMO, but also the IMC is no stranger to interesting counting problems or strange mathematical games. This chapter will feature little theory; most of the techniques are completely elementary, as is typical for combinatorics, but this challenging field is not to be underestimated in terms of its depth, richness and complexity.

## 6.1 Basic counting

Many problems in combinatorics are as simple as counting the number of ways something can be done, or the number of objects satisfying a certain set of properties. Many different techniques can be used to approach these kinds of problems, of which we list a few below that may offer some inspiration in case the reader needs some while working on the exercises below.

- Always try to make the problem more manageable first by plugging in small values of the parameters that occur in the problem. This often allows you to play around with things and can often be very helpful in developing a conjecture or a more profound understanding of the problem.
- If a setting of a combinatorial problem is dependent on the choice of some $$n \in \mathbb{N}$$, it is often inviting to try induction. This idea is particularly strong if for $$k < n$$, the conclusion to the problem for $$k$$ gives some information about the situation for $$n$$.
- Sometimes counting the same set in two different ways can give meaningful information. Recall the handshaking lemma: in a group of $$n$$ people, some of whom shook each other's hand, the number of people who have shaken an odd number of hands must be even. Indeed, this is equivalent to saying that the total number of handshakes is even. Instead of adding up the contributions from each individual, we recognise that adding up the contributions from each handshake should give the same result; the claim follows.
- Looking for bijections can often be useful. Proving that a set $$S$$ has even cardinality is implied by the existence of an involution $$S \to S$$ without fixed points, or equivalently, by disjoint subsets $$A, B \subset S$$ with a bijection $$A \to B$$. Alternatively, a bijection from $$S$$ to a set $$S'$$ whose objects are defined differently can sometimes make things easier to count.

## 6.2 Advanced counting

It is important to be handy with binomial coefficients; they pop up in many different settings and problems, but the most important properties to remember are

$$\binom{n}{k} = \binom{n-1}{k} + \binom{n-1}{k-1} \qquad \text{and} \qquad (x + y)^n = \sum_{k=0}^{n} \binom{n}{k} x^k y^{n-k}.$$

The following is informally (and perhaps only locally) known as the Easter-egg principle.

**Proposition 6.1.** *Consider a set of $$n$$ easter eggs. We wish to paint each egg in one of $$k$$ different colours. Then the number of different possible colour combinations is given by*

$$\binom{n + k - 1}{k - 1}.$$

Sometimes the most natural way to count a certain quantity is to build it up from smaller cases of itself. Typically, this results in a recursion relation. Not every recursion relation is solvable in a closed form, but sometimes they are. Writing out small values can sometimes give you a strong idea for as to how the sequence behaves and might lead to a guess for a closed form. In the special case of a linear recursion, it is always possible to find a closed form.

**Proposition 6.2.** *If a sequence $$(a_n)$$ is defined by the initial values $$a_1, \dots, a_m$$ and further*

$$a_n = c_1 a_{n-1} + \dots + c_m a_{n-m} \qquad \text{for all } n > m,$$

*then define the polynomial*

$$f(X) = X^m - c_1 X^{m-1} - \dots - c_m.$$

*Let $$\lambda_1, \dots, \lambda_m \in \mathbb{C}$$ be its roots and suppose that they are all distinct. Then there exist unique $$C_1, \dots, C_m \in \mathbb{C}$$ such that*

$$a_n = C_1 \lambda_1^n + \dots + C_m \lambda_m^n \qquad \text{for all } n \geqslant 1.$$

Typically, one applies this result to solve two-step recursions, because in general, the numbers $$\lambda_1, \dots, \lambda_n$$ might be rather nasty. The largest absolute value of these roots determines the growth of the sequence and even for real sequences, it is possible for some of the $$\lambda_i$$ to be complex. This result is still useful even when the $$\lambda_n$$ turn out to be integers; the sequence

$$a_n = 5a_{n-1} - 6a_{n-2} \qquad \text{with } a_0 = 0 \text{ and } a_1 = 1$$

starts off as $$0, 1, 5, 19, 65, \dots$$, from which the general formula $$a_n = 3^n - 2^n$$ is not easily guessed. The above result yields it very quickly, though.

---

## 6.3 Examples

**Example 6.3 (IMC 2012).** For any positive integer $$n$$, we let $$p(n)$$ denote the number of different ways to write $$n$$ as the sum of positive integers. For example, because

$$4 = 3 + 1 = 2 + 2 = 2 + 1 + 1 = 1 + 1 + 1 + 1,$$

it holds that $$p(4) = 5$$. Prove that for any $$n \geqslant 2$$, the number of ways to write $$n$$ as the sum of integers which are all strictly greater than $$1$$ is precisely equal to $$p(n) - p(n - 1)$$.

*Solution.* Let $$P_n$$ denote the set of ways we can write $$n$$ as the sum of positive integers, and $$S_n$$ the set of ways of doing so without using the number $$1$$. We construct a bijection $$P_n \to P_{n-1} \cup S_n$$ from which the desired conclusion would immediately follow. Indeed, any partition in $$P_n$$ either contains a $$1$$, or it does not. In the former case, we remove this $$1$$ to end up with an element from $$P_{n-1}$$. In the latter case, this partition describes an element from $$S_n$$ by definition. The inverse map is obvious; to a partition in $$P_{n-1}$$ we add a $$1$$ back, and to an element from $$S_n$$ we do nothing. The bijection has been established. $$\triangle$$

**Example 6.4 (IMC 2022).** We colour all the sides and diagonals of a regular polygon $$P$$ with $$43$$ vertices either red or blue in such a way that every vertex is an endpoint of $$20$$ red segments and $$22$$ blue segments. A triangle formed by vertices of $$P$$ is called monochromatic if all of its sides have the same colour. Suppose that there are $$2022$$ blue monochromatic triangles. How many red monochromatic triangles are there?

*Solution.* Define a *corner* to be a set of two distinct edges from $$K_{43}$$ that have a vertex in common. We observe that a monochromatic triangle always contains three monochromatic corners, and that a polychromatic triangle always contains one monochromatic corner and two polychromatic corners. Therefore we study the quantity $$2M - P$$, where $$M$$ is the number of monochromatic corners and $$P$$ is the number of polychromatic corners. By observing that every corner is part of a unique triangle, we can split this quantity up into all the distinct triangles in $$K_{43}$$. By construction the contribution of a polychromatic triangle will vanish, whereas a monochromatic triangle will contribute $$6$$. We conclude that

$$2M - P = 6 \#\{\text{monochromatic triangles}\}.$$

Consider any vertex $$v$$. Let $$M_v$$ be the number of monochromatic corners with central vertex $$v$$ and $$P_v$$ the number of such polychromatic corners. It then follows that

$$M_v = \frac{20 \cdot 19}{2} + \frac{22 \cdot 21}{2} = 421 \qquad \text{and} \qquad P_v = 20 \cdot 22 = 440.$$

In other words, for any vertex $$v$$ it holds that $$2M_v - P_v = 402$$. Adding up all these contributions, we find that

$$2M - P = 43 \cdot 402.$$

We conclude that there are $$43 \cdot 402 / 6 = 43 \cdot 67 = 2881$$ monochromatic triangles in total. Since $$2022$$ of these were blue, $$859$$ must be red. $$\triangle$$

---

## 6.4 Exercises

**Problem 6.1.** How many subsets of $$\{1, 2, \dots, n\}$$ consist of an even number of elements?

**Problem 6.2.** For $$n \geqslant 2$$, let $$T_n$$ denote the number of non-empty subsets $$S$$ of $$\{1, 2, \dots, n\}$$ such that the mean of the numbers occurring in $$S$$ is an integer. Prove that $$T_n + n$$ is even.

**Problem 6.3.** In how many ways can we write $$2023$$ as the sum of $$42$$ non-negative integers? What about positive integers? What about positive odd integers?

**Problem 6.4.** A pawn is placed on an infinite square grid. A step consists of the pawn moving to one of the four squares that touch its current square. Given $$n \geqslant 1$$, how many routes can the pawn take that consist of $$2n$$ steps but bring him back to where he started?

**Problem 6.5.** How many permutations of $$\{1, 2, \dots, n\}$$ can we find such that every number is either smaller or bigger than all numbers that came before it?

**Problem 6.6.** Let $$k, n, \ell \in \mathbb{N}$$. How many subsets of $$\{1, 2, \dots, n\}$$ are there of size $$k$$ such that for any $$a, b \in S$$ it holds that $$\lvert a - b \rvert > \ell$$?

**Problem 6.7.** How many sequences of length $$n$$, consisting of only zeroes and ones, can we make such that we never write down three zeroes or three ones in a row?

**Problem 6.8.** Let $$n, k \in \mathbb{N}$$. Determine

$$\sum_{j=0}^{k} \binom{k}{j}^2 \binom{n + 2k - j}{2k}.$$

**Problem 6.9.** We call a subset $$S \subset \{1, 2, \dots, n\}$$ *mediocre* if $$S$$ satisfies the property that if $$a, b \in S$$ and $$a + b$$ is even, then also $$(a + b)/2 \in S$$. Let $$A(n)$$ denote the number of mediocre subsets of $$\{1, 2, \dots, n\}$$. Find all $$n \geqslant 1$$ such that $$A(n + 2) + A(n) = 2A(n + 1) + 1$$.

**Problem 6.10.** A group of $$2n$$ students, all with different heights, must pose for a photo. They must arrange themselves into two lines of $$n$$ students such that in each line, the heights increase from left to right, and such that every person on the back row is taller than the person directly in front of them. In how many ways can they arrange themselves?

**Problem 6.11.** Define the sequence $$(c_n)$$ by the rules $$c_1 = 1$$ and further $$c_{2n} = c_n$$ and $$c_{2n+1} = (-1)^n c(n)$$. Determine

$$\sum_{n=1}^{2023} c(n)c(n + 2).$$

**Problem 6.12.** For a positive integer $$n$$, let $$C(n)$$ denote the number of ways to write $$n$$ as the sum of non-increasing powers of $$2$$, such that no power of $$2$$ is used more than three times. Determine $$C(n)$$.

**Problem 6.13.** Let a rook travel on an $$n \times 3$$ chessboard. How many routes can the rook take from the bottom-left square to the bottom-right square such that the rook passes each square exactly once?

**Problem 6.14.** We call a finite set of numbers *selfish* if it contains its own cardinality. Determine the number of selfish subsets of $$\{1, 2, \dots, n\}$$ that contain no other selfish sets.

**Problem 6.15.** A Dyck-path of length $$n$$ is a path with steps $$(1, 1)$$ and $$(1, -1)$$ that starts at $$(0, 0)$$ and ends at $$(2n, 0)$$ and never crosses the $$x$$-axis. A return of such a path is a maximal sequence of steps in the same direction that ends on the $$x$$-axis. Prove that there is a bijection between Dyck-paths of length $$n$$ without returns of even length, and Dyck-paths of length $$n - 1$$.

**Problem 6.16.** For a word $$W$$ using only the letters $$A$$ and $$B$$, we let $$\Delta(W)$$ denote the number of $$A$$'s minus the number of $$B$$'s. We say such a word is *balanced* if for every subword $$W'$$ of $$W$$, it holds that $$\Delta(W') \leqslant 2$$. Determine the number of balanced words of length $$n$$.

**Problem 6.17.** For positive integers $$n$$ and $$m$$, we define $$f(n, m)$$ as the number of $$n$$-tuples $$(x_1, \dots, x_n)$$ of integers such that $$\lvert x_1 \rvert + \dots + \lvert x_n \rvert \leqslant m$$. Prove that $$f(n, m) = f(m, n)$$.

**Problem 6.18.** Let $$k < n$$ be positive integers. Show that the number of ways to write $$n$$ as the sum of precisely $$k$$ positive integers is equal to the number of ways to write $$n$$ as the sum of positive integers such that $$k$$ is the largest of the numbers in the partition.

**Problem 6.19.** Given $$k < n$$ positive integers, determine the number of subsets of $$\{1, 2, \dots, n\}$$ of size $$k$$ containing no two consecutive numbers.

**Problem 6.20. (∗)** Let $$n \geqslant 3$$ and consider a circle with $$n + 1$$ marked points on it, among which one special point. We bijectively assign a label from the set $$\{0, 1, \dots, n\}$$ to each marked point, ensuring that the special point is labelled $$0$$. We call such a labelling *pretty* if for any $$0 \leqslant a < b < c < d \leqslant n$$ with $$a + d = b + c$$, the chord between the points labelled with $$a$$ and $$d$$ does not intersect the chord between the points labelled $$b$$ and $$c$$. Let $$M$$ be the number of pretty labellings, and let $$N$$ denote the number of ordered pairs $$(x, y)$$ such that $$x, y > 0$$, $$\gcd(x, y) = 1$$ and $$x + y \leqslant n$$. Prove that $$M = N + 1$$.

**Problem 6.21. (∗)** Let $$P$$ be the set of paths from $$(0, 0)$$ to $$(n, n)$$ that consist of steps of length $$1$$ either up or to the right. For any path $$p \in P$$, let $$a(p)$$ denote the number of points on $$p$$ of the form $$(i, i)$$ for $$0 \leqslant i \leqslant n$$. Determine

$$\sum_{p \in P} a(p).$$

**Problem 6.22. (∗)** Let $$S$$ be a finite set containing $$m$$ elements. For a function $$f : S \to S$$, let $$f^n$$ denote the $$n$$-fold composition of $$f$$ with itself. We say that $$f$$ is *boring* if $$f^n = f^{n+1}$$ for some $$n \geqslant 1$$. Determine the number of boring functions.

**Problem 6.23. (∗)** For any positive integer $$n$$, let $$p(n)$$ denote the set of distinct ways to write $$n$$ as the sum of positive integers. For each partition $$\pi \in p(n)$$, let $$S(\pi)$$ denote the number of positive integers occurring in the partition $$\pi$$ of $$n$$. Show that $$\sum_{\pi \in p(n)} S(\pi) = \#p(n - 2)$$.

**Problem 6.24. (∗)** Prove that the number of partitions of $$n$$ is equal to the number of partitions of $$2n$$ in precisely $$n$$ parts.

**Problem 6.25. (∗)** Prove that the number of distinct ways to write $$n$$ as the sum of distinct positive integers is equal to the number of ways to write $$n$$ as the sum of positive odd integers.

**Problem 6.26. (∗)** Let $$p(n)$$ denote the number of partitions of $$n$$. Prove that for $$n \geqslant 2$$, we have that $$p(n) \geqslant 2p(n - 1) + p(n - 2)$$.

**Problem 6.27. (∗)** For any positive integer $$n$$, let $$p(n)$$ denote the set of distinct ways to write $$n$$ as the sum of positive integers. For each partition $$\pi \in p(n)$$, let $$f(\pi)$$ denote the number of ones occurring in the partition $$\pi$$ of $$n$$ and $$g(\pi)$$ the number of distinct integers. Show that

$$\sum_{\pi \in p(n)} f(\pi) = \sum_{\pi \in p(n)} g(\pi).$$

**Problem 6.28. (∗)** A *perfect partition* of some $$n \in \mathbb{N}$$ is a sequence $$a_1 \geqslant \dots \geqslant a_k$$ such that $$\sum_i a_i = n$$ and such that every $$1 \leqslant m \leqslant n$$ can be written in a unique way as the sum of some of the $$a_i$$. If two such $$a_i$$ are equal, we regard them as indistinguishable. An *ordered factorisation* of some $$n \in \mathbb{N}$$ is an ordered tuple of positive integers, all distinct from $$1$$, whose product equals $$n$$. Show that the number of perfect partitions of $$n$$ equals the number of ordered factorisations of $$n + 1$$.

**Problem 6.29. (∗)** An equilateral triangle of side length $$n$$ is divided into $$n^2$$ small equilateral triangles of side length $$1$$ in the most natural way. Determine the number of parallelograms you can draw on this grid.

**Problem 6.30. (∗)** For $$n \in \mathbb{N}$$, let $$\pi(n)$$ denote the number of sets of positive integers with the property that their sum is equal to $$n$$. Further, let $$\pi_2(n)$$ denote the number of such sets containing at least one power of $$2$$; here we regard $$1$$ as a power of $$2$$. Prove that $$\pi_2(n + 1) = \pi(n)$$.

**Problem 6.31. (∗)** Let $$a_n$$ denote the number of sequences of length $$n$$ consisting of only zeroes and ones with the property that no three consecutive terms are equal to $$0, 1, 0$$. Let $$b_n$$ be the number of such sequences instead satisfying the property that no four consecutive terms are equal to either $$0, 0, 1, 1$$ or $$1, 1, 0, 0$$ respectively. Prove that $$b_{n+1} = 2a_n$$.

**Problem 6.32. (∗)** Let $$n$$ be a positive integer. Every point $$(x, y) \in \mathbb{Z}_{\geqslant 0}^2$$ with $$x + y \leqslant n$$ is coloured either red or blue with the property that if $$(x, y)$$ is red, then so are all of $$(x', y')$$ with $$x' \leqslant x$$ and $$y' \leqslant y$$. Let $$A$$ denote the number of ways to choose $$n$$ blue points with distinct $$x$$-coordinates and let $$B$$ denote the number of ways to choose $$n$$ blue points with distinct $$y$$-coordinates. Prove that $$A = B$$.

**Problem 6.33. (∗)** Let $$k \geqslant n$$ be positive integers with $$k + n$$ even. Consider an array of $$2n$$ lamps that are all initially turned off. A step consists of flicking the switch for precisely one lamp. Let $$N$$ denote the number of sequences of $$k$$ steps that result in the state in which the first $$n$$ lamps are on and the latter $$n$$ lamps are off. Let $$M$$ be the number of sequences of $$k$$ steps that result in a state in which the first $$n$$ lamps are on and the latter $$n$$ remained untouched throughout. Determine the value of $$N/M$$.

---

## 6.5 IMC Problems

**Problem 6.34. (1998)** Determine the number of functions $$f : \{1, 2, \dots, n\} \to \{1, 2, \dots, n\}$$ such that $$f(k) \leqslant f(k + 1)$$ and $$f(k) = f(f(k + 1))$$ for all $$1 \leqslant k \leqslant n - 1$$.

**Problem 6.35. (1999)** We throw a fair die $$n$$ times. What is the probability that the sum of the values is divisible by $$5$$?

**Problem 6.36. (2002)** Let $$n$$ be a positive integer and define $$a_k = 1/\binom{n}{k}$$ and $$b_k = 2^{k-n}$$ for all $$1 \leqslant k \leqslant n$$. Prove that

$$\frac{a_1 - b_1}{1} + \frac{a_2 - b_2}{2} + \dots + \frac{a_n - b_n}{n} = 0.$$

**Problem 6.37. (2002)** For each $$n \geqslant 1$$, let

$$a_n = \sum_{k=0}^{\infty} \frac{k^n}{k!} \qquad \text{and} \qquad b_n = \sum_{k=0}^{\infty} (-1)^k \frac{k^n}{k!}.$$

Prove that $$a_n \cdot b_n$$ is an integer.

**Problem 6.38. (2005)** For any integer $$n \geqslant 3$$, let $$S_n$$ denote the set of $$n$$-tuples of numbers each from the set $$\{0, 1, 2\}$$. Let $$A_n$$ be the subset of $$S_n$$ containing all tuples without three consecutive equal terms. Let $$B_n$$ be the subset of $$S_n$$ containing all tuples without two consecutive zeroes. Prove that $$\lvert A_{n+1} \rvert = 3\lvert B_n \rvert$$.

**Problem 6.39. (2013)(∗)** Consider a circular necklace with $$2013$$ beads. Each bead can be painted either white or green. A painting of the necklace is called *good*, if among any $$21$$ successive beads there is at least one green bead. Prove that the number of good paintings of the necklace is odd. Here, two paintings that differ on some beads, but can be obtained from each other by rotating or flipping the necklace, are counted as different paintings.

**Problem 6.40. (2014)(∗)** Let $$A_1 A_2 \ldots A_{3n}$$ be a closed broken line consisting of $$3n$$ line segments in the Euclidean plane. Suppose that no three of its vertices are collinear and that for each $$1 \leqslant i \leqslant 3n$$, the triangle $$A_i A_{i+1} A_{i+2}$$ has counter-clockwise orientation and $$\angle A_i A_{i+1} A_{i+2} = 60^\circ$$, using the notation $$A_{3n+1} = A_1$$ and $$A_{3n+2} = A_2$$. Prove that the number of self-intersections of the broken line is at most $$3n^2/2 - 2n + 1$$.

**Problem 6.41. (2015)** Consider all $$26^{26}$$ words of length $$26$$ in the Latin alphabet. Define the *weight* of a word as $$1/(k + 1)$$, where $$k$$ is the number of letters not used in the word. Prove that the sum of the weights of all words is $$3^{75}$$.

**Problem 6.42. (2016)** Let $$k$$ be a positive integer. For each integer $$n \geqslant 0$$, we let $$f(n)$$ be the number of solutions $$(x_1, \dots, x_k) \in \mathbb{Z}^k$$ to the inequality $$\lvert x_1 \rvert + \dots + \lvert x_k \rvert \leqslant n$$. Prove that for every $$n \geqslant 1$$, we have $$f(n - 1)f(n + 1) \leqslant f(n)^2$$.

**Problem 6.43. (2018)** Let $$\Omega = \{(x, y, z) \in \mathbb{Z}^3 \mid y + 1 \geqslant x \geqslant y \geqslant z \geqslant 0\}$$. A frog moves along the points of $$\Omega$$ by jumps of length $$1$$. For every positive integer $$n$$, determine the number of paths the frog can take to reach $$(n, n, n)$$ starting from $$(0, 0, 0)$$ in exactly $$3n$$ jumps.

**Problem 6.44. (2019)** Let $$x_1, \dots, x_n$$ be real numbers and write $$S = \{1, 2, \dots, n\}$$. For any $$I \subset S$$, let $$s(I) = \sum_{i \in I} x_i$$. Assume that the function $$I \mapsto s(I)$$ takes on at least $$1.8^n$$ values as $$I$$ runs over all subsets of $$S$$. Prove that the number of $$I \subset S$$ for which $$s(I) = 2019$$ does not exceed $$1.7^n$$.

**Problem 6.45. (2020)** Let $$n$$ be a positive integer. Compute the number of words $$w$$ of length $$n$$ made up from the alphabet $$\{a, b, c, d\}$$ such that $$w$$ contains an even number of $$a$$'s and an even number of $$b$$'s.

**Problem 6.46. (2021)** Let $$n$$ and $$k$$ be fixed positive integers and let $$a \geqslant 0$$ be an integer. Choose a $$k$$-element subset $$X$$ of $$\{1, 2, \dots, k + a\}$$ uniformly at random and independently, choose a random $$n$$-element subset $$Y$$ of $$\{1, 2, \dots, k + n + a\}$$. Prove that the probability of the event that $$\min(Y) > \max(X)$$ is independent from the value of $$a$$.

**Problem 6.47. (2022)** Let $$p$$ be a prime number. A flea is staying at point $$0$$ of the real line. At each minute, the flea has three possibilities: to stay at its position, or to move by $$1$$ to the left or to the right. After $$p - 1$$ minutes, it wants to be at $$0$$ again. Denote by $$f(p)$$ the number of its strategies to do this. Find $$f(p) \bmod p$$.

**Problem 6.48. (2022)(∗)** Let $$n, k \geqslant 3$$ be integers and let $$S$$ be a circle. Let $$n$$ blue points and $$k$$ red points be chosen uniformly and independently at random on the circle $$S$$. Denote by $$F$$ the intersection of the convex hull of the red points and the convex hull of the blue points. Let $$m$$ be the number of vertices of the convex polygon $$F$$; we set $$m = 0$$ when $$F$$ is empty. Find the expected value of $$m$$.

**Problem 6.49. (2023)(∗)** Fix positive integers $$n$$ and $$k$$ such that $$2 \leqslant k \leqslant n$$ and a set $$M$$ consisting of $$n$$ fruits. A permutation is a sequence $$x = (x_1, x_2, \dots, x_n)$$ such that $$\{x_1, \dots, x_n\} = M$$. Ivan prefers some (at least one) of these permutations. He realised that for every preferred permutation $$x$$, there exist $$k$$ indices $$i_1 < i_2 < \dots < i_k$$ with the following property: for every $$1 \leqslant j < k$$, if he swaps $$x_{i_j}$$ and $$x_{i_{j+1}}$$, he obtains another preferred permutation. Prove that he prefers at least $$k!$$ permutations.

**Problem 6.50. (2023)(∗)** Let $$T$$ be a tree with $$n$$ vertices; that is, a connected simple graph on $$n$$ vertices that contains no cycle. For every pair $$u, v$$ of vertices, let $$d(u, v)$$ denote the distance between $$u$$ and $$v$$; that is, the number of edges in the shortest path in $$T$$ that connects $$u$$ with $$v$$. Consider the sums

$$W(T) = \sum_{\substack{\{u, v\} \subset V(T) \\ u \neq v}} d(u, v) \qquad \text{and} \qquad H(T) = \sum_{\substack{\{u, v\} \subset V(T) \\ u \neq v}} \frac{1}{d(u, v)}.$$

Prove that

$$W(T) \cdot H(T) \geqslant \frac{(n - 1)^3(n + 2)}{4}.$$

</article>

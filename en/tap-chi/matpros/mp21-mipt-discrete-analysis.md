---
layout: smo_article
title: "Selected problems from the Discrete Analysis oral exam (MIPT)"
title_ru: "Избранные задачи экзамена по дискретному анализу"
authors: "A. A. Polyanskii, P. B. Tarasov"
issue: 21
year: 2017
pages: "205–209"
article_slug: "mp21-mipt-discrete-analysis"
lang: en
permalink: /en/tap-chi/matpros/mp21-mipt-discrete-analysis/
---

## Introduction

This article presents 14 selected problems from the June 2015 oral examination in **Discrete Analysis** (taught by A. M. Raigorodskii at the Department of Innovation and High Technology — DIHT, Moscow Institute of Physics and Technology — MIPT), accompanied by the original hints pointing to classical theorems in combinatorics, graph theory, and the probabilistic method. Source: [MathNet.Ru PDF](https://www.mathnet.ru/php/getFT.phtml?jrnid=mp&paperid=888&what=fullt).

## Problems

<div class="textbook-statement" markdown="1">
**Problem 1.** There are $$n$$ caves connected by corridors so that there is a unique path between any two caves. What is the minimum number of corridor traversals needed to visit all caves, starting and ending at cave 1?
</div>

<div class="textbook-statement" markdown="1">
**Problem 2.** Among any $$8$$ tennis players, must there be either $$4$$ who have all played each other or $$3$$ who have pairwise never played each other?
</div>

<div class="textbook-statement" markdown="1">
**Problem 3.** A city has $$2016$$ unicyclists such that among any $$65$$ of them at least two are acquainted. Prove that their unicycles cannot be painted with $$31$$ colors so that any two owners of the same color are unacquainted.
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Every pair among $$N$$ mountaineers climbed either the Caucasus, the Alps, or the Himalayas together. Among any $$20$$, some pair climbed the Caucasus or the Alps; among any $$30$$, some pair climbed the Caucasus or the Himalayas. Prove that for sufficiently large $$N$$, there exist $$1000$$ mountaineers every pair of whom climbed the Caucasus together.
</div>

<div class="textbook-statement" markdown="1">
**Problem 5.** In a castle, $$5$$ staircases connect $$6$$ floors and are rearranged every day so that every floor remains reachable from every other. Can the layout never repeat over $$3$$ years ($$1095$$ or $$1096$$ days)?
</div>

<div class="textbook-statement" markdown="1">
**Problem 6.** A seven-armed alien enters a NASA ship by inserting one arm per minute into a scanner that remembers only the last $$4$$ arms. The password is an unknown sequence of $$4$$ arms (repeats allowed). What is the minimum guaranteed number of minutes to unlock the door?
</div>

<div class="textbook-statement" markdown="1">
**Problem 7.** In a kingdom of $$116$$ cities, for any two non-adjacent cities the sum of their degrees is at least $$118$$. Prove that there is a Hamiltonian cycle.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8.** A medieval state has a planar network of non-crossing roads between castles. Capturing a castle requires blocking all roads incident to it. What is the smallest number of roads guaranteed to suffice to capture at least one castle?
</div>

<div class="textbook-statement" markdown="1">
**Problem 9.** Each triple among $$1000$$ ministers builds one city, and two cities are connected by an airline if their triples share **exactly one** minister. Can the President tour every city exactly once and return to the starting city (a Hamiltonian cycle)?
</div>

<div class="textbook-statement" markdown="1">
**Problem 10.** Among $$10\,000$$ crooks, $$5000$$ gangs of $$25$$ crooks each are formed. Prove that a detective can arrest $$1600$$ crooks so that every gang has at least one member arrested.
</div>

<div class="textbook-statement" markdown="1">
**Problem 11.** A city has $$2015$$ residents, and initially only Vasya knows a piece of news. The next day, $$2015$$ phone calls (between distinct pairs) are made so that everyone learns the news. Give a formula for the number of possible call graphs (ignoring the chronological order of calls).
</div>

<div class="textbook-statement" markdown="1">
**Problem 12.** Among $$1000$$ bandits in Texas, gangs of $$45$$ are formed so that any two gangs share at least one member. What is the maximum possible number of gangs?
</div>

<div class="textbook-statement" markdown="1">
**Problem 13.** One thousand students attend $$300$$ clubs. Prove that each student can be given a red or blue cap so that in every club, the absolute difference between the numbers of red and blue caps is at most $$150$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 14.** Does there exist a group of $$\binom{7^3}{7^2}$$ people containing no $$7\binom{7^3}{7}$$ people who are either pairwise acquainted or pairwise unacquainted?
</div>

## Hints and answers

<details markdown="1">
<summary>Original hints and solution sketches for Problems 1–14</summary>

1. **Answer: $$2(n - 1)$$.** The network is a tree on $$n$$ vertices ($$n - 1$$ edges); any closed spanning walk traverses every edge at least twice, achieved by DFS.
2. **Answer: No.** Since $$R(4, 3) = 9 > 8$$, the Cayley graph on $$\mathbb{Z}_8$$ with generators $$\{\pm 1, 4\}$$ has no $$K_4$$ and no independent set of size $$3$$.
3. A proper $$31$$-coloring would partition the $$2016$$ vertices into $$31$$ independent sets of size at most $$64$$, giving at most $$31 \cdot 64 = 1984 < 2016$$, contradiction.
4. Color edges of $$K_N$$ with 3 colors; there is no Himalaya $$K_{20}$$ and no Alps $$K_{30}$$. For $$N \geq R_3(1000, 30, 20)$$, multicolor Ramsey's theorem forces a Caucasus $$K_{1000}$$.
5. **Answer: Yes.** By Cayley's formula, there are $$6^{6 - 2} = 1296 > 1096$$ labeled trees on $$6$$ vertices.
6. **Answer: $$7^4 + 3 = 2404$$ minutes.** A de Bruijn sequence of order $$4$$ on an alphabet of size $$7$$ visits all $$7^4$$ strings in length $$7^4 + 3$$.
7. For all non-adjacent $$u, v$$, $$\deg(u) + \deg(v) \geq 118 \geq 116 = n$$, so Ore's theorem (the source hint cites Dirac's criterion) guarantees a Hamiltonian cycle.
8. **Answer: $$5$$.** Every simple planar graph has a vertex of degree at most $$5$$.
9. **Answer: Yes.** Follows from the Hamiltonicity of the $$1$$-intersection graph on $$3$$-element subsets of an $$n$$-element set.
10. **Probabilistic hitting-set bound:** Sample each crook independently with probability $$p = 0.12$$ and add one member from each unhit gang. The expected size is $$10\,000p + 5000(1 - p)^{25} \approx 1404 < 1600$$.
11. The call graph is a connected labeled graph with $$n = 2015$$ vertices and $$2015$$ edges (a labeled unicyclic graph), whose count is
    $$\frac{1}{2} \sum_{k=3}^{n} \frac{n!}{(n - k)!}\, k\, n^{n - k - 1} \qquad (n = 2015).$$
12. **Answer: $$\binom{999}{44}$$.** Immediate from the Erdős–Ko–Rado theorem ($$45 \leq 1000/2$$).
13. **Hypergraph discrepancy (Hoeffding/Chernoff union bound):** Assign independent uniform $$\pm 1$$ signs; each club of size $$s \leq 1000$$ fails with probability at most $$2\exp(-150^2/(2s)) \leq 2e^{-11.25} < 1/300$$, so a valid coloring exists.
14. **Answer: Yes.** Apply the **Frankl–Wilson** lower bound on Ramsey numbers using vector spaces with prime $$p = 7$$.

</details>

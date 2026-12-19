---
layout: page
title: "Chapter 12: Combinatorics II — IMC Training"
lang: en
permalink: /en/tuyen-tap/imc-training/ch12-combinatorics-2/
---

<nav class="thtt-breadcrumb">
  <a href="{{ '/' | relative_url }}">Student Mathematics Olympiad</a> / <a href="{{ '/tuyen-tap/' | relative_url }}">Collections</a> / <a href="{{ '/tuyen-tap/imc-training/' | relative_url }}">IMC Training</a> / <strong>Chapter 12: Combinatorics II</strong>
</nav>

<div class="thtt-article-bar">
  <div>
    <div class="thtt-article-meta">
      <em>A Brief IMC Training</em> (Michael A. Daas, Leiden, 2024) &middot; Chapter 12 &middot; Pages 91–99
    </div>
  </div>
</div>

<article class="thtt-body mp-article" markdown="1">

We leave mere counting behind and explore some widely usable techniques for combinatorial problems.

## 12.1 Combinatorial techniques

There are some universally applicable techniques in combinatorics which shine as brightly at high school olympiads as they do at the IMC. Many of these will be well known to most, so we only mention the ideas briefly.

**Remark 12.1.** *(Pigeonhole Principle)* *Let $$k, n \in \mathbb{N}$$. Suppose that more than $$kn$$ objects are placed into at most $$n$$ different categories. Then at least one category will contain more than $$k$$ objects.*

This observation is so trivial that it hardly needs justification. However, it is so general that it can still be used to prove strong and non-trivial results. An idea of similar simplicity is exemplified by the following.

**Remark 12.2.** *(Extremal Principle)* *Every finite set of real numbers contains both a largest and a smallest member.*

What this remark is trying to convey, is that it can sometimes be useful to focus your attention on the largest or smallest number or object in your set, because it typically satisfies some nice properties.

Another common technique is finding an *invariant*. Sometimes a combinatorial problem describes some kind of process and it is asked if a certain situation can or cannot, or must necessarily be reached at some point. Sometimes there are hidden quantities that are secretly always constant, or slightly weaker, are always moving in one direction, even though the situation in the problem itself seems to display little structure. For example, if we have a sequence of numbers defined by $$2a_{n+2} = a_{n+1} + a_n$$, then without even studying the sequence, we may note that $$2a_{n+2} + a_{n+1} = 2a_{n+1} + a_n$$; in other words, the sequence $$b_n = 2a_{n+1} + a_n$$ is constant, so without even analysing the sequence $$(a_n)$$, we know that the only possible limit could be $$(2a_1 + a_0)/3$$.

When the problem concerns some kinds of situation that plays out on a square grid, or on some graph, it is often a good idea to consider *colourings* to try to analyse the situation. This can sometimes turn complicated seeming problems into an almost trivial remark. For example, dominoes can't cover a chess board with two opposite corners removed, simply because the number of white and black squares is no longer equal. However, without the colouring, this is not easy to see at all.

## 12.2 Examples

**Example 12.3.** Let $$n + 2$$ integers be given. Show that there are two numbers of which either their sum or their difference is divisible by $$2n$$.

**Solution:** Consider the $$2n$$ different residue classes modulo $$2n$$ and group them together in the following way:

$$\{0\}, \{1, 2n - 1\}, \{2, 2n - 2\}, \dots, \{n - 1, n + 1\}, \{n\}.$$

In total we have made $$n + 1 < n + 2$$ groups, so by the pigeonhole principle, at least one of these groups must contain at least two numbers. If any two numbers agree modulo $$2n$$, we are done. If not, then the group containing at least two numbers must have been of the form $$\{k, 2n - k\}$$. But then the sum of these two numbers is a multiple of $$2n$$ and the result is proved. $$\triangle$$

**Example 12.4.** Let $$G$$ be a finite directed graph with the property that for any two vertices $$v$$ and $$w$$ there is a path either $$v \to w$$ or a path $$w \to v$$. Show that there must be a vertex that can be reached from any other vertex.

**Solution:** Suppose that such a vertex does not exist. Now let $$v$$ be the vertex that can be reached from the greatest number of other vertices. By assumption, there exists some vertex $$w$$ from which we cannot reach $$v$$. However, it must then follow that from $$v$$ we can reach $$w$$ instead. We claim that $$w$$ can now be reached from more vertices than $$v$$, which would yield a contradiction. Indeed, through $$v$$, the vertex $$w$$ can be reached from all vertices from which $$v$$ can be reached, and additionally $$w$$ can be reached from $$v$$; thus strictly more. This completes the proof. $$\triangle$$

**Example 12.5.** Given a triple of numbers, a step consists of choosing two of these, say $$a$$ and $$b$$, and replacing them by $$(a + b)/\sqrt{2}$$ and $$(a - b)/\sqrt{2}$$. Can we turn the triple $$(1, \sqrt{2}, 1 + \sqrt{2})$$ into the triple $$(2, 2, \sqrt{2})$$ through a sequence of such steps?

**Solution:** We claim that the sum of the squares of the numbers is invariant throughout the process. Indeed, if we start with the triple $$(a, b, c)$$ and pick the numbers $$a$$ and $$b$$, we may compute that

$$\begin{aligned}
\left(\frac{a + b}{\sqrt{2}}\right)^2 + \left(\frac{a - b}{\sqrt{2}}\right)^2 + c^2 &= \frac{a^2 + 2ab + b^2}{2} + \frac{a^2 - 2ab + b^2}{2} + c^2 \\
&= a^2 + b^2 + c^2.
\end{aligned}$$

One checks that for the first given triple the sum of squares equals $$6 + 2\sqrt{2}$$, whereas for the latter it equals $$10$$. Therefore, such a sequence of steps cannot exist. $$\triangle$$

## 12.3 Exercises

**Problem 12.1.** *Prove that at every party with at least two people, there exist two guests who know the same number of other people.*

**Problem 12.2.** *Let $$n \geqslant 1$$. Prove that a square $$2^n \times 2^n$$-grid with one corner removed can be tiled by L-triominos, which are three connected unit squares in an L-shape.*

**Problem 12.3.** *Consider a sequence of $$2023$$ ones and $$2024$$ zeroes. A move consists of deleting two numbers and writing a new one; if we deleted the same number twice, we must write a $$0$$, otherwise we must write a $$1$$. Do we always end up with the same digit in the end?*

**Problem 12.4.** *Consider a table with $$2023$$ cards with the numbers $$1, \dots, 2023$$. A move consists of taking two cards with, say, the numbers $$p$$ and $$q$$, and replacing them by the single card containing the number $$pq + p + q$$. Which possible values can appear on the final card?*

**Problem 12.5.** *Three players are sitting at a round table with $$3$$, $$4$$ and $$5$$ coins respectively. Each turn, every player either gives two coins to the person to their right, or one coin to the person to their left. The players win if each player ends up with the same number of coins, and they lose if someone runs out of coins. Can they win the game?*

**Problem 12.6.** *Consider a* generalised knight*; this chess piece moves on an infinite chess board always $$p$$ squares in one direction and then $$q$$ in a direction perpendicular to it. Prove that such a generalised knight can only return to its starting square in an even number of moves.*

**Problem 12.7.** *Let $$\alpha > 0$$ be irrational and let $$\epsilon > 0$$. Prove that there exist positive integers $$k$$ and $$n$$ such that $$\lvert k\alpha - n \rvert < \epsilon$$.*

**Problem 12.8.** *Two players play a game with $$2n$$ cards, numbered $$1$$ to $$2n$$. The cards are shuffled and distributed evenly to the two players. The two players take turns putting cards on the table; if one of the players can make the sum of the cards on the table a multiple of $$2n + 1$$, they win the game. Which player has a winning strategy?*

**Problem 12.9.** *Let $$n$$ integers be given. Prove that there exists a non-empty subset of these numbers such that their sum is divisible by $$n$$.*

**Problem 12.10.** *Let $$a_j, b_j, c_j$$ be integers for all $$1 \leqslant j \leqslant n$$ such that for each $$j$$, at least one of the numbers $$a_j, b_j$$ and $$c_j$$ is odd. Show that there are integers $$r, s$$ and $$t$$ such that the expression $$ra_j + sb_j + tc_j$$ is odd for at least $$4n/7$$ different values of $$j$$.*

**Problem 12.11.** *The numbers $$1, 2, \dots, 2025$$ are written on a blackboard. A move consists of replacing two numbers by their absolute difference. Can we reach a situation with only zeroes on the board?*

**Problem 12.12.** *Let $$m, n \in \mathbb{N}$$ and let $$a_0, \dots, a_{mn}$$ be distinct real numbers. Show that there exists either an increasing sequence of length $$m + 1$$ or a decreasing sequence of length $$n + 1$$.*

**Problem 12.13.** *We have a stack containing $$1001$$ stones. A move consists of choosing a stack containing at least $$3$$ stones, tossing one stone out and splitting the stack into two smaller stacks. Can we end up with only stacks containing precisely $$3$$ stones?*

**Problem 12.14.** *Prove that for any $$n \geqslant 2$$, the polynomial $$(1 + X + X^2)^n \in \mathbb{Z}[X]$$ contains at least one even coefficient.*

**Problem 12.15.** *On a party with $$n \geqslant 4$$ people, it turns out that for any four guests, we can either find three guests who do all know each other, or three guests who do all not know each other. Prove that we can divide all the guests over two rooms such that any two people from different rooms do not know each other.*

**Problem 12.16.** *Let $$n \geqslant 1$$ and let $$0 < a_1 < \dots < a_n$$ be real numbers. Prove that the set*

$$\{\pm a_1 \pm a_2 \pm \dots \pm a_n\}$$

*contains at least $$n(n + 1)/2$$ elements.*

**Problem 12.17.** *Let $$n$$ points be given on a circle and draw all possible chords between them. Suppose that no three chords intersect at a common point inside the circle. How many intersection points can we find inside the circle?*

**Problem 12.18.** *On a sheet of paper, a few positive real numbers are written with the property that the sum of all their pair-wise products is equal to $$1$$. Prove that we can erase one of the numbers such that the sum of the remaining numbers is at most $$\sqrt{2}$$.*

**Problem 12.19.** *A group of students satisfies the property that if two students have the same number of friends in the group, then they have no friends in common. Given that at least one pair of students is befriended, prove that there is a student with precisely one friend.*

**Problem 12.20.** *In a group of $$2n$$ people, every person knows at most $$n - 1$$ other people. Prove that we can seat everyone at a round table such that nobody sits next to someone they know.*

**Problem 12.21.** *Consider any set of $$2n$$ points in the plane, precisely half of which are red and half of which are blue. Prove that we can pair up the red and blue points bijectively in such a way that for any two such pairs, the straight line segments connecting the red point and the blue point of the pair do not intersect.*

**Problem 12.22.** *In a group of $$3n$$ people it is known that every person has ever hit at most one other person in the group. Prove that we can find a subgroup of $$n$$ people such that nobody has ever hit anyone else.*

**Problem 12.23.** *Three different schools have $$n$$ students each. It is known that every student has precisely $$n + 1$$ friends outside of his own school. Prove that one can find three students, one from each school, such that they are all friends.*

**Problem 12.24.** *Each of the vertices of an $$n$$-gon is given a stack of coins. Repeatedly, we choose one vertex with at least two coins and distribute one coin to each of its neighbours. It turns out that after precisely $$k$$ steps, we are precisely back in the original configuration. Show that $$n \mid k$$.*

**Problem 12.25.** *A group of $$2024$$ people stand around a large circle. Alice starts with the ball and each turn, a person plays the ball to one of their neighbours, or the person directly opposite them. They play $$2023$$ turns such that every person has had the ball exactly once. How many people can be the last one with the ball?*

**Problem 12.26.** *We are given a grid of $$2023 \times 2023$$ light bulbs, all of which are on. If you touch a bulb, itself and all bulbs in the same row and column will change their state. What is the smallest number of light bulbs we have to touch to turn all bulbs off?*

**Problem 12.27.** *Let $$k \geqslant 1$$. We are given a sequence of $$4k$$ coins, of which precisely $$2k$$ are heads and $$2k$$ are tails. A move consists of swapping any set of adjacent heads with an equal number of adjacent tails. What is the smallest number $$n$$ such that we can be sure to be able to change any such sequence into the sequence starting with $$2k$$ heads in at most $$n$$ moves?*

**Problem 12.28.** *A collection of subsets from $$\{1, 2, \dots, n\}$$ has the property that any two subsets from the collection have non-empty intersection. How large can such a collection be?*

**Problem 12.29.** *Let $$n + 1$$ numbers from the set $$\{1, 2, \dots, 2n\}$$ be given. Prove that one of these numbers is divisible by another.*

**Problem 12.30.** *Can a $$2023 \times 2023$$ board that misses one of its corner pieces be covered by an equal number of horizontal and vertical dominoes?*

**Problem 12.31.** *On each square of a $$9 \times 9$$ grid sits an ant. All at once, every ant moves to a square diagonally adjacent to its current square. What is the minimal number of squares that are now empty?*

**Problem 12.32.** *Consider a set with $$2023$$ positive integers, none of them containing a prime factor exceeding $$23$$. Prove that this set contains four numbers whose product is a fourth power.*

**Problem 12.33.** *Consider an $$n \times n$$ board, some of whose squares are considered sick. If a healthy square borders at least two sick squares, it will become sick too. At the end of the epidemic, the whole board turns out to be sick. How many squares must have been initially sick?*

**Problem 12.34.** *Consider a pawn situated in the origin $$(0, 0)$$ of the plane. A move consists of removing a pawn from a point $$(a, b)$$ and placing a pawn on the points $$(a + 1, b)$$ and $$(a, b + 1)$$, provided these squares are empty. Prove that there will always be at least one pawn at distance at most $$\sqrt{5}$$ from the origin.*

**Problem 12.35.** *A chess player prepares himself for a tournament during the coming $$77$$ days. He will play at least one game each day, but at most $$132$$ games in total. Prove that there is a sequence of consecutive days during which the chess player plays precisely $$21$$ games.*

**Problem 12.36.** *There is a coin placed heads up on every square of an $$m \times n$$ board. A step consists of choosing a coin that is heads up, removing that coin and then flipping over all its neighbours. For which values of $$m$$ and $$n$$ is it possible to remove all coins from the board?*

**Problem 12.37.** *Let $$n_1 < \dots < n_{2000} < 10^{100}$$ be given. Prove that we can split these numbers into two disjoint sets of equal size of which the sum of their elements and the sum of the squares of their elements both agree.*

**Problem 12.38.** *Let $$n$$ be an odd positive integer and colour an $$n \times n$$ board in a chess-board pattern in such a way that all four corners are black. For which $$n$$ is it possible to place down L-triomino's on the board in such a way that all the black squares are covered?*

**Problem 12.39.** *Let nine lines be given that divide a given square into two quadrilaterals whose areas relate as $$2 : 3$$. Prove that three of these lines must intersect in a single point.*

**Problem 12.40.** *For a partition $$\pi$$ of the set $$S = \{1, 2, \dots, 9\}$$, let $$\pi(x)$$ denote the size of the set of $$\pi$$ containing $$x$$. Prove that for any two such partitions $$\pi$$ and $$\pi'$$, there exist $$x, y \in S$$ with $$\pi(x) = \pi(y)$$ and $$\pi'(x) = \pi'(y)$$.*

**Problem 12.41.** *Let $$(x_n)$$ be the sequence defined by $$x_n = n$$ for all $$n \leqslant 2023$$ and $$x_{n+1} = x_n + x_{n-2023}$$ for all $$n \geqslant 2023$$. Prove that this sequence contains $$2022$$ subsequent terms which are all divisible by $$2023$$.*

**Problem 12.42.** *We construct a sequence that starts with $$1, 0, 1, 0, 1, 0, \dots$$ and the next term is always given by the value mod $$10$$ of the sum of the six before it. Prove that $$0, 1, 0, 1, 0, 1$$ never appears in the sequence.*

**Problem 12.43.** *In a group of people, every person has at most three enemies. Prove that we can divide this group over two rooms such that every person has at most one of its enemies with them in the same room.*

**Problem 12.44.** *Let $$k \in \mathbb{N}$$ and consider a regular $$12$$-gon and call one of its vertices special. At each vertex we place a coin, such that only the coin at the special vertex is tails up. A move consists of selecting $$k$$ adjacent coins and flipping all of them around. Can we reach a situation in which one of the neighbours of the special vertex is the only one with a coin that is tails up if $$k = 3$$? What if $$k = 4$$? And $$k = 5$$?*

**Problem 12.45.** *Let a rectangular board be covered completely by $$1 \times 4$$ and $$2 \times 2$$ tiles. Suppose that we remove one $$2 \times 2$$ tile and add one $$1 \times 4$$ tile back in its place. Is it possible for us to still cover the original board?*

**Problem 12.46.** *A pawn on a chess board can move either a square to the right, a square up, or a square to the bottom-left. Can it make a journey across the board, visiting all squares exactly once, and ending up one square to the right of its initial square?*

**Problem 12.47.** *Let $$N$$ be a positive integer. Can a knight make a journey across all squares of a $$4 \times N$$-board, visiting each square exactly once, and return back to its original square?*

**Problem 12.48.** *At $$7$$ of the vertices of a cube we write a $$0$$ and at the last vertex we write a $$1$$. A move consists of choosing a face of the cube and adding $$1$$ to each vertex bounding the face. Can we make the numbers at all vertices equal? Can we make all of them divisible by $$3$$?*

**Problem 12.49.** *On every point $$(a, b) \in \mathbb{Z}^2$$ with $$b < 0$$ we have a pawn. A move consists of letting a pawn jump over another pawn (like in checkers) and to remove the pawn we just jumped over. On which points in $$\mathbb{Z}^2$$ can we get a pawn?*

**Problem 12.50.** *On an infinite chessboard, we have an $$n \times n$$ square of pawns. A move consists of letting a pawn jump over another pawn (like in checkers) and to remove the pawn we just jumped over. For which values of $$n$$ can we end up with only a single pawn left on the board?*

**Problem 12.51.** *A group of $$n$$ players sit around a table, each with one coin. One person starts by giving one coin to the person to their right. Then that person hands two coins to the person to their right. Then that person passes on one coin again, and the next two again, etcetera. Each time someone runs out of money, they leave the table. Find infinitely many values of $$n$$ for which in the end, one person ends up with all the coins.*

**Problem 12.52.** *Consider a polytope with at least five faces such that in every corner, precisely $$3$$ sides meet. Two players take turns colouring one of the faces in their favourite colour. Whoever first manages to colour all three faces that meet in a single corner with their colour, wins. Which player has a winning strategy?*

**Problem 12.53.** *Two players take turns writing zeroes or ones in an empty $$3 \times 3$$ matrix. Player 1 wins if the resulting matrix is invertible; otherwise player 2 wins. Which player has a winning strategy? What if they can write any number during their turn instead?*

**Problem 12.54. (*)** *Let $$V$$ be a finite set of points in the plane, not all on a line. Prove that there exists a line that passes through precisely two points of $$V$$.*

**Problem 12.55. (*)** *Let $$m, n > 1$$ be integers. Alice divides the set of numbers $$\{1, 2, \dots, 2m\}$$ into $$m$$ pairs. Then, Bob chooses one number from each pair and computes their total sum. Prove that Alice can choose the pairs in such a way that Bob cannot hope to get $$n$$ as his final answer.*

**Problem 12.56. (*)** *We are given a finite graph in which every vertex can either be coloured red or blue. A move consists of choosing a vertex and changing its colour and the colour of its neighbours. Suppose that all vertices start red. Prove that it is possible to turn all vertices blue.*

**Problem 12.57. (*)** *Let $$f : \mathbb{N} \times \mathbb{N} \to \{\pm 1\}$$ be a function. Prove that there exists an infinite subset $$V \subset \mathbb{N}$$ such that $$f$$ is constant on $$V \times V$$.*

**Problem 12.58. (*)** *We are given a regular pentagon and we associate to each vertex an integer such that their sum is positive. If $$x, y$$ and $$z$$ are adjacent, we may replace these numbers by $$x + y$$, $$-y$$ and $$y + z$$ respectively. If we continue doing this, will we inevitably end up with a situation in which all numbers are non-negative?*

**Problem 12.59. (*)** *Given a simple graph, we call a set $$S$$ of vertices* covering *if for every vertex, either itself or precisely one of its neighbours is in $$S$$. Prove that any two coverings, if they exist, must have the same size.*

## 12.4 IMC Problems

**Problem 12.60. (1997)** *Suppose that $$F$$ is a family of finite subsets of $$\mathbb{N}$$ with the property that for any $$A, B \in F$$ we have that $$A \cap B \neq \emptyset$$. Is it true that there must be some finite $$Y \subset \mathbb{N}$$ such that for any $$A, B \in F$$ we have that $$A \cap B \cap Y \neq \emptyset$$? What if we additionally suppose that all members of $$F$$ have the same size?*

**Problem 12.61. (1997)** *Let $$X$$ be a set and let $$f : X \to X$$ be a bijective function. Prove that there exist functions $$g_1, g_2 : X \to X$$ such that $$f = g_1 \circ g_2$$ and $$g_1 \circ g_1 = \operatorname{id} = g_2 \circ g_2$$.*

**Problem 12.62. (1999)** *Suppose that $$2n$$ points of an $$n \times n$$ grid are marked. Show that for some $$k > 1$$, one can select $$2k$$ distinct marked points, say $$a_1, \dots, a_{2k}$$, such that $$a_{2i-1}$$ and $$a_{2i}$$ are in the same row for all $$1 \leqslant i \leqslant k$$ and $$a_{2i}$$ and $$a_{2i+1}$$ are in the same column for all $$1 \leqslant i < k$$, and additionally $$a_{2k}$$ and $$a_1$$ are in the same column.*

**Problem 12.63. (1999)(*)** *Let $$S$$ be the collection of all words using only the letters $$x, y$$ and $$z$$. Consider an equivalence relation on $$S$$ given by the relations $$uu \sim u$$ for all $$u \in S$$, and if $$v \sim w$$, then also $$uv \sim uw$$ and $$vu \sim wu$$ for all $$u, v, w \in S$$. Prove that every word in $$S$$ is equivalent to a word of length at most $$8$$.*

**Problem 12.64. (2000)** *Show that the unit square can be partitioned into $$n$$ smaller squares for all $$n \geqslant 6$$. Further, show for any $$d \geqslant 2$$ that there is a constant $$N(d)$$ such that, whenever $$n \geqslant N(d)$$, a $$d$$-dimensional unit cube can be partitioned into $$n$$ smaller cubes.*

**Problem 12.65. (2002)** *A total of $$200$$ students participated in a math olympiad that featured $$6$$ problems. Every problem was solved by at least $$120$$ students. Prove that there are two students who together solved all problems.*

**Problem 12.66. (2003)(*)** *Find all positive integers $$n$$ for which there exists a family $$\mathcal{F}$$ of three-element subsets of $$S = \{1, 2, \dots, n\}$$ satisfying that for any two distinct $$a, b \in S$$, there exists exactly one $$A \in \mathcal{F}$$ containing both $$a$$ and $$b$$, and further satisfying that for any $$a, b, c, x, y, z \in S$$ such that $$\{a, b, x\}, \{a, c, y\}, \{b, c, z\} \in \mathcal{F}$$, then also $$\{x, y, z\} \in \mathcal{F}$$.*

**Problem 12.67. (2004)** *Let $$k \geqslant 2$$ and let $$X$$ be a set of $$\binom{2k-4}{k-2} + 1$$ real numbers. Prove that there exists a monotone sequence $$x_1, \dots, x_k$$ of elements of $$X$$ such that $$\lvert x_{i+1} - x_1 \rvert \geqslant 2\lvert x_i - x_1 \rvert$$ for all $$1 < i < k$$.*

**Problem 12.68. (2006)** *Let $$V$$ be a convex polygon with $$n$$ vertices. Prove that if $$n$$ is divisible by $$3$$, then $$V$$ can be triangulated so that each vertex of $$V$$ is the vertex of an odd number of triangles. Further show that if $$n$$ is not divisible by $$3$$, then $$V$$ can be triangulated so that there are exactly two vertices that are the vertices of an even number of triangles.*

**Problem 12.69. (2008)(*)** *We say a triple $$(a_1, a_2, a_3)$$ of non-negative reals is* better *than another triple $$(b_1, b_2, b_3)$$ if two out of the three inequalities $$a_1 > b_1$$, $$a_2 > b_2$$ and $$a_3 > b_3$$ are satisfied. We call a triple $$(x, y, z)$$ of non-negative reals* special *if $$x + y + z = 1$$. Find all natural numbers $$n$$ for which there is a set $$S$$ of $$n$$ special triples such that for any given special triple, we can find at least one better triple in $$S$$.*

**Problem 12.70. (2009)** *In a town, every two residents who are not friends have a friend in common, and no one is a friend of everyone else. Let us number the residents from $$1$$ to $$n$$ and let $$a_i$$ be the number of friends of the $$i$$-th resident. Suppose that $$\sum_{i=1}^n a_i^2 = n^2 - n$$. Let $$k \geqslant 3$$ be the smallest number of residents who can be seated at a round table in such a way that any two neighbors are friends. Determine all possible values of $$k$$.*

**Problem 12.71. (2011)** *An alien race has three genders: male, female, and emale. A married triple consists of three persons, one from each gender, who all like each other. Any person is allowed to belong to at most one married triple. A special feature of this race is that feelings are always mutual; if $$x$$ likes $$y$$, then $$y$$ likes $$x$$ too. The race is sending an expedition to colonize a planet. The expedition has $$n$$ males, $$n$$ females, and $$n$$ emales. It is known that every expedition member likes at least $$k$$ persons of each of the two other genders. The problem is to create as many married triples as possible to produce healthy offspring so the colony could grow and prosper. Show that if $$n$$ is even and $$2k = n$$, then it might be impossible to create even one married triple. Also show that if $$4k \geqslant 3n$$, then it is always possible to create $$n$$ disjoint married triples, thus marrying all of the expedition members.*

**Problem 12.72. (2013)** *There are $$2n \geqslant 4$$ students in a school. Each week, $$n$$ students go on a trip. After several trips, the following condition was fulfilled: every two students were together on at least one trip. What is the minimum number of trips needed for this to happen?*

**Problem 12.73. (2016)(*)** *Let $$n \geqslant k$$ be positive integers and let $$\mathcal{F}$$ be a family of finite sets with the properties that $$\mathcal{F}$$ contains at least $$\binom{n}{k} + 1$$ distinct sets of size $$k$$, and such that for any two sets $$A, B \in \mathcal{F}$$, their union [sic: written as $$A \cap B$$ in source] also belongs to $$\mathcal{F}$$. Prove that $$\mathcal{F}$$ contains at least three sets with at least $$n$$ elements.*

**Problem 12.74. (2017)** *There are $$n$$ people in a city and each of them has exactly $$1000$$ friends; fortunately, friendship is symmetric. Prove that it is possible to select a group $$S$$ of people such that at least $$n/2017$$ persons in $$S$$ have exactly two friends in $$S$$.*

**Problem 12.75. (2022)(*)** *Let $$n > 3$$ be an integer and let $$\Omega$$ denote the set of all triples of distinct elements of $$\{1, 2, \dots, n\}$$. Let $$m$$ denote the minimal number of colours which suffice to colour $$\Omega$$ so that whenever $$1 \leqslant a < b < c < d \leqslant n$$, the triples $$\{a, b, c\}$$ and $$\{b, c, d\}$$ have different colours. Prove that*

$$\frac{1}{100} \log\log n \leqslant m \leqslant 100 \log\log n.$$

**Problem 12.76. (2023)(*)** *We say that a real number $$V$$ is* good *if there exist two closed convex subsets $$X$$ and $$Y$$ of the unit cube in $$\mathbb{R}^3$$, with volume $$V$$ each, such that for each of the three coordinate planes (that is, the planes spanned by two of the three coordinate axes), the projections of $$X$$ and $$Y$$ onto that plane are disjoint. Find $$\sup\{V \mid V \text{ is good}\}$$.*

</article>

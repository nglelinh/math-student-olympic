---
layout: smo_article
title: "Codes and Olympiads"
title_ru: "Коды и олимпиады"
authors: "S. B. Gashkov"
issue: 23
year: 2019
pages: "145–173"
article_slug: "mp23-codes-and-olympiads"
lang: en
permalink: /en/tap-chi/matpros/mp23-codes-and-olympiads/
---

## § 1. Introduction

> *Applied mathematics is when you look for a solution to a problem, and pure mathematics is when you look for a problem for a solution.*
> — Finn, *Anna and the Black Knight*

Let the reader try to solve at least some of the problems given below on their own. Several of them have appeared in one form or another at various olympiads[^1] (the source is indicated in parentheses, and these problems can be found in [2, 8–11]). What do they have in common?

<div class="textbook-statement" markdown="1">
**Problem 1 (MMO 1954, second round, 10.5).** Consider all ten-digit decimal numbers written using the digits $$1$$ and $$2$$. Partition them into two classes so that the sum of any two numbers from the same class contains at least two digits $$3$$ in its decimal representation.
</div>

<div class="textbook-statement" markdown="1">
**Problem 2 (MMO 1967, second round, 8.3).** To encode telegraph messages, it is required to partition all possible ten-symbol "words" — sequences of ten dots and dashes — into two groups so that any two words in the same group differ in at least three positions. Give a way to construct such a partition, or prove that it does not exist.
</div>

<div class="textbook-statement" markdown="1">
**Problem 3 (West German Olympiad, 1970/71, second round).** In the Mumbo-Yumbo tribe, all names are distinct, consist of the letters A and B, have length $$n$$, and differ from one another in at least three letters. Prove that the tribe has at most $$2^n / (n + 1)$$ members. Can this bound be attained? In the neighbouring ABBA tribe, names differ in at least two letters. Prove that the tribe has at most $$2^{n-1}$$ members. Can this bound be attained?
</div>

<div class="textbook-statement" markdown="1">
**Problem 4.** Call the set of all $$k$$-ary ordered $$n$$-tuples $$(x_1, \ldots, x_n)$$, $$x_i \in \{0, \ldots, k - 1\}$$, the *$$n$$-dimensional $$k$$-ary chessboard*. We say that a rook placed on the square with coordinates $$(x_1, \ldots, x_n)$$ attacks every square $$(x_1, \ldots, x_{i-1}, y, x_{i+1}, \ldots, x_n)$$, $$y = 0, \ldots, k - 1$$, $$i = 1, \ldots, n$$. Denote by $$m(n, k)$$ the minimum number of rooks that attack all squares of the board. Prove that:

a) $$m(2, k) = k$$;

b) (VMO 1971, 9.6, 10.6) $$m(3, k) = \lfloor k^2 / 2 \rfloor$$;

c) $$m(n, k) \leqslant k^n / ((k - 1)n + 1)$$;

d) if $$k$$ is a prime power, then the inequality in (c) becomes an equality for $$n = 1 + k + \cdots + k^i$$, $$i = 1, 2, \ldots$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 5 (Édouard Lucas's magic fan[^2]).** A spectator is asked to think of a number from $$1$$ to $$31$$. The magician asks the spectator to say on which strips of the fan the chosen number appears, and on which ones it does not.

- On the first strip, all odd numbers are written.
- On the second — the numbers $$2, 3, 6, 7, 10, 11, 14, 15, 18, 19, 22, 23, 26, 27, 30, 31$$.
- On the third — the numbers $$4, 5, 6, 7, 12, 13, 14, 15, 20, 21, 22, 23, 28, 29, 30, 31$$.
- On the fourth — the numbers $$8, 9, 10, 11, 12, 13, 14, 15, 24, 25, 26, 27, 28, 29, 30, 31$$.
- On the last strip — all numbers from $$16$$ to $$31$$.

How does the magician guess the chosen number?
</div>

<div class="textbook-statement" markdown="1">
**Problem 6 (Zarankiewicz's theorem[^3]).** Let $$k = k_{a, b}(n, m)$$ be the maximum number of $$1$$s in an $$n \times m$$ table filled with $$0$$s and $$1$$s that does not contain $$a$$ rows and $$b$$ columns whose intersection consists entirely of $$1$$s. Then $$k$$ is at most the largest number satisfying[^4]

$$
n \binom{k/n}{b} \leqslant (a - 1) \binom{m}{b}.
$$
</div>

All these problems belong to an interesting field of modern applied mathematics — *coding theory*. How to solve them will become clear as you read the corresponding sections of this article.

## § 2. What are codes?

> *Initially, his conviction was that what lay before him was indeed a cipher, for it had long been common knowledge that alchemists and necromancers of old frequently employed secret writing: evidently, these seekers of truth sought either to keep secrets from rivals or to hide them from the jealous eyes of the ecclesiastical authorities.*
> — John Glasby, *The Black Mirror*

Any set of binary tuples of length $$n$$ (also called *codewords*) can be called a *binary code* $$C$$ of *block length* $$n$$.[^5] The *distance* between words $$a, b$$ is the number of positions in which these words differ. For example, $$d(a, b) = 3$$ when $$a = (11001)$$, $$b = (00011)$$. Clearly, for any $$a, b, c \in B^n$$ the triangle inequality $$d(a, b) + d(b, c) \geqslant d(a, c)$$ holds, together with two further conditions: $$d(a, b) = d(b, a)$$, and $$d(a, b) = 0$$ only when $$a = b$$. The *minimum distance* of a code $$C$$ is the number $$d(C) = \min_{a, b \in C,\, a \neq b} d(a, b)$$, equal to the minimum distance between distinct codewords. In Problem 3 we are in fact dealing with a code of minimum distance at least $$3$$ and a code of minimum distance at least $$2$$. Problem 2 also involves two codes of distance at least $$3$$. Problem 1 is easily solved once one sees its connection to a code of minimum distance $$2$$.

For error-correcting coding, only codes with distance greater than $$1$$ are of interest. For example, consider the code $$C$$ consisting of all tuples of even *weight*. The *weight* of a tuple is the number of non-zero positions in it. This code (which solves the second half of Problem 3) can be used to detect a single error. Suppose we want to transmit a binary word $$x = (x_1, \ldots, x_{n-1})$$ over an unreliable communication channel. It is known that the received word may contain one error (a flip of a binary symbol $$0$$ or $$1$$ to the opposite one). If we transmit $$x$$ itself, an error cannot be noticed. But if we append to $$x$$ one check symbol $$c_n = x_1 \oplus \cdots \oplus x_{n-1}$$ (where $$\oplus$$ denotes addition modulo $$2$$[^6]) and transmit the encoded word

$$
c = (c_1, \ldots, c_n) = (x_1, \ldots, x_{n-1}, c_n),
$$

then an error is easy to detect, because if no error occurred then $$c_1 \oplus \cdots \oplus c_n = 0$$, whereas if an error occurred this sum equals $$1$$. This code is called a *parity check*.[^7]

A *binary linear code* of length $$n$$ is any set of binary vectors of length $$n$$ such that the componentwise sum modulo $$2$$ of any two vectors in the code always belongs to the code. The number of $$1$$s in the sum modulo $$2$$ of two vectors clearly equals the distance between them. A binary linear code can be viewed as a vector space over the two-element field $$\{0, 1\}$$. The dimension of this space is called the *dimension* of the code. The simplest part of their theory is a reformulation of theorems of linear algebra. Problems 9 and 10 are precisely about linear codes (and their dimensions).

One can consider not only binary codes, but also $$q$$-ary codes for $$q > 2$$. The distance between $$q$$-ary vectors $$x, y$$ is the number $$\rho(x, y)$$ of coordinates in which they differ. When $$q = 2$$ this coincides with the distance defined above, and it satisfies the triangle inequality $$\rho(x, y) \leqslant \rho(x, z) + \rho(y, z)$$. As in the binary case, the *code distance* is the minimum distance between distinct code vectors.

If a code has distance $$d = 2t + 1$$, it can correct up to $$t$$ errors. Indeed, if at most $$t$$ errors occur during the transmission of a codeword $$x$$, we receive a corrupted word $$x'$$ satisfying $$\rho(x', x) \leqslant t$$. From $$x'$$ one can uniquely recover the codeword, because if two distinct codewords $$x, y$$ produced the same word $$z$$ corrupted by at most $$t$$ errors, then by the triangle inequality

$$
2t + 1 = d \leqslant \rho(x, y) \leqslant \rho(x, z) + \rho(y, z) \leqslant 2t,
$$

which is impossible. Recovering the codeword from a corrupted word is called *decoding*.[^8]

If the code distance is $$d$$, the code detects $$d - 1$$ errors (if the received word is a codeword, no errors occurred, since turning one codeword into another requires at least $$d$$ errors, whereas by assumption there are at most $$d - 1$$; if the received word is not a codeword, errors did occur).

For any $$n, d$$, it is interesting to find a $$q$$-ary code of maximum *size*[^9] with block length $$n$$ and distance $$d$$. Denote its size by $$m_q(n, d)$$. For any odd $$d = 2t + 1$$, it is easy to obtain the following upper bound (which yields the solution to the first half of Problem 3 and part (c) of Problem 4):

**Theorem 1 (Hamming–Rao bound,[^10] sphere-packing bound).** *For all $$n, q, d = 2t + 1$$,*

$$
m_q(n, d) \leqslant \frac{q^n}{\displaystyle\sum_{i=0}^{t} \binom{n}{i}(q - 1)^i}.
$$

*In particular, for $$q = 2$$,*

$$
m_2(n, d) \leqslant \frac{2^n}{\displaystyle\sum_{i=0}^{t} \binom{n}{i}}.
$$

*Proof.* It suffices to consider balls of radius $$t$$ centred at the codewords and observe that they are pairwise disjoint, and each consists of $$\sum_{i=0}^{t} \binom{n}{i}(q - 1)^i$$ tuples (each tuple in the ball is uniquely determined by at most $$t$$ positions in which it differs from the centre, and the value in each such position can be chosen in $$q - 1$$ ways). Therefore, the total number of words in all the balls equals

$$
m_q(n, d) \left( \sum_{i=0}^{t} \binom{n}{i}(q - 1)^i \right),
$$

which cannot exceed $$q^n$$ — the total number of $$q$$-ary words of length $$n$$ — whence the desired inequality follows. $$\square$$

Codes that attain this bound are called *perfect* (or *close-packed*, because they generate a perfect packing of the multidimensional $$q$$-ary cube by balls).

A lower sphere-packing bound was given by Gilbert.[^11]

**Theorem 2.** *For all $$n, q, d$$,*

$$
m_q(n, d) \geqslant \frac{q^n}{\displaystyle\sum_{i=0}^{d-1} \binom{n}{i}(q - 1)^i}.
$$

*In particular, for $$q = 2$$,*

$$
m_2(n, d) \geqslant \frac{2^n}{\displaystyle\sum_{i=0}^{d-1} \binom{n}{i}}.
$$

*Proof.* Consider a maximum code with distance $$d$$ (its size is $$m_q(n, d)$$ by definition) and construct a ball of radius $$d - 1$$ centred at each codeword. As shown above, the size of each such ball is $$\sum_{i=0}^{d-1} \binom{n}{i}(q - 1)^i$$. The union of these balls must cover the entire $$q$$-ary cube (an uncovered vertex would be at distance at least $$d$$ from all ball centres, i.e., all codewords, so it could be added to the code without decreasing its distance while increasing its size, contradicting maximality). Therefore

$$
m_q(n, d) \left( \sum_{i=0}^{d-1} \binom{n}{i}(q - 1)^i \right) \geqslant q^n,
$$

whence the desired bound follows.[^12] $$\square$$

The ideas behind the proofs of sphere-packing bounds have long been known in geometry[^13] and are also used in approximation theory.[^14] They also found their way into olympiad problem collections long ago.

<div class="textbook-statement" markdown="1">
**Problem 7.** Prove that at least $$74$$ coins of unit radius can be placed on a table of size $$12 \times 22$$ without overlapping.
</div>

<div class="textbook-statement" markdown="1">
**Problem 8 (first question — MMO 1958, second round, 8.5, 9.4).** Denote by $$a$$ the maximum number of disjoint discs of diameter $$1$$ whose centres lie inside a polygon $$M$$, by $$b$$ the minimum number of discs of radius $$1$$ that cover the entire polygon $$M$$, and by $$c$$ the maximum number of disjoint discs of radius $$1$$ whose centres lie inside $$M$$. Which is larger: $$a$$ or $$b$$? $$b$$ or $$c$$?
</div>

<div class="textbook-statement" markdown="1">
**Problem 9 (MMO 1980, 9.2).** A control panel has several buttons controlling a light board. Pressing any button toggles a certain set of bulbs on the board (each button has its own set of bulbs, and these sets may overlap). Prove that the number of states the board can be in is a power of $$2$$. (Two states are considered different if they differ in the state of at least one bulb.)
</div>

<div class="textbook-statement" markdown="1">
**Problem 10.** A committee drew up $$N$$ lists, and it turned out that for any two lists there is a third list obtained from them by first taking their union and then crossing out everyone who belonged to both lists. Prove that $$N$$ is one less than a power of $$2$$.
</div>

## § 3. Bounds for codes with large distances

> *Yet all his attempts to find the key to the cipher failed one after another, and then Smith realized that he had been clinging to a false premise from the very beginning.*
> — John Glasby, *The Black Mirror*

For binary codes with large distances, the bound of Theorem 1 becomes very crude and can be significantly sharpened. The following statements hold (writing $$m(n, d) = m_2(n, d)$$).

**Lemma 1.** *We have $$m(n, d) \leqslant 2 m(n - 1, d)$$.*

*Proof.* In a code of size $$m(n, d)$$, at least half of the codewords have the same $$n$$-th component ($$0$$ or $$1$$). Dropping it yields a code of size at least $$m(n, d)/2$$ and distance at least $$d$$. $$\square$$

**Lemma 2.** *If $$d$$ is odd, then $$m(n, d) = m(n + 1, d + 1)$$.*

*Proof.* Append one more component to every word of a maximum code of length $$n$$ and distance $$d$$ so that the weight of the resulting word is even (this is the *extended code*). The size does not change, and the distance between any two words becomes even. Since it does not decrease, it is at least $$d + 1$$ (and equals $$d + 1$$ where it was $$d$$). Hence $$m(n, d) \leqslant m(n + 1, d + 1)$$.

Conversely, suppose we have a code of size $$m(n + 1, d + 1)$$. Take two words at distance $$d + 1$$ and choose a coordinate in which they differ. Dropping this coordinate from all words gives a code of size $$m(n + 1, d + 1)$$, length $$n$$, and minimum distance $$(d + 1) - 1 = d$$. Thus $$m(n, d) \geqslant m(n + 1, d + 1)$$, giving the required equality. $$\square$$

**Theorem 3 (Plotkin bound[^15]).**
1. *For $$2d > n \geqslant d$$,*

   $$
   m(n, d) \leqslant 2 \left\lfloor \frac{d}{2d - n} \right\rfloor;
   $$

2. *for $$2d = n$$, we have $$m(n, d) \leqslant 2n$$;*
3. *for odd $$d$$ and $$2d + 1 > n \geqslant d$$,*

   $$
   m(n, d) \leqslant 2 \left\lfloor \frac{d + 1}{2d + 1 - n} \right\rfloor;
   $$

4. *for $$2d + 1 = n$$, we have $$m(n, d) \leqslant 2n + 2$$.*

*Proof.* Consider a maximum code of size $$m = m(n, d)$$ and distance $$d$$, and estimate the sum $$R$$ of pairwise distances between its words. Clearly $$R \geqslant dm(m - 1)/2$$, with equality possible only for *equidistant codes* (whose pairwise distances between words are all equal). If $$h_i$$ denotes the number of codewords whose $$i$$-th component equals $$1$$, then $$R = \sum_{i=1}^{n} h_i(m - h_i)$$ (the number of pairs of words differing in the $$i$$-th component is $$h_i(m - h_i)$$). By the AM–GM inequality, $$h_i(m - h_i) \leqslant m^2 / 4$$, so for integer $$h_i$$ we have $$h_i(m - h_i) \leqslant \lfloor m^2 / 4 \rfloor$$ and $$R \leqslant n \lfloor m^2 / 4 \rfloor$$. Thus

$$
\frac{dm(m - 1)}{2} \leqslant \frac{nm^2}{4}.
$$

Hence, for $$2d > n$$, if $$m$$ is even we get

$$
m \leqslant \frac{2d}{2d - n} \leqslant 2 \left\lfloor \frac{d}{2d - n} \right\rfloor,
$$

and if $$m$$ is odd (using $$h_i(m - h_i) \leqslant (m^2 - 1)/4$$),

$$
m + 1 \leqslant \frac{2d}{2d - n} \leqslant 2 \left\lfloor \frac{d}{2d - n} \right\rfloor.
$$

For $$2d = n$$, by Lemma 1,

$$
m = m(2d, d) \leqslant 2 m(2d - 1, d) \leqslant 4 \left\lfloor \frac{d}{2d - (2d - 1)} \right\rfloor = 4d = 2n.
$$

If $$d$$ is odd, then for $$2d + 1 > n$$, by Lemma 2,

$$
m(n, d) = m(n + 1, d + 1) \leqslant 2 \left\lfloor \frac{d + 1}{2d + 1 - n} \right\rfloor,
$$

and for $$2d + 1 = n$$,

$$
m = m(2d + 1, d) = m(2d + 2, d + 1) \leqslant 4(d + 1) = 2(n + 1). \qquad \square
$$

V. I. Levenshtein[^16] proved (see, e.g., [6, 7, 14]) that equality in these bounds can be achieved if and only if *Hadamard matrices* exist for every order $$n$$ divisible by $$4$$. On Hadamard matrices, see Section 3.1.

<div class="textbook-statement" markdown="1">
**Problem 11 (based on MMO 1993, 10.5).** In a botanical field guide, plants are described by $$100$$ binary traits. A guide is called *good* if any two plants differ in more than half of the traits. Prove that a good guide describes: a) at most $$50$$ plants; b) at most $$34$$ plants.
</div>

<div class="textbook-statement" markdown="1">
**Problem 12.** In a botanical field guide, plants are described by $$128$$ binary traits. A guide is called *exact* if any two plants differ in at least half of the traits. Prove that an exact guide describes at most $$256$$ plants, and show that there exists such a guide containing exactly $$256$$ plants.
</div>

<div class="textbook-statement" markdown="1">
**Problem 13.** (i) (MMO 1948, second round, grades 9–10, problem 4). What is the maximum number of rays that can be drawn from a single point in three-dimensional space so that all pairwise angles between them are obtuse?

(ii) We say that two $$n$$-tuples of numbers $$(a_1, \ldots, a_n)$$ and $$(b_1, \ldots, b_n)$$ form an "obtuse angle" if $$a_1 b_1 + \cdots + a_n b_n < 0$$. Prove that if any two of $$m$$ tuples form an obtuse angle, then $$m \leqslant n + 1$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 14 (VMO 1970, 9.4).** Five $$n$$-digit numbers are formed from the digits $$1$$ and $$2$$ so that any two numbers agree in exactly $$m$$ positions, yet there is no position in which all five numbers agree. Prove that $$2/5 \leqslant m/n \leqslant 3/5$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 15.** From the digits $$0$$ and $$1$$, $$N = 2k + 1$$ distinct $$n$$-digit numbers are formed so that any two agree in exactly $$m$$ positions. Prove that

$$
\frac{m}{n} \leqslant \frac{N + 1}{2N},
$$

and if $$N = 2k$$, then

$$
\frac{m}{n} \leqslant \frac{N}{2(N - 1)}.
$$
</div>

<div class="textbook-statement" markdown="1">
**Problem 16.** From the digits $$0$$ and $$1$$, $$N$$ distinct $$n$$-digit numbers are formed such that there is no position in which all $$N$$ numbers agree. Prove that $$m/n \geqslant 2/N$$.
</div>

### 3.1. Hadamard matrices

> *The golden map was now full of round holes, like Swiss cheese. All of them lay at the nodes of Monsieur Descartes's coordinate grid, though not all nodes were punched out. The result was a strange blend of order and randomness; that is probably what a crisply printed yet encrypted text looks like.*
> — Neal Stephenson, *The System of the World*

Jacques Hadamard (the eminent French mathematician, 1865–1963) arrived at these matrices while solving an extremal problem: among all $$n \times n$$ matrices with entries of absolute value at most $$1$$, find one with maximum determinant. It turned out that if $$n$$ is divisible by $$4$$ (or equals $$2$$), such a matrix consists of $$\pm 1$$, with the inner product of any two distinct rows and any two distinct columns equal to $$0$$. The *inner (dot) product* of two vectors $$x = (x_1, \ldots, x_n)$$ and $$y = (y_1, \ldots, y_n)$$ is $$x_1 y_1 + \cdots + x_n y_n$$. Vectors with zero inner product are called *orthogonal*. Matrices with these properties are called *Hadamard matrices*. It is easy to prove that flipping the sign of every entry in any row turns a Hadamard matrix into another Hadamard matrix.[^17] The same holds for columns. Therefore one sometimes adds to the definition the requirement that the top row and leftmost column consist entirely of $$1$$s.

From the orthogonality of every other row to the top all-ones row it follows that each remaining row has equally many $$+1$$s and $$-1$$s, so $$n$$ is even. In coding theory one uses matrices obtained from Hadamard matrices by replacing $$-1$$ with $$0$$. By replacing $$0$$s and $$1$$s with boys and girls and solving Problem 18, the reader will easily prove that if a Hadamard matrix has size $$n > 2$$, then $$n$$ is divisible by $$4$$.

Ingenious methods have been invented for constructing Hadamard matrices, yet the conjecture that such a matrix of order $$n$$ exists for every $$n$$ divisible by $$4$$ remains unproved.

Here we present only the simplest construction, which builds them for every $$n = 2^k$$. For $$n = 2$$, a Hadamard matrix clearly has the form

$$
A_2 = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}.
$$

Once the $$2^k \times 2^k$$ matrix $$A_{2^k}$$ has been built, the matrix $$A_{2^{k+1}}$$ can be assembled from four $$2^k \times 2^k$$ blocks as follows:

$$
A_{2^{k+1}} = \begin{pmatrix} A_{2^k} & A_{2^k} \\ A_{2^k} & -A_{2^k} \end{pmatrix}.
$$

<div class="textbook-statement" markdown="1">
**Problem 17.** Prove by induction that the constructed sequence of matrices indeed consists of Hadamard matrices.[^18]
</div>

Now the reader can easily solve the last part of Problem 12.

<div class="textbook-statement" markdown="1">
**Problem 18 (VMO 1983, 9.5).** A kindergarten group lined up in pairs, one pair behind another. It turned out that each of the two columns contains equally many boys and girls, and the number of mixed pairs (a girl and a boy) equals the number of remaining pairs. Prove that the number of children in the group is divisible by $$8$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 19 (MMO 1959, second round, 7.5).** Given numbers $$x_i = \pm 1$$, $$i = 1, \ldots, n$$, prove that if $$x_1 x_2 + x_2 x_3 + \cdots + x_{n-1} x_n + x_n x_1 = 0$$, then $$n$$ is divisible by $$4$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 20 (MMO 1971, second round, 10.1).** Numbers $$1$$ or $$-1$$ are placed at the vertices of a regular $$n$$-gon. If we rotate it by any angle $$2k\pi / n$$, $$k = 1, \ldots, n - 1$$, multiply the numbers at coinciding vertices, and add all these products, the result is zero. Prove that $$n$$ is the square of an integer.
</div>

As the reader can now guess, Problem 20[^19] is in fact also about Hadamard matrices — more precisely, those with the additional property of being circulant. At the olympiad, contestants were also asked to find all such matrices. The jury did not know the answer, and the problem became known as "Zelevinsky's problem".[^20] Even earlier it was known as Ryser's problem on circulant Hadamard matrices. It remains unsolved to this day.

### 3.2. Equidistant constant-weight codes

Behind this term lies a fairly simple concept that actually appears in the following problem (considered in [4]).

<div class="textbook-statement" markdown="1">
**Problem 21.** Ten sets of $$4$$ elements each are given, such that the union of any two contains exactly $$7$$ elements. How many elements can the union of all ten sets contain? Find all possible values.
</div>

**Answer:** $$1 + 3 \cdot 10 = 31$$ and $$1 + 3 + 3^2 = 13$$.

Let the union of these sets consist of $$m$$ elements. Associating each set with a binary tuple of length $$m$$ having $$4$$ ones in the positions corresponding to the elements of the set, we obtain a set of vertices of the $$m$$-dimensional binary cube lying in its fourth layer (i.e., of weight $$4$$). The problem statement says that any two sets intersect in exactly $$1$$ element (so their symmetric difference has $$6$$ elements; note that the original Russian text writes pairwise distance $$7$$ as a slip for union size $$7$$). Codes lying in a single layer (consisting of tuples of equal weight) are called *constant-weight codes*, and codes whose pairwise distances between any two codewords are equal are called *equidistant codes*. Describing all equidistant constant-weight codes is an extremely difficult problem.

<div class="textbook-statement" markdown="1">
**Problem 22.** Prove that a maximum equidistant code of length $$n = q^2 + q + 1$$, weight $$q + 1$$, and distance $$2q + 1$$ (i.e., $$2q$$) has size at most $$q^2 + q + 1$$. Equality holds if and only if a projective plane of order $$q$$ exists.
</div>

## § 4. The simplest example of a single-error-correcting code

> *Everything should be made as simple as possible, but not simpler.*
> — Albert Einstein

Claude Shannon[^21] put forward the idea of noise-resistant (error-correcting) coding. Consider an example of a single-error-correcting code (the simplest non-trivial special case of a Hamming code). Suppose we need to transmit a binary word $$(x_1, x_2, x_3, x_4)$$. Append to it the check symbols $$x_5 = x_1 + x_3 + x_4$$, $$x_6 = x_1 + x_2 + x_4$$, $$x_7 = x_1 + x_2 + x_3$$ (here $$+$$ denotes addition modulo $$2$$; the symbols $$x_1, x_2, x_3, x_4$$ are called *information symbols*). The procedure of computing the check symbols from the information symbols and assembling them into a codeword (encoded message) is called *encoding* (the same term refers to the mapping itself).

In matrix language, in this example encoding reduces to multiplying a matrix $$M$$ by the transposed vector $$(x_1, x_2, x_3, x_4)^T$$ (a column vector):

$$
\begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
1 & 0 & 1 & 1 \\
1 & 1 & 0 & 1 \\
1 & 1 & 1 & 0
\end{pmatrix}
\begin{pmatrix}
x_1 \\ x_2 \\ x_3 \\ x_4
\end{pmatrix}
=
\begin{pmatrix}
x_1 \\ x_2 \\ x_3 \\ x_4 \\ x_5 \\ x_6 \\ x_7
\end{pmatrix}.
$$

We transmit the encoded message $$c = (x_1, \ldots, x_7)$$ and receive the noisy message $$r = c + e$$, where $$e = (e_1, \ldots, e_7)$$ is the *error vector*. In our example it has weight $$1$$, since by assumption an error (if one occurs) affects only one position. For instance, suppose $$e = e_3 = (0, 0, 1, 0, 0, 0, 0)$$. Then

$$
r = c + e = (c_1, c_2, c_3 + 1, c_4, c_5, c_6, c_7) = (c_1, c_2, \bar{c}_3, c_4, c_5, c_6, c_7),
$$

where $$\bar{0} = 1$$, $$\bar{1} = 0$$. In this case, $$3$$ is the *error position*. To determine the error position (and thus find the error itself), one computes the *check sums*:

$$
\begin{aligned}
S_1 &= r_1 + r_3 + r_4 + r_5, \\
S_2 &= r_1 + r_2 + r_4 + r_6, \\
S_3 &= r_1 + r_2 + r_3 + r_7.
\end{aligned}
$$

These sums are illustrated visually in Fig. 1 of the original article (three overlapping circles $$S_1, S_2, S_3$$: the common centre contains $$r_1$$, the pairwise overlaps contain $$r_4, r_3, r_2$$, and the outer regions contain $$r_5, r_6, r_7$$). Each sum lies inside its own circle. In matrix terms, this procedure is equivalent to multiplying a matrix by a vector:

$$
\begin{pmatrix}
1 & 0 & 1 & 1 & 1 & 0 & 0 \\
1 & 1 & 0 & 1 & 0 & 1 & 0 \\
1 & 1 & 1 & 0 & 0 & 0 & 1
\end{pmatrix}
\begin{pmatrix}
r_1 \\ r_2 \\ r_3 \\ r_4 \\ r_5 \\ r_6 \\ r_7
\end{pmatrix}
=
\begin{pmatrix}
S_1 \\ S_2 \\ S_3
\end{pmatrix}.
$$

This matrix $$H$$ is called the *parity-check matrix* of the code. In compact notation, multiplying $$H$$ by $$r^T$$ is written $$S = H r^T$$ (where $$S$$ is the column vector $$(S_1, S_2, S_3)^T$$).

Note that $$H$$ is chosen so that $$H c^T = 0$$ (where $$0$$ is the zero column vector) for every codeword $$c$$. This can be verified directly (even without matrix notation, simply by substituting the expressions for $$x_5, x_6, x_7$$ in terms of $$(x_1, x_2, x_3, x_4)$$ into $$S_1, S_2, S_3$$). In matrix notation it is equally easy to see: $$M$$ has the block form

$$
\begin{pmatrix} E \\ A \end{pmatrix},
$$

where $$E$$ is the $$4 \times 4$$ identity matrix[^22] and $$A$$ is a $$3 \times 4$$ matrix. The matrix $$H$$ is formed from the same submatrix $$A$$ and the $$3 \times 3$$ identity submatrix, so

$$
H c^T = A \cdot (x_1, x_2, x_3, x_4)^T + E \cdot (x_5, x_6, x_7)^T = A \cdot (x_1, x_2, x_3, x_4)^T + (x_5, x_6, x_7)^T = 0^T,
$$

because from

$$
M \cdot (x_1, x_2, x_3, x_4)^T = (x_1, x_2, x_3, x_4, x_5, x_6, x_7)^T
$$

we have

$$
A \cdot (x_1, x_2, x_3, x_4)^T = (x_5, x_6, x_7)^T.
$$

Using the easily verified properties of matrix multiplication and addition, we obtain

$$
S = H r^T = H(c^T + e^T) = H e^T = H_i,
$$

where $$e$$ is the vector with a single $$1$$ in the $$i$$-th position and $$H_i$$ is the $$i$$-th column of $$H$$ (this equality can also be checked directly by substituting $$r_j = c_j + e_j = x_j + e_j$$ into $$S_i$$). Now observe that all columns of $$H$$ are distinct and non-zero.[^23] Hence the column $$H_i$$ uniquely determines its index $$i$$, i.e., the error position. If there was no error, then clearly $$S = H r^T = H c^T = 0$$, which can be checked by comparing $$S$$ with the zero column vector (if $$S \neq 0$$, an error certainly occurred). To look up the error position from the computed vector $$S$$ (called the *syndrome*), one can prepare a table containing the error positions, say in binary. This table has eight rows indexed by binary tuples of length $$3$$; if there is no error, the index is taken to be zero.

If the parity-check matrix has the form

$$
\begin{pmatrix}
1 & 1 & 1 & 1 & 0 & 0 & 0 \\
1 & 1 & 0 & 0 & 1 & 1 & 0 \\
1 & 0 & 1 & 0 & 1 & 0 & 1
\end{pmatrix},
$$

then no lookup table is needed, because in this case the syndrome $$S$$ itself coincides with the binary representation of the error position. Of course, the matrix $$M$$ must then be adjusted accordingly.

The code constructed above is a special case of *Hamming codes*, which we consider next. When the codeword length is $$31$$, the construction idea is very close to Problem 5, posed by the French mathematician Lucas back in the 19th century (this will become clear after reading § 5). The following three problems are also closely related to it.

<div class="textbook-statement" markdown="1">
**Problem 23 (from the Moscow olympiad problem bank).** In an $$n$$-element set, $$5n$$ distinct two-element subsets are chosen. Prove that by taking their pairwise unions, one can obtain at least $$45n$$ three-element subsets.
</div>

<div class="textbook-statement" markdown="1">
**Problem 24.** Among $$63$$ coins, find the counterfeit coin in just $$6$$ weighings, given that it is lighter than the genuine coins. In a single weighing you may weigh several coins at once. The weighing plan must be fixed in advance.
</div>

<div class="textbook-statement" markdown="1">
**Problem 25 (MMO 1990, 8.5).** A board of $$64$$ light bulbs is controlled by $$64$$ buttons: each bulb has its own button. In a single test, you may press any subset of buttons simultaneously and record which bulbs light up. What is the minimum number of tests needed to determine completely which bulb is controlled by which button?
</div>

Let us note some properties of the code constructed above. Its size is $$2^4 = 16$$, the sum modulo $$2$$ of any two codewords is again a codeword (i.e., the code is linear), and its distance is $$3$$. It cannot be less than $$3$$, or else it could not correct an error; one can also compute it explicitly by noting that $$d(a, b) = d(a + b, 0)$$. Since the code contains the codeword of weight zero (the zero word) and has distance $$3$$, it contains no words of weight $$1$$ or $$2$$. Around each codeword consider the ball of radius $$1$$. Besides its centre, this ball contains $$7$$ binary tuples (vertices of the seven-dimensional binary cube), obtained by flipping exactly one of the seven symbols of the centre.

*(In the original article, p. 160 contains Fig. 2: The seven-dimensional cube.)*

These balls centred at the codewords are disjoint[^24] (have no common vertices) and therefore together contain $$2^4 \cdot 8 = 2^7$$ distinct vertices of the cube, i.e., all of its vertices (the seven-dimensional cube has $$2^7$$ vertices). Such exact coverings of a multidimensional cube by disjoint balls are called *perfect*, and the corresponding codes are called *perfect codes*.

In [4], using only the perfection of this code, it is explained how to uniquely determine the number of code vertices in the third layer of the seven-dimensional cube[^25] (see Fig. 2).

Its *weight spectrum* (the number of words of each given weight) is found there to be:

$$
a_0 = 1, \quad a_1 = 0, \quad a_2 = 0, \quad a_3 = 7, \quad a_4 = 7, \quad a_5 = 0, \quad a_6 = 0, \quad a_7 = 1.
$$

It is also explained there that the codewords of weight $$3$$ determine an interesting combinatorial configuration — a *Steiner triple system*,[^26] and shown that this triple system is isomorphic to the configuration of seven three-point lines in the projective plane on seven points — the so-called *Fano plane*[^27] (Fig. 3 in the original article).

Codes whose vertices all lie on a single layer of the cube are called *constant-weight codes*. Thus the maximum weight-$$3$$ code of block length $$7$$ also has size $$7$$. The codewords of weight $$4$$ likewise define an interesting combinatorial configuration: each specifies a four-element subset of $$\{1, 2, 3, 4, 5, 6, 7\}$$ consisting of the positions of its $$1$$s. This system of seven quadruples forms an example of a *block design* in which every pair of elements belongs to exactly two quadruples.[^28]

These two configurations (block designs) on the third and fourth layers have another interesting property: they are dual to each other, namely, the quadruples of the second design are the complements in $$\{1, \ldots, 7\}$$ of the triples of the first design.

## § 5. The Hamming code

> *Two weekends in a row I came in and found all my data dumped and nothing done. I was furious, because I needed answers, and two weekends had been wasted. Then I said to myself, "Damn it, if the machine can detect an error, why can't it locate where the error happened and correct it?"*
> — Richard Hamming, quoted in J. MacCormick, *Nine Algorithms That Changed the Future*

Let us begin with the binary Hamming code. It can be constructed, for instance, as follows. Let $$n = 2^m - 1$$, $$k = n - m$$, and let $$x_1, \ldots, x_k$$ be the information vector to be encoded. Append check symbols $$x_{k+1}, \ldots, x_n$$ computed by multiplying the column vector $$X = (x_1, \ldots, x_k)^T$$ by the $$(m, k)$$-matrix $$M_n$$ (with $$m$$ rows and $$k$$ columns) whose columns are all possible binary tuples of length $$m$$ containing at least two $$1$$s (there are exactly $$2^m - 1 - m = n - m = k$$ such tuples). Appending $$m$$ further columns each containing exactly one $$1$$ (which may be taken to form the identity matrix) gives an $$(m, n)$$-matrix $$H_n$$ whose columns are all possible non-zero binary tuples of length $$m$$. Just as in § 4, one verifies that every codeword $$x = (x_1, \ldots, x_n)$$ satisfies the matrix equation

$$
H_n x^T = 0.
$$

The matrix $$H$$ (dropping the subscript $$n$$ below) is called the *parity-check matrix* of this code. It not only checks whether a given word $$c$$ is a codeword, but also locates a single error if one occurred. Indeed, just as in § 4,

$$
S = H r^T = H(c^T + e^T) = H e^T = H_i,
$$

where $$e$$ is the error vector with a single $$1$$ in the $$i$$-th position, and $$H_i$$ is the $$i$$-th column of $$H$$. Because all columns are distinct and non-zero, the syndrome vector $$S$$ uniquely identifies the error position.

As in § 4, consider the properties of the constructed code. Its size is $$2^k$$, it is linear, its dimension as a vector space over the two-element field is $$k$$ (since if a basis consists of $$k$$ vectors, the space consists of all $$2^k$$ of their sums, including the empty sum equal to zero by definition), and its code distance is $$3$$ (it cannot be smaller than $$3$$, otherwise it could not correct an error). Since it contains the zero codeword and has distance $$3$$, it has no codewords of weight $$1$$ or $$2$$. Around each codeword consider the ball of radius $$1$$; besides its centre, it contains $$n$$ binary tuples (vertices of the $$n$$-dimensional binary cube). These balls are disjoint and hence contain in total $$2^k \cdot (n + 1) = 2^{k+m} = 2^n$$ distinct vertices of the cube, i.e., all of them. Therefore the Hamming code $$H_n$$ is *perfect* (and *close-packed*), and lies on the sphere-packing bound. Conversely, any maximum code of distance $$3$$ attaining this bound has the same parameters as a Hamming code: if equality holds in $$m(n, 3) \leqslant 2^n / (n + 1)$$, then $$n + 1 = 2^m$$ (otherwise the fraction is not an integer), whence $$m(n, 3) = 2^{n-m}$$. This completely solves Problem 3, and now Problem 26 is easy to solve.

<div class="textbook-statement" markdown="1">
**Problem 26.** Can you always guess a number from $$1$$ to $$2048$$ by asking $$15$$ yes-or-no questions if at most one answer may be wrong? All questions must be prepared in advance.
</div>

Another problem on the same theme:

<div class="textbook-statement" markdown="1">
**Problem 27 [19, p. 120].** Three sages wear hats of two colours. A host puts the hats on them so that each sees the hats of all the other sages, but cannot see his own hat and does not know its colour. On the host's command, they simultaneously name a colour. Each sage must name a colour based only on the colours he sees on the others, though they are allowed to *pass* (decline to guess). The sages win only if at least one of them guesses correctly and none guesses wrong. Before the test, the sages are told the rules and allowed to agree on a strategy. An *optimal strategy* is one that yields the largest number of wins over all possible hat assignments.

a) Propose a strategy for which the sages win in more than half of the cases.

b) Find an optimal strategy and prove that it is optimal.
</div>

### 5.1. $$q$$-ary Hamming codes

> *I'm a poor girl who's bad at arithmetic! Anything above two immediately becomes higher mathematics for me!*
> — Dmitri Emets, *Tanya Grotter*

In certain cases, perfect $$q$$-ary codes also exist. They can attain the Hamming bound, for example, when $$1 + (q - 1)n = q^m$$. The code then has size $$q^{n-m}$$, where $$n$$ is its block length. Such codes can be constructed whenever a finite field of $$q$$ elements exists.[^29]

A *field* is any set equipped with addition and multiplication satisfying the same laws as rational numbers: commutativity ($$a + b = b + a$$, $$ab = ba$$), associativity ($$(a + b) + c = a + (b + c)$$, $$(ab)c = a(bc)$$), distributivity ($$a(b + c) = ab + ac$$), the identities $$a + 0 = a$$ and $$a \cdot 1 = a$$, and uniquely defined inverse operations of subtraction $$a - b$$ and division $$a/b$$ (for $$b \neq 0$$) satisfying $$(a - b) + b = a$$ and $$(a/b)b = a$$. From algebra it is known that the order (number of elements) $$q$$ of any finite field is a prime power $$q = p^r$$, and for every such $$q$$ there exists a unique[^30] field of order $$q$$, called the *Galois field*[^31] and denoted $$\mathrm{GF}(q)$$. For example, $$\mathrm{GF}(2) = (\{0, 1\}, \oplus, \cdot)$$.

Let us construct codes over $$\mathrm{GF}(q)$$ that generalize the Hamming codes. For each non-zero vector $$v$$ of length $$m$$ over $$\mathrm{GF}(q)$$, consider the set of collinear vectors $$\lambda v$$, where $$\lambda \in \mathrm{GF}(q) \setminus \{0\}$$. Together with the zero vector, this forms a line through the origin in $$\mathrm{GF}(q)^m$$. On each such line (there are $$n = (q^m - 1)/(q - 1)$$ of them, since they share only the origin), choose one non-zero point — for instance, the point whose last coordinate is $$1$$. This is always possible unless all points on the line have last coordinate $$0$$, in which case choose the point whose second-to-last coordinate is $$1$$; if that is also always $$0$$, choose the third-to-last, and so on. This point (and its position vector) is uniquely determined. Every non-zero vector in $$\mathrm{GF}(q)^m$$ is obtained uniquely by multiplying one of these vectors $$v_1, \ldots, v_n$$ by a non-zero field element.

Consider the $$(m, n)$$-matrix $$H_n$$ over $$\mathrm{GF}(q)$$ whose columns are these vectors $$v_1, \ldots, v_n$$. Define the code as the set of all vectors $$c$$ such that $$H c^T = 0$$ (the null space of this matrix). Then $$H_n$$ is the parity-check matrix of this code. The code corrects one error because, as in § 4,

$$
S = H r^T = H(c^T + e^T) = H e^T = e_i H_i,
$$

where $$e$$ is the error vector with a single non-zero symbol $$e_i$$ in the $$i$$-th position, and $$H_i$$ is the $$i$$-th column of $$H$$. Because all columns are distinct and non-zero, and their non-zero scalar multiples are also all distinct, the vector $$S$$ uniquely determines both the error position $$i$$ and its magnitude $$e_i$$. Since $$H_n$$ (after a suitable permutation of columns) contains the $$(m, m)$$ identity submatrix, the dimension of the code (the dimension of the null space) is $$n - m$$, so its size is $$q^{n-m}$$ (the set of all linear combinations of basis vectors over $$\mathrm{GF}(q)$$). Thus the code lies exactly on the sphere-packing bound and is therefore *perfect*. This solves part (d) of Problem 4. The reader can find the solution to part (b) in [2, pp. 165–166].

## § 6. Reed–Solomon codes

> *In Galois Fields, full of flowers, primitive elements dance for hours.[^32]*
> — S. B. Weinstein (*IEEE Transactions on Information Theory*, 1971)

Let $$q > 2$$ be a prime (or prime power). Recall that a *$$q$$-ary linear code* $$C$$ of length $$n$$ and dimension $$k$$ (shortly, an $$[n, k]$$-code) is any $$k$$-dimensional linear subspace $$C$$ of the space $$\mathrm{GF}(q)^n$$ of all $$n$$-dimensional vectors over $$\mathrm{GF}(q)$$. Clearly the code distance of a linear code equals the minimum weight of a non-zero codeword. If an $$[n, k]$$-code has distance $$d$$, it is called an $$[n, k, d]$$-code.

The simplest construction of *Reed–Solomon codes*[^33] over $$\mathrm{GF}(q)$$ (RS-codes for short) is as follows. Let $$k < n \leqslant q$$. Associate with each vector $$a = (a_0, \ldots, a_{k-1}) \in \mathrm{GF}(q)^k$$ the polynomial

$$
a(x) = a_0 + a_1 x + \cdots + a_{k-1} x^{k-1}
$$

of degree at most $$k - 1$$ over $$\mathrm{GF}(q)$$. Let $$x_1, \ldots, x_n \in \mathrm{GF}(q)$$ be distinct elements of the field. Consider the (linear) map $$l \colon \mathrm{GF}(q)^k \to \mathrm{GF}(q)^n$$ defined by

$$
l(a) = (a(x_1), \ldots, a(x_n)) \in \mathrm{GF}(q)^n.
$$

The image $$l(\mathrm{GF}(q)^k) \subset \mathrm{GF}(q)^n$$ of this map is a linear code $$C$$ called an *RS-code*. Since $$n > k$$, a polynomial $$a(x)$$ of degree at most $$k - 1$$ is uniquely determined by its values at $$n$$ points, so $$l \colon \mathrm{GF}(q)^k \to C$$ is bijective. Hence $$C$$ has size $$q^k$$ and dimension $$k$$. Its code distance satisfies $$d(C) \geqslant n - k + 1$$, because for any non-zero polynomial $$a(x)$$ of degree at most $$k - 1$$, the vector $$(a(x_1), \ldots, a(x_n)) \in C \subset \mathrm{GF}(q)^n$$ has weight at least $$n - k + 1$$, as such a polynomial has at most $$k - 1$$ roots.

In fact $$d(C) = n - k + 1$$, because by the *Singleton bound*, every $$[n, k]$$-code satisfies $$d(C) \leqslant n - k + 1$$. Codes achieving this bound are called *maximum-distance separable* (MDS) codes. RS-codes are MDS codes; non-trivial binary codes never attain this bound.

The corresponding theorem can also be stated as follows (for the definition of $$m_q(n, d)$$, see § 2):

**Theorem 4 (Singleton bound,[^34] or projection bound).**

$$
m_q(n, d) \leqslant q^{n - d + 1}.
$$

*Proof.* It suffices to project all $$q^k$$ codewords onto the subspace $$\mathrm{GF}(q)^{k-1}$$ by replacing the last $$n - k + 1$$ coordinates with zeros while keeping the first $$k - 1$$ coordinates unchanged. By the pigeonhole principle, two codewords must have the same projection, i.e., they agree in the first $$k - 1$$ coordinates, so the distance between them is at most $$n - k + 1$$. Thus $$d \leqslant n - k + 1$$ (and this holds equally for non-linear codes of size greater than $$q^{k-1}$$). $$\square$$

Problems 28 and 29 now follow immediately.

<div class="textbook-statement" markdown="1">
**Problem 28.** On an $$n$$-dimensional $$k$$-ary chessboard, $$k^m + 1$$ rooks are placed. Prove that there exist two rooks whose coordinates differ in at most $$n - m$$ positions. In particular, if $$m = n - 1$$, then two rooks attack each other.
</div>

<div class="textbook-statement" markdown="1">
**Problem 29.** If $$k$$ is a prime power and $$n > m + 1$$, then in Problem 28 one can place $$k^{m+1}$$ rooks so that the coordinates of any two differ in at least $$n - m$$ positions. In particular, if $$m = n - 2$$, then $$k^{n-1}$$ non-attacking rooks can be placed on the $$n$$-dimensional $$k$$-ary chessboard. (For $$n = 2$$ this is obvious.)
</div>

For Problem 30 we give the answer and a hint.

<div class="textbook-statement" markdown="1">
**Problem 30.** You enter a room containing a chessboard on which some squares hold pieces (or checkers). You are told the coordinates of one square on the board and asked to convey that square to your friend, who will enter the room after you. Removing a piece or placing a piece on an empty square counts as one move. After leaving the room you cannot meet or contact your friend, and the position on the board will not change before your friend enters. However, before you enter the room you may agree on a joint strategy with your friend. What is the minimum number of moves needed to accomplish the task?
</div>

**Answer:** one move suffices.

*Hint.* The coordinates of a square can be "encoded" by a binary tuple of length $$6$$. The arrangement of pieces on the board is determined by a binary tuple of length $$64$$. Use the parity-check matrix of the linear $$[64, 58]$$-code, i.e., the Hamming code extended by adding the zero column. This is a binary $$(6, 64)$$-matrix with all columns distinct (one may drop the zero column and use the $$(6, 63)$$ parity-check matrix of the ordinary Hamming code). Multiplying the length-$$64$$ binary tuple by this matrix, one can obtain any prescribed target vector by flipping at most one bit. Choose that target vector to "encode" the desired square.

One more problem on the same theme:

<div class="textbook-statement" markdown="1">
**Problem 31 [19, p. 121].** A spy sent to a foreign country can communicate with Headquarters only via a local radio station that broadcasts one $$255$$-bit message every day. The spy has access to the message before broadcast, but all he can do is flip one bit of the message (or leave it unchanged). How many bits of information can the spy transmit to Headquarters each day? (Of course, he may and should agree on the encoding/decoding scheme with Headquarters in advance.)
</div>

## § 7. Zarankiewicz's theorem and decoding

> *Hamilton opened the book at random and saw that it appeared to be a compendium of the wildest ideas...*
> — Richard Tierney, *A Cry in the Dark*

A code $$C$$ of block length $$n$$ is called *$$(e, l)$$-list-decodable* if for every word $$y$$ of length $$n$$, the Hamming ball $$B(y, e)$$ of radius $$e$$ centred at $$y$$ contains at most $$l$$ codewords, i.e., $$\lvert B(y, e) \cap C \rvert \leqslant l$$. Sudan and Guruswami[^35] [18] proved[^36] the following theorem.

**Theorem 5.** *Every $$(n, k, d)$$-code is $$(e, n(d - e))$$-list-decodable for $$e < n - \sqrt{(n - d)n}$$. In particular, every $$RS(n, k)_q$$-code is $$(e, n(d - e))$$-list-decodable for $$e < n - \sqrt{(k - 1)n}$$.*

*Proof.* Clearly

$$
n - d = \sqrt{n - d}\sqrt{n - d} < \sqrt{(n - d)n} \quad \text{and} \quad n - \sqrt{(n - d)n} \geqslant \frac{d}{2},
$$

since

$$
n - \frac{d}{2} = \frac{n + (n - d)}{2} \geqslant \sqrt{(n - d)n}
$$

by the AM–GM inequality.

Theorem 5 follows from Zarankiewicz's theorem (Problem 6). Let $$c_j \in B(y, e) \cap C$$, $$j \leqslant m$$, be all codewords lying in the ball $$B(y, e)$$, where $$y = (y_1, \ldots, y_n)$$ is an arbitrary word of length $$n$$ over the code alphabet. We must show that $$m \leqslant n(d - e)$$.

Define an $$(n, m)$$-matrix $$A$$ of $$0$$s and $$1$$s by setting $$a_{i, j} = 1 \Leftrightarrow y_i = c_{j, i}$$, where $$c_{j, i}$$ is the $$i$$-th coordinate of $$c_j$$. Since for any distinct $$j_1, j_2$$ the minimum code distance gives $$d(c_{j_1}, c_{j_2}) \geqslant d$$, these two vectors agree in at most $$n - d$$ coordinates; hence columns $$j_1$$ and $$j_2$$ of $$A$$ share at most $$n - d$$ common $$1$$s. Thus $$A$$ contains no $$(n - d + 1, 2)$$ all-ones submatrix. By Zarankiewicz's theorem, the number $$k$$ of $$1$$s in $$A$$ satisfies

$$
n \frac{\frac{k}{n}\left(\frac{k}{n} - 1\right)}{2} \leqslant \frac{m(m - 1)(n - d)}{2},
$$

whence

$$
k(k - n) \leqslant nm(m - 1)(n - d).
$$

The words $$y$$ and $$c_j$$ agree in at least $$t = n - e > \sqrt{(n - d)n}$$ positions, since $$d(c_j, y) \leqslant e$$, so each column of $$A$$ has at least $$t$$ ones, giving $$k \geqslant mt$$. We may assume $$k > n$$, otherwise

$$
m < \sqrt{\frac{n}{n - d}} \leqslant \sqrt{n} \leqslant n(d - e).
$$

Therefore

$$
mt(mt - n) \leqslant k(k - n) \leqslant m(m - 1)n(n - d),
$$

whence

$$
m^2 t^2 - mnt \leqslant m(m - 1)n(n - d).
$$

Thus

$$
m^2 (t^2 - n(n - d)) \leqslant mn(t - n + d),
$$

$$
m \leqslant \frac{n(t - n + d)}{t^2 - n(n - d)} \leqslant n(t + d - n) = n(d - e) < n^2.
$$

The theorem is proved. $$\square$$

## § 8. Alphabetic coding

> *The alphabets grew more familiar, and now, besides letters, digits began to appear too — in orders I did not immediately recognize.*
> — Scarlett Thomas, *The End of Mr. Y*

Coding theory is a vast subject closely connected with algebra, number theory, combinatorics, graph theory, probability theory, and information theory. It is not limited to error-correcting codes. An important branch is *alphabetic coding*, used not for error correction but, for example, for text compression[^37] and, in former times, for encryption.[^38] The so-called *genetic code*[^39] can also be viewed as an alphabetic coding scheme. Problems 32, 33, and 34 belong to this area.

<div class="textbook-statement" markdown="1">
**Problem 32 (MMO 1962, second round, 9.5).** Given $$2^n$$ finite sequences of $$0$$s and $$1$$s such that none is a prefix (beginning) of any other, prove that the sum of their lengths is at least $$n \cdot 2^n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 33.** In the family tree of Prince Rurik, none of his descendants had more than $$k$$ sons. On the prince's birthday anniversary, all $$n$$ young princes gathered together and computed the total length of their branches in the family tree. Prove that this total turned out to be at least $$n \log_k n$$.
</div>

<div class="textbook-statement" markdown="1">
**Problem 34 (MGU Mechanics and Mathematics student olympiad).** In a list of $$n$$ words formed from a $$k$$-letter alphabet, such that no word is a prefix of another, let $$n_l$$ be the number of words of length $$l$$ ($$l = 1, 2, \ldots, m$$). Prove that $$n_1 / k + \cdots + n_m / k^m \leqslant 1$$. Equality can hold.[^40]
</div>

Problem 32 is really about the average length of an elementary codeword when encoding a $$2^n$$-letter alphabet by a two-letter alphabet. Encoding words of an $$n$$-letter alphabet, say by binary words, consists in replacing each letter by a binary codeword. If no codeword is a prefix of another, the coding is called *prefix* (or *prefix-free*). This condition makes decoding straightforward.[^41] Problem 32 asks for the prefix code of minimum average codeword length.

This problem can be solved in a more general setting, when each letter of the alphabet is assigned a probability $$p_i > 0$$ with $$p_1 + \cdots + p_n = 1$$, and a $$k$$-ary alphabet is used for encoding. Then the average codeword length is $$l_c = p_1 l_1 + \cdots + p_n l_n$$, where $$l_i$$ is the length of the $$i$$-th codeword. Shannon obtained the following lower bound:

**Theorem 6.** *We have $$l_c \geqslant H_k(p_1, \ldots, p_n)$$, where*

$$
H_k(p_1, \ldots, p_n) = -(p_1 \log_k p_1 + \cdots + p_n \log_k p_n)
$$

*is the Shannon entropy.*

The proof will appear shortly; first we note the connection between prefix codes over a $$k$$-ary alphabet and *rooted $$k$$-ary trees*.[^42] These are directed trees in which at most $$k$$ edges leave the root (the unique vertex on level $$0$$) and every internal vertex on level $$i$$, directed to vertices on level $$i + 1$$.

By induction on the level, it is easy to prove that level $$i$$ has at most $$k^i$$ vertices. By definition, every vertex except the root has exactly one incoming edge. Vertices with no outgoing edges are called *leaves*.[^43] Each leaf has a unique path leading to it from the root; denote the number of edges on this path by $$l_i$$, where $$i$$ is the index of the leaf (under an arbitrary numbering). If at each internal vertex we assign distinct labels from the alphabet $$A_k = \{0, \ldots, k - 1\}$$ to its outgoing edges, then the path from the root to leaf $$i$$ corresponds to a word $$w_i$$ of length $$l_i$$ over $$A_k$$ obtained by reading the edge labels starting from the root. The collection of words $$w_i$$ forms the elementary codewords of an alphabetic coding scheme associated with the tree. Clearly this scheme is prefix-free.

The converse is also true: from any prefix coding scheme over a $$k$$-ary alphabet one can construct a rooted tree whose associated scheme is precisely the given one. A rigorous proof proceeds by induction and is left to the reader as an exercise. By virtue of this correspondence between prefix codes and trees, statements about prefix codes can be reformulated as statements about trees. Hence Theorem 6 implies the bounds of both Problem 32 and Problem 33 (which generalizes Problem 32), while Problem 34 is a corollary of Theorem 7:

**Theorem 7 (Kraft's inequality[^44]).** *In a rooted $$k$$-ary tree, let the lengths of all paths from the root to the leaves be $$l_i$$, $$i = 1, \ldots, n$$. Then*

$$
k^{-l_1} + \cdots + k^{-l_n} \leqslant 1.
$$

*Proof.* Imagine that from each leaf $$i$$, treated as a root, there grows a branch shaped like a complete $$k$$-ary tree of height $$l - l_i$$, where $$l = \max_i l_i$$ (a $$k$$-ary tree of height $$h$$ is *complete* if every internal vertex has exactly $$k$$ outgoing edges and all leaves lie on level $$h$$). This branch has $$k^{l - l_i}$$ leaves, and all leaves of the resulting "blossomed" tree form its $$l$$-th level. The total number of leaves is $$k^{l - l_1} + \cdots + k^{l - l_n} \leqslant k^l$$, since level $$l$$ cannot contain more than $$k^l$$ vertices. Dividing both sides by $$k^l$$ completes the proof. $$\square$$

We can now prove Theorem 6. Use the fact that for the function $$\log_k x$$, with a suitable[^45] constant $$K$$, we have the inequality $$\log_k x \leqslant K(x - 1)$$, which has a simple geometric meaning: the graph of the function lies below (except at the point of tangency) its tangent line at $$(x = 1, y = \log_k 1 = 0)$$. Substituting $$x = k^{-l_i} / p_i$$ yields

$$
-l_i + \log_k \left(\frac{1}{p_i}\right) \leqslant K \left(\frac{k^{-l_i}}{p_i} - 1\right),
$$

whence

$$
l_i \geqslant K \left(1 - \frac{k^{-l_i}}{p_i}\right) + \log_k \left(\frac{1}{p_i}\right).
$$

Multiplying by $$p_i$$,

$$
p_i l_i \geqslant K (p_i - k^{-l_i}) + p_i \log_k \left(\frac{1}{p_i}\right).
$$

Summing these inequalities over $$i = 1, \ldots, n$$ gives

$$
\begin{aligned}
p_1 l_1 + \cdots + p_n l_n &\geqslant K(p_1 + \cdots + p_n - k^{-l_1} - \cdots - k^{-l_n}) + p_1 \log_k \left(\frac{1}{p_1}\right) + \cdots + p_n \log_k \left(\frac{1}{p_n}\right) \\
&= K(1 - k^{-l_1} - \cdots - k^{-l_n}) + H_k(p_1, \ldots, p_n) \geqslant H_k(p_1, \ldots, p_n)
\end{aligned}
$$

by Theorem 7. Thus Theorem 6 is proved. $$\square$$

## Acknowledgements

The author thanks A. V. Ustinov and the editorial board referee for helpful advice.

## Footnotes

[^1]: MMO stands for the Moscow Mathematical Olympiad, and VMO for the All-Union Mathematical Olympiad.
[^2]: This problem comes from a book on recreational mathematics published in the 19th century by the French mathematician É. Lucas (1842–1891), author of many beautiful problems and theorems.
[^3]: K. Zarankiewicz (1902–1959) was a Polish mathematician who posed a problem on this topic in the 1950s. The theorem itself first appeared in papers by the Hungarian mathematician P. Erdős (1913–1996). Several olympiad problems that are in fact special cases of this theorem can be found in [4].
[^4]: Below, $$\binom{x}{y}$$ denotes the binomial coefficient (number of combinations of $$y$$ items from $$x$$; another common notation is $$C_x^y$$).
[^5]: A code $$C$$ may be viewed as a subset of the vertices of the $$n$$-dimensional binary cube $$B^n = \{0, 1\}^n$$.
[^6]: By definition, $$x_1 \oplus \cdots \oplus x_n$$ is the remainder when the ordinary sum $$x_1 + \cdots + x_n$$ is divided by $$2$$. Addition modulo $$2$$ differs from ordinary addition only in the identity $$1 \oplus 1 = 0$$.
[^7]: It is often used to verify data integrity: it detects the presence of an error, but neither locates nor corrects it.
[^8]: Decoding is a non-trivial process and is not considered further below.
[^9]: The *size* of a code is the number of elements in it.
[^10]: Richard Hamming (1915–1998), American mathematician; Calyampudi Radhakrishna Rao (b. 1920), Indian mathematical statistician.
[^11]: Edgar Gilbert (1923–2013), well-known American specialist in discrete mathematics (not to be confused with the famous German mathematician David Hilbert, 1862–1943).
[^12]: The Soviet mathematician R. R. Varshamov (1927–1999) slightly refined this bound for linear codes, so it is often called the Varshamov–Gilbert bound.
[^13]: Blichfeldt's inequalities for the packing density of spheres in space; see [15].
[^14]: To establish inequalities between the entropy and capacity of metric spaces.
[^15]: M. Plotkin, American coding theorist, proved this theorem around 1960.
[^16]: Vladimir Iosifovich Levenshtein (1935–2017), renowned Russian coding theorist.
[^17]: Just remember to verify orthogonality of the columns.
[^18]: This construction was proposed even before Hadamard by J. Sylvester (1814–1897), so such matrices are also called Hadamard–Sylvester matrices.
[^19]: Problem 19 is essentially a simplified version of Problem 20 and is close to Problem 18.
[^20]: It was proposed for the olympiad by the well-known mathematician A. V. Zelevinsky (1953–2013), a former IMO medallist and at that time a second-year student.
[^21]: Claude Elwood Shannon (1916–2001), American mathematician and engineer, founder of information theory.
[^22]: A square matrix is called the *identity matrix* if it has $$1$$s on the main diagonal and $$0$$s elsewhere. The main diagonal runs from the top-left corner to the bottom-right corner. Multiplying the identity matrix by a vector leaves the vector unchanged.
[^23]: This is possible because there are exactly $$8$$ distinct binary column vectors of height $$3$$.
[^24]: If balls centred at $$a, b$$ share a vertex $$c$$, then $$d(a, b) \leqslant d(a, c) + d(c, b) \leqslant 2$$, impossible.
[^25]: The $$k$$-th layer of the cube consists of all vertices of weight $$k$$ and clearly contains $$\binom{7}{k}$$ vertices.
[^26]: Jakob Steiner (1796–1863), eminent Swiss geometer.
[^27]: Gino Fano (1871–1951), eminent Italian mathematician.
[^28]: On block designs, see, for example, [4, 14, 16].
[^29]: It is conjectured that no such perfect codes exist when $$q$$ is not a prime power.
[^30]: Up to isomorphism.
[^31]: Évariste Galois (1811–1832), great French mathematician.
[^32]: Original English verse by S. B. Weinstein.
[^33]: Irving Reed (1923–2012) and Gustav Solomon (1930–1996), American coding theorists.
[^34]: Richard Collom Singleton (1928–2007), American coding theorist.
[^35]: Madhu Sudan (b. 1966) and Venkatesan Guruswami (b. 1976), Indian-American computer scientists.
[^36]: In fact they proved substantially more, namely an efficient algorithm that outputs the list of all codewords within distance $$e$$ of any given word.
[^37]: Probably the earliest application for this purpose was Morse code, which can be viewed as an alphabetic coding scheme, albeit neither prefix-free nor uniquely decodable.
[^38]: For example, simple substitution ciphers, the Polybius square, and the Bacon cipher can be viewed as alphabetic coding schemes.
[^39]: Assigning amino acids to triples of symbols from the alphabet A, G, C, T.
[^40]: This problem was given at the olympiad in the 1980s, before there was either a discrete mathematics course or the textbook [17].
[^41]: Of course, instead of prefix codes one can use *suffix* (postfix) codes, where no elementary codeword is the end of another. Less obviously, there exist codes that are neither prefix nor suffix yet are still uniquely decodable.
[^42]: The kind of trees discussed in Problem 33.
[^43]: Also called "pendant vertices".
[^44]: The same inequality for an arbitrary uniquely decodable code has a harder proof and is called McMillan's inequality.
[^45]: The exact formula for $$K$$ is immaterial below (in fact $$K = 1 / \ln k$$).

## References

1. Берлекэмп Э. Р. *Алгебраическая теория кодирования.* М.: Мир, 1971.
2. Васильев Н. Б., Егоров А. А. *Задачи Всесоюзных математических олимпиад.* М.: Наука, 1988.
3. Гальперин Г. А., Толпыго А. К. *Московские математические олимпиады.* М.: Просвещение, 1986.
4. Гашков С. Б. Разностные множества, конечные геометрии, матрицы Заранкевича и экстремальные графы // *Математическое просвещение*. Сер. 3. Вып. 21. М.: МЦНМО, 2017. С. 145–185.
5. Гашков С. Б. Графы-расширители и их применения в теории кодирования // *Математическое просвещение*. Сер. 3. Вып. 13. М.: МЦНМО, 2009. С. 104–126.
6. Левенштейн В. И. Элементы теории кодирования // *Дискретная математика и математическая кибернетика*. Т. 1. М.: Наука, 1974.
7. Мак-Вильямс Ф. Дж., Слоэн Н. Дж. А. *Теория кодов, исправляющих ошибки.* М.: Связь, 1979.
8. Прасолов В. В. и др. *Московские математические олимпиады 1935–1957 гг.* М.: МЦНМО, 2010.
9. Прасолов В. В. и др. *Московские математические олимпиады 1958–1967 гг.* М.: МЦНМО, 2013.
10. Бегунц А. В. и др. *Московские математические олимпиады 1981–1992 гг.* М.: МЦНМО, 2017.
11. Фёдоров Р. М. и др. *Московские математические олимпиады 1993–2005 гг.* / 3-е изд. М.: МЦНМО, 2017.
12. Садовничий В. А., Григорьян А. А., Конягин С. В. *Задачи студенческих математических олимпиад.* М.: МГУ, 1987.
13. Сидельников В. М. *Теория кодирования.* М.: Физматлит, 2008.
14. Таранников Ю. В. *Комбинаторные свойства дискретных структур и приложения к криптологии.* М.: МЦНМО, 2011.
15. Фейеш Тот Л. *Расположения на плоскости, на сфере и в пространстве.* М.: Физматгиз, 1958.
16. Холл М. *Комбинаторика.* М.: Мир, 1970.
17. Чашкин А. В. *Дискретная математика.* М.: Академия, 2012.
18. Guruswami V., Sudan M. Improved decoding of Reed–Solomon and algebraic-geometric codes // *IEEE Trans. Inform. Theory*. 1999. Vol. 45. P. 1757–1767.
19. Winkler P. *Mathematical puzzles: a connoisseur’s collection.* Natick, USA: Taylor and Francis Inc., 2004.

*Sergei Borisovich Gashkov, Faculty of Mechanics and Mathematics, MGU (sbgashkov@gmail.com)*

<p class="mp-credit">Source: S. B. Gashkov, «Коды и олимпиады», <em>Математическое просвещение</em> (Mathematical Enlightenment), series 3, issue 23, 2019, pp. 145–173. MCCME. English translation.</p>

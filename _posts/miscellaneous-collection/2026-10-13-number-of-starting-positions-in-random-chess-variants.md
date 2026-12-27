---
layout:     post
title:      "The Number of Starting Positions in Random Chess Variants"
date:       2026-10-13
categories: blog
permalink:  ":categories/:title/"
series:     miscellaneous
tags:       chess, permutations, combinations
---

## Introduction

Random chess is a variant of chess in which the starting positions of the pieces are randomized. Its goal is to eliminate memorization of traditional opening sequences and force players to find ideas and solutions at the board. This encourage creativity, strategic thinking, and a greater chance for a novel position.

The history of random chess is pretty interesting; refer to this [Wikipedia article](https://en.wikipedia.org/wiki/Chess960#History) for a good summary. Random chess has seen a resurgence in recent decades. Former World Chess Champion [Bobby Fischer](https://en.wikipedia.org/wiki/Bobby_Fischer) worked with former Women's World Chess Champion [Susan Polgar](https://en.wikipedia.org/wiki/Susan_Polgar) to refine the rules of random chess, which later became known as [Chess960](https://en.wikipedia.org/wiki/Chess960). In recent years the world number 1 [Magnus Carlsen](https://en.wikipedia.org/wiki/Magnus_Carlsen) created a new chess league dedicated to Chess960 called the [Freestyle Chess Grand Slam Tour](https://en.wikipedia.org/wiki/Freestyle_Chess_Grand_Slam_Tour). 

There are only so many variations of random chess that one can come up with while maintaining the integrity of the base game of chess. In this post, I will calculate how many unique starting positions each variant of random chess has. It is interesting to see how much each additional rule reduces the number of unique starting positions.

<br>

## Completely Random

Suppose we placed White's and Black's pieces/pawns completely at random on the chess board. How many unique positions are there? If we treated each piece/pawn as unique, then there are 32 pieces/pawns to place into 64 squares. The first has 64 options, the second as 63 options, the third has 62 options, etc. Using the [permutation formula](https://en.wikipedia.org/wiki/Permutation#k-permutations_of_n) this would be

$$
{}_{64}P_{32} = \frac{64!}{(64 - 32)!} \approx 4.82 \times 10^{53}
$$

However, not every piece/pawn is unique. For example, permuting any of the 8 white pawns will result in the same position. Therefore, we need to divide this total by $8!$ to account for the duplicate positions due to pawn permutations. The same goes for all duplicate white pieces and for Black's pawns/pieces.

This is called the [permutation of a multiset](https://www.geeksforgeeks.org/maths/permutations-and-combinations-of-a-multiset/). Suppose we have a multiset with $k$ types of objects. Let $n_i$ be the number of objects of type $i$ in the multiset. Let $n$ be the total number of objects in the multiset. Then the number of **unique permutations** of the multiset is given by the following

$$
\binom{n}{n_1, n_2, \ldots, n_k} := \frac{n!}{n_1! \cdot n_2! \cdot \ldots \cdot n_k!}
$$


Our multi-set includes
- 32 blank squares
- 8 white pawns / 8 black pawns
- 2 white knights / 2 black knights
- 2 white bishops / 2 black bishops
- 2 white rooks / 2 black rooks
- 1 white queen / 1 black queen
- 1 white king / 1 black king

Thus, the number of unique permutations of this multiset is

$$
\binom{64}{32, 8, 2, 2, 2, 2, 1, 1, 8, 2, 2, 2, 2, 1, 1}
=
\frac{64!}{32! \cdot (8! \cdot 2! \cdot 2! \cdot 2! \cdot 1! \cdot 1!)^2} 
\approx
4.63 \times 10^{42}
$$

<!-- 2^{12} \cdot 3^{12} \cdot 5^5 \cdot 7^4 \cdot 11^3 \cdot 13^2 \cdot 17^2 \cdot 19^2 \cdot 23^1 \cdot 29^1 \cdot 31^1 \cdot 37^1 \cdot 41^1 \cdot 43^1 \cdot 47^1 \cdot 53^1 \cdot 59^1 \cdot 61^1 -->

<br>

## Double Shuffle Chess

Placing the pawns/pieces completely at random can result in absurd starting positions. For example, this would include a starting position where both kings are already in checkmate, or pawns starting on the back-rank. To maintain some type of order in the opening of the game, every reasonable random chess variant will impose the following rules
- White's and Black's minor and major pieces must be placed on the first and last rank, respectively.
- White's and Black's pawns must be placed on the row 2 and row 7, respectively.

In [double shuffle chess](https://en.chessbase.com/post/double-shuffle-chess-a-fun-variant-against-fritz-online), White's and Black's pieces (not pawns) are shuffles randomly and independently on their starting row. Therefore, the combinations multiply and the total number of unique starting positions will be

$$
\text{(Unique Permutations of White's Pieces)} \times \text{(Unique Permutations of Black's Pieces)}
$$

Focusing just on White's pieces for a moment, this is another application of the [permutation of a multiset](https://www.geeksforgeeks.org/maths/permutations-and-combinations-of-a-multiset/). Our multiset is
- 2 knights
- 2 bishops
- 2 rooks
- 1 queen
- 1 king

Therefore, the number of starting positions for White is $\binom{8}{2, 2, 2, 1, 1}$. The number of starting position for Black's pieces will be exactly the same. Thus, the total number of starting positions is

$$
\binom{8}{2, 2, 2, 1, 1}^2 = 2^8 \cdot 3^4 \cdot 5^2 \cdot 7^2 = 25{,}401{,}600
$$

<br>

## Transcendental Chess

This variant adds an additional rule to double shuffle chess. It requires that the two White bishops must be on opposite colors. Likewise for Black's two bishops. There are [other rules related to gameplay](https://en.wikipedia.org/wiki/Transcendental_chess), but we are focusing on the number of starting positions.

We will compute this constructively. 
1. Select one of the four light squares for the light-squared bishop
2. Select one of the four dark squares for the dark-squared bishop
3. Compute the sequence of the remaining pieces to be placed in the remaining 6 squares

Steps 1 and 2 _can_ be interpreted as a permutation of a multiset, but it's more typically computed using the [combinations formula](https://en.wikipedia.org/wiki/Combination). Suppose there are $n$ objects and I want to choose $k$ of them such that order does not matter. Then the number of $k$-combinations of those $n$ objects is given by

$$
\binom{n}{k} := \frac{n!}{k! \cdot (n-k)!}
$$

Thus, step 1 and 2 are both $\binom{4}{1}$. Step 3 is again a permutation of a multi-set with 2 knights, 2 rooks, 1 queen, and 1 king. Since all steps are independent of each other, their combinations multiply. Likewise, the calculation for the number of starting positions for Black is identical and independent of White. Thus, the total number of starting positions is given by

$$
\left( \binom{4}{1} \cdot \binom{4}{1} \cdot \binom{6}{2, 2, 1, 1} \right )^2 = 2^{12} \cdot 3^4 \cdot 5^2 = 8{,}294{,}400
$$

<br>

## Chess5040 (Unrestricted Shuffle Chess)

Standard shuffle chess has the same setup rules as double shuffle chess, but White's and Black's pieces are mirrored. Therefore, it's exactly the same calculation as before, but we don't square it.

$$
\binom{8}{2, 2, 2, 1, 1} = 2^4 \cdot 3^2 \cdot 5 \cdot 7 = 5{,}040
$$

<br>

## Chess2880 (Bishop-restricted Shuffle Chess)

Chess2880 has the same setup rules as transcendental chess, but White's and Black's pieces are mirrored. Therefore, it's exactly the same calculation as before, but we don't square it.

$$
\binom{4}{1} \cdot \binom{4}{1} \cdot \binom{6}{2, 2, 1, 1} = 2^6 \cdot 3^2 \cdot 5 = 2{,}880
$$

<br>

## Chess960

Finally, we arrive at Chess960, which seems to be the modern preference of all the random chess variants. The unique part of this rule-set is to enforce restrictions on the placement of the rooks and the king in order to always allow for castling. The rules are as follows (quoted from this [chess.com article](https://www.chess.com/terms/chess960)).

- White's and Black's minor and major pieces must be placed on the first and last rank, respectively.
- White's and Black's pawns must be placed on the row 2 and row 7, respectively.
- White's and Black's position must be mirrored. For instance, if the white queen is on a1, the black queen should be on a8.
- The two bishops of each player must be placed on opposite-color squares.
- The king must be positioned between the two rooks. This means that the king will never be on the a1 or h1 square for White and a8 or h8 for Black.

We will compute this constructively.

1. Select one of the four light squares for the light-squared bishop
2. Select one of the four dark squares for the dark-squared bishop
3. With 6 squares remaining, select two squares for the knights
4. With 4 squares remaining, select a square for the queen
5. There are exactly 3 squares remaining, and this forces the position of the rooks and king as the king must be between the two rooks.

Thus, the total number of starting positions is

$$
\binom{4}{1} \cdot \binom{4}{1} \cdot \binom{6}{2} \cdot \binom{4}{1} \cdot 1
= 2^6 \cdot 3 \cdot 5 = 960
$$
---
title: "What Changes Between 104 and 105? A Guide to Arithmetic Tensors and Joint Constraints"
date: 2026-12-29T00:00:00+08:00
lastmod: 2026-12-29
draft: false
tags: ["Number Theory", "Tensors", "Riemann Hypothesis", "Arithmetic Tensors"]
summary: "What does ζ(2) count? With the help of several language models, I followed that question from a sheet of graph paper to a four-card experiment and a formal proof in Lean."
version: "v1.1-en"
math: false
---

I began with my own picture of natural density. I wanted to see whether I could use it to make sense of the Riemann zeta function.

So I asked several large language models (LLMs) to help me work through the simplest formulas, step by step, and put the picture I had in mind into mathematical terms.

I took the positive integers as a whole and assigned them density 1. Of every two consecutive integers, one is a multiple of 2. Of every three, one is a multiple of 3. The multiples of 2 account for half the integers, the multiples of 3 for a third, and so on.

What comes to mind when you see ζ(2)?

**ζ(2) = 1 + 1/2² + 1/3² + 1/4² + ⋯**

I recognized the fractions. But why was each one squared? If I turned the formula back into a counting problem, what would I be counting?

## How many times does the same pair get counted?

Number the rows and columns of a sheet of graph paper from 1 to 12. Each of the 144 squares represents a pair of numbers.

Shade every square where both numbers are multiples of 3. There are four choices along each axis, 3, 6, 9 and 12. That gives 16 squares out of 144, exactly 1/9, the square of 1/3.

As the grid grows, for any fixed positive integer d, the fraction of squares where both numbers are multiples of d approaches 1/d².

Give each positive integer d its own color and add a layer wherever it applies, even on squares already shaded.

I asked the models to help me write this down and work out what I would be counting more than once if I added all those fractions.

Take the square for 6 and 12. I shade it when I get to 2 and again when I get to 3. Counting 1 and 6 as well, I shade it four times. **Each layer of color marks one common divisor.**

![Both axes run from 1 to 12. Sixteen squares have both coordinates divisible by 3. The marked square (6, 12) has four common divisors.](divisor-grid-en.svg)

The number of layers on each square counts the positive divisors shared by its two numbers. Average the layers over the whole grid and let the grid grow. The average approaches ζ(2). Section 1 of [F-00](https://doi.org/10.5281/zenodo.25595928) gives the starting point for this calculation. I have included a short argument near the end of this essay.

I like being able to point to a square and show someone what the fractions mean.

Try one more square on a larger grid. Which positive divisors do 105 and 210 share?

**1, 3, 5, 7, 15, 21, 35, 105.**

Cover up the last number. Can we still generate the other seven with the same simple rule for multiplication?

That is why, as we move from 104 to 105, the three numbers I care about most are ones we passed long ago — **7, 21 and 35**.

> To go straight to the papers, start with the [opening collection](https://doi.org/10.5281/zenodo.25590517). Both languages, the collected editions and supporting materials are available in the [Arithmetic Tensors community on Zenodo](https://zenodo.org/communities/arithmetic-tensors/records).

## What did all six pairs miss?

Write the three prime factors of 105 on three cards, one each for 3, 5 and 7. Add a fourth card marked 11. The extra prime will let us split the cards into two pairs and see whether we can detect the arrival of 105. Pick any subset and multiply the numbers on the cards you picked. Picking no cards gives 1.

For now, the product must be at most 104.

Every pair works. Even the largest gives only 7 × 11 = 77. But the smallest triple gives 3 × 5 × 7 = 105, so every triple fails.

Now raise the cutoff to 105.

| Cards picked | Products up to 104 | Products up to 105 |
|---|---|---|
| None | 1 | 1 |
| One | 3, 5, 7, 11 | 3, 5, 7, 11 |
| Two | 15, 21, 33, 35, 55, 77 | 15, 21, 33, 35, 55, 77 |
| Three | None | **105** |
| Four | None | None |

Suppose you can only ask me whether two particular cards can be picked together. You could try all six pairs and still have no idea which cutoff I chose.

Can linear algebra tell the difference if we use all four cards?

Split them into two groups. Give each possible choice on the left a row and each choice on the right a column. Write 1 if the combined product fits and 0 otherwise. Here, 3 and 5 are on the left, 7 and 11 on the right. The labels give the product within each group.

| Left × right | 1 | 7 | 11 | 77 |
|---|---:|---:|---:|---:|
| 1 | 1 | 1 | 1 | 1 |
| 3 | 1 | 1 | 1 | 0 |
| 5 | 1 | 1 | 1 | 0 |
| 15 | 1 | **0 → 1** | 0 | 0 |

The change is in the row labeled 15 and the column labeled 7. Their product is 105.

Suppose you wanted to copy as few rows as possible and reconstruct the whole table at home. Which row would you leave out first?

The third row is a copy of the second, so we can leave it out. Now suppose we can multiply each row we keep by a number and add the results. How many rows do we need, at a minimum, to reconstruct the whole table? That number is the **rank** of the matrix.

Read from right to left. In the column labeled 77, only the first row has a 1. No multiple of the second row can give us the first. To make the last row, which has a 0 there, we must give the first row a coefficient of 0. The column labeled 11 then forces the coefficient of the second row to be 0 as well. Now we have no way to make the 1 at the far left.

So we need the last row as well as the first two. We never used the column labeled 7 in this argument. No wonder its changing entry leaves the rank at 3.

There are seven ways to split four cards into two nonempty groups, ignoring swaps of left and right. All four one-against-three splits have rank 2. All three two-against-two splits have rank 3. Every answer stays the same.

**The table remembers the change. Reducing each table to its rank loses it.**

[A-01](https://doi.org/10.5281/zenodo.25588542) asks how this can happen. Why does it take at least four primes? What if we replace 11 with 13?

## Why did 7, 21 and 35 have to wait for 105?

Here is a different task. Circle some cards. Anyone may pick any subset of the circled cards, with one guarantee from you. **Every possible choice must stay within the cutoff.**

To keep 15 available, I have to circle 3 and 5. Can I circle 7 as well?

At 104, I cannot. I might only want to add 7, 21 and 35. But once I circle 7, I also give you permission to take 3, 5 and 7 together. That one choice breaks the rule.

At 105 the circle can grow.

| Cards circled | Products we can freely make |
|---|---|
| 3, 5 | 1, 3, 5, 15 |
| 3, 5, 7 | 1, 3, 5, **7**, 15, **21**, **35**, **105** |

![With cards 3, 5 and 7, multiplying the left layer by 7 gives 7, 21, 35 and 105. Both layers fit in full once the cutoff reaches 105.](product-layers-en.svg)

For the first time, one rule lets us keep 7, 21 and 35 together with 15, no matter which subset of the circled cards we pick.

This is the picture behind the best rank-one approximation in [A-02](https://doi.org/10.5281/zenodo.25595492). Give each card a coefficient for picking it and another for leaving it. Multiply the four chosen coefficients. Any combination of nonzero choices must itself give a nonzero product. If every entry beyond the cutoff must stay zero, that places a restriction on which choices we can offer together.

In the example in the paper, each admissible number d carries weight 1/√d. Inside the circle we can reproduce the weight exactly by multiplying the weights of the chosen cards. Each admissible d we leave out costs 1/d in squared error. Why circle the smallest primes? Replacing a larger prime with a smaller one lowers the product and increases the weight we can keep. The best choice is the smallest two primes at 104 and the smallest three at 105. The minimum squared error drops from 13/35 to 16/105. The difference is precisely the cost of the three old numbers.

**1/7 + 1/21 + 1/35 = 23/105.**

Where is 1/105? The moment 105 enters the problem, the new rule already covers it.

Look again at the second circle. Its eight products are exactly the common divisors of 105 and 210. Now we can see the trouble with covering up 105. To keep the other seven we have to make 3, 5 and 7 available. As soon as we let them combine freely, 105 comes right back.

## How counting led me to tensors

Think back to the grid. I can count squares in order, starting at 1. To find the squares that share a color, though, I need to know about divisibility. How can I see both at once?

Take 12. It is the twelfth positive integer. Written as 2² × 3, it has a 2 in the slot for the prime 2, a 1 in the slot for 3 and zeros everywhere else. To multiply by 5, just add 1 in the slot for 5.

The four cards give us a small version of this representation. Each slot has only two choices, 0 and 1. A table with four such indices is a tensor of order four. Group the indices into two sets and we get the matrix above. Taking sixteen answers in a list and arranging them along four axes with two choices each is a small example of what I mean by moving between dimension and tensor order.

Multiplying by a prime changes one slot. To decide whether we have passed 104, we have to look at all the slots together. I call a condition of this kind a **joint constraint**.

[F-00](https://doi.org/10.5281/zenodo.25595928) traces the question back to natural density. [A-00](https://doi.org/10.5281/zenodo.25588488) explores what happens near the cutoff when we multiply and truncate, or take differences in several prime directions.

It is a question I also pursued in [From Matrix Exponentials to Nonlinear Functions](https://doi.org/10.5281/zenodo.23910676). What comes into focus when we change representations? At what point do we discard information we might need?

I often run into a related question in physics, artificial intelligence and the life sciences. When I can see many individual effects, how do I work out what they can do together? In those fields it can be hard even to tell what I have failed to measure.

That is why I like to practice on the natural numbers. Four cards give me just sixteen possibilities. I can lay them all out and see exactly where information disappears.

## Later, I asked the models to help me read Lean

The four cards got me thinking. Once I understand several conditions individually, what else do I need to know to tell whether they can all hold together?

The same question came up again when I asked the LLMs to help me work through a much longer proof.

What drew me to that proof was something I love about the Riemann zeta function. When the real part of s exceeds 1, we can write ζ(s) as a sum over the positive integers or as an Euler product over primes. Here, in a single function, were the two perspectives I had been trying to bring together.

On November 20, 2026, Levent Alpöge [announced a proof he had developed with Claude](https://alpo.ge/remark.pdf) of the Riemann hypothesis (RH) and the generalized Riemann hypothesis (GRH) for Dirichlet L-functions. They released the formal proof in Lean, a system that lets a computer check mathematical reasoning step by step.

On November 21, the Lean FRO and the Mathlib Initiative issued a [joint statement](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) confirming that the formal statement of the Riemann hypothesis was correct and that the Lean proof established it.

On November 25, Luke Sernau, colleagues at Anthropic and Claude released [a shorter Lean proof](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact) of both results.

I wanted to understand why the authors had chosen each step. How could I find my way through the Lean code well enough to see that?

I asked the LLMs to organize the definitions and theorems in the shorter Lean version, trace which results depended on which others, and explain the steps to me in ordinary mathematical notation. When I got stuck, I would ask for an example small enough to work out on paper. Then I would go back to the source to see which conditions we had lost along the way.

One question stayed with me for a long time.

**Why would anyone studying the distribution of primes need to know how much volume a family of vectors spans?**

Draw two arrows from the origin to integer points on graph paper. If they are not parallel, the area of the parallelogram they span is the absolute value of a nonzero integer. It is at least 1. It is also at most the product of their lengths.

![The integer vectors (2, 0) and (1, 2) span area 4. The product of their lengths, 2√5, bounds that same area.](lattice-area-en.svg)

Suppose the arrows have lengths at most 2 and 3, respectively. The area is at most 6. Now add a divisibility condition requiring the area to be a multiple of 7. The area must be at least 7. The two independent arrows cannot both be that short.

What would be left of that argument if we measured the lengths of one pair of arrows and applied the divisibility condition to a different pair?

In higher dimensions, a discrepancy in a prime sum has to affect the lengths of many vectors. We need enough independent directions. And the volume lower bound from integrality has to apply to **that very family**. With these conditions in place, the leading height terms in the two estimates can cancel, leaving a useful one-sided bound on the prime error. A further analytic argument is needed to exclude zeros.

That is why I gave [V-4](https://doi.org/10.5281/zenodo.25595790) a paper of its own. With the four cards, I had asked which numbers I could keep under the *same rule*. Here I was asking which bounds I could apply to the *same family of vectors*.

The A papers present my work on finite cutoffs. The V papers are my guide to the original authors’ argument, organized around joint constraints and the results each step relies on.

For a closer look, keep the graph paper handy as you read [V-0](https://doi.org/10.5281/zenodo.25595629). [V-1](https://doi.org/10.5281/zenodo.25623234) constructs short forms. [V-2](https://doi.org/10.5281/zenodo.25623307) asks how many independent directions we get. [V-3](https://doi.org/10.5281/zenodo.25623428) obtains a volume lower bound from joint integrality. These meet in V-4. [V-5A](https://doi.org/10.5281/zenodo.25694358) then chooses the ranges needed to extract a one-sided prime error bound. [V-5B](https://doi.org/10.5281/zenodo.25694475) asks why a zero in the right half of the critical strip would leave a trace incompatible with that bound.

## Where to start

- **For the puzzle about 105**, read the 104 and 105 example in the [opening collection](https://doi.org/10.5281/zenodo.25590517) and the opening example in [A-02](https://doi.org/10.5281/zenodo.25595492). The same entry plays a different role in each.
- **For the origins of the project**, start with [F-00](https://doi.org/10.5281/zenodo.25595928). Keep the cards in mind when you encounter rank, error and volume.
- **For the argument about RH**, start with pages 2–7 of [V-7](https://doi.org/10.5281/zenodo.25712649). Continue with pages 9, 12 and 21–26 to follow the argument through the exclusion of zeros. To study the cancellation of the main height, compare page 9 with pages 17–21. For the inputs and scope of verification, see pages 27–30 and [V-6](https://doi.org/10.5281/zenodo.25701094).

## Finding the series on Zenodo

I recommend bookmarking the [Zenodo Community for Tensor Representations of Arithmetic Operations and Joint Constraints](https://zenodo.org/communities/arithmetic-tensors/records). As of December 29, 2026, it contains 13 individual papers and two collections, each in English and Traditional Chinese, for a total of 30 open records. Publication order differs from reading order. Select a title for the English edition or 中 for Traditional Chinese.

| Part | 中文 | Paper or collection |
|---|---|---|
| F-00 | [中](https://doi.org/10.5281/zenodo.25595871) | [From Natural Density to Arithmetic Tensor Operations](https://doi.org/10.5281/zenodo.25595928) |
| A-00 | [中](https://doi.org/10.5281/zenodo.25588462) | [Prime Coordinates and Joint Constraints: Toward Global Estimates](https://doi.org/10.5281/zenodo.25588488) |
| A-01 | [中](https://doi.org/10.5281/zenodo.25588502) | [Unfolding Ranks, Joint Constraints and Weighted Approximation of Integer Cutoff Tensors](https://doi.org/10.5281/zenodo.25588542) |
| A-02 | [中](https://doi.org/10.5281/zenodo.25595381) | [Optimal Rank-One Approximation of Integer Cutoff Tensors under Support Constraints](https://doi.org/10.5281/zenodo.25595492) |
| V-0 | [中](https://doi.org/10.5281/zenodo.25595584) | [Integrality, Generation in Nearly Full Dimension and Global Volume Bounds](https://doi.org/10.5281/zenodo.25595629) |
| V-1 | [中](https://doi.org/10.5281/zenodo.25622754) | [Local Divisibility, Simultaneous Integrality and the Construction of Short Forms](https://doi.org/10.5281/zenodo.25623234) |
| V-2 | [中](https://doi.org/10.5281/zenodo.25623265) | [Near-Spanning with Few Translates](https://doi.org/10.5281/zenodo.25623307) |
| V-3 | [中](https://doi.org/10.5281/zenodo.25623319) | [Joint Integrality and a Global Lower Bound for Volume](https://doi.org/10.5281/zenodo.25623428) |
| V-4 | [中](https://doi.org/10.5281/zenodo.25595723) | [A Common Family, Volume Bounds and Height Cancellation](https://doi.org/10.5281/zenodo.25595790) |
| V-5A | [中](https://doi.org/10.5281/zenodo.25694302) | [From the Star Inequality to a One-Sided Prime Error Bound](https://doi.org/10.5281/zenodo.25694358) |
| V-5B | [中](https://doi.org/10.5281/zenodo.25694430) | [From a One-Sided Prime Error Bound to a Zero-Free Half-Plane](https://doi.org/10.5281/zenodo.25694475) |
| V-6 | [中](https://doi.org/10.5281/zenodo.25694562) | [From Three Arithmetic Foundations to RH — Proof and Scope of Verification](https://doi.org/10.5281/zenodo.25701094) |
| V-7 | [中](https://doi.org/10.5281/zenodo.25712403) | [An Arithmetic Volume Argument for RH and Dirichlet GRH](https://doi.org/10.5281/zenodo.25712649) |
| — | [中](https://doi.org/10.5281/zenodo.25590381) | [Opening Collected Edition](https://doi.org/10.5281/zenodo.25590517) (A-00, A-01) |
| — | [中](https://doi.org/10.5281/zenodo.25595996) | [Phase 2 Collected Edition](https://doi.org/10.5281/zenodo.25596121) (F-00, A-02, V-0, V-4) |

V-7 follows the argument for the generalized Riemann hypothesis for Dirichlet L-functions. Taking the modulus to be 1 gives the Riemann hypothesis. V-7 is a working paper that has not been peer reviewed. Pages 27–29 list the results on which the argument relies.

For the exposition, open the PDF. To follow the calculations or look up a step in Lean, download the ZIP file. It includes a page-matched bilingual edition, figures, finite checks with expected results and an index of the cited Lean source lines. The finite checks help catch errors in specific calculations. Replaying the full formal proof requires a separate verification.

I also recommend Zenodo Communities to anyone writing a series of related papers. A newcomer needs a place to find the preceding and following papers. A reader asking where a particular equation comes from needs a version, a page and sometimes a line number. Bookmark the community for the first purpose and cite the version DOI for the second.

## How I check these ideas

I can ask a language model to compute the average on grids a few hundred squares across. Even if each answer gets closer to ζ(2), I still want to know what happens as new common divisors enter the picture. How can I be sure their combined contribution will not change the answer?

> **One more calculation.** On an N × N grid, each axis has ⌊N/d⌋ multiples of d, where the brackets mean round down. So color d contributes (⌊N/d⌋/N)² layers on average, at most 1/d². For the first K colors, each contribution approaches 1/d² as N grows. All remaining colors together contribute at most 1/(K+1)² + 1/(K+2)² + ⋯. This bound goes to zero as K grows, regardless of the grid size. That is why we can add the individual limits.

One pleasure of working this way is being able to keep asking questions until an intuition I can barely put into words becomes a mathematical question I can check. Sometimes one small table is enough to change my mind.

I chose the research questions, the tensor perspective and the structure of these guides. I used several LLMs to help with derivations, literature searches, source comparisons and code for numerical checks. I also asked different models to check one another’s work. I review and take responsibility for what I publish. Each paper describes its sources and the scope of verification.

## Try changing one card

Replace 11 with 17. Put 3 and 17 on the left and 5 and 7 on the right. When you raise the cutoff from 104 to 105, does the rank stay the same this time?

If you try it, I would love to see your table.

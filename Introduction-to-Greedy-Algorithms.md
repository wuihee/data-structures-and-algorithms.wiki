# Introduction

Greedy algorithms are used to solve some optimization problems. I will be explaining the proofs of the following greedy algorithms in detail:

- Fractional Knapsack Problem
- Interval Scheduling
- Job Sequencing
- Optimal Merge Pattern
- Huffman Coding

## Proving Greedy Algorithms

To show that a greedy solution is indeed optimal we need to prove two things: first, the **greedy choice property**, and second, the **optimal sub-structure property**.

## Fractional Knapsack Problem

Input: ...

Output: ..

### Greedy Choice Property Proof

- Let item $i$ be the item with the maximum value to weight ratio.
- Assume there exists an optimal solution which *does not* contain as much of item $i$ as possible.
- Also assume that the knapsack is full.

Since $i$ has max $\frac{v}{j}$, there must exist item $j$ such that: $\frac{v_j}{w_j}>\frac{v_i}{w_i}$.

- Replace item $j$ of weight $x$ from the bag with item $i$ of weight $x$.
- Change in value: $x*\frac{v_i}{w_i}-x*\frac{v_j}{w_j}=x*(\frac{v_i}{w_i}-\frac{v_j}{w_j})>0$.

Therefore, value of the knapsack increased, which contradicts the assumption that the initial solution was optimal.

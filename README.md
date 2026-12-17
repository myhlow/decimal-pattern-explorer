# 1/998001 Decimal Pattern Explorer

Interactive explorer for the fractions 1/81, 1/9801, 1/998001 and 1/99980001, whose decimals count 0, 1, 2, … in fixed-width blocks and skip exactly one number (8, 98, 998, 9998).

**Live:** https://myhlow.github.io/decimal-pattern-explorer/ (add `?k=2` for 1/9801, `?k=4` for 1/99980001)

## Features

- Every digit computed live by long division, with the period, block count and missing number derived from the result
- Colour map and number grid of a full cycle, with the skip marked; tap any square to read it
- Find any number: its block position and digit position, or why it never appears
- Column-addition view of the series 1/(10^k − 1)² = Σ n / 10^(k(n+1)) showing the carry that removes 10^k − 2
- Single HTML file, no dependencies, works on phones

## Learn the theory

[Mathematical Patterns: The Curious Case of 1/998001](https://malcolmlow.com/2025/08/06/mathematical-patterns-the-curious-case-of-1-998001/)

Built by Malcolm Low for [Techucation](https://malcolmlow.com/). Free to use in classrooms.

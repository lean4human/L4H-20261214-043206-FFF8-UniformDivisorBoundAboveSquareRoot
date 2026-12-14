# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    A Uniform Bound on Divisors in a Fourth-Root Interval Above the Square Root (Erdős Problem 887)

## Original statement

    Does there exist an absolute constant $K$ such that, for every $C>0$, there is a threshold $N_C$ for which every positive integer $n>N_C$ has at most $K$ positive divisors in the open interval $(\sqrt n,\,\sqrt n+C\sqrt[4]{n})$?

## Source or original work

    Paul Erdős and Moshe Rosenfeld, The factor-difference set of integers, Acta Arithmetica 79 (1997), 353–359. Section 4, printed page 358, question 1.

## Definitions and assumptions

    The scale $C$ is real. The bound $K$ and the threshold $N_C$ are natural numbers. The threshold may depend on $C$. Each divisor $d$ is counted once and must satisfy $d\mid n$ and $\sqrt n<d<\sqrt n+C\sqrt[4]{n}$.

## Source attribution

Authors: Paul Erdős, Moshe Rosenfeld

Location: Section 4, printed page 358, numbered question 1 after the paragraph recalling Imre Ruzsa’s question.

Erdős and Rosenfeld posed the uniform-bound question. The discussion following Proposition 4.1 gives a bound depending on the interval coefficient. The construction in Proposition 4.2 gives infinitely many integers with at least four divisors in such an interval for a suitable fixed coefficient.

Previous manuscript commit: `23e6fef4501a8a82cadb114881cfe2200dd5a162`

## 中文题名

平方根右侧四次根尺度内的因子数统一上界（Erdős 第 887 题）

## 中文题面

是否存在一个绝对常数 $K$，使得对每个 $C>0$，都有一个阈值 $N_C$，且每个满足 $n>N_C$ 的正整数在开区间 $(\sqrt n,\,\sqrt n+C\sqrt[4]{n})$ 内至多有 $K$ 个正因子？

## 中文假设

尺度系数 $C$ 为实数。上界 $K$ 和阈值 $N_C$ 为自然数，阈值可以依赖 $C$。每个因子 $d$ 只计一次，且须满足 $d\mid n$ 和 $\sqrt n<d<\sqrt n+C\sqrt[4]{n}$。

## 中文来源说明

Paul Erdős 与 Moshe Rosenfeld，《整数的因子差集合》，《Acta Arithmetica》第 79 卷（1997 年），第 353–359 页。第 4 节，印本第 358 页，第 1 问。

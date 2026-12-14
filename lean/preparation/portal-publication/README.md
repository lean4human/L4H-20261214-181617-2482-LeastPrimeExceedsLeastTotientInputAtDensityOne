# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 456 on strict inequality at natural density one for the least prime and totient divisibility minima

## Original statement

    Does the set $\{n\ge 1 : m_n<p_n\}$ have natural density one?
    
    > Is it true that for almost all $n$, $s_n>m_n$?

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and New Problems and Results in Combinatorial Number Theory, Monographies de L’Enseignement Mathématique 28 (1980). Printed p. 91, Section 9 (Miscellaneous Problems). First question in the totient paragraph following the definition of the two minima.

## Definitions and assumptions

    Let $n$ be a positive integer and let $\varphi$ be Euler’s totient function. Write $m_n=\min\{m\ge 1 : n\mid\varphi(m)\}$. Let $p_n$ be the least prime congruent to $1$ modulo $n$. A set $A$ of positive integers has natural density one if $\lim_{N\to\infty}\#\{1\le n\le N : n\in A\}/N=1$. In the original quotation, $s_n$ denotes $p_n$. Dirichlet’s theorem guarantees the existence of $p_n$, and $n\mid\varphi(p_n)$ guarantees the existence of $m_n$.

## Source attribution

Authors: Paul Erdős, Ronald L. Graham

Location: Printed p. 91, Section 9 (Miscellaneous Problems). First question in the totient paragraph following the definition of the two minima.

David Turturean’s September 2026 manuscript gives a negative answer in Corollary 1.2 via the positive lower density of equality in Theorem 1.1. The accompanying Lean development uses ten literature assumptions.

Previous manuscript commit: `af66ae7caa1848ad25c48d0e553ab7c6a91fbc2b`

## 中文题名

埃尔德什第 456 题：最小同余素数严格超过欧拉函数整除最小输入的自然密度

## 中文题面

满足 $m_n<p_n$ 的正整数 $n$ 所成集合的自然密度是否为一？

> Is it true that for almost all $n$, $s_n>m_n$?

## 中文假设

设 $n$ 为正整数，$\varphi$ 为欧拉函数。记 $m_n=\min\{m\ge 1 : n\mid\varphi(m)\}$。记 $p_n$ 为模 $n$ 同余于 $1$ 的最小素数。若 $\lim_{N\to\infty}\#\{1\le n\le N : n\in A\}/N=1$，则称正整数集合 $A$ 的自然密度为一。原文的 $s_n$ 即此处的 $p_n$。Dirichlet 定理保证 $p_n$ 存在，而 $n\mid\varphi(p_n)$ 保证 $m_n$ 存在。

## 中文来源说明

Paul Erdős 与 Ronald L. Graham，《Old and New Problems and Results in Combinatorial Number Theory》，Monographies de L’Enseignement Mathématique 第 28 卷（1980）。印刷第 91 页，第 9 节“杂项问题”。共同定义两个最小值后的欧拉函数整除段落第一问。

## Mathematical value

Measures whether the least prime in the residue class exceeds the first input whose totient is divisible by the modulus on a set of natural density one.

## 中文价值说明

刻画同余类最小素数严格超过欧拉函数值可被模数整除的最小输入，对正整数模数而言是否具有自然密度一。

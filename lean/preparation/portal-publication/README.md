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

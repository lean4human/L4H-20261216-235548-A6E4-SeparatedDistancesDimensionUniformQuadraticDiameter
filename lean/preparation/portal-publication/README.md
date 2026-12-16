# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s dimension-uniform quadratic diameter conjecture for separated distances

## Original statement

    For every $\varepsilon>0$, does there exist a single threshold $N$ such that for every $n\ge N$ and every positive integer $d$, every qualifying set $A\subseteq\mathbb{R}^d$ with $n$ points satisfies $\operatorname{diam}(A)\ge(1-\varepsilon)n^2$? The proposed asymptotic lower bound is $(1+o(1))n^2$ as $n\to\infty$, with the error uniform over all positive dimensions.

## Source or original work

    Paul Erdős, Some unsolved problems, 1997, printed page 6, Problem 20. Catalogued as Erdős Problem 670. Boon Suan Ho states the dimension-uniform reading in the introduction to his 2026 paper.

## Definitions and assumptions

    Let $d$ be a positive integer and let $A\subseteq\mathbb{R}^d$ be a finite set of $n$ points with the Euclidean distance. For any two distinct unordered pairs $\{a,b\}\ne\{c,e\}$ in $A$, with $a\ne b$ and $c\ne e$, require $\left|\lVert a-b\rVert_2-\lVert c-e\rVert_2\right|\ge 1$. The pairs may share a point. The diameter $\operatorname{diam}(A)$ is the maximum point-to-point distance when $A$ is nonempty.

# List Width Is Free in Realizable PAC Learning

## Abstract

In realizable list learning, a predictor may return $r$ labels and succeeds when the true label is in its list. The $r$-DS dimension $d$ characterizes learnability, but the sharp sample complexity was unknown. The best upper bound was $O(r\\{d+\log(1/\delta)\\}/\epsilon)$. A concurrent lower bound removed the reciprocal-$r$ loss from the dimension term, leaving one factor of $r$. We close the gap. For every $r$ and every class of $r$-DS dimension $d$, a randomized learner attains error at most $\epsilon$ with probability $1-\delta$ from

$$O\\\\\\!\left(\frac{d+\log(1/\delta)}{\epsilon}\right)$$

examples, and this rate is minimax sharp. The upper bound follows from a general range-preserving confidence conversion. A symmetric prediction rule with leave-one-out loss at most $M$ can be converted to a high-probability learner with risk $O((M+\log(1/\delta))/n)$ while returning one of the original rule's predictions. The conversion draws several suffix-prefix candidates from one training block and selects one on an independent validation block. It differs from ordinary confidence boosting because the candidates share their training data, so the $M$ term is not multiplied by $\log(1/\delta)$. Applied to the one-inclusion list rule, it selects one $r$-list rather than collapsing many lists by a top-$r$ vote. That collapse is exactly where the previous factor $r$ entered. A $2r$-label cube gives the matching dimension and confidence lower bounds. Thus larger output lists affect realizable sample complexity only through the dimension they induce, with no additional polynomial price.

## Contributions

We give a range-preserving conversion from bounded leave-one-out error to optimal high-probability risk, a width-free upper bound for realizable list learning, and matching dimension and confidence lower bounds on one explicit $2r$-ary cube. The result closes the final list-width gap left by the April and August 2026 bounds.

## Keywords

list learning, PAC learning, DS dimension, one-inclusion graph, realizable learning, sample complexity

## Files

- `main_old_2026-08-13.pdf`, the paper as first published, with its OpenTimestamps proof `main_old_2026-08-13.pdf.ots`.
- `main.pdf`, the current version.
- `supplement_old_2026-08-13.pdf`, the supplement as first published, with its OpenTimestamps proof `supplement_old_2026-08-13.pdf.ots`.
- `supplement.pdf`, the current version.
- source: `aistats2027.sty`, `main.tex`, `references.bib`, `supplement.tex`.
- also: `main.bbl`, `supplement.bbl`.

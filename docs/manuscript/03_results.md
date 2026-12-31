# Results

## Allocation and sealing gates

All 20 complete-ballot greedy allocations are budget-checkable, and every policy sees only a
masked view. Unit tests verify that policy choices before a query are invariant to replacing all
hidden ballots and that public traces contain no unqueried hidden approvals [@fig:checks]. The
20 districts contain 7,014 complete recorded ballots and 199 projects.

## Primary elicitation setting

In the primary setting (70% ballot dropout, 200 queries, eight paired replicates per district),
uncertainty-directed querying has higher point estimates for allocation agreement than uniform
querying [@fig:results]. Exact allocation match rises from `0.6875` to `0.775` (difference
`+0.0875`, 95% interval `[+0.013744, +0.161256]`), and Jaccard overlap rises from `0.864` to
`0.906` (difference `+0.042`, interval `[+0.007, +0.077]`). Both primary intervals exclude zero across the
20 paired district differences. Query yes rate is higher under uncertainty targeting: `0.170`
versus `0.241`, difference `+0.0717` with interval `[+0.0235, +0.1199]`.

| Metric | Uniform | Uncertainty | Difference (U minus uniform) | 95% interval |
|---|---:|---:|---:|---|
| Exact allocation match | 0.6875 | 0.775 | +0.0875 | [+0.013744, +0.161256] |
| Jaccard overlap | 0.8643 | 0.9063 | +0.04207 | [+0.007262, +0.076875] |
| Query yes rate | 0.170 | 0.241 | +0.0717 | [+0.023520, +0.119918] |
| Small-group coverage gap | -0.0125 | -0.0085 | +0.0040 | [-0.0094, +0.0174] |
| Rare-group coverage gap | -0.0356 | -0.0187 | +0.0169 | [-0.0099, +0.0436] |
| Small-group query lift | 0.990 | 0.987 | -0.0035 | [-0.0473, +0.0402] |
| Rare-group query lift | 0.990 | 0.995 | +0.0053 | [-0.0729, +0.0835] |

: Primary setting summary across 20 districts under 70% dropout and 200 queries. {#tbl:primary}

## Coverage and query-lift checks

Coverage gaps are signed as complete-allocation coverage minus estimated-allocation coverage.
Small-group and rare-group coverage-gap differences are near zero and all intervals span zero
[@fig:checks]. Small-group coverage is `-0.0125` under uniform and `-0.0085` under uncertainty;
rare-group coverage is `-0.0356` under uniform and `-0.0187` under uncertainty. Small-group query
lift is `0.990` versus `0.987` and rare-group query lift is `0.990` versus `0.995`; both are near
proportional querying, with intervals spanning zero. These checks do not show differential small-
group or rare-group underrepresentation in this pilot; negative coverage gaps mean the estimated
allocation covers these groups slightly more than the reference allocation, not less, and Laplace
smoothing may contribute to that direction.

## Sensitivity across dropout and query budget

The allocation-match point estimate favors uncertainty-directed elicitation at 200 queries across
the 50%, 70% and 85% dropout settings, but the 100-query sensitivity is near null [@fig:sensitivity].
At 50% dropout, exact match is `0.8000` under uniform versus `0.8750` under uncertainty
(difference `+0.075`, interval `[-0.0456, +0.1956]`). At 85% dropout, exact match is `0.65` versus
`0.70` (difference `+0.05`, interval `[-0.0112, +0.1112]`). At 70% dropout with 100 queries, exact
match is `0.7125` versus `0.70` (difference `-0.0125`, interval `[-0.0586, +0.0336]`).

## Evidence boundary

These results describe one city and year with synthetic ballot dropout independent of vote
contents, evaluator-defined groups, no demographics, no nonparticipant sampling frame and no real
query costs. They support a conditional statement about elicitation efficiency under a fixed rule
and masking generator; they do not establish causal effects of voting rules or population
representation.

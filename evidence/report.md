# Participatory budgeting elicitation pilot

Local exploratory evidence for GNN Research Study 20. No remote writes or public release occurred.

Data: 20 Toulouse 2022 Pabulib district ballot sets; 7014 recorded complete ballots; 199 projects.

Reference rule: greedy approval voting, approval total descending with `project_id` ascending tie-break, fund a project when its cost fits the remaining budget. Every reference allocation is checked against its budget in `allocation-checks.json`.

## Primary comparison (mask rate 0.70, 200 queries, 8 paired replicates per district)

| Metric | Uniform | Uncertainty-directed | Difference (I - U) | 95% t CI over 20 districts | Districts + / - / tie |
|---|---:|---:|---:|---|---|
| `exact_match` | 0.687500 | 0.775000 | +0.087500 | [+0.013744, +0.161256] | 8 / 2 / 10 |
| `jaccard` | 0.864268 | 0.906337 | +0.042068 | [+0.007262, +0.076875] | 9 / 2 / 9 |
| `all_voter_coverage_gap` | 0.000195 | 0.001531 | +0.001336 | [-0.005476, +0.008147] | 8 / 4 / 8 |
| `small_group_coverage_gap` | -0.012498 | -0.008492 | +0.004006 | [-0.009422, +0.017435] | 6 / 6 / 8 |
| `rare_group_coverage_gap` | -0.035564 | -0.018710 | +0.016854 | [-0.009909, +0.043617] | 7 / 3 / 10 |
| `small_query_share` | 0.160438 | 0.162250 | +0.001813 | [-0.004825, +0.008450] | 8 / 12 / 0 |
| `rare_query_share` | 0.067156 | 0.067406 | +0.000250 | [-0.003835, +0.004335] | 10 / 8 / 2 |
| `small_query_lift` | 0.990276 | 0.986733 | -0.003543 | [-0.047296, +0.040209] | 8 / 12 / 0 |
| `rare_query_lift` | 0.990038 | 0.995371 | +0.005333 | [-0.072851, +0.083518] | 12 / 8 / 0 |
| `query_yes_rate` | 0.169656 | 0.241375 | +0.071719 | [+0.023520, +0.119918] | 15 / 5 / 0 |

## Sensitivity settings

| Setting | Policy | Exact match | Jaccard | Small-group coverage gap | Rare-group coverage gap | Small query lift | Rare query lift |
|---|---|---:|---:|---:|---:|---:|---:|
| primary-mask0.70-budget200 | Uniform | 0.6875 | 0.8643 | -0.0125 | -0.0356 | 0.990 | 0.990 |
| primary-mask0.70-budget200 | Uncertainty-directed | 0.7750 | 0.9063 | -0.0085 | -0.0187 | 0.987 | 0.995 |
| sensitivity-mask0.50-budget200 | Uniform | 0.8000 | 0.9197 | -0.0089 | -0.0343 | 0.966 | 0.930 |
| sensitivity-mask0.50-budget200 | Uncertainty-directed | 0.8750 | 0.9407 | -0.0156 | -0.0248 | 0.997 | 0.982 |
| sensitivity-mask0.85-budget200 | Uniform | 0.6500 | 0.8476 | -0.0033 | -0.0363 | 0.977 | 0.953 |
| sensitivity-mask0.85-budget200 | Uncertainty-directed | 0.7000 | 0.8679 | +0.0026 | -0.0148 | 1.040 | 0.988 |
| sensitivity-mask0.70-budget100 | Uniform | 0.7125 | 0.8777 | -0.0163 | -0.0336 | 0.990 | 0.917 |
| sensitivity-mask0.70-budget100 | Uncertainty-directed | 0.7000 | 0.8764 | -0.0162 | -0.0382 | 0.970 | 1.000 |

## Interpretation boundary

The missingness generator is artificial Monte Carlo ballot dropout, independent of vote values. Group labels are evaluator-only and use complete ballots. Coverage gaps compare an estimated allocation with the complete-ballot allocation, not with a normative representation target. The pilot has one city and year, no voter demographics, no nonparticipant sampling frame and no real query costs. It does not establish a causal effect of voting rules or a population-representation claim.

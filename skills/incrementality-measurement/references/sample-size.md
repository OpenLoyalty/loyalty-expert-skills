# Sample-size and reading arithmetic

Approximations good enough for planning a loyalty test. They assume independent members and a two-sided test at 5% significance. All example numbers are illustrative.

## Constants

| power | constant k = (z for 5% two-sided + z for power)² |
|---|---|
| 80% | 7.85 |
| 90% | 10.5 |

## Rates (repeat rate, reactivation rate, redemption rate)

Members needed per arm, even split:

n = k × [p1(1 − p1) + p2(1 − p2)] ÷ (p2 − p1)²

p1 is the baseline rate from the program's own recent history for the same population and window. p2 is the baseline plus the smallest lift worth acting on, usually the break-even lift.

Example: baseline repeat rate 20%, smallest useful lift 2 points (to 22%), 80% power.
n = 7.85 × (0.16 + 0.1716) ÷ 0.0004 ≈ 6,500 per arm, about 13,000 eligible members in total.

## Means (spend per member, orders per member)

n = k × 2σ² ÷ δ²

σ is the standard deviation of the metric per member in the program's own data, δ the smallest useful difference. Spend is skewed, so σ is often as large as the mean or larger.

Example: σ = 60, δ = 3, 80% power: n = 7.85 × 2 × 3,600 ÷ 9 ≈ 6,280 per arm.

Two ways to shrink it:
- Cap extreme values (for example at the 99th percentile) before computing σ and the result, and say that you did.
- Adjust for each member's own pre-period value of the same metric. Required n scales by roughly (1 − ρ²), where ρ is the correlation between pre-period and test-period values. At ρ = 0.6 the sample needed falls to about 64%.

## Uneven splits

With a control share s of the total, the total population needed is:

N = n ÷ (2 × s × (1 − s)), where n is the even-split per-arm figure.

| control share | total needed (n = 6,500 per arm even split) | control size |
|---|---|---|
| 50% | ~13,000 | ~6,500 |
| 20% | ~20,300 | ~4,060 |
| 10% | ~36,100 | ~3,610 |

A 10% holdout needs about 2.8 times the population of an even split to detect the same effect. Small holdouts are cheap per test but blind on small populations.

## What a given population can detect

Smallest detectable gap in a rate at 80% power, roughly:

MDE ≈ 2.8 × √[p(1 − p) × (1/n_control + 1/n_treated)]

Example: p = 20%, 1,000 in control, 9,000 treated: MDE ≈ 2.8 × √(0.16 × 0.00111) ≈ 3.7 points. If the break-even lift is 2 points, this test cannot tell a profitable play from an unprofitable one; say so before launch.

## Assignment by location or cluster

When whole locations, regions or households are assigned, members inside a cluster behave alike and the effective sample shrinks by the design effect:

design effect = 1 + (m − 1) × ICC

m is the average members per cluster and ICC the intra-cluster correlation of the outcome (estimate from the program's own pre-period data by location). Example: 40 locations of 2,000 members, ICC 0.01: design effect ≈ 21, so 80,000 members behave like about 3,800 independent ones. With few clusters, the read is directional; pair locations by pre-period performance and randomize within each pair.

## Reading the result

Gap between two rates with its 95% interval:

gap ± 1.96 × √[p1(1 − p1)/n1 + p2(1 − p2)/n2]

At 6,500 per arm and rates near 20%, the interval is about ±1.4 points. Report the gap, the interval and both counts.

Difference-in-differences for staggered rollouts and matched comparisons:

effect = (treated after − treated before) − (comparison after − comparison before)

Example: treated units go from 100 to 118, comparison units from 100 to 109: effect = 18 − 9 = 9. Check the pre-period first: if the two groups were already drifting apart before the start, the estimate carries that drift.

## Cost and value

- Cost of a holdout ≈ control size × expected effect × margin per unit. Example: 3,610 control members × 2-point repeat lift × 15 margin per order ≈ 1,080.
- Incremental share = (treated − control) ÷ treated.
- Subsidy ratio = give rate ÷ incremental share. The play loses money on changed behavior when the subsidy ratio exceeds gross margin.
- Break-even incremental share for a per-participant reward = reward cost ÷ margin per incremental unit. Example: reward cost 1.50, margin 12 per order: at least 12.5% of participants must be incremental.

## Peeking

Checking the result repeatedly and stopping the first time it crosses significance inflates the false-win rate well above the nominal 5%. Fix the read date in advance. If interim looks are needed, decide their number up front and demand a stricter threshold at each one.

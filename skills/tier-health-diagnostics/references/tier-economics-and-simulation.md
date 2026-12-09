# Tier economics and threshold simulation

Worked tables for lenses 4, 9 and 10 of `tier-health-diagnostics`. All numbers are illustrative.

## Threshold position table

Build it from member-level trailing spend over the qualification window. "Near" means within one or two orders at the members' own median order value (60 here): 400–499 is near Silver. For Gold the table shows the wider 1,200–1,499 band, about five orders, because it is the zone the simulation below tests; members within two orders of Gold are a subset of it.

Thresholds: Silver 500, Gold 1,500. Base of 60,000 members.

| Trailing 12-month spend | Members | Share |
|---|---|---|
| under 400 | 41,000 | 68.3% |
| 400–499 (near Silver) | 6,500 | 10.8% |
| 500–1,199 | 10,300 | 17.2% |
| 1,200–1,499 (within five orders of Gold) | 700 | 1.2% |
| 1,500 and over | 1,500 | 2.5% |

Reading: 6,500 members are one or two orders from Silver. That group is the cheapest conversion in the program, through a progress cue or a short accelerator. The Gold step is different: only 700 members are even within five orders of it and the band above Silver is wide, so most Silver members never see Gold as a real goal.

## Simulating a threshold change

Rerun the same table with the candidate threshold and report, per tier, members in, members up and members down.

Candidate: Gold at 1,200 instead of 1,500.
- 700 members move from Silver to Gold. Gold becomes 2,200 members, 3.7% of the base.
- Nobody moves down, so this is a loosening. A raise would demote members and needs `program-change-management` before anything else.
- Added benefit cost at the current Gold cost per member (below): 700 × 48.9 ≈ 34,230 a year. Treat it as an upper bound; members near the old threshold usually use fewer benefits than established Gold members.

## Benefit cost per tier

Cost = members × uses per member per year × unit cost. Unit cost is what the business absorbs (cost of goods, shipping it would otherwise charge), not the retail value.

| Tier | Members | Benefit | Uses per member per year | Unit cost | Annual cost |
|---|---|---|---|---|---|
| Silver | 11,000 | Free shipping | 4.0 | 4.50 | 198,000 |
| Gold | 1,500 | Free shipping | 9.0 | 4.50 | 60,750 |
| Gold | 1,500 | Birthday gift (70% claim) | 0.7 | 12.00 | 12,600 |
| Gold | 1,500 | Early access | n/a | about 0 | about 0 |

Silver costs 18.0 per member a year; Gold costs 73,350 ÷ 1,500 ≈ 48.9.

## Does the benefit change behavior?

Compare members just above and just below the threshold in one window, on orders in the next window. Here: members with trailing spend 450–549.

- Just above Silver (have free shipping): 4.1 orders next window.
- Just below Silver (no free shipping): 4.0 orders next window.
- Difference: 0.1 orders per member.

If that difference held across all Silver members (an assumption, to be stated as one): 11,000 × 0.1 × 60 order value × 40% margin = 26,400 of extra margin against 198,000 of shipping cost. Free shipping on Silver is the costly benefit that changes little. Options to weigh before touching the threshold: a minimum basket for free shipping, a lower-cost soft benefit, or keeping it as a deliberate brand choice with the cost stated. Any of these that reduces what members hold goes through `program-change-management`.

Caveats: the neighbor comparison reduces selection bias but does not remove it, and it measures the effect only near the threshold. For a cleaner read, load `incrementality-measurement`.

## Felt gap between adjacent tiers

Extra annual benefit value a member receives at the next tier ÷ extra spend that tier requires.

Silver earns 1% back, Gold 1.25%; Silver already has free shipping. A member at Gold's 1,500 threshold gets 0.25% × 1,500 = 3.75 more in points plus a birthday gift worth about 15 to the member. The step asks for 1,000 more spend for about 18.75 of value, near 1.9%. Only members who value the status itself will chase that step. If the program wants Silver members to climb, Gold needs a benefit a Silver member would notice, preferably a soft one that costs little.

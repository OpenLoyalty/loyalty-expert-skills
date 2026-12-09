# Scenario model (illustrative)

All numbers are invented to show the method. Formulas are in [formulas.md](formulas.md).

## Design under test

Order value 40, 6 orders per member per year (spend 240), earn 1 point per unit of currency.

| Reward | Points | Face value | Cost of goods | Share of redeemed points |
|---|---|---|---|---|
| Entry item | 120 | 3 | 1.10 | 40% |
| Mid item | 400 | 5 | 2.00 | 30% |
| Voucher | 1,000 | 15 | 15.00 | 30% |

Value per point 0.01825. Cost per point 0.00967 when items are additive; 0.01825 when items substitute purchases (cost at menu price). Entry reward after 3 orders.

## Three scenarios

Each scenario moves cost drivers and the assumed lift together. The assumed lift is an input that needs a source (a pilot, a holdout, a comparable program's measured result); until it has one, it is the weakest number in the table.

| | Cautious | Base | Optimistic |
|---|---|---|---|
| Gross margin | 33% | 35% | 36% |
| Expected redemption | 90% | 70% | 60% |
| Reward cost basis | menu price (substituting) | cost of goods | cost of goods |
| Fixed cost per member per year | 2.00 | 1.50 | 1.20 |
| Cost give | 1.64% | 0.68% | 0.58% |
| Break-even extra spend | 7.9% | 3.8% | 3.0% |
| Break-even extra orders per member per year | 0.47 | 0.23 | 0.18 |
| Assumed extra orders | 0.15 | 0.30 | 0.50 |
| Net margin per member per year | −4.06 | +0.99 | +4.49 |

Reading: the base case clears, but by under one unit of currency per member a year. The verdict turns on the cautious column, so the next question is which of its inputs are realistic.

## One input at a time (from base)

| Change | Cost give | Break-even extra orders | Net per member |
|---|---|---|---|
| Base | 0.68% | 0.23 | +0.99 |
| Redemption 100% | 0.97% | 0.28 | +0.26 |
| Items substitute purchases | 1.28% | 0.34 | −0.52 |
| Fixed cost 3.00 | 0.68% | 0.34 | −0.51 |
| Margin 30% | 0.68% | 0.27 | +0.39 |
| Realized earn rate 1.4× (bonus events) | 0.95% | 0.28 | +0.31 |

Reading: two inputs flip the verdict on their own, reward substitution and fixed cost. Full redemption does not, so the design is not breakage-dependent. Verify substitution early (what share of entry-item redemptions replace a purchase in the same visit) and cap running cost before launch.

## Stress test

All three stresses at once (redemption 100%, substitution, realized earn rate 1.4×): cost give 2.56%, break-even 0.59 extra orders per member per year, net −3.74 at the base lift. Together the stresses need about twice the assumed lift. Of the three, the earn rate is the one the rules control directly: set a bonus-event budget that caps the realized earn rate instead of letting promotions set it.

## How to present

- Inputs table first, each marked data or assumption with its source.
- Then the three scenarios, the sensitivity table and the one stress line.
- End with the deciding input and how to verify it within the first two purchase cycles.

# Loyalty economics formulas

Every formula below carries a numeric check with illustrative numbers. Rates are shares of spend unless stated.

## Symbols

| Symbol | Meaning |
|---|---|
| A | Average order value (median member where the distribution is skewed) |
| n | Orders per member per year (median member) |
| S | Spend per member per year = A × n |
| m | Gross margin as a share of revenue |
| e | Earn rate: points per unit of currency spent. For a live program use the realized rate = points issued ÷ eligible spend |
| P_i, V_i, K_i | Points price, face value to the member, cost to the business of reward i |
| w_i | Share of redeemed points that reward i absorbs (sums to 1) |
| v | Value per point = Σ w_i × V_i ÷ P_i |
| k | Cost per point = Σ w_i × K_i ÷ P_i |
| r | Expected lifetime redemption: share of issued points ever redeemed (1 − breakage) |
| c | Cost give = e × k × r |
| F | Fixed running cost per member per year; f = F ÷ S |

## Value and cost per point

- v = Σ w_i × V_i ÷ P_i and k = Σ w_i × K_i ÷ P_i.
- Value leverage = v ÷ k. Equals 1 for money-off vouchers; above 1 for rewards members value above their cost.
- Check: 60% of points on a 400-point item (V 5, K 2), 40% on a 1,000-point voucher (V 15, K 15). v = 0.6 × 0.0125 + 0.4 × 0.015 = 0.0135. k = 0.6 × 0.005 + 0.4 × 0.015 = 0.009. Leverage 1.5.

## Reward cost bounds

- Additive reward: K = cost of goods + fulfilment.
- Reward that replaces a purchase the member would have made: K ≈ menu price. Without the reward the business earns (price − cost of goods); with it, it earns (− cost of goods). The difference is the full price.
- Voucher: K = face value (revenue forgone, cost of goods unchanged).
- Check: item price 5, cost of goods 2. Additive: K = 2. Substituting: profit moves from 3 to −2, a loss of 5 = menu price.

## Give

- Face give = e × v. Cost give c = e × k × r. At full redemption, c_full = e × k.
- Effective discount of reward i = K_i ÷ (P_i ÷ e) = e × K_i ÷ P_i.
- Cost of a promise = face value × expected redemption share.
- Check: e = 1, k = 0.009, r = 0.7 gives c_full = 0.9% and c = 0.63%. The 400-point item costs 2 and needs 400 of spend to earn: 0.5% effective discount = 1 × 2 ÷ 400.

## Break-even lift

Profit per member before: m × S. After, with spend S′ and give applied to all of it: (m − c) × S′ − F. Setting after ≥ before:

- ΔS ≥ (c × S + F) ÷ (m − c), or as a share of spend, ΔS ÷ S ≥ (c + f) ÷ (m − c).
- Extra orders per member per year = ΔS ÷ A.
- Immediate discount d (c = d, F = 0): ΔS ÷ S ≥ d ÷ (m − d), the same as 1 ÷ (1 − d ÷ m) − 1.
- Check: m = 0.35, c = 0.009, S = 240, F = 1.5. ΔS = (2.16 + 1.5) ÷ 0.341 = 10.73, which is 4.47% of S and 0.27 orders at A = 40. Plugging back: 0.341 × 250.73 − 1.5 = 84.0 = 0.35 × 240.
- Check: d = 10%, m = 35%: 0.10 ÷ 0.25 = 40%; 1 ÷ (1 − 0.2857) − 1 = 40%.

## Breakage dependence

- Compute the break-even at r = 1 and at expected r. If the supported lift sits between the two, the design depends on breakage.
- Check (illustrative): m = 20%, e × k = 3%, expected r = 0.5, no fixed cost. Full redemption needs 0.03 ÷ 0.17 = 17.6% more spend; expected needs 0.015 ÷ 0.185 = 8.1%. A credible lift of 10% clears only because half the points are expected to break.

## Stacking

- Points on the price paid: total give = d + c × (1 − d). On list price: d + c.
- Check: d = 20%, c = 5%: 24% versus 25%.
- Worst-margin check: d = 10%, c = 5%, category margin 15%: give 14.5%; break-even ΔS ÷ S = 0.145 ÷ 0.005 = 29, i.e. 2,900% more spend.

## Tier ladder

- Blended c = Σ_t (share of member spend in tier t × c_t) + Σ_t (members in tier t × benefit cost per member in t) ÷ total member spend.
- Check: spend shares 50 / 30 / 20% at c_t = 0.9 / 1.35 / 1.8%: 0.45 + 0.405 + 0.36 = 1.215%. Crowded top tier (35 / 30 / 35%): 0.315 + 0.405 + 0.63 = 1.35%.

## Time to first reward

- Orders to reward = P_entry ÷ (A × e). Time = orders ÷ n.
- Check: 400 points at A = 40, e = 1: 10 orders; at n = 6 a year, 20 months. 120 points: 3 orders, 6 months.
- Orders ÷ n is a rate approximation. Counted from the joining purchase, which already earns, the reward arrives after (orders − 1) median intervals: 9 intervals of 2 months = 18 months in the first check. Report orders first; convert to time when the member's wait is the point.

## Liability

- Roll-forward: L_end = L_start + issued − redeemed − expired (± manual adjustments and reversals).
- Liability at cost = outstanding points × k × (1 − expected breakage on the outstanding balance).
- Check: 50 million points × 0.009 × 0.75 = 337,500.

## Paid membership

- Net per member = fee + m × ΔS − benefit cost − F.
- Check: fee 60, benefit cost 90, m = 30%, incremental spend 150, F = 0: 60 + 45 − 90 = 15.

## Subsidy ratio

Defined and owned by `incrementality-measurement` (give ÷ incremental share of spend). Use it to express how much the program pays per unit of spend it actually changed.

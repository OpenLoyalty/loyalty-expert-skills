# Journey tests for earn and redemption rules

Run each journey on paper first: write the points the design intends, then the points the configured rules produce, then what the ledger actually shows for a real example. A gap between any two columns is a finding. Use the program's own rates and windows; the cases below name what to vary, not the numbers.

| # | Journey | What to vary | What should hold |
|---|---|---|---|
| 1 | Plain order, entry tier | none | Points = spend after discounts × base rate, nothing else fires |
| 2 | Plain order, each higher tier | tier | Total = base × tier multiplier, not base + base × multiplier |
| 3 | Order during a promotion | promotion on and off | Promotion adds only its intended extra; ends on its end date |
| 4 | Order matching two or more promotions | overlap of rules | Priority and exclusivity behave as written; combined benefit stays under the per-order ceiling |
| 5 | Order with a coupon or markdown | discount depth | Points accrue on the price paid, not the list price |
| 6 | Order including tax, shipping, deposit, gift card | each line type | Excluded lines earn nothing; a gift card does not earn twice |
| 7 | Order paid partly with points | share paid with points | The points-paid part earns nothing |
| 8 | Full return inside the window | timing of return | Points never became spendable, or are fully reversed |
| 9 | Partial return | share returned | Reversal in proportion; tier and challenge progress adjust too |
| 10 | Return after the points were spent | balance at return | The agreed policy applies (negative balance, offset, write-off) |
| 11 | One basket split into several orders | number of orders | Per-order bonuses and order-count progress do not reward splitting |
| 12 | Order just above the minimum to earn | order value | Minimum applies after discounts |
| 13 | Guest order claimed after joining | claim delay | Claimed once only, within the stated claim window |
| 14 | Same purchase recorded in two channels | channel | Earns once; duplicate transaction IDs rejected |
| 15 | Challenge reaching its goal and continuing | events past the goal | Reward paid once at completion, not per event |
| 16 | Referral: friend orders, then returns | return timing | Referral reward released only after the window, withheld on return |
| 17 | Redemption, then cancelled order | cancellation timing | Points or voucher restored once, not twice |
| 18 | Tier boundary crossed mid-order | order size | Higher rate applies from the boundary rule the design states, not to the whole history |

For a new rule, replay a recent period of real transactions through it before launch and compare total points and cost with the plan. A replay that differs from plan by more than the team expected is a finding even when no single journey fails.

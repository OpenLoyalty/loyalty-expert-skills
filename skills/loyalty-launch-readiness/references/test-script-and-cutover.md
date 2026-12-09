# Test script and cutover checklist

Supporting detail for lenses 3 and 9 of `loyalty-launch-readiness`.

## Scripted test transactions

Write the expected result for each line before running it, then run it through the live till, checkout and app, not a test stub. A line passes only if points, tier state, the member's view and the finance export all match the expectation.

| Case | What to check |
|---|---|
| Plain purchase | Points posted at the stated rate, shown to the member, visible to service |
| Purchase with a discount or coupon | Points earned on the price paid after discount, not the list price |
| Full return | Points reversed automatically; balance cannot go silently negative without a rule for it |
| Partial return | Only the returned share reversed; tier progress adjusted |
| Exchange | No double earn on the replacement item |
| Split payment (gift card plus card, or points plus card) | Earn only on the part the rules say earns |
| Offline sale synced later | Points arrive with the original transaction date; member told they are pending |
| Purchase in a second channel or currency | Same member recognized; conversion rule applied |
| Reward redeemed at the till and online | Reward applied, points deducted once, stock reduced |
| Redemption, then return of that order | Points or reward restored according to the written rule |
| Voided or cancelled transaction | No points left behind |
| Member crossing a tier threshold | Tier changes once, tier message fires once, benefits apply on the next order |
| Pending points and redemption | Pending points cannot be spent before the return window ends |
| Same card scanned twice | One earn |
| Purchase just before and after an expiry or reset date, near midnight in another time zone | Correct side of the date |

## Cutover checklist

1. Announce the freeze window to members and staff. Keep it short and outside peak trading.
2. Freeze earn and redemption in the old system. Queue transactions that happen during the freeze and post them after.
3. Export members, identifiers, balances (with pending and expiry dates), tier status with qualification progress, and open redemptions.
4. Migrate. Status carries over unchanged for at least the first window, even where the new rules would place a member lower. Balances convert at the published rate, never zeroed silently.
5. Verify before reopening:
   - Member count, total balance, pending total and members per tier match between old and new, or the difference is explained line by line.
   - Opening balance plus queued activity equals the new balance (stock and flow reconcile).
   - A sample of members, including edge cases (gifted status, negative balance, merged accounts, expiring points), checked end to end in the member's own view.
6. Reopen. Post the queued transactions and confirm they landed.
7. Keep the old system's raw logs read-only for at least one full qualification or expiry window plus the dispute period.
8. Rollback: write down in advance which failure triggers a return to the old system, and who decides.

Converting balances or restarting expiry clocks changes liability and what members hold. For the rules on notice, grandfathering and conversion, load `program-change-management`.
